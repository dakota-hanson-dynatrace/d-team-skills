---
name: routing-work
description: Decide where each piece of work runs (inline, helper agent, or separate session) and which model it gets, and write the brief. Use before starting any helper agent or session, when the model guard hook blocks a call, when writing a brief, or when the user asks about cost, efficiency or which model. Run its Learning Loop at the end of any session that used it.
---

# Routing Work

*Where each piece of work should run, which model it gets, and how to brief it.*

## 1. Where the work runs

| Where | When | Examples |
|---|---|---|
| **Inline** | A question, or one or two tool calls | Read one file |
| **Helper agent** | The answer is needed this turn and nobody will open it | Reads, sweeps, counts, review passes |
| **Separate session** | It changes files or systems, runs long, or the user may steer it | A build, an edit, a research write-up |

**The tell:** past about 50 turns or 5 follow-ups, a helper should have been a session.

## 2. Which model

| Tier | Model | Use for |
|---|---|---|
| Cheapest | haiku | Fetch, count, file sweeps, anything checked at a glance |
| Middle | sonnet | Triage, extraction, code from a precise spec, grading with a tested brief |
| Strongest | opus | Design, root-cause work, code review, planning, writing in the user's voice |

- **Start cheap only where your check is quick and reliable.** A weak model fails by sounding right.
- **Sharpen the brief before raising the model.** In the original setup a rewritten brief took mid-tier graders from missing repairs to matching the strongest model on 33 of 34 cases.

## 3. The brief

Every brief carries: the goal; what is known, with paths; what is ruled out; where to look; what it owns and must not touch; the deliverable and what done looks like; the model; "report once, under 400 characters, ending with a 'Learned:' line"; and "do not edit skills, scripts or memory." Sending messages and signing off on records stay with the hub.

## 4. Ratchet log

One row per kind of job. Three clean runs (output used without redoing it): step down a tier and reset to 0. A miss: step up, reset, and write why. Move effort before the model when the work was the right kind but careless.

| Task | Model | Clean Runs | Last Change |
|---|---|---|---|
| File sweep or count | haiku | 0 | seeded |
| Code review | opus | 0 | seeded |

## Learning Loop (not optional, run at the END of every session that used this skill)

1. **Run the ratchet:** for every agent or session started, grade the model as enough, overkill or short, and move its row. Add a row for a new kind of job.
2. **Capture what was non-obvious:** a job that belonged in a session, a brief that rescued a cheaper model, a hook false positive. Write the why.
3. **Prune:** delete rows and rules that proved wrong. Re-read the description against the body.

If nothing was learned, say so in one line.
