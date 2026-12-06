# Advent of Cyber 2026 – Day 5: Open House | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-OSINT-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 05  
**Room:** Open House  
**Category:** OSINT  
**Difficulty:** Easy  
**Status:** Completed

## Overview

Investigated publicly available information about Wareville residents to understand how attackers use Open Source Intelligence (OSINT) to collect information and create convincing, personalised phishing emails.

## Objectives

- Perform website reconnaissance.
- Investigate publicly accessible resources.
- Analyse `robots.txt` directives.
- Examine PDF metadata using ExifTool.
- Correlate online usernames with real identities.

## Tools Used

- Web Browser
- ExifTool
- TryHackMe AttackBox
- Linux Terminal

## Walkthrough

### 1. Website Reconnaissance

- Explored the publicly accessible Wareville website.
- Examined available pages and resources.
- Identified information useful for OSINT investigation.

### 2. Robots.txt Analysis

- Located the website's `robots.txt` file.
- Examined crawler directives.
- Identified paths that were not prominently linked on the website.

**Command:**

```bash
curl https://TARGET-IP/robots.txt
```

**Finding:** `robots.txt`

### 3. PDF Metadata Analysis

Used ExifTool to inspect metadata embedded in publicly available PDF documents.

**Command:**

```bash
exiftool document.pdf
```

- Examined document properties and metadata.
- Identified a username stored in the document.
- Understood how metadata can unintentionally expose information.

**Finding:** `jfrostwood`

### 4. Username Correlation

- Investigated the username discovered during PDF metadata analysis.
- Connected the username with a Gazette staff member.
- Correlated information from different publicly available sources.

**Identified Staff Member:** Jamie Frostwood

## Answers

| Question | Answer |
|---|---|
| Website crawler instructions file | `robots.txt` |
| Username found in PDF metadata | `jfrostwood` |
| Full name of the Gazette staff member | Jamie Frostwood |

## Key Findings

- Public website resources can reveal useful organisational information.
- `robots.txt` may disclose paths that are not prominently linked.
- PDF metadata can expose usernames and document information.
- Username correlation can connect information across different sources.
- Publicly available information can support targeted phishing campaigns.

## Key Learnings

- OSINT does not require directly compromising a system.
- Website reconnaissance is an important information-gathering technique.
- `robots.txt` is not an access-control mechanism.
- Organisations should sanitise document metadata before publishing files.
- Sensitive resources must be protected using proper access controls.
- Limiting unnecessary public information reduces information exposure.

## Conclusion

Day 5 demonstrated how small pieces of publicly available information can be combined to build detailed profiles of individuals and organisations.

The challenge reinforced the importance of responsible information sharing, metadata sanitisation, website security and OSINT awareness.

**Room Status: Completed**
