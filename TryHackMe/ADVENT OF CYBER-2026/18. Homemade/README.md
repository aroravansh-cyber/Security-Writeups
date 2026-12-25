# Homemade — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Windows%20Log%20Analysis-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 18
- **OS:** Windows (Lab Machine)
- **Category:** Windows Log Analysis & Living Off the Land
- **Tools:** Sysmon, PowerShell, Event Viewer, Windows LOLBins

## Enumeration & Investigation

- Started the AttackBox and lab machine.
- Explored Windows system logs and Sysmon event data.
- Investigated suspicious PowerShell activity.
- Examined process creation events to identify parent-child process relationships.
- Learned about Living Off the Land Binaries (LOLBins) and their abuse by threat actors.
- Analysed PowerShell commands used for downloading and executing scripts.
- Investigated the use of Certutil for downloading files.
- Examined suspicious scheduled task activity.
- Identified persistence mechanisms through Windows scheduled tasks.
- Studied how legitimate Windows utilities can be abused for malicious purposes.

## Useful Commands

**Search for Sysmon activity:**

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational"
```

**Filter Sysmon process creation events:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Sysmon/Operational"
    Id = 1
}
```

**Search for scheduled tasks:**

```powershell
schtasks /query /fo LIST /v
```

**Check process information:**

```powershell
Get-Process
```

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Deploy the lab machine. | `No answer needed` |

### Task 2 – Living Off the Land

| Question | Answer |
|---|---|
| What is the project that documents Windows LOLBins? | `LOLBAS` |

### Task 3 – PowerShell Investigation

| Question | Answer |
|---|---|
| What is the parent process of PowerShell? | `explorer.exe` |
| What URL was used to download the script? | `http://179.197.236.7/update.ps1` |
| Which command was used to execute the downloaded script in memory? | `IEX` |

### Task 4 – Certutil Investigation

| Question | Answer |
|---|---|
| Which Certutil flags were used to download the file? | `-urlcache -split -f` |
| What was the destination path of the downloaded file? | `C:\Windows\stage2.exe` |

### Task 5 – Persistence Investigation

| Question | Answer |
|---|---|
| Which Windows utility was used to create the scheduled task? | `schtasks.exe` |
| Under which account was the task configured to run? | `SYSTEM` |

## Key Learning

- Windows Sysmon event analysis
- Living Off the Land (LOTL) techniques
- Windows LOLBins and LOLBAS
- PowerShell process investigation
- Parent-child process relationships
- PowerShell download and execution techniques
- Certutil abuse
- Windows scheduled task persistence
- Identifying suspicious process activity
- Windows endpoint threat detection

## Achievement

**Room:** Homemade  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 18

**Status:** Completed
