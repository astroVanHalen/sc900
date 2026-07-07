---
tags:
  - sc900
  - module
  - domain/securityConcepts
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/01 - Security Concepts/Modules
module: Zero Trust Model
link: https://learn.microsoft.com/en-us/training/modules/describe-security-concepts-methodologies/4-describe-zero-trust-model
Clipping:
  - "[[_Describe the Zero Trust model]]"
---
---
### Core Concept Summary (2–5 bullets MAX)
- Zero Trust follows the principle: "Never trust, always verify."
- Every access request is continuously evaluated using identity, device, location, risk, and other signals.
- Zero Trust is built on three principles: Verify Explicitly, Use Least Privilege Access, and Assume Breach.
- The model removes implicit trust based on network location alone.
- Zero Trust spans identities, endpoints, applications, data, infrastructure, and networks.

### Key Terms
<table>
<tr><th>Term</th><th>Definition</th></tr>
<tr><td>Zero Trust</td><td>A security model that assumes no user, device, or service should be trusted by default.</td></tr>
<tr><td>Verify Explicitly</td><td>Authenticate and authorize every request using all available signals.</td></tr>
<tr><td>Least Privilege Access</td><td>Grant only the minimum permissions required for the shortest amount of time.</td></tr>
<tr><td>Assume Breach</td><td>Design security controls as though an attacker already exists somewhere in the environment.</td></tr>
<tr><td>JIT</td><td>Just-In-Time access; elevated permissions are granted only when needed.</td></tr>
<tr><td>JEA</td><td>Just-Enough-Access; users receive only the permissions necessary to perform a task.</td></tr>
</table>

### How It Works (Plain English)
Traditional security assumed users inside the company network could generally be trusted.
Zero Trust rejects this assumption.
Every access request must prove it is legitimate regardless of where it originates.
When a user requests access, the system evaluates:
- Identity
- Device health
- Location
- Risk level
- Resource sensitivity
Access is granted only when policies are satisfied and may be continuously re-evaluated throughout the session.
### What Problem Does This Solve
- Reduces risks caused by stolen credentials.
- Protects hybrid and remote work environments.
- Limits lateral movement by attackers.
- Reduces the impact of compromised accounts.
- Provides stronger protection for cloud and SaaS environments.
### Exam Focus
Three Principles:
1. Verify Explicitly
   - Use identity, location, device compliance, risk signals, and context.
2. Use Least Privilege Access
   - JIT access
   - JEA permissions
   - RBAC
3. Assume Breach
   - Segment networks
   - Limit blast radius
   - Monitor continuously
   - Encrypt data
Know the Six Pillars:
1. Identities
2. Endpoints
3. Applications
4. Data
5. Infrastructure
6. Networks
### Relationships
- Related: [[Defense in Depth]], [[Conditional Access]], [[MFA]], [[Identity Security]], [[Shared Responsibility Model]]
- Compare: [[Zero Trust vs Defense in Depth]], [[Authentication vs Authorization]]
### Quick Check (Self-test)
- What are the three principles of Zero Trust?
- What does Verify Explicitly mean?
- Why is network location alone not considered trusted?
- What is the purpose of Least Privilege Access?
- What does Assume Breach mean?
- Name the six Zero Trust pillars.
### Notes
Memory Aid:
Zero Trust = Never Trust, Always Verify
Three Principles:
- Verify Explicitly
- Use Least Privilege Access
- Assume Breach
Six Pillars:
- Identities
- Endpoints
- Applications
- Data
- Infrastructure
- Networks
SC-900 Exam Tip:
If the question mentions:
- MFA → Verify Explicitly
- PIM / JIT / RBAC → Least Privilege Access
- Segmentation / Blast Radius → Assume Breach