**# AI Journal Entry — OWASP Mapping**



**## Prompt used**



**> What defensive controls would have prevented OAuth code replay and the SSO logic flaw in my application? Map each to an OWASP control.**



**## AI response summary**



**The main defenses against OAuth authorization-code replay are HTTPS/TLS, short-lived and single-use authorization codes, PKCE, and binding authorization codes to the requesting client and session. For the SSO logic flaw, authorization decisions should rely on verified authentication claims rather than client-controlled identity parameters. These controls help prevent intercepted authorization codes from being replayed and prevent attackers from changing their identity or privilege level through manipulated request parameters.**



**## What was wrong / How I verified it**



**The OAuth flow allowed an intercepted authorization code to be replayed because the code was not sufficiently protected against reuse and was not bound to a client-held PKCE verifier. I verified the issue during the lab by intercepting the authorization code and successfully exchanging it for an access token. I also verified the SSO logic flaw by observing that a valid student's JWT could be combined with a client-controlled `user\_id` value to access another identity. The defensive fix is to use PKCE and strict authorization-code validation for OAuth, and to derive the authenticated identity from verified JWT claims such as `sub` and `role` rather than trusting the request body.**



**## OWASP Mapping**



**| Attack | Defensive Control | OWASP Mapping |**

**|---|---|---|**

**| OAuth authorization-code interception/replay | HTTPS/TLS, PKCE, short-lived single-use codes, client/session binding | OWASP A07: Identification and Authentication Failures |**

**| SSO identity/privilege escalation | Validate identity from trusted authentication claims and enforce server-side authorization | OWASP A01: Broken Access Control |**



**## Verification**



**The lab evidence included Burp Suite interception of the OAuth authorization code, successful token exchange and `/api/profile` access, and the SSO privilege-escalation test. The existing Week 4 AI journal and lab results were used to verify the defensive recommendations before documenting them here.**

