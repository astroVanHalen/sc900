---
tags:
  - sc900
  - module
  - domain/MicrosoftEntraID
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/02 - Microsoft Entra ID
module: Authentication Methods
link: https://learn.microsoft.com/en-us/training/modules/explore-authentication-capabilities/2-describe-authentication-methods
Clipping:
  - "[[_Describe authentication methods]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Authentication verifies a user's identity before access is granted.
- Authentication methods include passwords, multifactor authentication (MFA), passwordless authentication, biometrics, and federated authentication.
- MFA combines two or more authentication factors to strengthen security.
- Passwordless authentication reduces phishing and credential theft risks by eliminating traditional passwords.
- Single Sign-On (SSO) improves user experience by allowing one authentication event to access multiple applications.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Authentication</td><td>The process of verifying a user's identity before granting access.</td></tr>
<tr><td>MFA</td><td>Multi-Factor Authentication requiring two or more verification factors.</td></tr>
<tr><td>Passwordless Authentication</td><td>Authentication methods that do not require a traditional password.</td></tr>
<tr><td>SSO</td><td>Single Sign-On, allowing users to authenticate once and access multiple applications.</td></tr>
<tr><td>Federation</td><td>An authentication model where another trusted identity provider validates credentials.</td></tr>
<tr><td>Windows Hello for Business</td><td>A passwordless authentication solution using biometrics or PINs protected by cryptographic keys.</td></tr>
</table>

### How It Works (Plain English)
Authentication answers a simple question:
"Are you really who you claim to be?"
Users prove their identity using one or more authentication factors:
- Something you know (password, PIN)
- Something you have (phone, security key)
- Something you are (fingerprint, facial recognition)
Organizations often combine these factors using MFA.
Modern environments increasingly use passwordless authentication methods such as:
- Microsoft Authenticator
- Windows Hello for Business
- FIDO2 Security Keys
Many organizations also use SSO so users authenticate once and gain access to multiple applications without repeated sign-ins.
### What Problem Does This Solve
- Prevents unauthorized access.
- Reduces account compromise risk.
- Protects against stolen or weak passwords.
- Improves user experience through SSO.
- Supports Zero Trust security strategies.
### Exam Focus
Authentication Factors:
- Something You Know
  - Password
  - PIN
- Something You Have
  - Phone
  - Authenticator App
  - FIDO2 Security Key
- Something You Are
  - Fingerprint
  - Facial Recognition
MFA:
- Requires two or more authentication factors.
- Stronger than passwords alone.
Passwordless Authentication:
- Windows Hello for Business
- Microsoft Authenticator
- FIDO2 Security Keys
SSO:
- Sign in once.
- Access multiple applications.
Federation:
- Authentication performed by a trusted identity provider.
- Examples include AD FS and other identity providers.
### Relationships
- Related: [[MFA]], [[Conditional Access]], [[Passwordless Authentication]], [[Microsoft Entra ID]], [[Zero Trust]]
- Compare: [[Authentication vs Authorization]], [[MFA vs Passwordless]], [[SSO vs MFA]]
### Quick Check (Self-test)
- What is authentication?
- What are the three authentication factor categories?
- How does MFA strengthen security?
- What is the purpose of SSO?
- What is passwordless authentication?
- Difference between authentication and authorization?
### Notes
Memory Aid:
Authentication = Prove Who You Are
Authorization = Prove What You Can Access
Three Authentication Factors:
Know = Password
Have = Phone/Key
Are = Biometrics
Common SC-900 Examples:
- Microsoft Authenticator
- Windows Hello for Business
- FIDO2 Security Keys
- Passwords
- Biometrics
SC-900 Exam Clues:
If the question asks:
- Verify identity → Authentication
- Access after sign-in → Authorization
- Sign in once across many apps → SSO
- Two or more factors → MFA
- No passwords required → Passwordless Authentication