---
tags:
  - sc900
  - module
  - domain/securityConcepts
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/01 - Security Concepts/Modules
module: Defense in Depth
link: https://learn.microsoft.com/en-us/training/modules/describe-security-concepts-methodologies/3-describe-defense-depth
Clipping:
  - "[[_Describe defense in depth]]"
---
---
### Core Concept Summary (2–5 bullets MAX)
- Defense in Depth is a layered security strategy that uses multiple controls to protect systems and data.
- If one security layer fails, additional layers help slow, detect, or prevent an attack.
- Security layers commonly include physical security, identity, perimeter, network, compute, application, and data protections.
- Defense in Depth supports the CIA Triad: Confidentiality, Integrity, and Availability.
- Organizations should avoid relying on a single security control or security boundary.

### Key Terms
<table>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
<tr>
<td>Defense in Depth</td>
<td>A layered security approach that uses multiple controls to protect systems, applications, and data.</td>
</tr>
<tr>
<td>CIA Triad</td>
<td>The foundational security principles of Confidentiality, Integrity, and Availability.</td>
</tr>
<tr>
<td>Confidentiality</td>
<td>Protecting information from unauthorized disclosure.</td>
</tr>
<tr>
<td>Integrity</td>
<td>Ensuring information remains accurate, complete, and unaltered.</td>
</tr>
<tr>
<td>Availability</td>
<td>Ensuring systems and data are accessible when needed by authorized users.</td>
</tr>
<tr>
<td>MFA</td>
<td>Multi-Factor Authentication, a security control that requires multiple forms of verification.</td>
</tr>
</table>

### How It Works (Plain English)
Defense in Depth assumes that no security control is perfect.
Instead of relying on a single firewall, password, or security tool, organizations build multiple security layers.
Example:
1. Physical security protects the datacenter.
2. Identity controls require authentication and MFA.
3. Network controls restrict access between systems.
4. Application controls protect software.
5. Data controls encrypt sensitive information.
If an attacker bypasses one layer, additional layers continue protecting the environment.
Think of a castle:
- Moat
- Outer wall
- Inner wall
- Guards
- Locked vault
Each layer slows attackers and increases the chances of detection and prevention.
### What Problem Does This Solve
- Reduces reliance on a single point of failure.
- Limits damage when a control is compromised.
- Increases the difficulty and cost of a successful attack.
- Improves detection, response, and resilience.
- Protects data using multiple overlapping security controls.
### Exam Focus
- Defense in Depth = layered security.
- Multiple layers work together to protect resources.
- Understand the major layers:
  - Physical Security
  - Identity & Access
  - Perimeter
  - Network
  - Compute
  - Application
  - Data
- Know the CIA Triad:
  - Confidentiality = keep data secret.
  - Integrity = keep data accurate.
  - Availability = keep systems accessible.
- Expect exam questions connecting controls (MFA, encryption, firewalls) to specific layers.
### Relationships
- Related: [[Shared Responsibility Model]], [[Zero Trust]], [[CIA Triad]], [[Encryption]], [[Identity Security]]
- Compare: [[Defense in Depth vs Zero Trust]], [[Preventive vs Detective Controls]]
### Quick Check (Self-test)
- What is Defense in Depth?
- Why are multiple security layers better than a single control?
- What are the three components of the CIA Triad?
- Which security layer would MFA belong to?
- Which security layer protects information using encryption?
- Difference between Confidentiality and Integrity?
### Notes
Typical Defense in Depth Layers:
- Physical Security
  - Guards
  - Cameras
  - Badge access
- Identity & Access
  - MFA
  - Conditional Access
  - RBAC
- Perimeter Security
  - DDoS protection
  - Firewalls
- Network Security
  - Segmentation
  - NSGs
  - IDS/IPS
- Compute Security
  - Patching
  - Endpoint protection
- Application Security
  - Secure coding
  - Application testing
- Data Security
  - Encryption
  - Data classification
  - DLP
CIA Triad Memory Aid:
C = Confidentiality (Secret)
I = Integrity (Accurate)
A = Availability (Accessible)

![[3-attacker-journey-defense-depth.png|697]]