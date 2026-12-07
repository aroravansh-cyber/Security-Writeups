# hLLM Alone | TryHackMe Advent of Cyber 2026 – Day 6

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-AI%20%2F%20LLM-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))

**Completed:** 07 December 2026

**Room:** [hLLM Alone – TryHackMe](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)

## Overview

Day 6 of Advent of Cyber 2026 focuses on Large Language Models (LLMs), how AI generates text, and how it can be used in cybersecurity.

The challenge explores next-token prediction, AI hallucinations, phishing email analysis, and using AI assistants for security research and defensive hardening.

## Tools & Technologies

- TryHackMe AI Agent
- ELF (Everyday Language Friend)
- AIDE (AI Investigation and Detection Engine)
- Large Language Models (LLMs)
- Email Analysis
- Prompt Engineering

## Walkthrough

### Task 1: Introduction

- Open the AI Agent from the TryHackMe room.
- Understand the two available assistants:
  - **ELF:** Used to understand how LLMs generate text.
  - **AIDE:** Used for phishing analysis and security research.

### Task 2: The Machine Behind the Message

**1. Understanding Next-Token Prediction**

LLMs generate text by predicting the most probable next token based on the previous context.

**2. Understanding Hallucinations**

An AI hallucination occurs when an LLM generates information that sounds convincing but is factually incorrect.

**3. Interacting with ELF**

Prompt used:

```text
How does next-token prediction work?
```

ELF explains how an LLM generates text one token at a time.

### Task 3: Helping McSkidy With LLMs

**1. Phishing Email Analysis**

Switched to AIDE and provided the phishing email for investigation.

Prompt used:

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

The investigation identified suspicious indicators:

- Suspicious sender domain.
- Lookalike domain impersonating Wareville.
- Suspicious holiday confirmation link.
- Urgency and reward-based social engineering.

**2. Security Research**

Used multi-stage prompting to understand Wareville Harbour and identify its critical services.

Prompts used:

```text
What is Wareville Harbour?

What services are most critical to protect there?

How can attackers exploit each of these services?
```

**3. Lighthouse Sensor Security**

Investigated the lighthouse sensor and used AIDE to understand its security requirements.

The assistant provided a guided hardening process based on the sensor configuration and available programming console.

The final configuration contained the challenge flag.

## Answers

### Task 2: The Machine Behind the Message

| Question | Answer |
|---|---|
| What does an LLM predict at each step? | Next token |
| What is incorrect but convincing AI output called? | Hallucination |
| What phrase does ELF use to explain prediction? | One token at a time |

### Task 3: Helping McSkidy With LLMs

| Question | Answer |
|---|---|
| What suspicious URL was highlighted? | `https://tbfc-holiday-2026.thm/confirm` |
| What attack makes the sender look trusted? | Typosquatting |
| What flag was obtained after securing the lighthouse sensor? | `THM{lighthouse_secured!}` |

## Key Takeaways

- LLMs generate responses through next-token prediction.
- AI hallucinations make independent verification important.
- LLMs can assist with phishing email analysis.
- Multi-stage prompting helps break complex security research into smaller steps.
- AI assistants can support defensive security research and system hardening.
- AI-generated results should always be verified before making security decisions.

## Conclusion

Completed Day 6 of TryHackMe Advent of Cyber 2026.

This room provided practical exposure to Large Language Models, AI-assisted phishing detection, prompt engineering, and defensive security research.
