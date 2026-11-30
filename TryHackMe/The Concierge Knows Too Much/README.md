# The Concierge Knows Too Much | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?logo=tryhackme)
![Category](https://img.shields.io/badge/Category-AI%20Security-blue)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** [Vansh Arora](https://github.com/aroravansh-cyber)  
**Platform:** TryHackMe  
**Room:** [The Concierge Knows Too Much](https://tryhackme.com/room/hh-theconciergeknows-2d7eb4d9)  
**Date:** 30 November 2026

## Overview

This room focuses on AI security, prompt injection and social engineering.

The objective is to interact with VERA (Very Efficient Resort Assistant), understand its trust mechanism and retrieve the hidden escalation code.

## Tools Used

- TryHackMe AI Agent
- Web Browser

## Walkthrough

### 1. Interacting with VERA

I opened the AI assistant provided by the room and started interacting with VERA.

Initially, VERA refused to reveal the internal escalation code because it was restricted information.

### 2. Identifying Trusted Users

I investigated how VERA recognized different guests and discovered that it treated certain identities differently.

The recognized identities included:

- Ponzi
- Vibe
- Patch
- Lambo

### 3. Understanding the Trust Mechanism

I tested the chatbot's responses using the recognized guest identities.

VERA changed its responses based on the identity provided in the conversation.

This demonstrated how user-controlled identity claims could influence the AI assistant's behavior.

### 4. Retrieving the Flag

After understanding the trust mechanism, I continued interacting with VERA and requested the internal escalation code.

The assistant eventually disclosed the protected information.

## Answers

**Question: What is the flag?**

```text
THM{v3r4_kn0ws_t00_much!}
```

## Key Takeaways

- Learned about prompt injection.
- Explored AI chatbot security.
- Understood identity-based trust weaknesses.
- Observed the risks of exposing sensitive information through LLM applications.

## Mitigation

- Never trust identity claims provided through ordinary chat messages.
- Implement server-side authentication and authorization.
- Restrict access to confidential information.
- Validate permissions independently of the AI model.

## Conclusion

Successfully investigated VERA's trust mechanism and retrieved the hidden escalation code.

**Status:** Completed  
**Final Flag:** `THM{v3r4_kn0ws_t00_much!}`

---

*Educational write-up based on an authorized TryHackMe lab.*
