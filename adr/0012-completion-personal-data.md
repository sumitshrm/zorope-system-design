# Aadhaar details, bank account and reference stay in Platform

**Status:** accepted, 28 December 2026. Extends decision 0006.

Platform encrypts them with the key used for PAN. LOS and LMS hold IDs and masked
values. For a payout, Platform adds the account number on the way to Integration.

- Never stored: the selfie, the Aadhaar photo and the full Aadhaar number. Only its last
  four digits are kept.
- `KYC`, `BANK_ACCOUNT` and `REFERENCE` each have their own consent, checked just before use.
- A payout does not check `BANK_ACCOUNT` again. The signed agreement names the account, so
  withdrawing consent later must not leave a payout half done.

**Consequences**

- Loan documents show the name, address and masked account, so LOS encrypts them.
- References are never contacted. Staff see the relation and a masked number.
- Compliance must confirm the consent wording and the basis for the payout.
