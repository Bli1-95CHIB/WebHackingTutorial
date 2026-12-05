# Phase 1 & 2: Reconnaissance & Enumeration

This document outlines the methodology used to map the attack surface of the target (OWASP Juice Shop).

## 1. Active Reconnaissance (Probing)
We verified the target was alive and identified the underlying technologies.

*   **Tool used:** `httpx`
*   **Command:** `echo "http://172.25.48.1:3000" | httpx -silent -title -tech-detect`
*   **Finding:** Target is running an Angular application titled "OWASP Juice Shop".

## 2. Content Discovery (Fuzzing)
We used directory brute-forcing to find hidden files and directories.

*   **Tool used:** `ffuf`
*   **Wordlist:** `common.txt`
*   **Command:** `ffuf -w common.txt -u http://172.25.48.1:3000/FUZZ -mc 200,301,302 -fs 10017`
*   **WAF/Bypass Evasion:** We added `-t 5 -p 0.5` (slow threads, delay) and a custom `User-Agent` to bypass basic WAF blocks.
*   **Filtering:** We used `-fs 10017` to filter out the SPA (Single Page Application) catch-all response, revealing real directories.

## 3. The Loot (Sensitive Data Exposure)
Fuzzing revealed a hidden `/ftp` directory.

*   **Finding 1:** `/ftp/acquisitions.md` - Contained confidential company acquisition plans. 
*   **Finding 2:** `package.json.bak` - Blocked by a file extension filter (`.md` and `.pdf` only).
*   **Bypass Used:** Null Byte Injection (`%2500`). 
*   **Command:** `curl "http://172.25.48.1:3000/ftp/package.json.bak%2500.md"`
*   **Impact:** Downloaded the `package.json` file, which revealed outdated dependencies (e.g., `jsonwebtoken: ~0.8`), leading directly to the JWT `alg:none` vulnerability.
