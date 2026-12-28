# Balances are worked out, and a loan closes only when the NBFC agrees

**Status:** accepted, 28 December 2026.

The ledger holds only money that moved. The database lets LMS add entries, never change or
delete them. What is owed is worked out from the signed terms, the ledger and a date.

- Payments go to charges, then interest, then principal, in order of payment date.
- Each payment is sent to the NBFC, which answers with its own balance.
- A loan closes when our balance and the NBFC's are both zero. The closing date is the payment date.
- If they differ, the loan stays open, no certificate is issued and finance sees both figures.

**Consequences**

- A payment found late needs no correction: the sums are simply done again.
- Overdue is worked out when read, so a missed daily run does no harm.
- A borrower who has paid in full owes nothing more while the NBFC catches up, but cannot get a
  new loan until it does.
- The NBFC must confirm day count, rounding and the order payments are applied.
