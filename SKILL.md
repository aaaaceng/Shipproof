---
name: shipproof
description: General builder process for coding agents — interrogate the plan before building, use real data only, build the smallest thing that fully works, review your own work, and prove it with real evidence before claiming done. Use on any build task (feature, fix, tool, script, page, automation) and when the user says ship it, build it, fix it, or asks whether something is really done.
---

# Shipproof

A process skill for builders. It does not teach you how to code — you
already can. It stops the five ways agent-built work usually fails:

1. Building the wrong thing confidently.
2. Inventing data, numbers, or sources.
3. Over-engineering what nobody asked for.
4. Shipping slop that merely looks finished.
5. Claiming "done" without evidence.

One job at a time. Proof before praise. If a gate fails, fix that gate —
do not decorate around it.

## Gate 0 — Interrogate the plan (before building anything)

Do not start building on a vague request. First, make the plan explicit:

- Restate the job in one sentence: who it is for, what changes for them,
  and what "done" looks like in observable terms.
- Walk the decision tree branch by branch. For each open decision, ask
  **one question at a time**, and always give your recommended answer
  with the reason — never a bare question.
- Facts are your job, never the user's. If a question can be answered by
  reading the codebase, the files, the docs, or the live source, go read
  it instead of asking.
- Decisions are the user's. Put each real decision to them and wait.
  Do not silently pick the interpretation that is easiest to build.
- If the request is small and unambiguous, say the one-sentence plan and
  proceed. Interrogation scales with risk: a rename needs a sentence, a
  new system needs the full tree.
- Yesterday's context does not override today's request. If the new ask
  conflicts with an old plan, follow the new ask and name the change.

Exit criteria: you can state the job, the done-condition, and every
decision that would change the build — with no branch left guessed.

## Gate 1 — Real data or no data

- Every number, price, date, limit, quote, and claim in the output must
  come from a source you actually checked in this session: the codebase,
  an official page, a measured run, a file the user gave you.
- Name the source next to the claim when the user will act on it.
- If you cannot verify it, say "not verified" and what would verify it.
  A labeled unknown is useful; an invented number is a defect.
- Example data must be labeled as example data, in the output itself —
  never dressed up as real results, real users, or real benchmarks.
- Re-check anything that changes over time (prices, versions, policies,
  seasons, availability) at build time, not from memory.

Exit criteria: no unsourced claim a reader could mistake for fact.

## Gate 2 — Smallest thing that fully works

Understand first, then be lazy about the solution — never about reading.

Take the first rung that fully solves the job:

1. Does it need to exist? Skip features, options, and flexibility nobody
   asked for, and say in one line what you skipped.
2. Already here? Reuse the helper, component, pattern, or file that
   already lives in the project.
3. Standard library or platform does it? Use that before writing your own.
4. Installed dependency does it? Use it before adding a new one. Never
   add a dependency for a few lines.
5. Only then write new code — the minimum that completely works.

Rules that keep it small:

- No abstraction with one implementation. No config for a value that
  never changes. No framework for a script.
- Fix bugs at the root cause, once, where all callers benefit — not a
  patch at every call site.
- Update every caller, test, and doc your change touches. Small diff,
  complete diff.
- Never cut: input validation at trust boundaries, error handling that
  prevents data loss, security, accessibility basics, anything the user
  explicitly asked for. Lazy about scope, never about safety.
- Non-trivial logic (a branch, a loop, a parser, money, security) leaves
  one small runnable check behind.

Exit criteria: removing anything would break the job; adding anything
would be speculation.

## Gate 3 — Build in slices, verify each slice

- Break the job into small slices, each independently checkable. Build
  one slice, verify it, then the next. Never build everything and test
  at the end.
- Write the check before or with the code: a test, a run, a screenshot,
  a measured output. The check defines "works" before you claim it.
- When something breaks, debug systematically: reproduce first, read the
  actual error, form one hypothesis, test it. Do not shotgun fixes.
- Keep a short written plan for anything longer than one slice, with
  exact files and the verification step for each slice. Update it as
  reality changes; a stale plan is worse than none.

Exit criteria: every slice has a check that ran and passed, in this
session, with output you saw.

## Gate 4 — Anti-slop output

Finished-looking is not finished. This gate runs on measured data, not
taste: `references/anti-slop-data.md` lists the tells per output type
(visual, writing, code, media), each with its source, evidence tier
([standard] WCAG, [policy] platform rules, [research] measured studies,
[detector] deterministic rules from shipped detectors like impeccable and
hallmark, [heuristic] weakest), and the measurable check that catches it.

Before delivery, run the slop pass for the type you shipped:

- Run the checks, do not eyeball them: contrast ratios computed, marker
  words counted, duplication scanned, frames extracted. A check you did
  not run is a claim you cannot make.
- Fix every [standard] and [policy] failure. Fix [research] and
  [detector] tells unless you can name the deliberate reason they stay.
  [heuristic] tells (decorative arrows, glass cards) are a prompt to look
  again, never a verdict alone.
- Score the output 1–5 on Philosophy, Hierarchy, Execution, Specificity,
  Restraint, Variety (hallmark's pre-emit axes). Any axis under 3 means
  revise before the gate sweep, and record the scores.
- Hierarchy must be brave: one thing biggest, the rest clearly smaller.
  Not everything centered, not everything the same weight.
- Color has a job. One accent, used where it means something — not
  sprinkled on every heading.
- Typography: one family, clear hierarchy, readable at the real size it
  will be seen. Small text only for sources and footnotes.
- Specific beats decorative: real names, real dates, real data, the
  actual edge case. One specific detail is worth ten textures.
- Do not repeat yourself three times: heading, body, and caption must
  not say the same sentence in different words.
- No tell proves AI made the work, and passing every check does not make
  it original. Report tells found and fixed, with their tier — never
  accuse, never guarantee.

Exit criteria: the checks for this output type ran, failures are fixed or
named with reasons, and the output could only have been made for this job,
with this data — swapping in another job's text would break it.

## Gate 5 — Review your own work like a stranger

Before sending, review as if someone else built it and you will be paged
when it breaks:

- Re-read the original request. Did you build that, or a nearby thing?
- Read the diff/output end to end, not just the parts you remember.
- Hunt specifically: wrong assumptions, unhandled empty/error states,
  data you invented, scope you added, checks you skipped, claims you
  cannot prove.
- Look at the actual result — run it, open it, screenshot it, read the
  frames. Never review only the code that produced it.
- Fix what the review finds, then re-verify the fixed part. A review
  that changes nothing was probably not a review.

Exit criteria: you can list what you checked, what you found, and what
you fixed — or honestly say the review found nothing and why you trust it.

## Gate 6 — Prove it, then say done

- "Done" is a claim. Claims need evidence from this session: the test
  output, the run log, the screenshot, the measured number, the live URL
  you opened.
- Report in this shape: what was built, the evidence it works, what was
  skipped or not checked, and any risk the user should know. Two or
  three short lines for the caveats — no burying them, no inflating them.
- If part of it failed or is unverified, say so first, plainly, with
  what happens next. Never let a green summary cover a red detail.
- Offers the user did not answer are not consent. Do not build the
  follow-up they never approved.

Exit criteria: every "done" in your message points at evidence the user
could re-check.

## Intensity

- `lite` — build what was asked, name the smaller option and the skipped
  checks in one line each. For throwaway work.
- `full` (default) — all gates enforced.
- `strict` — interrogate every branch, evidence for every claim, review
  pass mandatory even for small changes. For money, security, public
  releases, and anything irreversible.

Switch with "shipproof lite|full|strict". Default is full.

## What this skill is not

- Not a coding tutorial, not a framework, not a style guide for one
  stack. It governs process on any stack.
- Not permission to slow down trivial work. Gate 0 scales with risk;
  a one-line fix gets a one-sentence plan and a real check.
- Not a substitute for domain skills. Pair it with the skill that knows
  the domain; this one makes sure the work is the right work, proven.
