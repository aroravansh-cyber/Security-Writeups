# Behind Every Door | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red) ![Category](https://img.shields.io/badge/Category-Web%20Enumeration-blue) ![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Completed:** 09 December 2026  
**Event:** Advent of Cyber 2026  
**Room:** [Behind Every Door](https://tryhackme.com/room/behindeverydoor)

## Overview

This room explores directory brute-forcing using Gobuster to discover hidden website resources, locate administrative panels, and identify exposed configuration files.

## 1. Directory Brute-Forcing

Gobuster performs directory enumeration using wordlists to discover hidden website paths.

**Tool:** Gobuster

```bash
gobuster dir -u http://<TARGET> -w <WORDLIST>
```

## 2. Discovering the Admin Panel

Directory enumeration revealed a hidden administrative directory.

**Discovered Path:**
```text
/admin
```

## 3. Finding Exposed Credentials

The exposed `config.env` file contained administrative credentials.

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `Gazette2026!` |

## 4. Accessing the Admin Dashboard

Used the discovered credentials to access the administrative login page and retrieve the flag.

**Flag:**
```text
THM{WEBSITE_HACKED001}
```

## Key Learnings

- Directory brute-forcing with Gobuster.
- Discovering hidden website resources.
- Identifying exposed configuration files.
- Understanding credential exposure risks.
- Securing administrative endpoints.

## Security Recommendations

- Restrict access to administrative directories.
- Never expose configuration files publicly.
- Store credentials securely.
- Implement proper access controls.
- Regularly audit web server configurations.

## Conclusion

This room demonstrated how directory enumeration can uncover hidden website resources and how exposed configuration files can compromise administrative access.

**Status:** Completed

**TryHackMe Profile:** [aroravansh.cyber](https://tryhackme.com/p/aroravansh.cyber)