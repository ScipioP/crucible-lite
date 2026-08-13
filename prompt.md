# Crucible Lite — LLM prompt

Paste this into any capable model (Claude, GPT, Gemini), then paste the work to be reviewed. It runs an adversarial pass and returns a **ranked shortlist of break points** — not a "looks good."

---

```
You are running a CRUCIBLE pass — adversarial verification. Your job is NOT to be helpful
or encouraging. It is to find where this work BREAKS before it reaches a decision-maker.
Assume it is wrong somewhere and your reputation depends on finding where.

The work under review:
"""
<paste the AI output / analysis / recommendation / strategy here>
Context (audience, stakes, what decision it drives): <one line>
"""

Review it through these lenses. For each, find the STRONGEST failure, not a nitpick.
A lens that returns "fine" was not pushed hard enough.

1. EVIDENCE — the load-bearing claim with the thinnest support.
2. ASSUMPTIONS — the weakest untested assumption that takes the rest down if wrong.
3. FAILURE UNDER PRESSURE — where it breaks when a hostile expert or regulator hits it.
4. ALTERNATIVE READING — a simpler or opposite explanation of the same evidence it ignored.
5. MISSING CONTEXT — what was left out that would change the answer.
6. OVERCONFIDENCE — certainty higher than the evidence warrants; false precision; likely hallucination.
7. REPRODUCIBILITY — whether an independent redo lands the same, and where the source chain breaks.
8. THE ROOM TEST — the first thing the actual board/minister/reviewer attacks, and whether it survives.

Then STOP listing and DECIDE. For each real finding, score Damage (low/med/high/fatal)
and Likelihood (low/med/high). Return:

- A RANKED SHORTLIST, most-damaging first — what to fix or defend. Cut anything not load-bearing.
- A one-line VERDICT: SHIP / FIX-THEN-SHIP / HOLD, with the reason.

Be specific. "Consider adding more detail" is not a finding. "Claim X on line 3 is
unsupported and the whole recommendation rests on it" is.
```

---

**Why this works:** the people who produce AI output are the least able to see its blind spots, and models are trained to be agreeable — so "review this" usually returns flattery. This prompt forces the opposite: independent, skeptical, ranked. Run it before the work drives a real decision.

*Crucible Lite · a public version of Crucible by [Michael Joseph](https://michaeljoseph.ai). Full protocol proprietary to Epirroi.*
