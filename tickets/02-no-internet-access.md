# Ticket 02: No-internet-access

| Field | Detail |
|---|---|
| Date | 2027-01-01 |
| User | michaeltran, Sales |
| Device | VMWin11 |
| Category | Network |
| Priority | High |
| Status | Resolved |

## Reported problem

"Can't connect to the internet, globe icon. Already check the cable, didn't help."

## Questions I asked

- When did it occur?
- Was it only user's computer can't access to the internet or it affect to the whole department?
- Ask for username and department of this user

## Diagnosis

| Step | Command or tool | Result |
|---|---|---|
| 1 | Come down to the user's computer and ping to the Server's IP address | Ping OK |
| 2 | Use commands ipconfig /all and nslookup to check what is wrong | The DNS Servers is pointing at the wrong address </p>(127.0.0.1 is the right DNS Servers address)|

## Root cause

DNS server was setting wrong.

## Resolution

Assign DNS automatically from DNS server

## Verification

The globe icon disappeared, user can access the internet

## Prevention

[How to stop it happening again]

## Screenshots

![Error](../screenshots/00-error.png)
![Fixed](../screenshots/00-fixed.png)
