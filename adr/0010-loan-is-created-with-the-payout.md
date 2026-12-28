# LMS creates the loan in the same transaction as the confirmed payout

**Status:** accepted, 28 December 2026. Changes section D4 of the design.

D4 had LOS ask LMS to create the loan in a second call after the payout. A crash between
the two would leave money sent and no loan. LMS owns the payout, so it now saves the
bank's reference (UTR) and the loan together.

**Consequences**

- LOS sends the signed terms once, with the payout request. LMS recalculates them and
  refuses a mismatch.
- Recording the loan with the NBFC is separate. It is repeated with the loan's ID as the
  key until it works, and finance can see loans that are not recorded yet.
