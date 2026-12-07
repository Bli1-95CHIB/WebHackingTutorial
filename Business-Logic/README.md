# Business Logic Flaw: Negative Quantity (Payback Time)

## 📖 Overview
This document details a Business Logic Flaw discovered in the OWASP Juice Shop shopping cart API. By manipulating the `quantity` parameter, an attacker can force the total price of their basket into a negative balance.

*   **Vulnerability:** Business Logic Flaw (Negative Quantity)
*   **Endpoint:** `PUT /api/BasketItems/{id}`
*   **Impact:** High (Financial loss, inventory manipulation)

---

## 🚨 Step-by-Step Exploitation

### 1. Intercept the Request
We added a standard item to our basket and clicked the "+" button to increase the quantity. Burp Suite intercepted the subsequent request:
`PUT /api/BasketItems/1 HTTP/1.1`

### 2. Analyze the Payload
The JSON body sent to the server looked like this:

    {
      "quantity": 2
    }

### 3. The Attack
We changed the quantity from a positive integer to a massive negative integer:

    {
      "quantity": -100
    }

We forwarded the request to the server.

### 4. The Result
The server accepted the negative quantity without validation. When we refreshed the browser, the shopping cart total dropped to **-294.13¤**. The application essentially owes the attacker money.

---

## 🛡️ Remediation (How to Fix It)
1.  **Server-Side Validation:** Never trust the client. The server must validate that the `quantity` parameter is an integer greater than zero (e.g., `if quantity <= 0: reject_request`).
2.  **Business Logic Checks:** Implement checks to ensure that the total price of a basket can never drop below zero.
3.  **Limit Quantity:** Set an upper and lower bound on the allowed quantity per item (e.g., `1 <= quantity <= 10`).
