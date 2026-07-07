---
tags:
  - sc900
  - module
  - domain/MicrosoftComplianceSolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/04 - Microsoft Compliance Solutions
module: Data Security Investigations and eDiscovery
Clipping:
  - "[[_Describe Microsoft Purview Data Security Investigations]]"
  - "[[_Describe Communication Compliance]]"
  - "[[_Describe eDiscovery]]"
  - "[[_Describe audit in Microsoft Purview]]"
---
## Related Notes
- [[Microsoft Purview Overview]]
- [[Information Protection and DLP]]
- [[Insider Risk and Adaptive Protection]]
- [[Data Lifecycle and Records Management]]
- [[Privacy, Priva, and Compliance Manager]]
- 
---
# Core Concepts
## Core Concept Summary
- Microsoft Purview provides investigation and forensic capabilities that help organizations examine security, compliance, legal, and regulatory events.
- Audit captures activity performed by users and administrators across Microsoft 365 services.
- eDiscovery helps organizations search, preserve, collect, and review content for legal and compliance investigations.
- Communication Compliance helps detect potentially inappropriate or risky communications.
- Data Security Investigations provides a centralized way to investigate incidents involving sensitive information.

---
## Key Terms
|Term|Definition|
|---|---|
|Audit|Record of activities performed across Microsoft 365 services.|
|Audit Log|Collection of recorded user and administrative activities.|
|eDiscovery|Process used to identify, preserve, collect, and review information for investigations.|
|Legal Hold|Preservation of content to prevent deletion during investigations.|
|Communication Compliance|Solution for detecting inappropriate, risky, or policy-violating communications.|
|Data Security Investigation|Investigation of incidents involving sensitive information and compliance risks.|
|Custodian|Person whose data may be relevant to an investigation.|

---
# How It Works (Plain English)
Organizations occasionally need to answer questions such as:
- Who accessed this file?
- Who deleted this email?
- What information was shared externally?
- What happened before a security incident?
- What communications occurred between specific users?
Microsoft Purview provides tools to investigate these situations.
### Audit
Audit records activity across Microsoft 365 services.
Examples:
- File access
- Deletion events
- Sign-ins
- Permission changes
- Administrative actions

---
### eDiscovery
eDiscovery helps investigators:
1. Search for relevant information.
2. Preserve important content.
3. Collect evidence.
4. Review information.
5. Export results if needed.

---
### Communication Compliance
Communication Compliance helps detect:
- Harassment
- Threatening language
- Policy violations
- Inappropriate communications
- Sensitive information sharing

---
### Data Security Investigations
Investigators can analyze:
- User actions
- File activity
- Security events
- Compliance incidents
- Sensitive data exposure

---
# What Problem Does This Solve
### Common Challenges
- Legal investigations
- Regulatory audits
- Insider incidents
- Suspicious communications
- Data exposure events
- Security investigations
### Benefits
✅ Activity visibility
✅ Evidence preservation
✅ Legal readiness
✅ Compliance support
✅ Communication monitoring
✅ Investigation capabilities

---
# Exam Focus
## Audit
Audit answers:
> What happened?
Audit logs provide evidence of activity that occurred within Microsoft 365.
### Examples
- User opened a file
- Administrator changed permissions
- Message was deleted
- Content was shared externally
### SC-900 Exam Clue
If a question asks:
> "How do I determine who performed an action?"
Think:
> Audit


---
## eDiscovery
eDiscovery answers:
> What information is relevant to this investigation?
Key concepts:
- Search
- Preserve
- Collect
- Review
- Export
### SC-900 Exam Clue
If a question mentions:
- Litigation
- Legal investigation
- Regulatory request
- Evidence preservation
Think:
> eDiscovery


---
## Legal Hold
Legal Hold prevents content from being permanently removed during investigations.
### Purpose
Ensure potentially relevant evidence remains available.
### SC-900 Exam Clue
If a question asks:
> "How do you keep content from being deleted during an investigation?"
Think:
> Legal Hold


---
## Communication Compliance
Communication Compliance monitors communications for policy violations.
Examples:
- Harassment
- Offensive language
- Threats
- Data sharing concerns
### SC-900 Exam Clue
If a question asks:
> "How can organizations identify inappropriate communications?"
Think:
> Communication Compliance

---
## Data Security Investigations
Data Security Investigations help security and compliance teams investigate events involving sensitive data.
Examples:
- Sensitive file exposure
- Data theft concerns
- Insider incidents
- Compliance violations

---
# Relationships
## Related
- [[Insider Risk and Adaptive Protection]]
- [[Information Protection and DLP]]
- [[Privacy, Priva, and Compliance Manager]]
## Compare
- [[Audit vs eDiscovery]]
- [[Communication Compliance vs Insider Risk]]
- [[Legal Hold vs Retention Policy]]
---
# Quick Check (Self-Test)
1. What is the purpose of audit logs?
2. What does eDiscovery help organizations do?
3. What is a Legal Hold?
4. What types of communications can Communication Compliance detect?
5. When would an organization use eDiscovery?
6. How do investigations benefit from audit data?

---
# Common Exam Pitfalls
## Pitfall #1 – Audit vs eDiscovery
These are frequently confused.

|Capability|Purpose|
|---|---|
|Audit|Records activities|
|eDiscovery|Finds and preserves information|
### Memory Trick
Audit = What Happened
eDiscovery = Find Evidence

---
## Pitfall #2 – Legal Hold vs Retention
|Capability|Purpose|
|---|---|
|Legal Hold|Preserve content for investigations|
|Retention Policy|Govern content lifecycle|
Legal Hold is investigation-focused.
Retention is lifecycle-focused.

---
## Pitfall #3 – Communication Compliance vs Insider Risk
|Solution|Focus|
|---|---|
|Communication Compliance|Communications|
|Insider Risk Management|User behavior|
The exam often presents both as answer choices.

---
## Pitfall #4 – Audit Logs Are Historical
Audit logs record activity that already occurred.
They do not actively prevent actions.

---
# Notes
## Memory Aid
> Audit = What Happened
> eDiscovery = Find It
> Communication Compliance = Watch Conversations


---
## SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Activity logs|Audit|
|Who did what|Audit|
|Legal investigation|eDiscovery|
|Evidence preservation|Legal Hold|
|Employee communications|Communication Compliance|
|Sensitive data investigation|Data Security Investigations|

---

# One-Line Exam Summary
> Microsoft Purview Audit, eDiscovery, Communication Compliance, and Data Security Investigations help organizations investigate incidents, preserve evidence, monitor communications, and support legal, regulatory, and compliance requirements.