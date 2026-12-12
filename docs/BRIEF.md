# LoanBook in Brief

> **Scope honesty:** Learning project, synthetic data only. Real lending is regulated (TILA/Reg Z disclosures, state usury caps, servicing rules); this project models the *accounting mechanics*, makes no compliance claims, and must never touch real borrowers or real money.

Written 2026-12-12 by a scheduled run from the repo as it stood at `main` 90160c8. Every claim cites the file, decision (D-number) or pull request it comes from. Where the repo does not say, this brief says "not verified". A separate exec brief with the same title was published as a private Claude Docs document on 2026-10-08 (`docs/RELEASE_NOTES.md`). This run could not open it, so this file does not repeat or replace it (D34).

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | Two roles on one sample lender's book (`docs/design-brief.md`, D21). A **servicer** (operations staff) watches the whole book, finds late loans and explains any balance to the cent. A **borrower** sees only their own loans and a statement for each. It is a learning build by Shane LaBounty on synthetic data. It has no users, no customers and no clients. |
| **What was decided** | Money is stored only as balanced double-entry ledger lines. Every balance and every loan state is computed from those lines when asked, never stored (CLAUDE.md non-negotiables 1–3 and 8). Integer cents, one rounding rule in one module (D1, D2, D11). "The schedule is the plan; the ledger is the truth" (D4). The as-of date is injected everywhere, so any screen can show the book on any past day (D6, D21). A `ledger:verify` check gates every merge (non-negotiable 7). |
| **What was left out** | Origination, credit scoring, variable rates, refinancing, real payment rails, collections outreach, regulatory disclosures and investor accounting (`prd-loanbook-microloan.md`, Non-Goals). Waive and write-off post dated today, whatever date the screen shows. A written-off loan has no recovery path (D25, `docs/DEMO.md`). It was **not deployed**: it runs on a laptop only (D26, `NEXT.md` Links). |
| **The complete journey** | A servicer signs in, sees the book total split into principal, interest and fees, and moves the as-of date back to watch states change. They open the aging report, then a 158-day-late loan with its schedule against actual payments and its folded ledger. They waive a late fee with a reason, and write the loan off once it reaches default. The borrower signs in, sees only their own loans and the next payment due, opens a statement that shows where every dollar of every payment went, and downloads it as CSV. The run ends at the terminal with `ledger:verify` and `fixtures:check` (`docs/DEMO.md` stops 1–6). |
| **Why someone comes back in week three** | This is the purpose it was designed for, not something measured. A servicer's book changes every day: interest accrues daily, and states move as payments come in late (D6, D18, D19). The design brief expects servicers to use it "for hours at a time" and borrowers to open it "occasionally". No usage has been measured, because nobody uses it. Return use is **not verified**. |
| **Design** | The look is a "well-kept accounting ledger: calm, exact, and readable", not a fintech dashboard (`docs/design-brief.md`). It was applied 2026-10-02 from a Claude Design project, with scoped tokens, light and dark themes, and a theme toggle added after closure (`NEXT.md`). Money is always shown exact to the cent in tabular figures. State is shown in text as well as colour. Consecutive daily accruals fold into one expandable row, and every screen shows the scope-honesty banner. |

## What it is

LoanBook services small fixed-term installment loans ($500 to $5,000) for an invented community lender (`prd-loanbook-microloan.md`). It is a sample build that tests one idea. Instead of keeping editable balance columns, it treats money as an append-only ledger that can check itself. Each disbursement, daily interest accrual, payment, late fee, waiver and write-off is a balanced entry, and corrections are reversing entries, never edits (D13).

## What was built

- **A ledger that refuses to be wrong.** An entry that doesn't balance is refused twice: once in the service and once by the database. Database triggers refuse any edit or delete (non-negotiables 2–3, D12, D13).
- **Amortization schedules and daily interest.** Interest is rounded cumulatively, so a 30-day month is 986¢, not 30 × 33¢ = 990¢ (D3–D6).
- **Payment waterfall.** Payments pay fees first, then interest, then principal, and that order is configuration, not code. Any payment above the payoff amount is refused, so no credit balance can arise (D7, D16).
- **Payoff quote.** A quote for a date, paid on that date, closes the loan to exactly zero (D17, D9).
- **Delinquency states.** current → grace → delinquent_30/60/90 → default_recommended. A $15 late fee is charged once per missed installment, and all of it is computed from the ledger (D18–D20, D27, D28).
- **Screens.** Book overview, aging report, loan detail, borrower statement with CSV export, and the borrower's loan list, split by role (D21, D29, D30, `docs/DEMO.md`).
- **P1 extras.** Fee waiver with a reason (D24) and write-off (D25).

## Evidence, and what it does and doesn't show

- **A one-loan life, narrated from the ledger alone** (CP1, D22): six payments, two late fees and an early payoff. Total cash in was $1,067.82: $1,000.00 principal + $37.82 interest + $30.00 fees.
- **A simulated 40-loan book over 2026** (BK1, D23): ten each of on-time, chronic-late, early-payoff and default loans. It ended with 28 current, 1 grace, 1 delinquent_30 and 10 default_recommended, and `ledger:verify` was clean (`NEXT.md` 4.6).
- **Frozen fixtures checked two ways.** The fixtures were generated with exact fractions and re-derived independently with 60-digit decimals and brute-force simulation (`fixtures/README.md`).
- **CI.** The last recorded full sweep with Playwright counts is run 37388083114 on 86fc51d: vitest 489/489 and Playwright 16/16 (`NEXT.md`). The latest `main` run, 48149136495 on 90160c8, succeeded (GitHub Actions).
- **The limit.** All of this proves the code agrees with rules and fixtures that the same author wrote. It does not prove the rules match any real lender's practice or any law.

## Bugs the checks caught

- **The simulated book (D23).** Loans paid off early were being read as late and charged fees after they were already closed.
- **A later review (D27, D28).** A loan that had paid every printed installment but still owed principal read "current" for ever. Shane chose to charge the final late fee capped at the principal still owed.
- **Access (D29, D30).** A borrower could see the lender's customer list, and a new template role would have had servicer access.
- **The overnight hardening run (PR #3).** One route returned an error page for a malformed id, and the loan page would display any message placed in its link.

## Status

- **Closed.** Phase 4 exit passed 2026-10-02. Closure was done 2026-10-08: demo script, exec brief, LinkedIn drafts 107/108, and cost review D26 (`docs/RELEASE_NOTES.md`).
- **Since then.** Security merges of the shared template through v1.7.0 (PRs #2, #4–#10, D30–D33) and a portfolio-records cleanup (PR #11).
- **Not deployed.** Nothing bills except CI minutes (D26).
- **Private repository** (`NEXT.md` Links).

## What's next

- Nothing is queued (`NEXT.md`, top).
- Two optional open questions are recorded:
  - Whether an org export should carry the book's ledger (D31).
  - Scoping the demo seed's batch jobs to the demo org (D33).
- If it is ever deployed, D26 says to change the template's hourly cron to daily or remove it in the same commit.
