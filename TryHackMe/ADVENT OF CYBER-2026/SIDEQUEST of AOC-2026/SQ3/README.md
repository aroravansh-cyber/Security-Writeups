# Doctor's Orders | CTF Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-OSINT%20%7C%20DICOM%20%7C%20Privilege%20Escalation-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))
**Completed:** 13 December 2026
**Challenge:** Doctor's Orders
**Event:** Advent of Cyber 2026
**Side Quest:** 3

---

## Overview

Doctor's Orders is the third side quest in TryHackMe's Advent of Cyber 2026.

The challenge focuses on investigating suspicious activity at Cypher Creek Medical Centre. It combines OSINT, password security, DICOM protocol analysis, command injection, and Linux privilege escalation.

## Tools Used

- Nmap
- Linux
- CeWL
- Hydra
- DCMTK
- Python 3
- DICOM utilities

## Walkthrough

### 1. Initial Reconnaissance

Started by scanning the target machine to identify open ports and running services.

```bash
nmap -sC -sV -p- <TARGET_IP>
```

The scan identified SSH, a web portal, and a DICOM service.

### 2. OSINT Investigation

Visited the CypherCreek web portal and investigated the available public information.

Identified a suspicious user:

```text
RidgeRunner_84
```

Reviewed the user's public activity and collected information that could help identify weak password patterns.

### 3. Wordlist Generation

Used CeWL to generate a custom wordlist from publicly available information.

```bash
cewl -d 2 -m 3 --lowercase -w words.txt http://<TARGET_IP>:8080/towncryer/
```

The generated wordlist was used during the authorised challenge investigation.

### 4. DICOM Information Discovery

Investigated the private messages between the suspicious user and Dr Will Wellby.

The conversation contained information about the medical imaging system and its DICOM configuration.

Identified the Called AE Title:

```text
CCPACS7QK2XM4RT9
```

### 5. DICOM Service Investigation

Investigated the DICOM service and its configuration.

The service supported DICOM association and storage operations.

Further analysis revealed insecure handling of incoming DICOM metadata.

### 6. Initial Access

Identified unsafe processing of the InstitutionName field in incoming DICOM metadata.

The vulnerability allowed command execution through improperly handled input, resulting in initial access to the target system.

### 7. Privilege Escalation

After obtaining initial access, investigated scheduled tasks and backup configurations.

Found an insecure backup process involving wildcard handling in a tar command.

The misconfiguration created a privilege escalation vulnerability, ultimately allowing access to the root account.

### 8. Flag Retrieval

Successfully retrieved both flags.

**User Flag:**

```text
THM{th1s_institut1on_run5_sh3lls}
```

**Root Flag:**

```text
THM{d4shing_thr0ugh_th3_sh3ll}
```

## Key Takeaways

- OSINT can expose information useful for identifying weak credentials.
- Password reuse creates serious security risks.
- DICOM configuration requires proper security controls.
- Untrusted metadata should never be passed directly to shell commands.
- Wildcard expansion can introduce security vulnerabilities.
- Scheduled tasks and backup scripts require secure permissions.

## Conclusion

Successfully completed Doctor's Orders Side Quest 3.
The challenge demonstrated how OSINT, weak password practices, insecure DICOM metadata handling, and unsafe backup configurations can be combined to compromise a system.
It provided practical exposure to reconnaissance, information gathering, DICOM analysis, command injection, and Linux privilege escalation.
