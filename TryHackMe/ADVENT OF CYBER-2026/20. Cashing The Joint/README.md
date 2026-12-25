# Casing the Joint — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Network%20Reconnaissance-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 20
- **OS:** Linux (Lab Machine)
- **Category:** Network Reconnaissance, TCP/UDP Scanning & Service Detection
- **Tools:** Nmap, Netcat (`nc`), Browser, Terminal

## Enumeration & Investigation

- Started the AttackBox and lab machine.
- Performed an initial TCP port scan to identify exposed services.
- Identified commonly exposed services, including SSH and HTTP.
- Conducted a full TCP port assessment to identify additional port states.
- Investigated a filtered TCP service and analysed its firewall restrictions.
- Identified the GridManager application running on the web service.
- Examined the application banner to identify the Techo-Relay service.
- Inspected the web dashboard source code for additional network clues.
- Investigated a UDP beacon identified during the assessment.
- Analysed the port-knocking mechanism within the authorised lab.
- Verified the gated service after the lab's access condition was satisfied.
- Retrieved the final proof-of-access flag.

## Useful Commands

**Identify common TCP services:**

```bash
nmap MACHINE_IP
```

**Perform a full TCP port scan in the authorised lab:**

```bash
nmap -p- MACHINE_IP
```

**Identify service versions:**

```bash
nmap -sV MACHINE_IP
```

**Connect to a service banner:**

```bash
nc MACHINE_IP PORT
```

**Inspect HTTP response headers:**

```bash
curl -I http://MACHINE_IP
```

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Deploy the lab machine. | `No answer needed` |

### Task 2 – A Knock Before Christmas

| Question | Answer |
|---|---|
| How many TCP ports were open in the initial Nmap scan? | `4` |
| What version string does the service on port 8080 report? | `1.6.1` |
| What flag does the Techo-Relay service on port 3000 reveal? | `THM{b4nd1t_c0mms_l3ak3d}` |
| What is the port-knock sequence broadcast by the Techo-Relay? | `Verify in the authorised lab` |
| Which TCP port opens after a successful knock? | `1225` |
| What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |

## Flag

```
THM{f0und_th3_w4y_1n}
```

## Key Learning

- Network reconnaissance
- TCP port scanning
- Nmap service and version detection
- Understanding open, closed, and filtered ports
- UDP service discovery
- Banner grabbing using Netcat
- HTTP source-code inspection
- Firewall filtering and network access control
- Port-knocking concepts
- Identifying hidden network services
- Evidence-based network enumeration

## Achievement

**Room:** Casing the Joint  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 20

**Status:** Completed
