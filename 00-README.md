# Five loops to run in parallel

Andres — these are the five loops from the thread, written out. Each one is a
self-contained block you paste into an agent. Loop 1 runs first (it's the
afternoon job that makes everything after it work). Loops 2–5 run at the same
time as each other, in separate sessions, while you're at dinner or the gym.

```
   LOOP 1  Consolidate the business into one home   <- do this first, ~an afternoon
      |
      +---> LOOP 2  Financial report                \
      +---> LOOP 3  Competitor statics -> Meta       |  all four in parallel
      +---> LOOP 4  Competitor video teardown -> spec|
      +---> LOOP 5  Architecture audit              /
```

Loop 1 is the one that pays for the rest. Right now your business material lives
across Drive, email, Slack, laptops and people's heads, so every other loop
starts by asking you where something is. Loop 1 ends that: one structured home,
an index, and read access an agent can actually use.

## These are deliberately open-ended

Every loop opens with an **ORIENT** block: the agent inspects your actual
material, accounts and data before doing anything, answers a short list of
questions from what it finds, and — if the answers change the plan — **rewrites
the loop and shows you the rewrite before proceeding**. Two reasons:

1. Nobody writing a loop knows your stack, your numbers, or what's already built.
   The agent does after twenty minutes of looking.
2. A loop that can't be corrected by evidence is just a wish.

So: paste it, let it orient, read its questions, correct it, let it run.

## The rules baked into all five

- **Own session per loop.** Run them separately; two agents editing the same
  files or folders at once will trip over each other.
- **Nothing ships, nothing dies.** No deploy, nothing live on an ad account,
  nothing deleted, no writes to financial systems — not without you saying so.
  Where money, customers or originals are involved there's a hard **HOLD**: the
  agent stops and waits.
- **Evidence beats assertion.** Screenshots, not claims. Numbers traceable to
  the query that produced them. Report what you could NOT verify as loudly as
  what you could.
- **The sign-off is refusable.** Each loop ends asking the agent to sign that it
  actually verified the work. It's explicitly allowed — and expected — to refuse
  and state the gap instead. An unearned signature is worse than a stated gap.

## Files

| Loop | File | Runs |
|---|---|---|
| 1 | `01-consolidate-the-business.md` | first, alone |
| 2 | `02-financial-report.md` | parallel |
| 3 | `03-competitor-statics-to-meta.md` | parallel |
| 4 | `04-competitor-teardown-spec.md` | parallel |
| 5 | `05-architecture-audit.md` | parallel, longest |

Loop 5 is the one to start last and let run longest — it's a read-only audit of
the funnel/site side, it can't break anything, and its report is what you read
tomorrow morning.
