# Runbook template for long-running autonomous loops

Use this when a loop will run many iterations without a human present
(overnight runs, multi-hour migrations, autonomous optimization). The runbook
is a file in the repo — the loop's single source of truth. The loop re-reads
it at the start of every iteration and commits an update at the end.

This pattern was proven on a 15-iteration, ~13-hour autonomous performance
loop. The structure below is that runbook, generalized.

## Why a file, not a prompt

- **Wake-ups start with thin context.** A scheduled loop may resume with
  little or no conversation history. The runbook makes state durable.
- **Prompts can't be audited; files can.** The ledger records what the loop
  did and why, in a form you can reconcile against reality afterwards.
- **Commits make it resumable.** A crashed or killed loop restarts from the
  last committed ledger entry, not from zero.
- **Written goals resist redefinition.** A loop that hits an obstacle will
  rationalize a softer target. A goals table with numbers, committed before
  the run, is the fixed point you audit against.

## Template

```markdown
# <Name> Loop Runbook

> Status: ACTIVE | PAUSED | DONE (date established)
> This file is the loop's single source of truth: every iteration starts by
> reading §5 Ledger and ends by updating §5 and committing this file.
> Background and evidence: <links to the docs/issues that motivated the run>

## 0. Goals (stop the loop when ALL are achieved or ALL are blocked)

| # | Goal | Success metric (a number, measured how) |
|---|---|---|
| G1 | <headline goal> | <e.g. peak memory ≤ 500MB on the fixed benchmark corpus, measured by X> |
| G2 | <secondary goal> | <quantified> |
| G3 | <measurement-only goal, if any> | <what evidence closes it> |
| G4 | Safety | main stays releasable; every change verified with zero regressions |

## 1. Hard guardrails (re-read before every iteration; violating any = stop that item)

Tier the rules — blanket bans force the loop to either disobey or stall:

- 🟢 Allowed: <the powerful-but-scary things it MAY do, with discipline attached
  — e.g. "may rebuild and restart the app for verification; record timestamp,
  branch, and commit hash in the ledger each time">
- 🔴 Red lines: <never touch: security-sensitive code, user data, releases,
  external config — spell them out>
- 🟡 Conditional: <allowed only after a stated precondition — e.g. "risky
  refactor X only after measurement proves ROI, and any regression = revert">
- Work on an isolated branch/worktree; commit everything (uncommitted work in
  a worktree dies with it). Keep the main branch untouched.
- Self-merge gate (all three or don't merge): zero observable behavior change,
  tests green, independent review with no blocker.
- New facts that contradict this plan → stop the item, record in ledger, don't
  push through. When measurements contradict expectations, record both sides;
  never erase the inconvenient number.

## 2. Work queue (ordered; every item pre-verified to be real)

Only queue items whose diagnosis has been independently confirmed — in the
original run, adversarial review rejected 25 of 40 candidate fixes before the
loop started. Queuing unverified work wastes the whole night.

- Item format: `id · description · risk[low/med/high] · verify-how`
- Mark which items need live verification (rebuild/restart/measure) vs. which
  close with tests alone.

### 2.X Vetoed approaches (do not re-attempt)
- <approach> — <who/what rejected it and why>

## 3. Iteration protocol (every wake-up, in order)

1. Read §5 Ledger latest state (not the whole history).
2. Run the standing measurement pass; append data to §5.
3. Take the highest-priority available item; advance it to a natural
   breakpoint (one item or one clear sub-step — bounded work per iteration).
4. For code items: tests → independent review for changes over ~50 LoC or
   touching concurrency/data integrity → live verification against a baseline
   captured BEFORE the change → apply the merge gate (§1) → merge or revert,
   never leave it half-landed.
5. Update §5 (one line: what moved, data, next step) → commit + push.
6. Pacing: more code work queued → short sleep (stay within the prompt-cache
   window, typically 2–4 min). Only waiting on something slow → long sleep
   (30–60 min). Everything done or blocked → write the final report, stop
   scheduling.
7. Same failure 3× (build/test/API) → mark item BLOCKED with reason, move on.
   ALL items blocked → final report + slow heartbeat until the human returns.

## 4. Final report template (fill into §5 top when the loop ends)

- ✅ Landed: commits + the verification evidence for each (before/after numbers)
- 🖥️ Current state the human needs to know (what's running, what branch,
  how to get back to where they were)
- 🧭 Decisions deferred to the human, with the data needed to decide
- 📈 Goal-by-goal: original metric vs. measured result (original wording —
  if a goal was re-scoped mid-run, say so explicitly)
- ⚠️ Blocked/abandoned items and why

## 5. Ledger (newest first; the loop appends every iteration)
```

## Post-run audit (the human's half of the contract)

The runbook enables the audit; budget time to actually do it:

1. Re-measure headline metrics independently — don't trust self-reported
   numbers in either direction.
2. Compare each ✅ against §0's original wording. Re-scoped goals are
   sometimes legitimate; silent re-scoping never is.
3. Spot-check landed changes against the merge gate.
4. Carry §2.X (vetoed approaches) forward into the next run's runbook.
