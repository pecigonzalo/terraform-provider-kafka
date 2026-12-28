---
page_title: "Quick start"
description: |-
  Connect the provider to Kafka and manage a topic and data source.
---

# Quick start

This guide connects the provider to a Kafka cluster, creates a topic, and reads it with the topic data source.

## Prerequisites

- Terraform 1.0 or later.
- A Kafka cluster reachable from the machine that runs Terraform. For local development, you can use a broker on `localhost:9092`.
- A principal that can create topics. To manage ACLs, the cluster must have an authorizer configured and the principal must be allowed to alter ACLs.

## Configure the provider

TLS and SASL are on by default. For a local broker without authentication, turn both off in the provider block:

```hcl
terraform {
  required_providers {
    kafka = {
      source = "pecigonzalo/kafka"
    }
  }
}

provider "kafka" {
  bootstrap_servers = ["localhost:9092"]

  tls = {
    enabled = false
  }
  sasl = {
    enabled = false
  }
}

resource "kafka_topic" "events" {
  name               = "events"
  partitions         = 3
  replication_factor = 1

  configuration = {
    "retention.ms" = "604800000"
  }
}

data "kafka_topic" "events" {
  name = kafka_topic.events.id
}

output "events_topic" {
  value = {
    partitions         = data.kafka_topic.events.partitions
    replication_factor = data.kafka_topic.events.replication_factor
  }
}
```

Do not use this plaintext setup for a cluster that other people can reach. For a cluster with TLS or SASL, remove the `tls` and `sasl` blocks or set them to your cluster settings. See the authentication guide for the supported mechanisms.

## Apply the configuration

Run these commands in the directory that contains the configuration:

```shell
terraform init
terraform plan
terraform apply
```

When Terraform asks for confirmation, enter `yes`. The apply creates the `events` topic and reads it with the data source.

## Verify

Show the output:

```shell
terraform output events_topic
```

The output shows the partition count and replication factor that the broker reports. A successful read confirms that the provider can connect and that the topic exists.

## Next steps

- Add access rules with `kafka_acl`. The cluster must have an authorizer configured.
- Limit client traffic with `kafka_quota`. Quotas need Kafka 2.6 or later.
- Read topic configuration with the `kafka_topic` data source, or filter ACLs with `kafka_acls`.
- Use the resource and data source pages for the full attribute lists.
