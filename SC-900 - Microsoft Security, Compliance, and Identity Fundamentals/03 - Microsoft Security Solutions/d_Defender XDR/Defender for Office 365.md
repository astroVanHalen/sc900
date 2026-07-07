---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/03_Defender XDR
module: Defender for Office 365
link:
Clipping:
  - "[[_Describe Microsoft Defender for Office 365]]"
---
## Related Notes
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Defender for Identity]]
- [[Portal and Security Copilot]]
---
# Core Concepts
## Core Concept Summary
- Microsoft Defender for Office 365 protects email and collaboration workloads from advanced cyber threats.
- Defender for Office 365 protects Microsoft Exchange Online, Microsoft Teams, SharePoint Online, and OneDrive.
- Defender for Office 365 helps defend against phishing, malware, ransomware, and Business Email Compromise (BEC) attacks.
- Safe Links and Safe Attachments provide real-time protection against malicious URLs and files.
- Defender for Office 365 is a core component of Microsoft Defender XDR.
---
## Key Terms
|Term|Definition|
|---|---|
|Microsoft Defender for Office 365|Threat protection solution for Microsoft 365 email and collaboration workloads.|
|Safe Links|Feature that checks URLs at the time users click them to determine whether they are malicious.|
|Safe Attachments|Feature that detonates attachments in a sandbox environment before delivery.|
|Anti-Phishing|Protection against impersonation and phishing attacks.|
|Business Email Compromise (BEC)|Attack where attackers impersonate trusted users or organizations to steal information or money.|
|Zero-Hour Auto Purge (ZAP)|Automatically removes malicious emails after delivery if a threat is later discovered.|

---
## How It Works (Plain English)
Defender for Office 365 examines:
- Email messages
- Attachments
- Links
- Collaboration activities
When a message arrives:
### Attachments
Attachments are analyzed.
Potentially malicious files are detonated in a sandbox environment.
Email
   ↓
Attachment
   ↓
Sandbox Analysis
   ↓
Deliver or Block
### Links
URLs are rewritten and checked when a user clicks them.
User Clicks Link
       ↓
Safe Links Analysis
       ↓
Allow or Block
### Phishing
Defender analyzes:
- Sender reputation
- Domain reputation
- Impersonation attempts
- Message characteristics
Suspicious messages can be quarantined or blocked.

---
## What Problem Does This Solve
### Common Threats
- Phishing
- Malware
- Ransomware
- Credential theft
- Business Email Compromise (BEC)
- Malicious links
- Malicious attachments
### Benefits
✅ URL protection
✅ Attachment protection
✅ Email protection
✅ Collaboration protection
✅ Automated threat response
✅ Reduced user risk

---
## Exam Focus
### Safe Links
Protects users from malicious URLs.
Key point:
> URLs are evaluated when users click them.
### Safe Attachments
Protects users from malicious files.
Key point:
> Attachments are detonated in a sandbox before delivery.
### Anti-Phishing Protection
Defends against:
- Credential harvesting
- Impersonation attacks
- BEC attacks
### Collaboration Protection
Defender for Office 365 protects:
- Exchange Online
- Teams
- SharePoint Online
- OneDrive
### Zero-Hour Auto Purge (ZAP)
Automatically removes malicious email that was initially delivered but later identified as malicious.

---
## Relationships
### Related
- [[XDR Overview]]
- [[Defender for Endpoint]]
- [[Portal and Security Copilot]]
### Compare
- [[Safe Links vs Safe Attachments]]
- [[Defender for Office 365 vs Defender for Endpoint]]
- [[Phishing vs Malware]]

---
## Quick Check (Self-Test)
1. What does Defender for Office 365 protect?
2. What is the purpose of Safe Links?
3. What is the purpose of Safe Attachments?
4. What types of attacks are addressed by anti-phishing policies?
5. What is Business Email Compromise (BEC)?
6. What does Zero-Hour Auto Purge (ZAP) do?
7. 
---
## Common Exam Pitfalls
### Pitfall #1 – Safe Links vs Safe Attachments
These are commonly confused.
|Feature|Protects|
|---|---|
|Safe Links|URLs|
|Safe Attachments|Files|
### Pitfall #2 – Thinking Defender for Office 365 Only Protects Email
Many candidates remember Exchange but forget:
✅ Teams
✅ SharePoint
✅ OneDrive
These workloads are explicitly part of Defender for Office 365 protection.
---
### Pitfall #3 – Business Email Compromise (BEC)
BEC questions often appear in SC-900.
Typical symptom:
Trusted executive
      ↓
Impersonated email
      ↓
Fraudulent request
`Microsoft's answer:
> Anti-Phishing Protection


---
### Pitfall #4 – Safe Links Is Not a Web Filter
Safe Links protects users from malicious hyperlinks contained in Microsoft 365 communications.
It is not a general internet browsing filter.

---
## Notes
### Memory Aid
> Office 365 Defender = Protect Communications
### SC-900 Exam Clues
|If the question mentions...|Think|
|---|---|
|Malicious URL|Safe Links|
|Malicious attachment|Safe Attachments|
|Fake executive email|Anti-Phishing|
|Business Email Compromise|BEC|
|Teams protection|Defender for Office 365|
|Email threat protection|Defender for Office 365|

---
## One-Line Exam Summary
> Microsoft Defender for Office 365 protects Microsoft 365 email and collaboration services from phishing, malware, ransomware, malicious links, malicious attachments, and Business Email Compromise attacks through features such as Safe Links, Safe Attachments, anti-phishing policies, and Zero-Hour Auto Purge.