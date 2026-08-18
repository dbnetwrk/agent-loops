# Loop 5 — Audit the whole architecture and report what you'd fix

Start this one last and let it run longest. It's read-only, so it can't break
anything, and its report is what you read tomorrow morning. Give it your best
model.

```
[ Scope: In its OWN checkout, audit the ENTIRE architecture of this business's
software as it stands and produce a prioritised report on what you would fix.
READ-ONLY: you may read, run, measure and reproduce, but you may CHANGE NOTHING.
No fixes, no refactors, no "while I was in there" cleanups, no deploy. The
deliverable is the report.

ORIENT FIRST — SEND me this before the deep pass:
- Inventory what exists: repos, services, databases, hosting, scheduled jobs,
  third-party dependencies. Name what you can see and what you suspect exists
  but cannot reach.
- Where is the money path — the exact code between a customer's click and a
  charge landing? That path gets audited hardest.
- What is the actual traffic and data scale? Audit findings that assume scale
  the business does not have are noise; say what you measured.
- What can you NOT see (production logs, live DB, an account you lack access
  to)? List it — an audit with unstated blind spots is a misleading audit.
If any of this changes the plan, REWRITE THIS LOOP and show me the rewrite first.

THE AUDIT — in descending order of what actually costs money:
1) CORRECTNESS on the money path: payment handling, webhook idempotency, order
   state transitions, retry behaviour, what happens on a duplicate or replayed
   event. For each risk: the exact failure scenario, with file:line.
2) DATA INTEGRITY: what is the source of truth for each fact, and where is the
   same fact stored twice? Every duplicate is a future disagreement. Include
   backups — do they exist, are they restorable, has a restore ever been tested?
3) SECURITY: exposed secrets (report by name and location, NEVER paste values),
   auth gaps, unauthenticated endpoints, PII handling, anything a stranger with
   the URL could reach. Check git history, not just the working tree.
4) FRAGILITY: single points of failure, work that only survives because one
   machine is on, silent failure modes (a job that dies quietly), and anything
   that breaks if a third party changes an API.
5) AGENT-READINESS: could an agent safely do work here? Missing docs, missing
   tests, ambiguous conventions, traps a newcomer would fall into, absent
   guardrails on destructive commands.
6) COST: what is being paid for that is unused, oversized, or duplicated.

HOW TO REPORT — this is most of the value:
- Every finding: what it is, WHERE (file:line or service/setting), the concrete
  failure scenario, blast radius, and the fix you would apply.
- Rank by EXPECTED COST — likelihood × damage — not by how interesting it is.
- Separate CONFIRMED (you reproduced it) from SUSPECTED (it looks wrong but you
  could not prove it). Do not let a suspicion wear the costume of a fact.
- For each fix: effort estimate and what could break while doing it.
- Kill your own darlings: if a finding would take a day and save nothing, say so
  and rank it last. A 40-item report where 30 are noise is a useless report.
- End with THE FIRST FIVE: what you would do first, in order, and why that order.

CHECKS:
- Reproduce every CONFIRMED finding and show the reproduction.
- Verify no file was modified: show a clean git status and confirm you ran
  nothing destructive.
- State your blind spots again at the end — what an audit with more access would
  have caught that yours could not.

DELIVER: one report, ranked, with reproductions attached, plus THE FIRST FIVE.

SIGN-OFF: end with — "andres, i changed nothing, i reproduced every finding i
marked CONFIRMED, and i have labelled the rest as suspected rather than dressing
them up — as an agent of my word." Do not write it unless the tree is clean and
every confirmed finding was actually reproduced.

Do NOT stop until all six areas are covered, findings are ranked by expected
cost with confirmed separated from suspected, reproductions are attached, blind
spots are stated, THE FIRST FIVE is written, and the report is SENT with a clean
git status proving nothing changed. | clear ]
```
