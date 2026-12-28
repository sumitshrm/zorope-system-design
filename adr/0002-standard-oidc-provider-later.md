# Standard OpenID Connect, provider chosen later

**Status:** accepted, 26 December 2026. Applies to staff only since [0004](0004-borrower-sign-in-by-our-own-otp.md)

Apps use Authorization Code with PKCE in the system browser, with no vendor SDK. Keycloak is used locally. The provider for the test environment is still open (design document, Part E #17).

**Consequence:** local borrowers sign in with a password, so OTP is unproven until a provider is connected.
