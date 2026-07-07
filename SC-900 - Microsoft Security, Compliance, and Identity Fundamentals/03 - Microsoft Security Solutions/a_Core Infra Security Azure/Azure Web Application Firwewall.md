---
tags:
  - sc900
  - module
  - domain/MicrosoftSecuritySolutions
status: not-started
source: microsoft-learn
domain: Certification Notes/SC-900 - Microsoft Security, Compliance, and Identity Fundamentals/03 - Microsoft Security Solutions/00_Core Infra Security Azure
module: Azure Web Application Firwewall
link: https://learn.microsoft.com/en-us/training/modules/describe-basic-security-capabilities-azure/3-describe-what-azure-firewall
Clipping:
  - "[[_Describe Web Application Firewall]]"
---
### Core Concept Summary (2–5 bullets MAX)
- Azure Web Application Firewall (WAF) provides centralized protection for web applications against common exploits and vulnerabilities.
- WAF operates at Layer 7 (Application Layer) and inspects HTTP and HTTPS traffic.
- It helps protect against OWASP Top 10 threats such as SQL Injection (SQLi) and Cross-Site Scripting (XSS).
- Azure WAF can be deployed with Azure Application Gateway, Azure Front Door, and supported Azure web services.
- WAF simplifies security management by centrally applying protection policies across web applications.

### Key Terms
| Term | Definition |
|------|------------|
| Web Application Firewall (WAF) | Security service that inspects web traffic and protects web applications from attacks. |
| Layer 7 | Application layer of the OSI model where HTTP and HTTPS traffic are processed. |
| SQL Injection (SQLi) | Attack that attempts to manipulate backend databases using malicious SQL commands. |
| Cross-Site Scripting (XSS) | Attack that injects malicious scripts into web applications. |
| OWASP Top 10 | Industry-recognized list of common web application security vulnerabilities. |
| Prevention Mode | WAF mode that actively blocks malicious requests. |

### How It Works (Plain English)
Users send HTTP or HTTPS requests to a web application.
Before the request reaches the application, Azure WAF inspects the traffic.
The WAF evaluates requests against:
- OWASP rules
- Custom rules
- Threat intelligence
- Security policies
If a request appears malicious:
- The WAF blocks the request.
- Logs the event.
- Protects the web application.
Legitimate traffic continues to the application normally.
### What Problem Does This Solve
- Protects web applications from common attacks.
- Reduces exploitation of known vulnerabilities.
- Improves application security posture.
- Centralizes web security controls.
- Provides visibility into web-based threats.
### Exam Focus
WAF Protects Against:
- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- OWASP Top 10 vulnerabilities
- Malicious web requests
Deployment Options:
- Azure Application Gateway
- Azure Front Door
- Azure CDN (supported scenarios)
Operating Modes:
Detection Mode:
- Logs attacks
- Does not block traffic
Prevention Mode:
- Detects attacks
- Blocks malicious requests
Important Exam Point:
WAF protects Layer 7 (Application Layer).
### Relationships
- Related: [[Azure Firewall]], [[Azure DDoS Protection]], [[OWASP Top 10]], [[Azure Application Gateway]], [[Azure Front Door]]
- Compare: [[Azure WAF vs Azure Firewall]], [[Layer 7 vs Layer 3/4 Protection]], [[Detection Mode vs Prevention Mode]]
### Quick Check (Self-test)
- What is Azure Web Application Firewall?
- What layer of the OSI model does WAF protect?
- What are examples of attacks blocked by WAF?
- What is the difference between Detection and Prevention modes?
- What is OWASP Top 10?
- Which Azure services support WAF?
### Notes
Memory Aid:
WAF = Protect Web Apps
Think:
Firewall checks network traffic.
WAF checks the CONTENT inside web requests.
Common Attacks:
- SQL Injection
- XSS
- OWASP Top 10
SC-900 Exam Clues:
If the question asks:
- Protect web applications → WAF
- Block SQL Injection → WAF
- Block XSS → WAF
- Layer 7 protection → WAF
- Inspect HTTP and HTTPS traffic → WAF

### SC-900 Memorization Shortcut

|Service|Primary Protection|
|---|---|
|Azure WAF|Web applications (Layer 7)|
|Azure Firewall|Network traffic|
|Azure DDoS Protection|Availability / traffic flood attacks|
|Azure Application Gateway|Load balancing + WAF integration|
|Azure Front Door|Global web application delivery + WAF|

### Exam Trap Alert

The most common SC-900 comparison question is:

|Service|Layer|
|---|---|
|Azure DDoS Protection|Layer 3 & 4|
|Azure Firewall|Network filtering and traffic control|
|Azure WAF|Layer 7 (Application Layer)|

Easy memory rule:

- **Firewall = Controls Traffic**
- **DDoS Protection = Stops Floods**
- **WAF = Protects Web Apps**