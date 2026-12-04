
# Basic SSRF Against the Local Server | PortSwigger Lab Write-up

![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange)
![Category](https://img.shields.io/badge/Category-SSRF-red)
![Status](https://img.shields.io/badge/Status-Solved-success)

## Challenge Information

- **Platform:** PortSwigger Web Security Academy
- **Lab:** Basic SSRF Against the Local Server
- **Category:** Server-Side Request Forgery (SSRF)
- **Difficulty:** Apprentice
- **Status:** Solved

## Enumeration & Investigation

Initially, direct access to the `/admin` endpoint was restricted. I explored the product stock-check functionality and intercepted its HTTP request using Burp Suite.

The request contained a `stockApi` parameter that accepted a URL, indicating potential server-side request forgery.

## Testing & Validation

### 1. Accessing the Local Admin Interface

Modified the `stockApi` parameter to request the local admin interface through the application server.

![Figure 1 - Local Admin Interface](screenshots/01-local-admin-interface.png)

### 2. Identifying and Deleting the Target User

Inspected the admin interface response and identified the deletion endpoint for the target user, `carlos`. Submitted the endpoint through the `stockApi` parameter.

![Figure 2 - User Deletion Request](screenshots/02-user-deletion-request.png)

### 3. Lab Completion

Verified that the lab displayed the successful completion status.

![Figure 3 - Lab Solved](screenshots/03-lab-solved.png)

## Key Learnings

- Understanding Server-Side Request Forgery (SSRF).
- Identifying URL-based server-side request functionality.
- Understanding localhost and loopback access.
- Analyzing HTTP requests and responses using Burp Suite Repeater.
- Recognizing the security risks of insufficient server-side URL validation.

## Achievement

Successfully completed the PortSwigger **Basic SSRF Against the Local Server** lab.
