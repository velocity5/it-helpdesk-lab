# it-helpdesk-lab
A small office network built in VirtualBox to practise common IT HelpDesk tasks: user administration, troubleshooting and ticket documentation.
(Ongoing) 
## Environment
 
| VM | OS | RAM | CPU | Role |
|---|---|---|---|---|
| WIN-Server | Windows Server 2022 (evaluation) | 4 GB | 1 | AD DS, DNS, DHCP, file and print server |
| VMWin11 | Windows 11 Enterprise (evaluation) | 4 GB | 2 | Domain-joined user PC |
 
Host machine: 12 GB RAM.
 
## Network
 
```
Internet
   |
 (NAT)
   |
 WINServer  10.0.2.15  (lab.local)
   |
 (Internal Network: ??)
   |
 VMWin11  (IP from DHCP)
```
 
## What I configured
 
- [x] Active Directory domain `lab.local`
- [ ] DNS and DHCP
- [ ] OUs for HR, Sales and IT, with test users and security groups
- [ ] Department shared folders with NTFS and share permissions
- [ ] Group Policy: mapped drive, password and lockout policy
- [ ] Simulated shared printer (no physical hardware)
 
## Support tickets
 
| # | Issue | Status | Write-up |
|---|---|---|---|
| 1 | Forgotten password / locked account | To do | [View](tickets/01-account-lockout.md) |
| 2 | No network (wrong DNS) | To do | [View](tickets/02-dns.md) |
| 3 | Access denied on shared folder | To do | [View](tickets/03-share-access.md) |
| 4 | Mapped drive missing | To do | [View](tickets/04-mapped-drive.md) |
| 5 | Printer not working | To do | [View](tickets/05-printer.md) |
| 6 | Employee onboarding and offboarding | To do | [View](tickets/06-onboarding.md) |
 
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
