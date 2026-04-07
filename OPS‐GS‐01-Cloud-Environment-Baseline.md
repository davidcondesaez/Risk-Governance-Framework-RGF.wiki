# **`CONTROL EXAMPLE`**

## Table of Contents

- [Control Information](#Control-Information)
- [Control Objective](#Control-Objective)
- [Control Sub-Objectives](#Control-Sub-objectives)
- [Control RACI](#Control-RACI)
  - [Control RACI Matrix](#Control-RACI-Matrix)
- [Underpinning Components](#Underpinning-Components)
- [Regional Specifics](#Regional-Specifics)
  - [APAC Specifics](#APAC-Specifics)
  - [EMEA Specifics](#EMEA-Specifics)
  - [NAFTA Specifics](#NAFTA-Specifics)
- [Control FAQ](#Control-FAQ)

---

## Control Information

| Attribute | Value |
|---------|-------|
| **Status** | DRAFT \| PUBLISHED |
| **Name** | <Control Name> |
| **Scope** | Foundation |
| **Owner** | <Team / Role> |
| **Version** | 1.0 |

⬆ [Back to Table of Contents](#table-of-contents)

---


## Control Objective

The **Cloud Environment Baseline" Control aims to ensure that application and development teams have access to ready environments that are provisioned using a **zero-touch automated approach** to facilitate application migration, modernization, and innovation at scale.

This control ensures that cloud environments are:

- Properly **segregated by purpose** (e.g. Sandbox, Dev, Test, Acceptance, Production)
- Placed under the **appropriate Management Group** for effective governance
- Delivered using **Infrastructure-as-Code (IaC)** with enabling services preconfigured and ready for use

By implementing this control, organizations can ensure that your cloud environments are **well-organized, secure, consistently governed, and deployment-ready**.

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control Sub-Objectives

| Sub-Objective ID | Description |
|-----------------|-------------|
| **OPS-GS-01-01** | Ensure the cloud environment baseline is defined using Infrastructure-as-Code and deployed using a zero-touch automated process to ensure consistency, repeatability, and efficiency |
| **OPS-GS-01-02** | Ensure the cloud environment baseline is provisioned with an associated service principal and service connection to enable automated deployment of infrastructure |
| **OPS-GS-01-03** | Ensure the cloud environment baseline is placed under the appropriate Management Group depending on the environment purpose and required guardrails |
| **OPS-GS-01-04** | Ensure the cloud environment baseline provides segregated environments to support the full software development lifecycle and use cases |
| **OPS-GS-01-05** | Ensure cloud environment baseline are formally decommissioned when they are no longer required |

[⬆ Back to Table of Contents](#table-of-contents)

---
## Control RACI

The following tasks must be performed to enforce the control and ensure ongoing compliance.

### RACI Overview

- **Cloud Foundation Team** is **Responsible** for **Platform (Core) Cloud Environments (Landing Zones)**
- **Cloud Operations Team** is **Responsible** for **Application Cloud Environments (Landing Zones)**
- **Security / Governance teams** are consulted to ensure appropriate guardrails and compliance
- **Application teams** are informed of provisioning, changes, and decommissioning events

### Control RACI Matrix  

| Task ID | Description | Frequency | Responsible | Accountable | Consulted | Informed |
|-------|------------|-----------|-------------|--------------|------------|-----------|
| **OPS-GS-01-T01** | Define standard Cloud Environments (Landing Zones) architecture using Infrastructure‑as‑Code (IaC) | On change | Cloud Foundation Team | Cloud Platform Owner | Security / Governance | Cloud Ops, App Teams |
| **OPS-GS-01-T02** | Implement automated subscription vending (zero-touch provisioning) | On demand | Cloud Foundation Team | Cloud Platform Owner | Cloud Ops | App Teams |
| **OPS-GS-01-T03** | Provision and maintain service principals and service connections for IaC deployments | On change | Cloud Foundation Team | Cloud Platform Owner | Security | Cloud Ops |
| **OPS-GS-01-T04** | Assign Cloud Environments (Landing Zones) to appropriate Management Groups based on environment purpose | On provisioning | Cloud Foundation Team | Cloud Platform Owner | Security / Governance | Cloud Ops |
| **OPS-GS-01-T05** | Provision application-specific Cloud Environments (Landing Zones) using approved patterns | On demand | Cloud Operations Team | App Owning Team | Cloud Foundation Team | App Teams |
| **OPS-GS-01-T06** | Ensure segregation of environments (Sandbox, Dev, Test, Acceptance, Production) | On provisioning | Cloud Operations Team | App Owning Team | Security | App Teams |
| **OPS-GS-01-T07** | Decommission cloud Landing Zones that are no longer required | On demand | Cloud Operations Team | App Owning Team | Security / Governance | Cloud Foundation Team |

---

### RACI Legend

- **Responsible (R):** Performs the task  
- **Accountable (A):** Ultimately answerable for correct completion  
- **Consulted (C):** Provides input or expertise  
- **Informed (I):** Kept up‑to‑date on progress or decisions

[⬆ Back to Table of Contents](#table-of-contents)

---

## Underpinning Components

The following **Azure components** are required to enforce the control and ensure compliance:

- **Azure Management Groups**
- **Azure Subscriptions**

[⬆ Back to Table of Contents](#table-of-contents)

---
## Regional Specifics

This section documents **region-specific deviations, additions, or clarifications** to the control where the globally defined requirements are **not fully applicable** due to regulatory, legal, operational, or organizational constraints.

> **Unless explicitly stated below, the control requirements defined in the main sections apply unchanged to all regions.**

---

### APAC Specifics

| Area | Description |
|----|-------------|
| Applicability | <Describe whether the control applies fully, partially, or with constraints in APAC> |
| Deviations | <List deviations from the global control, if any> |
| Additional Requirements | <List APAC-specific regulatory or operational requirements> |
| Notes | <Optional clarifications> |

[⬆ Back to Table of Contents](#table-of-contents)

---

### EMEA Specifics

| Area | Description |
|----|-------------|
| Applicability | <Describe whether the control applies fully, partially, or with constraints in EMEA> |
| Deviations | <List deviations from the global control, if any> |
| Additional Requirements | <List EMEA-specific regulatory or operational requirements (e.g. GDPR)> |
| Notes | <Optional clarifications> |

[⬆ Back to Table of Contents](#table-of-contents)

---

### NAFTA Specifics

| Area | Description |
|----|-------------|
| Applicability | <Describe whether the control applies fully, partially, or with constraints in NAFTA> |
| Deviations | <List deviations from the global control, if any> |
| Additional Requirements | <List NAFTA-specific regulatory or operational requirements> |
| Notes | <Optional clarifications> |

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control FAQ

_TBD_

[⬆ Back to Table of Contents](#table-of-contents)
