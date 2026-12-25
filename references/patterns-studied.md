# Patterns studied (and what was deliberately not copied)

This skill was written from scratch. Before writing it, the public
READMEs of the most-starred coding-agent process skills on GitHub were
studied for *why they work* — the pattern, not the text. No wording,
structure, or examples were copied from any of them.

Checked 25 December 2026:

- **mattpocock/skills** — "Skills for real engineers, not vibe coding."
  The README is organized around named failure modes ("The Agent Didn't
  Do What I Want") and gives each a fix. Its most popular skill is an
  interview: walk the decision tree one question at a time, recommend an
  answer for each, look up facts yourself instead of asking.
  Pattern taken: *name the failure mode, gate it before building.*
- **obra/superpowers** — a full methodology as composable skills with a
  bootstrap that makes them fire automatically. Fixed order:
  brainstorming, workspace, written plan in 2–5 minute tasks, execution,
  test-first, review, finish. Each step's artifact is the next step's
  input; skipping a step starves the next one.
  Pattern taken: *ordered gates where each gate's output feeds the next,
  and verification is mandatory, not suggested.*
- **DietrichGebert/ponytail** — one prompt, one persona: the laziest
  senior dev. A ladder (does it need to exist → reuse → stdlib →
  installed dep → minimum new code), intensity levels, benchmark numbers
  in the README, and a hard list of what is never cut (validation,
  security, accessibility). Every reply ends with what was skipped.
  Pattern taken: *smallest complete change, intensity levels, and
  reporting what you skipped as part of done.*
- **addyosmani/agent-skills** — lifecycle phases Define → Plan → Build →
  Verify → Review → Ship, one command per phase, quality gates between
  phases, human approval before autonomous building. Contributing rules:
  skills must be specific, verifiable with evidence, battle-tested,
  minimal.
  Pattern taken: *phase gates with evidence-based exit criteria, and a
  human decision point before the expensive part.*

## Why these are the most-starred skills on GitHub

The shared lesson across all four: the bottleneck is not coding ability,
it is process. Agents build the wrong thing, over-build it, and claim
done without proof. The winning skills encode *behavior* — interrogate,
shrink, verify, review — as enforceable gates with observable exit
criteria, in one SKILL.md that works across agents.

## What this skill adds

The four above are coding-only. Shipproof generalizes the same
gates to any builder output — code, tools, pages, scripts, automation,
documents, media — and adds two gates the coding skills treat lightly:

1. **Real data or no data** (Gate 1): sourced claims, labeled unknowns,
   no invented numbers dressed as results.
2. **Anti-slop output** (Gate 4): the finished-looking-but-generic test,
   applied to anything a human will see.

Both come from production use, where invented data and generic output —
not code quality — were the failures that actually shipped.
