# 06 – DNS and Authentication in Active Directory

## 1. Introduction

Domain Name System (DNS) and authentication are essential components of an Active Directory Domain Services (AD DS) environment.

DNS enables computers to locate network resources and Domain Controllers, while authentication verifies the identity of users and computers attempting to access organisational resources.

Active Directory relies heavily on DNS to allow domain-connected devices to discover services and communicate with Domain Controllers.

Understanding these technologies is important for IT Support Technicians and Systems Administrators because DNS and authentication problems can prevent users from accessing their organisational accounts and resources.

## 2. What Is DNS?

Domain Name System (DNS) is a naming service that translates domain names and hostnames into IP addresses.

Computers use IP addresses to communicate across networks. DNS makes this process easier by allowing users and systems to use names instead of remembering numerical IP addresses.

### Example

A computer may need to communicate with a server named:

`server01.zaliwrld.local`

DNS helps resolve this hostname to the server's corresponding IP address.

Without properly configured DNS, domain-connected computers may struggle to locate Domain Controllers and other network services.

## 3. Why DNS Is Important in Active Directory

Active Directory uses DNS to locate Domain Controllers and discover services within a domain environment.

When a computer attempts to join a domain or authenticate against a Domain Controller, it uses DNS to locate the necessary services.

DNS also supports communication between domain-connected computers and servers.

Important DNS functions include:

- Resolving hostnames into IP addresses.
- Helping computers locate Domain Controllers.
- Supporting domain joining.
- Publishing Active Directory service locations.
- Supporting communication between network resources.

## 4. Important DNS Record Types

DNS uses different record types to provide information about network resources.

| Record | Purpose |
|---|---|
| A Record | Maps a hostname to an IPv4 address. |
| AAAA Record | Maps a hostname to an IPv6 address. |
| CNAME Record | Creates an alias for another hostname. |
| MX Record | Identifies mail servers for a domain. |
| PTR Record | Supports reverse DNS lookups. |
| SRV Record | Identifies servers providing specific services. |

### 4.1 SRV Records in Active Directory

Service (SRV) records are particularly important in Active Directory.

They allow domain-connected computers to discover services such as LDAP and Kerberos on available Domain Controllers.

Examples include:

- `_ldap._tcp.dc._msdcs.zaliwrld.local`
- `_kerberos._tcp.dc._msdcs.zaliwrld.local`

These records help clients discover the appropriate domain services.

## 5. What Is Authentication?

Authentication is the process of verifying the identity of a user, computer or other entity attempting to access a system.

In an Active Directory environment, users typically authenticate using their domain credentials.

For example, an employee at ZaliWrld Technologies enters their domain username and password when signing into a domain-connected computer.

The authentication process allows the organisation to verify the user's identity before granting access.

### Authentication vs Authorization

These two concepts are related but have different purposes.

| Authentication | Authorization |
|---|---|
| Verifies identity. | Determines access permissions. |
| Confirms who the user is. | Determines what the user can access. |
| Uses authentication credentials and protocols. | Uses permissions, group memberships and access-control rules. |

For example, a Finance employee may successfully authenticate but still be denied access to an IT department's restricted folder.

## 6. Kerberos Authentication

Kerberos is the default authentication protocol used by Active Directory in typical modern Windows domain environments.

It uses tickets to authenticate users and allow access to network services without repeatedly sending the user's password to each service.

Kerberos relies on a trusted Key Distribution Center (KDC), which operates on a Domain Controller.

### Basic Kerberos Authentication Process

1. A user signs into a domain-connected computer.
2. The computer contacts a Domain Controller to request authentication.
3. The Key Distribution Center verifies the authentication request.
4. The user receives a Ticket Granting Ticket (TGT) when authentication succeeds.
5. The TGT is used to request service tickets for network resources.
6. The user presents the appropriate service ticket when accessing a supported network service.

This ticket-based process helps provide secure authentication across an organisation's network.

### Kerberos Components

| Component | Description |
|---|---|
| KDC | Key Distribution Center responsible for issuing and managing Kerberos tickets. |
| TGT | Ticket Granting Ticket used to request service tickets. |
| Service Ticket | Ticket used to authenticate to a particular network service. |
| Domain Controller | Hosts the KDC in an Active Directory domain. |

## 7. NTLM Authentication

NTLM is another Microsoft authentication protocol.

Although Kerberos is preferred in modern Active Directory environments, NTLM may still be used in certain situations where Kerberos cannot be used or where compatibility is required.

For example, some older applications and configurations may rely on NTLM.

Organisations should assess NTLM usage and reduce unnecessary reliance on older authentication protocols where possible.

## 8. DNS and Authentication Working Together

Consider an employee at ZaliWrld Technologies attempting to access the company network.

The following simplified process takes place:

1. The employee switches on their domain-connected computer.
2. The computer uses DNS to locate an available Domain Controller.
3. The computer communicates with the Domain Controller.
4. Authentication takes place using an available supported protocol, commonly Kerberos.
5. Once authenticated, the user can access resources according to their permissions.

DNS discovery and authentication are separate processes, but they work together to support Active Directory operations.

## 9. Common DNS and Authentication Problems

IT Support technicians may encounter several issues involving DNS and domain authentication.

### 9.1 Unable to Locate a Domain Controller

Possible causes:

- Incorrect DNS server configuration.
- DNS records missing or incorrectly configured.
- Network connectivity problems.
- Domain Controller unavailable.

### 9.2 Domain Login Failure

Possible causes:

- Incorrect username or password.
- Locked or disabled user account.
- Network connectivity problems.
- Domain Controller unavailable.
- DNS resolution problems.

### 9.3 Kerberos Authentication Problems

Possible causes:

- Incorrect system time or clock synchronisation.
- DNS configuration issues.
- Missing or incorrect Service Principal Names (SPNs).
- Problems with the computer's domain trust relationship.

## 10. Troubleshooting Commands

IT Support technicians can use Windows command-line tools to investigate DNS and authentication issues.

### Check IP and DNS Configuration

```cmd
ipconfig /all
```

Displays network configuration, including the configured DNS servers.

### Test DNS Resolution

```cmd
nslookup zaliwrld.local
```

Checks whether the domain name can be resolved through DNS.

### Locate a Domain Controller

```cmd
nltest /dsgetdc:zaliwrld.local
```

Attempts to locate a Domain Controller for the specified domain.

### Display Kerberos Tickets

```cmd
klist
```

Displays Kerberos tickets available in the current logon session.

### Test Domain Secure Channel

```powershell
Test-ComputerSecureChannel -Verbose
```

Checks the secure channel between a domain-joined computer and its domain.

This PowerShell command requires the appropriate environment and permissions.

## 11. Practical Business Scenario

An employee at ZaliWrld Technologies reports that they cannot sign into their domain-connected computer.

The IT Support technician investigates the issue.

The technician:

1. Checks whether the computer has network connectivity.
2. Uses `ipconfig /all` to inspect the DNS configuration.
3. Uses `nslookup` to test domain name resolution.
4. Uses `nltest` to check whether a Domain Controller can be located.
5. Investigates the employee's account status.
6. Escalates any server-side authentication problems where necessary.

This structured troubleshooting process helps identify whether the problem relates to networking, DNS, the user account or domain authentication.

## 12. Key Takeaways

DNS plays an important role in Active Directory by helping computers locate Domain Controllers and discover network services.

Authentication verifies the identity of users and computers, while authorization determines which resources they can access.

Kerberos is the default authentication protocol in typical modern Active Directory domain environments, while NTLM remains available for certain compatibility scenarios.

Understanding DNS and authentication is essential for diagnosing domain login and network access problems.

## 13. References

- [Microsoft Learn – DNS and AD DS](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Microsoft Learn – Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft Learn – Windows DNS](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-top)

---

**Document:** 06 – DNS and Authentication  
**Project:** Active Directory Fundamentals & Practical Lab  
**Organisation Scenario:** ZaliWrld Technologies  
**Status:** Foundational documentation
