# Who's Home? — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Windows%20Security-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 01
- **OS:** Windows
- **Category:** User Account Investigation

## Enumeration & Investigation

- Reviewed accounts using Local Users and Groups.
- Checked administrative privileges through the Administrators group.
- Investigated Windows Security logs using Event Viewer.
- Event ID `4720` — User account created.
- Event ID `4624` — Successful login.
- Identified the suspicious account: `betti_user`.
- Disabled the unauthorized account.

## Answers

| Question | Answer |
|---|---|
| Employee of the Month | Vihari |
| New Intern | Buzz |
| Suspicious Account | betti_user |

## Flag

```text
THM{b3tt1_d4ngs_l0ck3d_0ut}
```

## Key Learning

- Windows user accounts and groups
- Administrator privileges
- Event Viewer and Security logs
- Identifying and disabling suspicious accounts

## Achievement

[View Completed Room](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)

**Status:** Completed
