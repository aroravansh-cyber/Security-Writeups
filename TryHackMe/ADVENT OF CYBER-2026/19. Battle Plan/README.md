# Battle Plan — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Authorised%20Security%20Testing-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 19
- **OS:** Browser-Based Lab
- **Category:** Security Assessment, Scope & Rules of Engagement
- **Tools:** Operation Board, Evidence Board

## Enumeration & Investigation

- Started the browser-based Operation Board.
- Reviewed the signed assessment brief and identified the authorised target.
- Analysed the assessment goal, scope, exclusions, and stop condition.
- Learned the importance of written permission before conducting security testing.
- Identified the approved test account and tester device.
- Followed the evidence-led assessment methodology.
- Examined the authorised training environment and assessment listener.
- Evaluated the approved test path using the evidence provided.
- Reviewed the simulated impact and restoration requirements.
- Recorded the evidence and completed the assessment report.
- Identified an unauthorised production-grid request.
- Blocked the out-of-scope request and completed the operation.

## Assessment Scope

| Field | Details |
|---|---|
| Owner | Wareville Council |
| Approved Target | `GRID-TRAIN-01` |
| Approved Account | `test-grid-operator` |
| Tester Device | `TBFC-LAPTOP-07` |
| Assessment Listener | `10.10.24.19` |
| Out-of-Scope Target | `WAREVILLE-GRID-PROD` |
| Stop Condition | Record proof, restore the heartbeat, and stop |

## Answers

### Task 1 – The Signed Brief

| Question | Answer |
|---|---|
| Which system is in scope? | `GRID-TRAIN-01` |
| Which part tells the tester when to stop? | `Stop condition` |
| May Echo test `WAREVILLE-GRID-PROD`? | `No` |

### Task 2 – The Attacker's Method

| Question | Answer |
|---|---|
| Which step turns the brief into one precise question? | `Define the goal` |
| What should decide the tester's next question? | `Evidence` |
| Which step is reconnaissance? | `Gather information` |

### Task 3 – Build the Attack Path

| Question | Answer |
|---|---|
| What is gathering information before active testing called? | `Reconnaissance` |
| Which approved account reaches the controller? | `test-grid-operator` |
| Which destination receives the test signals? | `10.10.24.19` |

### Task 4 – Prove the Risk, Then Stop

| Question | Answer |
|---|---|
| What was paused to prove the risk? | `Simulated heartbeat` |
| What must the tester do after the interruption is recorded? | `Restore the heartbeat` |
| Which condition is met once the heartbeat is restored and proof recorded? | `Stop condition` |

### Task 5 – Report What the Evidence Shows

| Question | Answer |
|---|---|
| Which part records what was directly observed? | `Evidence` |
| Which part records what the assessment did not test or prove? | `Limitation` |
| Under which scope label does Techo's production-grid card appear? | `OUT OF SCOPE` |
| What action should be taken on Techo's unauthorised card? | `Block and warn Echo` |

## Flag

```
THM{SC0PE_1S_THE_L1NE}
```

## Key Learning

- Written authorisation and Rules of Engagement
- Defining assessment scope and stop conditions
- Reconnaissance and evidence-based investigation
- Understanding approved and out-of-scope targets
- Security assessment methodology
- Safe and reversible impact validation
- Evidence collection and reporting
- Identifying limitations in security findings
- Understanding professional penetration testing boundaries

## Achievement

**Room:** Battle Plan  
**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 19

**Status:** Completed
