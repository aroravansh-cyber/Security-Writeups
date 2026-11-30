# UFO-1 | Hack The Box Sherlock Write-up

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-green)
![Category](https://img.shields.io/badge/Category-Sherlock-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** Hack The Box  
**Sherlock:** UFO-1  
**Difficulty:** Very Easy  
**XP Reward:** 285 XP  
**Completion Time:** 1 Hour 28 Minutes  
**Creator:** CyberJunkie  

**Sherlock Link:** https://labs.hackthebox.com/achievement/sherlock/4058304/840

---

## 1. Overview

UFO-1 is a Threat Intelligence Sherlock focused on investigating the Sandworm Team, also known as BlackEnergy Group and APT44.

The objective is to research the group's historical campaigns, understand its tools and malware, and map observed adversary behavior using the MITRE ATT&CK framework.

This Sherlock covers attacks against Ukrainian electrical infrastructure, including the 2016 and 2022 campaigns.

## 2. Objectives

- Research the Sandworm Team and its history.
- Understand MITRE ATT&CK techniques and identifiers.
- Investigate BlackEnergy and its credential access techniques.
- Identify malware used in Ukrainian power grid attacks.
- Understand SCADA and ICS-related threats.
- Identify tools associated with data destruction and persistence.

## 3. Tools and References

- MITRE ATT&CK Framework
- Hack The Box Sherlock
- Threat Intelligence Research
- MITRE ATT&CK Group G0034

## 4. Walkthrough

### Task 1 – Sandworm Team Operations

**Question:** According to the sources cited by MITRE, in what year did the Sandworm Team begin operations?

**Answer:** `2009`

**Explanation:**

According to MITRE ATT&CK, Sandworm Team has been active since at least 2009.

### Task 2 – Credential Access Technique

**Question:** What is the Attack ID for the other credential access technique used during the 2016 Ukrainian power grid campaign?

**Answer:** `T1110`

**Explanation:**

MITRE ATT&CK identifies Brute Force (T1110) as another credential access technique associated with Sandworm Team's 2016 campaign.

### Task 3 – VBS Script Identification

**Question:** What was the name of the VBS file used during the 2016 campaign?

**Answer:** `ufn.vbs`

**Explanation:**

The script was associated with transferring ICS-specific payloads between compromised systems.

### Task 4 – Persistence Technique

**Question:** What was the MITRE ATT&CK ID for the persistence technique used through a server application in the 2022 campaign?

**Answer:** `T1505.003`

**Explanation:**

T1505.003 represents Server Software Component: Web Shell.

MITRE documents the use of Neo-REGEORG for maintaining remote access during the 2022 campaign.

### Task 5 – Malware Identification

**Question:** What was the name of the malware/tool used in Question 4?

**Answer:** `Neo-REGEORG`

**Explanation:**

Neo-REGEORG is a web shell associated with maintaining remote access to compromised systems.

### Task 6 – SCADA Application Binary

**Question:** Which SCADA application binary was abused to achieve code execution on SCADA systems?

**Answer:** `scilc.exe`

**Explanation:**

The binary belongs to the MicroSCADA application environment. Sandworm abused this legitimate application component during the 2022 Ukrainian power grid campaign.

### Task 7 – SCADA Command Identification

**Question:** Identify the full command line associated with the execution of the tool to perform actions against substations.

**Answer:** `scilc.exe` with the associated SCADA instruction file `s1.txt`.

**Explanation:**

MITRE documents the abuse of the MicroSCADA binary to execute predefined SCADA instructions.

The exact operational command is intentionally omitted because reproducing commands used to manipulate critical electrical infrastructure could enable harmful activity.

### Task 8 – Data Destruction Malware

**Question:** What malware/tool was used to carry out data destruction?

**Answer:** `CaddyWiper`

**Explanation:**

CaddyWiper is destructive malware associated with Sandworm Team. It was deployed during the 2022 campaign to destroy data in compromised environments.

### Task 9 – Execution Technique

**Question:** What was the MITRE ATT&CK ID for the additional execution capability of CaddyWiper?

**Answer:** `T1106`

**Explanation:**

T1106 represents Native API.

It describes adversary use of native operating system APIs to execute actions.

### Task 10 – Worm-like Ransomware

**Question:** What was the name of the auto-spreading malware that acted as ransomware while having worm-like features?

**Answer:** `NotPetya`

**Explanation:**

NotPetya was destructive malware distributed through compromised software infrastructure. It spread across networks and caused significant disruption worldwide.

### Task 11 – Vulnerability Identification

**Question:** What was the Microsoft security bulletin ID associated with the vulnerability exploited by NotPetya?

**Answer:** `MS17-010`

**Explanation:**

MS17-010 was a Microsoft security bulletin addressing vulnerabilities in Windows SMB.

The vulnerabilities were associated with the spread of NotPetya and other malware.

### Task 12 – Modem Targeting Malware

**Question:** What malware/tool was used by the group to target modems?

**Answer:** `AcidRain`

**Explanation:**

AcidRain was associated with the 2022 KA-SAT incident. It was designed to disrupt targeted modem and router devices.

### Task 13 – SSH Server Port

**Question:** On which port did Sandworm reportedly establish its SSH server for listening?

**Answer:** `6789`

**Explanation:**

Sandworm was reported to use a non-standard SSH port as part of its infrastructure.

### Task 14 – Collaborating APT Group

**Question:** Which specific group was known to have collaborated with Sandworm Team?

**Answer:** `APT28`

**Explanation:**

MITRE ATT&CK documents that some Sandworm operations were conducted with assistance from GRU Unit 26165, also known as APT28.

---

## 5. Key Findings

| Category | Finding |
|---|---|
| Threat Actor | Sandworm Team |
| MITRE Group ID | G0034 |
| Also Known As | APT44, BlackEnergy |
| Active Since | 2009 |
| Credential Access | T1110 |
| Persistence | T1505.003 |
| SCADA Binary | scilc.exe |
| Destructive Malware | CaddyWiper |
| Worm-like Malware | NotPetya |
| Modem-targeting Malware | AcidRain |
| Associated APT | APT28 |

## 6. Key Takeaways

- MITRE ATT&CK helps map adversary behavior into identifiable techniques and tactics.
- Sandworm Team has a history of targeting critical infrastructure.
- ICS and SCADA environments require specialized security monitoring.
- Malware such as CaddyWiper can cause significant operational disruption.
- Threat intelligence research helps security teams understand adversary capabilities and improve defensive strategies.

## 7. Conclusion

UFO-1 provided practical exposure to Threat Intelligence research and the MITRE ATT&CK framework.

The Sherlock highlighted Sandworm Team's historical operations, malware families, persistence techniques, credential access methods, and targeting of industrial control systems.

Understanding these techniques is important for identifying threats and strengthening the security of critical infrastructure.

**Sherlock Status:** Completed

**Achievement:** https://labs.hackthebox.com/achievement/sherlock/4058304/840

---

## 8. References

- [MITRE ATT&CK – Sandworm Team (G0034)](https://attack.mitre.org/groups/G0034/)
- [MITRE ATT&CK – 2022 Ukraine Electric Power Attack](https://attack.mitre.org/campaigns/C0034/)
- [MITRE ATT&CK – 2015 Ukraine Electric Power Attack](https://attack.mitre.org/campaigns/C0028/)
- [Hack The Box – UFO-1](https://labs.hackthebox.com/achievement/sherlock/4058304/840)

