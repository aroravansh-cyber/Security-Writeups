# Top of the Stairs — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Linux%20Privilege%20Escalation-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 21
- **OS:** Linux (Lab Machine)
- **Category:** Linux Privilege Escalation
- **Tools:** SSH, Linux Terminal, `id`, `sudo`, Linux File Permissions

## Enumeration & Investigation

- Started the AttackBox and lab machine.
- Connected to the target Linux machine using SSH.
- Identified the initial user account and its permissions.
- Learned about the Linux root account and UID 0.
- Explored vertical and horizontal privilege escalation.
- Studied the SUID permission and how it affects program execution.
- Investigated the installed sudo version.
- Identified CVE-2025-32463 as the vulnerability discussed in the challenge.
- Examined the role of the `--chroot` option in the vulnerability.
- Analysed the purpose of the `nsswitch.conf` configuration file.
- Reviewed the supplied lab files to understand the vulnerability's impact.
- Verified the privilege level reached during the lab.

## Useful Commands

**Connect to the lab machine:**

```bash
ssh bandit-hunter@MACHINE_IP
```

**Display current user and group information:**

```bash
id
```

**Display the current username:**

```bash
whoami
```

**Check the installed sudo version:**

```bash
sudo --version
```

**Inspect sudo permissions:**

```bash
sudo -l
```

**View file permissions:**

```bash
ls -l
```

**Check the current user ID:**

```bash
id -u
```

## Answers

### Task 1 – The Final Stand Begins

| Question | Answer |
|---|---|
| Deploy the lab machine and begin the challenge. | `No answer needed` |

### Task 2 – From Foothold to Root

| Question | Answer |
|---|---|
| What is the all-powerful Linux account with UID 0? | `root` |
| Which command was abused by Baron Samedit? | `sudo` |
| SUID runs with the privileges of the file's ___ | `owner` |
| Moving from an ordinary user to an administrator is called ___ privilege escalation. | `vertical` |

### Task 3 – Finding the Weakness

| Question | Answer |
|---|---|
| What sudo version is installed on Techo's machine? | `1.9.15p5` |
| Which sudo option is associated with CVE-2025-32463? | `--chroot` |
| Which configuration file is involved in the vulnerability? | `nsswitch.conf` |
| Which sudo release fixes the vulnerability? | `1.9.17p1` |

### Task 4 – The Climb

| Question | Answer |
|---|---|
| Task completion | `No answer needed` |

## Key Learning

- Linux user and group enumeration
- Root account and UID 0
- Vertical and horizontal privilege escalation
- SUID permissions
- Sudo security and version analysis
- CVE-2025-32463
- Linux name-service configuration
- Privilege escalation vulnerability analysis
- Security patching and system hardening
- Least privilege principle

## Achievement

**Room:** Top of the Stairs  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 21

**Status:** Completed
