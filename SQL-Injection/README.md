# SQL Injection (UNION-Based) - OWASP Juice Shop

## 📖 Overview
This document details the discovery and exploitation of a UNION-based SQL Injection vulnerability found in the product search functionality of OWASP Juice Shop. By injecting SQL payloads into the `q` parameter, it was possible to bypass the search logic and extract sensitive user credentials from the database.

*   **Target Endpoint:** `GET /rest/products/search?q=`
*   **Vulnerability Type:** SQL Injection (UNION-based / Error-based)
*   **Impact:** Critical (Full database read access, credential theft)

---

## 🚨 Step-by-Step Exploitation

### 1. Confirming the Vulnerability (Error-Based)
To confirm the parameter was injectable, a single quote `'` was appended to the search term. 
*   **Payload:** `apple'`
*   **Result:** The server returned a `500 Internal Server Error` with a detailed SQLite error message. This confirmed the application was concatenating user input directly into the SQL query without sanitization.

### 2. Boolean Bypass
To force the database to return all data instead of just specific search terms, a boolean payload was used.
*   **Payload:** `apple')) OR 1=1-- `
*   **Result:** `200 OK`. The response dumped the entire `Products` table, including hidden products not visible on the frontend.

### 3. Column Enumeration (ORDER BY)
To successfully perform a `UNION SELECT`, the number of columns in the original query must match our injected query. We used Burp Intruder to automate this.
*   **Payload:** `apple')) ORDER BY 1-- ` (incrementing up to 11)
*   **Result:** Payloads 1-10 returned `200 OK`. Payload 11 returned a `500 Internal Server Error` because the column index was out of bounds.
*   **Conclusion:** The `Products` table has exactly **10 columns**.

### 4. Data Exfiltration (UNION SELECT)
With the column count known, a `UNION SELECT` payload was crafted to pull data from the `Users` table. We injected the `id`, `email`, and `password` columns, filling the remaining 7 columns with dummy data (`'4', '5', '6', '7', '8', '9', '10'`).
*   **Payload:** `apple')) UNION SELECT id, email, password, '4', '5', '6', '7', '8', '9', '10' FROM Users-- `
*   **Result:** `200 OK`. The server responded with a JSON array where the product names were replaced with user emails, and descriptions were replaced with MD5 password hashes.

**Extracted Credentials:**
*   **Email:** `admin@juice-sh.op`
*   **Hash:** `0192023a7bbd73250516f069df18b500`

---

## 🛡️ Remediation (How to Fix It)
To prevent this vulnerability, developers must never concatenate user input directly into SQL queries. 
1.  **Use Parameterized Queries (Prepared Statements):** This ensures the database treats user input strictly as data, never as executable code.
2.  **Input Validation:** Implement strict input sanitization on all user-controlled parameters.
3.  **Least Privilege:** Ensure the database user connecting to the application only has the permissions it absolutely needs (e.g., a search function should not have access to the `Users` table).

---

## ⚠️ Disclaimer
This vulnerability was discovered and exploited in a local, authorized lab environment (OWASP Juice Shop) for educational purposes only.
