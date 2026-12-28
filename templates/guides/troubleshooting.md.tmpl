---
page_title: "Troubleshooting"
description: |-
  Resolve common errors from the Kafka provider.
---

# Troubleshooting

This guide lists common errors and the changes that resolve them. The provider returns these messages in the Terraform error output. For connection and authentication settings, see the authentication guide.

## Connection and authentication

### Missing bootstrap servers

Message: `Missing Kafka bootstrap servers` or `set bootstrap_servers or the KAFKA_BOOTSTRAP_SERVERS environment variable`.

Set `bootstrap_servers` in the provider block or set `KAFKA_BOOTSTRAP_SERVERS`. The provider uses the first non-empty address from the list. If a variable is unknown at plan time, use `terraform apply` with a known value, or set the value from the environment.

### SASL is on, but no mechanism is set

Message: `SASL is on, but no SASL mechanism is set`.

Set `sasl.mechanism` or `KAFKA_SASL_MECHANISM`. If the cluster does not use SASL, set `sasl = { enabled = false }` or `KAFKA_SASL_ENABLED=false`.

### AWS MSK IAM rejects a user name or password

Message: `the aws-msk-iam mechanism does not use a user name or a password`.

Remove `sasl.username` and `sasl.password`, and remove `KAFKA_SASL_USERNAME` and `KAFKA_SASL_PASSWORD` from the environment. The provider signs requests with AWS credentials instead.

### AWS Region is empty

Message: `the AWS region is empty`.

Set `AWS_REGION` or `AWS_DEFAULT_REGION`, or set a Region in the AWS shared configuration file. The provider reads the Region through the AWS SDK default chain.

### TLS certificate verification fails

Message includes `x509: certificate signed by unknown authority` or a host name mismatch.

Install the certificate authority that signed the broker certificate in the system certificate store. On Linux and other Unix systems, you can set `SSL_CERT_FILE` or `SSL_CERT_DIR`; these variables have no effect on macOS or Windows. Confirm that the broker address matches the certificate host name.

`tls.skip_verify = true` turns off certificate and host name checks. Use it only for local development. When checks are off, anyone on the network can read or change traffic and can see SASL credentials.

### The connection times out

The `timeout` setting bounds each request and defaults to 300 seconds. The timeout to open one connection is the smaller of this value and 30 seconds. To raise the request timeout, set `timeout` or `KAFKA_TIMEOUT`. To resolve a timeout, also check the broker address, security groups, firewall rules, and TLS settings.

## ACLs

### The cluster has no authorizer

Message: `The broker has no authorizer configured, so you cannot manage ACLs`.

Configure an authorizer on the brokers, for example with `authorizer.class.name`. A cluster without an authorizer rejects ACL changes.

### The principal is not authorized to manage ACLs

Message: `The provider's principal is not authorized to manage ACLs`.

Grant the provider principal the `Alter` operation on the `cluster` resource. To read ACLs with the `kafka_acls` data source, grant the `Describe` operation on the `cluster` resource.

### An ACL import fails

Message includes `Invalid ACL import id`.

Use the seven ACL attributes in this order, joined by `|`: `resource_type`, `resource_name`, `resource_pattern_type`, `principal`, `host`, `operation`, `permission_type`. For example: `topic|orders|literal|User:alice|*|read|allow`. A `|` inside a value is written as `%7C`, and a `%` is written as `%25`.

## Quotas

### The cluster does not support quotas

Message: `The Kafka cluster does not offer the client quota APIs`.

Client quotas need Kafka 2.6 or later. Upgrade the brokers or remove the `kafka_quota` resources.

### The principal is not authorized to manage quotas

Message: `The principal the provider authenticates as is not allowed to manage client quotas`.

Grant the provider principal `DESCRIBE_CONFIGS` and `ALTER_CONFIGS` on the `cluster` resource.

### A quota entity is invalid

Use `user` and `client_id` together or alone, or use `ip` alone. Do not combine `ip` with `user` or `client_id`. Set at least one limit. Kafka accepts `connection_creation_rate` only for an `ip` entity and the other limits only for `user` and `client_id` entities.

A quota import ID uses the form `user=alice,client-id=billing` or `ip=10.0.0.1`. The default entity is written as `<default>`, for example `user=<default>`.

## Topics

### Partition count cannot be reduced

Kafka does not support removing partitions. Set the same or a larger partition count.

### Replication factor exceeds the broker count

The replication factor cannot be larger than the number of brokers in the cluster. Lower the replication factor, or add brokers.

### Topic configuration update fails

Changing the `configuration` map needs Kafka 2.3 or later. The provider manages only the keys in the map. When you remove a key from the map, the provider resets that setting to the broker default. The provider does not change settings that are absent from the map.

### A topic was created but could not be read back

Message: `Topic created but could not be read back`.

The topic exists and is saved to state. Run `terraform plan` again to refresh it. The same applies to a change that the broker accepted but did not show before the wait ended: run `terraform plan` to read the broker state before you apply another change.

### Replication factor or partition changes time out

A change to the replication factor or partition count waits for the broker to report it. If the wait ends early, the provider reports the state that the broker has now. Check the cluster health and broker logs, then run `terraform plan` to refresh the resource.
