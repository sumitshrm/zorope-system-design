# Only the gateway says what was paid

**Status:** accepted, 28 December 2026.

LMS saves an order before the gateway hears of it, with at most one open per loan. It then
asks the gateway for the result. The payment page returning, the app and staff are never proof.

- An order is for one day's amount. It expires after 30 minutes, or at midnight in India if sooner.
- Interest is counted to the day the gateway says the borrower paid, not the day we found out.
- Every payment is kept, even if it is late, short or a second one. Each counts once, by the
  gateway's payment ID.
- Orders are checked again for three days after they close, because gateways can report late.
- Repaying needs no consent, so withdrawing one never traps a borrower in a loan.

**Consequences**

- Nobody can mark a loan as paid. A bank transfer cannot be recorded until Phase 5.
- A real gateway adds a webhook in Phase 6. It only triggers the same check.
- The gateway must settle straight to the NBFC. The NBFC must confirm its account supports this.
