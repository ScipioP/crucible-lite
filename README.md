# Crucible Lite

**Stress-test AI output before it reaches a decision-maker.**

Built by [Michael Joseph](https://michaeljoseph.ai) for institutions across the US and EMEA, including Lebanon and the Gulf.

Crucible Lite is a lightweight, public version of **Crucible** — [Michael Joseph's](https://michaeljoseph.ai) method for **adversarial verification of AI systems and analysis**. It applies independent, skeptical review across multiple lenses to surface what is *fragile, unproven, or wrong* — while it's still cheap to fix, not after it has shipped.

> AI and analysis fail most expensively at the **last mile** — in front of a board, a regulator, or a codebase, where a plausible answer turns out to be wrong under pressure. The people who built it are the least able to see its blind spots. Crucible finds those failures first.

Crucible does **not** return "looks good." It returns the specific points where the work is likely to break, **ranked by how much damage each would do if it went unchallenged.**

---

## Use it in 30 seconds

- **On any AI output / analysis / strategy:** paste [`prompt.md`](./prompt.md) + the work into any capable model. It runs the lenses and returns a ranked break-point shortlist.
- **By hand, in a review:** walk the lenses in [`CRUCIBLE-LITE.md`](./CRUCIBLE-LITE.md).
- **See it in action:** [`examples/`](./examples/).

## When to run it

- Before an **AI system** goes into production in a regulated or high-stakes setting.
- Before an **analysis, recommendation, or strategy** reaches a board, a minister, or an investment committee.
- Before an **agent** is given authority to act.

If a confident output is about to drive a real decision, run it through the crucible first.

---

## What Crucible Lite is — and isn't

This repo is a **public starter set of lenses** and a working prompt. It is deliberately a *subset*: the full **Crucible** protocol — the complete set of lenses, how they're weighted, and how findings are adjudicated — is proprietary to [Epirroi](https://epirroi.com) and is not published here. What's public is the **discipline**: nothing consequential reaches a decision without being adversarially tested first.

**Aperture opens it; Crucible proves it.** [Aperture](https://github.com/ScipioP/aperture-lite) frames the right problem before you build. Crucible proves the result before you ship. Together they bracket the work — which is why it survives contact with the room where the decision is made.

Learn more: **[michaeljoseph.ai/methods/crucible](https://michaeljoseph.ai/methods/crucible/)**

## License

Tooling and prompts: MIT ([`LICENSE`](./LICENSE)) — use them, fork them, ship AI that holds up.
The **Crucible** method, name, and internal protocol are the intellectual property of Michael Joseph / Epirroi.

---
*By [Michael Joseph](https://michaeljoseph.ai) — Founder & CSO, Epirroi. AI strategy, governance, and systems for governments, boards, and regulated enterprises.*
