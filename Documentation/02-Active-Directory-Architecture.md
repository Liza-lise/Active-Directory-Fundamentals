# 02 – Active Directory Architecture

## 1. Introduction

Active Directory Domain Services (AD DS) uses a logical and physical architecture to organise, store and manage directory information across an organisation's network.

Understanding this architecture is important for IT Support Technicians and Systems Administrators because it explains how users, computers, servers and network resources are managed within a Windows domain environment.

The main logical components include:

- Forests
- Trees
- Domains
- Organizational Units (OUs)
- Objects

The physical components include:

- Domain Controllers
- Sites
- Subnets
- Replication infrastructure

## 2. Logical Components of Active Directory

### 2.1 Forest

A forest is the highest-level logical structure in an Active Directory environment.

It can contain one or more domains that share a common schema, configuration and global catalog.

The forest establishes the overall security and administrative boundary of the Active Directory environment.

**Example:**

A large organisation operating multiple business divisions may use a single forest containing multiple domains.

### 2.2 Tree

A tree is a collection of one or more Active Directory domains arranged in a hierarchical namespace.

Domains within the same tree share a contiguous DNS namespace.

**Example:**

- company.local
- sales.company.local
- hr.company.local

These domains form a hierarchical namespace.

### 2.3 Domain

A domain is a logical administrative unit containing objects such as users, computers, groups and other directory resources.

Domains provide a way to organise and manage identities, authentication and administrative policies.

**Example:**

ZaliWrld Technologies could operate a domain named:

zaliwrld.local

Within this domain, administrators can create employee accounts, computer accounts and security groups.

### 2.4 Organizational Units (OUs)

Organizational Units are containers within a domain used to organise directory objects.

They help administrators structure users, groups and computers according to departments, locations or administrative requirements.

**Example:**

ZaliWrld Technologies could use the following structure:

- ZaliWrld
  - IT Department
  - Human Resources
  - Finance
  - Administration

OUs can also support Group Policy application and delegation of administrative responsibilities.

### 2.5 Objects

Objects are individual resources stored in Active Directory.

Examples include:

- User accounts
- Computer accounts
- Security groups
- Printers
- Organizational Units

Each object has attributes that describe it.

For example, a user object may contain a username, display name, email address and other directory attributes.

## 3. Physical Components of Active Directory

### 3.1 Domain Controller (DC)

A Domain Controller is a Windows Server computer running Active Directory Domain Services.

Its responsibilities include:

- Authenticating domain users and computers.
- Maintaining directory information.
- Processing directory queries.
- Participating in directory replication.
- Supporting domain security and administration.

An organisation may deploy multiple Domain Controllers to improve availability and distribute authentication requests.

### 3.2 Active Directory Sites

Sites represent the physical structure of an organisation's network.

They are associated with IP subnets and help Active Directory manage authentication and replication across different physical locations.

For example, a company with offices in Durban and Johannesburg may configure separate Active Directory sites for each location.

### 3.3 Replication

Replication is the process through which changes made to Active Directory information are synchronised between Domain Controllers.

For example, when an administrator creates a new user account on one Domain Controller, the change can be replicated to other Domain Controllers.

Replication helps maintain consistent directory information throughout the environment.

## 4. Understanding the Architecture Through a Business Scenario

ZaliWrld Technologies operates a Windows-based organisational network.

Its Active Directory environment includes:

- One forest.
- One domain named zaliwrld.local.
- One or more Domain Controllers.
- Departmental Organizational Units.
- User and computer objects.
- Security groups for resource access.

This structure allows administrators to manage employees and computers centrally.

As the organisation grows, additional Domain Controllers or domains may be introduced depending on its infrastructure and administrative requirements.

## 5. Logical vs Physical Architecture

| Logical Architecture | Physical Architecture |
|---|---|
| Forests | Domain Controllers |
| Trees | Sites |
| Domains | Subnets |
| Organizational Units | Network connectivity |
| Directory objects | Replication infrastructure |

Logical architecture describes how directory resources are organised.

Physical architecture describes where directory services operate and how they communicate across the network.

## 6. Why This Matters in IT Support

Understanding Active Directory architecture helps IT Support professionals investigate problems such as:

- Users being unable to authenticate.
- Computers failing to locate a Domain Controller.
- Domain connectivity problems.
- DNS configuration issues.
- Replication inconsistencies.
- Users experiencing different policy settings.

A technician who understands the architecture can investigate the underlying cause instead of simply restarting a computer or resetting a password.

## 7. Key Takeaways

Active Directory architecture provides a structured way to organise and manage identities and network resources.

Forests, trees and domains define the logical structure, while Domain Controllers, sites and replication support the physical operation of the environment.

Understanding these components provides a foundation for learning user administration, Group Policy, DNS and domain authentication.

## 8. References

- Microsoft Learn – [Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
- Microsoft Learn – [Active Directory Replication Concepts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)

---

**Document:** 02 – Active Directory Architecture  
**Project:** Active Directory Fundamentals & Practical Lab  
**Organisation Scenario:** ZaliWrld Technologies  
**Status:** Foundational documentation
