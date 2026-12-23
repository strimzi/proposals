# Complete the Internal Cluster Security API

[Strimzi Proposal 150](https://github.com/strimzi/proposals/blob/main/150-configurable-security-of-internal-communication.md) made the internal cluster security of Strimzi-based Apache Kafka clusters configurable.
Users can use it to enable or disable TLS encryption and to configure the authentication used for internal communication within the Kafka cluster and between the Strimzi components and the Kafka cluster.

## Current Situation

While [Strimzi Proposal 150](https://github.com/strimzi/proposals/blob/main/150-configurable-security-of-internal-communication.md) made the internal cluster security configurable, it did not finalize the API.
Instead, the internal cluster security is configured using an annotation:

```yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: my-cluster
  annotations:
    strimzi.io/internal-cluster-security: |
      {
        "encryption": {
          "type": "none"
        },
        "authentication": {
          "type": "service-account"
        }
      }
spec:
  # ...
```

As the API was not finalized, we also did not use a typed API for the `.status.clusterSecurity` section of the `Kafka` CR.
Instead, it is typed as `Object` to allow future changes to the API.

## Motivation

There were two main reasons for using an annotation in the initial proposal:

1. To collect additional feedback from users about the new feature before creating the final API in the `Kafka` custom resource.
2. To consider whether the API in the `Kafka` custom resource should unify the configuration of the internal cluster security and the Strimzi CAs.
   The cert-manager proposal was still in progress when [Strimzi Proposal 150](https://github.com/strimzi/proposals/blob/main/150-configurable-security-of-internal-communication.md) was designed.

This was also the reason why the internal cluster security was marked as Early Access, as we knew that the annotation would eventually be replaced by an API in the `Kafka` custom resource.

Neither of these reasons applies anymore.
The internal cluster security has now been available for two releases (1.3.x and 1.4.x).
And the cert-manager support has been completed and its `Kafka` CR API is now implemented.

So we should proceed and:

* Move the internal cluster security configuration from the annotation to the `.spec` section of the `Kafka` custom resource.
* Use proper API structures for the `.status.clusterSecurity` section of the `Kafka` custom resource, which is used to track the current configuration.
* Remove the Early Access label.

## Proposal

The new `Kafka` custom resource API will be named `clusterSecurity` (the same as the existing `.status.clusterSecurity` section) and will reuse the API currently used by the annotation.
It will use the `ClusterSecurity` type that already exists in the `api` module.
It will be placed directly in the `.spec` section, as it impacts all components of the `Kafka` CR.

```yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: my-cluster
spec:
  clusterSecurity:
    encryption:
      type: none
    authentication:
      type: service-account
      expirationSeconds: 1200
  kafka:
    # ...
```

It will work the same way as the annotation.
When it is not set, the default configuration (TLS encryption and mTLS authentication) will be used.

The type of the `.status.clusterSecurity` section will be changed from `Object` (which allowed future changes) to the `ClusterSecurityStatus` type that already exists in the `api` module.
This finalizes the `.status` API contract as well.
`ClusterSecurityStatus` is similar to the `ClusterSecurity` type used in the `.spec` section, but it contains only the types and not the detailed configuration options such as `expirationSeconds`.

```yaml
apiVersion: kafka.strimzi.io/v1
kind: Kafka
metadata:
  name: my-cluster
spec:
  # ...
status:
  clusterSecurity:
    encryption:
      type: none
    authentication:
      type: service-account
```

As today, the `.status.clusterSecurity` section will always be set to the current state (including when the defaults are used).

### Migration Path

To allow a smooth migration from the Early Access versions using the annotation, the annotation will continue to be supported for a limited transition period.
The transition period will be 5 releases (expected to be 1.5.0, 1.6.0, 1.7.0, 1.8.0, and 1.9.0) or until the 2.0.0 release (exclusive), whichever comes first.
When both the annotation and the `.spec.clusterSecurity` field are set, the annotation will be ignored and only the `.spec` field will be used.
No warning will be issued in such a case, as this might be a configuration used during the migration to newer Strimzi versions.
For example, the users who manage the `Kafka` CR might set both while other teams independently upgrade or downgrade the Strimzi Cluster Operator.
So raising a warning all the time might be disruptive.

Users upgrading from Strimzi 1.3 or 1.4 to 1.5 will not need to take any immediate action.
But unless they use the default settings, they will need to move the configuration to the `.spec` section before the transition period ends.
Users downgrading from Strimzi 1.5 to 1.3 or 1.4 will need to make sure the annotation is set on the `Kafka` CR (unless they use the default settings).

If needed, this model also supports upgrades that skip all of the transition versions.
Users will be able to:

1. Start with Strimzi 1.3 or 1.4.
2. Install the updated CRDs.
3. Add the configuration to the `.spec` section of the `Kafka` CR while keeping the annotation.
4. Upgrade to Strimzi 1.10.
5. Remove the annotation.

However, Strimzi does not recommend such big upgrade jumps in general, and users attempting them should also do their own testing.

After the transition period (i.e. in Strimzi 1.10.0 or 2.0.0), the annotation will be ignored.
Any Kafka cluster that did not migrate the configuration from the annotation to the new `.spec` section will be treated as requesting the default configuration (TLS encryption and mTLS authentication).
If such a cluster uses any other configuration at that point, the existing protections against breaking the cluster will cause the reconciliation to fail and the `Kafka` resource to transition to the failed state.
Users will then have to either go through the cluster security change process or update the `Kafka` CR with the correct configuration.

## Compatibility

This proposal ultimately breaks backwards compatibility by moving the configuration from the annotation to the `.spec` section.
However, the breaking change happens over multiple releases, giving users extended time to adapt their configurations.

## Rejected Alternatives

### Combined CA and Internal Cluster Security Configuration

While working on [Strimzi Proposal 150](https://github.com/strimzi/proposals/blob/main/150-configurable-security-of-internal-communication.md), I originally considered whether the new API should combine the CA configuration (`.spec.clusterCa` and `.spec.clientsCa`) with the `.spec.clusterSecurity` section.
However, I eventually decided against it in this proposal.
The `.spec.clusterCa` and `.spec.clientsCa` sections already exist and are in use.
And we cannot remove them until the `v2` API.
So combining the APIs right now does not have any clear benefits.
However, it is something we can reconsider in the future when discussing the `v2` API.
