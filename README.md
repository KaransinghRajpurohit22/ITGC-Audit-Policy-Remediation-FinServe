# 🛡️ ITGC Audit & Policy Remediation: FinServe Solutions

## 📌 Project Overview
Since my curriculum didn't include a mandatory capstone project, I recently built a self-initiated **IT General Controls (ITGC) Audit & Policy Remediation** project structured around a realistic consulting engagement—so I could connect my GRC knowledge with real-world ticketing, data analysis, and reporting workflows.

I modeled a mid-sized FinTech organization, **FinServe Solutions**, preparing for a quarterly compliance review. Because they were scaling quickly without a formal ITGC policy, they brought in an external audit team—and I played the role of the **ITGC Analyst** leading the baseline assessment.

---

## 🔄 End-to-End Consulting Workflow

* **1. Baseline Control Assessment (CISA CSET):** First, using CISA CSET, I evaluated **56 core controls** under **CIS Controls v8 (IG-1)** across *Logical Access*, *Change Management*, and *Backup Operations*. FinServe scored **80.4% compliance**, uncovering **11 control gaps**—such as terminated employee accounts not being revoked immediately, missing MFA on admin accounts, unapproved configuration changes, and missing offline backup isolation.
* **2. Remediation Ticketing (ServiceNow):** Rather than handing them a static list of gaps with no accountability, I moved into ServiceNow and raised **8 Incidents** for immediate security exposures alongside **3 Normal Change Requests** for structural baseline rollouts. I assigned each ticket to FinServe's internal resolver groups—**Service Desk, Network, Software, and Database** teams—with clear priority levels and SLA deadlines.
* **3. SLA Performance Audit (MS Excel):** Midway through remediation, I exported the CSET findings and live ServiceNow ticket logs into MS Excel, where I used logical formulas and conditional formatting to audit SLA performance—identifying **3 high-priority tickets** that had breached their SLAs and **8 that were on track**.
* **4. Executive Reporting (Power BI):** I then connected that dataset to Power BI to build a **1-page Executive Compliance & SLA Dashboard** so leadership could track overdue risks by domain and priority.
* **5. Governance & Policy Development (MS Word):** Finally, before wrapping up the engagement, I realized that simply closing tickets wouldn't prevent repeat gaps next quarter without written rules. So I drafted a concise **2-page ITGC & Access Control Policy** in MS Word mandating **24-hour** offboarding revocations, **45-day** dormant account lockouts, **admin MFA**, and **Change Advisory Board (CAB)** approvals—handing over both the dashboard and the policy so the client could stay compliant going forward.

---

## 📂 Repository Deliverables
* [`CSET Summary ITGC.pdf`](<./CSET Summary ITGC.pdf>) – Baseline CIS Controls v8 (IG-1) assessment report generated from CISA CSET.
* [`BI- ITGC Dashboard.pdf`](<./BI- ITGC Dashboard.pdf>) – 1-page Power BI executive report tracking compliance scores and SLA breaches.
* [`ITGC & Access Control Policy.pdf`](<./ITGC & Access Control Policy.pdf>) – Final 2-page governance policy handed over to client leadership.
* 
