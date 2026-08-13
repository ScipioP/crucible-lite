# Worked example — a Crucible pass that saved a board meeting

**Work under review:** A one-page recommendation to the board: *"Adopt Vendor A's LLM for claims processing — projected $4.2M/yr savings, 92% accuracy in our pilot."*
**Stakes:** Board approves a 3-year contract next week.

A normal "review this" returns: *"Strong, data-backed recommendation."* Here's what a Crucible pass returns instead.

### Ranked shortlist (most-damaging first)

| # | Finding | Lens | Damage × Likelihood |
|---|---|---|---|
| 1 | **The 92% accuracy is on a 200-claim pilot hand-picked by the vendor.** No holdout, no adversarial cases. The number that anchors the whole board decision is unaudited. | Evidence / Reproducibility | **Fatal × High** |
| 2 | **The $4.2M savings assumes 80% full automation.** Buried assumption: the 20% exceptions are the *complex, high-value* claims that still need senior adjusters — so realized savings are likely closer to $1.5M. | Assumptions | **High × High** |
| 3 | **No regulator lens.** Claims processing is a regulated function; the rec has nothing on explainability or the audit trail a regulator will demand on a denied claim. | Missing context / Room test | **High × High** |
| 4 | **"92% accuracy" is undefined** — accuracy on what, measured how? False-denial rate (the one that creates legal exposure) isn't reported at all. | Overconfidence | **High × Med** |

**Verdict: HOLD.** Do not sign a 3-year contract on a vendor-run 200-claim pilot. Before the board:
run an independent holdout evaluation with adversarial and edge cases, report the **false-denial rate** specifically, re-model savings on realistic automation, and get a regulator-readiness read.

> None of these are nitpicks — each one, unchallenged, is a live path to a failed deployment or a compliance incident. That's the difference between "looks good" and a crucible.

---
*Crucible Lite · [michaeljoseph.ai/methods/crucible](https://michaeljoseph.ai/methods/crucible/)*
