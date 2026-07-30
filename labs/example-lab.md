# Example lab template

Title: Example: Simple web XSS lab
Date: 2026-07-30
Course: Web Application Security (example)

## Objective
A short one-line objective describing what this lab demonstrates (e.g., "Understand reflected XSS and how to mitigate it").

## Environment
- OS: Kali Linux (attacker) and Ubuntu 20.04 (target) in VMs
- Tools: Burp Suite Community / curl / browser
- Target app: vulnerable-app v1.0 (local VM)

## Pre-requisites
- Snapshot your VM before starting
- Use an isolated network or host-only adapters

## Steps
1. Start the target VM and the attacker VM.
2. Open the vulnerable app in the browser.
3. Interact with the input field and observe behavior.

## Commands / Requests
```
# example curl request
curl -i "http://target.local/search?q=<script>alert(1)</script>"
```

## Evidence / Output
- Paste relevant output or screenshots here.

## Result
- What happened, what did you observe?

## Lessons learned
- Short bullet points about mitigation, detection, and references.

## References
- Link to course slides, OWASP, or blog posts

---

Ethics & safety: Always perform labs in legal, isolated environments (VMs, CTF platforms, or systems you own). Do not reuse these techniques against systems without explicit permission.
