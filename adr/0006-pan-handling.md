# PAN is encrypted and stored only in Platform

**Status:** accepted, 28 December 2026

Platform encrypts PAN itself (AES-GCM) before saving it, and keeps a keyed hash to
spot the same PAN on two accounts. LOS never receives it: LOS asks Platform for a
check, and Platform adds the PAN and calls Integration. Everyone else sees a masked
value.

**Consequences**

- Finding, storing and verifying a PAN has its own consent, `PAN_LOOKUP`, because the
  profile notice covers only name and email.
- An application stays tied to the PAN it was checked with, even if the borrower
  enters another one later.
- Paid PAN calls are limited to five a day per customer.
- Platform checks consent at the same moment it makes a paid check.
- A PAN confirmed by one account is refused on another. Operations needs a way to help
  someone who changed their mobile number.
- Losing the key makes stored PANs unreadable. Production needs it in Cloud KMS or
  Secret Manager, with backup and rotation.
