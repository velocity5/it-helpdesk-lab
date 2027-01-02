# it-helpdesk-lab
A small office network built in VirtualBox to practise common IT HelpDesk tasks: user administration, troubleshooting and ticket documentation. 
## Environment
 
| VM | OS | RAM | CPU | Role |
|---|---|---|---|---|
| VM_Server | Windows Server 2022 (evaluation) | 4 GB | 1 | AD DS, DNS, DHCP, file and print server |
| VM_Win11 | Windows 11 Enterprise (evaluation) | 4 GB | 2 | Domain-joined user PC |
 
Host machine: 12 GB RAM.
 
## Network
 
```
Internet
   |
 (NAT)
   |
 WINServer  10.0.2.15  (lab.local)
   |
 (Internal Network: 10.0.2.0/24)
   |
 VMWin11  (10.0.2.16)
```
 
## What I configured
 
- [x] Active Directory domain `lab.local`
- [x] DNS and DHCP
- [x] OUs for HR, Sales and IT, with test users and security groups
- [x] Department shared folders and share permissions using GPO
- [x] Group Policy: mapped drive, password and lockout policy
- [x] Simulated shared printer (no physical hardware)
 
## Support tickets
 
| # | Issue | Status | Write-up |
|---|---|---|---|
| 1 | Forgotten password / locked account | Done | [View](tickets/01-account-lockout.md) |
| 2 | No network (wrong DNS) | Done | [View](tickets/02-dns.md) |
| 3 | Access denied on shared folder | To do | [View](tickets/03-share-access.md) |
| 4 | Mapped drive missing | To do | [View](tickets/04-mapped-drive.md) |
| 5 | Printer not working (Stopped-print-spooler) | Done | [View](tickets/05-printer.md) |
| 6 | Printer not working (Access denied) | Done | [View](tickets/06-printer.md) |
| 7 | Employee onboarding | Done | [View](tickets/07-new-employee (onboarding).md) |
| 8 | Employee offboarding | Done | [View](tickets/08-new-employee (offboarding).md) |
 
## Skills practiced
 
Windows Server, Active Directory, DNS, DHCP, Group Policy, NTFS permissions, PowerShell, VirtualBox, troubleshooting, technical documentation.
 
## Repository structure
 
```
setup/         Build steps
tickets/       One file per ticket
scripts/       PowerShell scripts
screenshots/   Evidence for each step and ticket
```
 
## Note
 
This is a personal lab. All users, data and passwords are fictitious, and no workplace information is included.
