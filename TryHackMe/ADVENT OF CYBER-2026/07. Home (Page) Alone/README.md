# Advent of Cyber 2026 – Day 7: Home (Page) Alone | TryHackMe Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square)
![Category](https://img.shields.io/badge/Category-Web%20Fundamentals-blue?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Completed:** 09 December 2026  
**Room:** Home (Page) Alone  
**Platform:** TryHackMe

## 1. Overview

This room covers the fundamentals of web technologies and HTTP communication while investigating a phishing website created by the GET Bandits.

The objective was to understand how websites work, how browsers communicate with web servers, and how attackers can collect information through malicious web pages.

## 2. Web Fundamentals

The three main technologies used to build websites are:

| Technology | Purpose |
|---|---|
| HTML | Defines webpage structure |
| CSS | Controls webpage styling and layout |
| JavaScript | Adds interactivity and animations |

**Background Color:** `#fdf6e3`

## 3. DNS Resolution

DNS (Domain Name System) translates human-readable domain names into IP addresses.

**Target Domain:**
```text
tbfc-holiday-2026.thm
```

**Resolved IP:**
```text
10.10.87.42
```

DNS resolution allows the browser to locate the web server before requesting webpage content.

## 4. HTTP Requests and Responses

HTTP (Hypertext Transfer Protocol) defines how browsers communicate with web servers.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve webpage content |
| POST | Submit information |
| DELETE | Delete a resource |

The phishing website used GET requests to load the page and POST requests to submit the information entered by users.

## 5. HTTP Headers and Status Codes

HTTP headers provide additional information about requests and responses.

**User-Agent:**
```text
Mozilla/5.0
```

**HTTP Status Code:**
```text
200 OK
```

The `200 OK` status code indicates that the server successfully processed the request.

HTTPS provides encrypted communication between the browser and server.

## 6. Answers

| Question | Answer |
|---|---|
| Language defining webpage structure | HTML |
| Background color (Hex) | `#fdf6e3` |
| Language for interactivity | JavaScript |
| Malicious domain IP | `10.10.87.42` |
| User-Agent | `Mozilla/5.0` |
| HTTP Status Code | `200` |

## 7. Key Learning Outcomes

- Understood HTML, CSS and JavaScript fundamentals.
- Learned how DNS resolves domain names into IP addresses.
- Understood HTTP GET and POST requests.
- Explored HTTP headers and User-Agent information.
- Learned how HTTP status codes indicate server responses.
- Understood how phishing websites can collect sensitive information.

## 8. Conclusion

This room provided a practical introduction to web technologies, DNS resolution and HTTP communication. It also demonstrated how malicious websites can exploit user interactions to collect confidential information.

**Tags:** `#TryHackMe` `#AdventOfCyber2026` `#WebFundamentals` `#HTTP` `#DNS` `#CyberSecurity`