---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Defender for Cloud Apps
link:
Clipping:
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Identity]]
- [[Defender for Office 365]]
- [[Portal and Security Copilot]]
---
# Core Concepts
## Core Concept Summary
- Microsoft Defender for Cloud Apps is Microsoft's Cloud Access Security Broker (CASB).
- Defender for Cloud Apps provides visibility into cloud application usage and risks.
- Defender for Cloud Apps helps discover and manage Shadow IT.
- Defender for Cloud Apps protects data across Microsoft and third-party cloud applications.
- Defender for Cloud Apps is integrated into Microsoft Defender XDR to provide cloud application security visibility.

---
## Key Terms
|Term|Definition|
|---|---|
|CASB|Cloud Access Security Broker; security solution that provides visibility and control over cloud applications.|
|Microsoft Defender for Cloud Apps|Microsoft's CASB solution for cloud application security.|
|Shadow IT|Cloud applications used without organizational approval or visibility.|
|App Governance|Monitoring and controlling cloud application activity.|
|Session Policy|Control that monitors or restricts user activity during a cloud application session.|
|Cloud Discovery|Capability that identifies cloud applications being used in the organization.|

---
## How It Works (Plain English)
Organizations often use hundreds or thousands of cloud applications.
Many are approved:
- Microsoft 365
- Salesforce
- ServiceNow
Others may be unknown to IT and security teams.
Defender for Cloud Apps helps organizations:
1. Discover cloud applications being used.
2. Assess risk levels.
3. Monitor user activity.
4. Protect sensitive data.
5. Apply governance controls.
This allows security teams to understand what cloud services are being used and whether those services introduce risk.
---
## What Problem Does This Solve
### Common Challenges
- Shadow IT
- Data leakage
- Unsanctioned applications
- Lack of cloud visibility
- Excessive cloud permissions
### Benefits
✅ Discovers cloud apps
✅ Provides cloud visibility
✅ Identifies Shadow IT
✅ Protects sensitive information
✅ Monitors user activity
✅ Enables cloud governance

---
## Exam Focus
### Cloud Access Security Broker (CASB)
Defender for Cloud Apps is Microsoft's CASB solution.
The SC-900 exam frequently associates:
|Requirement|Solution|
|---|---|
|Discover cloud apps|Defender for Cloud Apps|
|Manage Shadow IT|Defender for Cloud Apps|
|CASB functionality|Defender for Cloud Apps|
|Monitor cloud activity|Defender for Cloud Apps|

---
### Cloud Discovery
Cloud Discovery helps security teams:
- Identify cloud applications
- Understand usage patterns
- Assess risk levels
If a question mentions:
> "Users are installing and using cloud services without approval"
Think:
> Shadow IT
and
> Cloud Discovery
---
### Session Controls
Session controls allow organizations to:
- Monitor activity
- Restrict actions
- Protect sensitive information
Examples:
- Prevent file downloads
- Restrict copying data
- Monitor risky sessions

---
### App Governance
App Governance helps organizations:
- Understand cloud application behavior
- Identify risky activities
- Investigate suspicious application activity

---
## Relationships
### Related
- [[XDR Overview]]
- [[Defender for Identity]]
- [[Defender for Office 365]]
- [[Microsoft Defender XDR]]

### Compare
- [[Defender for Cloud Apps vs Defender for Endpoint]]
- [[CASB vs DLP]]
- [[Shadow IT vs Approved Applications]]

---
## Quick Check (Self-Test)
1. What is a CASB?
2. What Microsoft product provides CASB functionality?
3. What is Shadow IT?
4. What is Cloud Discovery?
5. What are session controls used for?
6. Why is cloud visibility important?

---
## Common Exam Pitfalls
### Pitfall #1 – Forgetting the CASB Acronym
This is one of the most common SC-900 questions.
Question:
> Which Microsoft product functions as a CASB?
Answer:
> Microsoft Defender for Cloud Apps
**Memorize this association.**


---
### Pitfall #2 – Shadow IT Questions
When a question discusses:
- Unsanctioned cloud applications
- Unknown SaaS services
- Unauthorized cloud usage
The answer is often:
> Defender for Cloud Apps
Specifically:
> Cloud Discovery


---
### Pitfall #3 – Confusing Defender for Cloud Apps with Defender for Cloud
|Product|Purpose|
|---|---|
|Defender for Cloud Apps|Cloud application security|
|Defender for Cloud|Cloud infrastructure security|

**Memory Trick**
Apps = SaaS Applications
Cloud = Azure / Infrastructure

---
### Pitfall #4 – Assuming It Only Works With Microsoft Services
Defender for Cloud Apps monitors:
- Microsoft cloud services
- Third-party cloud applications
The value is visibility across the broader cloud ecosystem.

---
## Notes
### Memory Aid
> Cloud Apps = CASB
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|CASB|Defender for Cloud Apps|
|Shadow IT|Defender for Cloud Apps|
|Cloud Discovery|Defender for Cloud Apps|
|SaaS visibility|Defender for Cloud Apps|
|Session controls|Defender for Cloud Apps|
|Cloud app governance|Defender for Cloud Apps|

---

## One-Line Exam Summary
> Microsoft Defender for Cloud Apps is Microsoft's CASB solution that provides cloud application visibility, Shadow IT discovery, session controls, cloud activity monitoring, and governance capabilities across Microsoft and third-party cloud services. 
---
After this, I would build **Defender for Identity** next, because it completes the core Defender XDR workload set (Email → Endpoint → Cloud Apps → Identity).