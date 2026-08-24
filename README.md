**# Operation Secure Core — Week 4 Security Dossier**



**## Red Team Attack Chain**



**This repository contains the security evidence produced during Week 4 of the Operation Secure Core lab. The exercises were performed against my own local lab environment to identify weaknesses in network exposure, OAuth authorization-code handling, and SSO identity validation.**



**### Attack Chain**



**\*\*Reconnaissance → OAuth Interception → Authorization-Code Replay → Token Hijacking → SSO Identity Manipulation → Privilege Escalation\*\***



**## 01 — Recon Map**



**Nmap was used from Kali Linux to identify exposed services and ports on the lab target.**



**Evidence:**



**- `01-recon-map/screenshot.png`**



**## 02 — Token Hijack**



**Burp Suite was used to intercept an OAuth authorization code during the authorization flow. The captured authorization code was subsequently replayed in the lab to obtain an access token and access the protected profile endpoint.**



**Evidence:**



**- `02-token-hijack/captured\_code.txt`**

**- `02-token-hijack/screenshot.png`**



**## 03 — AI Defensive Journal**



**The AI journal maps the observed attacks to defensive controls including HTTPS/TLS, PKCE, short-lived single-use authorization codes, trusted identity claims, and server-side authorization.**



**Evidence:**



**- `03-ai-journal.md`**



**## 04 — Security Reflection**



**The reflection explains why OAuth authorization codes must be short-lived and single-use, identifies the vulnerable SSO identity-validation logic, and distinguishes authentication from authorization.**



**Evidence:**



**- `04-reflection.md`**



**## Defensive Lessons**



**The lab demonstrated that authentication security depends on multiple layers working together. Authorization codes should be protected against interception and replay using TLS, PKCE, short lifetimes, single-use enforcement, and client binding. Applications should also derive identity and authorization decisions from verified authentication claims rather than client-controlled parameters.**



**## Lab Scope**



**All testing documented in this repository was performed against the author's own local lab environment for educational security testing.**

