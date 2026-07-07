---
status: not-started
tags:
  - sc900
  - domain/MicrosoftEntraID
  - "#roles"
Clipping:
---

### Built-in roles

Microsoft Entra ID includes many built-in roles, which are roles with a fixed set of permissions. A few of the most common built-in roles are:

- **Global administrator:** users with this role have access to all administrative features in Microsoft Entra. The person who signs up for the Microsoft Entra tenant automatically becomes a global administrator.
- **User administrator:** users with this role can create and manage all aspects of users and groups. This role also includes the ability to manage support tickets and monitor service health.
- **Billing administrator:** users with this role make purchases, manage subscriptions and support tickets, and monitor service health.

### Difference between Microsoft Entra RBAC and Azure RBAC

Microsoft Entra built-in and custom roles are a form of RBAC in that they control access to Microsoft Entra resources. This is referred to as Microsoft Entra RBAC. In the same way that Microsoft Entra roles can control access to Microsoft Entra resources, so too can Azure roles control access to Azure resources. This is referred to as Azure RBAC. Although the concept of RBAC applies to both Microsoft Entra RBAC and Azure RBAC, what they control are different.

- **Microsoft Entra RBAC** - Microsoft Entra roles control access to Microsoft Entra resources such as users, groups, and applications.
- **Azure RBAC** - Azure roles control access to Azure resources such as virtual machines or storage using Azure Resource Management.