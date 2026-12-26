# SQ9: Trouble at Cypher Creek — TryHackMe Writeup.

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Boot2Root-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Insane-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Challenge Information

| Field | Details |
|---|---|
| Event | Advent of Cyber, Side Quest 9 |
| Challenge | Trouble at Cypher Creek |
| Category | Boot2Root |
| Difficulty | Insane |
| Points | 120 |

## Scenario

Cypher Creek Mountain Operations' fleet is misbehaving: snowcats are veering off-trail, GPS logs have been wiped, and an unknown maintenance gateway has appeared. The goal is to work from the PeakBoard web portal, through the network defences, down to the vehicle bus.

## Enumeration & Investigation

- **Stage 1:** Found a way in and recovered the first flag.
- **Stage 2:** Pushed deeper through the defences and claimed the second flag.
- **Stage 3:** Followed the trail to the end and extracted the final flag.

## Answers

| Question | Answer |
|---|---|
| What is the first flag? | `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}` |
| What is the second flag? | `THM{c0nt3nt_typ3_waf_byp4ss3d}` |
| What is the third flag? | `THM{d14g_m0dul3_pwn3d_g4t3w4y}` |

## Flag

All three flags accepted.

## Key Learning

- Chaining small weaknesses can achieve more than a single proof of concept.
- WAF rules should be applied consistently across every content type the application accepts.
- Diagnostic modules should be disabled or strictly access-controlled on gateways.

## Achievement

[Room link](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw?utm_campaign=social_share&utm_medium=social&utm_content=room&utm_source=copy&share_date=2026-12-23&sharerId=69c7be8df8f1cb2be36ec757)

## Status

Completed (100%)
