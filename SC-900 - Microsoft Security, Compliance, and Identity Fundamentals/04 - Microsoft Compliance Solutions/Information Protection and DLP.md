---
tags:
  - sc900
  - module
  - domain/MicrosoftComplianceSolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/04 - Microsoft Compliance Solutions
module: Information Protection and DLP
Clipping:
  - "[[_Describe the data classification capabilities of Microsoft Purview Information Protection]]"
  - "[[_Describe sensitivity labels and policies in Microsoft Purview Information Protection]]"
  - "[[_Describe data loss prevention in Microsoft Purview]]"
---
## Related Notes
- [[Microsoft Purview Overview]]
- [[Insider Risk and Adaptive Protection]]
- [[Data Security Investigations and eDiscovery]]
- [[Data Lifecycle and Records Management]]
- [[Privacy, Priva, and Compliance Manager]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Purview Information Protection helps organizations discover, classify, label, and protect sensitive information.
- Sensitivity labels allow organizations to classify information based on sensitivity levels.
- Protection can include encryption, access restrictions, and content markings.
- Microsoft Purview Data Loss Prevention (DLP) helps prevent sensitive information from being shared inappropriately.
- Information Protection and DLP work together to reduce data exposure and support compliance requirements.

---
## Key Terms
|Term|Definition|
|---|---|
|Information Protection|Microsoft Purview solution for discovering, classifying, labeling, and protecting sensitive information.|
|Data Classification|Identifying and categorizing information based on sensitivity and importance.|
|Sensitivity Label|Classification label that applies protection and handling rules to content.|
|Label Policy|Policy used to publish labels to users and locations.|
|Encryption|Protection that restricts access to sensitive information.|
|Data Loss Prevention (DLP)|Controls that prevent sensitive information from leaving the organization inappropriately.|
|Sensitive Information Type (SIT)|Built-in or custom pattern used to identify sensitive information.|

---
# How It Works (Plain English)
Organizations often have sensitive information scattered across:
- Email
- Teams
- SharePoint
- OneDrive
- Documents
The challenge is determining:
- What information is sensitive?
- How sensitive is it?
- Who should access it?
- How should it be protected?
Microsoft Purview helps by:
### Step 1: Identify Sensitive Information
Examples include:
- Credit card numbers
- Social Security numbers
- Health information
- Financial data
### Step 2: Classify Information
Information is categorized according to sensitivity.
Examples:
- Public
- Internal
- Confidential
- Highly Confidential
### Step 3: Apply Labels
Sensitivity labels can:
- Classify content
- Encrypt content
- Restrict access
- Apply visual markings
### Step 4: Prevent Data Loss
DLP policies monitor and control how sensitive information is used and shared.

---
# What Problem Does This Solve
### Common Challenges
- Data leakage
- Oversharing
- Regulatory requirements
- Accidental disclosure
- Unauthorized sharing
### Benefits
✅ Information classification
✅ Data protection
✅ Encryption
✅ Access control
✅ Data loss prevention
✅ Regulatory compliance

---
# Exam Focus
## Data Classification
Classification helps organizations understand:
- What data exists
- How sensitive it is
- How it should be protected
### SC-900 Exam Clue
If a question asks:
> "How do organizations identify and categorize sensitive information?"
Think:
> Data Classification


---
## Sensitivity Labels
Sensitivity labels are one of the most tested Purview topics.
Labels can:
- Classify information
- Apply encryption
- Restrict access
- Add content markings
### Examples
- Public
- General
- Confidential
- Highly Confidential
### SC-900 Exam Clue
If a question asks:
> "How do you protect a confidential document?"
Think:
> Sensitivity Labels


---
## Label Policies
Labels do nothing until they are published.
Label policies are used to:
- Assign labels to users
- Define where labels appear
- Make labels available
### Simple Rule
Sensitivity Label = Protection Rules
Label Policy = Distribution Mechanism

---
## Data Loss Prevention (DLP)
DLP prevents sensitive information from leaving the organization.
Examples:
- Prevent sending credit card numbers
- Prevent sharing SSNs externally
- Warn users before sharing sensitive content
- Block sensitive data transmission
### SC-900 Exam Clue
If a question says:
> "Prevent users from sharing confidential information outside the organization."
Think:
> DLP


---
## Sensitive Information Types (SITs)
Purview identifies sensitive data using Sensitive Information Types.
Examples:
- Credit card numbers
- Passport numbers
- Tax identifiers
- Healthcare information
### SC-900 Exam Clue
If the exam asks:
> "How does Purview identify sensitive information?"
Think:
> Sensitive Information Types


---
# Relationships
## Related
- [[Microsoft Purview Overview]]
- [[Data Lifecycle and Records Management]]
- [[Privacy and Compliance Management]]
## Compare
- [[Sensitivity Labels vs DLP]]
- [[Classification vs Protection]]
- [[Label vs Label Policy]]

---
# Quick Check (Self-Test)
1. What is Microsoft Purview Information Protection?
2. What is a sensitivity label?
3. What is a label policy?
4. What is Data Loss Prevention?
5. What is a Sensitive Information Type?
6. How do Information Protection and DLP work together?

---
# Common Exam Pitfalls
## Pitfall #1 – Sensitivity Labels vs DLP
These are frequently confused.

|Capability|Purpose|
|---|---|
|Sensitivity Labels|Classify and protect content|
|DLP|Prevent inappropriate sharing|
### Memory Trick
Labels Protect
DLP Prevents

---
## Pitfall #2 – Labels vs Label Policies
|Component|Purpose|
|---|---|
|Sensitivity Label|Contains protection settings|
|Label Policy|Publishes labels|
Think:
Label = Rules
Policy = Delivery

---
## Pitfall #3 – Classification Does Not Automatically Mean Protection
Classification identifies information.
Protection controls access to information.
The exam often separates these concepts.

---
## Pitfall #4 – DLP Is Not Encryption
Encryption protects content.
DLP controls content movement and sharing.
Both may be used together.

---
# Notes
## Memory Aid
> Classify → Label → Protect → Prevent Loss
This is the core flow of Microsoft Purview Information Protection.


---
## SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Data classification|Information Protection|
|Confidential documents|Sensitivity Labels|
|Encryption|Sensitivity Labels|
|Controlled sharing|DLP|
|Credit card detection|Sensitive Information Types|
|Prevent external sharing|DLP|

---

# One-Line Exam Summary
> Microsoft Purview Information Protection discovers, classifies, labels, and protects sensitive information, while Data Loss Prevention (DLP) prevents sensitive data from being shared, exposed, or transmitted in violation of organizational policies.