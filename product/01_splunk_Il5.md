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



---

### 3. Practical Architecture Check Before Buying

* **Confirm App/Add-On IL5 Validation:** Not every Splunkbase TA or SOAR connector is cleared for IL5; inventory your GovCloud log sources first.
* **Map Active Response Dependencies:** Test whether your ES playbooks/adaptive responses need direct reachability into GovCloud control planes.
* **Compare Self-Managed GovCloud vs. IL5 SaaS:** If you need unrestricted custom connectors, local CLI/automation hooks, or bespoke S3/Security Lake query patterns without BCAP friction, compare **Splunk Enterprise on EC2 in AWS GovCloud** (full control, higher ops burden) against **Splunk Cloud Platform IL5** (managed P-ATO boundary, stricter feature limits).
