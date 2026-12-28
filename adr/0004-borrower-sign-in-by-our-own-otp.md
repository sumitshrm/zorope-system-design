# Borrowers sign in with our own OTP

**Status:** accepted, 26 December 2026

Borrowers register and sign in inside the app with a mobile number and OTP. Platform
creates and checks the codes and issues the tokens. Integration sends the SMS through
a vendor interface. Borrowers use no identity provider and have no password.

This replaces section B4 of the design document for borrowers. Staff still sign in
through a managed OpenID Connect provider.

| Rule | Value |
|---|---|
| Code | 6 digits, valid 5 minutes, works once, 5 tries |
| Requests per number | One every 30 seconds, 5 an hour |
| Requests overall | 1,000 an hour, configurable |
| Access token | 10 minutes |
| Session | 30 days; ends on sign-out or if a refresh token is used twice |

**Consequences**

- We own this security. It needs an independent review before real users.
- Someone who takes over a phone number can sign in. Higher-risk steps need a further check.
- Changing phone number has no flow yet.
- Round 2 needs per-address limits at Cloud Armor, the signing key in Secret Manager or
  KMS with a rotation plan, and an Indian SMS vendor with sender and template registration.
