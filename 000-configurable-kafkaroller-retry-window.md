# Make the number of KafkaRoller attempts configurable

## Current situation

`KafkaRoller` checks each pod it might restart and retries the check when it cannot handle the pod yet.
Each pod gets its own `RestartContext` with a fresh `new BackOff(250, 2, 10)` from the hardcoded suppliers in `KafkaReconciler.maybeRollKafka()` and `CaReconciler.createKafkaRoller()`.
The first check is immediate and the nine scheduled waits double from 250 ms to 64 seconds, for a total of 127.75 seconds.
When the last attempt fails too, the roller logs `giving up after 10 attempts. Total delay between attempts 127750ms` and the roll fails. [RestartContext and retries](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/resource/KafkaRoller.java#L298-L369)

Every exception from a check except `FatalProblem` uses up an attempt.
That includes a broker that cannot be restarted without reducing availability, a controller quorum that cannot lose a voter, a broker performing log recovery, the deferral of the active controller and Kafka Admin API errors.
`BackOff.done()` also gates two decisions on the last attempt:

* Force-rolling a pod after a `ForceableProblem`, which includes rolling the active controller although other pods still need checking. [Force-roll decision](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/resource/KafkaRoller.java#L463-L481)
* Treating a node whose configuration cannot be read as needing a restart. [Config read](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/resource/KafkaRoller.java#L608-L620)

`KafkaReconciler.maybeRollKafka()` serves both ordinary rolling updates and manual rolling updates, and `CaReconciler` uses its roller when the cluster CA key is replaced. [KafkaReconciler](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/assembly/KafkaReconciler.java#L470-L491) · [CaReconciler](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/assembly/CaReconciler.java#L492-L505)

## Motivation

Consider a partition with replicas on brokers 0, 1 and 2 and `min.insync.replicas=2`.
If broker 0 is Ready but still catching up, restarting broker 1 would leave only broker 2 in sync and stall writes with `acks=all`.
`KafkaRoller` correctly refuses to restart broker 1, but gives up once its ten attempts are used.

A pod's attempts are counted across the whole roll, so a pod waiting for its turn uses them up while every broker ahead of it restarts and catches up.
In the reported cluster with nine brokers, three brokers were rolled at 22:45:01, 22:48:33 and 22:53:11, and each restart blocked the roller for about 3.5 minutes while it waited for the pod to become ready. [Incident log](https://github.com/strimzi/strimzi-kafka-operator/discussions/12650#discussioncomment-16608056)
Most attempts went in the first seconds: while the first restarted broker caught up for about 14 seconds, each waiting pod used four or five of its ten attempts.
Each later restart used two or three more, so from 22:57:38 the waiting brokers ran out of attempts, the first of them 9 minutes and 19 seconds after its first deferral.
The active controller, which had been deferred on every check, was force-rolled at 22:57:39 because its own attempts ran out, and the reconciliation failed.

That cluster ran Strimzi 0.40.0, where each failed reconciliation also rolled brokers that had already been rolled for the clients CA key replacement, which [strimzi-kafka-operator#10814](https://github.com/strimzi/strimzi-kafka-operator/pull/10814) fixed in 0.45.0.
With that fix, the next reconciliation continues with the remaining brokers.
However, each reconciliation that runs out of attempts still fails and reports an error although nothing is wrong, and the roll only continues in a later reconciliation. [Issue #13058](https://github.com/strimzi/strimzi-kafka-operator/issues/13058)

## Proposal

Make the maximum number of attempts configurable through one Cluster Operator environment variable.
Keep the current waits, which double from 250 ms to 64 seconds, but stop them from growing once they reach 64 seconds, the longest wait `KafkaRoller` uses today.

### Backoff schedule

With the default of 10 attempts, no wait reaches the cap, so the default schedule is unchanged.
Each attempt above 10 adds one more check and 64 seconds of scheduled waits:

| Maximum attempts | Scheduled waits |
| --- | --- |
| `10` (default) | 2.1 minutes |
| `20` | 12.8 minutes |
| `30` | 23.5 minutes |
| `40` | 34.1 minutes |
| `64` (maximum) | 59.7 minutes |

The cap is fixed and is part of what the variable means, so a value that a user has set keeps its meaning in later releases.
If a configurable cap is ever needed, it can be added with 64 seconds as its default without changing what existing values do.

### Choosing the cap

To choose the cap, I modeled the roller's single-threaded schedule during a roll and calibrated it on the reporter's log.
In the model, a restart blocks the roller for 133 to 221 seconds, catch-up after Ready takes up to 70 seconds, and every other pod is refused during catch-up.
With today's 10 attempts, every modeled roll of the nine brokers fails, as in the incident.
The table shows the smallest maximum that completes the roll in 99% of the modeled runs, with median values for those runs:

| Cap | Attempts needed | Roll duration | Time safe but idle | Checks |
| --- | --- | --- | --- | --- |
| None, as in the previous revision | 17 | 161 minutes | 130 minutes | 98 |
| 64 seconds | 18 | 35 minutes | 3.8 minutes | 100 |
| 2 minutes | 17 | 40 minutes | 8.5 minutes | 99 |
| 10 minutes | 17 | 72 minutes | 41 minutes | 98 |

About the same number of attempts is needed with every cap, because attempts are used per restart rather than per minute.
A longer cap does not reduce the number of checks, but it makes the roller wait longer after a broker has become safe, while the reconciliation keeps holding the lock.
Without a cap, the late waits grow so long that the roll takes over two and a half hours.
With 24 brokers, a 10-minute cap makes the roll take 236 minutes instead of 94.

A short cap costs more checks when catch-up is slow.
When catch-up takes up to five minutes, a 64-second cap needs 39 attempts instead of 19 and about 40% more checks, 167 instead of 117, but the roll takes 51 minutes instead of 93.
Most parts of a check, such as pod readiness and the controller quorum, are single requests, but the availability check of a broker that needs a restart lists and describes all topics, so a 64-second cap means at most about one such listing per waiting broker per minute.

The model leaves out the deferral of the active controller and assumes that every pod is refused while any broker is catching up, so its numbers are indicative rather than predictions for a specific cluster.

### Configuration

| Environment variable | Default | Allowed values |
| --- | --- | --- |
| `STRIMZI_KAFKA_ROLLER_BACKOFF_MAX_ATTEMPTS` | `10` | `1` to `64` |

The value is the total number of checks per pod in one roll, including the first one.
The variable is optional and takes its default when absent or empty, like the other Cluster Operator variables.
The setting applies to every Kafka cluster managed by the Cluster Operator and to ordinary, manual and cluster CA key rolls.

The number of attempts a roll needs depends mostly on how many brokers a pod waits behind and how long they take to catch up, so the documentation will give the scheduled waits for a few values and recommend raising the value step by step when rolls fail with `giving up after ... attempts`, rather than setting the maximum.

### Validation

The Cluster Operator parses and validates the variable once, at startup, in `ClusterOperatorConfig.buildFromMap()`, together with every other Cluster Operator variable.
Environment variables only change when the pod restarts, so nothing is validated again during reconciliation.
A new parser accepts integers from 1 to 64 and rejects anything else with an `InvalidConfigurationException` that names the variable, the value and the allowed range.
The upper limit keeps the scheduled waits within one hour, because 65 attempts would schedule 60.8 minutes.
Rolls that need more attempts still finish across several reconciliations, as they do today.

`BackOff` computes each capped wait by doubling the previous one and stopping at the cap, so it cannot overflow for any number of attempts, and `BackOff.totalDelayMs()` is at most 3,583,750 ms. [BackOff arithmetic](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/operator-common/src/main/java/io/strimzi/operator/common/BackOff.java#L109-L147)

`Main.main()` builds the configuration before it starts the health server, leader election or any reconciliation. [Main](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/Main.java#L67-L71)
A rejected value therefore stops the Cluster Operator at startup, and Kubernetes restarts the container with the error in its log.
This is what happens today for an invalid value of any other variable, such as `STRIMZI_OPERATION_TIMEOUT_MS=abc`.
Running Kafka clusters keep running, but they are not reconciled until the value is fixed.
When the value is changed on an installation that uses the default `RollingUpdate` strategy with one replica, the new pod never becomes ready, so the previous Cluster Operator pod keeps running with its old settings.

### Impact of a longer backoff

A roll runs inside the reconciliation of its `Kafka` resource, which holds that resource's lock until the roll finishes or fails.
There is no overall reconciliation timeout.
Watch-triggered and periodic reconciliations of the same `Kafka` resource wait 10 seconds for the lock and are then skipped, which increments `strimzi_reconciliations_locked_total`. [Lock handling](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/assembly/AbstractOperator.java#L364-L388)
Any change to the `Kafka` resource, including a fix for a bad configuration, is only applied by the first reconciliation after the roll ends.

A larger maximum makes this window longer.
Each pod that keeps being refused can extend the roll by up to the scheduled waits in the table above, on top of the readiness waits of up to `STRIMZI_OPERATION_TIMEOUT_MS` that rolls already include.
Because no wait is longer than 64 seconds, a broker that has become safe to restart waits at most about a minute for its next check, as it does at the end of today's schedule.
Because the setting is operator-wide, this applies to every Kafka cluster managed by the Cluster Operator and to cluster CA key rolls as well as ordinary and manual rolls.
Each roll has its own lock and its own roller thread, so a long roll of one cluster does not hold the lock or the roller thread of another.

Values below the default also have a cost, because the roller reaches the last-attempt decisions listed in [Current situation](#current-situation) sooner.
With `1`, the first check is the last one, so a `ForceableProblem` such as an Admin API error goes straight to the force-roll decision and the active controller is never deferred.

The documentation of the variable will include a warning that:

* The reconciliation lock is held for the whole roll, so changes to the `Kafka` resource wait until the roll ends.
* The value should be raised step by step when rolls fail with `giving up after ... attempts`, rather than set to the maximum.
* Alerts on `strimzi_reconciliations_in_progress_start_time_seconds` from [proposal 145](./145-stuck-reconciliation-alerting.md) need a threshold above the longest expected roll.
* Values below the default weaken the safety behavior described above.

The [lock acquisition warnings](https://github.com/strimzi/strimzi-kafka-operator/blob/9be2b94b6d8d3c78b7b8764b169a8c37b7ef8022/documentation/modules/configuring/con-failed-lock-warnings.adoc) page says that a repeated `Reconciliation is in progress` message with the same reconciliation number might indicate a lock release error and suggests restarting the Cluster Operator.
During a long roll that message is expected every minute, so the page will mention it to avoid unnecessary restarts that abandon the roll.

### Implementation

* `BackOff` gets a constructor with a maximum delay, and computes each delay by doubling the previous one and stopping at that maximum.
  The existing constructors set no maximum, so the backoffs of the Kafka Connect REST API client keep their current delays.
* `ClusterOperatorConfig` gets a `ConfigParameter<Integer>` for `STRIMZI_KAFKA_ROLLER_BACKOFF_MAX_ATTEMPTS` with default `10` and the new range parser, and a `newKafkaRollerBackOff()` method that returns a fresh `new BackOff(250, 2, maxAttempts, 64_000)` on each call.
* The `KafkaReconciler` and `CaReconciler` constructors already read `config.getOperationTimeoutMs()`.
  They will also keep `config::newKafkaRollerBackOff` and pass it to `KafkaRoller` instead of `() -> new BackOff(250, 2, 10)`.
* `KafkaRoller` is unchanged, and each pod's `RestartContext` still gets its own `BackOff`.
* The variable, the table of scheduled waits and the warning are added to the Cluster Operator configuration reference in `con-configuring-cluster-operator.adoc`, with a Helm `extraEnvs` example, and the lock acquisition warnings page gets the note above.

### Testing

* `BackOffTest` covers:
  * the existing constructors producing the same delays as today, such as a total of 127,750 ms for `(250, 2, 10)`
  * a 64,000 ms maximum, with delays that double up to 64,000 ms and then stay there, and a total of 3,583,750 ms for 64 attempts
  * no negative or overflowing delay with a maximum and 10,000 attempts
* `ClusterOperatorConfigTest` covers:
  * the default of `10` when the variable is absent or empty, and the value when it is set
  * `1` and `64` accepted
  * `0`, `-1`, `65`, a non-numeric value and a fractional value rejected with a message that names the variable and the allowed range
  * two `BackOff` instances from one configuration advancing independently
* The `KafkaReconciler` and `CaReconciler` tests build the roller from a configuration with a maximum of `3` attempts and one broker needing a restart.
  Two availability refusals followed by success restart it once on the third check, while three refusals fail with `UnforceableProblem` and leave it running.
* With the same setting, a configuration read that fails on every attempt for an otherwise rollable broker restarts it only on the third check, through the existing last-attempt handling. [Existing roller cases](https://github.com/strimzi/strimzi-kafka-operator/blob/268a06d6604a86db0e35ca72dd76c3dfe150add2/cluster-operator/src/test/java/io/strimzi/operator/cluster/operator/resource/KafkaRollerTest.java#L370-L505)

## Affected/not affected projects

This proposal affects the Cluster Operator and the shared `BackOff` class in `strimzi-kafka-operator`, and the Cluster Operator documentation.
It does not change any custom resource API, the Topic Operator, the User Operator or the Helm chart templates, because `extraEnvs` already passes extra variables to the Cluster Operator.
Other users of `BackOff`, such as the Kafka Connect REST API client, keep their hardcoded backoffs without a maximum.

## Compatibility

Without the new variable, the roller keeps its current schedule of ten attempts and 127.75 seconds of scheduled waits, because none of those waits reaches the cap.
Downgrading to an operator without this change is safe even if the variable is still set, because `ClusterOperatorConfig.buildFromMap()` drops unknown variables before parsing them, as it does in 1.3.1.
A failed ordinary roll still fails the reconciliation, while a failed manual roll still only logs a warning and lets the reconciliation continue. [Manual rolling updates](./070-dont-fail-reconciliation-in-manual-rolling-update.md)

## Rejected alternatives

### Exponential waits without a cap

The previous revision kept the waits doubling without a limit.
In the model above, a roll of the reported cluster needs about as many attempts as with a cap, but the late waits grow to more than two hours and the roll takes 161 minutes.

### A longer cap, such as 10 minutes

A longer cap does not reduce the number of checks in the model, and it roughly doubles the roll duration, from 35 to 72 minutes for nine brokers and from 94 to 236 minutes for 24 brokers.
For the whole roll the reconciliation keeps the lock.

### Configuring the initial delay and multiplier

An earlier revision made the initial delay and multiplier configurable as well.
They are easy to get wrong and hard to reason about, and the cap removes the coarse steps and the long final waits that they were meant to address.

### A configurable cap

A configurable cap has the same drawbacks as configuring the initial delay and multiplier.
It can be added later with 64 seconds as its default without changing what existing values do.

### A time budget for broker availability refusals

The first revision proposed a time budget just for broker availability refusals.
Fitting an exact duration while keeping the scheduled waits short required capping the exponential delays, shortening the final wait and treating broker refusals differently from other retryable errors.
The report asks for more time for replicas to catch up, which the existing backoff can already provide.

### A field in the `Kafka` custom resource

A field in the `Kafka` resource would let clusters under one Cluster Operator use different values.
This proposal starts with the deployment setting because the reported case can use it without a CRD change.

### Reusing `STRIMZI_OPERATION_TIMEOUT_MS`

Reusing `STRIMZI_OPERATION_TIMEOUT_MS` would also change readiness timeouts for users who only want the roller to retry for longer.

### Falling back to the default for invalid values

Logging a warning and using the default would keep the Cluster Operator running.
However, the next roll would then silently use a different number of attempts from the configured one, which users would likely only notice during an incident.
Failing at startup matches how the Cluster Operator handles every other invalid variable.
