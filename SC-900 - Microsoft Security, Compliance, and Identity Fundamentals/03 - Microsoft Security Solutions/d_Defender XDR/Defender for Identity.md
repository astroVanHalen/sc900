---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Defender for Identity
link:
Clipping:
  - "[[_Describe Microsoft Defender for Identity]]"
---
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Cloud Apps]]
- [[Exposure, Vulnerabilities, and Threat Intelligence]]
- [[Portal and Security Copilot]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Defender for Identity helps detect, investigate, and respond to identity-based threats.
- Defender for Identity monitors Active Directory and Microsoft Entra-related activities for suspicious behavior.
- Defender for Identity helps identify compromised accounts, lateral movement, credential theft, and privilege escalation attacks.
- Defender for Identity contributes identity signals to Microsoft Defender XDR.
- Defender for Identity provides visibility into attacks that target user identities and authentication systems.

---
## Key Terms
|Term|Definition|
|---|---|
|Microsoft Defender for Identity|Identity-focused security solution that detects threats against identities and authentication systems.|
|Identity|A user, service account, or entity that can authenticate to systems and resources.|
|Lateral Movement|Technique used by attackers to move between systems after gaining initial access.|
|Credential Theft|Attack involving the theft of usernames, passwords, tickets, hashes, or authentication secrets.|
|Privilege Escalation|Process by which an attacker gains elevated permissions.|
|Reconnaissance|Attack phase where attackers gather information about users, devices, and systems.|

---
## How It Works (Plain English)
Attackers often target identities because identities provide access to systems, applications, and data.
Defender for Identity continuously analyzes:
- User authentications
- Sign-in activities
- Identity behaviors
- Directory activities
- Privileged account usage
The service looks for suspicious patterns that may indicate:
- Stolen credentials
- Compromised accounts
- Pass-the-Hash attacks
- Pass-the-Ticket attacks
- Lateral movement activity
- Privilege escalation attempts
When suspicious activity is detected:
1. Defender for Identity generates an alert.
2. Identity signals are correlated with activity from other Defender products.
3. Defender XDR builds a unified incident.
4. Security teams investigate and respond.

---
## What Problem Does This Solve
### Common Identity Threats
- Stolen passwords
- Credential theft
- Privilege escalation
- Lateral movement
- Identity reconnaissance
- Compromised administrator accounts
### Benefits
✅ Identity visibility
✅ User behavior monitoring
✅ Threat detection
✅ Credential theft detection
✅ Attack-path visibility
✅ Identity-based incident correlation

---
## Exam Focus
### Identities Are a Primary Target
Modern attackers frequently target:
- User accounts
- Administrative accounts
- Authentication systems
Why?
Because controlling an identity often provides access to multiple resources.

---
### Lateral Movement Detection
One of the core capabilities of Defender for Identity.
Attackers often:
1. Compromise one account.
2. Move to another system.
3. Compromise additional accounts.
4. Expand access throughout the environment.
Defender for Identity helps identify this activity.
**SC-900 Keyword**
> Lateral Movement = Defender for Identity


---
### Credential Theft Detection
Defender for Identity helps identify:
- Stolen credentials
- Suspicious authentication activity
- Unusual login behavior
If an exam question focuses on stolen credentials or suspicious authentication activity, Defender for Identity is often the answer.

---
### Privilege Escalation
Attackers frequently attempt to gain additional permissions.
Defender for Identity helps identify:
- Abnormal privilege use
- Escalation attempts
- High-risk account activity

---
## Relationships
### Related
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Cloud Apps]]
- [[Microsoft Entra ID]]
### Compare
- [[Defender for Identity vs Defender for Endpoint]]
- [[Authentication vs Authorization]]
- [[Credential Theft vs Privilege Escalation]]

---
## Quick Check (Self-Test)
1. What does Microsoft Defender for Identity protect?
2. What is lateral movement?
3. What is credential theft?
4. Why are identities attractive attack targets?
5. What is privilege escalation?
6. How does Defender for Identity contribute to Defender XDR?

---
## Common Exam Pitfalls
### Pitfall #1 – Defender for Identity vs Microsoft Entra ID
These services are often confused.

|Service|Primary Purpose|
|---|---|
|Microsoft Entra ID|Identity and access management|
|Defender for Identity|Identity threat detection|

**Memory Trick**
Entra ID = Manage Identities
Defender for Identity = Protect Identities

---
### Pitfall #2 – Defender for Identity vs Defender for Endpoint
These products often appear in the same scenario.

|Product|Focus|
|---|---|
|Defender for Endpoint|Devices|
|Defender for Identity|User identities|
Ask yourself:
> Is the threat about a device or a user account?


---
### Pitfall #3 – Lateral Movement Questions
A very common SC-900 exam clue.
If a question describes:
- An attacker moving between systems
- Expansion after initial compromise
- Internal attacker activity
Think:
> Defender for Identity


---
### Pitfall #4 – Credential Theft vs Authentication
Credential theft is not normal authentication.
Credential theft involves:
- Stealing passwords
- Stealing hashes
- Stealing tickets
- Impersonating users
Defender for Identity helps identify these attacks.

---
## Notes
### Memory Aid
> Defender for Identity = Protect the User


### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Credential theft|Defender for Identity|
|Stolen passwords|Defender for Identity|
|Lateral movement|Defender for Identity|
|Privilege escalation|Defender for Identity|
|Identity attacks|Defender for Identity|
|Suspicious authentication activity|Defender for Identity|

---
## One-Line Exam Summary
> Microsoft Defender for Identity protects user identities by detecting credential theft, suspicious authentication activity, privilege escalation, reconnaissance, and lateral movement attacks while providing identity signals to Microsoft Defender XDR.