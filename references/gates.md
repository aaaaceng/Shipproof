# The gates, in detail

A one-page checklist version of SKILL.md. Run top to bottom; a failed
gate stops the line until it is fixed.

## Gate 0 — Interrogate

- [ ] Job stated in one sentence: who, what changes, observable done.
- [ ] Every open decision asked one at a time, with a recommended answer.
- [ ] Facts looked up by the agent, not asked of the user.
- [ ] No branch of the decision tree left guessed.
- [ ] Today's request wins over yesterday's plan; conflicts named.

## Gate 1 — Real data

- [ ] Every number/price/date/limit checked this session at the source.
- [ ] Source named next to claims the user will act on.
- [ ] Unknowns labeled "not verified", with what would verify them.
- [ ] Example data labeled as example data in the output itself.
- [ ] Time-sensitive facts re-checked, not recalled.

## Gate 2 — Smallest complete thing

- [ ] Skipped what nobody asked for — and said so in one line.
- [ ] Reused what already exists before writing new code.
- [ ] Stdlib/platform before custom; installed dep before new dep.
- [ ] No one-implementation abstraction, no config for constants.
- [ ] Bug fixed at root cause; all callers/tests/docs updated.
- [ ] Validation, data-loss handling, security, accessibility intact.
- [ ] Non-trivial logic left one small runnable check.

## Gate 3 — Slices with checks

- [ ] Work split into independently checkable slices.
- [ ] Each slice verified before the next began.
- [ ] Check written before/with the code, not after the claim.
- [ ] Failures reproduced and read before fixing; one hypothesis at a time.

## Gate 4 — Anti-slop

Data: `references/anti-slop-data.md` — tells per output type (visual,
writing, code, media) with source, evidence tier, measurable check.

- [ ] Checks for this output type actually run (contrast computed,
      marker words counted, duplication scanned, frames extracted).
- [ ] Every [standard]/[policy] failure fixed; [research]/[detector]
      tells fixed or named with a deliberate reason; [heuristic] tells
      treated as look-again prompts, never verdicts.
- [ ] Pre-emit axes scored 1–5 (Philosophy, Hierarchy, Execution,
      Specificity, Restraint, Variety); any axis under 3 revised.
- [ ] One thing biggest; hierarchy brave, not uniform.
- [ ] One accent color with a job; no decorative gradient/glass/arrows.
- [ ] One type family; readable at real viewing size.
- [ ] Specific real detail present; no filler, no invented stats.
- [ ] Heading, body, caption do not repeat each other.

## Gate 5 — Self-review

- [ ] Original request re-read; built that, not a nearby thing.
- [ ] Whole diff/output read end to end.
- [ ] Empty/error states, invented data, added scope hunted.
- [ ] Actual result opened/run/seen, not just its source.
- [ ] Findings fixed and re-verified.

## Gate 6 — Proof

- [ ] Every "done" backed by evidence from this session.
- [ ] Report shape: built / evidence / skipped-or-unchecked / risk.
- [ ] Failures stated first and plainly, with next step.
- [ ] Unanswered offers not treated as consent.
