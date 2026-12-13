# 05 – Group Policy Management (GPO)

## 1. Introduction

Group Policy is a feature of Microsoft Windows that allows administrators to centrally manage and configure user and computer settings within an Active Directory environment.

It enables organisations to apply consistent security configurations, restrictions and system settings across multiple domain-connected computers and user accounts.

Group Policy Objects (GPOs) contain collections of configuration settings that administrators can apply to users and computers.

Group Policy is an important part of enterprise IT administration because it reduces the need to configure every computer individually.

## 2. What Is a Group Policy Object (GPO)?

A Group Policy Object is a collection of policy settings that control the configuration and behaviour of Windows users and computers.

Administrators create and manage GPOs using the Group Policy Management Console (GPMC).

A GPO can be linked to:

- Active Directory Sites.
- Active Directory Domains.
- Organizational Units (OUs).

The location where a GPO is linked determines which users and computers may receive its settings, subject to security filtering, WMI filtering and other processing rules.

## 3. Why Organisations Use Group Policy

Group Policy helps organisations maintain consistent configurations and enforce security requirements.

Common uses include:

- Enforcing security settings.
- Configuring password-related settings.
- Restricting access to selected Windows features.
- Configuring desktop environments.
- Managing scripts and software deployment.
- Configuring Windows Defender and other security settings.
- Managing computer and user configurations.

## 4. Computer Configuration vs User Configuration

Group Policy is divided into two main configuration sections.

### 4.1 Computer Configuration

Computer Configuration applies policy settings to computers.

These settings are processed based on the computer account's location and applicable policy scope.

Examples include:

- Windows security settings.
- Firewall configuration.
- Windows Update settings.
- System restrictions.
- Computer startup scripts.

### 4.2 User Configuration

User Configuration applies policy settings to user accounts.

These settings are processed based on the user's location and applicable policy scope.

Examples include:

- Desktop configuration.
- Control Panel restrictions.
- User logon scripts.
- Start menu settings.
- Certain application restrictions.

## 5. Group Policy Processing and Inheritance

Group Policy settings are processed through a hierarchy commonly described as:

**Local → Site → Domain → Organizational Unit**

This is known as LSDOU.

When multiple applicable policies configure the same setting, processing order and precedence determine the effective configuration.

Generally, policies applied later in the processing sequence can take precedence over earlier settings, depending on configuration and policy options.

Important concepts include:

- Inheritance.
- Enforced GPO links.
- Block Inheritance.
- Security Filtering.
- WMI Filtering.

Understanding these concepts helps administrators troubleshoot unexpected policy behaviour.

## 6. Example: Group Policy at ZaliWrld Technologies

ZaliWrld Technologies wants to apply consistent configurations to its employees and computers.

The IT administrator creates different GPOs for specific administrative requirements.

| GPO | Purpose |
|---|---|
| IT-Computer-Policy | Applies selected computer configurations to IT computers. |
| HR-User-Policy | Applies appropriate user settings to HR employees. |
| Finance-Security-Policy | Applies approved security configurations to Finance computers. |
| General-Desktop-Policy | Applies common desktop settings to selected users. |

These policies can be linked to appropriate OUs or other supported Active Directory locations.

The administrator must test policies before deploying them across the organisation.

## 7. Creating a Group Policy Object

An administrator can create a GPO using Group Policy Management.

### General procedure

1. Open Server Manager.
2. Navigate to Tools.
3. Select Group Policy Management.
4. Expand the forest and domain.
5. Locate the appropriate Organizational Unit.
6. Right-click the OU.
7. Select Create a GPO in this domain, and Link it here.
8. Enter the GPO name.
9. Open the Group Policy Management Editor.
10. Configure the required settings.
11. Review and test the policy.

The administrator must have the necessary permissions to create and manage GPOs.

## 8. Applying and Updating Group Policy

Domain-connected Windows computers periodically process applicable Group Policy settings.

Administrators can also request a policy refresh using Command Prompt:

```cmd
gpupdate /force
```

This command requests an update of applicable computer and user policies.

To view the Resultant Set of Policy information for the current user and computer, administrators can use:

```cmd
gpresult /r
```

For a more detailed HTML report:

```cmd
gpresult /h C:\Temp\GroupPolicyReport.html
```

The report can help identify which policies have been applied and investigate policy-related issues.

## 9. Group Policy Troubleshooting

Common Group Policy problems include:

- Policies not applying to the expected user or computer.
- Incorrect GPO links.
- Security filtering preventing policy application.
- DNS or domain connectivity problems.
- Incorrect OU placement.
- Conflicting policy settings.
- Replication problems between Domain Controllers.

A technician should investigate the affected account or computer, verify domain connectivity and examine policy results before changing configurations.

## 10. Group Policy and IT Support

Understanding Group Policy helps IT Support technicians investigate configuration and access-related issues.

Common responsibilities include:

- Checking whether the correct GPO is applied.
- Running Group Policy updates.
- Generating policy reports.
- Investigating configuration inconsistencies.
- Escalating policy configuration problems.
- Testing approved changes before deployment.

Technicians should avoid changing organisation-wide policies without proper authorisation.

## 11. Key Takeaways

Group Policy provides centralised management of Windows user and computer configurations.

Through GPOs, administrators can enforce consistent settings, manage security configurations and simplify administration across domain-connected environments.

Understanding GPO processing, inheritance and troubleshooting is essential for Windows Server and IT Support professionals.

## 12. References

- [Microsoft Learn – Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Microsoft Learn – Group Policy Processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)

---

**Document:** 05 – Group Policy Management  
**Project:** Active Directory Fundamentals & Practical Lab  
**Organisation Scenario:** ZaliWrld Technologies  
**Status:** Foundational documentation
