---
title: "Describe the Microsoft Defender portal"
source: "https://learn.microsoft.com/en-us/training/modules/describe-threat-protection-with-microsoft-365-defender/7-describe-microsoft-defender-portal?tabs=defender-experts%2Cexposure-management%2Cincidents%2Cdevices%2Ccloud-security%2Csecurity-copilot"
author:
  - "[[wwlpublish]]"
published:
created: 2026-07-01
description: "Describe the Microsoft Defender portal"
tags:
  - "clippings"
---

A unified security operations platform is a fully integrated toolset for security teams to prevent, detect, investigate, and respond to threats across their entire environment. For Microsoft, this means delivering the best of SIEM, XDR, posture management, and threat intelligence with advanced generative AI as a single platform.

Through the Microsoft Defender portal, Microsoft delivers on the promise of a unified security operations platform so you can view the security health of your organization. The Microsoft Defender portal combines protection, detection, investigation, and response to threats across your entire organization and all its components, in a central place.

To access the portal, you must be assigned an appropriate role such as Global Reader or Administrator, Security Reader or Administrator, or Security Operator in Microsoft Entra ID to access the Microsoft Defender portal.

The Defender portal emphasizes quick access to information, simpler layouts, and bringing related information together for easier use.

![A screenshot of the Microsoft Defender portal home page.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-xdr-portal-home.png)

A screenshot of the Microsoft Defender portal home page.

The Microsoft Defender portal home page shows many of the common cards that security teams need. The composition of cards and data depends on the user role. Because the Microsoft Defender portal uses role-based access control, different roles see cards that are more meaningful to their day-to-day jobs.

The Microsoft Defender portal allows you to tailor the navigation pane to meet daily operational needs. You can customize the navigation pane to show or hide functions and services based on their specific preferences. Customization is specific to you, so other admins won’t see these changes.

The left navigation pane provides easy access to the suite of Microsoft Defender XDR services. You also get access to Microsoft Sentinel and many other capabilities The sections that follow provide a brief description of the capabilities accessible from the left navigation bar in the Microsoft Defender portal.

### Interactive guide: Explore the Microsoft Defender portal

In this interactive guide, which takes approximately 15 minutes to complete, you explore the Microsoft Defender portal.

Select the image below to get started.

[![Thumbnail for the Explore the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-simulation-thumbnail.png)](https://microsoftlearning.github.io/click-throughs/docs/IG/interactive_guide_explore_the_microsoft_defender_portal_web/story.html)

### Defender Experts

Microsoft Defender Experts for XDR is a managed extended detection and response service that helps your security operations centers (SOCs) focus and accurately respond to incidents that matter. Microsoft Defender Experts for XDR is sold separately from other Microsoft Defender XDR products.

You can view and monitor Defender Experts activities as a status card in the portal home page and in the portal navigation menu of Microsoft Defender portal. The images that follow show screenshots when accessing Defender Experts activities via the portal navigation menu.

The Defender Experts Overview page provides a consolidated view of Defender Experts activity, status, and outcomes. It helps you easily understand what Defender Experts need you to do and observe the value of the service without navigating to multiple areas of the portal.

The Defender Experts messages page lets you track your managed response chat conversations and inquiries you submitted through Ask Defender Experts.

### Exposure management

Microsoft Security Exposure Management is a security solution that provides a unified view of security posture across company assets and workloads. Security Exposure Management enriches asset information with security context that helps you to proactively manage attack surfaces, protect critical assets, and explore and mitigate exposure risk.

With Security Exposure Management you can discover and monitor assets, get rich security insights, investigate specific risk areas with security initiatives, and track metrics across the organization to improve security posture.

For more information, see to the unit "Describe Microsoft Security Exposure Management."

Also, Vulnerability Management is now located under Exposure management. For more information, see the unit "Describe Microsoft Defender Vulnerability Management."

### Investigation & response

The investigation and response tab includes access to incidents and alerts, hunting, actions & submissions, and a partner catalog.

![A screenshot of the Microsoft Defender portal showing the selections available for investigation and response. They're incidents and alerts, hunting, actions and submissions, and partner catalog.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/investigation-response-v2.png)

A screenshot of the Microsoft Defender portal showing the selections available for investigation and response. They're incidents and alerts, hunting, actions and submissions, and partner catalog.

#### Incidents and alerts

An incident in the Microsoft Defender portal is a collection of related alerts, assets, investigations, and evidence to give you a comprehensive look into the entire breadth of an attack. It serves as a case file that your SOC can use to investigate that attack and manage, implement, and document the response to it. Because the Microsoft Defender portal is built upon a unified security operations platform, you get a view of all incidents including incidents generated from the suite of Microsoft Defender XDR solutions, Microsoft Sentinel, and other solutions.

Within an incident, you analyze the alerts that affect your network, understand what they mean, and collate the evidence so that you can devise an effective remediation plan. The information provided for an incident includes:

- The full story of the attack, including all the alerts, assets, and remediation actions taken.
- All the alerts related to the incident.
- All the assets (devices, users, mailboxes, and apps) that have been identified to be part of or related to the incident.
- All the automated investigations triggered by the alerts in the incident.
- All the supported evidence and response.

If your organization is onboarded to Microsoft Security Copilot you can also view an incident summary, guided responses, and more.

#### Hunting

Advanced hunting is a query-based threat hunting tool that lets you explore up to 30 days of raw data, from Microsoft Defender XDR and Microsoft Sentinel. You can proactively inspect events in your network to locate threat indicators and entities, through hunting queries. Hunting queries can be created via the query editor, if you're familiar with Kusto Query Language (KQL), using a query builder, or through Security Copilot. For users onboarded to Microsoft Security Copilot, you can make a request or ask a question in natural language and Security Copilot generates a KQL query that corresponds to the request.

You can use the same threat hunting queries to build custom detection rules. These rules run automatically to check for and then respond to suspected breach activity, misconfigured machines, and other findings.

![A screenshot of the advanced hunting page in the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/hunting.png)

A screenshot of the advanced hunting page in the Microsoft Defender portal.

#### Actions and submissions

The unified Action center brings together remediation actions across Microsoft Defender for Endpoint and Microsoft Defender for Office 365. It lists pending and completed remediation actions for your devices, email & collaboration content, and identities in one location.

In Microsoft 365 organizations with Exchange Online mailboxes, admins can use the Submissions page in the Microsoft Defender portal to submit messages, URLs, and attachments to Microsoft for analysis.

#### Partner catalog

The partner catalog lists supported technology partners and professional services that can help your organization enhance the detection, investigation, and threat intelligence capabilities of the platform.

### Threat intelligence

From the Threat Intelligence tab, users access Microsoft Defender Threat Intelligence. For more information, see the unit "Describe Microsoft Defender Threat Intelligence."

### Assets

The Assets tab allows you to view and manage your organization's inventory of protected and discovered assets, including devices, identities, applications, cloud, and AI agents.

The Device inventory shows a list of the devices in your network where alerts were generated. By default, the queue displays devices seen in the last 30 days. At a glance, you see information such as domain, risk level, OS platform, and other details for easy identification of devices most at risk.

The identity inventory provides a comprehensive view of all corporate identities, both cloud and on-premises.

The cloud asset inventory provides a unified, contextual view of cloud infrastructure across Azure, AWS, and GCP environments. It categorizes assets by workload, criticality, and coverage status while integrating health data, device actions, and risk signals into a single interface.

### Microsoft Sentinel

Some Microsoft Sentinel capabilities, like the unified incident queue, are accessed through the incidents and alerts page of the Defender portal, along with incidents from other Microsoft Defender services. Many other Microsoft Sentinel capabilities are available in the Microsoft Sentinel section of the Defender portal.

For more information, see the module "Describe the capabilities in Microsoft Sentinel," whose link is included in the summary and resources unit.

![A screenshot of the Microsoft Sentinel node on the navigation panel of the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-microsoft-sentinel.png)

A screenshot of the Microsoft Sentinel node on the navigation panel of the Microsoft Defender portal.

### Identities

The Identities node on the left navigation panel of the Microsoft Defender portal maps to functionality associated with Microsoft Defender for Identity. For more information, see the unit "Describe Microsoft Defender for Identity."

![A screenshot of the identities node on the left navigation panel of the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-identities.png)

A screenshot of the identities node on the left navigation panel of the Microsoft Defender portal.

### Endpoints

The Endpoints node on the left navigation panel of the Microsoft Defender portal maps to functionality associated with Microsoft Defender for Endpoints. For more information, see to the unit "Describe Microsoft Defender for Endpoints."

![A screenshot of the endpoints node on the left navigation panel of the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-endpoints.png)

A screenshot of the endpoints node on the left navigation panel of the Microsoft Defender portal.

### Email and collaboration

The email and collaboration node on the left navigational panel is where you find Microsoft Defender for Office 365 functionality that allows you to track and investigate threats to your users' email, track campaigns, and more. For more information, see the unit "Describe Microsoft Defender for Office 365."

![A screenshot of the email and collaboration node on the navigation panel of the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-email-collaboration.png)

A screenshot of the email and collaboration node on the navigation panel of the Microsoft Defender portal.

### Cloud apps

The Cloud apps node on the left navigational panel is where you find Microsoft Defender for Cloud Apps functionality. For more information, see the unit "Describe Microsoft Defender for Cloud Apps."

![A screenshot of the cloud apps node on the navigation panel of the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/defender-portal-cloud-apps.png)

A screenshot of the cloud apps node on the navigation panel of the Microsoft Defender portal.

### Cloud security

The Cloud security node in the Microsoft Defender portal provides access to Microsoft Defender for Cloud. The Cloud Overview dashboard is the landing page and gives security teams a clear, actionable view of their cloud security status across Azure, AWS, and GCP environments. The dashboard is organized around three key areas:

- **Security at a glance** – A snapshot of current security status including cloud secure score, threat protection alerts by severity, and asset coverage across Defender for Cloud plans.
- **Top actions** – Guidance on where to focus next, highlighting critical recommendations, high-severity incidents, and attack paths.
- **Trends over time** – Historical views of security posture and threat detection trends, helping teams track progress over 30 days, 3 months, or 6 months.

### Security Copilot

The Microsoft Defender portal includes access to the list of Agents in use. The portal also provides access to solutions and agents, available in the Security Store, that integrate with Microsoft Defender.

### SOC Optimization

Security operations center (SOC) teams actively look for opportunities to optimize both processes and outcomes.

SOC optimization surfaces ways you can optimize your security controls, gaining more value from Microsoft security services as time goes on.

![A screenshot of the SOC optimization page in the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/optimization.png)

A screenshot of the SOC optimization page in the Microsoft Defender portal.

### Reports

Reports are unified in the Microsoft Defender portal. Admins can start with a general security report, and branch into specific reports about endpoints, email & collaboration, cloud apps, infrastructure, and identities. The links here are dynamically generated based upon workload configuration.

![A screenshot of the reports page in the Microsoft Defender portal.](https://learn.microsoft.com/en-us/training/wwl-sci/describe-threat-protection-with-microsoft-365-defender/media/reports.png)

A screenshot of the reports page in the Microsoft Defender portal.

### Learning hub

The learning hub links you Microsoft Learn where you can get access to training courses, tutorials, documentation, and other relevant material.

### System

The system option in the Defender portal includes selections to configure permissions, view service health, and general settings.