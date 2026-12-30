
# Active Directory — Identity and Access Management (IAM)

## Project Overview

I expanded my existing Active Directory home lab to simulate enterprise-level identity and access management, departmental resource security, employee lifecycle administration, and security troubleshooting.

The objective of this project was to implement, manage, and validate user access throughout an employee's lifecycle while applying Role-Based Access Control (RBAC) and the Principle of Least Privilege.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Server | Windows Server 2022 |
| Client | Windows 11 Pro |
| Domain | LAB.local |
| Domain Controller | DC01 |
| Server IP Address | 192.168.56.10 |
| Client IP Address | 192.168.56.101 |

## Technologies and Tools

- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Group Policy Management Console (GPMC)
- Group Policy Preferences (GPP)
- NTFS and SMB share permissions
- Windows PowerShell
- Windows Event Viewer
- Kerberos authentication
- DNS and Windows Time Service
- Server Message Block (SMB)

## 1. Role-Based Access Control

Implemented departmental access controls using Active Directory security groups for the following departments:

- Finance
- Human Resources
- Information Technology
- Marketing

Configured departmental folder permissions to restrict unauthorized access and ensure employees could access resources appropriate to their assigned roles.

Identified inherited permissions that allowed unintended access to departmental folders. Corrected the affected permission entries and validated the results using domain user accounts.

## 2. Automated Network Drive Mapping

Configured Group Policy Preferences to automatically map the Finance network drive for authorized employees.

### Configuration

- Group Policy Object: Finance-Drive-Mapping
- Network Path: \\DC01\Finance
- Drive Letter: F:
- Action: Update
- Reconnect: Enabled
- Item-Level Targeting: Security group membership

Validated that drive mapping and resource authorization were controlled independently through Group Policy and folder permissions.

## 3. Principle of Least Privilege

Implemented two Finance security groups to provide different levels of resource access.

| Permission | Finance | Finance-ReadOnly |
|---|---|---|
| Access network drive | Allowed | Allowed |
| Read documents | Allowed | Allowed |
| Create documents | Allowed | Denied |
| Modify documents | Allowed | Denied |
| Delete documents | Allowed | Denied |

Used multiple domain accounts to validate permissions and confirm that changes did not negatively affect authorized employees.

## 4. Employee Promotion and Access Management

Simulated an employee promotion requiring increased access to departmental resources.

### Implementation

1. Located the employee account in Active Directory.
2. Added the employee to the Finance security group.
3. Removed the employee from the Finance-ReadOnly security group.
4. Verified the employee's updated resource access.

Successfully validated document creation, modification, and deletion without changing existing folder permissions or Group Policy configurations.

This demonstrated the administrative benefits of managing resource access through security group membership.

## 5. Employee Offboarding and Access Revocation

Simulated the termination of an employee who was actively signed in to a domain-joined workstation.

### Offboarding Procedure

1. Disabled the employee's Active Directory account.
2. Verified the disabled account status using PowerShell.
3. Identified existing SMB sessions.
4. Terminated the employee's original SMB session.
5. Investigated an unexpected automatic reconnection.
6. Analyzed Windows Security event logs.
7. Terminated the employee's Windows logon session.
8. Verified that subsequent Windows authentication was denied.
9. Terminated the remaining SMB session.
10. Confirmed that no matching SMB sessions remained.

The Active Directory account was preserved for auditing purposes.

## 6. Security Incident Investigation

During the offboarding exercise, I discovered that disabling an Active Directory account did not immediately revoke an existing employee's resource access.

The employee retained access to the Finance network drive and established another SMB session after the original session was terminated.

I investigated this behavior using PowerShell, Kerberos ticket inspection, and Windows Security event logs.

### Security Event Correlation

| Time | Event ID | Description |
|---|---|---|
| 4:02:04 PM | 4725 | Employee account disabled |
| 4:04:52 PM | 4624 | Successful Kerberos logon |

The successful Kerberos logon occurred 2 minutes and 48 seconds after the account was disabled.

This demonstrated that disabling an account alone may not immediately invalidate existing authentication contexts.

A subsequent Kerberos ticket inspection displayed zero cached tickets. The exact reason for this discrepancy was not conclusively established.

### Resolution

Terminated the employee's Windows logon session and remaining SMB connection.

Verified that the employee could no longer sign in to the tested workstation and that no matching SMB sessions remained on the file server.

## 7. DNS and Group Policy Troubleshooting

Investigated Group Policy processing failures affecting the Windows 11 domain client.

### Diagnostic Findings

- Windows Time synchronization issues
- Multiple IP addresses returned for the domain controller
- Group Policy processing errors
- LDAP and domain controller discovery errors

### Corrective Actions

- Configured external time synchronization on the domain controller.
- Verified domain client time synchronization.
- Disabled DNS registration on the secondary server network adapter.
- Flushed the client's DNS resolver cache.
- Verified domain controller discovery.
- Tested the workstation's domain secure channel.
- Verified LDAP connectivity.
- Ran domain controller diagnostic tests.
- Restarted the Windows 11 workstation.

Following these corrective actions and the workstation restart, both computer and user Group Policy updates completed successfully.

The exact individual cause of the remaining Group Policy failure was not conclusively isolated.

## 8. Administrative and Troubleshooting Commands

### Active Directory

```powershell
Get-ADUser -Identity MJohnson -Properties Enabled |
Select-Object Name, SamAccountName, Enabled
```

### SMB Session Management

```powershell
Get-SmbSession

Get-SmbSession -ClientUserName "LAB\MJohnson"

Get-SmbSession -ClientUserName "LAB\MJohnson" |
Format-List *

Close-SmbSession -SessionId 257698038293
```

### Group Policy

```cmd
gpupdate /force
gpresult /r
```

### DNS and Domain Connectivity

```cmd
ipconfig /all
ipconfig /flushdns
nslookup DC01.LAB.local
nltest /dsgetdc:LAB.local /force
dcdiag /q
dcdiag /test:dns /v
```

### Authentication and Secure Channel

```cmd
klist
```

```powershell
Test-ComputerSecureChannel -Verbose
Test-NetConnection DC01.LAB.local -Port 389
```

### Windows Time Service

```cmd
w32tm /query /status
w32tm /query /source
w32tm /resync /rediscover
```

## 9. Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |

## 10. Project Results

- Successfully implemented role-based resource access.
- Enforced the Principle of Least Privilege.
- Automated departmental network drive mapping.
- Validated read-only and modify permissions.
- Simulated employee promotion and offboarding.
- Managed SMB sessions using PowerShell.
- Investigated Kerberos authentication behavior.
- Analyzed and correlated Windows Security events.
- Troubleshot DNS and Group Policy processing failures.
- Verified access revocation within the lab environment.

## Skills Demonstrated

- Active Directory Administration
- Identity and Access Management
- Role-Based Access Control
- Windows Server Administration
- Group Policy Management
- PowerShell Administration
- Network Troubleshooting
- Security Event Analysis
- Authentication Troubleshooting
- Access Control Management
- Employee Lifecycle Management
- Technical Documentation

## Key Takeaways

This project strengthened my understanding of enterprise identity management, Windows authentication, resource security, and systematic troubleshooting.

I learned that successful administration requires more than implementing configuration changes. It also requires validating results, investigating unexpected behavior, and documenting findings accurately.

## Author

Geno Lee

CompTIA A+ | CompTIA Security+

IT Support | Systems Administration | Networking


---

## 11. Project Screenshots and Validation Evidence

The following screenshots document the implementation,
security testing, troubleshooting, and validation
performed throughout this hands-on IAM project.

### Departmental Access Control

![Department Access Denied](Screenshots/01-Department-Access-Denied.png)

Unauthorized access to departmental resources was
successfully restricted.

### Automated Network Drive Mapping

![Mapped Network Drives](Screenshots/02-Mapped-Network-Drives.png)

Departmental network drives displayed on the Windows 11 domain workstation.

### Security Group Membership

![Finance Group Membership](Screenshots/03-Finance-Group-Membership.png)

Used command-line tools to inspect user identity and security group membership.

### Principle of Least Privilege

![Read-Only File Access Denied](Screenshots/04-ReadOnly-File-Access-Denied.png)

Tested file modification restrictions for a read-only Finance user.

### Employee Offboarding and Security Auditing

![Account Disabled Event 4725](Screenshots/05-Account-Disabled-Event-4725.png)

Windows Security Event ID 4725 recorded the administrative account disablement.

### Kerberos Authentication Investigation

![Kerberos Authentication Event 4624](Screenshots/06-Kerberos-Authentication-Event-4624.png)

Investigated successful authentication recorded after the account was disabled.

### SMB Session Investigation

![SMB Session Reestablished](Screenshots/07-SMB-Session-Reestablished.png)

Investigated the reestablishment of an SMB session following session termination.

### Kerberos Ticket Inspection

![Zero Cached Kerberos Tickets](Screenshots/08-Kerberos-Zero-Cached-Tickets.png)

Inspected cached Kerberos tickets during the security investigation. The exact cause of the observed authentication behavior was not conclusively established.

### Post-Purge Access Validation

![Post-Purge Write Test](Screenshots/09-Post-Purge-Write-Test.png)

Performed additional resource access testing following Kerberos ticket purging.

### Disabled Account with Active SMB Session

![Disabled Account Active SMB Session](Screenshots/10-Disabled-Account-Active-SMB-Session.png)

Identified an active SMB session associated with a disabled Active Directory account.

### Disabled Account Login Rejection

![Disabled Account Login Rejected](Screenshots/11-Disabled-Account-Login-Rejected.png)

Verified that the disabled employee account could not complete a new interactive domain sign-in.

### SMB Session Termination

![SMB Session Termination](Screenshots/12-SMB-Session-Termination.png)

Terminated the remaining SMB session using PowerShell and verified that no matching session remained at the time of testing.
