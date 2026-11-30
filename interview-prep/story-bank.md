# Story Bank — Master STAR+R Stories

Your reusable interview stories. Evaluations (Block F), `interview-prep` and `interview/debrief` add to this file; `npm run star`, `negotiation-roi.mjs` and `story-provenance-check.mjs` read it. Aim for 5-10 deep stories you can bend to almost any behavioral question, not 100 shallow ones.

## Entry format

Every story is a `### ` block in exactly this shape. The readers match it literally, so:

- One field per line, each starting with its bold label.
- `**A (Action):**` is required. A block without it is invisible to `npm run star`.
- The `### ` heading and the field labels stay in **English**, whatever language the story itself is written in.
- Never paste Block F table rows here. Turn each row into a block.
- Do not add a `**Provenance:**` line when writing from an evaluation: an evaluation does not get to vouch for its own figures. Without a marker, `story-provenance-check.mjs` sorts each figure by `cv.md`: `existing` when the same number appears there in context, `supportedByResume` when `cv.md` supports the fact but not the number, otherwise `derived-unverified`.
- When the user answers for a story's figures, add `**Provenance:**` followed by exactly one of `source: cv.md`, `user-stated YYYY-MM-DD` or `user-cannot-confirm`, alone on its line. Any text after the value makes the readers ignore the marker.
- Other single-line `**Label:** value` lines are allowed and ignored by the readers. Keep tables and `#`/`##` headings out of a story, since the readers stop at them, and keep code fences out too, since their content is skipped.

```markdown
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** The context, in one line.
**T (Task):** What you were responsible for.
**A (Action):** What you did, specifically.
**R (Result):** What changed, with figures only if they are in cv.md.
**Reflection:** What you learned or would do differently.
**Best for questions about:** leadership, ambiguity, stakeholder conflict
```

## Stories

### [New Business] Leading enterprise AI sales at Paytm
**Source:** Reports #001 Emergent, #004 Okta, #005 MongoDB (merged 2026-11-30)
**Provenance:** source: cv.md
**S (Situation):** Paytm's emerging enterprise business for its Inference and Agentic AI portfolio, sold to strategic enterprise accounts.
**T (Task):** Drive enterprise sales and build executive relationships across strategic accounts.
**A (Action):** Ran full-cycle sales from outbound prospecting and executive engagement through discovery, solution positioning, commercial negotiations and closure; built pipeline through stakeholder mapping, account-based selling and C-suite engagement.
**R (Result):** Deals with ACVs in the ₹1–4 Cr range.
**Reflection:** (candidate to add)
**Best for questions about:** hunting new business, enterprise AI deals, pipeline generation

### [Complex Sales] Closing multi-stakeholder ₹1–4 Cr enterprise deals at Paytm
**Source:** Reports #001 Emergent, #004 Okta, #005 MongoDB (merged 2026-11-30)
**Provenance:** source: cv.md
**S (Situation):** Enterprise AI buying cycles involving business leadership, technology teams, procurement, finance and executive sponsors.
**T (Task):** Move opportunities from evaluation to closure.
**A (Action):** Mapped stakeholders, partnered with product, solutioning and engineering on customer-specific proposals and business cases, and led commercial negotiations.
**R (Result):** Closed deals with ACVs in the ₹1–4 Cr range.
**Reflection:** (candidate to add: which stakeholder nearly stalled the deal and what you would do earlier next time)
**Best for questions about:** complex sales cycles, multi-threading, negotiation, cross-functional deal teams

### [Discovery] Mapping enterprise workflows to AI use cases at Paytm
**Source:** Reports #001 Emergent, #004 Okta, #005 MongoDB (merged 2026-11-30)
**Provenance:** source: cv.md
**S (Situation):** Enterprise customers with complex business workflows.
**T (Task):** Find where Inference and Agentic AI would create business value.
**A (Action):** Led consultative discovery and translated workflows into Inference and Agentic AI use cases, partnering with product, solutioning and engineering on customer-specific proposals.
**R (Result):** Use cases with measurable business value (no figure in cv.md).
**Reflection:** (candidate to add)
**Best for questions about:** consultative selling, discovery, solution positioning

### [Executive Selling] ROI business cases for the C-suite at Radancy
**Source:** Reports #001 Emergent, #004 Okta, #005 MongoDB (merged 2026-11-30)
**Provenance:** source: cv.md
**S (Situation):** Selling enterprise SaaS to Fortune 500 organisations across India and Singapore.
**T (Task):** Convert senior decision-maker meetings into deals against a $1M+ annual target.
**A (Action):** Created and delivered ROI-driven business cases and executive presentations to C-suite stakeholders, working with solution consultants on customised proposals.
**R (Result):** Meeting-to-deal conversion improved by 35%; 110–120% of quota; deals averaging $80K–$150K ACV.
**Reflection:** (candidate to add)
**Best for questions about:** C-level engagement, business value selling, quota attainment

### [Expansion] Growing enterprise accounts at Radancy
**Source:** Reports #001 Emergent, #004 Okta, #005 MongoDB (merged 2026-11-30)
**Provenance:** source: cv.md
**S (Situation):** Existing enterprise accounts across India and Singapore.
**T (Task):** Grow revenue within key accounts.
**A (Action):** Worked with marketing, product and leadership to share market insights and strengthen go-to-market strategy across key accounts.
**R (Result):** Recognised for expanding enterprise accounts and contributing to double-digit regional revenue growth.
**Reflection:** (candidate to add)
**Best for questions about:** land and expand, account management, cross-functional collaboration
