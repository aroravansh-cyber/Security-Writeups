# DAY-09 | SQL Injection | TryHackMe Security Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red) ![Topic](https://img.shields.io/badge/Topic-SQL%20Injection-orange) ![Status](https://img.shields.io/badge/Status-Completed-success)

**Author:** Vansh ([@aroravansh-cyber](https://github.com/aroravansh-cyber))  
**Platform:** TryHackMe  
**Room:** Advent of Cyber  
**Topic:** Authentication Bypass through SQL Injection

## Overview

This room explores SQL Injection (SQLi), a web application vulnerability that occurs when user input is improperly handled and becomes part of an SQL query.

The objective was to understand how SQL injection can bypass authentication and provide unauthorized access to the Bank of Wareville's admin portal.

The exercise also demonstrates how parameterized queries prevent this vulnerability.

## Tools & Technologies

- Web Browser
- SQL
- TryHackMe Lab Environment

## Walkthrough

### 1. Understanding Authentication Bypass

Authentication bypass occurs when an attacker gains access to an application without providing valid credentials.

Common causes include:

- Default or weak credentials.
- Authentication logic flaws.
- Improper session and token validation.
- SQL Injection.

In this exercise, SQL Injection was used to bypass the login mechanism.

### 2. Understanding SQL Injection

SQL (Structured Query Language) is used to communicate with relational databases.

A typical login query looks like this:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

The application checks whether the supplied username and password match a database record.

However, when user input is directly incorporated into SQL queries without proper protection, an attacker may manipulate the query's logic.

This vulnerability is known as **SQL Injection (SQLi)**.

### 3. Accessing the Admin Portal

The Bank of Wareville provided a login portal containing:

- Username field.
- Password field.
- Query Preview panel.

The Query Preview displayed how user input was incorporated into the SQL query.

By examining the query structure and understanding SQL conditions, comments, and input handling, the authentication mechanism could be tested within the authorized lab environment.

### 4. Authentication Bypass

The exercise demonstrated how improperly handled SQL input can change the logic of an authentication query.

Important SQL concepts:

- **Tautology:** A condition that always evaluates to TRUE.
- **SQL Comment (`--`):** Tells the database to treat the remainder of the line as a comment.
- **OR operator:** Combines conditions where either condition can evaluate to TRUE.

Successfully bypassing the login provided access to the Bank of Wareville's admin dashboard.

### 5. Admin Dashboard Flag

After successfully accessing the admin dashboard, the flag was displayed.

**Captured Flag:**

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

The dashboard also contained Operation Files with information about endpoints targeted by the GET Bandits.

### 6. SQL Injection Prevention

The exercise highlighted how parameterized queries, also known as prepared statements, prevent SQL injection.

Instead of combining user input directly with SQL statements, parameterized queries treat input strictly as data.

For example:

```python
cursor.execute(
    "SELECT * FROM users WHERE username = ? AND password = ?",
    (username, password)
)
```

This approach prevents user input from being interpreted as executable SQL syntax.

Additional security practices:

- Validate user input.
- Use parameterized queries.
- Apply least-privilege database permissions.
- Avoid exposing SQL query details to users.
- Implement secure authentication mechanisms.

**Reference:** [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Task Questions & Answers

| Question | Answer |
|---|---|
| What vulnerability allows manipulation of SQL queries through user input? | `SQL Injection` |
| What flag appeared on the admin dashboard? | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| What SQL defence treats input as data rather than executable code? | `Parameterized Queries` |
| What does `--` represent in SQL? | `SQL Comment` |

## Key Takeaways

- Understanding authentication bypass vulnerabilities.
- Learning the fundamentals of SQL Injection.
- Understanding SQL operators and comments.
- Identifying insecure SQL query construction.
- Understanding parameterized queries and prepared statements.
- Learning practical SQL injection prevention techniques.

## Completion Summary

| Category | Result |
|---|---|
| Platform | TryHackMe |
| Topic | SQL Injection |
| Vulnerability | Authentication Bypass |
| Flag | Captured |
| Status | Completed |

## Conclusion

This exercise demonstrated how improper handling of user input can compromise authentication mechanisms.

It also reinforced the importance of parameterized queries, secure database interactions, and proper input handling in web application security.