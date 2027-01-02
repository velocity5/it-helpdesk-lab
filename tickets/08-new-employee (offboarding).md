# Ticket 08: New-employee (offboarding)

| Field | Detail |
|---|---|
| Date | 2027-01-01 |
| User | cuongdaomanh, Sales |
| Device | VMWin11 |
| Category | Offboarding |
| Priority | Medium |
| Status | Resolved |

## Reported problem

New user did not work in the company anymore

## Questions I asked

- Username and department of the user

## Diagnosis

| Step | Command or tool | Result |
|---|---|---|
| 1 | Check username and department on the Server | Change password and disable the account. </p> Move the account to the OU called: Disabled Users |

## Root cause

None

## Resolution

Stored user account just in case the user come back.

## Verification

Others cannot login to this user account.

## Prevention

Does not apply

## Screenshots

![Disabled](../screenshots/08-disabled-user.png)
![Login](../screenshots/08-disabled-user-attempt-login.png)
