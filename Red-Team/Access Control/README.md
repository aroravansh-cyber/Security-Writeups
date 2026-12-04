# User Role Controlled by Request Parameter | PortSwigger Lab Write-up

![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange)
![Category](https://img.shields.io/badge/Category-Access%20Control-blue)
![Status](https://img.shields.io/badge/Status-Verification%20Pending-yellow)

## Challenge Information

- **Lab:** User role controlled by request parameter
- **Platform:** PortSwigger Web Security Academy
- **Category:** Access Control
- **Tools:** Kali Linux, Burp Suite Community Edition, Firefox

## Enumeration & Investigation

1. Opened the lab and attempted to access `/admin`.
2. Received an unauthorized response.
3. Logged in using the provided lab credentials.
4. Inspected the login response and identified the `Admin=false` cookie.

## Testing & Validation

1. Sent the `GET /admin` request to Burp Repeater.
2. Modified the `Admin` cookie value to `true`.
3. Sent the request and received `HTTP/2 200 OK`.
4. Confirmed that the admin panel displayed the user list, including `carlos`.
5. Sent a request to `/admin/delete?username=carlos`.
6. Received `HTTP/2 302 Found`, redirecting to `/admin`.

## Key Learnings

- Understanding broken access control.
- Inspecting and modifying HTTP cookies in an authorized lab.
- Using Burp Suite Repeater to test server responses.
- Understanding HTTP status codes such as `200 OK`, `302 Found`, and `401 Unauthorized`.

## Achievement

The admin panel was accessed successfully, and the deletion request was submitted. The final lab completion banner still needs verification.

## Screenshots

Add your screenshots in the `screenshots/` directory:

- `01-access-denied.png`
- `02-login-response.png`
- `03-admin-panel.png`
- `04-user-deletion-response.png`
- `05-lab-solved.png`