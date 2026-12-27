Below is the updated **Microsoft Sentinel** architecture document with a cleaner, offline-portable **Mermaid integration diagram** showing the exact data flows, protocols, identity boundaries, and billing paths across Tenant A (Sentinel + Entra ID), Tenant B (MDE), and AWS.

---

### 1. End-to-End Integration Architecture (Mermaid)

```mermaid
flowchart TB
    %% Styling
    classDef free fill:#e6f4ea,stroke:#137333,stroke-width:2px,color:#0d5223
    classDef paid fill:#fef7e0,stroke:#b06000,stroke-width:2px,color:#6d3b00
    classDef sentinel fill:#e8f0fe,stroke:#1967d2,stroke-width:2px,color:#174ea6
    classDef archive fill:#f1f3f4,stroke:#5f6368,stroke-width:1px,color:#3c4043

    %% Tenant A
    subgraph TenantA ["TENANT A — Primary Entra ID & Sentinel"]
        Entra["Microsoft Entra ID<br/>(Sign-in / Audit Logs)"]:::free
        AzAct["Azure Activity Logs"]:::free
        
        subgraph SentBox ["Microsoft Sentinel (Defender Portal)"]
            Analytics["Analytics Tier<br/>(Real-time KQL, 90-day interactive)"]:::sentinel
            DataLake["Sentinel Data Lake Tier<br/>(6:1 Compression, Cold Hunting)"]:::archive
        end
    end

    %% Tenant B
    subgraph TenantB ["TENANT B — Separate MDE Tenant"]
        MDE["Microsoft Defender for Endpoint<br/>(Alerts, Incidents & Device Events)"]:::free
        MDE_EH["Azure Event Hub<br/>(Optional Stream Copy)"]:::paid
    end

    %% AWS Cloud
    subgraph AWS ["AWS / GovCloud Environment"]
        NativeAWS["AWS Native Sources<br/>CloudTrail · VPC Flow · Route 53<br/>WAF · Lambda · Security Hub"]
        SecLake["Amazon Security Lake<br/>(OCSF / Apache Parquet)"]:::paid
        NFW["AWS Network Firewall<br/>(ALERT Logs Only)"]:::paid
        RawS3["Amazon S3 Archive<br/>(Bulk FLOW / Raw Logs)"]:::archive
        Athena["Amazon Athena<br/>(Ad-hoc SQL Hunting)"]:::archive
        SQS["Amazon SQS Queue<br/>(Object Notifications)"]
        IAM["Cross-Account IAM Role<br/>+ OIDC / External ID"]
    end

    %% OS Hosts
    subgraph Hosts ["Windows & Linux Servers"]
        OS["Windows (Event Logs / Sysmon)<br/>Linux (auditd / syslog)"]:::paid
        AMA["Azure Arc + AMA<br/>(DCR Host-Level Filtering)"]
    end

    %% Connections - Free Tenant A
    Entra -->|"Native Connector<br/>($0 / E5 Grant)"| Analytics
    AzAct -->|"Native Connector<br/>($0 Ingest)"| Analytics

    %% Connections - Cross-Tenant MDE
    MDE <-->|"Option A (Recommended):<br/>Defender Multitenant Mgmt<br/>+ Azure Lighthouse / workspace() KQL<br/>($0 Duplicate Ingest)"| Analytics
    MDE -.->|"Option B (If Copy Required):<br/>Streaming Export"| MDE_EH
    MDE_EH -.->|"Event Hub -> Function<br/>(Billable Ingest)"| Analytics

    %% Connections - AWS
    NativeAWS --> SecLake
    SecLake -->|"Bulk / Raw Retention"| RawS3
    NFW -->|"FLOW Logs Stay in S3"| RawS3
    RawS3 --- Athena
    SecLake -->|"Batch Written"| SQS
    NFW -->|"ALERT Batch Written"| SQS
    SQS -->|"AWS S3 Connector<br/>(HTTPS 443 Pull)"| Analytics
    IAM -.->|"Authorizes Read"| SecLake

    %% Connections - OS
    OS --> AMA
    AMA -->|"Filtered Events<br/>(HTTPS 443)"| Analytics

    %% Internal Tiering
    Analytics -->|"Archive > 90 Days"| DataLake

```

> **Color Legend:**
> * **Green (`$0` / Grant-covered):** Entra ID, Azure Activity, and MDE (via cross-tenant Lighthouse/MTO without duplicating raw events).
> * **Amber (Billable Ingest):** Amazon Security Lake, AWS Network Firewall `ALERT` logs, and DCR-filtered Windows/Linux OS logs.
> * **Gray (Low-Cost Archive / External):** Raw S3 `FLOW` logs (queried via Athena) and Sentinel Data Lake tier (cold storage beyond 90 days).
> 
> 

---

### 2. Integration Details by Source

| Source | Tenant / Boundary | Connector & Auth Mechanism | Filtering / Cost Control |
| --- | --- | --- | --- |
| **Microsoft Entra ID** | Tenant A (Same) | Native Entra ID Data Connector | Covered by M365 E5/A5/F5/G5 grant (up to 5 MB/user/day) |
| **Azure Activity Logs** | Tenant A (Same) | Native Azure Activity Connector | **$0 ingest** |
| **Microsoft MDE (Option A)** | Tenant B (Separate) | **Defender Multitenant Mgmt + Azure Lighthouse** | **$0 duplicate ingest** — analysts query Tenant B via `workspace()` KQL |
| **Microsoft MDE (Option B)** | Tenant B (Separate) | Event Hub streaming export → Azure Function | Only use if compliance mandates a physical copy inside Tenant A (billable) |
| **Amazon Security Lake** | AWS | AWS S3 Data Connector (**OIDC / Cross-Account IAM + SQS**) | Select only high-value OCSF sources; keep raw archives in S3 for Athena |
| **AWS Network Firewall** | AWS | AWS S3 Data Connector (**S3 + SQS**) | Route **`ALERT` logs only** to Sentinel; leave bulk `FLOW` logs in S3 |
| **Windows & Linux OS** | Servers / EC2 | **Azure Arc + Azure Monitor Agent (AMA)** | Apply **Data Collection Rules (DCRs)** on host to drop noisy Event IDs pre-ingest |

---

### 3. Microsoft Sentinel Cost Estimate (2026 East US List Rates)

Microsoft Sentinel uses **simplified single-meter pricing** (Log Analytics + Sentinel combined):

* **Pay-As-You-Go (PAYG):** **$4.30 / GB** (90-day interactive retention included).
* **50 GB/day Commitment Tier (Promo Preview):** **$161.25 / day** (**$3.23 / GB** effective).
* **100 GB/day Commitment Tier:** **$296.00 / day** (**$2.96 / GB** effective — **31% discount** vs. PAYG).
* **Sentinel Data Lake Tier (Cold Storage):** 6:1 compression at **$0.05/GB ingest**, **$0.10/GB processing**, **$0.026/GB/mo storage**, and **$0.005/GB query**.

#### Workload Sizing (100 GB/day Total, 1,000 Endpoints)

| Log Source | Est. Daily Volume | Billable in Sentinel? | Annual Cost (100 GB Commit @ $2.96/GB) |
| --- | --- | --- | --- |
| **Microsoft Entra ID** (Tenant A) | Included | **Free** (E5/G5 grant) | **$0 / yr** |
| **Microsoft MDE** (Tenant B — Option A) | 15 GB/day | **Free** (Cross-tenant KQL) | **$0 / yr** *(vs. ~$16.2k/yr if copied to Tenant A)* |
| **Amazon Security Lake** (Filtered) | 40 GB/day | Billable | **~$43,216 / yr** |
| **AWS Network Firewall** (`ALERT` only) | 10 GB/day | Billable | **~$10,804 / yr** |
| **Windows & Linux OS Logs** (DCR-filtered) | 35 GB/day | Billable | **~$37,814 / yr** |
| **Total Billable Ingest** | **85 GB/day** | *(Fits in 100 GB Commit)* | **~$91,834 / yr** *(or **$108,040 / yr** flat for full 100 GB/day commit)* |

---

### 4. Side-by-Side Comparison: Microsoft Sentinel vs. CrowdStrike NG-SIEM (Keeping MDE)

| Metric | **CrowdStrike Falcon NG-SIEM** (List) | **Microsoft Sentinel** (East US List) |
| --- | --- | --- |
| **Annual License Cost (100 GB/day)** | **~$217,175 / yr** ($5.95/GB PAYG) | **~$91,834 – $108,040 / yr** (100 GB Commit @ $2.96/GB) |
| **Included Retention** | 13 months included | 90 days interactive (13-mo uses Data Lake/Archive add-on) |
| **Entra ID & Azure Logs** | Billed as third-party GB/day | **Free** (E5/G5 grant & Azure Activity logs) |
| **Cross-Tenant MDE Integration** | Native MDE connector (**billed per GB/day**) | **Defender Multitenant Mgmt + Lighthouse** (no duplicate ingest) |
| **OS Log Filtering** | Upstream Onum / Cribl / LogScale Collector | Built-in **Azure Arc + AMA Data Collection Rules (DCRs)** |
