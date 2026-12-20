# CincoDeTiburon — HTB Sherlock Writeup

![Platform](https://img.shields.io/badge/Platform-Hack%20The%20Box-9FEF00?logo=hackthebox&logoColor=black)
![Category](https://img.shields.io/badge/Category-DFIR-blue)
![OS](https://img.shields.io/badge/OS-Windows-blue?logo=windows)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Sherlock Information

| Field | Details |
|---|---|
| Sherlock | CincoDeTiburon |
| Platform | Hack The Box |
| Type | Sherlock (Blue Team / DFIR) |
| Category | Network and Endpoint Forensics |
| Victim OS | Windows 10 |
| Evidence | Single PCAPNG capture (~84 MB, ~78,000 packets, ~350 s) |
| Techniques | Malware delivery, C2, process migration, XOR exfiltration |
| Status | Pwned |

## Achievement

[View Hack The Box Achievement](ADD_YOUR_ACHIEVEMENT_LINK_HERE)

## 1. Introduction

CincoDeTiburon is a forensic investigation built around one packet capture. A user downloads a "game cheat" that turns out to be a trojan. The attacker then gains remote access, moves into a legitimate process, and steals a private document.

The investigation combined traffic analysis, stream reconstruction, process-event metadata embedded in the capture, and decryption of exfiltrated data.

The primary objectives were:

- Identify where the malicious file was downloaded from.
- Identify the malicious process, its PID, parent and start time.
- Identify the command-and-control connection.
- Detect process migration.
- Identify the exfiltrated file, destination and encryption method.
- Recover the contents of the stolen document.

## 2. Evidence Handling

The archive was password protected. After extraction it contained a single file, `CincoDeTiburon.pcapng`.

```bash
unzip -P <password> CincoDeTiburon.zip
```

The tools used were Python with `dpkt` and `scapy`, plus manual stream reassembly. `tshark` was not available in my environment, so I parsed the pcapng structure directly.

## 3. Capture Overview

A protocol and conversation summary showed:

| Observation | Detail |
|---|---|
| Victim host | `10.0.0.34` |
| IPv6 traffic | ~73,000 packets (background noise) |
| IPv4 TCP | ~3,400 packets |
| Notable ports | 1234 (HTTP), 9876 (TLS), 4321 (HTTP) |
| Internal peer | `10.0.0.6` |
| External host | `209.94.62.96` |

Most of the capture was ordinary browser, DNS, mDNS and SSDP traffic. Three non-standard ports stood out and became the focus of the investigation.

## 4. Malware Delivery

Reassembling the TCP stream on port 1234 showed a plaintext HTTP request:

```text
GET /download/RobRunAimBot.exe HTTP/1.1
Host: www.w3ch43t3rz.com:1234
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Firefox
```

The server replied with a 7,680-byte Windows executable (`MZ` header, PE file) served as an attachment by a Python Werkzeug server.

Findings:

- The download came from a look-alike "cheat" site, using leetspeak in the domain name.
- The file was `RobRunAimBot.exe`, saved to the user's Downloads folder.
- The browser used was Firefox, which becomes important for the parent process.

## 5. Process Evidence Embedded in the PCAPNG

The capture contained 15 custom pcapng blocks (type `0x0BAD`). These are process-event records with the following fields:

- Process name, path and command line
- PID and parent PID
- User account
- Start time (Unix epoch in nanoseconds)

In addition, every packet carried a custom option holding the PID of the process that sent or received it. This made it possible to attribute each network flow to a specific process.

### Malicious process

| Field | Observation |
|---|---|
| Name | `RobRunAimBot.exe` |
| Path | `C:\Users\Blue\Downloads\RobRunAimBot.exe` |
| User | `DESKTOP-795CAQN\Blue` |
| Parent | `firefox.exe` |
| Start time | 2026-12-07 02:02:40 UTC |

The parent being the browser fits a file that was downloaded and then launched directly from the browser.

## 6. Command and Control

Flows to `10.0.0.6` on TCP 9876 were tagged with the malware's PID from 02:02:52 onward. The stream was TLS with a self-signed certificate and a downgrade marker in the server hello, which is typical of a custom C2 channel.

Because the TLS session keys were not in the capture, the payload could not be decrypted. Attribution was done through the PID metadata and timing instead.

## 7. Process Migration

Tracking the same 10.0.0.6:9876 connection over time showed a change in the owning process:

| Time (UTC) | Owning process |
|---|---|
| 02:02:52 to 02:06:19 | `RobRunAimBot.exe` |
| 02:06:19 onward | `explorer.exe` |

The C2 session continued uninterrupted but moved into a trusted system process. This is a classic migration technique used to blend in with legitimate activity and to survive the original payload being closed or removed.

## 8. Data Exfiltration

A separate flow to `209.94.62.96` on port 4321 was a plaintext HTTP `POST /stash` with an 851-byte binary body. The sender was a `powershell.exe` process.

The PowerShell process-event record exposed the full command line. In summary, it:

1. Read a document from the victim's Desktop.
2. XOR-encrypted it byte by byte with a repeating 16-character ASCII key.
3. Uploaded the result with `Net.WebClient.UploadData`.

I confirmed this independently from the traffic. An index-of-coincidence analysis on the POST body pointed to a repeating-XOR key length of 16, which matched the key in the command line.

| Detail | Observation |
|---|---|
| Destination | `209.94.62.96:4321` |
| Method | `POST /stash` |
| Source file | `SECRET.txt` on the user's Desktop |
| Encryption | Repeating-key XOR, 16-byte key |

## 9. Decrypting the Stolen Document

Applying the recovered key to the POST body produced clean plaintext. The document was a personal journal entry that included a password written in plain text.

*The key and the recovered secret are intentionally omitted from this writeup in line with Hack The Box's guidance on not publishing solutions.*

## 10. Attack Timeline

| Time (UTC) | Event |
|---|---|
| 02:02:37 | User browses the fake cheat site and requests the executable |
| 02:02:40 | `RobRunAimBot.exe` is executed (parent: Firefox) |
| 02:02:52 | Malware connects to the C2 service on port 9876 |
| 02:06:19 | Session migrates into `explorer.exe` |
| 02:07:15 | PowerShell reads, encrypts and uploads the Desktop document |
| 02:07:16 | Exfiltration completes (`HTTP 200 OK`) |

## 11. Indicators of Compromise

| Type | Indicator |
|---|---|
| Domain | `www.w3ch43t3rz.com` |
| Filename | `RobRunAimBot.exe` |
| External IP | `209.94.62.96` (ports 1234, 4321) |
| Internal C2 peer | `10.0.0.6:9876` |
| URL path | `/download/RobRunAimBot.exe`, `/stash` |
| Behaviour | PowerShell `UploadData` to an unknown IP, XOR loop over a file |

## 12. MITRE ATT&CK Mapping

| Tactic | Technique |
|---|---|
| Initial Access / Execution | T1204.002 — User Execution: Malicious File |
| Command and Control | T1573 — Encrypted Channel |
| Defense Evasion | T1055 — Process Injection (migration) |
| Execution | T1059.001 — PowerShell |
| Collection | T1005 — Data from Local System |
| Defense Evasion | T1027 — Obfuscated Files or Information (XOR) |
| Exfiltration | T1041 — Exfiltration Over C2 Channel / Web Service |

## 13. Security Recommendations

1. Block execution of unsigned binaries from user Downloads folders (application control).
2. Train users on the risks of cracked software and game cheats.
3. Restrict and monitor PowerShell, including Script Block Logging.
4. Alert on outbound connections to uncommon ports and unknown external hosts.
5. Use EDR rules that detect process injection and migration into `explorer.exe`.
6. Never store passwords in plain-text files.
7. Inspect and filter egress HTTP POST traffic, especially to raw IP addresses.

## 14. Key Takeaways

1. A single capture can reconstruct a full attack when network flows are correlated with process metadata.
2. Per-packet PID attribution turns anonymous traffic into process-level evidence.
3. Process migration shows up as a connection changing owner mid-session.
4. Repeating-key XOR is weak and can be analysed with key-length estimation.
5. Command lines are some of the most valuable artifacts in an investigation.
6. Cracked "free" game tools remain a common malware delivery route.

## 15. Conclusion

CincoDeTiburon gave practical experience in end-to-end DFIR from a single artifact. By reassembling streams, reading embedded process records, and correlating them with packet-level PIDs, I reconstructed the download, execution, command-and-control, migration and exfiltration stages, and recovered what the attacker stole.
 
**Sherlock completed successfully — HTB: CincoDeTiburon.**
CincoDeTiburon gave practical experience in end-to-end DFIR from a single artifact. By reassembling streams, reading embedded process records, and correlating them with packet-level PIDs, I reconstructed the download, execution, command-and-control, migration and exfiltration stages, and recovered what the attacker stole.

**Sherlock completed successfully — HTB: CincoDeTiburon.**
