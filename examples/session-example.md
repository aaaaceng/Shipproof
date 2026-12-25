# Example session: same request, with and without the gates

Request: "Make me a landing page for my tool, with pricing and stats."

## Without the gates (the usual failure)

The agent immediately generates a page: purple-blue gradient, glassy
cards, decorative arrows, "10,000+ happy users", "99.9% uptime",
three pricing tiers invented on the spot, everything centered, one
word of the headline in accent color. It reports: "Done! Modern,
responsive landing page with pricing and stats."

Every number is invented. The pricing was never decided. It looks like
every other AI page. Nothing was verified. "Done" has no evidence.

## With Shipproof

**Gate 0 — Interrogate.** One sentence back: "A page that gets a
visitor to install the tool; done means it loads fast, states the real
price, and the install command works." Then one question at a time,
each with a recommendation: Is it actually paid, or free with a paid
tier later? (Recommend: free now, pricing section only when a price
exists.) Facts — current version, install command, supported platforms
— are read from the repo, not asked.

**Gate 1 — Real data.** No user count exists, so no user count is
shown. Stats that do exist (version, size, platforms, license) come
from the repo and are labeled with where they came from.

**Gate 2 — Smallest complete thing.** One static page, no framework,
no build step, system font stack. Skipped, stated in one line: "No
pricing tiers — no price exists yet; add when it does."

**Gate 3 — Slices.** Structure first, opened in a browser. Then
content, re-opened. Then the install command, actually run in a clean
folder to prove it works.

**Gate 4 — Anti-slop.** No gradient, no glass, no decorative arrows.
One accent color on the install button only. Headline left-aligned,
biggest thing on the page. One specific detail: the real terminal
output of the tool doing its one job.

**Gate 5 — Self-review.** Re-read the request: install-focused page —
yes. Hunt: empty state on mobile width (checked, fixed), invented
claims (none), added scope (a newsletter form nobody asked for —
removed).

**Gate 6 — Proof.** Report: "Page built, single file, no build step.
Evidence: screenshot at desktop and mobile width attached; install
command run clean in 4s, output below. Skipped: pricing section (no
price yet), analytics. Risk: untested on Safari."

Same request. The difference is not talent — it is gates.
