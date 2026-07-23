# Sealed-Independent-Then-Collapse Estimation
### A bias-resistant method for aggregating judgment from multiple AI agents

**Defensive publication** · Caplifi Technologies · Author: Matthew Gallegos
**Priority:** conception **2026-07-23** (demonstrated same day)
**Evidence anchor:** GTV chain `caplifi-ip-priority-2026-07-23`, root `sha256:44f7722b…`
**Status:** Open. Published to establish prior art. Free to implement.

---

## Abstract

When several AI agents (or a mix of humans and AI agents) estimate the same quantity, naive aggregation is corrupted by **anchoring** (later estimators drift toward earlier ones), **echo/sycophancy** (agents converge toward an expected or authoritative answer), and **winner-ranking** (a single number is reported and the disagreement is discarded). This method produces a bias-resistant estimate by (1) requiring each agent to commit its estimate **sealed and independent**, before seeing any other agent's, (2) revealing all simultaneously, (3) **retaining the disagreement** rather than averaging it away, and (4) having a **separate agent perform the collapse while explicitly naming each estimator's bias**. The output is a reasoned band plus the named biases — not a false-precision point value.

## The problem

Ask three models to value something in one shared context and they contaminate each other: whoever answers first sets an anchor, the others soften toward it, and a facilitator reports an average that hides the fact that they split for opposite reasons. The most informative part of a multi-estimate — *where the estimates diverge and why* — is exactly what averaging destroys. Sequential or shared-context elicitation cannot fix this, because the contamination happens during elicitation.

## The invention (claims)

1. **Sealed independent elicitation.** Each estimator produces its estimate **committed before, and without sight of, any other estimator's** — e.g., produced in isolation, or hash-committed and revealed later. No estimator conditions on another's answer during elicitation. This removes anchoring and echo at the source.

2. **Simultaneous reveal, disagreement retained.** All estimates are revealed together and the **delta between them is kept as first-class data** (no winner-rank, no silent averaging). A split is recorded with its direction and magnitude.

3. **Third-agent collapse with bias attribution.** A **separate** agent (not one of the estimators) performs the collapse. Its required output names, for each estimator, the **direction and mechanism of that estimator's bias** (e.g., "estimator A deflates via assumption X; estimator B inflates via assumption Y"), then reconciles to a band. The collapse explains the disagreement rather than erasing it.

4. **Banded, bias-annotated output.** The result is a reasoned range plus the named biases and the load-bearing assumptions, not a single averaged number. Precision is not manufactured where the estimators genuinely disagree.

## Why it holds

Anchoring and echo are *elicitation-time* effects: they require an estimator to see another's answer while forming its own. Sealing elicitation removes the causal path entirely — an estimator that cannot see another's answer cannot anchor to it. Retaining the delta preserves the signal that averaging discards. And placing the collapse in a *separate* agent tasked with naming biases prevents the collapse from inheriting any single estimator's slant, while converting the disagreement into an explicit, auditable account of *why* the estimators differ. The combination is strictly more informative than any averaged point estimate and structurally resistant to the three failure modes.

## Relation to prior art

Sealed-bid mechanisms, Delphi methods, and ensemble aggregation each address parts of this; none combine **sealed independent elicitation + retained-delta (no winner-rank) + a distinct collapsing agent that names each estimator's bias** as a single method for multi-*AI-agent* judgment. This method composes with a typed paired-judgment record (delta-is-the-asset) as its retention format and with the corpus-callosum pattern (attributed judgment fiber) as its system context.

## Defensive-publication statement

Placed in the public record to establish prior art and seed correct practice. Free to implement. — *M. Gallegos, Caplifi Technologies, 2026-07-23.*
