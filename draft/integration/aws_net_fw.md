# AWS Network Firewall CloudWatch Logs → Splunk

You can use your existing **Splunk Add-on for AWS**, but the Network Firewall integration is a separate input from your Security Lake input.

Your current Security Lake path is approximately:

```text
Security Lake S3 → SQS notification → Splunk AWS Add-on → Splunk
```

The direct CloudWatch Logs pull path would be:

```text
Network Firewall → CloudWatch Logs
                         ↑
                  Splunk AWS Add-on
                  polls CloudWatch APIs
```

Because the CloudWatch log group and Splunk are in separate AWS accounts, the Splunk collector assumes a read-only role in the Network Firewall account.

```mermaid
flowchart LR
    subgraph NFW["Network Firewall account"]
        FW["AWS Network Firewall"]
        CW["CloudWatch log groups<br/>Alert / Flow / TLS"]
        ROLE["SplunkNfwLogsReadRole"]

        FW --> CW
        ROLE -->|"Read API access"| CW
    end

    subgraph SPL["Splunk account"]
        BASE["Splunk Heavy Forwarder<br/>EC2 instance role"]
        TA["Splunk Add-on for AWS<br/>CloudWatch Logs input"]
        IDX["Indexer cluster"]
        SH["Search Head"]

        BASE --> TA
        TA --> IDX
        IDX --> SH
    end

    BASE -->|"STS AssumeRole"| ROLE
```

## Important design recommendation

The direct CloudWatch Logs input is useful for a **POC or low-volume alert logs**, but Splunk currently recommends against using the pull-based CloudWatch Logs API input for high-volume `aws:cloudwatchlogs:*` data because of API rate limitations. Splunk recommends a push design using Amazon Data Firehose for production-scale CloudWatch log ingestion. ([splunk.github.io][1])

For your environment:

* Start with **Network Firewall alert logs through pull**.
* Avoid pulling full Network Firewall flow logs until you measure the volume.
* For production flow logs, consider **CloudWatch subscription → Firehose → Splunk HEC**.

---

# Part 1 — Splunk-side configuration

## 1. Confirm the collector is a Heavy Forwarder

Configure the input on the server performing AWS data collection—normally your **Heavy Forwarder**.

Do not configure this modular input on:

* The indexers
* The cluster manager
* The search head
* A Universal Forwarder

Splunk directs distributed deployments to install and configure the AWS add-on on the Heavy Forwarder. The add-on can also be installed on the search head for search-time knowledge, but data inputs should not be created there because they can interfere with search activity. ([splunk.github.io][2])

You can check the forwarder type with:

```bash
$SPLUNK_HOME/bin/splunk version
```

A Universal Forwarder installation normally identifies itself as:

```text
Splunk Universal Forwarder
```

You need a full Splunk Enterprise installation acting as a Heavy Forwarder for the AWS modular input.

---

## 2. Confirm the AWS add-on is installed on the Heavy Forwarder

On the Heavy Forwarder:

```text
Splunk Web
  → Apps
  → Manage Apps
  → Splunk Add-on for AWS
```

Or check the filesystem:

```bash
ls -ld $SPLUNK_HOME/etc/apps/Splunk_TA_aws
```

The current Splunk Add-on for AWS supports both pull-based AWS API inputs and push-based Firehose inputs, including CloudWatch Logs and Security Lake. ([splunk.github.io][3])

---

## 3. Create a dedicated index

Create a separate event index so Network Firewall events are not mixed with Security Lake OCSF events.

Example:

```text
aws_network_firewall
```

On your Splunk management node or cluster manager, depending on how you manage indexer-cluster configuration, define the index and deploy it to both indexers.

Example `indexes.conf`:

```ini
[aws_network_firewall]
homePath   = $SPLUNK_DB/aws_network_firewall/db
coldPath   = $SPLUNK_DB/aws_network_firewall/colddb
thawedPath = $SPLUNK_DB/aws_network_firewall/thaweddb
repFactor  = auto
```

Confirm the index exists:

```spl
| eventcount summarize=false index=aws_network_firewall
```

Also confirm the role used by your Splunk users has permission to search this index.

---

## 4. Identify the Splunk base AWS identity

The Splunk Add-on needs a **base identity** in the Splunk AWS account. This base identity will assume the read-only role in the Network Firewall account.

The preferred identity is the Heavy Forwarder EC2 instance profile:

```text
arn:aws-us-gov:iam::<SPLUNK_ACCOUNT_ID>:role/SplunkHeavyForwarderRole
```

You may already have this configured for Security Lake.

In Splunk Web:

```text
Splunk Add-on for AWS
  → Configuration
  → Account
```

You should see either:

* An automatically discovered EC2 IAM role, or
* A previously configured AWS account using access keys

The add-on supports choosing an AWS account or automatically discovered EC2 role as the base identity for a CloudWatch Logs input. ([splunk.github.io][1])

### Recommendation

Reuse the existing Security Lake base identity only when it can also perform:

```text
sts:AssumeRole
```

against the new Network Firewall log-reader role.

Do not put long-lived access keys in Splunk when an EC2 instance role is available.

---

## 5. Register the cross-account role in the Splunk Add-on

The role itself will be created later in the Network Firewall account. For now, assume its ARN will be:

```text
arn:aws-us-gov:iam::<FIREWALL_ACCOUNT_ID>:role/SplunkNfwCloudWatchReadRole
```

In Splunk Web:

```text
Splunk Add-on for AWS
  → Configuration
  → IAM Role
  → Add
```

Enter:

| Splunk field | Example                                                                      |
| ------------ | ---------------------------------------------------------------------------- |
| Name         | `nfw-cloudwatch-reader`                                                      |
| ARN          | `arn:aws-us-gov:iam::<FIREWALL_ACCOUNT_ID>:role/SplunkNfwCloudWatchReadRole` |

The name is a friendly Splunk-side name. The ARN is the actual cross-account IAM role that Splunk will assume. Splunk supports adding role ARNs under **Configuration → IAM Role** and selecting them from individual inputs. ([splunk.github.io][4])

For AWS GovCloud, ensure that you use:

```text
arn:aws-us-gov:iam::
```

not:

```text
arn:aws:iam::
```

---

# 6. Create the CloudWatch Logs input

On the Heavy Forwarder:

```text
Splunk Add-on for AWS
  → Create New Input
  → Custom Data Type
  → CloudWatch Logs
```

Do **not** select:

```text
VPC Flow Logs → CloudWatch Logs
```

AWS Network Firewall logs are JSON custom logs, not VPC Flow Logs.

Splunk documents **Custom Data Type → CloudWatch Logs** for non-VPC CloudWatch Logs and supports selecting both a base AWS account and an Assume Role. ([splunk.github.io][1])

## Recommended first input: alert logs

Create the alert input first because alert volume is normally much lower than full flow-log volume.

| Field                 | Recommended value                                  |
| --------------------- | -------------------------------------------------- |
| Name                  | `aws_nfw_alerts_cwl`                               |
| AWS Account           | Existing Splunk account or auto-discovered HF role |
| Assume Role           | `nfw-cloudwatch-reader`                            |
| AWS Region            | `us-gov-west-1`                                    |
| Log Group             | Exact Network Firewall alert log-group name        |
| Stream Matching Regex | `.*` initially                                     |
| Only After            | Current onboarding time in UTC                     |
| Source Type           | `aws:cloudwatchlogs`                               |
| Index                 | `aws_network_firewall`                             |
| Query Window Size     | `10` minutes                                       |
| Interval              | `600` seconds initially                            |
| Use Metric Index      | No                                                 |
| Use Private Endpoints | Enable when required                               |

Splunk requires exact CloudWatch log-group names; wildcards are not supported in the log-group field. For non-VPC custom logs, Splunk documents `aws:cloudwatchlogs` as the source type. ([splunk.github.io][1])

### Do not leave “Only After” at 1970

For example, when deploying on July 31, 2026, you might use:

```text
2026-07-31T16:00:00
```

The value must be in UTC.

Otherwise, Splunk might attempt to retrieve all retained historical events, causing:

* Unexpected license consumption
* Slow initial ingestion
* CloudWatch API throttling
* Backlog on the Heavy Forwarder

---

## 7. Create separate inputs for each log type

AWS Network Firewall can generate:

* **Alert logs:** stateful rules using `DROP`, `ALERT`, or `REJECT`
* **Flow logs:** unidirectional Suricata netflow events
* **TLS logs:** TLS inspection errors and certificate revocation events

AWS permits each log type to use the same or a different destination. Alert and flow stream names contain the log type, firewall name and hourly time component; TLS logs use a TLS-specific stream name. ([AWS Documentation][5])

Create separate Splunk inputs:

```text
aws_nfw_alerts_cwl
aws_nfw_flows_cwl
aws_nfw_tls_cwl
```

This gives you independent control over:

* Enabling and disabling ingestion
* Backfill start time
* Troubleshooting
* API polling intervals
* Splunk license volume
* Future source-type changes

### Alert input

```text
Log group: <exact-alert-log-group>
Stream regex: .*
```

### Flow input

```text
Log group: <exact-flow-log-group>
Stream regex: .*
```

Keep this disabled until alert ingestion is validated and flow-log volume is estimated.

### TLS input

Configure only when Network Firewall TLS inspection is enabled:

```text
Log group: <exact-tls-log-group>
Stream regex: .*
```

---

# Configuration-file equivalent

The same configuration can be created on the Heavy Forwarder in:

```text
$SPLUNK_HOME/etc/apps/Splunk_TA_aws/local/aws_cloudwatch_logs_tasks.conf
```

Example:

```ini
[aws_nfw_alerts_cwl]
account = splunk-hf-instance-role
aws_iam_role = nfw-cloudwatch-reader
region = us-gov-west-1
groups = /example/network-firewall/alerts
stream_matcher = .*
only_after = 2026-07-31T16:00:00
sourcetype = aws:cloudwatchlogs
index = aws_network_firewall
query_window_size = 10
interval = 600
private_endpoint_enabled = 0
```

For private endpoints:

```ini
private_endpoint_enabled = 1
logs_private_endpoint_url = https://vpce-xxxxxxxx.logs.us-gov-west-1.vpce.amazonaws.com
sts_private_endpoint_url = https://vpce-yyyyyyyy.sts.us-gov-west-1.vpce.amazonaws.com
```

The add-on supports configuring CloudWatch Logs and STS interface endpoint URLs when private API access is required. ([splunk.github.io][1])

Restart after direct configuration-file changes:

```bash
$SPLUNK_HOME/bin/splunk restart
```

---

# Part 2 — AWS cross-account requirements

## Role chain

You need two IAM roles or identities:

```text
Splunk account:
SplunkHeavyForwarderRole
        │
        │ sts:AssumeRole
        ▼
Network Firewall account:
SplunkNfwCloudWatchReadRole
        │
        │ logs:GetLogEvents
        │ logs:DescribeLogStreams
        ▼
CloudWatch Network Firewall log groups
```

## A. Splunk account role permission

Attach this to the Heavy Forwarder instance role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AssumeNetworkFirewallLogReader",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws-us-gov:iam::<FIREWALL_ACCOUNT_ID>:role/SplunkNfwCloudWatchReadRole"
    }
  ]
}
```

## B. Network Firewall account role trust policy

Create `SplunkNfwCloudWatchReadRole` in the Network Firewall account with this trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustSplunkHeavyForwarder",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws-us-gov:iam::<SPLUNK_ACCOUNT_ID>:role/SplunkHeavyForwarderRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Use the specific Heavy Forwarder role ARN instead of trusting the entire Splunk account.

## C. Network Firewall account permissions policy

Attach this policy to `SplunkNfwCloudWatchReadRole`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DiscoverLogGroups",
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogGroups"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ReadNetworkFirewallLogs",
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogStreams",
        "logs:GetLogEvents"
      ],
      "Resource": [
        "arn:aws-us-gov:logs:us-gov-west-1:<FIREWALL_ACCOUNT_ID>:log-group:<ALERT_LOG_GROUP>:*",
        "arn:aws-us-gov:logs:us-gov-west-1:<FIREWALL_ACCOUNT_ID>:log-group:<FLOW_LOG_GROUP>:*",
        "arn:aws-us-gov:logs:us-gov-west-1:<FIREWALL_ACCOUNT_ID>:log-group:<TLS_LOG_GROUP>:*"
      ]
    }
  ]
}
```

Splunk documents `DescribeLogGroups`, `DescribeLogStreams`, and `GetLogEvents` as the permissions required by its CloudWatch Logs input. AWS requires `DescribeLogGroups` to be granted using `Resource: "*"`, while stream and event-read actions support log-group or log-stream resource scoping. ([splunk.github.io][1])

### No CloudWatch cross-account destination is required

For this pull method, you do **not** need:

* CloudWatch Logs subscription destination
* CloudWatch Logs destination policy
* Kinesis Data Stream
* Firehose delivery stream
* SQS queue
* S3 bucket
* CloudWatch cross-account observability link

Splunk uses STS to assume the role in the Network Firewall account and then calls the CloudWatch Logs APIs as that role. This follows the add-on’s documented IAM-role model rather than CloudWatch’s subscription model. ([splunk.github.io][4])

---

# KMS-encrypted CloudWatch log group

When the log group is encrypted with an AWS-managed CloudWatch key, you normally do not add a custom KMS permission.

When it is encrypted with a **customer-managed KMS key**, add key access for the cross-account reader role.

Example IAM permission:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DecryptNetworkFirewallCloudWatchLogs",
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "arn:aws-us-gov:kms:us-gov-west-1:<FIREWALL_ACCOUNT_ID>:key/<KEY_ID>",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "logs.us-gov-west-1.amazonaws.com"
        }
      }
    }
  ]
}
```

The KMS key policy must also allow the role. AWS documents that IAM principals reading customer-key-encrypted log events through operations such as `GetLogEvents` or `FilterLogEvents` need the corresponding KMS access. ([AWS Documentation][6])

---

# Verify the AWS role before configuring Splunk

From the Heavy Forwarder, or using the same instance profile:

```bash
aws sts assume-role \
  --role-arn arn:aws-us-gov:iam::<FIREWALL_ACCOUNT_ID>:role/SplunkNfwCloudWatchReadRole \
  --role-session-name splunk-nfw-test
```

Using the returned credentials:

```bash
aws logs describe-log-streams \
  --region us-gov-west-1 \
  --log-group-name "<ALERT_LOG_GROUP>" \
  --order-by LastEventTime \
  --descending \
  --max-items 5
```

Then retrieve one stream:

```bash
aws logs get-log-events \
  --region us-gov-west-1 \
  --log-group-name "<ALERT_LOG_GROUP>" \
  --log-stream-name "<LOG_STREAM_NAME>" \
  --limit 5
```

If these commands work using the same identity chain, Splunk should be able to read the logs.

---

# Verify data in Splunk

## Basic ingestion check

```spl
index=aws_network_firewall sourcetype=aws:cloudwatchlogs
| head 20
```

## Parse the JSON

Network Firewall alert and flow logs use a Suricata EVE-style JSON structure containing fields such as `firewall_name`, `availability_zone`, `event.src_ip`, `event.dest_ip`, `event.proto`, `event.alert.action`, and `event.verdict.action`. ([AWS Documentation][7])

```spl
index=aws_network_firewall sourcetype=aws:cloudwatchlogs
| spath
| table _time
        firewall_name
        availability_zone
        event.event_type
        event.src_ip
        event.src_port
        event.dest_ip
        event.dest_port
        event.proto
        event.alert.action
        event.verdict.action
        event.alert.signature
        event.alert.severity
```

## Show blocked traffic

```spl
index=aws_network_firewall sourcetype=aws:cloudwatchlogs
| spath
| eval disposition=lower(coalesce(
    'event.verdict.action',
    'event.alert.action'
  ))
| where disposition IN ("drop", "blocked", "reject", "rejected")
| table _time
        firewall_name
        availability_zone
        event.src_ip
        event.src_port
        event.dest_ip
        event.dest_port
        event.proto
        disposition
        event.alert.signature
        event.alert.signature_id
        event.alert.severity
| sort - _time
```

## Count events by type

```spl
index=aws_network_firewall sourcetype=aws:cloudwatchlogs
| spath
| stats count by firewall_name event.event_type
```

## Alert signatures

```spl
index=aws_network_firewall sourcetype=aws:cloudwatchlogs
| spath
| where isnotnull('event.alert.signature')
| stats count
        values(event.alert.action) AS actions
        values(event.alert.severity) AS severities
  by firewall_name event.alert.signature event.alert.signature_id
| sort - count
```

---

# Troubleshoot the Splunk input

Search the Heavy Forwarder’s internal logs:

```spl
index=_internal
(
    source=*splunk_ta_aws*
    OR source=*aws_cloudwatch_logs*
)
(
    "AccessDenied"
    OR "AssumeRole"
    OR "NoCredentials"
    OR "Throttl"
    OR "ResourceNotFound"
)
| table _time host source log_level message
| sort - _time
```

Common failures:

| Error                                 | Likely problem                                                          |
| ------------------------------------- | ----------------------------------------------------------------------- |
| `AccessDenied` on `sts:AssumeRole`    | Splunk base role policy or target trust policy                          |
| `AccessDenied` on `DescribeLogGroups` | Missing `Resource: "*"` permission                                      |
| `AccessDenied` on `GetLogEvents`      | Wrong log-group ARN or missing stream suffix                            |
| KMS access denied                     | CMK IAM/key policy does not allow reader role                           |
| Log group not shown                   | Wrong Region, incorrect GovCloud category or missing permission         |
| No data                               | Incorrect log-group name, `Only After` too recent or no firewall events |
| Duplicate events                      | Same log group configured in multiple enabled inputs                    |
| Slow or delayed ingestion             | CloudWatch API throttling or large flow-log volume                      |

---

# Recommended rollout

```mermaid
flowchart TD
    A["Confirm Heavy Forwarder<br/>and AWS add-on"] --> B["Create dedicated<br/>Splunk index"]
    B --> C["Register cross-account<br/>IAM role in Splunk"]
    C --> D["Create alert-log<br/>CloudWatch input"]
    D --> E["Validate STS and<br/>CloudWatch API access"]
    E --> F["Validate JSON fields<br/>and blocked-event searches"]
    F --> G{"Volume acceptable?"}
    G -->|"Yes"| H["Consider TLS logs"]
    G -->|"No / high volume"| I["Move production ingestion to<br/>CloudWatch → Firehose → HEC"]
    H --> J{"Need full flow logs?"}
    J -->|"Low volume"| K["Enable separate flow input"]
    J -->|"High volume"| I
```

## Bottom line

For the first integration:

1. Run the AWS CloudWatch Logs input on your **Heavy Forwarder**.
2. Reuse the existing Splunk AWS base identity.
3. Register a new cross-account role under **Configuration → IAM Role**.
4. Create **Custom Data Type → CloudWatch Logs**.
5. Start with the **Network Firewall alert log group**.
6. Use `aws:cloudwatchlogs` and a dedicated index.
7. Validate volume before enabling flow logs.
8. Plan Firehose-to-HEC for production-scale flow-log ingestion.

[1]: https://splunk.github.io/splunk-add-on-for-amazon-web-services/CloudWatchLogs/ "CloudWatch Log - Splunk Add-on for Amazon Web Services"
[2]: https://splunk.github.io/splunk-add-on-for-amazon-web-services/DistributedSplunk/?utm_source=chatgpt.com "Install in a distributed Splunk Enterprise deployment"
[3]: https://splunk.github.io/splunk-add-on-for-amazon-web-services/?utm_source=chatgpt.com "About the Add-on - Splunk Add-on for Amazon Web Services"
[4]: https://splunk.github.io/splunk-add-on-for-amazon-web-services/ManageAwsIAMRole/?utm_source=chatgpt.com "Manage AWS IAM roles - Splunk Add-on for Amazon Web Services"
[5]: https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging.html "Logging network traffic from AWS Network Firewall - AWS Network Firewall"
[6]: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/encrypt-log-data-kms.html "Encrypt log data in CloudWatch Logs using AWS Key Management Service - Amazon CloudWatch Logs"
[7]: https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging-contents.html "Contents of a AWS Network Firewall log - AWS Network Firewall"
