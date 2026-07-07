---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Defender for Endpoint
link:
Clipping:
  - "[[_Describe Microsoft Defender for Endpoint]]"
  - "[[_Describe Microsoft Defender Vulnerability Management]]"
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Office 365]]
- [[Defender for Identity]]
- [[Exposure, Vulnerabilities, and Threat Intelligence]]
- [[Portal and Security Copilot]]
---
# Core Concepts
## Core Concept Summary
- Microsoft Defender for Endpoint (MDE) is Microsoft's endpoint security platform.
- Defender for Endpoint helps organizations prevent, detect, investigate, and respond to threats on devices.
- Defender for Endpoint combines endpoint protection, Endpoint Detection and Response (EDR), threat intelligence, and automated investigation capabilities.
- Defender Vulnerability Management helps identify, prioritize, and remediate security weaknesses on devices.
- Defender for Endpoint is a core component of Microsoft Defender XDR.
---
## Key Terms
|Term|Definition|
|---|---|
|Endpoint|Any device connected to a network such as laptops, desktops, servers, and mobile devices.|
|Microsoft Defender for Endpoint (MDE)|Microsoft's endpoint security platform.|
|EDR|Endpoint Detection and Response; detects and investigates suspicious device activity.|
|Automated Investigation and Response (AIR)|Automatically investigates alerts and performs remediation actions.|
|Threat & Vulnerability Management (TVM)|Capability that identifies and prioritizes device vulnerabilities.|
|Attack Surface Reduction (ASR)|Rules that reduce opportunities for attackers to exploit devices.|

---
## How It Works (Plain English)
Defender for Endpoint continuously monitors devices.
It analyzes:
- Device activity
- Running processes
- User actions
- Network connections
- Security events

When suspicious activity occurs:

	Device Activity
	        ↓
	Threat Detection
	        ↓
	Alert
	        ↓
	Investigation
	        ↓
	Response

Defender for Endpoint can:
- Detect malware
- Detect ransomware
- Detect suspicious behavior
- Generate alerts
- Correlate activity into incidents
- Assist remediation activities
Through Defender XDR, endpoint activity is correlated with:
- Email activity
- Identity activity
- Cloud application activity
to build a complete attack story.

---
## What Problem Does This Solve
### Common Endpoint Threats
- Malware
- Ransomware
- Exploits
- Credential theft
- Lateral movement
- Device compromise
### Benefits
✅ Endpoint visibility
✅ Threat detection
✅ Automated investigation
✅ Threat hunting
✅ Vulnerability management
✅ Incident correlation

---
## Exam Focus
### Endpoint Detection and Response (EDR)
EDR helps:
- Detect suspicious activity
- Investigate attacks
- Respond to threats
**SC-900 Keyword**
> Behavioral detection on devices = EDR
> 
---
### Threat & Vulnerability Management (TVM)
TVM helps organizations:
- Discover vulnerabilities
- Prioritize risks
- Track remediation
- Improve device security posture
Think:

	What is vulnerable?
	      ↓
	How risky is it?
	      ↓
	Fix it
### Automated Investigation and Response (AIR)
Defender for Endpoint can:
- Investigate alerts automatically
- Analyze evidence
- Recommend actions
- Perform remediation
**Exam Keyword**
> Automated remediation = AIR
> 
---
### Attack Surface Reduction (ASR)
ASR reduces opportunities for attack.
Examples include:
- Blocking risky behaviors
- Restricting exploit techniques
- Limiting malicious processes

---
## Relationships
### Related
- [[XDR Overview]]
- [[Defender for Identity]]
- [[Defender for Office 365]]
- [[Exposure, Vulnerabilities, and Threat Intelligence]]
### Compare
- [[EDR vs Antivirus]]
- [[TVM vs Security Exposure Management]]
- [[Defender for Endpoint vs Defender for Identity]]

---
## Quick Check (Self-Test)
1. What is Microsoft Defender for Endpoint?
2. What does EDR stand for?
3. What is the purpose of Threat & Vulnerability Management?
4. What does AIR do?
5. What is an endpoint?
6. What is Attack Surface Reduction?

---
## Common Exam Pitfalls
### Pitfall #1 – EDR vs Antivirus
Many students assume Defender for Endpoint is simply antivirus.

|Antivirus|EDR|
|---|---|
|Detects malware|Detects broader suspicious activity|
|Signature-based focus|Behavioral analysis focus|
|Limited investigation|Full investigation capabilities|

**SC-900 Shortcut**
Antivirus = Protection
EDR = Detection + Investigation
### Pitfall #2 – TVM vs Exposure Management
These concepts appear very similar.

|Capability|Focus|
|---|---|
|TVM|Device vulnerabilities|
|Exposure Management|Organizational risk exposure|
**Memory Trick**
TVM = Device Weaknesses
Exposure Management = Enterprise Risk
### Pitfall #3 – Defender for Endpoint vs Defender for Identity
Frequently tested comparison.

|Product|Protects|
|---|---|
|Defender for Endpoint|Devices|
|Defender for Identity|Identities|
Remember:

	Device Problem?
	      ↓
	Defender for Endpoint

	Identity Problem?
	      ↓
	Defender for Identity
### Pitfall #4 – AIR Is Not Sentinel Automation
AIR belongs to Defender for Endpoint.
Sentinel uses:
- Playbooks
- SOAR
Defender for Endpoint uses:
- Automated Investigation and Response (AIR)
Different technologies.
---
## Notes
### Memory Aid
> Endpoint = Device Protection
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Device security|Defender for Endpoint|
|Behavioral threat detection|EDR|
|Device vulnerabilities|TVM|
|Automated remediation|AIR|
|Attack surface reduction|ASR|
|Endpoint security platform|Defender for Endpoint|
## One-Line Exam Summary
> Microsoft Defender for Endpoint is Microsoft's endpoint security platform that uses EDR, Threat & Vulnerability Management, Attack Surface Reduction, and Automated Investigation and Response to protect devices from malware, ransomware, exploits, and advanced attacks while integrating with Microsoft Defender XDR.