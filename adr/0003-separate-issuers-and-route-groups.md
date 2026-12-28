# Separate issuers, each with its own routes

**Status:** accepted, 26 December 2026

Each route group trusts exactly one issuer and audience:

| Routes | Accepts |
|---|---|
| `/v1/staff/**` | Staff tokens |
| `/v1/**` | Borrower tokens |
| `/internal/**` | Service tokens from allow-listed callers |

**Consequence:** a borrower token cannot reach a staff route, whatever roles it claims.
