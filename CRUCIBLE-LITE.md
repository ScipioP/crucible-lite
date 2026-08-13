# Crucible Lite — the lenses

A **public starter set** for adversarially reviewing AI output, analysis, or strategy. Walk each lens with one rule: **find the strongest failure, not a nitpick.** A lens that returns "fine" either found nothing real or wasn't pushed hard enough.

> This is a public subset. The full Crucible protocol — the complete lenses, their weighting, and how findings are adjudicated — is proprietary.

| Lens | The question it forces |
|---|---|
| **1. Evidence** | Is every load-bearing claim actually supported — or asserted confidently and left to stand? Which one has the thinnest support? |
| **2. Assumptions** | What must be true for this to hold? Name the weakest, least-tested assumption — the one that, if wrong, takes the rest with it. |
| **3. Failure under pressure** | Where does this break when a hostile expert, a regulator, or an edge case hits it? Attack it the way the room will. |
| **4. The alternative reading** | Is there a simpler, or an opposite, explanation of the same evidence that the work ignored? Why is *this* one right and that one wrong? |
| **5. Missing context** | What was left out that the decision-maker needs — and would its absence change the answer? Silence is a finding. |
| **6. Overconfidence** | Where is the certainty higher than the evidence warrants? Flag false precision, unhedged claims, and anything that smells like a confident hallucination. |
| **7. Reproducibility** | Would an independent redo reach the same result? Can each key number be traced to a source, or does the chain break somewhere? |
| **8. The room test** | Put it in front of the actual board / minister / reviewer. What is the *first* thing they attack — and does it survive? |

---

## Turn findings into a decision

Don't hand back a list of everything. For each real finding, score it:

- **Damage** — if this went unchallenged into the decision, how bad? (low / med / high / fatal)
- **Likelihood** — how likely is it actually wrong or to surface? (low / med / high)

Then return a **ranked shortlist**, most-damaging first — a decision-maker's list of *what to fix or defend*, not a wall of caveats. Anything that isn't load-bearing gets cut.

**Verdict line:**
- **SHIP** — nothing fatal survives; listed fixes are cosmetic.
- **FIX-THEN-SHIP** — specific, listed items must be resolved first.
- **HOLD** — a fatal or unresolved finding sits on the critical path.

---
*Crucible Lite · [michaeljoseph.ai/methods/crucible](https://michaeljoseph.ai/methods/crucible/)*
