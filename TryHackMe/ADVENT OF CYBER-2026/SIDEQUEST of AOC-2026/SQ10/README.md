# The Scaling of Mt. Ransummit — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Active%20Directory-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026 — Side Quest
- **Room:** The Scaling of Mt. Ransummit
- **Category:** Network Enumeration & Active Directory
- **Tools:** Nmap, BloodHound, Impacket, Mimikatz/Rubeus

## Enumeration & Investigation

- Enumerated the network to map the web, broker, and gateway hosts.
- Chained access from the external web host through to internal domain-joined machines.
- Escalated through a child domain to the forest root using trust abuse.
- Abused AD CS misconfiguration to gain Domain Admin on the final host.
- Reached the vault to retrieve the final flag.

## Useful Commands

**Enumerate the network:**

```bash
nmap -p- -sV MACHINE_IP
```

**Enumerate AD with BloodHound:**

```bash
bloodhound-python -u USER -p PASS -d DOMAIN -ns DC_IP -c all
```

**Dump NTDS from a domain controller:**

```bash
secretsdump.py DOMAIN/USER:PASS@DC_IP
```

**Request/abuse a certificate (AD CS):**

```bash
certipy find -u USER@DOMAIN -p PASS -dc-ip DC_IP
```

## Flags

| Target | Flag |
|---|---|
| `stream-web` | `THM{th3_str34ms_publ1c_f4c3_7cb4a743}` |
| `stream-broker` | `THM{m1dn1ght_d4ta_bus_br0ker_e5f80679}` |
| `creek-gw` | `THM{d4ta_bus_t1m3r_r00t_246601b9}` |
| `creek-fs` | `THM{rbcd_s4u_creek_fs_e9c100ed}` |
| `DC-CREEK` | `THM{ch1ld_ntds_dump_cr33k_dc_6f7b43e4}` |
| `DC-CYPHER` | `THM{3xtras1ds_1ntr4_f0r3st_eebcfb59}` |
| `SUMMIT-DC` | `THM{adcffs_r0gue_c4_summ1t_ecfa01a7}` |
| `summit-wallet` | `THM{the_summit_is_yours_3c?b591}` |

## Achievement

**Room:** The Scaling of Mt. Ransummit  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026

**Status:** Completed
