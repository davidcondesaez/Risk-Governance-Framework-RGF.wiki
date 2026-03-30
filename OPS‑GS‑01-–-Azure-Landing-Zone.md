## Table of Contents
- [Control Information](#control-information)
- [Control Objective](#control-objective)
- [Control Sub-Objectives](#control-sub-objectives)
- [Control Implementation Guidance](#control-implementation-guidance)
- [Underpinning Components](#underpinning-components)
- [Control FAQ](#control-faq)




## Control Objective

The **Azure Landing Zone Control** aims to ensure that application and development teams have access to ready environments that are provisioned using a **zero-touch automated approach** to facilitate application migration, modernization, and innovation at scale.

This control ensures that Azure environments are:

- Properly **segregated by purpose** (e.g. Sandbox, Dev, Test, Acceptance, Production)
- Placed under the **appropriate Management Group** for effective governance
- Delivered using **Infrastructure-as-Code (IaC)** with enabling services preconfigured and ready for use

By implementing this control, organizations can ensure that Azure environments are **well-organized, secure, consistently governed, and deployment-ready**.

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control Sub-Objectives

| Sub-Objective ID | Description |
|-----------------|-------------|
| **OPS-GS-01-01** | Ensure the Azure Landing Zone is defined using Infrastructure-as-Code and deployed using a zero-touch automated process to ensure consistency, repeatability, and efficiency |
| **OPS-GS-01-02** | Ensure the Azure Landing Zone is provisioned with an associated service principal and service connection to enable automated deployment of infrastructure |
| **OPS-GS-01-03** | Ensure the Azure Landing Zone is placed under the appropriate Management Group depending on the environment purpose and required guardrails |
| **OPS-GS-01-04** | Ensure the Azure Landing Zone provides segregated environments to support the full software development lifecycle and use cases |
| **OPS-GS-01-05** | Ensure Azure Landing Zones are formally decommissioned when they are no longer required |

[⬆ Back to Table of Contents](#table-of-contents)
---
## Control RACI

The following tasks must be performed to enforce the control and ensure ongoing compliance.

### RACI Overview

- **Cloud Foundation Team** is **Responsible** for **Platform (Core) Landing Zones**
- **Cloud Operations Team** is **Responsible** for **Application Landing Zones**
- **Security / Governance teams** are consulted to ensure appropriate guardrails and compliance
- **Application teams** are informed of provisioning, changes, and decommissioning events

### Control RACI Matrix (EXAMPLE!!))

| Task ID | Description | Frequency | Responsible | Accountable | Consulted | Informed |
|-------|------------|-----------|-------------|--------------|------------|-----------|
| **OPS-GS-01-T01** | Define standard Azure Landing Zone architecture using Infrastructure‑as‑Code (IaC) | On change | Cloud Foundation Team | Cloud Platform Owner | Security / Governance | Cloud Ops, App Teams |
| **OPS-GS-01-T02** | Implement automated subscription vending (zero-touch provisioning) | On demand | Cloud Foundation Team | Cloud Platform Owner | Cloud Ops | App Teams |
| **OPS-GS-01-T03** | Provision and maintain service principals and service connections for IaC deployments | On change | Cloud Foundation Team | Cloud Platform Owner | Security | Cloud Ops |
| **OPS-GS-01-T04** | Assign Landing Zones to appropriate Management Groups based on environment purpose | On provisioning | Cloud Foundation Team | Cloud Platform Owner | Security / Governance | Cloud Ops |
| **OPS-GS-01-T05** | Provision application-specific Landing Zones using approved patterns | On demand | Cloud Operations Team | App Owning Team | Cloud Foundation Team | App Teams |
| **OPS-GS-01-T06** | Ensure segregation of environments (Sandbox, Dev, Test, Acceptance, Production) | On provisioning | Cloud Operations Team | App Owning Team | Security | App Teams |
| **OPS-GS-01-T07** | Decommission Azure Landing Zones that are no longer required | On demand | Cloud Operations Team | App Owning Team | Security / Governance | Cloud Foundation Team |

---

### RACI Legend

- **Responsible (R):** Performs the task  
- **Accountable (A):** Ultimately answerable for correct completion  
- **Consulted (C):** Provides input or expertise  
- **Informed (I):** Kept up‑to‑date on progress or decisions




[⬆ Back to Table of Contents](#table-of-contents)
---

## Underpinning Components

The following components are required to enforce the control and ensure compliance:

- **Azure Management Groups**
- **Azure Subscriptions**

[⬆ Back to Table of Contents](#table-of-contents)
---

## Control FAQ

_TBD_

[⬆ Back to Table of Contents](#table-of-contents)