# SQ1: The Unwinnable Game | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)
![Category](https://img.shields.io/badge/Category-Boot2Root-blue?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Completed:** 04 December 2026  
**Room:** [SQ1: The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)

---

## 1. Overview

SQ1: The Unwinnable Game is a TryHackMe Side Quest focused on web application security and Linux privilege escalation.

The challenge involves investigating a game portal, identifying security weaknesses, gaining an initial foothold, and examining the underlying Linux system.

**Tools Used:**
- Nmap
- Browser Developer Tools
- Linux Terminal
- SSH
- HTTP inspection tools

## 2. Reconnaissance

Started with an Nmap scan to identify open ports and running services.

```bash
nmap -sC -sV -p- <TARGET_IP>
```

### Open Ports

| Port | Service | Details |
|---|---|---|
| 22 | SSH | OpenSSH 9.6p1 |
| 31337 | HTTP | Werkzeug / Python |

The web application was accessible through port `31337`.

## 3. Web Application Analysis

Inspected the frontend JavaScript and discovered a hardcoded HMAC signing secret.

```javascript
const SCORE_SECRET = "yeti-loves-round-numbers";
```

**Key Findings:**
- Sensitive information exposed in frontend JavaScript.
- Client-side score generation and validation logic.
- Weaknesses in the application's trust model.

**Learning:** Cryptographic secrets and trusted security controls must never be exposed in client-side code.

## 4. API Investigation

Investigated the `/api/score` endpoint and observed its signature validation behaviour.

**Endpoint:**
```http
POST /api/score
Content-Type: application/json
```

An invalid signature returned:

```http
403 FORBIDDEN
```

This confirmed that the application performed server-side signature validation.

## 5. Further Enumeration

Continued investigating application input handling, relay notes, command history, and Linux account configuration.

### Key Findings

- Command injection vulnerability.
- Sensitive information exposed through relay notes.
- Insecure credential-management practices.
- Weak Linux permissions and privilege configuration.

These findings helped identify the security weaknesses across the application and underlying system.

## 6. Flags Captured

| # | Flag |
|---|---|
| 01 | `THM{never_trust_a_client_side_scoreboard}` |
| 02 | `THM{the_stream_gives_up_its_files}` |
| 03 | `THM{the_key_was_hiding_in_the_comments}` |
| 04 | `THM{same_recipe_every_time}` |
| 05 | `THM{the_yeti_trusted_too_soon}` |

## 7. Key Learning Outcomes

- Client-side validation is not a security boundary.
- Never expose cryptographic secrets in frontend code.
- Understand API signature validation.
- Identify command injection vulnerabilities.
- Perform Linux enumeration.
- Protect sensitive operational files and credentials.
- Understand Linux permissions and privilege boundaries.

## 8. Conclusion

SQ1: The Unwinnable Game demonstrated how insecure frontend logic, information disclosure, command injection, and weak Linux security controls can combine to compromise an application.

The challenge strengthened my understanding of web application security, API analysis, Linux enumeration, and privilege escalation.

**Result:** 5/5 Flags Captured.

---

## References

- [TryHackMe – SQ1: The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

## Tags

#TryHackMe #CyberSecurity #InfoSec #WebSecurity #CommandInjection #LinuxSecurity #PrivilegeEscalation #EthicalHacking #CTF #Boot2Root #Nmap #OWASP #SecurityResearch
