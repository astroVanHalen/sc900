---
tags:
  - sc900
  - module
  - domain/MicrosoftComplianceSolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/04 - Microsoft Compliance Solutions
module: Insider Risk and Adaptive Protection
Clipping:
  - "[[_Describe insider risk management in Microsoft Purview]]"
  - "[[_Describe adaptive protection in Microsoft Purview]]"
---
## Related Notes
- [[Microsoft Purview Overview]]
- [[Information Protection and DLP]]
- [[Data Security Investigations and eDiscovery]]
- [[Data Lifecycle and Records Management]]
- [[Privacy, Priva, and Compliance Manager]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Purview Insider Risk Management helps organizations identify, investigate, and respond to potentially risky user activities.
- Insider risks can be malicious, accidental, or caused by compromised users.
- Insider Risk Management uses indicators, policies, and analytics to identify risky activities involving sensitive data.
- Adaptive Protection applies controls dynamically based on risk levels identified by Insider Risk Management.
- Together, Insider Risk Management and Adaptive Protection help reduce the risk of data loss, data theft, and inappropriate data handling.

---
## Key Terms
|Term|Definition|
|---|---|
|Insider Risk Management|Microsoft Purview solution that identifies and investigates potentially risky user behavior.|
|Insider Risk|Risk resulting from actions performed by users within an organization.|
|Adaptive Protection|Risk-based protection that dynamically adjusts controls based on user risk.|
|Risk Indicator|Activity that may signal potential insider risk.|
|Data Exfiltration|Unauthorized transfer of data outside the organization.|
|Policy|Set of rules used to identify and manage insider risk scenarios.|

---
# How It Works (Plain English)
Organizations trust employees, contractors, and partners to access sensitive information.
Sometimes risk occurs because of:
- Intentional theft
- Accidental sharing
- Careless behavior
- Compromised accounts
Insider Risk Management helps organizations:
### Step 1: Identify Risk Indicators
Examples include:
- Large file downloads
- Unusual data access
- External sharing
- Data transfers to personal storage
### Step 2: Generate Alerts
Policies detect activities that match risk scenarios.
### Step 3: Investigate Risk
Analysts review:
- User activities
- Risk indicators
- Supporting evidence
### Step 4: Apply Protection
Adaptive Protection can automatically increase protections based on risk level.

---
# What Problem Does This Solve
### Common Challenges
- Data theft
- Employee departures
- Sensitive data exposure
- Excessive sharing
- Insider threats
- Accidental data leakage
### Benefits
✅ Risk visibility
✅ Insider threat detection
✅ Investigation capabilities
✅ Dynamic protection
✅ Reduced data exposure
✅ Better compliance posture

---
# Exam Focus
## Insider Risk Management
Purpose:
> Detect and investigate risky user activity.
Examples include:
- Excessive data downloads
- Sensitive file access
- Suspicious sharing activity
- Data exfiltration attempts
### SC-900 Exam Clue
If the question asks:
> "How can an organization detect potentially risky employee behavior?"
Think:
> Insider Risk Management


---
## Risk Indicators
Insider Risk Management looks for indicators such as:
- Unusual behavior
- Sensitive data handling
- Policy violations
- Data movement activity
Risk indicators help determine whether a user activity warrants investigation.

---
## Adaptive Protection
Adaptive Protection uses risk information to automatically apply controls.
Examples:
- Restrict downloads
- Increase DLP enforcement
- Tighten sharing controls
- Apply stricter protections
### SC-900 Exam Clue
If the question mentions:
> "Apply stronger controls when user risk increases."
Think:
> Adaptive Protection


---
## Risk-Based Security
Adaptive Protection moves beyond static security controls.
Instead of:
- Same rules for everyone
It enables:
- Different controls based on risk levels
This is one of the biggest concepts from this module.

---
# Relationships
## Related
- [[Information Protection and DLP]]
- [[Data Security Investigations and eDiscovery]]
- [[Privacy, Priva, and Compliance Manager]]
## Compare
- [[Insider Risk Management vs DLP]]
- [[Adaptive Protection vs DLP]]
- [[Insider Risk vs External Threat]]

---
# Quick Check (Self-Test)
1. What is Insider Risk Management?
2. What types of activities can indicate insider risk?
3. What is Adaptive Protection?
4. How does Adaptive Protection use risk signals?
5. What is data exfiltration?
6. Why are risk indicators important?
---
# Common Exam Pitfalls
## Pitfall #1 – Insider Risk Does Not Mean Malicious Users
Many students assume insider risk always means a bad actor.
Insider risk can result from:
- Carelessness
- Accidental behavior
- Human error
- Compromised accounts
### Memory Trick
Insider Risk = Risky Behavior
Not necessarily:
Insider Risk = Malicious Intent

---
## Pitfall #2 – Insider Risk Management vs DLP
These tools often work together.

|Capability|Purpose|
|---|---|
|DLP|Prevent sensitive data sharing|
|Insider Risk Management|Detect risky user behavior|
Think:
DLP protects the data.
Insider Risk Management investigates the person interacting with the data.

---
## Pitfall #3 – Adaptive Protection Is Not Static
Traditional security:
- Same controls for all users
Adaptive Protection:
- Different controls based on user risk
This distinction is frequently tested conceptually.

---
## Pitfall #4 – Alerts Are Not Conclusions
An insider risk alert does not prove wrongdoing.
It identifies activity that deserves investigation.

---
# Notes
## Memory Aid
> Insider Risk Finds Risk
> Adaptive Protection Responds To Risk


---
## SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Risky employee activity|Insider Risk Management|
|Data theft concerns|Insider Risk Management|
|Unusual file downloads|Insider Risk Management|
|Dynamic controls|Adaptive Protection|
|Risk-based protection|Adaptive Protection|
|Data exfiltration|Insider Risk Management|

---

# One-Line Exam Summary
> Microsoft Purview Insider Risk Management detects and investigates potentially risky user behavior, while Adaptive Protection uses that risk information to dynamically apply stronger safeguards and reduce the likelihood of data loss or data theft.