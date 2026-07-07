---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Network Segmentation in Azure
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/5-describe-network-segmentation
Clipping:
  - "[[_Describe network segmentation in Azure]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Network segmentation divides networks into smaller isolated segments to improve security and reduce attack impact.
- Azure uses Virtual Networks (VNets), subnets, Network Security Groups (NSGs), and Application Security Groups (ASGs) to implement segmentation.
- Segmentation supports the Zero Trust principle of assuming breach and reducing blast radius.
- NSGs control traffic using IP addresses, ports, and protocols.
- ASGs simplify security management by grouping resources based on application roles.

### Key Terms
| Term | Definition |
|------|------------|
| Network Segmentation | The practice of dividing a network into isolated sections with separate security controls. |
| VNet | Azure Virtual Network providing a logically isolated network environment. |
| Subnet | A subdivision of a virtual network used to organize resources. |
| NSG | Network Security Group that allows or denies traffic using security rules. |
| ASG | Application Security Group used to logically group resources for NSG rule management. |
| Blast Radius | The scope of damage that can occur after a security breach. |

### How It Works (Plain English)
Instead of placing all resources into one large network, Azure allows organizations to divide resources into separate segments.
Example:
- Web Servers Subnet
- Application Servers Subnet
- Database Servers Subnet
Security controls determine what traffic is allowed between segments.
NSGs can:
- Allow specific traffic
- Block unnecessary traffic
- Enforce least-privilege access
ASGs help simplify rules by grouping systems according to application function instead of IP addresses.
If a resource becomes compromised, segmentation helps prevent attackers from moving freely throughout the environment.
### What Problem Does This Solve
- Reduces lateral movement by attackers.
- Limits the impact of security breaches.
- Improves security visibility and control.
- Supports Zero Trust architecture.
- Provides stronger isolation between workloads.
### Exam Focus
Azure Segmentation Components:
- Virtual Networks (VNets)
- Subnets
- Network Security Groups (NSGs)
- Application Security Groups (ASGs)
NSGs:
- Control inbound traffic
- Control outbound traffic
- Filter by IP, Port, Protocol
ASGs:
- Logical grouping of resources
- Simplifies NSG administration
Key Security Benefit:
- Reduces blast radius.
- Supports least privilege.
- Improves workload isolation.
### Relationships
- Related: [[Zero Trust]], [[Defense in Depth]], [[Azure Firewall]], [[Azure Virtual Network]], [[Network Security Groups]]
- Compare: [[NSG vs ASG]], [[VNet vs Subnet]], [[Network Segmentation vs Perimeter Security]]
### Quick Check (Self-test)
- What is network segmentation?
- Why is segmentation important?
- What Azure services help implement segmentation?
- What is the purpose of an NSG?
- What is the purpose of an ASG?
- How does segmentation reduce blast radius?
### Notes
Memory Aid:
Segment = Separate and Protect
Azure Segmentation Stack:
VNet → Subnet → NSG → ASG
SC-900 Exam Clues:
If the question asks:
- Isolate workloads → Network Segmentation
- Separate resources into sections → Subnets
- Allow/Deny network traffic → NSG
- Group servers by application role → ASG
- Reduce blast radius → Network Segmentation

### SC-900 Memorization Shortcut

|Component|Purpose|
|---|---|
|VNet|Network isolation boundary|
|Subnet|Divide a VNet into sections|
|NSG|Allow/Deny network traffic|
|ASG|Group resources by application role|
|Network Segmentation|Reduce blast radius|

### Exam Trap Alert

A common SC-900 question compares **NSGs** and **ASGs**:

|Service|Function|
|---|---|
|NSG|Filters traffic using rules|
|ASG|Groups resources to simplify NSG rules|

Easy memory rule:

**VNet = Boundary → Subnet = Division → NSG = Rules → ASG = Grouping**. This layered approach supports **Zero Trust** and reduces the impact of a breach by limiting lateral movement.