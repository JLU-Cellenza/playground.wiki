# Workshop 01: Platform Discovery & High-Level Audit

**Project:** MuleSoft to Azure AIS Migration
**Date:** [YYYY-MM-DD]
**Duration:** 2 Hours
**Facilitator:** [Your Name]

---

## 🎯 Workshop Goal
To establish a high-level "Map of the World" for the current MuleSoft estate. We aim to identify business domains, critical technical components, and the overall scope of the migration without getting lost in code-level details yet.

---

## 📅 Agenda

| Time | Topic | Description |
| :--- | :--- | :--- |
| **15m** | **Context & Drivers** | Why are we migrating? Timeline, constraints, and business goals. |
| **30m** | **Functional Landscape** | What business capabilities are currently supported? (Domains, Partners, SLAs). |
| **45m** | **Technical Landscape** | High-level architecture (VPCs, On-prem vs Cloud, Topology). |
| **15m** | **Key Constraints** | Security, Compliance, and operational blockers. |
| **15m** | **Wrap-up** | Review of action items and prerequisites for deep-dive workshops. |

---

## 1. Functional Discovery (Business View)

*Identify the business value and criticality of the integrations.*

### 🏢 Business Domains
*List the major business units relying on the platform.*
- [ ] Finance / ERP
- [ ] HR
- [ ] Supply Chain / Logistics
- [ ] CRM / Sales
- [ ] External B2B Partners

### 🚨 Criticality Assessment
*Identify the "Crown Jewels" - if these stop, the business stops.*
| Critical Flow Name | Business Impact | RTO/RPO Requirements |
| :--- | :--- | :--- |
| *e.g., Order Sync* | *Orders cannot be processed* | *< 1 hour* |
| *e.g., Payroll* | *Salary delays* | *24 hours* |
| | | |

---

## 2. Technical Discovery (Architecture View)

*Map the infrastructure and high-level topology.*

### ☁️ Deployment Model
*Where does the Mule Runtime run today?*
- [ ] **CloudHub 1.0** (Shared/VPC?)
- [ ] **CloudHub 2.0** (Private Spaces?)
- [ ] **Runtime Fabric (RTF)** (AKS/EKS/Self-managed?)
- [ ] **On-Premise / Standalone**

### 🔌 Connectivity & Network
- **VPNs / Direct Connect:** [ ] Yes [ ] No
- **Load Balancers:** (DLBs / SLBs)
- **VNET Peering:** [ ] Yes [ ] No

### 📊 Volumes & Sizing (Estimates)
- **Total vCores:** `____`
- **Approximate Number of Applications:** `____`
- **Average Daily Transactions:** `____`

### 🧩 Current Architecture Patterns
*Check all that apply.*
- [ ] **API-led Connectivity** (Exp/Proc/Sys layers)
- [ ] **Point-to-Point** (Direct system connections)
- [ ] **Batch Processing** (Large file movements)
- [ ] **Event-Driven** (Queues, Topics, Pub/Sub)

---

## 3. Migration Constraints & Risks

*What will make this migration difficult?*

### 🛑 Hard Blockers
- [ ] Hard deadlines (License renewal date: `YYYY-MM-DD`)
- [ ] Compliance (GDPR, HIPAA, Data Residency)
- [ ] Legacy Protocols (SOAP, Mainframe, AS2, FTP)

### 👥 Team & Skills
- **Current MuleSoft Expertise:** (Internal / Vendor?)
- **Target Azure Expertise:** (Training needed?)

---

## ✅ Action Items (Next Steps)

| Task | Owner | Due Date |
| :--- | :--- | :--- |
| Extract list of all MuleSoft applications (Runtime Manager Export) | | |
| Provide Architecture Diagrams (Visio/Lucid) | | |
| Share list of active VPNs and Certificates | | |

---

## 📝 Notes
*Record key decisions or open questions discussed during the session here.*
