---
page_title: "Authentication"
description: |-
  Configure TLS and SASL authentication for the Kafka provider.
---

# Authentication

This guide covers the connection and authentication settings that the provider supports. The provider connects to Kafka brokers with the Kafka admin API. It does not manage broker infrastructure or cloud accounts.

## How the provider reads settings

A value in the provider block takes precedence over the environment variable. If you set neither, the provider uses the default. The provider reads these environment variables:

| Setting | Environment variable | Default |
|---|---|---|
| `bootstrap_servers` | `KAFKA_BOOTSTRAP_SERVERS` (comma separated) | None |
| `tls.enabled` | `KAFKA_TLS_ENABLED` | `true` |
| `tls.skip_verify` | `KAFKA_TLS_SKIP_VERIFY` | `false` |
| `sasl.enabled` | `KAFKA_SASL_ENABLED` | `true` |
| `sasl.mechanism` | `KAFKA_SASL_MECHANISM` | None |
| `sasl.username` | `KAFKA_SASL_USERNAME` | None |
| `sasl.password` | `KAFKA_SASL_PASSWORD` | None |
| `timeout` | `KAFKA_TIMEOUT` | `300` seconds |

Only the first entry in `bootstrap_servers` is used to open the initial connection. The provider discovers the other brokers from the cluster metadata. If you set `KAFKA_BOOTSTRAP_SERVERS`, you can list more than one address; the provider uses the first non-empty entry.

The provider does not open a connection until a resource or data source uses it. Thus a configuration error appears when Terraform plans or applies a Kafka resource, not when it reads the provider block.

## TLS

TLS is on by default. The provider verifies the broker certificate and host name with the system certificate store.

To connect to a cluster that uses a private certificate authority, install its certificate in the system certificate store. On Linux and other Unix systems, you can also set `SSL_CERT_FILE` or `SSL_CERT_DIR`. These variables have no effect on macOS or Windows.

Set `tls.skip_verify = true` only for local development. When verification is off, anyone on the network can read or change the traffic and can see SASL credentials:

```hcl
provider "kafka" {
  bootstrap_servers = ["localhost:9093"]
  tls = {
    enabled     = true
    skip_verify = true
  }
  sasl = {
    enabled   = false
  }
}
```

The provider does not support client certificates or a separate certificate authority attribute in the provider block.

## SASL

SASL is on by default. You must set a mechanism when SASL is on. The supported mechanisms are `plain`, `scram-sha256`, `scram-sha512`, and `aws-msk-iam`. The names `scram-sha-256` and `scram-sha-512` also work, and the provider ignores case and surrounding spaces in the mechanism name.

### SASL/PLAIN

`plain` sends the user name and password to the broker. Always use it with TLS on a cluster that other people can reach. The provider shows a warning if you turn TLS off with `plain`.

```hcl
provider "kafka" {
  bootstrap_servers = ["broker.example.com:9093"]
  tls = {
    enabled = true
  }
  sasl = {
    mechanism = "plain"
    username  = var.kafka_username
    password  = var.kafka_password
  }
}
```

### SASL/SCRAM

`scram-sha256` and `scram-sha512` authenticate with a user name and password that the broker stores as SCRAM credentials. The provider sends the SCRAM exchange, not the password itself.

```hcl
provider "kafka" {
  bootstrap_servers = ["broker.example.com:9093"]
  tls = {
    enabled = true
  }
  sasl = {
    mechanism = "scram-sha512"
    username  = var.kafka_username
    password  = var.kafka_password
  }
}
```

### AWS MSK IAM

`aws-msk-iam` signs requests with AWS credentials. Do not set `sasl.username` or `sasl.password` with this mechanism; the provider returns an error if either is set.

The provider loads the AWS Region and credentials through the AWS SDK default chain. This includes `AWS_REGION` and `AWS_DEFAULT_REGION`, shared AWS configuration files, environment credentials, and the IAM role of the host or task. The AWS identity must have MSK IAM permissions for the actions that Terraform performs, such as `kafka-cluster:Connect`, `kafka-cluster:AlterCluster`, and `kafka-cluster:DescribeCluster`.

```hcl
provider "kafka" {
  bootstrap_servers = ["b-1.example.c2.kafka.us-east-1.amazonaws.com:9098"]
  tls = {
    enabled = true
  }
  sasl = {
    mechanism = "aws-msk-iam"
  }
}
```

## Environment variables instead of the provider block

You can supply the connection settings from the environment. This keeps credentials out of the configuration file. The mechanism has no default, so set it when SASL is on:

```shell
export KAFKA_BOOTSTRAP_SERVERS="broker.example.com:9093"
export KAFKA_TLS_ENABLED="true"
export KAFKA_SASL_ENABLED="true"
export KAFKA_SASL_MECHANISM="scram-sha256"
export KAFKA_SASL_USERNAME="terraform-user"
export KAFKA_SASL_PASSWORD="secret-value"
```

`sasl.username` and `sasl.password` are sensitive attributes, so Terraform hides their values in plan and apply output. Use a secret manager or environment variables to keep production credentials out of configuration files.

## Common errors

- `SASL is on, but no SASL mechanism is set`: set `sasl.mechanism` or `KAFKA_SASL_MECHANISM`, or turn SASL off with `sasl = { enabled = false }`.
- `the aws-msk-iam mechanism does not use a user name or a password`: remove `sasl.username` and `sasl.password` and their environment variables.
- `the AWS region is empty`: set `AWS_REGION`, `AWS_DEFAULT_REGION`, or a Region in the AWS configuration file.
- `x509: certificate signed by unknown authority`: install the cluster certificate authority in the system certificate store, or set `SSL_CERT_FILE` on Linux and other Unix systems. Do not use `skip_verify` as a permanent fix.
