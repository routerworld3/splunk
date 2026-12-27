# Splunk IL5 SaaS
https://help.splunk.com/en/data-management/splunk-validated-architectures/splunk-cloud-platform/splunk-cloud-platform-il5#ariaid-title4

**Splunk Cloud Platform IL5** is a specialized, single-tenant SaaS deployment (`splunkcloud.mil`) hosted in AWS GovCloud (US-East or US-West) and authorized for U.S. Department of Defense (DoD) Impact Level 5 workloads. Rather than acting like a drop-in extension of your own AWS GovCloud accounts, it sits inside a strict **DISA BCAP-routed compliance boundary**, which changes both how it is integrated and which features work.

---

### 1. How Splunk IL5 SaaS Differs from Standard SaaS & Self-Managed Splunk

* **Authorization & Domain Isolation:** Standard commercial Splunk Cloud runs on commercial regions, while federal/government tiers isolate into separate domains—**IL5** uses `splunkcloud.mil` (distinct from `splunkcloudfed.com` for FedRAMP High and `splunkcloudgc.com` for FedRAMP Moderate).
* **Mandatory Traffic Pathing (DISA BCAP):** Splunk’s IL5 Provisional Authorization to Operate (P-ATO) expects traffic from customer environments to traverse **NIPRNet** and **DISA BCAPs** (located in Central and West) before reaching the Splunk Cloud Platform IL5 environment—even if you select AWS GovCloud East or West for the stack. Other DoD component BCAPs generally cannot route directly to the service in place of DISA’s BCAP.
* **Operations & Control Trade-Offs:** Like Splunk Cloud in general, you do not get direct OS/CLI access to the underlying nodes. In IL5 specifically, expect tighter platform guardrails—for example, **self-service IP allow-list configuration is not supported**.
* **Feature & Connectivity Constraints:** Outbound internet access is heavily restricted (limited 443 egress for approved platform needs like Splunkbase/threat intel updates), and several capabilities can be impacted or require workarounds—including **alert actions**, **ES Adaptive Responses**, **UBA**, **scripted inputs**, **LDAP/SAML authentication**, **Federated Search** from Cloud to Enterprise, and **email delivery**.

---

### 2. Integrating Splunk IL5 SaaS with an Existing AWS GovCloud Footprint

Treat integration as **boundary-to-boundary engineering** rather than assuming native cross-VPC parity with your own GovCloud accounts:

1. **Network & Ingress Pathing:**
* Align VPC/transit routing, firewall/proxy egress rules, and NIPRNet/BCAP paths so forwarders and collectors can reach the `splunkcloud.mil` ingestion endpoints under the approved allow-listing process.
* Keep in mind that if you also pull logs from external CSPs or SaaS tools, Splunk recommends a **customer-managed collection tier** inside your own environment to normalize and forward data over established channels rather than relying on direct SaaS-to-IL5 pulls.


2. **Telemetry & Log Ingestion from GovCloud:**
* Use **Universal/Heavy Forwarders** or **Inputs Data Manager (IDM)** patterns where supported to ship OS, app, and network telemetry, plus HTTP-based token-authenticated collection where applicable.
* For AWS native/security lake data, check contract/add-on eligibility carefully: features like **Federated Analytics for Amazon Security Lake** and **Federated Search for Amazon S3** are documented for Splunk Cloud Platform on AWS (with add-on/compatibility caveats depending on deployment tier), so validate IL5-specific enablement during design.


3. **Identity, Keys & Governance:**
* Verify SAML/SSO and directory integration constraints early (since authentication flows are listed among areas that can be impacted in IL5).
* Note encryption defaults: for DoD IL5 on Splunk Cloud Platform, encryption is enabled by default with Splunk managing and rotating keys on your behalf (rather than arbitrary self-managed KMS parity everywhere).


4. **Active Response & SOAR Placement:**
* Because outbound/adaptive actions from an IL5 SaaS boundary can be constrained, many GovCloud teams keep **orchestration/execution runners** or sensitive API integrations inside their own authorized enclave where needed, while using Splunk for correlation, detection, and case tracking.

### 2 
**Yes—in real-world enterprise architectures (outside of IL5), teams commonly use *both* together** precisely because Amazon Security Lake does not cover every log source out of the box.

Both features share the same goal—eliminating the cost and latency of ingesting or "rehydrating" massive log volumes just to search them—but they solve different halves of the problem:

---

### 1. Federated Search for Amazon S3 (FS-S3)

FS-S3 lets you run Splunk searches (`sdselect`) directly against raw, compressed, or structured files sitting at rest in standard **Amazon S3 buckets** (using AWS Glue tables) without ingesting the data into Splunk.

* **Why you need it alongside Security Lake:** Security Lake natively normalizes AWS sources (CloudTrail, VPC Flow Logs, Route 53, Security Hub, etc.), but it **does not** automatically convert arbitrary third-party, legacy, or custom application logs into OCSF. For those custom sources, teams land them in regular S3 buckets and use FS-S3 to query them in place.
* **Key Real-World Benefits:**
* **Zero-Rehydration Investigations:** Run ad-hoc incident response or compliance searches across multi-year S3 archives immediately—no waiting hours to restore data from cold archives or paying double for storage.
* **Cost-Optimized Tiering & PII Masking:** Route verbose, noisy logs (or unmasked PII data) directly to S3 via Edge Processor or Ingest Actions, while sending only masked or high-value summary events into Splunk for real-time alerting.
* **Data Exploration Before Buying Ingest:** Preview and run statistics on new S3 datasets to measure their value before committing Splunk ingest capacity (GB/day or SVCs) to them.
* **Dynamic Enrichment:** Pull contextual lookup data straight out of S3 to enrich active Splunk searches.



---

### 2. Federated Analytics for Amazon Security Lake

Federated Analytics is specifically built to connect Splunk Cloud Platform / Enterprise Security (ES) directly to **Amazon Security Lake** (where AWS data is pre-normalized into OCSF/Parquet/Iceberg format).

* **Why it goes beyond FS-S3:** Instead of only running ad-hoc *remote queries* (`sdselect`), Federated Analytics pairs federated search with **dynamic, selective ingestion**—letting you stream only high-value subsets from Security Lake into specialized Splunk "Data Lake indexes" for continuous, real-time detection and correlation in Splunk ES.
* **Key Real-World Benefits:**
* **Selective Real-Time Detection:** Pull only the high-priority Security Lake events (e.g., critical findings, specific IAM actions) into Splunk for real-time correlation while leaving bulky, low-value logs in S3.
* **Unified OCSF Visibility:** Threat hunters can pivot seamlessly between local Splunk indexes and remote Security Lake tables from a single Splunk interface—no jumping into AWS Athena consoles.
* **No Custom OCSF Pipeline Tax for AWS Logs:** Security Lake handles normalization for native AWS sources automatically, and Federated Analytics consumes that structured schema directly without extra parsing overhead.



---

### Side-by-Side: Why Both Matter in Practice

| Dimension | **Federated Search for Amazon S3** | **Federated Analytics for Amazon Security Lake** |
| --- | --- | --- |
| **Target Data** | Any raw/custom logs in S3 (non-OCSF, legacy apps, Edge Processor archives) | Pre-normalized **OCSF** data stored in Amazon Security Lake |
| **Primary Workflow** | Read-only **in-place** ad-hoc search, compliance audits, and scheduled reports | Hybrid: **in-place** threat hunting **+** **selective streaming** into Splunk for real-time ES correlation |
| **Core Problem Solved** | Covers the non-AWS and custom sources Security Lake misses | Eliminates manual ingestion/parsing overhead for native AWS security logs |
| **Cost Lever** | Avoids paying Splunk ingest fees for infrequently queried archives | Reduces ingest to only high-value security subsets while keeping the full lake searchable |

In short: if you can run commercial Splunk Cloud, **Federated Analytics** handles your normalized AWS Security Lake backbone, while **FS-S3** fills the gap for everything else—raw firewall logs, custom app dumps, and masked compliance archives—so your SOC doesn't have to pay to ingest every byte twice just to maintain visibility.

*(In **IL5 GovCloud**, where neither feature is permitted, teams typically approximate this same split by forwarding only high-value subsets into Splunk IL5 while keeping full raw archives in S3 / Security Lake and using **Amazon Athena** inside their own GovCloud enclave for ad-hoc deep-dive hunting.)*


---

### 3. Practical Architecture Check Before Buying

* **Confirm App/Add-On IL5 Validation:** Not every Splunkbase TA or SOAR connector is cleared for IL5; inventory your GovCloud log sources first.
* **Map Active Response Dependencies:** Test whether your ES playbooks/adaptive responses need direct reachability into GovCloud control planes.
* **Compare Self-Managed GovCloud vs. IL5 SaaS:** If you need unrestricted custom connectors, local CLI/automation hooks, or bespoke S3/Security Lake query patterns without BCAP friction, compare **Splunk Enterprise on EC2 in AWS GovCloud** (full control, higher ops burden) against **Splunk Cloud Platform IL5** (managed P-ATO boundary, stricter feature limits).


**No—neither feature is enabled for Splunk Cloud Platform IL5.** Both **Federated Search for Amazon S3** and **Federated Analytics for Amazon Security Lake** are explicitly unsupported on DoD IL5 deployments (as well as FedRAMP Moderate and FedRAMP High).

### Why They Aren't Allowed in IL5

Per Splunk’s official Cloud Platform documentation, Federated Search for Amazon S3 carries this hard restriction:

> *"Federated Search for Amazon S3 does not support the following kinds of Splunk Cloud Platform deployments: Deployments in Google Cloud and Microsoft Azure regions. FedRAMP Moderate, FedRAMP High, and DoD IL5 deployments."*

Because **Federated Analytics for Amazon Security Lake** relies on the same underlying cross-account S3 / AWS Glue / Lake Formation federated query architecture (sharing the same Data Scan Unit [DSU] capacity pool), it shares the same government-tier restriction. Splunk’s IL5 Provisional Authorization to Operate (P-ATO) requires traffic to stay inside the `splunkcloud.mil` compliance boundary and traverse **DISA BCAPs**, which prevents Splunk Cloud IL5 from making direct, ad-hoc cross-account AWS Glue/Lake Formation queries into your GovCloud S3 buckets.

### Workarounds for Getting S3 / Security Lake Data into Splunk IL5

Since you cannot query Amazon S3 or Security Lake *in place* from Splunk IL5, you have to use an **ingestion (push/pull)** pattern instead:

1. **AWS Add-on for Splunk (Pull via GovCloud Heavy Forwarder / IDM):**
* Run a customer-managed **Heavy Forwarder** inside your own AWS GovCloud VPC that has IAM permissions to read from your S3 buckets or Security Lake SQS/S3 queues, then forward the normalized events over the approved NIPRNet/BCAP path into `splunkcloud.mil`.


2. **Amazon Data Firehose → Splunk HEC (Push):**
* Route CloudTrail, VPC Flow Logs, or Security Lake event streams through **Amazon Data Firehose** targeting Splunk’s **HTTP Event Collector (HEC)** endpoint. (Check with your Splunk IL5 account team first to confirm HEC routing/allow-listing paths through DISA BCAP match your mission enclave’s ATO.)


3. **Selective Filtering Before Ingest:**
* Because you will be paying to *ingest* these logs rather than scanning them remotely on S3, use a **Heavy Forwarder** or **OpenTelemetry (OTel) Collector / Edge Processor** in your GovCloud account to filter out noisy/low-value events and send only security-relevant telemetry to Splunk IL5—while keeping the full raw archive in Amazon S3 / Security Lake for long-term compliance and ad-hoc querying via **Amazon Athena**.
