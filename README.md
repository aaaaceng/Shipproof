<p align="center"><img src="docs/logo.svg" width="160" alt="Shipproof sprout mascot"></p>

# Shipproof

**A general builder process skill for AI agents: interrogate the plan,
use real data, build the smallest thing that fully works, review your
own work, and prove it before you say done.**

Your agent can already build. What it cannot do reliably is build the
*right* thing, at the *right* size, with *real* data, and then prove
it works. That is a process problem, and process can be gated.

Shipproof is one `SKILL.md` with six gates. It works for code,
tools, scripts, pages, automation, documents, and media — anything an
agent builds for a human.

## The six gates

| Gate | Question it answers | Failure it stops |
|---|---|---|
| 0. Interrogate | What exactly are we building, and what does done look like? | Building the wrong thing confidently |
| 1. Real data | Where did every number and claim come from? | Invented stats, prices, and sources |
| 2. Smallest complete thing | What is the least that fully solves it? | Over-engineering nobody asked for |
| 3. Slices with checks | Does each piece work before the next begins? | Everything built, nothing verified |
| 4. Anti-slop | Could this only have been made for this job? | Generic finished-looking output |
| 5. Self-review | What would a stranger find wrong with this? | Shipping your own blind spots |
| 6. Proof | What evidence backs the word "done"? | Green summaries over red details |

Each gate has observable exit criteria. A failed gate stops the line
until it is fixed — you do not decorate around it.

## Install

Any agent that reads `SKILL.md` skills:

```bash
npx skills add <owner>/shipproof
```

Or copy `SKILL.md` into your agent's skills folder manually. It is a
single self-contained file; `references/` and `examples/` are optional
depth, not requirements.

## Intensity

- `shipproof lite` — build what's asked, name the smaller option
  and skipped checks in one line each. Throwaway work.
- `shipproof full` — all gates enforced. Default.
- `shipproof strict` — every branch interrogated, evidence for
  every claim, mandatory review. Money, security, public releases,
  anything irreversible.

## Why this exists

The most-starred skills on GitHub are not capability skills — they are
process skills. Interview-before-building, smallest-change ladders,
phase gates with evidence. They win because the bottleneck was never
coding ability; it was agents building the wrong thing, too big, and
claiming done without proof.

Those skills are coding-only. Shipproof generalizes the pattern
to all builder output and adds the two gates production kept demanding:
**real data or no data**, and an **anti-slop pass** on anything a human
will see. The anti-slop gate runs on measured data, not taste:
[references/anti-slop-data.md](references/anti-slop-data.md) lists the
tells per output type (visual, writing, code, media) with sources,
evidence tiers, and the measurable check for each — WCAG contrast ratios,
excess-vocabulary research, detector rules from impeccable and hallmark,
code-duplication studies. The research notes, including what was studied
and what was deliberately not copied, are in
[references/patterns-studied.md](references/patterns-studied.md).

## Example

Same request, with and without the gates — including the invented
"10,000+ happy users" landing page the gates prevent — in
[examples/session-example.md](examples/session-example.md).

## Honest limits

A skill is instructions, not enforcement. It is only as strict as the
agent that loads it and the human who holds the gates. It will slow
down the first five minutes of a build to save the next five hours of
rework; for a one-line fix, Gate 0 scales down to one sentence.

## License

MIT. Use it, fork it, make it stricter.
