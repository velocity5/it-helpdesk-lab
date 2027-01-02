# Ticket 03: Share-access

| Field | Detail |
|---|---|
| Date | 2027-01-01 |
| User | linhhoangthuy, Sales |
| Device | VMWin11 |
| Category | Access |
| Priority | High |
| Status | Open / Resolved |

## Reported problem

"I cannot access to the Sales-Drive"

## Questions I asked

- When did it occur?
- Is there any error message appeared? If it has, what is the message?
- Is anyone else affected?
- Ask username and department of the user.

## Diagnosis

| Step | Command or tool | Result |
|---|---|---|
| 1 | Check user status on the Server | The user had been removed from the Sales Shared Drive, therefor, she can't access to the Sales Shared Drive |

## Root cause

Someone may accidently remove the user from the Sales Shared Drive

## Resolution

Re-assign the user on the Server and tell them to sign-out and sign-in again to see if it can access or not.

## Verification

User can access to the Shared Drive again.

## Prevention

Need to be careful while making any changes on the Server.

## Screenshots

![Error](../screenshots/00-error.png)
![Fixed](../screenshots/00-fixed.png)
