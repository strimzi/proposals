# Post-restart delay for Kafka node restarts

This proposal adds an optional delay that the Cluster Operator waits after a restarted Kafka node becomes ready, before it moves on to the next node.
It slows down rolling updates, so that clients see fewer leadership changes at once, and a restarted node has time to settle before the next node goes down.
The delay is set with a Cluster Operator environment variable or a `Kafka` resource annotation, and is off by default.

## Current situation

The `KafkaRoller` performs rolling updates of Kafka nodes, one node at a time, on a thread of its own.
Before a restart, it checks that no partition with a replica on the node would drop below `min.insync.replicas`, and for a controller, that the quorum would stay available.
If the check fails, it retries with an exponential backoff, and the rolling update fails after 10 attempts.
After a restart, it waits for the pod to become ready and moves on to the next node straight away.
A ready pod means that the broker is running, not that it is back in the in-sync replicas.

The check is a point-in-time check, so the next node is often restarted within seconds of the previous node rejoining the in-sync replicas.
There is no setting to slow this down.

## Motivation

Users have asked for a delay between node restarts, to reduce the impact of a rolling update on clients.
The closed [PR #103 in strimzi/proposals](https://github.com/strimzi/proposals/pull/103) for a new `KafkaRoller` included the same delay as `postRestartDelayMs`.

A delay also helps when a node that has just rejoined the in-sync replicas drops out again shortly afterwards, for example because of a slow disk.
If it drops out while the next node is down, partitions with replicas on both nodes fall below `min.insync.replicas`, and producers using `acks=all` get `NOT_ENOUGH_REPLICAS`.

This happened during a Kubernetes node upgrade, on a cluster with a replication factor of 3 and `min.insync.replicas=2`.
Two Kubernetes nodes hosting brokers A and B were drained at the same time, and the Strimzi Drain Cleaner annotated both pods for a restart:

1. The `KafkaRoller` restarted A.
2. A became ready and rejoined the in-sync replicas.
3. About 10 seconds later, the check for B passed, because A was back in the in-sync replicas, and the `KafkaRoller` restarted B.
4. About 20 seconds after that, A stopped responding because of a slow disk, and the controller fenced it.
5. With A fenced and B restarting, partitions with replicas on both fell below `min.insync.replicas`, and producers failed for a few minutes.

With a 60-second delay, the check for B would have run after A was fenced, and B would most likely have stayed up.

## Proposal

### Behaviour

With a delay greater than zero, the `KafkaRoller` waits for the delay after a restarted pod becomes ready, and then moves on to the next node.
The availability check for the next node runs after the wait, as today.

![Rolling update with a post-restart delay](./images/165-post-kafka-restart-delay.svg)

The delay applies to every node the `KafkaRoller` restarts: controllers, brokers, and nodes with both roles.
Controllers are included because the quorum check is also a point-in-time check: a restarted controller can catch up with the quorum leader and fall behind again while the next controller is down.
The delay covers restarts for upgrades, configuration changes, CA renewals, the `strimzi.io/manual-rolling-update` annotation, and the Strimzi Drain Cleaner, as well as forced restarts of stuck or unresponsive pods.

The delay is not applied:

- When a node only needs a dynamic reconfiguration, because a reconfiguration does not take the node offline.
- When a restarted pod does not become ready, because the rolling update fails as today.
- To pods deleted with the `strimzi.io/delete-pod-and-pvc` annotation, because the Cluster Operator deletes them outside the `KafkaRoller`.
- To pods deleted outside the Cluster Operator.

The delay also follows the last restart of a rolling update.
So a restart in the next reconciliation, for example when the Strimzi Drain Cleaner annotates another pod, comes at least one delay after the previous node became ready.
No state is kept between nodes or reconciliations, so a wait in progress is lost if the Cluster Operator restarts.

The delay does not help when a restarted node rejoins the in-sync replicas but drops out again after the delay has ended.
For two nodes A and B that share partitions:

1. A is restarted, becomes ready, and rejoins the in-sync replicas.
2. The delay ends, the check for B passes, and B is restarted.
3. A drops out of the in-sync replicas while B is down, so the partitions they share fall below `min.insync.replicas`.

This happens when A is back in the in-sync replicas but has not settled down yet, as with the slow disk in the incident described above.

Waiting for a set time after a node is back in the in-sync replicas needs the `KafkaRoller` to consider the cluster as a whole, which is part of the planned `KafkaRoller` redesign.

### Effect on reconciliations

Each restarted node adds one delay to the rolling update.
For example, with a 60-second delay, a rolling update of 6 nodes takes about 6 minutes longer.

The wait blocks the cluster's `KafkaRoller` thread, as waiting for pod readiness already does.
This thread is not a Vert.x thread, and since the `KafkaRoller` queues all nodes on it, no other node is considered for rolling during the wait.
The `Kafka` resource stays locked meanwhile, so its other reconciliations are retried later, and other clusters are not affected.
Pausing reconciliation does not interrupt a wait that has started, as for any step of a rolling update.

### Configuration

| Property | Environment variable | Annotation |
|:---------|:---------------------|:-----------|
| Name | `STRIMZI_POST_KAFKA_RESTART_DELAY_MS` | `strimzi.io/post-kafka-restart-delay-ms` |
| Set on | Cluster Operator | `Kafka` resource |
| Applies to | All `Kafka` clusters | That cluster |
| Value | Milliseconds, default `0` | Milliseconds, unset by default |

The annotation overrides the environment variable, and a value of `0` disables the delay.
An annotation value that is not a non-negative integer is ignored with a warning, and the value of the environment variable is used.
The annotation is read at the start of each reconciliation, so a change applies from the next reconciliation.

The delay cannot be longer than `STRIMZI_OPERATION_TIMEOUT_MS`, so a mistyped value cannot hold a reconciliation for hours.
An environment variable that is negative or higher than `STRIMZI_OPERATION_TIMEOUT_MS` stops the Cluster Operator from starting, with an error that names the variable and the limit.
An annotation higher than `STRIMZI_OPERATION_TIMEOUT_MS` is capped with a warning: the delay used is `STRIMZI_OPERATION_TIMEOUT_MS`, not the value of the environment variable.
Both annotation warnings are in the Cluster Operator log only, and the `Kafka` status is not changed.

The environment variable name was agreed in [strimzi-kafka-operator PR #13212](https://github.com/strimzi/strimzi-kafka-operator/pull/13212), and the annotation uses the same name.
Both include `KAFKA` because they apply only to Kafka nodes, and use milliseconds like `STRIMZI_OPERATION_TIMEOUT_MS`.
The environment variable suits node upgrades, which drain nodes under every cluster, and the annotation enables the delay only where needed.

### Implementation

- `ClusterOperatorConfig` adds the environment variable, and rejects negative values and values higher than `STRIMZI_OPERATION_TIMEOUT_MS`.
- `ResourceAnnotations` in the `api` module adds the annotation.
- `KafkaReconciler` and `CaReconciler`, which create the `KafkaRoller`, resolve the delay and pass it to its constructor.
- `KafkaRoller.restartAndAwaitReadiness` waits for the delay after the pod becomes ready, and logs the pod name and the delay at `INFO` level.
  The two `canRoll` calls are unchanged.

[PR #13212 in strimzi-kafka-operator](https://github.com/strimzi/strimzi-kafka-operator/pull/13212) implements this design.

## Testing strategy

Unit tests cover the behaviour, since timing-based system tests would be slow and flaky.

- `KafkaRollerTest` overrides the wait in a `KafkaRoller` subclass, so that no test sleeps, and records the restarted pods at each wait.
  It covers that:
  - The delay follows every restart of controllers, brokers and combined nodes, including the last one.
  - A delay of `0` does not wait.
  - A dynamic reconfiguration does not wait.
  - A pod that does not become ready does not wait.
  - The existing tests pass unchanged with no delay.
- `ClusterOperatorConfigTest` covers the environment variable, its default, negative values, and the cap.
- `ReconcilerUtilsTest` covers the annotation override, `0`, invalid and negative values, and the cap.

## Affected/not affected projects

Only the Cluster Operator is affected, and its documentation is updated.
The Strimzi Drain Cleaner is unchanged, since it only annotates pods.
Kafka Connect and MirrorMaker 2 use a different roller and are not affected.

## Compatibility

The change is backwards compatible, since both settings default to no delay.
A redesigned `KafkaRoller` can keep both settings with the same meaning.

## Rejected alternatives

### Availability recheck after a delay

The availability check would pass, wait for a delay, and pass again before the node is restarted.
Unlike a fixed delay, the wait starts only when the check first passes, so it also covers a node that takes longer than the delay to rejoin the in-sync replicas.

It was rejected for now:

- The second check describes the partitions again for every restart, which adds load on clusters with many partitions, for the gain of one more point-in-time sample.
- The `KafkaRoller` is due to be redesigned to consider the cluster as a whole rather than each node in isolation, which also allows rolling nodes in parallel ([issue #8547 in strimzi-kafka-operator](https://github.com/strimzi/strimzi-kafka-operator/issues/8547)).
  It opens up better ways to keep partitions available when nodes share them, so changes aimed at a node dropping out of the in-sync replicas wait until the shape of the new `KafkaRoller` is known, rather than being designed for it now.

If the problem is still seen with the post-restart delay, a new issue will be opened, blocked on the `KafkaRoller` redesign and prioritised once that lands.

### Stability window

The availability check would have to keep passing for a whole window, checked every 10 seconds.
It also catches a replica that drops out and rejoins during the window.
It was rejected for the same reasons as the recheck, and because it needs window state and a describe call every 10 seconds.

### Rescheduling the next node instead of waiting

Rescheduling the next node for the end of the delay would avoid blocking the `KafkaRoller` thread.
But it has to track pending delays across nodes, while the `KafkaRoller` handles one node at a time anyway.

### Field in the `Kafka` resource

A field would get schema validation, but it is an API change for a setting that most clusters leave disabled.
The annotation can become a field later if it is widely used.
