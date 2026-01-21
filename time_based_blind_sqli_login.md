# Time-Based Blind SQL Injection in Admin Login

## Summary
A **Time-Based Blind SQL Injection** vulnerability was identified in the administrative login functionality of a web application. The issue allows an attacker to inject SQL logic into a user-supplied parameter and infer backend database behavior through measurable response delays.

This finding was confirmed using controlled, non-intrusive testing and responsibly disclosed. No sensitive data was accessed or modified.

---

## Affected Endpoint
- **URL:** `/JPSCadmin/login.php`
- **Method:** POST
- **Affected Parameter:** `username`
- **Authentication Context:** Administrative login

---

## Vulnerability Type
- SQL Injection (Time-Based Blind)
- OWASP Top 10: A03 – Injection

---

## Technical Details (High-Level)
The application processes user-supplied input from the `username` parameter without sufficient sanitization or use of prepared statements. As a result, injected SQL expressions are evaluated by the backend database.

Although the application does not return SQL errors or query output in responses, execution of database delay functions caused consistent and repeatable response time differences. This confirms that arbitrary SQL logic is being executed server-side.

---

## Proof of Concept (Safe Description)
- A crafted input was supplied to the vulnerable parameter during login attempts.
- The server response was delayed by a predictable duration when conditional database logic was evaluated.
- The behavior was verified multiple times to rule out network latency.

No database enumeration, data extraction, or authentication bypass was attempted.

---

## Impact
If exploited, this vulnerability could allow an attacker to:
- Execute arbitrary SQL queries on the backend database
- Enumerate database structure using blind techniques
- Extract sensitive data over time
- Potentially compromise administrative accounts

Given that the vulnerability exists in an admin authentication endpoint, the overall risk is **Critical**.

---

## Root Cause
- Unsanitized user input embedded directly into SQL queries
- Absence of prepared statements / parameterized queries
- Insufficient input validation at the authentication layer

---

## Remediation Recommendations
- Use prepared statements with parameterized queries
- Enforce strict server-side input validation
- Disable or restrict database delay functions
- Apply least-privilege principles to database accounts
- Implement generic authentication error handling

---

## Disclosure
This issue was identified during authorized testing and responsibly disclosed through the appropriate vulnerability disclosure process.

