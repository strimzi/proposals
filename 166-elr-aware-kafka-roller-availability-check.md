# Use Eligible Leader Replicas in the KafkaRoller availability check

This proposal suggests to take the Eligible Leader Replicas (ELR) from [KIP-966](https://cwiki.apache.org/confluence/display/KAFKA/KIP-966%3A+Eligible+Leader+Replicas) into account when the `KafkaRoller` decides whether a broker can be restarted.
When ELR is enabled, a broker which is the last in-sync replica of a partition can be restarted without making the partition unavailable, as long as another replica is in the ELR.
Today, the `KafkaRoller` never restarts such a broker, even when the broker itself is the cause of the problem.

## Current situation

Before restarting a broker, the `KafkaRoller` uses the `KafkaAvailability` class to check that the restart will not affect the availability of the partitions hosted by the broker.
`KafkaAvailability` describes all topics using the Kafka Admin API, gets their `min.insync.replicas` configuration, and checks every partition with a replica on the broker.
The broker is not restarted when, for any of these partitions:

- the ISR size is equal to `min.insync.replicas` and the broker is part of the ISR,
- the ISR size is already below `min.insync.replicas` and the broker has a replica of the partition (in the ISR or not).

Partitions with a replication factor smaller than or equal to `min.insync.replicas` are skipped.

When the check fails, the `KafkaRoller` retries the broker with a back-off and in the end gives up for the current reconciliation, so the same thing happens again in the next reconciliation.
When the check fails, the restart is never forced.
Only pods which are stuck (for example in `CrashLoopBackOff`) or which the operator cannot create an Admin client for are restarted without the check, which does not apply to a running broker.

The partition information returned by `Admin#describeTopics` already contains the ELR of each partition (`TopicPartitionInfo#elr`), because the Admin client uses the `DescribeTopicPartitions` API.
`KafkaAvailability` does not use it.

## Motivation

Let's take a cluster with three brokers which helps more to get a clear understand. Let't imagine we have a 3-broker cluster with a replication factor 3 and `min.insync.replicas=2` topic:

1. Broker 0 is the leader of one of the partitions.
2. Broker 0 is still running and connected to the controller, but the followers cannot replicate from it anymore, for example because of a network issue on the node where it runs.
3. KRaft controller is in the same AZ as Broker 0 and it's not affected by the network partition, so the controller is getting the heartbeats correctly.
3. After `replica.lag.time.max.ms`, broker 0 removes the followers from the ISR, so the ISR is just `[0]` and the controller moves broker 1 and/or broker 2 to the ELR.
4. Producers using `acks=all` start failing with `NOT_ENOUGH_REPLICAS`.

The obvious fix is to restart broker 0, because when broker 0 is shut down, the controller removes it from the ISR and elects broker 1 or broker 2 from the ELR as the new leader.
The remaining follower can then replicate from the new leader, the ISR grows back to two replicas, and the producers recover.

Currently, `KafkaRoller` will not restart broker 0, because it is part of the ISR of a partition which is already under `min.insync.replicas`.
It will not restart broker 1 or broker 2 either, because they have replicas of the same partition.
Any rolling update of the cluster is therefore stuck - a manual rolling update using the `strimzi.io/manual-rolling-update` annotation, a configuration change, a CA renewal, or a Kafka upgrade.
The only way out is to delete the broker 0 pod manually, which is not something Strimzi should handle.

Without ELR, blocking the restart is the right thing to do, because if the restart was requested with a PVC deletion this will cause a full partition data loss, due it will be considered the leader without any data.

## Proposal

`KafkaAvailability` will allow restarting a broker which is part of the ISR of a partition with the ISR size below `min.insync.replicas` when all of the following is true:

1. The ELR of the partition contains at least one replica other than the restarted broker.
2. That replica is on a broker which is currently alive.

There is no need to check whether the `eligible.leader.replicas.version` feature is enabled, because the controller does not populate the ELR when it is disabled.

The Admin client resolves the replicas returned by `DescribeTopicPartitions` against the nodes returned by `describeCluster`.
A replica on a broker which is not alive is returned as a node without host and port, so `Node#isEmpty` can be used to check the second condition.

In `KafkaAvailability#wouldAffectAvailability`, the change would look roughly like this:

```java
private boolean wouldAffectAvailability(int broker, Map<String, Config> nameToConfig, TopicDescription td) {
  ...
      } else if (isr.size() < minIsr && contains(pi.replicas(), broker)) {
          if (!hasEligibleLeaderReplica(pi, broker)) {
              LOGGER.warn("Under partition min ISR detected which has a eligible leader, restart is allowed");
          }
      }
      
      private boolean hasEligibleLeaderReplica(TopicPartitionInfo pi) {
          return pi.elr() != null
                  && pi.elr().stream().anyMatch(n -> !n.isEmpty());
      }
  ...
}
```

The other rules stay as they are, this is just a particular case which Strimzi can take profit of the ELR feature, if it's enabled

## Affected/not affected projects

This proposal affects only the Cluster Operator in the `strimzi-kafka-operator` repository, in particular the `KafkaAvailability` class.
Other Strimzi projects are not affected.

## Compatibility

There are no API changes.
The `KafkaRoller` behavior changes only for clusters which have ELR enabled.
For clusters without ELR, the availability check works the same way as today.

All Kafka versions supported by Strimzi support the `DescribeTopicPartitions` API and the `eligible.leader.replicas.version` feature.

Enabling ELR on existing clusters is not part of this proposal.
Users can enable it using the `kafka-features.sh` tool.

## Considerations

Maybe it makes sense to enable this by a feature flag, as maybe there are cases where this is not what the user wants.

