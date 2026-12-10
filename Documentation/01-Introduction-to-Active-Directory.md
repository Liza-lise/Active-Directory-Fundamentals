# 01 – Introduction to Active Directory

## 1. What is Active Directory?

Active Directory (AD) is a directory service developed by Microsoft for Windows domain networks. It provides a centralized way to manage and organise network resources, including user accounts, computers, groups and other directory objects.

In an organisational environment, Active Directory allows system administrators to manage employee accounts, control access to resources and enforce security policies from a central location.

Instead of configuring every computer and user account individually, administrators can use Active Directory to manage resources across an organisation's network.

## 2. Why Do Organisations Use Active Directory?

Organisations use Active Directory to simplify IT administration, improve security and centralise identity management.

Its main purposes include:

**Centralised User Management**

Administrators can create, modify, disable and manage employee accounts from a central directory.

**Authentication**

Active Directory enables users to authenticate using domain credentials when accessing organisational network resources.

**Access Control**

Administrators can assign permissions to users and security groups, controlling who can access specific resources.

**Group Policy Management**

Group Policy allows administrators to centrally configure security settings and computer or user configurations.

**Organisational Structure**

Users and computers can be organised into Organizational Units (OUs), making administration easier.

## 3. Active Directory in a Business Environment

Consider ZaliWrld Technologies, a fictional technology company with four departments:

- Information Technology
- Human Resources
- Finance
- Administration

Each employee requires a computer account and access to specific company resources.

Without centralised directory management, administrators would have to manage many settings individually.

With Active Directory, the IT department can:

1. Create individual employee accounts.
2. Organise employees into departmental Organizational Units.
3. Assign users to appropriate security groups.
4. Manage access to shared network resources.
5. Apply security policies through Group Policy.
6. Disable accounts when employees leave the organisation.

This improves consistency, security and administrative efficiency.

## 4. Important Active Directory Terminology

| Term | Description |
|---|---|
| Active Directory (AD) | Microsoft's directory service for managing network identities and resources. |
| AD DS | Active Directory Domain Services, the Windows Server role that provides directory services. |
| Domain | A logical administrative boundary containing directory objects. |
| Domain Controller (DC) | A server running AD DS that authenticates users and maintains directory information. |
| Forest | The top-level logical structure of one or more AD domains. |
| Tree | A collection of domains arranged in a hierarchical namespace. |
| Organizational Unit (OU) | A container used to organise directory objects and delegate administration. |
| Group Policy | A feature used to centrally manage user and computer settings. |
| DNS | Domain Name System, which helps locate domain services and resolve names. |

## 5. How Active Directory Works

Active Directory operates through a centralised directory environment.

A simplified authentication process looks like this:

1. An employee switches on a domain-joined computer.
2. The employee enters their domain username and password.
3. The computer communicates with a Domain Controller.
4. The Domain Controller processes the authentication request using Kerberos or another supported authentication mechanism.
5. If authentication succeeds, the user receives access according to their permissions and applicable policies.

**Important:** Authentication confirms a user's identity, while authorization determines what that user is allowed to access.

## 6. Active Directory and IT Support

Understanding Active Directory is important in IT Support and Systems Administration because technicians frequently work with user accounts and domain-connected computers.

Common IT support responsibilities include:

- Creating and managing user accounts.
- Resetting forgotten passwords.
- Unlocking locked accounts.
- Checking account status.
- Managing group membership.
- Investigating domain login problems.
- Checking computer domain membership.
- Troubleshooting authentication and access issues.

These activities help maintain reliable access to organisational IT resources.

## 7. Key Takeaways

Active Directory is an important technology in traditional Windows-based enterprise environments.

It provides centralised identity management, authentication, access control and policy administration.

For IT Support professionals, understanding Active Directory helps with everyday tasks involving employee accounts, computers, permissions and domain connectivity.

## 8. References

- Microsoft Learn – [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- Microsoft Learn – [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)

---

**Document:** 01 – Introduction to Active Directory  
**Project:** Active Directory Fundamentals & Practical Lab  
**Organisation Scenario:** ZaliWrld Technologies  
**Status:** Foundational documentation
