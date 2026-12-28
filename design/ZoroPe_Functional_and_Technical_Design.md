# ZoroPe Short-Term Loan: Functional and Technical Design

**Version:** 0.4 (draft for review, with the agreed high-level system design)  
**Date:** 26 December 2026  
**Reviewers:** Operations Head, Technology team, Compliance, NBFC partner

| Part | Contents | Main audience |
|---|---|---|
| A | Functional design: journey, operations, business rules | Operations, business analysts |
| B | Technical design: architecture, integrations, data, execution plan | Engineering |
| C | Loan Origination System (LOS) | Engineering, Operations |
| D | Loan Management System (LMS) | Engineering, Operations |
| E | Open decisions and sign-off | Everyone |

> Items marked **[OPEN]** are not yet decided. Values marked **(sample)** are placeholders. Regulatory points are a working summary, not legal advice, and need confirmation by Compliance and the NBFC.

---

# Part A: Functional Design

## A1. Product summary

ZoroPe offers small, short-term personal loans through a mobile app, in partnership with an NBFC. Operations staff use a web admin portal. A borrower website is out of scope for now. The new platform replaces the vendor software used today.

| Item | Rule |
|---|---|
| Loan type | Single repayment (principal and interest paid together) |
| Loan amount | Fixed monthly income × a set percentage **[OPEN: percentage, minimum and maximum]** |
| Tenure | Set by the next salary date; 7 to 40 days |
| Interest | 1% per day, simple, on the principal |
| Processing fee | 10% of the sanctioned amount plus 18% GST on the fee, deducted before payout |
| Eligibility | Salaried, salary ₹20,000 or more, serviceable pincode |
| Lender of record | NBFC (prototype: USB Financial Corporation) |
| ZoroPe's role | Lending Service Provider (LSP): app, onboarding, servicing, follow-up |
| Official loan books | NBFC. ZoroPe keeps a servicing copy and reconciles it |

## A2. Who is involved

| Party | Responsibility |
|---|---|
| Borrower | Applies, consents, signs, repays |
| ZoroPe | Runs the app, collects data, supports and follows up |
| NBFC | Approves credit policy, lends, holds official records, reports to the regulator and credit bureaus |
| Vendors | Identity checks, bank statements, credit report, e-signature, messaging, payments |

## A3. Worked example

Sanctioned ₹50,000. Fee ₹5,000 plus GST ₹900, so the borrower receives **₹44,100**. Interest is on the sanctioned amount.

| Repaid after | Interest | Total repayable | Approximate APR |
|---|---|---|---|
| 2 days | ₹1,000 | ₹51,000 | 2,855% |
| 7 days | ₹3,500 | ₹53,500 | 1,111% |
| 30 days | ₹15,000 | ₹65,000 | 577% |
| 40 days | ₹20,000 | ₹70,000 | 536% |

APR is (fee + GST + interest) ÷ amount received × 365 ÷ days. The KFS APR is based on the scheduled tenure; the NBFC must confirm the method. Rates at this level need explicit NBFC, compliance and business sign-off.

### Current operation and target

The deck reports about 1,700 leads and 92 disbursed loans since 1 December. The target is money in the account in about 10 minutes.

| Step | Today | Target |
|---|---|---|
| Pincode | Checked after the bureau pull | Checked first |
| Vendor failure | One vendor per API | Second vendor takes over |
| Underwriting | Maker and checker review every file | Rules approve clean files; people handle exceptions |
| Loan entry | LMS entry before payout | LMS entry after successful payout |
| Payout | Bank portal upload with OTP | API payout |
| UTR | Entered manually or in bulk | Returned by API |
| Collection | Borrower pays manually | eNACH, with app payment as backup |
| Closure | Updated by hand | Automatic |

## A4. User journey

| # | Stage | Borrower | System and rules | If it fails |
|---|---|---|---|---|
| 1 | Lead and sign in | Comes from an ad, accepts terms, enters OTP, confirms PAN (new users give name) | Takes location, **checks pincode before any paid call**, fetches PAN from mobile number | Unserviceable pincode stops; wrong PAN can be changed |
| 2 | Bureau and income | Confirms details, adds email, employment type, salary and salary date | Pulls bureau and applies reject rules; salaried only, ₹20,000 or more | Reject |
| 3 | Bank statement | Selects bank and account, approves consent | Account Aggregator; reads salary amount and date | Retry or upload statement for analysis |
| 4 | Offer | Checks amount, fee, GST, amount received, due date and repayment, then accepts | Sets limit and due date; must also show APR and penal charge | Reject if not eligible |
| 5 | KYC | Selfie, then Aadhaar through DigiLocker | Face match with Aadhaar photo | Retake, then reject or review **[OPEN]** |
| 6 | Agreement and bank | E-signs KFS, agreement and sanction letter; gives two references; adds account | Penny drop, then eNACH mandate | Correct and sign again; manual repayment while eNACH is off |
| 7 | Approval and payout | Waits | Auto approval if all rules pass, else maker then checker; payout from NBFC account; UTR saved | Exception queue |
| 8 | Repayment and closure | Pays in app, or eNACH debits | Matches payment, closes loan, sends no-dues certificate | Overdue process |

The order of e-sign, references and bank account differs between the call and the current web journey **[OPEN]**. Email verification appears on the current web journey only **[OPEN]**.

### Bureau reject rules

| Check | Reject when |
|---|---|
| Credit score | Below 600 |
| Suit filed or written off | Any such loan |
| Days past due / recent history | "More than 7 in 3 months" **[OPEN: count of what?]** |
| Second threshold | "More than 60" **[OPEN: which field and period?]** |

Existing EMIs are not deducted from income for now. All borrowers get the same interest rate.

### Due date
The due date follows the next salary date, within 7 to 40 days. **[OPEN: same day or the day after]** Example: salary received 28 December gives a due date around 28 January. If the next salary is under 7 days away, the proposal is to use the following one.

## A5. Loan and application statuses

| Application status | Meaning |
|---|---|
| Draft | Started, not complete |
| In review | Waiting for automated or manual decision |
| Approved | Offer available |
| Rejected | Not eligible |
| Signed | Agreement signed |
| Under review | With maker or checker |
| Disbursing | Payout requested |
| Expired | Not completed within the validity period **[OPEN]** |

| Loan status | Meaning |
|---|---|
| Active | Money received by borrower |
| Overdue | Past due date and unpaid |
| Closed | Fully paid |
| Cancelled | Exited during cooling-off, or payout failed |

## A6. Business rules

**Interest**
- Interest = principal × 1% × number of days used.
- Interest starts the day money is sent. Days used = repayment date minus disbursal date (proposed).
- No minimum interest period and no foreclosure charge.
- After the due date, 1% a day continues and a penal charge is added.
- **[OPEN]** Is there a cap, or a date when interest stops?

**Partial payment**
- **[OPEN]** Allocation order proposed by the NBFC, for example charges, then interest, then principal.
- **[OPEN]** Whether later interest is calculated on the reduced principal.

**Cooling-off**
- The borrower can exit for a period set by the NBFC, at least one day.
- They repay principal plus proportionate cost. A one-time processing fee may be retained only if disclosed in the KFS.
- Example, exit after 1 day on ₹50,000: ₹50,500.
- The deck does not mention cooling-off; it must be added to the flow.

**Penal charges**
- Shown in the KFS before signing. Kept separate from interest, with no interest charged on them.
- **[OPEN]** Rate, cap and whether GST applies.

## A7. Backend operations

| Operation | What the team does | Frequency | Owner |
|---|---|---|---|
| Lead follow-up | Call leads from inside LOS (recorded, with notice to the person) | Daily | Sales |
| Application review | Maker then checker on exceptions; today, on every file | Continuous | Credit operations |
| Disbursal monitoring | Follow up pending or failed payouts | Several times a day | Operations |
| Repayment monitoring | Resolve paid-but-not-updated cases | Several times a day | Operations |
| Reconciliation | Clear mismatches between NBFC, bank, gateway and ZoroPe | Daily | Finance operations |
| Collections | Remind and follow up overdue loans | Daily | Collections |
| Grievances | Log, respond, escalate | Continuous | Grievance officer |
| Product changes | Propose and approve rate, fee or rule changes | As needed | Product and Risk |
| Reporting | Send data to NBFC; track disputes | Daily to monthly | Operations |

### Overdue handling (sample policy)

| Days past due | Action |
|---|---|
| 1 to 3 | App, SMS and WhatsApp reminders |
| 4 to 15 | Phone follow-up |
| 16 to 30 | Senior follow-up, repayment discussion |
| Over 30 | Handle as per NBFC policy |

The deck contacts the borrower first and then references. **[OPEN: Compliance must confirm what a reference may be contacted for.]** Contact respectfully, between 8 am and 7 pm. No threats or public shaming. Tell the borrower which recovery agent will contact them.

### Reconciliation

| Compare | Catches |
|---|---|
| Disbursals: ZoroPe, NBFC, bank | Money sent but loan not active, or the reverse |
| Repayments: gateway, NBFC, ZoroPe | Paid but not credited, duplicates |
| Balances and status | Interest differences, loan closed on one side only |
| Fees and revenue share (monthly) | Short or wrong payouts |

The NBFC record is official. Each mismatch gets an owner, age and resolution note. Corrections are added as new entries, never by overwriting history.

### Approval controls
Product and pricing changes, waivers, refunds and manual loan corrections need two people: one proposes, another approves.

## A8. Compliance checklist

- [ ] APR, all fees and penal charges shown in the offer and KFS
- [ ] KFS and signed agreement shared with the borrower
- [ ] Cooling-off exit available in the app
- [ ] Disbursal and repayment flow directly between borrower and NBFC
- [ ] Explicit, specific, revocable consent, with records
- [ ] Borrower data stored on servers in India
- [ ] No biometric data stored unless the law allows
- [ ] Nodal grievance officer shown in the app and KFS
- [ ] App reported by the NBFC to RBI
- [ ] Every loan reported to credit bureaus, whatever its tenure
- [ ] Data protection obligations (DPDP) assessed
- [ ] Remove "we never share your data with third parties" unless it is accurate

---

# Part B: Technical Design (high level)

Low-level design (database tables, APIs and events) will follow separately.

## B1. Services

| Service | Owns |
|---|---|
| **Platform** | Customer profile, consent, product configuration, rules, notifications, audit |
| **LOS** | Leads, application, workflow, decision, offer, documents, maker-checker |
| **LMS** | Loans, charges, disbursal, repayment, ledger, reconciliation, collections |
| **Integration** | Vendor interfaces, mocks, failover, vendor callbacks |

LOS and LMS are generic. Product behaviour comes from configuration. Payments may become its own service later if load or team size calls for it.

## B2. Architecture

```mermaid
flowchart TB
  M[Borrower mobile app] --> LB[Load balancer and Cloud Armor]
  A[Admin web portal] --> LB
  ID[Managed identity provider] -. tokens .-> M
  ID -. tokens .-> A
  LB --> P[Platform]
  LB --> LOS
  LB --> LMS
  LOS --> P
  LOS --> LMS
  LOS --> I[Integration]
  LMS --> I
  I --> V[NBFC and vendors]
```

Services also exchange messages asynchronously.

## B3. Technology and Google Cloud

| Area | Choice |
|---|---|
| Backend | Java 21, Spring Boot |
| Mobile | React Native |
| Admin portal | React |
| Compute | Cloud Run |
| Database | Cloud SQL for PostgreSQL, highly available, separate database per service |
| Messaging and jobs | Pub/Sub, Cloud Scheduler, Cloud Run jobs |
| Files | Cloud Storage |
| Secrets and keys | Secret Manager, Cloud KMS |
| Monitoring | Cloud Logging and Monitoring |
| Region | Mumbai, disaster recovery in Delhi |

## B4. Security

- A managed OAuth2 and OpenID Connect provider. Auth0 is the leading candidate, **[OPEN]** subject to written confirmation of: borrower data stored in India, Authorization Code with PKCE, OTP through an Indian SMS vendor, staff MFA and roles, and pricing.
- Services validate standard tokens, to keep the provider replaceable.
- Service-to-service calls use Google IAM service accounts.
- Staff roles: sales, maker, checker, finance, collections, admin. A maker cannot approve their own file.
- Encryption in transit and at rest, masked PAN and Aadhaar, verified vendor callbacks, no personal data in logs, audit of sensitive actions.

## B5. Configuration and rules

Managed in the admin portal: products, limits, pricing, workflow steps, rules, reminders and vendor priority.

- Changes go through draft, simulation, approval by a second person, then publication as a new version.
- Existing loans keep the terms they accepted.
- Rules use a fixed list of facts and operators. Any reject wins, then manual review, otherwise pass. Missing data goes to review.
- A new kind of data point or calculation still needs development.

## B6. Vendor interfaces and mocks

- Every vendor sits behind an interface, with a mock first and a real adapter later, chosen by configuration.
- Mocks cover success, rejection, timeout and late responses, and are blocked in production.
- The same tests run against mock and real adapters.
- Read calls can fail over automatically. Payouts and e-sign move to another vendor only after the first attempt is confirmed failed.
- A payout with an unknown result is checked, never blindly resent. If money is sent but the loan is not created, it is retried and operations are alerted.

## B7. Integration sequence by stage

Vendor operations are described generically. Exact endpoints come from each vendor's and the NBFC's API documents.

| Seq | Stage | Call | Provider | Mode | On failure |
|---|---|---|---|---|---|
| 1 | Sign in | Send OTP | SMS gateway | Sync | Second provider |
| 2 | Sign in | Location to pincode, check serviceability | Geocoding and internal list | Sync | Ask for pincode |
| 3 | Sign in | Fetch PAN and name from mobile | Smarthauth | Sync | Manual PAN entry and verification |
| 4 | Bureau | Pull report, apply reject rules | Credit bureau | Async | Second vendor |
| 5 | Details | Email verification | Email service | Async | Resend |
| 6 | Bank data | Consent and statement | Ignosis AA (screens show Saafe) | Redirect and callback | Refresh, new link, upload |
| 7 | Bank data | Analyse uploaded statement | Ignosis BSA | Async | Second vendor |
| 8 | Offer | Limit, due date, charges, APR | Internal | Sync | Retry |
| 9 | KYC | Authorise and fetch Aadhaar | DigiLocker | Redirect and callback | Retry |
| 10 | KYC | Liveness and face match | KYC vendor | Sync | Retake, then review |
| 11 | Agreement | Generate documents, e-sign | eSign vendor **[OPEN: name]** | Redirect and callback | Resume |
| 12 | Bank details | Penny drop | Verification vendor | Sync | Correct details |
| 13 | Mandate | Register eNACH (off today) | NACH provider | Async | Manual repayment |
| 14 | Payout | Request payout, get UTR | NBFC account bank API | Async | Check status before any resend |
| 15 | After payout | Create loan record | ZoroPe and NBFC LMS | Async | Retry with same key |
| 16 | Active loan | Status and amount due | NBFC | Sync and daily file | Show last known with time |
| 17 | Repayment | Collect by app or eNACH | Gateway, NACH | Webhook | Status check |
| 18 | Repayment | Post payment, close loan | NBFC | Async | Queue and retry |
| 19 | Operations | Messages and recorded calls | SMS, WhatsApp, push, telephony | Async | Fallback channel |
| 20 | Operations | Reconcile on UTR | NBFC, bank, gateway | Daily batch | Alert finance |

### Origination sequence

```mermaid
sequenceDiagram
  participant App
  participant ZP as ZoroPe
  participant V as Vendors
  participant N as NBFC
  App->>ZP: Sign in, details, consent
  ZP->>V: OTP, PAN, bureau, bank data
  ZP->>ZP: Run rules
  ZP-->>App: Offer with APR
  App->>ZP: Accept, selfie, KYC
  ZP->>V: Face match, DigiLocker, e-sign
  ZP->>V: Verify bank account
  ZP->>ZP: Auto approval or maker-checker
  ZP->>N: Request payout
  N-->>ZP: Status and UTR
  ZP->>N: Create loan record
  ZP-->>App: Money sent
```

### Repayment sequence

```mermaid
sequenceDiagram
  participant App
  participant ZP as ZoroPe
  participant PG as Gateway
  participant N as NBFC
  App->>ZP: Get amount due
  ZP->>N: Loan status
  ZP-->>App: Breakdown
  App->>ZP: Pay
  ZP->>PG: Create order (settles to NBFC)
  App->>PG: Complete payment
  PG-->>ZP: Webhook
  ZP->>N: Post repayment
  N-->>ZP: Balance and closure
  ZP-->>App: Receipt
```

## B8. Execution plan

| Phase | Scope | Exit criteria |
|---|---|---|
| 0. Alignment | Decisions, NBFC documents, identity provider, vendors, current vendor contract | Part E signed off |
| 1. Foundation | Cloud setup, pipeline, sign-in, consent, roles, audit | Secure sign-in in test |
| 2. LOS with mocks | Product configuration, workflow, rules, mocked vendors | Application gets a decision |
| 3. Agreement and payout | KFS, e-sign, approval, payout, loan creation | Mock and sandbox loan disbursed once only |
| 4. Repayment | Amount due, payment, closure, cooling-off, ledger | Loan closes and books match |
| 5. Operations | Reconciliation, collections, reminders, reports | Daily work runs from the portal |
| 6. Real integrations and testing | Vendor adapters, security test, NBFC audit | Sign-offs complete |
| 7. Pilot and cutover | New loans on the new system | Pilot reconciles cleanly |

Vendor onboarding starts in Phase 0, and real adapters are added as sandbox access arrives.

## B9. Moving off the current vendor software

1. Pilot new loans only on the new system.
2. Move all new applications once reconciliation is clean.
3. Let open loans finish in the old system.
4. Migrate customer history and long-overdue loans.

During this period operations use both systems, and repeat borrowers must be checked for open loans in both. Confirm data export, notice period and access duration in the current vendor contract.

# Part C: Loan Origination System (LOS)

## C1. What it does

LOS takes a person from a lead to an approved, paid-out application. It also covers lead tracking, recorded calls and maker-checker review. It ends when the payout succeeds and LMS creates the loan.

| It does | It does not |
|---|---|
| Create and track applications | Calculate interest on live loans |
| Run the product's steps in order | Collect repayments |
| Call verifications through Integrations | Hold vendor-specific logic |
| Get a decision and build the offer | Define product rules |
| Capture acceptance, KFS and e-sign | Move money |

## C2. How it works

1. Borrower starts an application. LOS pins the current product version.
2. LOS reads the workflow list from that version and creates one row per step.
3. Each step is submitted, validated and marked passed, failed, pending or sent for review.
4. At the DECISION step, the rule engine returns approve, reject or review, with a limit and reasons.
5. LOS builds the offer and KFS, and records exactly what was accepted.
6. After e-sign, bank verification and mandate, rules approve clean files; others go to maker and then checker.
7. LOS asks LMS to disburse. On success, LMS creates the loan, once only.

## C3. Design

The workflow is a configurable list of steps. A new product reuses existing steps; only a new kind of check needs development.

### Application states

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> IN_REVIEW
  IN_REVIEW --> APPROVED
  IN_REVIEW --> REJECTED
  APPROVED --> ACCEPTED
  ACCEPTED --> SIGNED
  SIGNED --> UNDER_REVIEW: exception
  SIGNED --> APPROVED_FOR_PAYOUT: rules pass
  UNDER_REVIEW --> APPROVED_FOR_PAYOUT
  UNDER_REVIEW --> REJECTED
  APPROVED_FOR_PAYOUT --> DISBURSING
  DISBURSING --> APPROVED_FOR_PAYOUT: payout failed
  DISBURSING --> HANDED_OVER: UTR received
  DRAFT --> EXPIRED
  APPROVED --> EXPIRED
  APPROVED --> REJECTED: verification fails
```

### Key behaviour
- **Resume:** the app reopens at the current step.
- **Duplicates:** one open application per customer per product.
- **Slow vendors:** step stays PENDING until a callback or status check.
- **Staleness:** verifications and offers expire; validity periods are **[OPEN]**.
- **Manual review:** reviewer sees results and reason codes; every action is audited.

---

# Part D: Loan Management System (LMS)

## D1. What it does

LMS follows a loan from disbursal to closure. The NBFC's books are official, so ZoroPe's LMS is a **servicing copy**.

| It does | It does not |
|---|---|
| Hold loan status and dues | Onboard borrowers |
| Show amount due today | Override NBFC figures |
| Start repayments and cooling-off exits | Hold borrower money |
| Track overdue and collections | Decide eligibility |
| Apply reconciliation corrections | Talk to vendors directly |

## D2. How it works

1. **Create:** receives the loan creation request only after a successful payout, with UTR and disbursal date.
2. **Activate:** saves the loan as ACTIVE with its due date and dues schedule.
3. **Daily run:** calculates interest, marks overdue loans, applies penal charges and raises reminder events.
4. **Amount due:** uses the NBFC figure where available and compares it with its own calculation.
5. **Repayment:** the payment is confirmed, LMS allocates it, posts to NBFC and updates balances.
6. **Close:** when the NBFC confirms zero balance, issues the no-dues certificate.

If a payment is confirmed but the NBFC has not yet updated, show "Payment received, closure in progress" and stop reminders. Count the payment date, not the posting date, subject to NBFC agreement.

## D3. Design

The loan calculation is pluggable: flat daily interest first, with others such as EMI added without changing the rest of the LMS.

### Loan states

```mermaid
stateDiagram-v2
  [*] --> ACTIVE
  ACTIVE --> OVERDUE
  ACTIVE --> CLOSED
  ACTIVE --> CANCELLED: cooling-off exit paid
  OVERDUE --> CLOSED
```

### Key behaviour
- **Calculate on demand** from principal, payments and date. Stored daily figures are for reporting.
- **Safe reruns:** the daily job can run twice without double charging.
- **Locking:** only one repayment is processed per loan at a time.
- **Corrections:** new entries with a reason and maker-checker approval.

## D4. LOS to LMS handover

> Changed by decision 0010: LMS creates the loan together with the confirmed payout.

```mermaid
sequenceDiagram
  participant LOS
  participant PL as LMS disbursal
  participant N as NBFC
  participant LMS
  LOS->>PL: Request disbursal
  PL->>N: payout
  N-->>PL: success and UTR
  PL-->>LOS: Disbursal confirmed
  LOS->>LMS: Create loan
  LMS-->>LOS: Loan active
```

A repeated request returns the existing payout or loan. If money is sent but loan creation fails, it is retried and raised in reconciliation.

---

# Part E: Open Decisions and Sign-off

| # | Question | Owner |
|---|---|---|
| 1 | What can be exported from the current vendor system, and on what notice? | Technology, Business |
| 2 | Is the pricing (536% to 2,855% APR in the example) approved? | Business, NBFC, Compliance |
| 3 | Loan limit percentage, minimum and maximum | Risk |
| 4 | Bureau rules: what do "7 in 3 months" and "60" measure? | Risk |
| 5 | Due date: salary date or the day after; handling under 7 days | Product, Operations |
| 6 | Penal charge rate, cap, GST; when interest stops | NBFC, Compliance |
| 7 | Day count, rounding, partial payment and allocation | NBFC |
| 8 | Cooling-off period and fee retention | NBFC |
| 9 | Face match pass mark and manual review | Risk, Operations |
| 10 | Correct e-sign vendor (eMudhra or another) | Operations |
| 11 | Does the NBFC account allow API payout? | Technology, NBFC |
| 12 | Order of e-sign, references and bank account; keep email verification? | Operations |
| 13 | Remove the self-employed option from the current web screen? | Product |
| 14 | What may references be contacted for? | Compliance |
| 15 | Account Aggregator consent duration; role of "Synoriq RnD" | Compliance, Technology |
| 16 | Limits on repeat and back-to-back loans | Risk |
| 17 | Can the identity provider keep data in India and meet the needs in B4? | Technology, Compliance |

| Sign-off | Name | Date |
|---|---|---|
| Operations Head | | |
| Technology Lead | | |
| Compliance | | |
| NBFC representative | | |

## References

- RBI (Digital Lending) Directions, 2025: https://www.rbi.org.in/Scripts/FS_Notification.aspx?Id=12848
- Check for later consolidated RBI directions that apply to NBFCs before sign-off.