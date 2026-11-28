# Active Directory Home Lab

## Overview

This project documents the deployment and configuration of a Windows Server 2022 Active Directory laboratory built in VMware Workstation.

The environment was designed to simulate an enterprise network and includes:

- Active Directory Domain Services (AD DS)
- DNS Services
- Organizational Units (OU)
- User and Group Management
- Group Policy Objects (GPOs)
- Password Policies
- Account Lockout Policies
- Security Auditing
- Event Monitoring

---

## Lab Architecture

### Domain Controller

| Component | Value |
|------------|---------|
| Hostname | DC01 |
| OS | Windows Server 2022 |
| IP Address | 192.168.143.10 |
| Domain | corp.local |

### Client

| Component | Value |
|------------|---------|
| Hostname | WIN11-CLIENT |
| OS | Windows 11 Pro |
| IP Address | 192.168.143.20 |
| Domain Joined | Yes |

---

## Active Directory Structure

### Organizational Units

- IT
- HR
- Finance

### Users

- iporras
- mramirez
- cvega

### Security Groups

- IT_Admins
- HR_Users
- Finance_Users

---

## Group Policy Configuration

Configured policies:

### Password Policy

- Minimum password length: 12 characters
- Password complexity enabled
- Password history: 24 passwords
- Maximum password age: 90 days

### Account Lockout Policy

- Lockout threshold: 5 invalid attempts
- Lockout duration: 30 minutes
- Reset counter after: 30 minutes

### Audit Policy

- Account Logon Events
- Logon Events
- Account Management
- Policy Change

---

## Security Event Analysis

Validated Event IDs:

| Event ID | Description |
|-----------|-------------|
| 4624 | Successful Logon |
| 4720 | User Account Created |
| 4728 | Added to Security Group |
| 4740 | Account Locked Out |

---

## Group Policy Testing

A custom GPO was created:

```text
IT Workstation Restrictions
```

The policy successfully blocked access to:

- Control Panel
- Windows Settings

from the domain-joined workstation.

---

## Screenshots

### Domain Controller

![Domain Controller](Screenshots/02_DomainController/01_domain_controller_created.png)

### Organizational Units

![OU Structure](Screenshots/03_UsersAndGroups/01_organizational_units_created.png)

### Group Policy

![GPO](Screenshots/04_GPO/06_control_panel_restriction_enabled.png)

### Audit Policy

![Audit Policy](Screenshots/05_Hardening/05_audit_policy_configured.png)

---

## Skills Demonstrated

- Active Directory Administration
- DNS Management
- User and Group Administration
- Group Policy Management
- Windows
- Enterprise Identity Management

---

## Future Improvements

- LAPS
- Advanced Audit Policies
- Multiple Workstations
- Privileged Access Management
- SIEM Integration
