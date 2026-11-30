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

### [Quota] Over-delivering an enterprise AI quota at Paytm
**Source:** Report #004 — Okta — Enterprise Account Executive, Bengaluru
**S (Situation):** Paytm's emerging enterprise business for its Inference and Agentic AI portfolio, sold to strategic enterprise accounts.
**T (Task):** Own a ₹8 Cr annual quota across strategic enterprise accounts.
**A (Action):** Built pipeline through targeted outbound prospecting, stakeholder mapping, account-based selling and C-suite engagement; ran consultative discovery that turned customer workflows into AI use cases.
**R (Result):** Consistently delivered 140% of quota.
**Reflection:** To personalize: which habit drove the over-attainment and how it carries over to a new territory.
**Best for questions about:** quota attainment, pipeline generation, new business, territory planning

### [Complex deals] Closing a multi-stakeholder ₹1–4 Cr enterprise deal
**Source:** Report #004 — Okta — Enterprise Account Executive, Bengaluru
**S (Situation):** Enterprise buying cycles at Paytm involving business leadership, technology teams, procurement, finance and executive sponsors.
**T (Task):** Move an opportunity from evaluation to closure.
**A (Action):** Mapped stakeholders, partnered with product, solutioning and engineering on a customer-specific proposal and business case, and led commercial negotiations.
**R (Result):** Closed deals with ACVs in the ₹1–4 Cr range.
**Reflection:** To personalize: which stakeholder nearly stalled the deal and what you would do earlier next time.
**Best for questions about:** complex sales cycles, negotiation, cross-functional deal teams, executive sponsors

### [Executive selling] ROI business cases for the C-suite at Radancy
**Source:** Report #004 — Okta — Enterprise Account Executive, Bengaluru
**S (Situation):** Selling enterprise SaaS to Fortune 500 organizations across India and Singapore.
**T (Task):** Convert senior decision-maker meetings into deals against a $1M+ annual target.
**A (Action):** Created and delivered ROI-driven business cases and executive presentations to C-suite stakeholders, working with solution consultants on customized proposals.
**R (Result):** Meeting-to-deal conversion improved by 35%; 110–120% of quota; deals averaging $80K–$150K ACV.
**Reflection:** To personalize.
**Best for questions about:** C-level engagement, business value selling, executive presence

### [Expansion] Growing enterprise accounts at Radancy
**Source:** Report #004 — Okta — Enterprise Account Executive, Bengaluru
**S (Situation):** Existing enterprise accounts across India and Singapore.
**T (Task):** Grow revenue within key accounts.
**A (Action):** Worked with marketing, product and leadership to share market insights and strengthen go-to-market strategy across key accounts.
**R (Result):** Recognized for expanding enterprise accounts and contributing to double-digit regional revenue growth.
**Reflection:** To personalize.
**Best for questions about:** land and expand, account management, upsell, cross-functional collaboration

### [Overachievement] Paytm AI Quota Overachievement
**Source:** Report #005 — MongoDB — Regional Director, Enterprise, Growth
**S (Situation):** Paytm's emerging Inference and Agentic AI portfolio needed enterprise revenue.
**T (Task):** Own a ₹8 Cr annual quota across strategic enterprise accounts.
**A (Action):** Ran full-cycle enterprise sales: outbound prospecting, stakeholder mapping, C-suite engagement, consultative discovery that turned workflows into AI use cases, and commercial negotiation.
**R (Result):** 140% of quota, with deals at ₹1–4 Cr ACV.
**Reflection:** To be completed by the candidate.
**Best for questions about:** quota attainment, enterprise AI selling, new business

### [Business Value] Radancy C-Suite ROI Business Cases
**Source:** Report #005 — MongoDB — Regional Director, Enterprise, Growth
**S (Situation):** Enterprise SaaS sales to Fortune 500 clients across India and Singapore.
**T (Task):** Convert senior-level meetings into closed deals.
**A (Action):** Built ROI-driven business cases and executive presentations for C-suite stakeholders, with solution consultants on customized proposals.
**R (Result):** Meeting-to-deal conversion up 35%; deals averaging $80K–$150K ACV.
**Reflection:** To be completed by the candidate.
**Best for questions about:** articulating business value, executive selling, champions

### [Complex Sales] Paytm Multi-Stakeholder Enterprise Cycles
**Source:** Report #005 — MongoDB — Regional Director, Enterprise, Growth
**S (Situation):** Enterprise AI deals with business, technology, procurement, finance and executive sponsors involved.
**T (Task):** Move opportunities from evaluation to closure.
**A (Action):** Mapped stakeholders, partnered with product, solutioning and engineering on customer-specific proposals and business cases, and managed each buying group through to signature.
**R (Result):** Closed enterprise deals at ₹1–4 Cr ACV within a 140% quota year.
**Reflection:** To be completed by the candidate.
**Best for questions about:** complex enterprise sales process, multi-threading, negotiation

### [Expansion] Radancy Enterprise Account Expansion
**Source:** Report #005 — MongoDB — Regional Director, Enterprise, Growth
**S (Situation):** Existing enterprise accounts at Radancy in India and Singapore.
**T (Task):** Grow revenue within key accounts.
**A (Action):** Shared market insight with marketing, product and leadership to sharpen go-to-market and win rates in key accounts.
**R (Result):** Recognized for expanding enterprise accounts and contributing to double-digit regional revenue growth.
**Reflection:** To be completed by the candidate.
**Best for questions about:** account expansion, land-and-expand, growth segment

### [New Business] Paytm AI quota over-attainment
**Source:** Report #001 — Emergent — Enterprise Account Executive
**S (Situation):** Paytm's Inference and Agentic AI portfolio, sold to strategic enterprise accounts.
**T (Task):** Own enterprise sales against a ₹8 Cr annual quota.
**A (Action):** Ran full-cycle sales from outbound prospecting and executive engagement through discovery, solution positioning, commercial negotiations and closure.
**R (Result):** 140% of quota, with ACVs of ₹1–4 Cr.
**Reflection:** (candidate to add)
**Best for questions about:** hunting new business, quota attainment, enterprise AI deals

### [Discovery] Mapping enterprise workflows to AI use cases
**Source:** Report #001 — Emergent — Enterprise Account Executive
**S (Situation):** Enterprise customers at Paytm with complex business workflows.
**T (Task):** Find where Inference and Agentic AI would create business value.
**A (Action):** Led consultative discovery and translated workflows into Inference and Agentic AI use cases, partnering with product, solutioning and engineering on customer-specific proposals.
**R (Result):** Use cases with measurable business value (no figure in cv.md).
**Reflection:** (candidate to add)
**Best for questions about:** consultative selling, discovery, solution positioning

### [Stakeholders] ROI business cases for the C-suite at Radancy
**Source:** Report #001 — Emergent — Enterprise Account Executive
**S (Situation):** Radancy enterprise SaaS sales across India and Singapore.
**T (Task):** Convert senior executive meetings into closed deals.
**A (Action):** Built and delivered ROI-driven business cases and executive presentations to C-suite stakeholders.
**R (Result):** Meeting-to-deal conversion improved by 35%.
**Reflection:** (candidate to add)
**Best for questions about:** CXO selling, storytelling, business cases
