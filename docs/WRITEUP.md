# LoanBook: technical write-up

Written 2026-12-12 by a scheduled run from `main` 90160c8. Synthetic data only, with no compliance claims; the README carries the scope-honesty banner. Claims cite decisions (`docs/decisions.md`), PRs, files and CI runs, and anything the repo does not record is marked "not verified".

## Architecture

- **Stack (D10).** TypeScript on a clone of saas-foundation (cloned at v1.2.0; `FOUNDATION_VERSION` now reads v1.7.0): Next.js 16, Prisma 7, PostgreSQL 17, vitest and Playwright, on port 4700. The template supplies sign-in, orgs, roles, audit and CI. LoanBook's own code sits only in clone-owned paths.
- **Domain code: `src/ledger/`.**
  - `money.ts` holds the only rounding.
  - `entry.ts` validates entries. `post.ts` is the only write path. `read.ts` reads entries back.
  - `balances.ts` produces the trial balance, and `verify.ts` checks it.
  - `schedule.ts`, `accrual.ts` and `accrue.ts` build schedules and post interest.
  - `waterfall.ts` and `payment.ts` allocate and post payments. `payoff.ts` gives the quote.
  - `delinquency.ts` computes status, late fees, waivers and write-offs.
  - `views.ts` builds the screens' read models and the statement text.
  - `config.ts` holds the payment order, bands and fee.
- **Screens and scripts.** The pages live under `src/app/o/[org]/loans/`, behind the `requireLoan` guard in `access.ts` and the role helpers in `roles.ts` (D21, D30). The scripts are `accrue`, `pay`, `status`, `ledger:verify` and `seed:demo`.
- **The oracle.** `tools/build_fixtures.py` generates the fixtures with `fractions.Fraction`, and `tools/verify_fixtures.py` re-derives them a different way. Product code never imports either (`fixtures/README.md`).

## The hard problems and how they were solved

1. **Making a balance impossible to store.**
   - There is no balance column anywhere. A balance is a sum of `LedgerLine` rows, and `trialBalance` produces the total, per-account and per-loan views from one `GROUPING SETS` query in a single snapshot (`NEXT.md` 1.7).
   - Entries balance twice. `assertValidEntry` checks them in the service. A deferred constraint trigger checks them again in Postgres. CHECKs and triggers carry the fixture's error code in the `constraint` field (1.5, 1.6).
   - Append-only is enforced by UPDATE and DELETE triggers, plus a trigger that refuses a line added to an entry from an earlier transaction (1.5).
   - An ESLint `WRITES` rule refuses ledger INSERTs and Prisma ledger accessors anywhere except `post.ts` (1.6).
2. **Integer money in a language with one number type (D11, D12).**
   - Cents are `number`s checked with `Number.isSafeInteger`. Exact quantities are bigint fractions, rounded once by `roundHalfUp`. `/`, `Math.round`, `toFixed` and `parseFloat` are lint errors in `src/ledger/**` outside `money.ts`.
   - D12 records a measured surprise: a Postgres `integer` column silently stores the literal `10.5` as `11`. So ledger line amounts are `numeric` under a CHECK that refuses fractions.
3. **The schedule and the ledger disagree on purpose (D4, D9).**
   - The schedule uses APR/12. Accrual uses actual/365 (L1 period 1: 1000¢ against 1019¢). Payments allocate against accrued interest, so the final installment is defined as the payoff quote on its due date.
   - That rule produced two later bugs, both fixed:
     - D23: an early-payoff loan read as past due.
     - D27/D28: a loan that had paid every printed installment but still owed principal read as current for ever. The fix capped the final late fee at the residue; Shane decided this 2026-10-13.
4. **Idempotency and races without extra state tables.**
   - Partial unique indexes make accrual once per (loan, day) (D15), a late fee once per (loan, installment) (D20) and a write-off once per loan (D25).
   - A payment reads, allocates and posts under `SELECT … FOR UPDATE` on its `Loan` row (D16). It is refused `accrual_pending` if interest through its date is not yet posted.
   - The race tests wait on `pg_locks` instead of a sleep, after a no-lock mutant survived a 300 ms sleep under load (`NEXT.md` 4.7a).
5. **Pooled fees and reversals (D13, D24).**
   - A waiver is the reversal of one late-fee entry. Fees are one pooled receivable, so a waiver is allowed only if the running fees receivable stays at or above zero from the waiver date on.
   - A write-off moves principal to `write_offs` and reverses unpaid interest and fees out of income, in one entry (D25).
6. **Time travel.**
   - Every job takes an `asOf`, and nothing in `src/ledger` reads the clock (non-negotiable 6). The screens read `?asOf=` at the app edge (D21).
   - `statementText` narrates a loan from ledger lines alone. Fixture CP1 pins its exact wording (D22).

## Testing and gates

- **The gate.** CI runs `fixtures:check` (rebuild, re-derive, `git diff --exit-code fixtures/`) and `ledger:verify` *before* vitest and Playwright, so a red gate skips the suite (`.github/workflows/ci.yml`). Task 1.10 proved the gate on throwaway PR #1: a 1-cent fixture tamper went red at `fixtures:check`, and a planted unbalanced entry went red at `ledger:verify` (`NEXT.md`).
- **Fixtures.** 40 JSON fixture files cover the ledger, amortization, accrual, waterfall, payoff, delinquency, capstone, book, waiver and write-off (`fixtures/README.md`; `find fixtures -name '*.json'`).
- **Mutation checks.** Each task records the mutants it killed and the ones that survived as equivalent. For example, dropping `ORDER BY` in `readEntry` survives, because Postgres walks the unique index anyway (`NEXT.md` 1.5b).
- **Counts.**
  - The last recorded CI run with vitest and Playwright counts is 37388083114 on 86fc51d: vitest 57 files 489/489 and Playwright 16/16 (`NEXT.md`).
  - PR #3 reported 67 files 529/529 locally on Postgres 16.
  - The latest `main` run, 48149136495 on 90160c8, succeeded on jobs `ci (off)` and `modules-removed`. This run did not read its test counts.
- **Docs-only pushes skip CI** (`paths-ignore: ['docs/**', '**.md']`, added 2026-10-15). D26 had said a docs-only push still costs a CI run, which was true when D26 was written.

## What broke and what was learned

- **The 40-loan simulated book caught the early-payoff fee bug (D23).** Mutants without the fix went red in both `loanStatus` and `runStatus`.
- **A review caught the past-maturity "current for ever" case (D27).** Its fix also corrected the oracle.
- **Template upgrades exposed role assumptions.**
  - The Members page leaked the borrower list (D29).
  - The new `scorekeeper` role would have been a servicer, which is why the servicer list is now explicit (D30).
  - The e2e demo seed charged fees on other tests' loans (D33).
- **PR #3 (overnight hardening).**
  - Fixed a 500 on a malformed `entryId` in the adjust route.
  - Fixed content spoofing through `?msg=`, with 7 route-level tests.
- **Local full sweeps were red because of machine load, not code** (`inv-09` timeouts at load 28–36), so CI became the full-sweep evidence (`NEXT.md`, 1.2).

## Limits and not verified

- **Not deployed.** There is no Vercel or Neon project (D26). The template's hourly cron in `vercel.json` is inert.
- **Ceilings the decisions log records.**
  - A back-dated payment or principal line is not re-segmented (D15, D16).
  - A reversed accrual day is not re-posted (D15).
  - There is no recovery after a write-off (D25).
  - `bookOverview` runs one status query per loan (D21).
  - Display-only float maths remains on the loan page and in `AgingTable` (PR #3).
- **Not verified.**
  - The contents of the 2026-10-08 exec brief and LinkedIn posts 107/108; both are private artifacts this run could not open.
  - Test counts on the current `main`.
  - Whether D31's export question and D33's seed scoping were ever taken up.
  - The top of `NEXT.md` predates D27–D33 and the November template merges. Those are recorded in later `NEXT.md` entries and in `docs/decisions.md`.
- **CLAUDE.md and README** still say v1.2.0, the version the repo was cloned from, while `FOUNDATION_VERSION` is v1.7.0. PR #3 flagged this, and this run changed neither file.

## Sources

`CLAUDE.md`, `README.md`, `NEXT.md`, `prd-loanbook-microloan.md`, `docs/decisions.md` (D1–D33), `docs/DEMO.md`, `docs/RELEASE_NOTES.md`, `docs/design-brief.md`, `docs/phase-1-tasks.md` to `docs/phase-4-tasks.md`, `fixtures/README.md`, `.github/workflows/ci.yml`, `package.json`, PRs #1–#11 (GitHub), Actions run 48149136495.
