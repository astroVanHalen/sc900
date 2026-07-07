---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Azure Network Security Groups
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/6-describe-azure-network-security-groups
Clipping:
  - "[[_Describe Azure Network Security Groups]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Azure Network Security Groups (NSGs) filter inbound and outbound network traffic in Azure.
- NSGs use security rules based on source, destination, port, protocol, and direction.
- NSGs can be associated with subnets or individual network interfaces (NICs).
- NSGs help enforce least-privilege access and support network segmentation.
- NSGs are a foundational Azure network security control used in Zero Trust architectures.

### Key Terms
| Term | Definition |
|------|------------|
| Network Security Group (NSG) | Azure service that controls inbound and outbound network traffic using security rules. |
| Security Rule | Rule that allows or denies traffic based on defined criteria. |
| Inbound Traffic | Network traffic entering a resource. |
| Outbound Traffic | Network traffic leaving a resource. |
| Subnet Association | Applying an NSG to all resources within a subnet. |
| NIC Association | Applying an NSG directly to a specific network interface. |

### How It Works (Plain English)
An NSG acts like a traffic filter for Azure resources.
Administrators create rules that specify:
- Source
- Destination
- Port
- Protocol
- Allow or Deny action
Example:
- Allow HTTPS (TCP 443)
- Allow RDP only from trusted IPs
- Block unnecessary inbound traffic
When traffic attempts to reach a resource, Azure evaluates the NSG rules.
If a rule allows the traffic, communication continues.
If a rule denies the traffic, the connection is blocked.
### What Problem Does This Solve
- Restricts unauthorized network access.
- Enforces network security policies.
- Reduces attack surface.
- Improves workload isolation.
- Supports network segmentation.
### Exam Focus
NSG Capabilities:
- Allow traffic
- Deny traffic
- Filter inbound traffic
- Filter outbound traffic
NSG Rule Components:
- Source IP
- Destination IP
- Port
- Protocol
- Priority
- Action
NSG Associations:
- Subnet level
- Network Interface (NIC) level
Security Benefits:
- Least privilege access
- Network segmentation
- Improved control of communication paths
### Relationships
- Related: [[Network Segmentation]], [[Azure Virtual Network]], [[Application Security Groups]], [[Azure Firewall]], [[Zero Trust]]
- Compare: [[NSG vs Azure Firewall]], [[NSG vs ASG]], [[Subnet vs NIC Association]]
### Quick Check (Self-test)
- What is an NSG?
- What types of traffic can NSGs control?
- What information can NSG rules evaluate?
- Where can NSGs be applied?
- How do NSGs support network segmentation?
- How are NSGs different from Azure Firewall?
### Notes
Memory Aid:
NSG = Network Traffic Rules
Think:
Who can talk?
What ports?
Which direction?
Common Rule Elements:
- Source
- Destination
- Port
- Protocol
- Allow/Deny
SC-900 Exam Clues:
If the question asks:
- Allow or deny network traffic → NSG
- Subnet security control → NSG
- NIC traffic filtering → NSG
- IP/Port/Protocol filtering → NSG
- Network segmentation control → NSG

### SC-900 Memorization Shortcut

|Component|Purpose|
|---|---|
|NSG|Allow/Deny network traffic|
|Subnet Association|Protect entire subnet|
|NIC Association|Protect individual VM NIC|
|ASG|Group workloads logically|
|Azure Firewall|Advanced centralized network security|

### Exam Trap Alert

A common SC-900 exam question compares **NSGs**, **ASGs**, and **Azure Firewall**:

|Service|Primary Function|
|---|---|
|NSG|Traffic filtering using rules|
|ASG|Logical grouping for NSG management|
|Azure Firewall|Managed centralized firewall service|

Easy memory rule:

**NSG = Rules**  
**ASG = Groups**  
**Firewall = Centralized Protection**