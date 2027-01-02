# Ticket 01: Account-lockout
 
| Field | Detail |
|---|---|
| Date | 2027-01-01 |
| User | linhtranngoc, HR |
| Device | VMWin11 |
| Category | Account |
| Priority | Medium |
| Status | Resolved |
 
## Reported problem
 
"My account was locked out"
 
## Questions I asked
 
- How did this happened?
- Does the user remember the password after the locked out?
- What is the username and department of the user?
 
## Diagnosis
 
| Step | Command or tool | Result |
|---|---|---|
| 1 | Check username and department of the user on Server | There is a message appeared in this user account, stating that it was locked out on this Active Directory Domain Controller |
 
## Root cause
 
User has entered wrong password 4 times and was locked out.
 
## Resolution
 
1. Remembered password => Unlock + Tell user to reuse old password

2. Not remembered password => Unlock + Change password + Tick checkbox "User must change password at next logon"

## Verification
 
Check the message line beside the checkbox "Unlock account". If it disappeared, the user can login to their account normally.
 
## Prevention
 
Request user to save password in a note. 
 
## Screenshots
 
![Error](../screenshots/01-error.png)
![Diagnosis](../screenshots/01-diagnosis.png)
![Fixed](../screenshots/01-solved.png)
