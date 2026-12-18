# Peak 404 | CTF Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Advent%20of%20Cyber-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-HARD-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))
**Completed:** 18 December 2026
**Challenge:** Peak 404 — Summit Not Found
**Type:** Side Quest 7

---

## Overview

Peak 404 is the seventh side quest in the Advent of Cyber challenge series on TryHackMe. The challenge split into two parallel tracks — RED and BLUE — that each had to be advanced and then combined at every stage, ending in a joint release condition that required both sides' final keys at once.

The objective was to enumerate the stage-gated services on both tracks, chain together seven separate vulnerabilities across the RED/BLUE split, and retrieve a flag at each stage before lighting the final Aurora Beacon.

## Tools Used

- Linux
- TryHackMe AttackBox
- `nmap`, `curl`, custom MD5 length-extension tooling, `ssh`, Git

## Walkthrough

### 1. Enumeration

Ran a TCP scan and checked the stage-gated services manually. The useful endpoints were the Summit Station intranet on `8080`, the Permit Office on `8443`, RED services on `9100/9101`, the BLUE route planner on `9200`, SSH on `2201/2202`, and the two summit key locks on `9400/9401`.

The intranet onboarding report disclosed a shared guest account: `guest:summit-guest`. The handbook explained the key dependency: RED needs the BLUE station serial and enrollment secret, while BLUE needs the aiming key produced by RED. The Permit Office made the path split explicit, so one session was used per path, redeeming each permit via:

```bash
curl -G --data-urlencode 'token=THM{peak404_...}' \
  http://10.48.188.233:8443/redeem
```

### 2. Base RED — Unicode Canonicalisation Bypass

The RED base workflow had inconsistent Unicode canonicalisation. A full-width version of the `expedition.lead` identity passed a check that treated it differently during registration vs. authentication, redeeming the RED base permit.

### 3. Base BLUE — MD5 Length-Extension Attack

The BLUE route planner authenticated requests with `MD5(secret || message)`, a secret-prefix construction. An MD5 length-extension attack appended valid route data without knowing the secret, redeeming the BLUE base permit.

### 4. Camp Red — Blind SQL Injection

The telemetry workflow on `9100` and its admin channel on `9101` exposed a Boolean response oracle in the route/telemetry input. Blind SQL injection enumerated the station data needed for enrollment; combined with the BLUE aiming-key exchange, the resulting L2 permit was accepted by the Permit Office.

### 5. Camp Blue — Heap Disclosure via Malformed Binary Protocol

Camp Blue used the `MST1` custom binary protocol. Its length handling truncated attacker-controlled values before validation, so a malformed packet disclosed stale heap data — exposing the route planner's signing material. That was combined with the signed file-reference workflow to obtain the BLUE L2 permit.

### 6. High Camp Red — Symlink Abuse

The signed configuration importer accepted include directives and performed privileged file operations without safely handling symbolic links. Symlink abuse placed an SSH public key in the `engineer-red` account's `authorized_keys`, giving access to the RED high-camp service.

### 7. High Camp Blue — PID-Reuse Race

The maintenance service authenticated a helper using only its PID over a Unix-domain socket. Winning the PID-reuse race, combined with a signing key recovered from repository history, reached the `engineer-blue` environment.

### 8. Summit Release — Use-After-Free

Coordinating the RED and BLUE engineer keys against the locks on `9400` and `9401`, the summit release code contained a use-after-free vulnerability. Satisfying the two-sided release condition lit the Aurora Beacon.

## Flags

```text
THM{peak404_base_red_9de94c726419}
THM{peak404_base_blue_c1d196d682ce}
THM{peak404_camp_red_6cdb09b25060}
THM{peak404_camp_blue_3485b9722120}
THM{peak404_red_rope_engineer_cb5df9b32072}
THM{peak404_blue_rope_engineer_e30359c97d46}
THM{peak404_twin_anchor_released_82f673c3aa20}
```

## Key Takeaways

- Unicode normalization mismatches between registration and authentication checks can be abused to bypass identity validation.
- Secret-prefix MAC constructions like `MD5(secret || message)` are vulnerable to length-extension attacks — use HMAC instead.
- Boolean-based blind SQL injection can fully enumerate backend data without any direct error output.
- Custom binary protocols need strict length validation before use — truncated or attacker-controlled lengths lead to out-of-bounds reads and memory disclosure.
- Configuration importers that follow symlinks without restriction can be abused for arbitrary privileged file writes.
- Authentication based solely on PID over a Unix-domain socket is race-able; PID reuse defeats it.
- Use-after-free bugs in release/unlock logic can break two-sided conditions meant to require independent approval.

## Conclusion

Successfully completed Peak 404 Side Quest 7 — a seven-stage dual-track (RED/BLUE) chain spanning Unicode bypass, MD5 length extension, blind SQL injection, binary protocol memory disclosure, symlink abuse, a PID-reuse race, and a use-after-free in the final release logic — recovering all seven flags and lighting the Aurora Beacon.
