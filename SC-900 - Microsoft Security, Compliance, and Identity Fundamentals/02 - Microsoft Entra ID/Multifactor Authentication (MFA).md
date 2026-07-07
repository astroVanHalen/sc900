---
tags:
  - sc900
  - module
  - domain/MicrosoftEntraID
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/02 - Microsoft Entra ID
module: Multifactor Authentication (MFA)
link: https://learn.microsoft.com/en-us/training/modules/explore-authentication-capabilities/3-describe-multi-factor-authentication
Clipping:
  - "[[_Describe multifactor authentication]]"
---
### Core Concept Summary
- Multi-Factor Authentication (MFA) strengthens security by requiring two or more authentication factors before access is granted.
- MFA protects against stolen, weak, or reused passwords by adding an additional verification requirement.
- Authentication factors fall into three categories: something you know, something you have, and something you are.
- MFA is a core component of Zero Trust and significantly reduces the risk of account compromise.
- Microsoft Entra MFA supports methods such as Microsoft Authenticator, SMS codes, voice calls, biometrics, and FIDO2 security keys.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Multi-Factor Authentication (MFA)</td><td>A security process requiring two or more authentication factors to verify identity.</td></tr>
<tr><td>Authentication Factor</td><td>A category of evidence used to prove identity.</td></tr>
<tr><td>Something You Know</td><td>A factor such as a password, PIN, or security answer.</td></tr>
<tr><td>Something You Have</td><td>A factor such as a phone, authenticator app, hardware token, or FIDO2 key.</td></tr>
<tr><td>Something You Are</td><td>A biometric factor such as a fingerprint or facial recognition.</td></tr>
<tr><td>MFA Fatigue</td><td>An attack technique where repeated MFA prompts are sent hoping a user eventually approves one.</td></tr>
</table>

### How It Works (Plain English)
A password alone is no longer enough to adequately protect an account.
With MFA, the user first enters their username and password.
The system then requires an additional verification method, such as:
- Approving a notification in Microsoft Authenticator
- Entering a code sent to a phone
- Using a FIDO2 security key
- Providing a fingerprint or facial scan
Only after both factors are validated is access granted.
Example:
- Password = Something You Know
- Microsoft Authenticator App = Something You Have
Together these satisfy MFA requirements.
### What Problem Does This Solve
- Protects against password theft.
- Reduces successful phishing attacks.
- Protects accounts with weak or reused passwords.
- Increases confidence that the person signing in is legitimate.
- Supports compliance and Zero Trust security requirements.
### Exam Focus
Three Authentication Factors:
1. **Something You Know**
   - Password
   - PIN
1. **Something You Have**
   - Phone
   - Microsoft Authenticator
   - Hardware Token
   - FIDO2 Key
1. **Something You Are**
   - Fingerprint
   - Facial Recognition
Important Exam Rule:
Two passwords are NOT MFA.
To qualify as MFA, authentication must use at least two DIFFERENT factor categories.
Common Microsoft MFA Methods:
- Microsoft Authenticator
- SMS Verification
- Voice Call
- FIDO2 Security Keys
- Windows Hello for Business
### Relationships
- Related: [[Authentication Methods]], [[Passwordless Authentication]], [[Zero Trust]], [[Conditional Access]], [[Microsoft Entra ID]]
- Compare: [[MFA vs Passwordless]], [[Authentication vs Authorization]], [[SSO vs MFA]]
### Quick Check (Self-test)
- What is Multi-Factor Authentication?
- What are the three authentication factor categories?
- Why is a password and a PIN not considered MFA?
- What problem does MFA solve?
- What Microsoft technologies support MFA?
- How does MFA support Zero Trust?
### Notes
Memory Aid:
MFA = More Than One Factor
Factor Categories:
Know = Password/PIN
Have = Phone/Token/FIDO2
Are = Biometrics
SC-900 Exam Reminder:
Password + Password = NOT MFA
Password + Phone = MFA
Password + Fingerprint = MFA
Common Exam Clues:
- Additional verification required → MFA
- Microsoft Authenticator → MFA
- Fingerprint scan → Something You Are
- Hardware key → Something You Have
- Password → Something You Know
Zero Trust Connection:
MFA supports the Verify Explicitly principle by requiring stronger identity verification before granting access.