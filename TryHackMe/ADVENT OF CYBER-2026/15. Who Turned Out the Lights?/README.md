# Who Turned Out the Lights? — TryHackMe Writeup

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Category-Network%20Traffic%20Analysis-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Challenge Information

- **Event:** Advent of Cyber 2026
- **Day:** 15
- **OS:** Linux (Lab Machine)
- **Category:** Network Traffic Analysis
- **Tool:** Wireshark

## Enumeration & Investigation

- Started the lab machine and located `training.pcapng` and `blackout.pcapng` in the `artefacts` folder.
- Opened `training.pcapng` in Wireshark to understand packet analysis.
- Applied the `http` display filter to isolate web traffic.
- Used `Follow → HTTP Stream` to reconstruct HTTP conversations.
- Inspected HTTP request headers, including User-Agent and Authorization.
- Examined decoded Base64 credentials in packet details.
- Opened `blackout.pcapng` and investigated suspicious HTTP requests.
- Identified the attacker's User-Agent and the page requested to cut the power.
- Examined the Authorization header to identify login credentials.
- Followed HTTP streams to retrieve the final flag.

## Useful Filters

**Filter HTTP traffic:**

```wireshark
http
```

**Filter login requests:**

```wireshark
http.request.uri == "/login"
```

## Answers

### Task 2 – What Is Network Traffic?

| Question | Answer |
|---|---|
| What do we call a single envelope of data sent across a network? | `packet` |
| What acts as the from and to address? | `IP address` |
| What is a saved recording of network traffic? | `PCAP` |

### Task 3 – Getting Started With Wireshark

| Question | Answer |
|---|---|
| Which display filter shows only web traffic? | `http` |
| Which column tells us where a packet was sent? | `Destination` |
| What word appears in the training page title? | `welcome` |
| What credentials does the accepted training login use? | `townhall:gingerbread` |

### Task 4 – Catching the GET Bandits

| Question | Answer |
|---|---|
| What User-Agent is the attacker using? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials were used to access the Power Grid admin page? | `gridops:black0ut` |
| What flag was found by following the streams? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

## Flag

```text
THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}
```

## Key Learning

- Network packets and PCAP analysis
- Wireshark display filters
- HTTP request and response analysis
- Following HTTP streams
- User-Agent identification
- HTTP Authorization headers
- Base64 encoding and decoded credentials
- Network traffic investigation

## Achievement

[View Completed Room](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)

**Status:** Completed
