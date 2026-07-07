---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Azure DDoS Protection
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/2-describe-azure-ddos-protection
Clipping:
  - "[[_Describe Azure DDoS protection]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Azure DDoS Protection helps defend Azure resources against Distributed Denial of Service (DDoS) attacks.
- DDoS attacks attempt to overwhelm applications and make them unavailable to legitimate users.
- Azure DDoS Protection provides always-on monitoring and automatic attack mitigation.
- Protection is automatically tuned to the traffic patterns of protected resources.
- Azure DDoS Protection focuses on Layer 3 and Layer 4 attacks; Layer 7 protection requires a Web Application Firewall (WAF).

### Key Terms
| Term | Definition |
|------|------------|
| DDoS Attack | An attack designed to exhaust resources and prevent legitimate access to applications or services. |
| Azure DDoS Protection | Azure service that detects and mitigates DDoS attacks against Azure resources. |
| DDoS Network Protection | Azure DDoS protection tier that protects resources in virtual networks. |
| DDoS IP Protection | Pay-per-protected-IP DDoS protection option. |
| Traffic Profiling | Analysis of normal traffic patterns used to identify attack traffic. |
| WAF | Web Application Firewall used to protect web applications from Layer 7 attacks. |

### How It Works (Plain English)
Azure continuously monitors inbound traffic to protected resources.
The service learns what normal traffic looks like over time.
When traffic suddenly exceeds expected patterns and resembles a DDoS attack:
- Azure detects the attack.
- Attack traffic is filtered.
- Malicious traffic is dropped.
- Legitimate traffic continues flowing.
This process happens automatically without requiring changes to applications.
### What Problem Does This Solve
- Prevents service outages from DDoS attacks.
- Maintains application availability.
- Reduces downtime caused by malicious traffic floods.
- Protects internet-facing Azure resources.
- Improves business continuity and resilience.
### Exam Focus
What is a DDoS Attack?
- Distributed Denial of Service
- Floods services with traffic
- Makes systems unavailable
Azure DDoS Protection Features:
- Always-on traffic monitoring
- Automatic mitigation
- Adaptive real-time tuning
- Azure Monitor integration
- Traffic analytics and alerting
Protection Scope:
- Layer 3 (Network Layer)
- Layer 4 (Transport Layer)
Exam Reminder:
Layer 7 (Application Layer) attacks require:
- Azure Web Application Firewall (WAF)
### Relationships
- Related: [[Azure Firewall]], [[Web Application Firewall]], [[Defense in Depth]], [[Azure Networking]], [[Microsoft Sentinel]]
- Compare: [[Azure DDoS Protection vs WAF]], [[Layer 3 vs Layer 7 Protection]], [[Network Security Services]]
### Quick Check (Self-test)
- What does DDoS stand for?
- What is the goal of a DDoS attack?
- What layers does Azure DDoS Protection protect?
- What Azure service protects against Layer 7 attacks?
- What is adaptive real-time tuning?
- How does Azure determine what normal traffic looks like?
### Notes
Memory Aid:
DDoS = Flood the Service
Azure DDoS Protection = Stop the Flood
Key Features:
- Monitor
- Detect
- Mitigate
- Alert
SC-900 Exam Clues:
If the question asks:
- Traffic flood attack → DDoS
- Service unavailable due to excessive traffic → DDoS attack
- Automatic DDoS mitigation → Azure DDoS Protection
- Layer 7 web protection → WAF
- Always-on network traffic monitoring → Azure DDoS Protection

### SC-900 Memorization Shortcut

|Technology|Purpose|
|---|---|
|Azure DDoS Protection|Protect against DDoS attacks|
|DDoS Network Protection|VNet-level protection|
|DDoS IP Protection|Protected-IP model|
|Azure Monitor|Alerts and telemetry|
|Azure WAF|Layer 7 protection|

### Exam Trap Alert

A common SC-900 question is the distinction between **Azure DDoS Protection** and **Azure Web Application Firewall**:

|Service|Protects Against|
|---|---|
|Azure DDoS Protection|Layer 3 & 4 network attacks|
|Azure WAF|Layer 7 application attacks|

Microsoft explicitly states that Azure DDoS Protection provides protection for Layers 3 and 4, while web applications require a WAF for Layer 7 application-layer protection.