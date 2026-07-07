---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/e_Security Copilot
module: Security Copilot Deployment
link:
Clipping:
  - "[[_Describe how to enable Microsoft Security Copilot]]"
---
## Related Notes
- [[Security Copilot Overview]]
- [[Security Copilot Terminology]]
- [[Prompt Processing]]
- [[Effective Prompting]]
- [[Portal and Security Copilot]]
- [[Sentinel - Security Copilot]]
- [[XDR Overview]]

---
# Core Concepts
## Core Concept Summary
- Microsoft Security Copilot must be enabled before organizations can use its AI-powered security capabilities.
- Security Copilot integrates with Microsoft security products and services to provide security-specific analysis.
- Security Copilot uses Security Compute Units (SCUs) to provide processing capacity. [[\1]]
- Organizations can use Security Copilot through standalone and embedded security experiences.
- Access and configuration are managed through Security Copilot workspaces and associated permissions.

---
# Key Terms
|Term|Definition|
|---|---|
|Security Compute Unit (SCU)|Capacity unit used to provide processing resources for Security Copilot.|
|Workspace|Environment used to configure and manage Security Copilot.|
|Standalone Experience|Using Security Copilot directly through its own interface.|
|Embedded Experience|Using Security Copilot within supported Microsoft security products.|
|Plugin|Extension that allows Security Copilot to access security data and capabilities.|
|Access Control|Permissions that determine who can use Security Copilot resources.|

---
# How It Works (Plain English)
Before analysts can use Security Copilot:
1. The organization enables Security Copilot.
2. Capacity is provided through Security Compute Units (SCUs).
3. Workspaces are configured.
4. Security products are integrated.
5. Users receive appropriate access.
Once configured, analysts can interact with Security Copilot through:
- Security Copilot standalone experience
- Microsoft Defender XDR
- Microsoft Sentinel
- Other supported Microsoft security solutions

---
# What Problem Does This Solve
### Common Challenges
- Complex security environments
- Large investigation workloads
- Security staffing constraints
- Disconnected security tools
### Benefits
✅ Centralized AI capability
✅ Consistent security analysis
✅ Integrated Microsoft security experience
✅ Faster investigations
✅ Improved analyst productivity

---
# Exam Focus
## Security Compute Units (SCUs)
SCUs provide the capacity needed to operate Security Copilot.
For SC-900:
You do **not** need to know sizing calculations.
You only need to know:
> SCUs provide Security Copilot processing capacity.


---
## Workspaces
Security Copilot uses workspaces to manage:
- Configuration
- Capacity
- Access
- Operational settings
The exam focuses on understanding the concept rather than administration details.

---
## Standalone Experience
Security Copilot can operate independently through its own interface.
Common activities:
- Incident investigation
- Threat analysis
- Security reporting
- Threat hunting assistance

---
## Embedded Experiences
Security Copilot can also appear directly within Microsoft security products.
Examples include:
- Microsoft Defender XDR
- Microsoft Sentinel
- Microsoft Entra
- Microsoft Purview
- Microsoft Intune
For SC-900, the key takeaway is:
> Security Copilot can operate both independently and within Microsoft security products.


---
# Relationships
## Related
- [[Security Copilot Overview]]
- [[Portal and Security Copilot]]
- [[Sentinel Integration with Security Copilot]]
- [[XDR Overview]]
## Compare
- [[Standalone vs Embedded Experience]]
- [[Security Copilot vs Defender XDR]]
- [[Security Copilot vs Microsoft Sentinel]]

---
# Quick Check (Self-Test)
1. What are Security Compute Units (SCUs)?
2. What is a Security Copilot workspace?
3. What is the difference between standalone and embedded experiences?
4. In which Microsoft products can Security Copilot appear?
5. Why are SCUs important?
6. What role do plugins play?

---
# Common Exam Pitfalls
## Pitfall #1 – SCUs Are Not Licensing Tiers
Students often assume SCUs are licenses.
SCUs represent:
> Processing capacity
not
> Product editions


---
## Pitfall #2 – Standalone vs Embedded
A common exam distinction.

|Experience|Description|
|---|---|
|Standalone|Dedicated Security Copilot interface|
|Embedded|Available inside Microsoft security products|
Remember:
> Same Copilot, different entry point.


---
## Pitfall #3 – Security Copilot Does Not Require Sentinel
Security Copilot integrates with Sentinel, but it is not dependent upon Sentinel. [[\1]], [[\1]]
Students often incorrectly assume:
Security Copilot → Sentinel → Required
This is not the relationship Microsoft teaches.

---
## Pitfall #4 – Focus on Concepts, Not Configuration
SC-900 focuses on:
- What Security Copilot is
- What it does
- How it integrates
Not on detailed deployment steps. 

---
# Notes
## Memory Aid
> SCUs Power Copilot
> Workspaces Organize Copilot
> Copilot Works Anywhere


---
## SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Security Copilot capacity|SCUs|
|Security Copilot environment|Workspace|
|Dedicated Security Copilot interface|Standalone Experience|
|Copilot inside Defender or Sentinel|Embedded Experience|
|AI integrated into Microsoft security products|Security Copilot|

---
# One-Line Exam Summary
> Microsoft Security Copilot uses Security Compute Units (SCUs), workspaces, plugins, and Microsoft security integrations to provide AI-powered security analysis through both standalone and embedded experiences across the Microsoft security ecosystem.