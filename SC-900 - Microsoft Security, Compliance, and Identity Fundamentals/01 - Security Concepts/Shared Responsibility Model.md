---
tags:
  - sc900
  - module
  - domain/securityConcepts
status: not-started
source: microsoft-learn
domain: security-concepts
module: Shared Responsibility Model
link: "[[https://learn.microsoft.com/en-us/training/modules/describe-security-concepts-methodologies/2-describe-shared-responsibility-model]]"
clipping:
  - "[[_Describe the shared responsibility model]]"
---

---
## Core Concept Summary (2–5 bullets MAX)
- When running only on-prem hardware and software, the org is responsible for the whole stack
- When moving to the cloud, some responsibilities shift to the cloud
- *Shared responsibility model* helps to understand where demarcation points are

---
## Key Terms
| Term                               | Definition                                                                                                                                                                                                                   | Example                                                                                                                                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IaaS (Infrastructure as a service) | The cloud provider secures the physical datacenter, the network hardware, and the host machines. You're responsible for the operating systems, applications, network controls you configure, and your data.                  | - **Amazon EC2 (AWS)** – Virtual servers in the cloud.<br>- **Azure Virtual Machines** – Microsoft's cloud-hosted VMs. <br>- **Google Compute Engine (GCE)** – Google's virtual machine service.                                                                 |
| PaaS (Platform as a service)       | The cloud provider also takes on responsibility for the operating system and the runtime environment. You're responsible for your application code, its configuration, access controls, and your data.                       | - **Azure App Service** – Host web apps and APIs without managing servers.<br>- **Google App Engine** – Deploy applications directly to Google's managed platform.<br>- **AWS Elastic Beanstalk** (or AWS App Runner) – Managed application deployment platform. |
| SaaS (Software as a service)       | The cloud provider manages the entire application stack and its underlying infrastructure. You're responsible for access management—controlling who uses the service—your data, and how you configure tenant-level settings. | - **Microsoft 365** – Outlook, Teams, Word, Excel, etc. delivered as a service.<br>- **Salesforce** – CRM software accessed through a browser.<br>- **ServiceNow** – ITSM and workflow platform delivered as a cloud application.                                |

|Service Model|Analogy|
|---|---|
|**IaaS**|You rent an empty lot and build/manage the house|
|**PaaS**|You rent a furnished apartment and bring your belongings|
|**SaaS**|You check into a hotel and simply use it|


---

### How It Works (Plain English)

Think of cloud security as a partnership.

In a traditional on-premises datacenter, your organization is responsible for everything: buildings, servers, networking, operating systems, applications, and data.

When moving to the cloud, some responsibilities shift to the cloud provider.

- In IaaS, you still manage a lot of the environment, such as virtual machines, operating systems, and applications.
- In PaaS, the provider manages more of the platform so you can focus on your applications and data.
- In SaaS, the provider manages almost everything except your data, users, identities, and access permissions.

A simple rule:

The more managed the service, the more responsibility moves to the cloud provider.

### What Problem Does This Solve

- Clarifies who is responsible for securing different parts of a cloud environment.
- Prevents dangerous assumptions that the cloud provider secures everything.
- Helps organizations understand audit, compliance, and security ownership.
- Reduces security gaps and misconfigurations.

### Exam Focus

- Know that responsibility shifts between customer and provider.
- Remember that customer responsibility NEVER completely goes away.
- Data, identities, devices, and access management remain customer responsibilities across all service models.
- IaaS = most customer responsibility.
- PaaS = shared responsibility.
- SaaS = most provider responsibility.
- Be able to compare responsibility boundaries across IaaS, PaaS, and SaaS.

### Relationships
- Related: [[IaaS]], [[PaaS]], [[SaaS]], [[Defense in Depth]], [[Zero Trust]]
- Compare: [[On-Premises vs Cloud]], [[IaaS vs PaaS vs SaaS]]

### Quick Check (Self-test)
- What is the shared responsibility model?
- What responsibilities always remain with the customer?
- Why does SaaS place less responsibility on the customer than IaaS?
- In which service model are you responsible for patching the operating system?
- Which service model gives the provider the greatest level of responsibility?
- Difference between IaaS and PaaS?

### Notes

Shared Responsibility Memory Aid:

On-Prem = You manage everything.
IaaS = Provider manages hardware; you manage OS and above.
PaaS = Provider manages hardware and platform; you manage apps and data.
SaaS = Provider manages almost everything; you manage users, access, and data.

For SC-900, remember:

Customer Always Owns:
- Data
- Identities
- Access
- Endpoints/Devices

Provider Always Owns:
- Physical datacenter
- Physical network
- Physical hosts

![[3-shared-responsibility-model.png]]
![[ai-shared-responsibility.png]]