# Handbook for the Recently Compromised | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-DFIR-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** TryHackMe  
**Room:** [Handbook for the Recently Compromised](https://tryhackme.com/room/handbookfortherecentlycompromised)  
**Date:** 30 November 2026

## Overview

This room focuses on Windows event log analysis and incident response. The objective is to investigate suspicious activity, reconstruct the attack timeline and identify the techniques used by the intruder.

## Tools Used

- evtx_dump
- PowerShell logs
- Sysmon
- MITRE ATT&CK

## Walkthrough

### 1. Analyzing Event Logs

Started by navigating to the provided artifacts directory and examining the Windows event logs.

```bash
cd ~/Desktop/artifacts
```

Converted the event logs into searchable JSON files:

```bash
./tools/evtx_dump -o jsonl Microsoft-Windows-Sysmon%4Operational.evtx > sysmon.json
./tools/evtx_dump -o jsonl PowerShell-Operational.evtx > powershell.json
```

### 2. Identifying the Download Utility

Searched the Sysmon logs for suspicious command lines containing wildcard characters.

```bash
grep '\*' sysmon.json
```

The investigation revealed the use of a trusted Windows utility.

**Answer 1:**
```text
certutil.exe
```

### 3. Finding the Download URL

Examined the command-line arguments to identify the second-stage script download.

**Answer 2:**
```text
http://pipeline-cdn.thm:8088/pipeline-sync.ps1
```

### 4. Identifying MITRE ATT&CK Techniques

Analyzed the process execution events and identified the abuse of `mshta.exe`.

**Answer 3 – Initial Attachment Execution:**
```text
T1218.005
```

Further investigation revealed a scheduled task configured for persistence.

**Answer 4 – Persistence Mechanism:**
```text
T1053.005
```

### 5. Recovering the Flag

Inspected PowerShell Script Block Logging (Event ID 4104) to investigate the executed script.

```bash
grep -i "ScriptBlockText" powershell.json
```

The investigation revealed an encoded Base64 value. Decoding the recovered content exposed the flag.

## Answers

| Question | Answer |
|---|---|
| Download utility | `certutil.exe` |
| Download URL | `http://pipeline-cdn.thm:8088/pipeline-sync.ps1` |
| Initial execution technique | `T1218.005` |
| Persistence technique | `T1053.005` |

**Final Flag:**

```text
THM{tH3_Gh0st_w1tH_Th3_M05T}
```

## Key Takeaways

- Practiced Windows event log analysis.
- Investigated suspicious process execution.
- Learned about PowerShell Script Block Logging.
- Mapped attacker activity to MITRE ATT&CK.
- Understood scheduled task persistence.

## Conclusion

Successfully analyzed Windows event logs, reconstructed suspicious activity and identified the techniques used during the compromise.

**Status:** Completed  
**Flag:** `THM{tH3_Gh0st_w1tH_Th3_M05T}`

---

*Educational write-up based on an authorized TryHackMe lab.*
