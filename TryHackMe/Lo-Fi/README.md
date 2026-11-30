# Lo-Fi | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-Web%20Security-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** TryHackMe  
**Room:** [Lo-Fi](https://tryhackme.com/room/lofi)  
**Date:** 30 November 2026

## Overview

Lo-Fi is a beginner-friendly web security room focused on Local File Inclusion (LFI) and Path Traversal.

The objective is to identify a vulnerable URL parameter and retrieve a flag stored in the root directory of the target filesystem.

## Tools Used

- Browser
- cURL
- TryHackMe AttackBox

## Walkthrough

### 1. Exploring the Website

After deploying the target machine, I accessed the web application using its assigned IP address.

```text
http://TARGET_IP
```

While exploring the website, I noticed that different pages were loaded using a URL parameter named `page`.

Example:

```text
http://TARGET_IP/?page=relax.php
```

### 2. Identifying LFI

The `page` parameter appeared to accept filenames from user input.

I tested whether the application could access files outside its intended directory by using directory traversal.

```bash
curl "http://TARGET_IP/?page=../../../../../../etc/passwd"
```

The application returned the contents of `/etc/passwd`, confirming the Local File Inclusion vulnerability.

### 3. Retrieving the Flag

The room description indicated that the flag was located in the root directory.

I used the same vulnerability to request the flag file.

```bash
curl "http://TARGET_IP/?page=../../../../../../flag.txt"
```

The application returned the flag successfully.

## Answers

**Question 1: Climb the filesystem to find the flag!**

```text
flag{e4478e0eab69bd642b8238765dcb7d18}
```

**Flag Location:**

```text
/flag.txt
```

## Key Takeaways

- Understood Local File Inclusion (LFI).
- Identified a vulnerable URL parameter.
- Practiced directory traversal.
- Learned how improper file path validation can expose sensitive files.

## Mitigation

- Validate user-supplied file paths.
- Use allowlists for permitted pages.
- Restrict file access to the application directory.
- Never directly trust user-controlled file paths.

## Conclusion

Successfully identified an LFI vulnerability in the `page` parameter and retrieved the flag from the target filesystem.

**Status:** Completed  
**Flag:** `flag{e4478e0eab69bd642b8238765dcb7d18}`

---

*Educational write-up based on an authorized TryHackMe lab.*
