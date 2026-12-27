Splunk structures its security portfolio as layered capabilities on top of a core data engine. Following its integration with Cisco, Splunk reorganized its flagship SIEM offering into two editions—**Essentials** and **Premier**—which bundle automation, behavioral analytics, and agentic AI into a unified SecOps platform.

---

### 1. The Base Platform (Core Engine)

Everything in Splunk runs on top of the core data platform, which comes in two deployment models:

* **Splunk Enterprise (Self-Managed):** Deployed on-premises, in a private cloud, or in your own AWS/Azure/GCP environment. You manage the servers, storage, and upgrades.
* **Splunk Cloud Platform (SaaS):** Fully managed by Splunk in the cloud. It delivers the same indexing and search engine without the infrastructure overhead, while adding cloud-only features like **Federated Search**, **Machine Data Lake**, and newer AI agents.

**Core Features:** Schema-on-read indexing (ingesting raw logs without rigid upfront database schemas), Universal/Heavy Forwarders for data collection, **Search Processing Language (SPL)**, dashboards, alerting, and the Machine Learning Toolkit (MLTK).

---

### 2. Splunk SIEM: Enterprise Security (ES) Editions

Splunk Enterprise Security (ES) is the SIEM application layer built on top of the Base Platform. As of 2026 (ES 8.x), Splunk splits ES into two editions:

| Feature / Capability | **ES Essentials Edition** | **ES Premier Edition** |
| --- | --- | --- |
| **Core Purpose** | Modern SIEM & alert triage | Unified AI-powered SecOps (TDIR) |
| **Risk-Based Alerting (RBA)** | Included (reduces alert noise by aggregating risk scores) | Included |
| **Detection Engineering** | Curated detections & MITRE ATT&CK mapping | Full **Detection Studio** + AI Detection Builder |
| **Threat Intelligence** | Built-in **Cisco Talos** & Threat Intelligence Management (TIM) | Deeply embedded Talos + STRT feeds |
| **UEBA (Behavioral Analytics)** | Add-on / Separate | **Native & Built-in** (insider threats, compromised accounts) |
| **SOAR (Automation)** | Add-on / Separate | **Native & Built-in** (playbooks & case management) |
| **AI & Agentic SOC** | Basic assistive AI | **AI Assistant in Security**, Malware Reversing Agent, Triage Agent, & autonomous workflows |
| **Attack Analyzer** | Not included | Included (automated threat/malware analysis, Cloud only) |

*(Note: **Splunk Security Essentials (SSE)** is a separate, free Splunkbase app that provides a library of over 900 pre-built detection rules and content guides—don't confuse it with **ES Essentials**, which is the paid SIEM tier.)*

---

### 3. Splunk SOAR (Security Orchestration, Automation, and Response)

Formerly known as Phantom, **Splunk SOAR** is the automation engine that connects your SIEM to your firewalls, EDR, identity providers, and ticketing systems.

* **What it does:** Turns repetitive SOC tasks (phishing triage, IP blocking, account isolation, forensic enrichment) into automated **Playbooks**, complete with centralized case management and SLA tracking.
* **Availability:** It can still be run as a **standalone product** (On-Prem or Cloud), or consumed as a **native capability** directly inside **ES Premier**.

---

### 4. How Splunk Licensing Works

Splunk’s licensing is famously modular—you pay for **capacity** (the base platform) and **capability** (the security apps layered on top).

1. **Ingest-Based Pricing (GB/day):**
* The traditional model. You pay based on the daily volume of data indexed into Splunk (e.g., 100 GB/day, 1 TB/day).
* *Watch out:* Spikes in noisy logs (like firewall or DNS logs) can trigger license warnings unless you filter them at the edge using a Heavy Forwarder or Ingest Actions.


2. **Workload-Based Pricing (SVCs — Splunk Virtual Compute):**
* Now the standard for **Splunk Cloud Platform** and modern **ES** contracts.
* Instead of charging purely by GB/day ingested, Splunk bills based on the **compute power (CPU/memory/vCPU)** consumed by your searches, indexing, and scheduled correlations. This is often preferred for large log volumes where you ingest lots of data for compliance but don't run heavy concurrent queries on all of it.


3. **App / Edition Add-On Licensing:**
* **ES Essentials & Premier** sit *on top* of your base platform license. Upgrading to ES doesn't give you more GB/day or SVCs; you pay an additional per-GB or per-SVC rate for the ES software tier.


4. **SOAR Licensing (Seats / Actions):**
* Standalone **Splunk SOAR** is typically licensed by **user seats** (number of analysts/engineers) and/or automation volume, whereas **ES Premier** bundles native SOAR capabilities under the Premier edition umbrella.
