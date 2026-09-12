**For GCC High, I recommend the custom Lambda collector, especially if the destination is AWS GovCloud.** Both solutions pull logs from Microsoft Graph, but the native connector has two support questions:

* AWS’s published CloudWatch pipelines region list excludes GovCloud.
* The native Entra connector documentation does **not document a GCC High cloud selector or endpoint override**. Its GCC High compatibility therefore remains unverified—even in AWS Commercial. My earlier answer needed this qualification. ([Amazon CloudWatch][1])

**GCC High endpoints**

| Purpose                                 | Endpoint                           |
| --------------------------------------- | ---------------------------------- |
| Register the collector application      | `https://portal.azure.us`          |
| Authenticate the collector              | `https://login.microsoftonline.us` |
| Read Entra logs through Microsoft Graph | `https://graph.microsoft.us`       |

GCC High requires these government endpoints; commercial Graph tokens and endpoints are not interchangeable with them. ([Microsoft Learn][2])

**Solution 1 — Native CloudWatch pipeline**

AWS operates the collector. You configure the Entra application, credentials, pipeline, and destination log group.

The diagram shows the general mechanism; **it is not confirmation of GCC High support**.

```mermaid
sequenceDiagram
    participant S as AWS Secrets Manager
    participant P as CloudWatch Pipeline
    participant E as Entra Token Service
    participant G as Microsoft Graph
    participant C as CloudWatch Logs

    P->>S: Read application credentials
    S-->>P: Client ID and secret
    P->>E: Authenticate application
    E-->>P: Access token
    P->>G: Request logs using token
    G-->>P: Log records
    P->>P: Process records
    P->>C: Write collected logs
```

1. **Create an Entra application.** This gives the collector its own identity and permissions to read logs.
2. **Store its credentials in Secrets Manager.** Configure the pipeline with the tenant ID and secret reference.
3. **AWS authenticates and retrieves logs.** The connector supports sign-in, directory audit, and provisioning logs.
4. **The pipeline writes to CloudWatch Logs.** Processing can standardize supported events into OCSF for analysis. AWS documents P1 or P2 licensing and the permissions `AuditLog.Read.All` and `Directory.Read.All` for its connector. ([Amazon CloudWatch][3])

**Who maintains what?** AWS maintains the collection service. Your team maintains application permissions, credential rotation, destination retention, and collection monitoring.

For your GCC High tenant, this option requires confirmation that the connector can use both government endpoints, plus availability in the destination AWS region.

**Solution 2 — Scheduled Lambda collector**

Your team operates a small collector in AWS. Its configuration explicitly uses GCC High authentication and Graph endpoints.

```mermaid
flowchart TD
    subgraph AWS["AWS destination account"]
        T["EventBridge schedule"] -->|"Invoke every 5 minutes"| L["Lambda collector"]
        S["Secrets Manager"] -->|"Application credential"| L
        D["DynamoDB checkpoint"] -->|"Last completed collection"| L
        L -->|"Write Entra events"| C["CloudWatch Logs"]
        L -->|"Save progress after delivery"| D
    end

    subgraph GCC["Microsoft GCC High"]
        E["Entra token service"]
        G["Microsoft Graph log APIs"]
    end

    L -->|"1. Authenticate over HTTPS"| E
    E -->|"2. Return access token"| L
    L -->|"3. Request logs with token"| G
    G -->|"4. Return JSON records"| L
```

This is a proposed architecture; the five-minute interval is configurable.

| Step | What happens                                                | Purpose                                               |
| ---- | ----------------------------------------------------------- | ----------------------------------------------------- |
| 1    | EventBridge invokes Lambda.                                 | Start collection on a schedule.                       |
| 2    | Lambda reads its credential and saved checkpoint.           | Identify the application and the period to collect.   |
| 3    | Lambda requests an Entra access token.                      | Authenticate as the collector application.            |
| 4    | Lambda calls GCC High Graph APIs.                           | Retrieve sign-in and directory audit events.          |
| 5    | Lambda follows pagination and writes records to CloudWatch. | Deliver all available records in the selected window. |
| 6    | Lambda saves its checkpoint after successful delivery.      | Resume collection on the next run.                    |

The key requests are:

| Operation             | GCC High request                                                      |
| --------------------- | --------------------------------------------------------------------- |
| Obtain token          | `POST https://login.microsoftonline.us/<tenant-id>/oauth2/v2.0/token` |
| Requested token scope | `https://graph.microsoft.us/.default`                                 |
| Read sign-ins         | `GET https://graph.microsoft.us/v1.0/auditLogs/signIns`               |
| Read directory audits | `GET https://graph.microsoft.us/v1.0/auditLogs/directoryAudits`       |

This uses **OAuth 2.0 client credentials**: the application authenticates using a secret or certificate, without an interactive user login. Microsoft documents both log APIs as available in US Government L4, which corresponds to GCC High. ([Microsoft Learn][2])

For this custom collector:

* Grant the **application permission** `AuditLog.Read.All` with administrator consent for sign-in and directory audit collection.
* If you need the **individual Conditional Access policies applied to a sign-in**, add an appropriate permission such as `Policy.Read.ConditionalAccess`; otherwise that policy detail can be omitted from the response.
* Add broader directory permissions only if the collector also needs directory enrichment. ([Microsoft Learn][4])

For reliable collection, I would include overlapping collection windows for delayed events, event-ID handling for duplicates, retries for throttling, and an alarm when collection stops progressing. Keep the original event timestamp and tenant ID in every record.

**Network and authentication responsibilities**

For the Lambda design, allow outbound HTTPS on TCP 443 to the two GCC High endpoints. If using a centrally inspected AWS network, place Lambda in private subnets and route those Microsoft requests through the approved inspection and egress path. Access CloudWatch Logs and Secrets Manager through AWS VPC endpoints where configured.

There are two separate identities:

| Identity                                  | What it authorizes                                                        |
| ----------------------------------------- | ------------------------------------------------------------------------- |
| **Entra application / service principal** | Reading the GCC High tenant’s logs through Graph                          |
| **Lambda execution IAM role**             | Reading the AWS secret, updating checkpoints, and writing CloudWatch logs |

The AWS collector initiates the requests. Microsoft returns the logs over those HTTPS connections; **no inbound listener in AWS is needed for collection**.

**Comparison**

| Consideration        | Native pipeline                           | Custom Lambda                                  |
| -------------------- | ----------------------------------------- | ---------------------------------------------- |
| Collector operator   | AWS                                       | Your team                                      |
| GCC High endpoints   | Not documented in connector configuration | Explicitly configured                          |
| AWS GovCloud         | Not in published pipeline region list     | Proposed deployment target                     |
| Collection behavior  | Connector-defined                         | You control windows, retries, and fields       |
| Maintenance          | Lower                                     | Code, credentials, and collection monitoring   |
| Fit for your request | Requires support verification             | **Recommended design for GCC High → GovCloud** |

[1]: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-pipelines.html?utm_source=chatgpt.com "CloudWatch pipelines"
[2]: https://learn.microsoft.com/en-us/graph/deployments?utm_source=chatgpt.com "Microsoft Graph national cloud deployments - Microsoft Graph"
[3]: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/entraid-source-setup.html?utm_source=chatgpt.com "Source configuration for Microsoft Entra ID"
[4]: https://learn.microsoft.com/en-us/graph/api/signin-list?view=graph-rest-1.0&utm_source=chatgpt.com "List signIns - Microsoft Graph v1.0"
