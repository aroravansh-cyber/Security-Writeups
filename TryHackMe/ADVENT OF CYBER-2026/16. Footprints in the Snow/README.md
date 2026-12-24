# Footprints in the Snow — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Linux%20Log%20Analysis-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 16
- **OS:** Linux (Lab Machine)
- **Category:** SSH Brute-Force Attack Analysis
- **Tools:** SSH, Hydra, grep, Linux Authentication Logs

## Enumeration & Investigation

- Started the AttackBox and lab machine.
- Connected to the compromised Linux host using SSH.
- Executed the `id` command to identify the current user's UID.
- Learned how SSH password authentication and SSH key authentication work.
- Explored how SSH brute-force attacks target weak passwords.
- Studied Hydra and its role in automated password testing.
- Identified authentication logs stored in `/var/log/auth.log`.
- Investigated `/var/log/auth.log.1` to analyse suspicious SSH activity.
- Identified repeated failed login attempts from a suspicious IP address.
- Examined targeted usernames and identified the account that existed on the system.
- Located the successful login attempt and determined when the password was first cracked.

## Useful Commands

**Connect to the lab machine:**

```bash
ssh analyst@MACHINE_IP
```

**Display user and group information:**

```bash
id
```

**Read authentication logs:**

```bash
cat /var/log/auth.log
```

**Search for failed login attempts:**

```bash
grep "Failed password" /var/log/auth.log.1
```

**Search for successful login attempts:**

```bash
grep "Accepted password" /var/log/auth.log.1
```

**Search for a particular IP address:**

```bash
grep "192.168.130.54" /var/log/auth.log.1
```

## Answers

### Task 1 – Connecting to the Machine

| Question | Answer |
|---|---|
| Confirm that the lab machine is started and ready. | `Correct Answer` |

### Task 2 – Starting From the Basics

| Question | Answer |
|---|---|
| What UID number do you see after running the `id` command? | `1002` |

### Task 3 – Threat Actor's Side

| Question | Answer |
|---|---|
| Which tool do attackers regularly use for brute-force attacks? | `hydra` |

### Task 4 – Ready to Detect

| Question | Answer |
|---|---|
| Was the server actually under a brute-force attack? | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted by the brute-force attack? | `it-admin, it-backup, it-support` |
| Which of the user accounts actually exists on the system? | `it-support` |
| When was the active user's password first cracked? | `2026-07-28 10:27:29` |

## Key Learning

- SSH protocol and remote authentication
- Password Authentication vs SSH Key Authentication
- Understanding SSH brute-force attacks
- Hydra and automated password testing
- Linux authentication logs
- Analysing `/var/log/auth.log` and `/var/log/auth.log.1`
- Using `grep` for log investigation
- Identifying suspicious IP addresses
- Detecting failed and successful authentication attempts
- Understanding user enumeration through authentication logs

## Achievement

**Room:** Footprints in the Snow  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 16

**Status:** Completed

**SEE CODE IT UP!**
