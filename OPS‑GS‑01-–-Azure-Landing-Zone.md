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

## Control Implementation Guidance

> **Microsoft Internal – Start**

This section outlines a **high-level, implementation-agnostic approach** for achieving the defined sub-objectives through both technical and non-technical means.  
The actual implementation may vary depending on the **Azure services, tooling, and operating model** used by the organization.

| Sub-Objective ID | Implementation Approach |
|-----------------|------------------------|
| **OPS-GS-01-01** | Provisioning of Azure subscriptions is fully automated using Infrastructure-as-Code and CI/CD pipelines (e.g. an end-to-end automated vending process that produces a ready-to-use subscription). |
| **OPS-GS-01-02** | The Azure Landing Zone is configured with a service principal that enables automated IaC deployments. An IaC repository is provisioned, and the service principal is federated to support secure, automated infrastructure deployment. |
| **OPS-GS-01-03** | Different archetypes of Azure Landing Zones are placed under the appropriate Management Groups (e.g. corporate, online, sandbox) to enforce the correct governance guardrails. |
| **OPS-GS-01-04** | Azure Landing Zones must support the software development lifecycle by providing segregated environments such as Development, Test, User Acceptance, and Production. |
| **OPS-GS-01-05** | A defined process, supported by automation, exists to formally decommission Azure Landing Zones when they are no longer required. |

> **Microsoft Internal – End**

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