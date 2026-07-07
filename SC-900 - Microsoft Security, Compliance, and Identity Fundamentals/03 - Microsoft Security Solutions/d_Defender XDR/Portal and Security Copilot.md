---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Portal and Security Copilot
link:
Clipping:
  - "[[_Describe the Microsoft Defender portal]]"
  - "[[_Describe Copilot integration with Microsoft Defender XDR]]"
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Cloud Apps]]
- [[Defender for Identity]]
- [[Exposure, Vulnerabilities, and Threat Intelligence]]
- [[Sentinel Integration with Security Copilot]]

---
# Core Concepts
## Core Concept Summary
- The Microsoft Defender portal provides a unified security operations experience.
- Security teams use the portal to view alerts, incidents, investigations, recommendations, and security posture information.
- Microsoft Security Copilot integrates with Defender XDR to accelerate investigations through AI-powered assistance.
- Security Copilot can summarize incidents, explain attacker activity, generate hunting queries, and recommend next steps.
- Together, Defender XDR and Security Copilot help analysts investigate threats more efficiently.
---
## Key Terms
|Term|Definition|
|---|---|
|Microsoft Defender Portal|Unified interface for Microsoft security operations.|
|Incident|Collection of related alerts representing a broader security event.|
|Alert|Individual security detection.|
|Security Copilot|AI-powered security assistant that helps analysts investigate and respond to threats.|
|Prompt|Natural language request submitted to Security Copilot.|
|Hunting Query|Query used to search for indicators of compromise and suspicious activity.|
---
## How It Works (Plain English)
The Defender Portal serves as the central location for security operations.
Security teams can:
- View incidents
- Investigate alerts
- Monitor recommendations
- Review device inventory
- Review exposure information
- Access Defender XDR capabilities
Security Copilot enhances this experience by allowing analysts to ask questions using natural language.
Examples:
- Summarize this incident.
- Explain what happened.
- What devices were affected?
- What should I investigate next?
- Generate a hunting query.
Instead of manually reviewing hundreds of events, analysts can use AI-assisted investigations to accelerate response.
---
## What Problem Does This Solve
### Common Challenges
- Alert fatigue
- Large amounts of security data
- Slow investigations
- Security staffing shortages
- Complex attack chains
### Benefits
✅ Unified security operations
✅ Centralized investigations
✅ AI-assisted analysis
✅ Faster incident response
✅ Simplified threat hunting
✅ Improved analyst productivity
---
## Exam Focus
### Microsoft Defender Portal
The portal provides centralized access to:
- Incidents
- Alerts
- Devices
- Identities
- Recommendations
- Investigations
- Exposure insights
**SC-900 Association**
If a question asks:
> Where do security teams investigate incidents?
Think:
> Microsoft Defender Portal
---
### Security Copilot
Security Copilot helps analysts:
- Summarize incidents
- Explain attack activity
- Generate hunting queries
- Recommend next investigation steps
- Accelerate security operations
Think of Copilot as:
> AI-powered assistance for security analysts.
---
### Natural Language Investigation
Security Copilot allows analysts to interact with security data using natural language.
Examples:
- Explain this attack.
- Show affected devices.
- Summarize the incident.
- Generate a hunting query.
No deep query language knowledge is required for basic investigations.
---
### Hunting Assistance
Security Copilot can help generate hunting queries based on natural language prompts.
This reduces the time required to perform threat hunting activities.
---
## Relationships
### Related
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Cloud Apps]]
- [[Defender for Identity]]
- [[Microsoft Sentinel]]
- [[Sentinel - Security Copilot]]
### Compare
- [[Security Copilot vs Traditional Investigation]]
- [[Defender Portal vs Microsoft Sentinel]]
- [[Alert vs Incident]]
---
## Quick Check (Self-Test)
1. What is the purpose of the Microsoft Defender portal?
2. What is Microsoft Security Copilot?
3. How does Security Copilot assist investigations?
4. What is a prompt?
5. What information can analysts access in the Defender portal?
6. How does Copilot improve analyst efficiency?
---
## Common Exam Pitfalls
### Pitfall #1 – Security Copilot Is Not Defender XDR
These products work together but are different.
|Product|Purpose|
|---|---|
|Defender XDR|Threat detection and response platform|
|Security Copilot|AI-powered investigation assistant|
**Memory Trick**
Defender XDR = Security Platform
Security Copilot = Security Assistant
---
### Pitfall #2 – Portal vs Product
Students sometimes confuse the portal and the Defender products.
The portal is:
- The interface
The Defender products are:
- Defender for Endpoint
- Defender for Office 365
- Defender for Identity
- Defender for Cloud Apps
Think:
> Portal = Where you work
---
### Pitfall #3 – Copilot Does Not Replace Analysts
Security Copilot assists analysts.
It helps:
- Investigate
- Explain
- Summarize
- Recommend
Analysts still make security decisions.
---
### Pitfall #4 – Sentinel Copilot vs Defender Copilot
Both use Microsoft Security Copilot.
The difference is the underlying data source.
|Environment|Primary Data|
|---|---|
|Defender XDR|Defender incidents and signals|
|Sentinel|SIEM data and incidents|
The AI experience is similar.
---
## Notes
### Memory Aid
> Defender Portal = Investigate
> Security Copilot = Explain
---
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Central security portal|Defender Portal|
|Incident investigation|Defender Portal|
|AI-powered security assistant|Security Copilot|
|Natural language security analysis|Security Copilot|
|Incident summarization|Security Copilot|
|Hunting query generation|Security Copilot|
---
## Flashcards
**Q:** What is the Microsoft Defender portal?
**A:** A unified portal for Microsoft security operations.
---
**Q:** What is Microsoft Security Copilot?
**A:** An AI-powered security assistant.
---
**Q:** What can Security Copilot do?
**A:** Summarize incidents, explain attacks, generate hunting queries, and assist investigations.
---
**Q:** What is a prompt?
**A:** A natural language request submitted to Security Copilot.
---
**Q:** Where are Defender XDR incidents investigated?
**A:** Microsoft Defender Portal.
---
## One-Line Exam Summary
> The Microsoft Defender portal provides a unified security operations experience, while Microsoft Security Copilot enhances investigations by using AI to summarize incidents, explain attacks, generate hunting queries, and help analysts respond to threats more efficiently.