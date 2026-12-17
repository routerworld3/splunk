For Splunk Enterprise Security (ES), pick the ingestion path by **log source and security fidelity**, not a single one-size-fits-all method. Endpoint security logs that ESCU detections rely on should go through a **Universal Forwarder (UF)** to preserve native schemas. Logs that only exist in CloudWatch are best pulled privately from the **S3 archive** you already maintain. While Firehose → HEC is the cleanest AWS-native push, it is the hardest fit for AWS GovCloud/SCCA environments because the HEC endpoint must be reachable from the internet.

---

## Architecture & Data Paths

This diagram shows the end-to-end flow into a **1 Heavy Forwarder, 2 Indexer, 1 Search Head** Splunk Enterprise topology.

```mermaid
flowchart TB
  subgraph WL["Workload Accounts (VPC)"]
    direction TB
    EC2["EC2 / VMs (Win / Linux)"]
    APP["ECS / EKS / Lambda"]
    CWL["CloudWatch Logs"]
  end

  subgraph LA["Log Archive Account"]
    direction TB
    FHA["Firehose (Archive + Transform Lambda)"]
    S3[("S3 Archive (Partitioned)")]
    SQS["SQS (Event Notifications + DLQ)"]
    KDS["Kinesis Data Stream"]
    FHS["Firehose (Splunk Dest)"]
  end

  subgraph PUB["Public / Boundary (SCCA Exception)"]
    ALB["Public ALB (ACM Cert + Sticky Sessions)"]
  end

  subgraph SPL["Splunk Enterprise (Private VPC)"]
    direction TB
    HF["1x Heavy Forwarder (Splunk_TA_aws)<br/>Single Point of Failure"]
    HEC["HEC Endpoint"]

    subgraph IDX_LAYER["Indexer Layer (2x Indexers)"]
      direction LR
      IDX1["Indexer 1<br/>(Parse, Store, Replicate)"]
      IDX2["Indexer 2<br/>(Parse, Store, Replicate)"]
    end

    SH["1x Search Head (ES / ESCU)<br/>Search, Correlation, Dashboards"]
  end

  %% Endpoint Direct Path
  EC2 ==>|"Opt 1: UF (TLS S2S 9997 over TGW)<br/>Load-balanced to both Indexers"| IDX1
  EC2 ==>|"Opt 1: UF (TLS S2S 9997)"| IDX2
  EC2 -.->|"CW Agent (Ops logs only)"| CWL
  APP --> CWL

  %% Archive & Pull Paths
  CWL -->|"Sub Filter 1"| FHA --> S3
  S3 --> SQS ==>|"Opt 3: Private SQS-S3 Pull (VPC Endpoints)<br/>Batch / Replay"| HF
  CWL -.->|"Sub Filter 2 (Alt)"| KDS -.->|"Opt 4: Private Kinesis Pull (VPC Endpoint)<br/>Near-Real-Time"| HF

  %% Push Path
  CWL -.->|"Sub Filter 2"| FHS -.->|"Opt 2: Internet Push<br/>(IP Allowlist)"| ALB -.-> HEC
  HEC --> IDX1
  HEC --> IDX2

  %% Internal Splunk Routing
  HF ==>|"Index-Time Transforms<br/>(S2S 9997, Load Balanced)"| IDX1
  HF ==>|"Index-Time Transforms"| IDX2

  IDX1 <-->|"Data Replication<br/>(if Clustered)"| IDX2

  SH <-->|"Distributed Search (8089)<br/>CIM Data Models & ESCU"| IDX1
  SH <-->|"Distributed Search (8089)"| IDX2

```

---

## Splunk Architecture Components (1 HF, 2 Indexers, 1 SH)

### 1. Heavy Forwarder (1× HF)

The **Heavy Forwarder** is a full Splunk Enterprise instance dedicated to collecting, parsing, and forwarding data from AWS APIs and pull-based queues before it reaches the indexers.

* **What it does:**
* Runs the **Splunk Add-on for AWS (`Splunk_TA_aws`)** to poll SQS-based S3 queues (Security Lake and CloudWatch archive) and Kinesis Data Streams over private VPC endpoints.
* Performs **index-time parsing and metadata rewrites** (`props.conf` / `transforms.conf`), extracting `host`, `source`, and `sourcetype` from CloudWatch/S3 wrappers before forwarding.
* Load-balances processed data over TLS (TCP 9997) across both **Indexer 1** and **Indexer 2**.


* **Key points for your topology:**
* With **1 Heavy Forwarder**, all pull-based ingestion (Option 3, Option 4, and Security Lake) is a **single point of failure (SPOF)**. If the HF goes down, data queues safely in SQS/S3 (no data loss), but ingestion stops until it recovers.
* *Does not* handle Universal Forwarder (UF) traffic from EC2—those instances send directly to the Indexers to reduce latency and load on the HF.



### 2. Indexers (2× Indexers)

The **Indexers** are the storage and processing backbone of Splunk. They ingest raw/parsed event streams, compress and index them into searchable buckets, and respond to queries from the Search Head.

* **What they do:**
* Accept **S2S (TCP 9997)** traffic directly from EC2 Universal Forwarders and from the Heavy Forwarder.
* Apply field extractions, write raw data and inverted indexes (`tsidx` files) to disk, and manage data retention (Hot → Warm → Cold → Frozen).
* Build and maintain **CIM Data Model accelerations** (`Endpoint`, `Authentication`, `Change`, `Network_Traffic`) that power Splunk ES.


* **Key points for your topology:**
* Running **2 Indexers** doubles ingest throughput and search concurrency.
* **Clustering trade-off:** If configured as an **Indexer Cluster** (with a separate Cluster Manager) with `replication_factor = 2`, both indexers hold a full copy of every event—giving you high availability if one fails, but halving usable storage capacity. If configured as **non-clustered search peers**, you get 2× storage, but losing one indexer temporarily drops half your searchable data until it returns.



### 3. Search Head (1× SH)

The **Search Head** is the user interface, analytics engine, and orchestration layer where analysts run investigations and **Splunk Enterprise Security (ES)** executes detections.

* **What it does:**
* Hosts the Splunk Web UI, **Splunk ES**, **ESCU detection rules**, correlation searches, and dashboards.
* Dispatches searches in parallel (TCP 8089) to **both Indexers**, merges the results, and applies **search-time** field extractions, lookups (asset/identity tables), and Risk-Based Alerting (RBA) scoring.


* **Key points for your topology:**
* **1 Search Head** is clean and straightforward to manage for small-to-medium SOC teams (no Search Head Cluster / Deployer overhead).
* Because ES runs continuous scheduled correlation searches and data model acceleration checks, ensure the SH has sufficient CPU/RAM and **backs up its KV Store** regularly to S3. If it goes offline, ingestion continues unaffected on the HF and Indexers, but analysts lose the UI and alerting stops until it is restored.



### Component Summary Matrix

| Component | Count | Primary Role | Inbound / Outbound Ports | Failure Impact (Current Topology) |
| --- | --- | --- | --- | --- |
| **Heavy Forwarder** | 1 | Polls SQS/S3/Kinesis, parses CloudWatch metadata, forwards to Indexers | **Out:** 443 (AWS VPCe), 9997 (S2S to Indexers) | **High for pull logs:** CloudWatch/Security Lake ingest pauses (buffers in SQS/S3). UF logs unaffected. |
| **Indexers** | 2 | Ingests, indexes, stores data, accelerates CIM data models | **In:** 9997 (S2S), 8089 (from SH)<br>

<br>**Inter-node:** Replication port | **Low (clustered) / Medium (standalone):** Clustered keeps 100% data searchable on 1 node. |
| **Search Head** | 1 | Hosts ES/ESCU, runs correlation searches, dashboards, RBA | **In:** 8000/443 (UI)<br>

<br>**Out:** 8089 (to Indexers) | **Medium:** UI and alerting pause; **zero data loss** as HF and Indexers keep ingesting. |

---

## Data Format & Security Event Usability

When capturing logs for **security detections** (such as Splunk ESCU, correlation searches, and CIM data model acceleration), **raw data format and metadata integrity** matter as much as transport. If a pipeline alters the payload or strips context, detections silently fail.

### The Core Security Usability Requirements

To be usable in Splunk ES, every security event must preserve four attributes:

1. **Native Schema (Event Structure):** ESCU searches rely on Splunk Add-on field extractions (`Splunk_TA_windows`, `Splunk_TA_nix`). Windows events must arrive as raw XML (`XmlWinEventLog`), and Linux events must preserve key-value `auditd` formatting.
2. **Accurate `host` Attribution:** If a log passes through CloudWatch → Firehose → S3, Splunk defaults the `host` field to the Heavy Forwarder or Firehose metadata unless you extract the originating EC2/container hostname. Without accurate `host`, asset identity lookups and risk-based alerting (RBA) break.
3. **Granular `source` & `sourcetype`:** Correlation searches filter on exact sourcetypes (e.g., `XmlWinEventLog:Security`, `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`, `auditd`). Generic wrappers like `aws:cloudwatchlogs` hide events from ES data models (`Endpoint`, `Authentication`, `Change`).
4. **Envelope Integrity (Avoiding Double-Wrapping):** CloudWatch subscription filters deliver **gzipped JSON envelopes** containing arrays of events plus `owner`, `logGroup`, and `logStream`. Turning on AWS's "message extraction" strips the envelope to give you clean event text—but **permanently deletes `owner`, `logGroup`, and `logStream`**, losing the AWS account ID and workload context critical for incident response.

### Format Comparison by Ingestion Method

| Ingestion Path | Arrival Format in Splunk | Metadata Retention (`host`/`account`/`logGroup`) | Security Event Usability (ESCU / CIM) |
| --- | --- | --- | --- |
| **1. UF Direct** | Native raw (`XmlWinEventLog`, `auditd`) | **High:** UF natively stamps original `host`, `source`, and `sourcetype` | **Turnkey:** Works out of the box with all ESCU macros and CIM data models. |
| **2. Firehose → HEC** | Extracted message body (envelope stripped) | **Low (by default):** `owner`, `logGroup`, `logStream` are stripped unless you add a transform Lambda or 1 stream per sourcetype | **Requires rework:** Needs per-sourcetype streams or Lambda enrichment to remain usable. |
| **3. S3 Archive → SQS** | Gzipped JSON envelopes (or NDJSON if decompressed/transformed) | **High (if transformed to NDJSON):** Keeps AWS account ID + logGroup alongside the event body | **Requires index-time rewrite:** Needs `props.conf`/`transforms.conf` on the HF to unwrap and remap metadata. |
| **4. Kinesis → HF** | Gzipped JSON envelopes via `aws:cloudwatchlogs` | **Medium:** Envelope is present, requires HF parsing | **Requires index-time rewrite:** Same remapping rules as Option 3. |

---

## Ingestion Method Comparison

| # | Method | Latency | Network Path | ES / CIM Fit | Best For |
| --- | --- | --- | --- | --- | --- |
| **1** | **UF on instance → Indexers** | Seconds | Private S2S (TCP 9997, TLS) over TGW | **Works as-is** (`XmlWinEventLog` / `auditd`) | EC2 / VMs (Windows & Linux) |
| **2** | **Sub filter → Firehose → HEC** | Near-real-time | **Public HEC** + Firehose IP allowlist | Needs rework | Commercial regions / Splunk Cloud |
| **3** | **S3 archive → SQS → HF** | Minutes | **Private** (VPC endpoints for S3/SQS/STS) | Needs rework (HF index-time rewrite) | CloudWatch-only logs + historical replay |
| **4** | **Sub filter → Kinesis → HF** | Seconds to 1 min | **Private** (VPC endpoint) | Needs rework (`aws:cloudwatchlogs`) | CloudWatch-only logs needing sub-minute alerts |
| **5** | **Lambda in VPC → Private HEC** | Seconds | Private | Custom (whatever code emits) | Niche fallback if Options 2–4 are blocked |
| **6** | **TA CloudWatch Logs API input** | — | — | — | **Avoid** (severe AWS API rate limits) |

---

## Pros and Cons

### 1. Universal Forwarder (UF) Direct

* **Pros:** Zero normalization work (Windows, Sysmon, and Unix add-ons work unchanged); private TLS-encrypted forwarding with indexer acknowledgment; local checkpointing survives network outages without data loss; source-side blacklisting reduces Splunk license usage.
* **Cons:** Requires managing a second agent alongside the CloudWatch agent (AMI/SSM Distributor packaging, STIG/ATO, deployment server reachability); does not cover Lambda, Fargate, or managed services; autoscaling requires tag/hostname-based server classes; paying twice if you also send the same security logs to CloudWatch (trim the CW agent to operational logs only).

### 2. Firehose → HEC (Push)

* **Pros:** Serverless, autoscaling, built-in retries; enabling `AllEvents` S3 backup lets one stream feed both Splunk and the archive (one-way switch from `FailedEventsOnly`). Behaves identically in AWS GovCloud and commercial regions.
* **Cons (GovCloud / SCCA Blockers):**
* **Public HEC required:** AWS requires a Splunk deployment inside a VPC to have a public IP with Firehose IP ranges allowlisted (`18.253.138.192/26` US-East, `52.61.204.192/26` US-West). This creates an internet-facing SIEM ingest point requiring boundary and ATO exceptions.
* **Certificates:** Firehose requires a publicly trusted CA-signed cert matching the HEC DNS hostname. DoD PKI roots are not trusted, requiring an ACM public cert on an ALB/CLB with duration-based sticky sessions.
* **Lost metadata & limits:** Requires indexer acknowledgment, strips CloudWatch metadata on extraction, uses 1 of the 2 allowed subscription filters per log group, delivers at-least-once (occasional duplicates), and pauses delivery for up to 10 minutes on non-retryable errors (e.g., `AccessDenied`).



### 3. S3 Archive → SQS-based S3 (Pull)

* **Pros:** Zero change to log producers; **100% private** using VPC endpoint URLs for SQS, S3, and STS; matches the exact pattern already used for Amazon Security Lake; supports historical replay/backfill and dead-letter queues (DLQ); scales horizontally by adding Heavy Forwarders to the same SQS queue.
* **Cons:** Latency equals the Firehose buffer plus SQS poll interval (a few minutes—fine for typical hourly ESCU windows like `-70m` to `-10m`, but rules out sub-minute alerting). Raw Firehose concatenated gzip files can trip up the SQS-S3 input; mitigate this by turning on Firehose decompression, dynamic partitioning by log group, and a lightweight transform Lambda that writes single-line JSON (`{owner, logGroup, logStream, timestamp, message}`). Note that changing archive formats impacts other consumers and RMF retention documentation.

### 4. Kinesis Data Stream → Kinesis Input (Pull)

* **Pros:** Private and near-real-time; index-time logic is built directly into the modern `Splunk_TA_aws` (remove the legacy Firehose add-on if installed).
* **Cons:** Shard capacity planning and cost (~6 MB/s or ~500 GB/day per input); consumes the second subscription filter slot; stateful Heavy Forwarder; requires the same index-time metadata rewrite as Option 3.

### 5. Lambda → Private HEC

* **Pros:** Keeps HEC private with full control over `host`/`source`/`sourcetype` formatting.
* **Cons:** Custom code ownership (retries, concurrency, poison pills, DLQ) and an additional ATO review surface.

---

## Ensuring ES Fidelity for CloudWatch-Routed Logs

Whenever security logs pass through CloudWatch (Options 3 or 4), enforce these configurations before indexing:

* **Windows:** Configure the CloudWatch agent with `event_format: xml` (the default `text` format breaks XML-based ESCU detections). Apply index-time metadata rewrites on the Heavy Forwarder:

```ini
# props.conf (HF) - scope to the Windows log-group prefix
[source::s3://<archive-bucket>/cwl/windows/...]
TRANSFORMS-win = win_st, win_src, win_host

# transforms.conf
[win_st]
REGEX = <Event xmlns
FORMAT = sourcetype::XmlWinEventLog
DEST_KEY = MetaData:Sourcetype

[win_src]
REGEX = <Channel>([^<]+)</Channel>
FORMAT = source::XmlWinEventLog:$1
DEST_KEY = MetaData:Source

[win_host]
REGEX = <Computer>([^<]+)</Computer>
FORMAT = host::$1
DEST_KEY = MetaData:Host

```

*Note:* Splunk executes line-breaking and timestamp extraction under the **original** inbound sourcetype before these transforms run. Define `LINE_BREAKER` and `TIME_PREFIX` on the inbound stanza.

* **Linux (`auditd`):** Rewrite the sourcetype to `auditd` so the `linux_auditd` ESCU macro matches. Set `name_format = hostname` in `auditd.conf` so every record includes `node=<hostname>` in case CloudWatch envelope metadata is stripped.
* **Validation:** After ingestion, verify CIM mapping and `host` attribution with:
```spl
| tstats count from datamodel=Endpoint.Processes by sourcetype, host

```


Confirm `host` shows the originating EC2/endpoint hostnames—not the Heavy Forwarder's name.

---

## Recommended Path for Your Environment

1. **EC2 Windows/Linux security logs → Option 1 (UF Direct):** Send directly to both Indexers (TCP 9997) with load balancing enabled. It is the only path that guarantees turnkey ESCU/CIM fidelity with zero remapping.
2. **CloudWatch-only logs (Lambda, ECS, EKS, apps) → Option 3 (S3 Archive → SQS):** Pull via the Heavy Forwarder over private VPC endpoints, matching your existing Security Lake pattern. Partition by log group and use a lightweight transform Lambda to emit clean NDJSON with AWS metadata preserved. (Use **Option 4** only for workloads strictly requiring sub-minute alerting.)
3. **AWS service logs (CloudTrail, VPC Flow, Route 53) → Amazon Security Lake (`aws:asl`):** Keep these on your existing Security Lake pipeline.
4. **Eliminate the single point of failure:** Because all pull-based paths converge on **1 Heavy Forwarder**, adding a **second Heavy Forwarder** polling the same SQS queues is the highest-value resilience upgrade you can make next.
5. **Skip Option 2 (Firehose → HEC)** unless you migrate to Splunk Cloud or already maintain an approved internet-facing ingest boundary.

Sources:

* [Controlling access with Amazon Data Firehose: Accessing Splunk in VPC](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html#using-iam-splunk-vpc)
