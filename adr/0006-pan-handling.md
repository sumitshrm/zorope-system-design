# PAN is encrypted and stored only in Platform

**Status:** accepted, 28 December 2026

Platform encrypts PAN itself (AES-GCM) before saving it, and keeps a keyed hash to
spot the same PAN on two accounts. LOS never receives it: LOS asks Platform for a
check, and Platform adds the PAN and calls Integration. Everyone else sees a masked
value.

**Consequences**

- Platform checks consent at the same moment it makes a paid check.
- A PAN confirmed by one account is refused on another. Operations needs a way to help
  someone who changed their mobile number.
- Losing the key makes stored PANs unreadable. Production needs it in Cloud KMS or
  Secret Manager, with backup and rotation.
