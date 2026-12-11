# Crocodile | Hack The Box Write-up

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-green) ![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Platform:** Hack The Box  
**Machine:** [Crocodile](https://www.hackthebox.com/machines/crocodile)  
**Difficulty:** Very Easy  
**OS:** Linux  
**Completed:** 11 December 2026

## Overview

Crocodile focuses on FTP enumeration, anonymous authentication, credential discovery, and web directory brute-forcing.

The machine demonstrates how misconfigured FTP access and exposed credentials can lead to the discovery of sensitive web application endpoints.

## Tools Used

- Nmap
- FTP
- Gobuster
- Web Browser

## Walkthrough

### 1. Nmap Enumeration

Started with an Nmap scan to identify open ports, running services, and their versions.

```bash
nmap -sC -sV <TARGET_IP>
```

**Findings:**

| Port | Service | Version |
|---|---|---|
| 21 | FTP | vsftpd 3.0.3 |
| 80 | HTTP | Apache httpd 2.4.41 |

Nmap also revealed that anonymous FTP authentication was enabled.

**Task Answers:**

- Task 1: `-sC`
- Task 2: `vsftpd 3.0.3`
- Task 3: `230`

### 2. FTP Enumeration

Connected to the FTP service:

```bash
ftp <TARGET_IP>
```

Used anonymous authentication:

```text
Username: anonymous
```

After successful authentication, listed the available files:

```bash
ls
```

Two files were discovered and downloaded:

```bash
get allowed.userlist
get allowed.userlist.passwd
```

Examined their contents:

```bash
cat allowed.userlist
cat allowed.userlist.passwd
```

The files contained usernames and corresponding password information. The username list included `admin`.

This demonstrated how anonymous FTP access can expose sensitive information.

**Task Answers:**

- Task 4: `anonymous`
- Task 5: `get`
- Task 6: `admin`

### 3. Web Enumeration

The Nmap scan identified an Apache web server running on port 80.

**Apache Version:**

```text
Apache httpd 2.4.41
```

To discover hidden directories and files, used Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ -w <WORDLIST> -x php
```

Here, `-x php` instructs Gobuster to check for files with the `.php` extension.

**Finding:**

```text
/login.php
```

The discovered endpoint provided a web authentication interface.

**Task Answers:**

- Task 7: `Apache httpd 2.4.41`
- Task 8: `-x`
- Task 9: `login.php`

### 4. Root Flag

Successfully obtained the root flag:

```text
c7110277ac44d78b6a9fff2232434d16
```

## Task Answers

| Task | Answer |
|---|---|
| 1 | `-sC` |
| 2 | `vsftpd 3.0.3` |
| 3 | `230` |
| 4 | `anonymous` |
| 5 | `get` |
| 6 | `admin` |
| 7 | `Apache httpd 2.4.41` |
| 8 | `-x` |
| 9 | `login.php` |
| Root Flag | `c7110277ac44d78b6a9fff2232434d16` |

## Key Takeaways

- Nmap service and script enumeration.
- FTP anonymous authentication.
- FTP file downloading and credential discovery.
- Gobuster directory and PHP extension enumeration.
- Identifying exposed authentication endpoints.
- Understanding the security risks of misconfigured FTP services.

## Completion Summary

| Category | Result |
|---|---|
| Machine | Crocodile |
| Platform | Hack The Box |
| Difficulty | Very Easy |
| Tasks | 9/9 Completed |
| Status | Successfully Pwned |
| Root Flag | Captured |

**Conclusion:** Crocodile demonstrates the importance of securing FTP services, restricting anonymous access, and protecting sensitive credentials from unauthorized exposure.
