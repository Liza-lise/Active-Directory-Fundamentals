# 04 – Organizational Units (OUs)

## 1. Introduction

An Organizational Unit (OU) is a container within an Active Directory domain used to organise directory objects such as users, groups and computers.

OUs help system administrators structure an organisation's directory environment according to departments, business functions, locations or administrative requirements.

They also provide a way to delegate administrative responsibilities and apply Group Policy Objects (GPOs) to specific groups of users and computers.

## 2. Why Are Organizational Units Important?

Organizational Units help organisations manage large numbers of directory objects efficiently.

Their main purposes include:

- Organising users and computers into logical structures.
- Simplifying user and computer administration.
- Supporting the application of Group Policy.
- Delegating administrative responsibilities.
- Separating departmental resources.
- Improving directory management and organisation.

Without a structured OU hierarchy, managing hundreds or thousands of directory objects can become difficult.

## 3. Understanding OU Hierarchy

Organizational Units can contain other OUs, creating a hierarchical structure.

For example, ZaliWrld Technologies may organise its Active Directory environment according to its departments.

### Example OU Structure

```text
zaliwrld.local
│
└── ZaliWrld
    │
    ├── IT
    │   ├── Users
    │   └── Computers
    │
    ├── Human Resources
    │   ├── Users
    │   └── Computers
    │
    ├── Finance
    │   ├── Users
    │   └── Computers
    │
    └── Administration
        ├── Users
        └── Computers
```

This structure separates employee accounts and computer accounts according to their departments.

It also makes it easier for administrators to manage resources and apply department-specific policies.

## 4. Creating an Organizational Unit

Administrators can create OUs using Active Directory Users and Computers.

### General procedure

1. Open Server Manager.
2. Navigate to Tools.
3. Select Active Directory Users and Computers.
4. Expand the domain.
5. Right-click the domain or existing OU.
6. Select New.
7. Select Organizational Unit.
8. Enter the OU name.
9. Confirm the creation.

The new OU will appear within the selected location in the directory hierarchy.

### PowerShell Example

An administrator can also create an OU using PowerShell:

```powershell
New-ADOrganizationalUnit -Name "IT" -Path "DC=zaliwrld,DC=local"
```

This command creates an Organizational Unit named IT directly under the specified domain distinguished name.

**Note:** The Active Directory PowerShell module must be available, and the administrator must have the required permissions.

## 5. Delegation of Administrative Control

Delegation allows administrators to assign specific administrative responsibilities to other authorised users or groups.

For example, a senior IT administrator may delegate password-reset responsibilities for a particular department to a designated support technician.

This allows routine tasks to be performed without giving every technician full domain administrative privileges.

Delegation should follow the principle of least privilege.

## 6. Group Policy and Organizational Units

Organizational Units are important when applying Group Policy Objects.

A GPO can be linked to an OU to apply supported configuration settings to users or computers within its scope.

For example:

- A password-related policy can be configured at the appropriate domain level.
- Desktop configuration settings can be applied to selected user OUs.
- Computer restrictions can be applied to selected computer OUs.

**Important:** Domain account password and account lockout policies are generally configured at the domain level or through appropriately configured fine-grained password policies, rather than simply linking a GPO to a departmental OU.

## 7. OU vs Security Group

Although Organizational Units and security groups are both important Active Directory components, they serve different purposes.

| Organizational Unit | Security Group |
|---|---|
| Organises directory objects. | Groups users and other supported security principals. |
| Supports Group Policy linking. | Supports permission assignment. |
| Supports administrative delegation. | Simplifies access management. |
| Creates a logical directory hierarchy. | Provides a way to manage access collectively. |

An OU does not automatically grant access to a resource.

A security group does not automatically organise users into a departmental directory hierarchy
