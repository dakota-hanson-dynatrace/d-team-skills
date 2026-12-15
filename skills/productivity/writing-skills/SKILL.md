---
name: writing-skills
description: Standing principles for creating and maintaining any Claude Code skill, including the Learning Loop every skill must carry. Use whenever you create, edit, improve or organize a skill, or are asked to make a skill, capture this workflow, or turn this into a skill. Run its Learning Loop at the end of any session that used it.
---

# Writing Skills

*How to build skills that get better every time they are used.*

## The rule that matters most: every skill improves itself

Every skill carries a `## Learning Loop` section, and Claude runs it at the end of any session that used the skill. A skill without one is unfinished, however it was created. Skill generators and plugins don't add one, so their output is a draft until it has a loop.

### The loop to paste into every new skill (adapt the wording)

```markdown
## Learning Loop (not optional, run at the END of every session that used this skill)

1. **Capture what was non-obvious:** gotchas, corrections the user made, a faster path. Write
   the why, not just the what.
2. **Sync the facts:** update any ids, paths, counts or versions this skill states. Re-read the
   frontmatter description against the body; it is always loaded and drifts hardest.
3. **Reconcile, then prune:** grep this skill for the nouns your change touches and fix or delete
   every older claim about them. Promoting a lesson into the body means deleting the note it came
   from. Push long detail into references/.
4. **Re-read with fresh eyes** and ask "what would have made THIS session faster if the skill had
   said it up front?" Make that edit.
5. **Look back at the scripts:** fix any saved script that failed or needed a workaround, and save
   new code a future run would write again.

If nothing was learned, say so in one line.
```

## Craft principles

- **Explain the why.** A rule with its reason lets the model generalize; a wall of ALL-CAPS MUSTs doesn't.
- **Put the critical rule first.** A rule buried mid-document gets skipped.
- **Keep SKILL.md scannable** (aim under ~200 lines). Push long reference material into `references/` and point to it.
- **The description decides whether the skill triggers.** Say what it does in one sentence, list the phrases you actually use, and end with the loop line. Keep it short: all descriptions share one listing budget, and a long one can push other skills out. A `#` in an unquoted description silently cuts it off.
- **Show a wrong-then-right example** next to any non-obvious rule. Concrete beats abstract.
- **Carry the measurement behind a rule** ("12 of 40 rows were empty"), so a later session can re-check whether it still holds.
- **Record the approach you rejected,** with the evidence that killed it, so nobody retries it.
- **Mark unknowns as gaps, never invent detail.** A labeled hole gets filled; a plausible wrong fact gets trusted.
- **Correct in place.** When a fact changes, edit the original sentence. A correction added beside the passage it refutes means the next reader may hit the wrong version first.
- **One owner per rule.** If two skills state the same rule, one owns it and the other points to it.
- **Save code a skill needs every run** in its `scripts/` folder and name it in the skill, instead of having each session rewrite it.
- **Extend before you duplicate.** If a skill already covers the domain, add to it. Split only when two tasks answer different questions.

## Where skills live

Personal skills: `~/.claude/skills/<name>/SKILL.md`. Skills for one repo: `<repo>/.claude/skills/<name>/SKILL.md`.

## Definition of done

- [ ] Has a `## Learning Loop` marked not optional, naming the specific facts this skill must keep in sync
- [ ] The description describes the body and mentions running the loop
- [ ] Code it needs every run is saved in `scripts/`

## Learning Loop (not optional, run at the END of any skill-building session)

1. **Capture new craft lessons** about what made a skill work well (a description that triggered better, a structure that aged well) and add them above.
2. **Tighten:** this skill loads often, so keep it short and principle-dense.
3. **Re-read** and ask what would have made this session's skill work better up front. Edit accordingly.

If nothing was learned, say so in one line.
