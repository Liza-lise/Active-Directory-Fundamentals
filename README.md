# Active Directory Fundamentals & Practical Lab

**Microsoft Active Directory | Windows Server Administration | IT Infrastructure**

## Project Overview

This repository explores Microsoft Active Directory Domain Services (AD DS), a directory service used by organisations to centrally manage users, computers, authentication and access to network resources.

The project combines technical documentation with a practical laboratory implementation to demonstrate an understanding of identity management, Windows Server administration, network infrastructure and organisational security.

A fictional organisation, **ZaliWrld Technologies**, will serve as the case study throughout the project.

The objective is to understand how Active Directory supports the administration of users, devices and security policies within a business environment.

## Project Objectives

- Understand the architecture and functionality of Active Directory.
- Explore domains, forests, trees and domain controllers.
- Understand user accounts, security groups and organizational units.
- Explore Group Policy Objects (GPOs) and centralized policy management.
- Understand the relationship between DNS and Active Directory.
- Explore domain authentication and access control.
- Configure and manage a basic Active Directory environment.
- Perform domain joining, user management and basic troubleshooting.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Windows Server | Server operating system |
| Active Directory Domain Services | Centralized identity and directory management |
| Active Directory Users and Computers | User, group and OU administration |
| Group Policy Management | Centralized policy configuration |
| DNS | Domain name resolution |
| Windows Client | Domain joining and client-side testing |
| Virtualization | Creating an isolated laboratory environment |

## Laboratory Scenario

The practical environment will simulate the IT infrastructure of ZaliWrld Technologies.

The organisation consists of several departments:

- Information Technology
- Human Resources
- Finance
- Administration

Active Directory will be used to organise employee accounts, manage security groups, structure departments and apply appropriate access policies.

### Planned Environment

- One Windows Server acting as a Domain Controller.
- Active Directory Domain Services configured on the server.
- A structured organisational unit hierarchy.
- Department-based user accounts and security groups.
- Group Policy configurations.
- A Windows client joined to the domain.

*The environment described above represents the planned laboratory configuration and will be updated as implementation progresses.*

## Repository Structure

```text
Active-Directory-Fundamentals/
│
├── README.md
│
├── Documentation/
│   ├── 01-Introduction-to-Active-Directory.md
│   ├── 02-Active-Directory-Architecture.md
│   ├── 03-Users-and-Groups.md
│   ├── 04-Organizational-Units
