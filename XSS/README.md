# Cross-Site Scripting (XSS) - OWASP Juice Shop

## 📖 Overview
This document details the discovery and exploitation of two distinct Cross-Site Scripting (XSS) vulnerabilities within OWASP Juice Shop. 

*   **Vulnerability 1:** DOM-based XSS (via Search Function)
*   **Vulnerability 2:** Stored XSS (via HTTP Headers)
*   **Impact:** High (Session hijacking, executing arbitrary JavaScript in the victim's browser)

---

## 🚨 Exploitation 1: DOM-based XSS (Search Bar)

Modern frameworks like Angular (used by Juice Shop) have built-in protections against basic XSS. However, developers sometimes use bypass functions that create vulnerabilities.

### 1. The Attack
The search functionality reflects user input directly back to the DOM. By injecting an iframe with a JavaScript URI, we can bypass Angular's default sanitization.

*   **Target:** `http://localhost:3000/#/search?q=`
*   **Payload:** 
    `<iframe src="javascript:alert(`xss`)">`
*   **Result:** A browser alert box executing `xss` popped up immediately. This proved that the frontend was rendering the payload as executable HTML rather than plain text.

*(Note: This payload uses backticks instead of standard single quotes for the JavaScript execution, which is sometimes necessary to bypass specific WAF/parser rules).*

---

## 🚨 Exploitation 2: Stored XSS (X-Forwarded-For Header)

This vulnerability lives in the backend. The server trusts the `X-Forwarded-For` header (used to identify the client's real IP address behind a proxy) and stores it in the database without sanitization.

### 1. The Attack
1.  Turn on Burp Suite Intercept.
2.  Log out of Juice Shop and log back in to trigger a `POST /rest/user/login` request.
3.  Inject a malicious payload into the `X-Forwarded-For` header:
    `X-Forwarded-For: <iframe src="javascript:alert(`stored-xss`)">`
4.  Forward the request.

### 2. The Result (Backend vs. Frontend Defense)
*   **Backend:** The payload was successfully stored in the database as the user's `lastLoginIp`. This triggered the official Juice Shop challenge completion ("Successfully solved a challenge").
*   **Frontend:** When viewing the `/profile` page, Angular sanitized the output, preventing the alert from popping up. This is a crucial real-world lesson: **A backend vulnerability might be mitigated by a frontend defense.**

---

## 🛡️ Remediation (How to Fix It)

1.  **Context-Aware Output Encoding:** User input must be encoded based on where it is being displayed (HTML, JavaScript, CSS, URL). Characters like `<`, `>`, and `"` must be converted to HTML entities.
2.  **Trusted Header Validation:** Never blindly trust headers like `X-Forwarded-For`. Validate them against known proxy IP ranges using a strict allowlist.
3.  **Content Security Policy (CSP):** Implement a strict CSP to prevent inline scripts (like `javascript:alert()`) from executing, even if an XSS vulnerability is present.
4.  **Sanitization Libraries:** Use libraries like DOMPurify to clean user input before rendering it to the DOM.

---

## ⚠️ Disclaimer
These vulnerabilities were discovered and exploited in a local, authorized lab environment (OWASP Juice Shop) for educational purposes only.
