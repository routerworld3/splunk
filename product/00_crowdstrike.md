 you can modernize your SOC on **CrowdStrike Falcon Next-Gen SIEM** without ripping out MDE. As of **March 2026**, CrowdStrike natively ingests and correlates Microsoft Defender for Endpoint telemetry directly inside Next-Gen SIEM.

Below is the complete end-to-end architecture for your sources (Security Lake, AWS Network Firewall, OS Logs, and MDE), followed by a side-by-side cost estimate comparing **Scenario A (Keeping MDE)** vs. **Scenario B (Adding CrowdStrike Falcon EDR)**.

---

### 1. End-to-End Architecture

```text
  [1. AWS NATIVE SOURCES]
  CloudTrail, VPC Flow, Route 53,
  WAF, Lambda, Security Hub (GuardDuty/Inspector)
         │
         ▼
  ┌──────────────────────────┐        ┌──────────────────────────┐
  │   Amazon Security Lake   │───────▶│  Amazon S3 (Raw Archive) │
  │  (OCSF / Parquet + SQS)  │        │  Query via Amazon Athena │
  └────────────┬─────────────┘        └──────────────────────────┘
               │ (Cross-Account IAM + SQS)
               ▼
  [2. NON-NATIVE AWS]
  AWS Network Firewall ──▶ S3 (ALERT logs only; FLOW stays in S3) ──▶ SQS
               │
               ▼
  [3. OS & IDENTITY LOGS]
  Windows (Event Logs/Sysmon) ──▶ Falcon LogScale Collector (HTTPS 443)
  Linux (systemd/auditd/Syslog) ─▶ Falcon LogScale Collector (HTTPS 443)
  Azure / Entra ID ──────────────▶ Event Hub ──▶ Blob Checkpoint
               │
               ▼
  [4. ENDPOINT TELEMETRY (Choose One)]
  • Option A (Mandated): Microsoft MDE ──▶ Native MDE Connector (Third-Party Ingest)
  • Option B (Hybrid/Add): CrowdStrike Falcon Sensor ──▶ Native Falcon Cloud ($0 Ingest)
               │
               ▼
  ┌──────────────────────────────────────────────────────────────┐
  │            CrowdStrike Falcon Next-Gen SIEM (SaaS)           │
  │  • Falcon Onum / Upstream Filtering (drops noise pre-ingest) │
  │  • Normalizes all sources to CrowdStrike Parsing Std (CPS)   │
  │  • CQL Correlation, Falcon Fusion SOAR, AI Triage & Case Mgmt│
  └──────────────────────────────────────────────────────────────┘

```

#### How Each Layer Connects

* **Amazon Security Lake (Native AWS):** Configured as an official **Security Lake Subscriber** using the **Amazon Security Lake Data Connector**. Security Lake writes OCSF Parquet batches to S3 and notifies an **Amazon SQS queue**; CrowdStrike polls SQS, reads the Parquet files via a cross-account IAM Role + External ID, and maps OCSF → **CrowdStrike Parsing Standard (CPS)**.
* **AWS Network Firewall:** Logs directly to an **S3 bucket** with SQS notifications via the **AWS Network Firewall Data Connector**. *Best practice:* Route only `ALERT` logs to CrowdStrike to keep third-party ingest costs low, while retaining full `FLOW` logs in S3 for ad-hoc Athena queries.
* **Windows & Linux OS Logs:** Deploy the lightweight **Falcon LogScale Collector** on servers (or a central Windows Event Forwarding / Syslog collector). It supports Windows Event Logs, Linux `systemd` journals, file tailing (`/var/log/audit`), TLS-encrypted Syslog, and centralized **Fleet Management** over HTTPS (port 443).
* **Microsoft Defender for Endpoint (MDE):** Uses CrowdStrike's **native MDE third-party EDR integration** (released March 2026) to stream endpoint alerts and telemetry directly into Next-Gen SIEM without deploying a second endpoint agent.

---

### 2. Cost Model & Assumptions (2026 List Rates)

CrowdStrike publishes the following reference pricing for 2026:

* **Third-Party Data Ingest (AWS Marketplace Pay-As-You-Go):** **$5.95 / GB** ($0.00595/MB), which includes **13 months of retention**. Annualized for 1 GB/day sustained, that is **$2,171.75 per GB/day per year**. *(Note: Negotiated annual enterprise/Falcon Flex commits typically discount below list.)*
* **CrowdStrike Falcon Enterprise (EDR / Insight XDR):** **$184.99 / device / year** list price (includes Falcon Prevent, Insight XDR, Threat Intel, and OverWatch threat hunting).
* **Included Benefit with Falcon Insight XDR:** **$0 ingest fee** for all native Falcon endpoint telemetry **+** **10 GB/day of free third-party log ingestion** (7-day search retention included; extended retention is priced separately if needed).

#### Illustrative Example Sizing (100 GB/day Total Filtered Log Volume, 1,000 Endpoints)

Assuming upstream filtering (keeping raw VPC Flow/Network Firewall `FLOW` logs in S3/Athena and sending only security-relevant events):

| Log Source | Est. Daily Volume (After Filtering) | Annual Cost @ $5.95/GB List (13-mo retention) |
| --- | --- | --- |
| **Amazon Security Lake** (CloudTrail, Security Hub, WAF, filtered VPC/Route53, Lambda) | 40 GB/day | ~$86,870 / yr |
| **AWS Network Firewall** (`ALERT` logs only) | 10 GB/day | ~$21,718 / yr |
| **Windows & Linux OS Logs** (Event Logs, Sysmon, `auditd`) | 35 GB/day | ~$76,011 / yr |
| **Microsoft MDE Alerts & Telemetry** (Mandated EDR) | 15 GB/day | ~$32,576 / yr |
| **Total Third-Party Ingest** | **100 GB/day** | **~$217,175 / yr** |

---

### 3. Cost Comparison: Keeping MDE vs. Adding CrowdStrike EDR

Using the same **1,000 endpoints** and **100 GB/day** workload above:

| Cost Line Item | **Scenario A: Keep Microsoft MDE Only** (Current Mandate) | **Scenario B: Add CrowdStrike Falcon Enterprise (EDR)** |
| --- | --- | --- |
| **Third-Party Log Ingest** (Security Lake + NetFW + OS) | **$184,599 / yr** (85 GB/day) | **$162,881 / yr** (75 GB/day billed; **10 GB/day free** w/ Insight XDR) |
| **Endpoint Telemetry Ingest** | **$32,576 / yr** (15 GB/day MDE third-party ingest) | **$0 / yr** (Native Falcon telemetry is free) |
| **CrowdStrike Endpoint License** (1,000 devices) | **$0 / yr** (Using existing MDE) | **$184,990 / yr** (Falcon Enterprise @ $184.99/device) |
| **Total Estimated Annual Spend (List)** | **~$217,175 / yr** | **~$347,871 / yr** *(excl. existing MDE cost)* |

#### Key Takeaway on the Economics

* **While MDE is mandated (Scenario A):** Next-Gen SIEM alone costs **~$217k/yr at list** for 100 GB/day (and you avoid paying double for endpoint licensing).
* **If you ever replace MDE with CrowdStrike (Scenario B):** You immediately save **~$54k/yr** on SIEM ingest ($32.5k from eliminating MDE ingest + $21.7k from the 10 GB/day free third-party tier). In a *direct replacement* (retiring MDE license costs rather than running both), that ingest savings offsets a meaningful chunk of the Falcon Enterprise license.
* **Pro Tip to Lower Either Scenario:** Putting an upstream pipeline (like **Falcon Onum**, Cribl Stream, or an OpenTelemetry Collector) in front of Next-Gen SIEM to strip verbose JSON fields and drop duplicate benign events typically cuts third-party ingest volume by **50%–70%**, dropping a 100 GB/day list bill from **~$217k/yr** down toward **~$65k–$108k/yr**.
