# 03 – Active Directory Users and Groups Management

## 1. Introduction

User and group management is one of the core administrative functions of Active Directory Domain Services (AD DS).

Organisations use Active Directory to create and manage employee accounts, assign access permissions and control how users interact with network resources.

Through Active Directory, administrators can centrally manage user identities and group memberships instead of configuring accounts individually on every computer.

## 2. User Accounts in Active Directory

A user account represents an individual who requires access to an organisational network.

Each user account contains information used to identify and authenticate the individual.

Common user account attributes include:

- Username
- Display name
- First name and surname
- Email address
- Department
- Job title
- Account status
- Group membership

### Example: Employee Account

At ZaliWrld Technologies, an employee working in the IT department may have the following account:

| Attribute | Example |
|---|---|
| Username | thabo.mkhize |
| Display Name | Thabo Mkhize |
| Department | Information Technology |
| Job Title | IT Support Technician |
| Domain | zaliwrld.local |

The account allows the employee to authenticate within the organisation's domain environment.

*All employee information in this example is fictional.*

## 3. Managing User Accounts

Administrators can perform several operations on Active Directory user accounts.

### 3.1 Creating User Accounts

When a new employee joins an organisation, an administrator creates a user account through Active Directory Users and Computers or supported administrative tools.

The administrator enters the employee's details, assigns a username and configures an initial password according to organisational policy.

### 3.2 Resetting Passwords

Users sometimes forget their passwords or experience authentication problems.

An authorised administrator can reset a user's password through Active Directory Users and Computers.

The administrator should follow the organisation's identity verification and password reset procedures before making changes.

### 3.3 Unlocking User Accounts

An account may become locked after repeated unsuccessful authentication attempts when an account lockout policy is configured.

An authorised administrator can investigate the cause and unlock the account where appropriate.

### 3.4 Disabling User Accounts

When an employee leaves an organisation or no longer requires access, their account may be disabled.

Disabling an account prevents normal authentication using that account while preserving its directory information for administrative purposes.

Account removal and retention should follow organisational procedures.

## 4. Understanding Active Directory Groups

Groups allow administrators to manage permissions and access for multiple users collectively.

Instead of assigning permissions to every employee individually, administrators can add employees to appropriate groups.

For example, employees working in the Finance department can belong to a Finance security group.

### 4.1 Security Groups

Security groups are used to assign permissions to resources.

Examples include:

- IT-Support
- HR-Department
- Finance-Department
- Administration

A security group can be granted access to a shared folder, printer or other supported network resource.

### 4.2 Distribution Groups

Distribution groups are primarily used for email distribution.

They allow organisations to send messages to multiple recipients through a group address.

Unlike security groups, distribution groups are not used to assign access permissions.

## 5. Group Scopes

Active Directory supports different group scopes that determine where group permissions and memberships can be used.

| Group Scope | Purpose |
|---|---|
| Domain Local | Primarily assigns permissions to resources within its own domain. |
| Global | Groups accounts from its own domain and can be used to assign permissions across trusted domains. |
| Universal | Can contain members from trusted domains within a forest and be used across the forest. |

Understanding group scopes helps administrators design effective access management structures.

## 6. User and Group Management Scenario

ZaliWrld Technologies has four departments:

- Information Technology
- Human Resources
- Finance
- Administration

The IT administrator creates individual accounts for employees and assigns them to appropriate security groups.

Example:

| Employee | Department | Security Group |
|---|---|---|
| Thabo Mkhize | IT | IT-Support |
| Nomsa Dlamini | HR | HR-Department |
| Sipho Ndlovu | Finance | Finance-Department |
| Ayanda Khumalo | Administration | Administration |

These groups can then be assigned permissions to relevant organisational resources.

## 7. Least Privilege Principle

The principle of least privilege means that users should receive only the permissions necessary to perform their assigned responsibilities.

For example:

- HR employees should receive access to authorised HR resources.
- Finance employees should receive access to authorised Finance resources.
- IT administrators should receive elevated permissions only when required.

This reduces unnecessary access and helps protect organisational information.

## 8. Common IT Support Responsibilities

IT Support technicians may be responsible for:

- Creating employee accounts.
- Resetting passwords.
- Unlocking locked accounts.
- Disabling accounts when authorised.
- Checking user account status.
- Reviewing group membership.
- Investigating access-related problems.
- Escalating permission issues when necessary.

All administrative actions should follow organisational security procedures and assigned access rights.

## 9. Key Takeaways

Active Directory user and group management provides a centralised method of managing employee identities and resource access.

User accounts represent individual identities, while groups simplify the assignment and administration of permissions.

Understanding these concepts is essential for IT Support Technicians and Systems Administrators working in Windows domain environments.

## 10. References

- Microsoft Learn – [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- Microsoft Learn – [Security Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- Microsoft Learn – [Active Directory Users and Computers](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/active-directory-users-and-computers)

---

**Document:** 03 – Users and Groups Management  
**Project:** Active Directory Fundamentals & Practical Lab  
**Organisation Scenario:** ZaliWrld Technologies  
**Status:** Foundational documentation
