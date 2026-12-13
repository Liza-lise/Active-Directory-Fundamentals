# Active Directory Security and Best Practices

## 1. Introduction

Active Directory security involves protecting user accounts, computers, groups, domain controllers and organisational information from unauthorised access.

IT administrators must apply security policies and monitor the environment to reduce security risks.

The main objectives are:

- Protect user identities and credentials.
- Prevent unauthorised access.
- Apply appropriate permissions.
- Protect privileged accounts.
- Monitor suspicious activities.
- Maintain a secure domain environment.

## 2. Principle of Least Privilege

The principle of least privilege means that users should receive only the permissions required to perform their assigned duties.

For example:

- An ordinary employee should not have Domain Administrator permissions.
- An HR employee should only access authorised HR resources.
- An IT Support technician should receive permissions appropriate to their responsibilities.

Giving users unnecessary permissions increases security risks.

## 3. Privileged Accounts

Privileged accounts have elevated permissions that allow administrators to manage important parts of an Active Directory environment.

Examples include:

- Domain Admins: Members have extensive administrative permissions within a domain.
- Enterprise Admins: Members have forest-wide administrative permissions.
- Schema Admins: Members can make changes to the Active Directory schema.

### Security recommendations

- Avoid using privileged accounts for everyday activities.
- Restrict membership of administrative groups.
- Use separate administrator and standard user accounts.
- Review privileged group membership regularly.
- Protect administrator credentials.

## 4. Password and Account Security

User accounts must be protected against unauthorised access.

Security practices include:

- Enforcing appropriate password policies.
- Preventing password sharing.
- Disabling accounts that are no longer required.
- Reviewing inactive accounts.
- Applying suitable account lockout policies.
- Using multi-factor authentication through compatible identity and authentication solutions where available.

Account lockout policies can help reduce password-guessing attempts, but they must be configured carefully to avoid unnecessary disruption.

## 5. User Permissions and Access Control

Active Directory security groups simplify permission management.

Instead of assigning permissions individually to every employee, administrators can place users into groups based on their roles.

For example:

- HR Group: Access to authorised HR resources.
- Finance Group: Access to authorised finance resources.
- IT Support Group: Access to approved technical resources.

### Share and NTFS Permissions

Windows file access can be controlled through:

- Share permissions: Control access through a network share.
- NTFS permissions: Control access to files and folders on an NTFS volume.

Administrators should review both permission types to ensure that users receive only the access they need.

## 6. Auditing and Monitoring

Auditing helps administrators identify important activities and investigate security incidents.

Windows security logs can contain information about:

- Successful and failed logon attempts.
- User account creation and deletion.
- Password changes and account lockouts.
- Changes to security groups.
- Changes to security policies.

Administrators can use Event Viewer to review relevant logs.

The Security event log is particularly useful when investigating account-related issues.

## 7. Protecting Domain Controllers

Domain Controllers are critical infrastructure because they provide authentication and directory services.

Recommended security practices include:

- Keep Windows Server updated.
- Restrict physical and administrative access.
- Use strong administrator account protection.
- Monitor important system events.
- Maintain reliable backups.
- Avoid installing unnecessary applications.
- Follow organisational security procedures.

## 8. Managing Departing Employees

When an employee leaves an organisation, their access must be reviewed and removed according to company procedures.

Typical IT Support responsibilities include:

1. Confirm the authorised offboarding request.
2. Disable the employee's account when instructed.
3. Review group memberships and access permissions.
4. Follow the organisation's process for email and file access.
5. Document the completed actions.
6. Escalate any unusual access or security concerns.

## 9. Useful PowerShell Commands

The following commands can help administrators inspect account and group information.

### View Active Directory users

```powershell
Get-ADUser -Filter *
```

### View members of a security group

```powershell
Get-ADGroupMember -Identity "Domain Admins"
```

### Find locked accounts

```powershell
Search-ADAccount -LockedOut
```

### Find disabled accounts

```powershell
Search-ADAccount -AccountDisabled
```

### View recent security events

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

These commands are examples for authorised administrative environments. Some require suitable permissions, and the Active Directory PowerShell module must be available.

## 10. Practical IT Support Scenario

An employee reports that they can access a shared company folder even though they recently changed departments.

An IT Support technician should:

1. Confirm the employee's current department and authorised access.
2. Review the employee's Active Directory group memberships.
3. Identify groups that provide access to the folder.
4. Confirm the required changes with the authorised manager.
5. Follow the organisation's permission-management procedure.
6. Document the investigation and actions taken.

This demonstrates how Active Directory supports access control and organisational security.

## 11. Conclusion

Active Directory security requires continuous monitoring, responsible permission management and proper account administration.

IT Support technicians play an important role in protecting organisational resources by following security policies, managing user access and escalating suspicious activities.

**Key lesson:** Users should have the access they need to perform their duties, but no more than necessary.
