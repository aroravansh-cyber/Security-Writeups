# Advent of Cyber 2026 – Day 4: Whoami? | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Completed:** 05 December 2026  
**Room:** Whoami? – Advent of Cyber 2026 Day 4  
**Category:** Linux Fundamentals

## 1. Overview

Explored an unfamiliar Linux machine to identify the current user, hostname, system resources, running services, and investigate a Bash script containing a hidden secret.

## 2. Basic Linux Enumeration

**Commands Used:**

```bash
pwd
ls -la
whoami
hostname
uptime -p
```

**Findings:**

| Information | Result |
|---|---|
| Current User | `mcskidy` |
| Hostname | `ECTO1-WEB` |
| Uptime | 397 days, 16 hours, 51 minutes |

## 3. System Information

**Commands Used:**

```bash
lsb_release -a
free -h
df -h
```

**Findings:**
- OS: Ubuntu 24.04.4 LTS
- Inspected RAM and disk utilization.
- Root filesystem usage: 88%.

## 4. Service Enumeration

**Commands Used:**

```bash
systemctl status
systemctl status apache2
```

**Findings:**
- System state: Degraded
- Apache2: Active and running.

## 5. Directory Exploration

**Commands Used:**

```bash
cd /var/www/
ls -la
cd /var/www/ecto1
ls -la
```

**Files Discovered:**
- `call-ecto1.sh`
- `index.html`
- `quotes.txt`

## 6. Bash Script Investigation

**Commands Used:**

```bash
cat call-ecto1.sh
less call-ecto1.sh
```

Inspected the Bash script to understand its functionality and locate the hidden secret.

## 7. Captured Flag

**Flag:**

```text
THM{m3rry_chr1stm4s_mcsk1dy}
```

## 8. Key Learning Outcomes

- Linux command-line fundamentals
- User and hostname identification
- System resource monitoring
- Linux service enumeration
- Directory navigation
- Bash script investigation
- Command-line utilities

## 9. Conclusion

Successfully completed Day 4 of Advent of Cyber 2026. Practiced Linux enumeration, inspected system services, explored directories, and discovered a hidden secret inside a Bash script.

**TryHackMe Profile:** [aroravansh.cyber](https://tryhackme.com/p/aroravansh.cyber)

**Hands-on learning, practical enumeration, and continuous improvement.**
