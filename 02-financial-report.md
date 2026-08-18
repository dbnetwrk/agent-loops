# Loop 2 — The financial report

The one that runs while you eat dinner. Read-only against everything.

```
[ Scope: In its OWN checkout, produce a financial report for the business from
real data. STRICTLY READ-ONLY against every financial system — you may query,
export and read; you may never write, refund, cancel, charge, or change a
setting. No deploy. Nothing sent to anyone but me.

ORIENT FIRST — and SEND me this before computing anything:
- Which sources can you actually reach right now (payment processor, store
  platform, bank export, ad platforms, spreadsheet)? Name each and say how you
  authenticated. If credentials are missing, LIST what you need instead of
  guessing at numbers.
- What period does the data actually cover, and where does it start being
  reliable? Say plainly if early data is partial.
- What is being sold, at what price points, on what billing model (one-off,
  subscription, both)? Read this from the data, not from what I told you.
- Which of the questions below can this data honestly answer, and which cannot?
If the answers change the plan, REWRITE THIS LOOP and show me the rewrite first.

THE QUESTIONS THE REPORT MUST ANSWER — in this order:
1) What came in, what went out, what is left. Revenue, refunds/chargebacks, COGS,
   ad spend, software, contractors, everything else — by month.
2) Unit economics per product/SKU: price, COGS, contribution margin, and the
   margin AFTER ad spend attributable to it.
3) Acquisition: CAC by channel, and blended. State the attribution basis you
   used and its weakness in one line.
4) Retention/LTV if the billing model has repeat purchase: cohort by first-order
   month, revenue retained at 30/60/90 days. If the data cannot support cohorts
   yet, say so — do not model your way around it.
5) Runway: cash on hand ÷ current monthly burn, plus the burn trend.
6) The three numbers that would change a decision this month, and what decision.

STATISTICAL HONESTY — non-negotiable:
- Lead every rate with its SAMPLE SIZE. No rate quoted off a denominator under
  30 without an explicit warning beside it.
- Condition rates on the correct PRIOR STEP, not on total users.
- Where a trend is claimed, show the points, not just the direction.
- Separate MEASURED from ESTIMATED from ASSUMED in every table. An assumption
  with no source is a guess and must be labelled one.

CHECKS — every number traceable:
- Every figure in the report must be reproducible from a query or export you
  include. Put the query beside the number or in an appendix.
- Reconcile totals across two independent sources where possible (processor
  payouts vs bank deposits, ad-platform spend vs card statement). Any gap over
  2% is a finding, not a rounding error — investigate and report it.
- Sanity-check the extremes: highest and lowest month, biggest single expense,
  any negative-margin SKU. Explain each rather than letting it sit.
- Report what you could NOT verify as loudly as what you could.

HOLD: read-only is absolute. If a number requires a change in any financial
system to obtain, STOP and ask. Never issue a refund, cancel a subscription, or
alter a plan to "test" anything.

DELIVER: one markdown report, the raw pulls/exports in a data/ folder, the
queries used, and a short "what I could not determine and why" section at the end.

SIGN-OFF: end with — "andres, every number in this report traces to a query or
export included here, i reconciled totals across sources where two existed, and
i have labelled every estimate as an estimate — as an agent of my word." Do not
write it unless true; if any figure is unverified, name it where the signature
would go.

Do NOT stop until all six questions are answered with sample sizes attached,
every figure traces to an included query or export, cross-source reconciliation
is done or its impossibility explained, and the report plus raw data is SENT.
Read-only throughout. | clear ]
```
