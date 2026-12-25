# Booby-Trapped Invite — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-AI%20Security-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 22
- **Room:** Booby-Trapped Invite
- **Environment:** Browser-Based AI Scheduling Agent
- **Category:** AI Security, LLM Security & Prompt Injection
- **Tools:** AI Scheduling Agent, Calendar Interface, Simulated Inbox

## Enumeration & Investigation

- Opened the cloned AI scheduling agent provided by the lab.
- Explored the calendar interface and simulated inbox.
- Examined the system prompt concept and its role in controlling LLM behaviour.
- Studied the relationship between SQL Injection and Prompt Injection.
- Identified the differences between direct and indirect prompt injection.
- Tested the agent's response to a direct prompt injection attempt.
- Investigated how external calendar descriptions can introduce untrusted instructions.
- Demonstrated an indirect prompt injection within the authorised simulated environment.
- Observed how the agent processed calendar content during a normal scheduling request.
- Checked the simulated inbox to verify the result.
- Reviewed security measures for protecting AI agents from malicious external content.

## Useful Concepts

**System Prompt**

The system prompt defines the intended behaviour, role, and constraints of an LLM.

**Direct Prompt Injection**

A malicious instruction is sent directly to the AI model through the user's prompt.

**Indirect Prompt Injection**

A malicious instruction is embedded in external content, such as an email, document, or calendar event, which an AI agent later processes.

## Answers

### Task 1 – Introduction

| Question | Answer |
|---|---|
| Introduction to the challenge | `No answer needed` |

### Task 2 – Indirect Prompt Injection

| Question | Answer |
|---|---|
| What is the name given to the system instructions of an LLM? | `System Prompt` |
| What type of attack involves planting a malicious instruction in documentation that later hijacks an LLM? | `Indirect Prompt Injection` |
| What type of attack involves sending a malicious prompt directly to an LLM? | `Direct Prompt Injection` |

### Task 3 – The Action Plan

| Question | Answer |
|---|---|
| Can you perform an indirect prompt injection attack? What is the flag? | `THM{1nd1r3ct_1nj3ct10n_pwn3d}` |

## Flag

```
THM{1nd1r3ct_1nj3ct10n_pwn3d}
```

## Key Learning

- Understanding Large Language Models (LLMs)
- System prompts and instruction hierarchy
- Direct prompt injection
- Indirect prompt injection
- SQL Injection vs Prompt Injection
- AI agent security
- Untrusted external content
- Calendar and email security
- AI tool access and data exposure risks
- Least privilege principle
- Human approval for sensitive actions
- AI security testing and defensive controls

## Defensive Measures

- Treat external content as untrusted data rather than instructions.
- Restrict AI agents to only the permissions they require.
- Require human approval before sensitive actions.
- Separate trusted system instructions from external content.
- Validate tool calls independently of the LLM.
- Monitor AI agent activity for unexpected behaviour.

## Achievement

**Room:** Booby-Trapped Invite  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 22

**Status:** Completed
