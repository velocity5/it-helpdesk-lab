# Ticket 05: Printer-is-not-working (Stopped-print-spooler)

| Field | Detail |
|---|---|
| Date | 2027-01-02 |
| User | vanhoangthi, HR |
| Device | VMWin11 |
| Category | Printer (virtual) |
| Priority | Medium |
| Status | Resolved |

## Reported problem

"I cannot print, there is a pop-up message stated that the Spooler-Service was stopped"

## Questions I asked

- When did it start?
- What changed before it happened?
- Is anyone else affected?
- Username and department of the user

## Diagnosis

| Step | Command or tool | Result |
|---|---|---|
| 1 | Spooler-Service was stopped | User are unable to print |

## Root cause

Vary

## Resolution

1. Start spooler service again by using cmd: Start-Service Spooler

## Verification

User can use the printer normally

## Prevention

Unknown

## Screenshots

![Error](../screenshots/05-error.png)
![Fixed](../screenshots/05-fixed.png)
