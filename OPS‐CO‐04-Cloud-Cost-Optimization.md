# Azure Cost Optimization Control

## Table of Contents

- [Control Information](#control-information)
- [Control Objective](#control-objective)
- [Control Sub-Objectives](#control-sub-objectives)
- [Control Implementation Guidance](#control-implementation-guidance)
- [Underpinning Components](#underpinning-components)
- [Control FAQ](#control-faq)

---

## Control Information

| Attribute | Value |
|---------|-------|
| **Status** | DRAFT \| PUBLISHED |
| **Name** | Cloud Cost Optimization |
| **Category / Scope** | Production |
| **Owner** | TBD |
| **Version** | v1.0 |

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control Objective

This control ensures that platform and application cloud environments (landing zones) are continuously and systematically optimized for cost efficiency while maintaining required levels of security, availability, and performance. It establishes a structured approach to identifying, assessing, and implementing cost‑optimization opportunities without introducing operational or architectural risk.

By enforcing this control, the organization ensures that cloud resources remain cost‑effective throughout their lifecycle and that teams retain accountability for sustainable cost management. The control is achieved through the following sub‑objectives.

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control Sub-Objectives

| Sub-Objective ID | Description |
|-----------------|-------------|
| **OPS-CO-04-01** | Ensure unused and orphaned resources are shut down or deleted |
| **OPS-CO-04-02** | Ensure right-sizing of underutilized resources |
| **OPS-CO-04-03** | Ensure Savings Plans are considered to reduce compute resource costs |
| **OPS-CO-04-04** | Ensure Reservations are considered to reduce cloud resource costs |
| **OPS-CO-04-05** | Ensure Hybrid Use Benefits are considered to reduce software licensing costs |
| **OPS-CO-04-06** | Ensure autoscaling is considered to dynamically align capacity with demand |

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control Implementation Guidance

This section outlines a high-level approach for achieving the control sub-objectives through a combination of technical enablers and operational processes. The specific implementation will vary depending on the Azure services, architectures, and operating models in use.

| Sub-Objective ID | Implementation Approach |
|-----------------|-------------------------|
| **OPS-CO-04-01** | **Technical:** Use Azure Advisor, Azure Resource Graph, or Cost Management workbooks to identify idle, unused, or orphaned resources.<br>**Process:** Define and enforce processes to shut down or delete identified resources. Non-production compute resources must have documented shutdown schedules, operating hours, and exclusion criteria. Eligibility rules (e.g., environment tags, workload type, ownership) must be consistently applied. |
| **OPS-CO-04-02** | **Technical:** Leverage Azure Advisor recommendations to identify underutilized resources and suggested SKUs.<br>**Process:** Review and adjust resource SKUs in line with performance and availability requirements. Right-sizing decisions must be validated by application owners where applicable. |
| **OPS-CO-04-03** | **Process:** Define criteria and governance for evaluating, purchasing, applying, and managing Azure Savings Plans for compute workloads, including regular review of utilization and coverage. |
| **OPS-CO-04-04** | **Process:** Define criteria and governance for evaluating, purchasing, applying, and managing Azure Reservations, including scope assignment and periodic optimization reviews. |
| **OPS-CO-04-05** | **Process:** Define criteria and governance for applying Azure Hybrid Use Benefits, including license eligibility validation and lifecycle management. |
| **OPS-CO-04-06** | **Architecture / Process:** Ensure solution architectures consider autoscaling-capable services where appropriate, enabling dynamic alignment of capacity with application or service demand. |

[⬆ Back to Table of Contents](#table-of-contents)

---

## Underpinning Components

The following **Azure services and capabilities** support enforcement of this control:

- **Azure Advisor**
- **Azure Cost Management**
- **Azure Savings Plans**
- **Azure Reservations**
- **Azure Hybrid Use Benefit**

[⬆ Back to Table of Contents](#table-of-contents)

---

## Control FAQ

_TBD_

[⬆ Back to Table of Contents](#table-of-contents)