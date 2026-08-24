# Red Team Security Reflection

An OAuth authorization code should be short-lived and single-use so that an intercepted code has only a small window of opportunity and cannot be repeatedly exchanged for an access token. PKCE further protects the flow by binding the authorization request to a client-held code verifier, meaning that possession of a stolen authorization code alone is not sufficient to obtain a token. In the vulnerable `/validate` endpoint, the privilege escalation was caused by the line that used the client-controlled `req.body.user_id` to determine the requested identity instead of using the verified JWT claim `payload.sub`. Fixing an authentication flaw means correctly verifying who a user is, while fixing an authorization flaw means ensuring that an authenticated user can only access resources or perform actions they are permitted to use. In this lab, the SSO issue was an authorization/identity-validation flaw because the application accepted a valid student's JWT but trusted the attacker-controlled `user_id: 2` value to select the identity.

## Exact Vulnerable Logic

The original `/validate` implementation trusted:

```js
req.body.user_id

The corrected implementation derives the identity from the verified JWT:

id: payload.sub,
role: payload.role

This prevents a user with a valid student token from changing the identity by modifying the request body.