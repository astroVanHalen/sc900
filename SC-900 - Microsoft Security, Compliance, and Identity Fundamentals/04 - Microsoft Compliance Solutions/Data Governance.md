---
tags:
  - sc900
  - module
  - domain/MicrosoftComplianceSolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/04 - Microsoft Compliance Solutions
module: Data Governance
Clipping:
  - "[[_Describe the concepts and benefits of data governance]]"
  - "[[_Describe Microsoft Purview Data Map]]"
  - "[[_Describe Microsoft Purview Unified Catalog]]"
---
## Related Notes
- [[Microsoft Purview Overview]]
- [[Information Protection and DLP]]
- [[Data Lifecycle and Records Management]]
- [[Privacy, Priva, and Compliance Manager]]

---
# Core Concepts
## Core Concept Summary
- Data governance helps organizations understand, manage, and trust their data.
- Microsoft Purview Data Governance provides visibility into data assets across the organization.
- Microsoft Purview Data Map creates a centralized inventory of discovered data assets.
- Microsoft Purview Unified Catalog helps users find, understand, and work with organizational data.
- Data governance helps organizations improve data quality, discoverability, compliance, and decision-making.

---
## Key Terms
|Term|Definition|
|---|---|
|Data Governance|Practice of managing and understanding data throughout an organization.|
|Data Estate|Collection of all organizational data assets.|
|Data Asset|Any data source, dataset, file, database, or information resource.|
|Data Map|Metadata repository that inventories and maps organizational data.|
|Metadata|Information that describes other data.|
|Unified Catalog|Searchable catalog of organizational data assets.|
|Data Lineage|Information showing where data originates and how it moves through systems.|

---
# How It Works (Plain English)
Most organizations store data in many locations:
- Databases
- Data warehouses
- SharePoint
- OneDrive
- Business applications
- Cloud platforms
Over time, organizations often lose visibility into:
- Where data exists
- Who owns it
- How it is used
- Whether it is trustworthy
Microsoft Purview Data Governance helps solve this problem.
### Step 1: Discover Data
Data sources are scanned and inventoried.
Organizations gain visibility into their data estate.

---
### Step 2: Create a Data Map
Purview Data Map stores metadata about discovered assets.
Examples:
- Data source names
- Locations
- Asset types
- Ownership information

---
### Step 3: Build a Catalog
The Unified Catalog organizes data assets into a searchable experience.
Users can locate and understand data more easily.

---
### Step 4: Understand Data Relationships
Organizations can understand:
- Data lineage
- Data ownership
- Data usage
- Business context

---
# What Problem Does This Solve
### Common Challenges
- Unknown data locations
- Duplicate data
- Poor visibility
- Difficult data discovery
- Limited trust in data
### Benefits
✅ Data visibility
✅ Better governance
✅ Improved discoverability
✅ Business context
✅ Data lineage visibility
✅ Faster access to information

---
# Exam Focus
## Data Governance
Purpose:
> Understand and manage organizational data.
Governance answers questions such as:
- What data exists?
- Where is it stored?
- Who owns it?
- How is it used?
### SC-900 Exam Clue
If a question asks:
> "How do organizations understand their data estate?"
Think:
> Data Governance


---
## Microsoft Purview Data Map
Data Map serves as the foundation of data governance.
It helps organizations:
- Discover data
- Inventory data assets
- Store metadata
- Understand data locations
### SC-900 Exam Clue
If the question asks:
> "How can an organization create an inventory of its data assets?"
Think:
> Data Map

---
## Microsoft Purview Unified Catalog
Unified Catalog helps users:
- Search for data
- Understand data context
- Discover data assets
- View ownership information
### SC-900 Exam Clue
If a question asks:
> "How can users locate organizational data?"
Think:
> Unified Catalog


---
## Metadata
Metadata is:
> Data about data.
Examples:
- File name
- Owner
- Creation date
- Classification
- Location
The Data Map relies heavily on metadata.
### Memory Trick
Metadata describes data rather than containing the business data itself.

---
## Data Lineage
Data lineage helps organizations understand:
- Where data originated
- Where it moved
- How it was transformed
### SC-900 Exam Clue
If a question mentions:
- Data origin
- Data flow
- Data movement
Think:
> Data Lineage


---
# Relationships
## Related
- [[Microsoft Purview Overview]]
- [[Information Protection and DLP]]
- [[Privacy, Priva, and Compliance Manager]]
## Compare
- [[Data Map vs Unified Catalog]]
- [[Governance vs Compliance]]
- [[Metadata vs Data]]

---
# Quick Check (Self-Test)
1. What is data governance?
2. What problem does Data Map solve?
3. What is metadata?
4. What is the purpose of Unified Catalog?
5. What is data lineage?
6. Why is data discovery important?

---
# Common Exam Pitfalls
## Pitfall #1 – Data Map vs Unified Catalog
This is probably the biggest governance distinction.

|Capability|Purpose|
|---|---|
|Data Map|Discovers and inventories data assets|
|Unified Catalog|Helps users find and understand data assets|
### Memory Trick
Data Map = Inventory
Unified Catalog = Search

---
## Pitfall #2 – Governance vs Compliance
|Area|Focus|
|---|---|
|Governance|Understanding and managing data|
|Compliance|Meeting requirements and obligations|
Governance helps organizations understand data.
Compliance helps organizations meet regulations.

---
## Pitfall #3 – Metadata vs Data
Many students confuse these concepts.

|Type|Example|
|---|---|
|Data|Customer Name|
|Metadata|File Owner|
Metadata describes the data.

---
## Pitfall #4 – Data Governance Is Not Security
Governance focuses on:
- Visibility
- Discovery
- Understanding
Security focuses on:
- Protection
- Threat prevention
- Access control

---
# Notes
## Memory Aid
> Discover → Map → Catalog → Govern
This represents the core Microsoft Purview Data Governance workflow.

---
## SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Data discovery|Data Map|
|Data inventory|Data Map|
|Metadata repository|Data Map|
|Search for data assets|Unified Catalog|
|Data ownership|Unified Catalog|
|Data estate visibility|Data Governance|
|Data lineage|Data Governance|

---

# One-Line Exam Summary
> Microsoft Purview Data Governance helps organizations discover, inventory, understand, and manage their data estate through capabilities such as Data Map, Unified Catalog, metadata management, and data lineage visibility.