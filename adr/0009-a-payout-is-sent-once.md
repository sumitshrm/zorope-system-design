# A payout is sent once, and an unknown result is never a reason to send again

**Status:** accepted, 28 December 2026

LMS saves a payout before asking for it, and the database allows one unfinished or
successful payout per application. The payout's ID is the reference the bank sees.

- A timeout means **unknown**, not failed. LMS asks for the status with the same
  reference. Integration passes a reference to the bank once only.
- Only a failure the bank confirms allows a new attempt. That needs a maker and a
  checker, even when payouts are automatic.
- Payout release is a product setting, `MANUAL` or `AUTOMATIC`, starting as manual. The
  stricter of the application's version and the live version applies, so switching back
  to manual works at once.
- A failed payout goes back to `UNDER_REVIEW`, not to `APPROVED_FOR_PAYOUT` as first
  planned, so that two people always look at it. They can also ask for another bank
  account, which means signing again.

**Consequences**

- A payout the bank never confirms stays open until the bank answers. Finance sees it
  with its age and can only ask again. Operations needs a way to settle it with the bank.
- Each vendor used for real must accept our reference and find a payment by it.
- Automatic release needs a daily limit before it is used with real money.
