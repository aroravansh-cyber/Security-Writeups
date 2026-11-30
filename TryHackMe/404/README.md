# 404 | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-Web%20Security-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** TryHackMe  
**Room:** [404](https://tryhackme.com/room/hh-room404-804573bf)  
**Date:** 30 November 2026

## Overview

Room 404 is a web security challenge from Hacker Holidays 2026. The objective is to discover an exposed Git repository, recover the application source code and find the hidden flag.

## Tools Used

- Nmap
- Gobuster
- Wget
- Git
- Linux Terminal

## Walkthrough

### 1. Accessing the Website

After deploying the target machine, I accessed the web application on port `8080`.

```text
http://TARGET_IP:8080
```

The website displayed the Byte Lotus Hotel interface.

### 2. Directory Enumeration

I performed directory enumeration to discover hidden files and directories.

```bash
gobuster dir -u http://TARGET_IP:8080 -w /usr/share/wordlists/dirb/common.txt -x html,js,txt,git
```

The scan revealed an exposed `.git` directory.

```text
http://TARGET_IP:8080/.git/
```

### 3. Downloading the Git Repository

I downloaded the exposed Git repository using Wget.

```bash
wget --mirror -nH -P repodump http://TARGET_IP:8080/.git/
```

Next, I navigated to the downloaded repository and recovered its working files.

```bash
cd repodump
git checkout .
```

### 4. Finding the Flag

The recovered repository contained several files:

- `README.md`
- `app.js`
- `index.html`

I inspected the README file:

```bash
cat README.md
```

The file contained an internal staging note and the hidden flag.

## Answers

**Question 1: What is the flag?**

```text
THM{byt3_l0tus_n3v3r_f0rg3ts}
```

## Key Takeaways

- Practiced web directory enumeration.
- Identified an exposed Git repository.
- Learned how to recover source code using Git metadata.
- Understood the risks of deploying development files to production.

## Mitigation

- Block public access to `.git` directories.
- Disable directory listing.
- Exclude development files from production deployments.
- Scan deployments for sensitive information before release.

## Conclusion

Successfully discovered an exposed Git repository, recovered the application source code and retrieved the hidden flag from the README file.

**Status:** Completed  
**Flag:** `THM{byt3_l0tus_n3v3r_f0rg3ts}`

---

*Educational write-up based on an authorized TryHackMe lab.*
