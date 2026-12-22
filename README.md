# Web Hacking Tutorial & Lab Notes

A practical learning journal for web application and API security. I use this repository to organize concepts, lab notes, and small experiments as I work toward a red-team career.

## Topics

- [Reconnaissance](./Reconnaissance/) — Mapping an authorized lab's web attack surface.
- [IDOR and access control](./IDOR/) — Studying object-level authorization and access-control behavior.
- [SQL injection](./SQL-Injection/) — Learning how unsafe query handling can expose application data.
- [Cross-site scripting](./XSS/) — Exploring how untrusted input can affect browser behavior.
- [Business logic](./Business-Logic/) — Testing assumptions in application workflows.

## How I use these notes

For each topic, I aim to explain the lab setup, the behavior I observed, the underlying security issue, and what would help prevent it. The goal is to show the reasoning and lessons learned, not just the final payload or command.

## Scope and ethics

Examples and experiments are for intentionally vulnerable applications, CTFs, systems I own, or assessments where I have explicit authorization. Do not use these techniques against systems outside that scope. I avoid publishing real credentials, customer data, or information that could identify an unrelated target.

## Related projects

- [Juice Shop API Exercises](https://github.com/Bli1-95CHIB/juice-shop-api-exploits)
- [WebSweep](https://github.com/Bli1-95CHIB/websweep)

This repository is a work in progress; topics and notes will grow as I continue learning.
