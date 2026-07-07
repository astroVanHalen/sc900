---
tags:
  - sc900
  - module
  - domain/MicrosoftEntraID
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/02 - Microsoft Entra ID
module: Self-Service Password Reset
link: https://learn.microsoft.com/en-us/training/modules/explore-authentication-capabilities/4-describe-self-service-password-reset
Clipping:
  - "[[_Describe self-service password reset]]"
---
### Core Concept Summary
- Self-Service Password Reset (SSPR) allows users to reset or change their passwords without contacting the help desk.
- SSPR reduces support costs and minimizes downtime when users forget passwords or become locked out.
- Users verify their identity through registered authentication methods before a password reset is allowed.
- SSPR can be integrated with Microsoft Entra ID and, in hybrid environments, can use password writeback.
- SSPR is commonly used alongside MFA and combined security registration.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>SSPR</td><td>Self-Service Password Reset; allows users to reset passwords without administrator assistance.</td></tr>
<tr><td>Password Reset</td><td>Creating a new password when the current password is forgotten.</td></tr>
<tr><td>Password Change</td><td>Changing a known password to a different password.</td></tr>
<tr><td>Password Writeback</td><td>Synchronizes password changes from Microsoft Entra ID back to on-premises Active Directory.</td></tr>
<tr><td>Authentication Method</td><td>A registered verification method used to validate identity during reset.</td></tr>
<tr><td>Combined Registration</td><td>A unified registration process for MFA and SSPR information.</td></tr>
</table>

### How It Works (Plain English)
When a user forgets their password, they can select a password reset option instead of contacting IT.
The user must first prove their identity using previously registered authentication methods.
Examples include:
- Microsoft Authenticator
- Mobile phone verification
- SMS code
- Security questions (where configured)
After successful verification, the user creates a new password.
For hybrid environments, the new password can also be written back to on-premises Active Directory using Password Writeback.
### What Problem Does This Solve
- Reduces help desk calls.
- Reduces lost productivity from account lockouts.
- Allows password recovery from any location.
- Improves user experience.
- Supports secure identity management processes.
### Exam Focus
SSPR Benefits:
- User self-service
- Reduced IT support costs
- Faster recovery from lockouts
Requirements:
- User registration required
- Authentication methods must be configured
Common Verification Methods:
- Microsoft Authenticator
- SMS
- Mobile Phone
- Security Questions
Hybrid Environment:
- Password Writeback synchronizes password changes to on-premises Active Directory.
Combined Registration:
- Users register MFA and SSPR information together.
### Relationships
- Related: [[MFA]], [[Authentication Methods]], [[Microsoft Entra ID]], [[Password Protection]], [[Conditional Access]]
- Compare: [[Password Change vs Password Reset]], [[SSPR vs Help Desk Reset]], [[MFA vs SSPR]]
### Quick Check (Self-test)
- What does SSPR stand for?
- Why do organizations deploy SSPR?
- What must users do before they can use SSPR?
- What is Password Writeback?
- How does SSPR reduce costs?
- How does SSPR work with MFA?
### Notes
Memory Aid:
SSPR = Reset Your Own Password
Key Benefits:
- Faster recovery
- Less help desk involvement
- Better productivity
Exam Keywords:
- Forgot password → SSPR
- Reset without IT → SSPR
- Password synchronization to on-premises AD → Password Writeback
- Register security information → Combined Registration
SC-900 Exam Clues:
If the question asks:
- User forgot password → SSPR
- Reduce help desk tickets → SSPR
- Reset from anywhere → SSPR
- Sync password back to Active Directory → Password Writeback