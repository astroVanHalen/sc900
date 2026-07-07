---
tags:
  - sc900
  - module
  - domain/MicrosoftComplianceSolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/04 - Microsoft Compliance Solutions
module: Data Lifecycle and Records Management
Clipping:
  - "[[_Describe Data Lifecycle Management]]"
  - "[[_Describe Microsoft Purview Records Management]]"
---
## Related Notes
- [[Microsoft Purview Overview]]
- [[Information Protection and DLP]]
- [[Data Security Investigations and eDiscovery]]
- [[Privacy, Priva, and Compliance Manager]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Purview Data Lifecycle Management helps organizations retain and delete information according to business, legal, and regulatory requirements.
- Data Lifecycle Management uses retention policies and retention labels to manage content throughout its lifecycle.
- Microsoft Purview Records Management helps organizations manage information as official business records.
- Records can be protected from modification or deletion while regulatory requirements are satisfied.
- Data Lifecycle Management and Records Management help organizations reduce risk by controlling how long information is retained and when it is disposed of.

---
## Key Terms
|Term|Definition|
|---|---|
|Data Lifecycle Management|Managing information throughout its lifecycle, including retention and deletion.|
|Retention Policy|Policy that automatically retains or deletes content after a specified period.|
|Retention Label|Label assigned to content that determines retention behavior.|
|Records Management|Managing business records according to legal, regulatory, and organizational requirements.|
|Record|Content formally designated as a business record.|
|Disposition|Permanent deletion of content after retention requirements have been satisfied.|

---
# How It Works (Plain English)
Organizations cannot keep every file forever.
At the same time, some information must be retained for:
- Legal requirements
- Regulatory obligations
- Business needs
- Industry standards
Microsoft Purview helps organizations manage this process.
### Step 1: Determine Retention Requirements
Examples:
- Keep financial records for 7 years.
- Retain employee records for 5 years.
- Delete temporary documents after 1 year.

---
### Step 2: Apply Retention Controls
Organizations use:
- Retention Policies
- Retention Labels
to automatically manage content.

---
### Step 3: Retain Content
Purview preserves information for the required retention period.
Even if users attempt to delete it, content can remain protected.

---
### Step 4: Dispose of Content
After the retention period ends:
- Content may be deleted automatically.
- Organizations may review content before deletion.
- Records can be formally disposed of.

---
# What Problem Does This Solve
### Common Challenges
- Excessive data storage
- Regulatory retention requirements
- Legal obligations
- Inconsistent deletion practices
- Difficulty managing records
### Benefits
✅ Automated retention
✅ Regulatory compliance
✅ Reduced storage risk
✅ Consistent lifecycle management
✅ Improved records governance
✅ Controlled disposition

---
# Exam Focus
## Retention Policies
Retention policies apply retention settings broadly across locations.
Examples:
- Exchange
- SharePoint
- OneDrive
- Teams
### SC-900 Exam Clue
If a question asks:
> "How do you automatically keep content for a specific number of years?"
Think:
> Retention Policy


---
## Retention Labels
Retention labels are applied to specific content.
Labels can:
- Retain content
- Delete content
- Trigger disposition review
- Declare records
### Simple Rule
Retention Policy = Broad Scope
Retention Label = Individual Content

---
## Records Management
Records Management is used when content must be formally treated as a business record.
Examples:
- Contracts
- Financial records
- Compliance documents
- Legal records
### SC-900 Exam Clue
If the question mentions:
> Official records
Think:
> Records Management


---
## Records vs Regular Content
Not all information is a record.
Records are content that:
- Must be preserved
- Must remain trustworthy
- Must satisfy regulatory requirements
This distinction appears frequently in SC-900 questions.

---
## Disposition
Disposition is the process of permanently removing content after retention requirements have been met.
### SC-900 Exam Clue
If a question asks:
> "What happens after retention requirements are satisfied?"
Think:
> Disposition


---
# Relationships
## Related
- [[Information Protection and DLP]]
- [[Data Security Investigations and eDiscovery]]
- [[Privacy, Priva, and Compliance Manager]]
## Compare
- [[Retention Policy vs Retention Label]]
- [[Record vs Regular Content]]
- [[Legal Hold vs Retention]]

---
# Quick Check (Self-Test)
1. What is Data Lifecycle Management?
2. What is a retention policy?
3. What is a retention label?
4. What is Records Management?
5. What is a business record?
6. What is disposition?

---
# Common Exam Pitfalls
## Pitfall #1 – Retention Policy vs Retention Label
These are frequently confused.

|Capability|Purpose|
|---|---|
|Retention Policy|Applies broadly across locations|
|Retention Label|Applied to specific content|
### Memory Trick
Policy = Many Items
Label = Specific Item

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