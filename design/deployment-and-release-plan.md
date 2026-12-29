# ZoroPe: Deployment, CI/CD and Release Plan

**Version:** 0.2, draft for review. **Date:** 30 December 2026. SIT, UAT and PROD are not built yet.
**[OPEN]** marks a decision needed. **(proposed)** marks a value to confirm.

## 1. Summary

- Three environments on Google Cloud: **SIT**, **UAT** and **PROD**, each in its own project in Mumbai.
- SIT runs on mock vendors and also hosts demos, with the borrower app in a browser.
- Each version is built once. The same container image moves SIT → UAT → PROD, and only its settings change.
- SIT deploys automatically. UAT needs a release candidate. PROD needs sign-offs and a second person's approval.

## 2. Resolve these first

1. **App stores do not allow this loan product as designed.** This affects the PROD mobile launch, not SIT or UAT.
   - Google Play bans personal loans that must be repaid in full within 60 days. Our tenure is 7 to 40 days.
   - Apple has the same 60-day rule and also caps APR at 36%, including fees. Our examples start at 536%.
   - Choices: change the product, launch as a web app, or get a written exception. A web app avoids store review, not RBI rules. **[OPEN: Business, Compliance]**
2. **GitHub plan.** Protecting `main` on private repositories needs a paid plan. Move the repositories to a GitHub organisation on the Team plan (proposed).
3. **Google Cloud.** We need an organisation, a billing account and a domain name.

## 3. Environments

**SIT: integration testing and demos**
- Vendors: all mocks. Data: made-up people only.
- Deploys on every merge to `main`. A demo freeze switch pauses deployments.
- Borrower app: browser, plus an internal Android build.

**UAT: business acceptance**
- Vendors: real vendor sandboxes. A mock is allowed only where no sandbox exists yet, and is listed in the release notes.
- Data: made-up or vendor test data, never a copy of PROD.
- Same design as PROD but smaller. Deploys only release candidates.

**PROD: real borrowers and money**
- Vendors: real only. The existing `MockAdapterGuard` stops Integration from starting if any mock is present.
- Highly available, with backups, alerts and restricted access.

**DEVELOPMENT: quick trials and early demos (exists)**
- One container with mock vendors and mock staff sign-in, published from a developer's Mac. Made-up data only.
- It is outside the release path: nothing is promoted from it, and its mock sign-in must never reach SIT, UAT or PROD.
- SIT reuses its browser version of the borrower app and its browser loan test.

Local development on a Mac stays as it is today.

## 4. Google Cloud infrastructure

### Projects
- `zorope-cicd`: images, Java packages, deployment pipelines and Terraform state.
- `zorope-sit`, `zorope-uat`, `zorope-prod`: one per environment, with separate access, secrets, networks and budgets.
- Primary region `asia-south1` (Mumbai). Disaster recovery in `asia-south2` (Delhi).

### Request path

```mermaid
flowchart LR
  U[Borrower and staff browsers, mobile app] --> LB[Load balancer + Cloud Armor]
  LB --> W[Cloud Run: admin and borrower web]
  LB --> S[Cloud Run: Platform, LOS, LMS]
  S --> I[Cloud Run: Integration]
  S --> DB[(Cloud SQL)]
  I --> DB
  I --> N[Cloud NAT, fixed IP] --> V[Vendors and NBFC]
  P[Pub/Sub and Scheduler] --> S
  P --> I
```

### Services used
- **Cloud Run:** Platform, LOS, LMS, Integration, admin web and borrower web, each with its own service account.
- **Cloud Run jobs:** database migrations, run before each deployment.
- **Cloud SQL for PostgreSQL 18:** one instance per environment, four databases, private IP only.
- **Regional external Application Load Balancer:** HTTPS entry point. Regional, so traffic is decrypted in India.
- **Cloud Armor:** rate limits per address, especially on OTP routes, and common attack rules.
- **Cloud DNS and Certificate Manager:** domain names and certificates.
- **VPC, Direct VPC egress and Cloud NAT:** private database access and a fixed outgoing IP for vendors to allow-list.
- **Pub/Sub:** audit events, with a dead-letter topic and storage restricted to India.
- **Cloud Scheduler:** the seven follow-up jobs that `run_local.py` runs each minute today.
- **Secret Manager:** database passwords, OTP secret, vendor credentials, signing key, PAN key and document key.
- **Cloud KMS:** encryption keys for secrets, database and files.
- **Cloud Storage:** Terraform state now; signed loan documents later (decision 0011).
- **Artifact Registry:** container images and the `zorope-java-commons` Maven packages, with vulnerability scanning.
- **Cloud Deploy:** promotion, approval, gradual rollout and rollback.
- **Binary Authorization:** PROD runs only images built by our pipeline.
- **Cloud Logging, Monitoring, Trace and Error Reporting:** logs kept in Mumbai, dashboards and alerts.
- **IAM, Workload Identity Federation and Cloud Audit Logs:** no downloaded keys, and a record of admin actions.

Not proposed now: Kubernetes, Redis or a separate API gateway. Nothing in the current design needs them.

### Size (proposed starting point)
- **SIT:** small single-zone database. Services may scale to zero, except Integration: exactly one instance, because mock KYC and signing sessions live in memory. Warm all services before a demo.
- **UAT:** small single-zone database, daily backups. Switch to high availability for load and failover tests.
- **PROD:** highly available database, point-in-time recovery and a read replica in Delhi. At least two instances of each service.
- **Cost:** price this in the Google Cloud calculator before approval. The PROD database, its replica and always-on instances are likely to be the main costs. Set budget alerts per project.

### Network and access rules
- Only the load balancer is public. It sends `/v1/**` to services and never exposes `/internal/**`.
- Integration has no public route in UAT or PROD. SIT exposes only its `/mock/**` pages.
- Web and API share one address per app, so no cross-origin access is needed.
- Staff sign in with MFA. Nobody has standing write access to PROD; emergency access is time-limited and logged.
- All infrastructure is Terraform in `zorope-infra`. No manual console changes in UAT or PROD.

### Recovery targets for PROD (proposed) **[OPEN]**
- Lose no more than 5 minutes of data; restore service within 4 hours if Mumbai is lost.
- Test a database restore before go-live, then every quarter.
- Back up the PAN and document keys separately. Losing them makes stored data unreadable.

## 5. SIT demo in a browser

- Addresses (proposed): `app.sit.<domain>` for the borrower and `admin.sit.<domain>` for staff.
- The borrower app already has a browser version, made from the same code and tested in Chrome. Safari still needs testing.
- **OTP:** the SMS mock writes to a local file, which will not work in the cloud. Add a SIT-only staff screen showing recent codes. Outsiders then cannot sign in without a staff member.
- Show a "DEMO, no real money" banner, block search engines, and never accept real PAN or Aadhaar details.
- Add a demo reset that reloads the sample people and loans.
- The browser demo does not prove phone behaviour. Test each release on real phones too.

## 6. CI: checks on every pull request

- Build and run all tests, including API contract and security tests.
- Check types and build both web apps.
- Scan for leaked secrets, vulnerable packages, insecure code and unsafe container images.
- Check that Terraform is valid and show its planned changes.
- Merge needs passing checks and one review. Money, security and migration changes need a named owner's review.

On merge to `main`, GitHub Actions builds one image, records its contents, signs it, stores it in Artifact Registry and deploys it to SIT. It signs in to Google with short-lived tokens. Automated journey and repayment checks, adapted from `zorope-infra`, then run against SIT.

## 7. CD: moving between environments

- One Cloud Deploy pipeline for each of the six deployable parts. Borrower web goes to SIT only, unless section 2 changes that.
- A **release manifest** in `zorope-infra` lists the exact image of every part that was tested together. UAT and PROD deploy from it.
- Web apps read their addresses at start-up, so the same build works everywhere.
- Order: migrations, Integration, Platform, LMS, LOS, then web apps. APIs must work with the previous version during rollout.
- PROD approval happens in Cloud Deploy. GitHub offers required deployment reviewers for private repositories only on its Enterprise plan.

## 8. Release process

**Cycle:** every two weeks (proposed). PROD releases Tuesday to Thursday morning, never before a holiday.

1. **Plan:** agree scope, acceptance criteria, and risk or compliance impact.
2. **Build:** short branches, pull request, review, merge. Unfinished work stays switched off.
3. **SIT:** automatic deployment and regression checks. QA confirms each story.
4. **Release candidate:** freeze the manifest as, for example, `2027.02.0-rc.1`. Only fixes go in after this.
5. **UAT:** Operations, Finance and Risk run agreed scenarios. Security and load tests run when relevant. A fix creates `rc.2` and repeats the affected tests.
6. **Go/no-go:** check the list below and record the sign-offs.
7. **PROD:** back up, migrate, then send 10%, 50% and 100% of traffic to the new version, checking health at each step.
8. **Verify:** smoke tests, one controlled low-value loan when payout or repayment changed, and reconciliation the next day.
9. **Close:** tag `2027.02.0`, publish release notes and review any problems.

**Go/no-go checklist**
- [ ] All tests passed on the exact images being released
- [ ] No open critical or high defects or vulnerabilities
- [ ] UAT signed by Operations; Compliance and NBFC signed where terms, consent or money flow changed
- [ ] Migration rehearsed in UAT; rollback steps written and tested
- [ ] Alerts, support contact and release notes ready
- [ ] Approver is not the person who made the release

**Rollback**
- Services: send traffic back to the previous version.
- Database: never reversed. Add new columns first and remove old ones in a later release, so the previous version still works.
- Payouts: switch release to `MANUAL` first. Never resend a payout with an unknown result.

**Hotfix**
- Branch from the PROD tag, fix, pass CI, run focused checks in SIT and UAT, get PROD approval, then merge back to `main`.
- It may move quickly, but it never skips tests or the second approver.

**Mobile app**
- SIT and UAT: internal builds for named testers, each with its own app name and ID.
- PROD: store release only after section 2 is resolved, then a staged rollout. Older app versions must keep working, or be told to update.

## 9. Code changes needed

- Dockerfiles for all six deployable parts, and cloud settings for SIT, UAT and PROD.
- Separate `SIT` and `UAT` from today's single `TEST` setting, so SIT-only features cannot start in UAT.
- Run migrations as a separate job. Running services then no longer hold the database owner's password.
- Publish `zorope-java-commons` to Artifact Registry. Today it exists only on the developer's Mac.
- Prove Google service sign-in between services. The code exists but has never been run.
- SIT OTP screen and demo reset.
- Real vendor adapters. **UAT with sandboxes cannot start fully until these exist.**

## 10. Order of work

1. Settle section 2, then create the organisation, projects and domain.
2. CI on all repositories, protected `main`, shared package publishing.
3. Terraform for `zorope-cicd` and SIT; containers and service sign-in.
4. SIT live with automatic deployment, then the browser demo. **First milestone: a full loan demo from any laptop.**
5. UAT environment, release candidates and approvals. Rehearse one release and one rollback.
6. Vendor adapters and sandboxes in UAT, alongside Phase 5 Operations.
7. PROD environment, independent OTP and security review, restore test, NBFC audit.
8. Pilot with a small daily payout limit, then widen.

PROD waits for Phase 5 reconciliation and the Part E sign-offs in the design document.

## 11. Decisions for review

1. App store route (section 2). *Owner: Business, Compliance*
2. GitHub organisation and Team plan. *Technology*
3. Domain name and Google Cloud billing owner. *Business*
4. Staff sign-in provider. Proposed: Keycloak on Cloud Run for SIT only, with a managed provider chosen before UAT. *Technology, Compliance*
5. Customer-managed database keys. Proposed: yes in UAT and PROD. Must be decided before the databases are created. *Technology, Compliance*
6. Recovery targets and monthly budget. *Business, Technology*
7. Release cycle, and named people for release manager, UAT sign-off and PROD approval. At least two people are needed. *All*
8. Whether the NBFC requires its own review or notice before each release. *NBFC*

## References

- Google Play personal loans policy: https://support.google.com/googleplay/android-developer/answer/9876821
- Apple App Review Guidelines, 3.2.2(ix): https://developer.apple.com/app-store/review/guidelines/
- GitHub deployment environments: https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- Related decisions: `adr/0004`, `0006`, `0009`, `0011`; `design/phase-1-remaining.md`
