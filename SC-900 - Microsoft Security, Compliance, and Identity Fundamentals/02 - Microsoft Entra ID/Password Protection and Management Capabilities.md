---
tags:
  - sc900
  - module
  - domain/MicrosoftEntraID
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/02 - Microsoft Entra ID
module: Password Protection and Management Capabilities
link: https://learn.microsoft.com/en-us/training/modules/explore-authentication-capabilities/5-describe-password-protection-management
Clipping:
  - "[[_Describe password protection and management capabilities]]"
---
### Core Concept Summary
- Password protection helps prevent users from choosing weak, common, or compromised passwords.
- Microsoft Entra Password Protection uses a global banned password list that is automatically applied to all tenants.
- Organizations can create custom banned password lists containing company-specific terms.
- Password protection checks occur during password changes and password resets.
- Password protection should be combined with MFA and other identity security controls for layered defense.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Password Protection</td><td>A Microsoft Entra capability that blocks weak or commonly used passwords.</td></tr>
<tr><td>Global Banned Password List</td><td>A Microsoft-maintained list of known weak passwords and variants automatically applied to all tenants.</td></tr>
<tr><td>Custom Banned Password List</td><td>An organization-defined list of prohibited password terms.</td></tr>
<tr><td>Password Spray Attack</td><td>An attack that attempts a few common passwords across many accounts.</td></tr>
<tr><td>Password Policy</td><td>Rules governing password creation, reset, and usage.</td></tr>
<tr><td>Password Protection for AD DS</td><td>Extension of Entra Password Protection to on-premises Active Directory environments.</td></tr>
</table>

### How It Works (Plain English)
Users often create passwords that are easy to guess.
Examples:
- Password123
- CompanyName2025
- Welcome1
Microsoft Entra Password Protection evaluates passwords during password changes and resets.
The proposed password is compared against:
- Microsoft's global banned password list
- Your organization's custom banned password list
If the password is considered weak or matches a banned term, the password change is rejected and the user must choose a stronger password.
### What Problem Does This Solve
- Reduces password-based attacks.
- Protects against password spray attacks.
- Prevents use of weak and predictable passwords.
- Reduces successful credential compromise.
- Improves overall identity security posture.
### Exam Focus
Global Banned Password List:
- Automatically enabled.
- Cannot be modified by customers.
- Applies to all Entra tenants.
Custom Banned Password List:
- Organization-defined.
- Can contain company names, products, abbreviations, and common local terms.
Password Protection:
- Evaluates passwords during reset and change operations.
- Works in cloud environments.
- Can extend to hybrid/on-premises environments.
Exam Reminder:
- Strong passwords alone are not enough.
- MFA should also be implemented.
### Relationships
- Related: [[SSPR]], [[MFA]], [[Authentication Methods]], [[Microsoft Entra ID]], [[Zero Trust]]
- Compare: [[Password Protection vs MFA]], [[Global vs Custom Banned Password Lists]], [[Password Reset vs Password Protection]]
### Quick Check (Self-test)
- What is Microsoft Entra Password Protection?
- What is the purpose of the global banned password list?
- What is the difference between global and custom banned password lists?
- When are password protection checks performed?
- What type of attack does password protection help mitigate?
- Why is MFA still necessary if strong passwords are enforced?
### Notes
Memory Aid:
Password Protection = Block Bad Passwords
Global List:
- Microsoft managed
- Automatic
- Cannot be disabled
Custom List:
- Organization managed
- Company-specific words
- Additional protection
SC-900 Exam Clues:
If the question asks:
- Block weak passwords → Password Protection
- Microsoft-maintained prohibited passwords → Global Banned Password List
- Company-specific banned words → Custom Banned Password List
- Password123 rejected → Password Protection
Exam Trap:
Password Protection strengthens passwords but does NOT replace MFA.
MFA and Password Protection work together.