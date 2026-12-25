# Anti-slop data — measured tells, sources, and checks

Checked 2026-12-25. Gate 4 of Shipproof runs on this file, not on taste.
Every tell below carries an evidence tier and a measurable check. A tell is
a quality signal, never proof that AI made the work: every marker here also
occurs in human work, and population signals cannot judge one artifact.

Evidence tiers:

- **[standard]** published standard (W3C WCAG 2.2)
- **[policy]** official platform policy (YouTube Help)
- **[research]** peer-reviewed or large-scale measured research
- **[detector]** deterministic rule in a shipped open-source detector
  (impeccable, hallmark slop-test, taste-skill pre-flight) — the rule is
  code, so it can be re-run, but its taste basis is practitioner consensus
- **[heuristic]** practitioner heuristic, no direct source; weakest signal,
  never enough alone to fail a gate

How to use: run the checks for the output type you shipped. Fix every
[standard]/[policy] failure. Fix [research]/[detector] tells unless you can
name the deliberate reason they are there. Treat [heuristic] tells as a
prompt to look again, not a verdict.

## What "slop" means in the research

Shaib et al. (2025), summarised in Columbia SIPA's *AI Slop and the
Information Ecosystem* (June 2026), measure slop on three dimensions:
(1) information utility, (2) information quality / factuality,
(3) style quality. Cambridge Dictionary added "slop" in June 2025 as
internet content "of very low quality, especially when it is created by
artificial intelligence". The four categories below map to those
dimensions: writing and code carry factuality, visual and media carry
style, all four carry utility (does it do the job it claims?).

- https://igp.sipa.columbia.edu/sites/igp/files/2026-06/AI%20Slop%20and%20the%20Information%20Ecosystem_IGP%20Report.pdf

## 1. Visual (pages, UI, thumbnails, design)

| Tell | Tier | Measurable check | Source |
|---|---|---|---|
| Text contrast below 4.5:1 (normal) or 3:1 (large: 24px+, or 18.66px+ bold); UI parts and meaningful graphics below 3:1 | [standard] | Compute relative-luminance ratio (L1+0.05)/(L2+0.05) for every text/background and control/background pair; ratios are not rounded, 4.499:1 fails | WCAG 2.2 SC 1.4.3, 1.4.11 — https://www.w3.org/TR/2023/REC-WCAG22-20231005/ |
| Pointer targets under 24×24 CSS px without spacing | [standard] | Measure rendered target boxes at real viewport | WCAG 2.2 SC 2.5.8 |
| Horizontal scroll, clipped or occluded text at 320/375/414/768px | [standard] + [detector] | Render at those widths; check `scrollWidth <= clientWidth`, no text cut off | WCAG 2.2 SC 1.4.10 (reflow, 320px); hallmark slop-test responsive gates — https://github.com/Nutlope/hallmark |
| Side-tab accent border: thick coloured stripe down one card edge | [detector] | Inspect card borders: one side ≥3px accent while others hairline/none. Registry calls it the most recognisable AI-UI tell | impeccable `side-tab` — https://github.com/pbakaus/impeccable |
| Icon-tile stack: rounded-square icon above every heading in a 3-equal-column card grid | [detector] | Count feature cards: equal columns + icon-above-heading repeated ≥3 | impeccable `icon-tile-stack`; hallmark visual gate 3 |
| Purple/violet-to-blue gradient, cyan-on-dark, gradient text (`background-clip: text`), dark mode with coloured glow shadows | [detector] | Grep CSS for gradient hues in violet/blue range, gradient text, zero-offset chromatic box-shadow on dark | impeccable `ai-color-palette`, `gradient-text`, `dark-glow`; hallmark visual gate 2; taste-skill anti-default list — https://github.com/Leonxlnx/taste-skill |
| Nested cards, card-in-card, hairline border + wide soft shadow combo | [detector] | DOM depth of card-like containers; border width vs shadow blur ratio | impeccable `nested-cards`, `gpt-thin-border-wide-shadow`; hallmark visual gate 4 |
| Flat type hierarchy: sizes too close, everything same weight; oversized H1; tiny body/UI text; line length too long; all-caps body | [detector] | List computed font sizes: heading/body ratio, body px, characters per line (flag >~80), uppercase share of body text | impeccable typography group (12 rules: `flat-type-hierarchy`, `tiny-text`, `line-length`, `all-caps-body`, …) |
| Overused default font as display face (Inter, Roboto, Open Sans, Poppins, Lato, Montserrat, system default) with no brand reason | [detector] | Read `font-family` stack; flag if display face is a default and no token/brand justification exists | impeccable `overused-font`; hallmark visual gate 1 |
| Centred-everything hero: eyebrow + title + lede + CTA all on one centred axis, 100vh | [detector] | Count centred hero elements; >2 on the same axis fails hallmark's gate | hallmark visual gate 6 |
| Generic macrostructure: Hero → 3 features → CTA → footer, or same structural fingerprint as the previous output in the project | [detector] | Compare section sequence against the template and against the last shipped page | hallmark structural gate 8; taste-skill brief-inference/anti-default discipline |
| Eyebrow label chip above every heading; one coloured word in every headline; giant stat + small label template | [detector] | Count eyebrow chips per page (hallmark caps at 1–2), coloured-word headlines, stat blocks | hallmark anti-patterns; impeccable `hero-eyebrow-chip` |
| Invented metrics, testimonials, logos, case-study counts; fake browser/phone/IDE chrome drawn around screenshots | [detector] + [research] | Every number/logo/quote must trace to a supplied or checked source; any drawn UI frame is a fail | hallmark gates 56–57 (content integrity); factuality dimension, Shaib et al. above |
| Pure `#000` / `#fff` as base colour; inline colour/font values bypassing design tokens | [detector] | Grep for `#000`, `#fff`, raw hex/font outside token definitions | hallmark visual gate 7, token gate; impeccable colour group |
| `transition: all`; bounce/elastic easing; infinite-loop micro-animations everywhere | [detector] | Grep transitions and animation declarations; count looping animations | hallmark microinteraction gates; impeccable motion rules; taste-skill anti-default list |
| Decorative arrows/circles, glassmorphism on everything, uniform rounded corners on every element | [heuristic] | Visual pass only; count arrow ornaments and glass cards. Weak signal — folk tell, no official source, never fails alone | Practitioner consensus in hallmark/taste-skill anti-default lists; labelled heuristic here |

Pre-emit self-critique (hallmark): before the gate sweep, score the output
1–5 on Philosophy, Hierarchy, Execution, Specificity, Restraint, Variety.
Any axis under 3 means revise first. Shipproof Gate 4 adopts the axes;
the score is judgement, so record it, do not hide it.

## 2. Writing (copy, scripts, docs, posts)

| Tell | Tier | Measurable check | Source |
|---|---|---|---|
| Excess style vocabulary: delves (28.0× expected), underscores (13.8×), showcasing (10.7×), meticulous, intricate, pivotal, landscape, realm, tapestry, elevate, leverage, seamless, robust, game-changer | [research] | Count marker words per 1,000 words; a cluster (≥3 distinct markers in a short text) is the signal, one word proves nothing. Population method — cannot judge one text alone | Kobak et al., *Science Advances* 2025: 15.1M PubMed abstracts, excess-word analysis; 379 excess style words in 2024, 66% verbs, 14% adjectives; ≥13.5% of 2024 abstracts LLM-processed (lower bound) — https://doi.org/10.1126/sciadv.adt3813 |
| Unsourced claims and numbers ("research shows 95%", invented stats, fake citations) | [research] + [policy] | Every number/claim traces to a named, checked source; unverifiable = label "not verified" or cut | Factuality dimension, Shaib et al.; YouTube AI-disclosure/Community Guidelines — https://support.google.com/youtube/answer/14328491 |
| Clickbait promise the content does not pay off (title/thumbnail vs body mismatch) | [policy] | State the promise in one line, point at where the content pays it; no payoff point = fail | YouTube spam/thumbnails policy bars misleading packaging that does not deliver |
| Template/interchangeable content: swap the topic nouns and the text still works; same structure as the last output | [policy] | The swap test; compare structure against previous outputs in the series | YouTube "inauthentic content" policy (renamed from repetitious, 15 July 2025): mass-produced template content without original insight — https://support.google.com/youtube/community-guide/271248162 |
| Repetition: heading, body, and caption say the same sentence; uniform sentence rhythm; filler phrases | [research] + [heuristic] | Repeated n-grams across sections; sentence-length variance near zero over a long passage. Cut-offs are local heuristics | Lower lexical diversity / repetitive phrasing reported in stylometric survey literature; exact thresholds not standardised |
| Weak hook: opens with small talk or throat-clearing instead of the subject | [heuristic] | First two lines must name the subject or the payoff; utility loss in Shaib terms | Practitioner practice; no official threshold |
| Caps/exclamation/emoji density as packaging | [heuristic] | Count per 100 words; low weight, style signal only | No direct source |

Marker lists go stale as models change (Kobak is a 2024 snapshot). Re-check
the vocabulary against current excess-word data before treating a word as
a tell, and never accuse a human author from word choice alone.

## 3. Code (features, scripts, tools, automation)

| Tell | Tier | Measurable check | Source |
|---|---|---|---|
| Copy-paste duplication instead of reuse: cloned blocks of 5+ lines, re-implemented helpers that already exist in the repo | [research] | Duplication scan of the diff (e.g. jscpd or token clone check); grep for existing helper before writing a new one. GitClear: copy/pasted lines 8.3% → 12.3% of changes 2021–2024; 5+-line duplicate blocks up 8× | GitClear AI Copilot Code Quality research, 211M changed lines 2020–2024 — https://gitclear-public.s3.us-west-2.amazonaws.com/The_Maintainability_Gap_August_2026_GitClear_AI_Research.pdf |
| Refactoring avoidance: only adding, never moving/extracting; new code as a structural island with few calls into existing modules | [research] | Diff shape: moved/extracted lines vs added lines; cross-file calls from new code. GitClear: refactored lines 24.1% → 9.5% of changes; cross-file calls down ~35% in later data | GitClear, ibid. |
| Short-term churn: code reverted or heavily rewritten within 2 weeks | [research] | Track own shipped slices: if a slice needs rewrite inside the session, it was shipped unproven. GitClear: churn ~3–4% (2020–2022) → 7.9% (2024) | GitClear, ibid. |
| Over-engineering: abstraction with one implementation, config for constants, framework for a script, phantom edge cases defended that cannot occur | [research] + [detector] | Count implementations per abstraction (1 = delete); list defended cases and whether each can actually happen. LLM code measured with higher cyclomatic complexity than human code in repo studies | Agarwal et al. (CMU) Cursor-adoption repo study, summarised in deai-code research index — https://github.com/golovatskygroup/deai-code |
| Error-masking: broad try/catch that swallows, silent fallbacks, defensive null checks everywhere | [research] | Grep catch blocks: each must log, rethrow, or handle a named case; count null checks vs actual nullable sources. GitClear 2026: error-masking constructs up ~47% | GitClear 2026, ibid.; CodeRabbit PR analysis reported ~2× defensive patterns in AI code (secondary summary) |
| Comment noise: comments restating the code, section-banner comments, docstrings on trivial functions | [heuristic] | Comment-to-code ratio in the diff; delete comments that add no why | Practitioner consensus (deai-code pattern list); no direct measurement standard |
| Test smells: tests that assert mocks, snapshot everything, or pass without exercising the change | [heuristic] | Mutate one line of the new logic; at least one test must fail | Practice; mutation check is the measurable part |
| Placeholder residue: TODO/lorem/example.com/fake data shipped as if real, dead code, unused imports | [detector] | Grep diff for TODO, lorem, example, placeholder, unused symbols via linter | taste-skill copy-lint residue rules; hallmark content-integrity gates |

## 4. Media (video, audio, images)

| Tell | Tier | Measurable check | Source |
|---|---|---|---|
| No captions/subtitles on prerecorded audio content | [standard] | Caption track present, or burned-in subtitles verified in frames | WCAG 2.2 SC 1.2.2 |
| Static/slideshow video: frozen frames, scrolling text, little narrative movement | [policy] + [heuristic] | Sample frames across the timeline; frozen-frame share and longest static stretch measured, threshold is local | YouTube inauthentic-content examples name slideshows/scrolling text — https://support.google.com/youtube/community-guide/271248162 |
| Undisclosed realistic AI alteration (real person made to say/do something, altered real event, realistic scene that did not occur) | [policy] | Disclosure set where the platform requires it; check before upload | YouTube AI disclosure policy — https://support.google.com/youtube/answer/14328491 |
| Reused material without significant original commentary or modification, even with permission | [policy] | Name the original contribution per reused segment; none = fail | YouTube reused-content policy, ibid. |
| Export defects: black/flash frames, letterbox bars, silent audio track, low resolution, subtitle mistimed against voice | [heuristic] | Frame extraction + audio level check + subtitle cue vs word timestamps; measurable QA defects, not AI signs | Quality practice; reported so they are caught before delivery |
| Generic generated look: neon gradient wash, glass cards, stock-icon rows, decorative arrows in thumbnails/frames | [heuristic] | Same visual checks as section 1 applied to extracted frames; weak signal alone | Practitioner consensus; see visual table |

## What this data does not establish

- No tell here detects AI authorship. Detectors flag patterns; research
  measures populations; standards measure accessibility. None identifies
  who or what made one artifact.
- Passing every check does not make work original, accurate, or
  monetizable. Platforms judge template/reused patterns at channel or
  project level, which one artifact cannot show.
- Detector rule counts move as tools update (impeccable shipped 59–63
  rules across 2026 releases; hallmark's slop-test grew past 58 gates).
  Cite the tool and check date, not just the number.
- Habit is not evidence. "We always do it this way" never upgrades a
  [heuristic] tell; only a source does.
