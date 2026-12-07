# IDOR / BOLA - OWASP Juice Shop

## 📖 Overview
This document details the discovery and exploitation of an Insecure Direct Object Reference (IDOR), also known as Broken Object Level Authorization (BOLA), in the OWASP Juice Shop API.

*   **Vulnerability:** BOLA / IDOR
*   **Endpoint:** `GET /rest/basket/{id}`
*   **Impact:** Critical (Horizontal Privilege Escalation - Accessing other users' private data)

---

## 🚨 Step-by-Step Exploitation

### 1. Authentication
First, we logged into the application as a standard user and captured our own session token via Burp Suite.

### 2. Baseline Request
We navigated to the shopping cart and intercepted the request that fetches the basket contents:
`GET /rest/basket/6 HTTP/1.1`
*(Where `6` was our user's basket ID).*

### 3. The Attack (Horizontal Privilege Escalation)
We sent the request to Burp Repeater and modified the ID in the URL from our user's ID to the Admin's ID (which is typically `1`).
*   **Modified Request:** `GET /rest/basket/1 HTTP/1.1`
*   **Authorization Header:** `Bearer <OUR_STANDARD_USER_TOKEN>`

### 4. The Result
The server responded with `HTTP/1.1 200 OK` and returned a JSON object containing the Admin's basket details (UserId: 1) and the items they had added. 

**Conclusion:** The API authenticates the user (verifies the JWT), but fails to authorize the action (does not verify if the requesting user actually owns Basket ID 1).

---

## 🛡️ Remediation (How to Fix It)
To fix IDOR/BOLA vulnerabilities, the server must enforce object-level authorization.
1.  **Never rely on client-side IDs:** Do not use user-supplied IDs to fetch data directly.
2.  **Session-Based Mapping:** Instead of `GET /basket/1`, use `GET /my-basket`. The server should extract the user ID from the verified JWT token and use *that* to look up the basket in the database. 
3.  **Access Control Checks:** If an ID must be passed in the URL, the server must verify that the `UserId` associated with the requested `BasketId` matches the `UserId` in the JWT token.
