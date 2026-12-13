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

## 5. Active Directory Group Scopes

Active Directory supports different group scopes that determine where group permissions and memberships can be used.

| Group Scope | Purpose |
|---|---|
| Domain
