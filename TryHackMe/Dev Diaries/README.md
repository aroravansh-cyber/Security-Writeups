# Dev Diaries | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-OSINT-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** TryHackMe  
**Room:** [Dev Diaries](https://tryhackme.com/room/devdiaries)  
**Date:** 30 November 2026

## Overview

Dev Diaries is an OSINT challenge focused on subdomain enumeration, GitHub investigation and Git history analysis.

The objective is to investigate a website and recover information left behind by its developer.

## Tools Used

- Subfinder
- GitHub
- Git
- Google
- Web Archive

## Walkthrough

### 1. Subdomain Enumeration

The investigation started with the primary domain:

```text
marvenly.com
```

I used Subfinder to discover associated subdomains.

```bash
subfinder -d marvenly.com
```

The development environment was identified.

**Answer 1:**
```text
uat-testing.marvenly.com
```

### 2. GitHub Investigation

I investigated the development website and searched for its developer information.

The developer's GitHub profile was discovered.

**Answer 2:**
```text
notvibecoder23
```

### 3. Finding Developer Email

I inspected the developer's GitHub repository and examined its commit history.

```bash
git clone https://github.com/notvibecoder23/marvenly_site
cd marvenly_site
git log
```

The commit metadata revealed the developer's email address.

**Answer 3:**
```text
freelancedevbycoder23@gmail.com
```

### 4. Analyzing Git History

I reviewed the commit messages to understand why the source code was removed.

The commit history revealed a payment dispute.

**Answer 4:**
```text
The project was marked as abandoned due to a payment dispute
```

### 5. Recovering the Hidden Flag

I inspected the earlier commits and their changes.

The hidden flag was recovered from the previous version of the project.

## Answers

**Answer 1:** `uat-testing.marvenly.com`

**Answer 2:** `notvibecoder23`

**Answer 3:** `freelancedevbycoder23@gmail.com`

**Answer 4:** `The project was marked as abandoned due to a payment dispute`

**Answer 5 – Final Flag:**

```text
THM{g1t_h1st0ry_n3v3r_f0rg3ts}
```

## Key Takeaways

- Practiced subdomain enumeration.
- Learned OSINT investigation techniques.
- Explored GitHub repositories and commit history.
- Understood how deleted source code can remain recoverable through Git history.

## Conclusion

Successfully investigated the development environment, identified the developer and recovered the hidden flag through Git history analysis.

**Status:** Completed  
**Flag:** `THM{g1t_h1st0ry_n3v3r_f0rg3ts}`

---

*Educational write-up based on an authorized TryHackMe lab.*
