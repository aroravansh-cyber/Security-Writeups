# DAY-10 | IDOR | TryHackMe Security Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red) ![Topic](https://img.shields.io/badge/Topic-IDOR-orange) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Platform:** TryHackMe  
**Room:** Advent of Cyber  
**Topic:** Insecure Direct Object Reference (IDOR)

## Overview

This exercise focuses on Insecure Direct Object Reference (IDOR), an access control vulnerability that occurs when an application allows users to access resources belonging to other users without properly checking authorization.

The objective was to identify an IDOR vulnerability in the Wareville Gazette portal and understand how manipulating a user ID parameter could expose another user's private information.

## Tools Used

- Web Browser
- TryHackMe Lab Environment

## Walkthrough

### 1. Understanding IDOR

IDOR stands for **Insecure Direct Object Reference**.

It occurs when an application uses a user-controlled reference, such as an ID in a URL, to retrieve information without verifying whether the authenticated user has permission to access that resource.

For example:

```http
http://MACHINE_IP/account.php?user_id=54
```

Here:
- `account.php` is the requested page.
- `user_id` is the parameter.
- `54` is the account identifier.

If the application does not implement proper authorization checks, changing the identifier may expose another user's information.

### 2. Accessing the Account

Logged into the Wareville Gazette portal using McSkidy's subscriber credentials provided by the lab.

```text
Username: mcskidy
Password: h0meAl0ne2026
```

After successful authentication, McSkidy's account page displayed personal information, including:

- Name
- Subscription details
- Address
- Account notes

The URL contained the following parameter:

```http
user_id=54
```

This parameter determined which account information was displayed.

### 3. Identifying the IDOR Vulnerability

Inspected the URL and identified that the account identifier was controlled through the `user_id` parameter.

The lab demonstrated that changing this identifier allowed access to another subscriber's account.

This indicated that the application was not properly verifying whether the authenticated user was authorized to access the requested account.

### 4. Account Enumeration

The exercise demonstrated that multiple subscriber accounts could be accessed by changing the account identifier.

The head of security's account was associated with:

```http
user_id=1
```

Inspected the account notes and discovered the flag.

This demonstrated how missing object-level authorization can expose sensitive user information.

### 5. Capturing the Flag

**Head of Security Flag:**

```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

## Understanding the Root Cause

The vulnerability existed because the application performed authentication without properly enforcing authorization.

These two security concepts serve different purposes:

| Concept | Purpose |
|---|---|
| Authentication | Verifies who the user is. |
| Authorization | Determines what the user is allowed to access. |

The Gazette portal verified that a user was logged in but failed to check whether that user owned the requested account.

As a result, users could access information belonging to other subscribers.

## Prevention and Mitigation

IDOR vulnerabilities can be prevented through proper access control implementation.

Recommended security practices:

- Enforce server-side authorization checks for every requested object.
- Verify resource ownership before returning sensitive information.
- Apply role-based access control where appropriate.
- Avoid trusting user-controlled identifiers.
- Use indirect object references when appropriate.
- Log and monitor unauthorized access attempts.

**Reference:** [OWASP Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

## Task Questions & Answers

| Question | Answer |
|---|---|
| What is the name of the parameter that decides which account is displayed? | `user_id` |
| What flag is stored in the head of security's account notes? | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |

## Key Takeaways

- Understanding Insecure Direct Object Reference (IDOR).
- Identifying user-controlled URL parameters.
- Understanding account enumeration.
- Differentiating authentication from authorization.
- Recognizing missing object-level access controls.
- Learning how to prevent unauthorized data exposure.

## Completion Summary

| Category | Result |
|---|---|
| Platform | TryHackMe |
| Topic | IDOR |
| Vulnerability | Broken Access Control |
| Parameter | `user_id` |
| Flag | Captured |
| Status | Completed |

## Conclusion

This exercise demonstrated how a simple authorization failure can expose sensitive information belonging to other users.

The main lesson is that successful authentication does not automatically grant access to every resource. Applications must verify authorization whenever users request protected objects.