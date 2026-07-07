---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Exposure, Vulnerabilities, and Threat Intelligence
link:
Clipping:
  - "[[_Describe Microsoft Defender Vulnerability Management]]"
  - "[[_Describe Microsoft Defender Threat Intelligence]]"
  - "[[_Describe Microsoft Security Exposure Management]]"
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Identity]]
- [[Portal and Security Copilot]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Defender Vulnerability Management helps organizations discover, assess, prioritize, and remediate device vulnerabilities.
- Microsoft Defender Threat Intelligence provides insights into threat actors, infrastructure, indicators of compromise (IOCs), and attacker activity.
- Microsoft Security Exposure Management helps organizations understand and prioritize overall security exposure across the environment.
- Together, these capabilities help security teams understand risk, prioritize remediation, and improve security posture.
- These services enhance Microsoft Defender XDR by adding contextual risk analysis and threat visibility.

---
## Key Terms
|Term|Definition|
|---|---|
|Vulnerability|A weakness that could be exploited by an attacker.|
|Vulnerability Management|The process of identifying, assessing, prioritizing, and remediating vulnerabilities.|
|Threat Intelligence|Information about threat actors, attack infrastructure, campaigns, and indicators of compromise.|
|Indicator of Compromise (IOC)|Evidence that a system or account may have been compromised.|
|Exposure Management|Process of identifying and prioritizing organizational security exposure.|
|Security Posture|An organization's overall security readiness and risk level.|

---
## How It Works (Plain English)
Organizations face thousands of security findings.
Not all risks are equally important.
These solutions help answer three questions:
### 1. What weaknesses exist?
Defender Vulnerability Management identifies:
- Missing patches
- Weak configurations
- Outdated software
- Known vulnerabilities
### 2. What threats are active?
Defender Threat Intelligence provides:
- Threat actor information
- Active campaigns
- Known attacker infrastructure
- Indicators of compromise
### 3. What should we fix first?
Security Exposure Management:
- Prioritizes risk
- Identifies critical exposure paths
- Helps focus remediation efforts
- Improves security posture

---
## What Problem Does This Solve
### Common Challenges
- Too many vulnerabilities
- Limited security resources
- Unknown exposure paths
- Emerging threats
- Difficulty prioritizing remediation
### Benefits
✅ Risk-based prioritization
✅ Threat visibility
✅ Vulnerability tracking
✅ Exposure analysis
✅ Better remediation decisions
✅ Improved security posture

---
## Exam Focus
### Defender Vulnerability Management
Purpose:
> Discover and prioritize vulnerabilities.
Key capabilities:
- Vulnerability discovery
- Risk prioritization
- Security recommendations
- Remediation tracking
**SC-900 Association**
If the question mentions:
- Missing patches
- Device weaknesses
- Software vulnerabilities
Think:
> Defender Vulnerability Management


---
### Defender Threat Intelligence
Purpose:
> Understand threats and adversaries.
Provides visibility into:
- Threat actors
- Infrastructure
- Campaigns
- Indicators of compromise
**SC-900 Association**
If the question mentions:
- Threat actors
- IOC analysis
- Adversary information
Think:
> Defender Threat Intelligence


---
### Security Exposure Management
Purpose:
> Understand overall organizational exposure.
Focuses on:
- Attack paths
- Security posture
- Risk prioritization
- Exposure reduction
**SC-900 Association**
If the question mentions:
- Exposure
- Prioritized risk
- Security posture improvement
Think:
> Security Exposure Management


---
## Relationships
### Related
- [[Defender for Endpoint]]
- [[Defender for Identity]]
- [[XDR Overview]]
- [[Microsoft Defender for Cloud]]
### Compare
- [[TVM vs Exposure Management]]
- [[Threat Intelligence vs Threat Hunting]]
- [[Vulnerability vs Threat]]

---
## Quick Check (Self-Test)
1. What does Defender Vulnerability Management do?
2. What is an IOC?
3. What is the purpose of Defender Threat Intelligence?
4. What is the goal of Security Exposure Management?
5. What is the difference between a vulnerability and a threat?
6. Why is prioritization important?

---
## Common Exam Pitfalls
### Pitfall #1 – Vulnerabilities vs Threats
These concepts are often confused.
|Vulnerability|Threat|
|---|---|
|Weakness|Potential attacker|
|Something that can be exploited|Something attempting exploitation|
**Memory Trick**
A vulnerability is a door.
A threat is the person trying to open it.

---
### Pitfall #2 – Vulnerability Management vs Exposure Management
|Capability|Focus|
|---|---|
|Vulnerability Management|Individual weaknesses|
|Exposure Management|Overall organizational risk|
**Memory Trick**
TVM = Find Weaknesses
Exposure Management = Prioritize Risk

---
### Pitfall #3 – Threat Intelligence vs Threat Hunting
|Capability|Purpose|
|---|---|
|Threat Intelligence|Information about threats|
|Threat Hunting|Searching for threats|
Threat Intelligence provides knowledge.
Threat Hunting uses that knowledge.

---
### Pitfall #4 – Risk Prioritization
The exam often focuses on:
> "How do we know what to fix first?"
The best answer is often:
> Security Exposure Management
not simply vulnerability scanning.
---
## Notes
### Memory Aid
> Vulnerability = Weakness
> Threat Intelligence = Attacker Knowledge
> Exposure Management = Risk Prioritization


---
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Missing patches|Vulnerability Management|
|Device weaknesses|Vulnerability Management|
|Threat actors|Threat Intelligence|
|Indicators of compromise|Threat Intelligence|
|Attack paths|Exposure Management|
|Organizational risk|Exposure Management|
|Security posture prioritization|Exposure Management|

---
## One-Line Exam Summary
> Microsoft Defender Vulnerability Management identifies weaknesses, Microsoft Defender Threat Intelligence provides visibility into attackers and campaigns, and Microsoft Security Exposure Management helps organizations prioritize and reduce overall security risk.