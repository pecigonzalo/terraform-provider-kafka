---
page_title: "AWS MSK"
description: |-
  Connect the Kafka provider to Amazon MSK with IAM authentication.
---

# AWS MSK

This guide connects the provider to an Amazon Managed Streaming for Apache Kafka (MSK) cluster with IAM authentication. The provider manages Kafka topics, ACLs, and quotas through the Kafka admin API. It does not create or configure the MSK cluster itself.

## Prerequisites

- An MSK cluster with IAM access control enabled.
- The broker endpoint for the IAM listener. For MSK, the IAM listener uses port `9098`.
- AWS credentials for an identity with permission to use the cluster and its topics.

## Configure the provider

Use the `aws-msk-iam` SASL mechanism. Do not set `sasl.username` or `sasl.password`; the provider returns an error if either is set.

```hcl
provider "kafka" {
  bootstrap_servers = ["b-1.my-cluster.example.c2.kafka.us-east-1.amazonaws.com:9098"]

  tls = {
    enabled = true
  }
  sasl = {
    mechanism = "aws-msk-iam"
  }
}
```

The provider loads the AWS Region and credentials through the AWS SDK default chain. It uses the same configuration as the AWS CLI and AWS SDKs, including `AWS_REGION` or `AWS_DEFAULT_REGION`, shared configuration files, environment variables, and the IAM role attached to the host, container, or task.

The provider has no separate Region, profile, or role attributes. To change the Region or credentials, change the AWS SDK environment or shared configuration.

## IAM permissions

For MSK clusters that use IAM access control, IAM policies authorize IAM identities. The policy for the Terraform identity must allow cluster connection and the topic actions that the provider calls. This example policy covers a single cluster and all topics in it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:Connect",
        "kafka-cluster:DescribeCluster",
        "kafka-cluster:AlterCluster"
      ],
      "Resource": "arn:aws:kafka:us-east-1:123456789012:cluster/my-cluster/CLUSTER_UUID"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kafka-cluster:CreateTopic",
        "kafka-cluster:DescribeTopic",
        "kafka-cluster:AlterTopic",
        "kafka-cluster:DeleteTopic",
        "kafka-cluster:DescribeTopicDynamicConfiguration",
        "kafka-cluster:AlterTopicDynamicConfiguration"
      ],
      "Resource": "arn:aws:kafka:us-east-1:123456789012:topic/my-cluster/CLUSTER_UUID/*"
    }
  ]
}
```

Replace the Region, account number, cluster name, and cluster UUID with the values from your MSK cluster. Add the actions for other resources that you manage, such as groups or transaction IDs.

You can create and describe Kafka ACLs on an MSK cluster that uses IAM access control, but Kafka ACLs do not authorize IAM identities. IAM policies do. To use Kafka ACLs for authorization, use an MSK cluster that uses SASL/SCRAM and Kafka ACL authorization instead.

For SASL/SCRAM on MSK, use the SCRAM listener on port `9096` with `scram-sha512` or `scram-sha256` and a user name and password. See the authentication guide for the provider fields.

## Get broker addresses from another stack

The provider needs the bootstrap broker addresses when Terraform configures it. A provider block cannot use an attribute of an MSK cluster resource that the same configuration creates. Keep the cluster and the Kafka resources in separate stages, or pass the broker list through a variable or remote state.

If the cluster already exists, an `aws_msk_cluster` data source can read the broker list:

```hcl
data "aws_msk_cluster" "kafka" {
  cluster_name = "my-cluster"
}

provider "kafka" {
  bootstrap_servers = split(",", data.aws_msk_cluster.kafka.bootstrap_brokers_sasl_iam)

  tls = {
    enabled = true
  }
  sasl = {
    mechanism = "aws-msk-iam"
  }
}
```

The provider uses only the first broker address to open the connection. It discovers the other brokers from the cluster metadata.

## Verify

Create a configuration that reads a topic that already exists in the cluster:

```hcl
data "kafka_topic" "existing" {
  name = "existing-topic"
}
```

Run `terraform plan`. If Terraform reads the topic without an authentication or authorization error, the provider can connect to the cluster and the IAM policy allows the request.

If the cluster uses a private certificate authority, install its certificate in the system certificate store of the machine that runs Terraform. Do not set `tls.skip_verify` to work around a certificate error.
