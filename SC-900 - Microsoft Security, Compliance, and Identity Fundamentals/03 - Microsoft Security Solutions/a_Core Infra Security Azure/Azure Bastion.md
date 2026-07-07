---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Azure Bastion
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/7-describe-azure-bastion-just-in-time-access
Clipping:
  - "[[_Describe Azure Bastion]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Azure Bastion provides secure RDP and SSH access to Azure virtual machines without requiring public IP addresses.
- Azure Bastion connections occur through the Azure portal over TLS/HTTPS (port 443).
- Just-in-Time (JIT) VM Access reduces attack surface by opening management ports only when access is requested and approved.
- JIT VM Access is provided through Microsoft Defender for Cloud.
- Together, Azure Bastion and JIT access support Zero Trust and least-privilege security principles.

### Key Terms
| Term | Definition |
|------|------------|
| Azure Bastion | Managed Azure service that provides secure browser-based RDP and SSH access to VMs. |
| Just-in-Time (JIT) Access | Security feature that temporarily grants access to management ports only when needed. |
| RDP | Remote Desktop Protocol used for Windows VM administration. |
| SSH | Secure Shell protocol used for Linux VM administration. |
| Attack Surface | The number of possible points where an attacker can attempt access. |
| Microsoft Defender for Cloud | Azure security service that includes JIT VM Access capabilities. |

### How It Works (Plain English)
Traditionally, administrators connect to virtual machines using:
- RDP (port 3389)
- SSH (port 22)
Exposing these ports to the internet increases security risk.
Azure Bastion solves this problem by allowing administrators to connect through the Azure portal using a secure TLS session.
The VM does not require a public IP address.
Just-in-Time Access adds another layer of protection.
By default:
- RDP is blocked.
- SSH is blocked.
When an administrator needs access:
- Access is requested.
- Access is approved.
- Ports open temporarily.
- Access automatically expires after the approved time window.
### What Problem Does This Solve
- Reduces exposure of management ports.
- Eliminates the need for public IP addresses on VMs.
- Protects against brute-force attacks.
- Supports least-privilege administration.
- Improves virtual machine security posture.
### Exam Focus
Azure Bastion:
- Secure RDP access
- Secure SSH access
- Browser-based connectivity
- No public VM IP required
- Uses TLS/HTTPS
Just-in-Time VM Access:
- Provided through Defender for Cloud
- Temporarily opens management ports
- Automatically closes access after expiration
- Reduces attack surface
Security Benefits:
- Least Privilege
- Zero Trust
- Defense in Depth
### Relationships
- Related: [[Microsoft Defender for Cloud]], [[Zero Trust]], [[Network Security Groups]], [[Azure Virtual Machines]], [[Privileged Access]]
- Compare: [[Azure Bastion vs VPN]], [[Azure Bastion vs Public IP Access]], [[JIT Access vs Permanent Access]]
### Quick Check (Self-test)
- What is Azure Bastion?
- Why is Azure Bastion more secure than exposing RDP or SSH directly?
- What is Just-in-Time VM Access?
- Which Azure service provides JIT Access?
- How does JIT reduce attack surface?
- Why are public IP addresses often unnecessary when using Azure Bastion?
### Notes
Memory Aid:
Bastion = Secure Access
JIT = Access Only When Needed
SC-900 Exam Clues:
If the question asks:
- Secure RDP/SSH without public IPs → Azure Bastion
- Temporary access to management ports → JIT Access
- Reduce attack surface → JIT Access
- Browser-based VM administration → Azure Bastion
- Defender for Cloud feature → JIT VM Access

### SC-900 Memorization Shortcut

|Technology|Purpose|
|---|---|
|Azure Bastion|Secure VM connectivity|
|JIT VM Access|Temporary access to management ports|
|Defender for Cloud|Provides JIT functionality|
|RDP|Windows VM access|
|SSH|Linux VM access|

### Exam Trap Alert

Many exam questions test the difference between the two:

|Service|Function|
|---|---|
|Azure Bastion|**How** you connect securely|
|JIT VM Access|**When** access is permitted|

Easy way to remember:

- **Bastion = Secure Connection**
- **JIT = Temporary Permission**

Together they implement the Zero Trust concepts of **least privilege**, **reduced attack surface**, and **secure administrative access**.