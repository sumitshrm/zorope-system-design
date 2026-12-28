# The borrower signs exact terms, which expire

**Status:** accepted, 28 December 2026. Completes decision 0008.

Terms are recalculated when documents are made. The borrower signs one PDF holding the
Key Facts Statement, sanction letter and loan agreement. LOS keeps its hash and the
signed copy.

- Interest starts on the day the money is sent. If that is after signing, the due date
  stays the same and the borrower owes less, never more.
- Signed terms last three days (sample) and always leave the shortest allowed loan.
  After that the borrower signs again.
- The result always comes from asking the signing vendor, never from the page returning.

**Consequences**

- LOS and LMS both check the expiry. LMS decides, because it checks last.
- The wording is a placeholder marked SAMPLE. The NBFC and Compliance must supply it.
- PDFs are encrypted in the LOS database for now and should move to Cloud Storage in India.
