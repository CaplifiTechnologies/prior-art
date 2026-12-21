# Tripartite Outcome Typing for Multi-Agent Judgment

**Defensive Publication PUB-05**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Multi-agent AI systems; collaborative decision-making |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

A multi-agent system in which every judgment event produces one of exactly three
typed outcomes: convergence (agents agree), divergence (agents disagree and the
disagreement is preserved with attribution), or escalation (the question is
routed to a human decision-maker). The system prohibits agents from performing
artificial consensus or artificial disagreement, though the prohibition is a
policy constraint with no specified detection mechanism.

---

## Prior Art Cited

1. **ARAT** (arXiv:2607.19899, PAAMS 2026). Agents report independently to a
   routing agent emitting exactly three decision types including mandatory human
   escalation gated by a safety flag.

2. **DCI** (arXiv:2603.11781). Typed epistemic acts, first-class tension
   objects, decision packets carrying minority report preserving dissent.

3. **Wawer and Chudziak** (arXiv:2606.04223). Disagreement preserved and
   categorized into four typed states with disagreement-aware routing.

4. **Sela** (arXiv:2604.26561). Names "artificial consensus" as the failure
   mode, preserves attribution, human coherence validation.

5. **Dung argumentation labelling** (IN / OUT / UNDEC), 1995.

---

## Claim-Form Embodiments

1. A method for producing judgments in a multi-agent system, comprising: having
   each of a plurality of agents independently produce an assessment of a common
   question; comparing the assessments to determine whether they converge or
   diverge; producing a typed outcome record classified as one of: convergence,
   divergence, or escalation; wherein a divergence outcome preserves each
   agent's assessment with attribution to its author; and wherein an escalation
   outcome suspends further agent action and routes the question to a human.

2. The method of embodiment 1, wherein the type of the outcome record is a
   first-class datum that downstream processes can branch on, not an annotation
   or metadata.

3. The method of embodiment 1, wherein divergence records preserve the full text
   of each dissenting assessment, not merely the fact that disagreement occurred.

4. The method of embodiment 1, wherein the convergence threshold is configurable
   per question type.

5. The method of embodiment 1, further comprising a prohibition on agents
   modifying their assessments after observing other agents' assessments, unless
   explicitly entering a deliberation phase.

6. The method of embodiment 1, wherein the escalation disposition is triggered
   by any of: divergence exceeding a configured severity threshold, any agent
   setting a safety flag, the question matching a class of questions requiring
   human judgment, or low overall confidence.

7. The method of embodiment 1, wherein no accuracy ranking of agents across
   sessions is computed or stored, to prevent anchoring effects in future
   judgments.

8. The method of embodiment 1, applied to content moderation decisions,
   financial risk assessments, medical triage recommendations, code review
   verdicts, or legal case assessments.

9. A system comprising one or more processors and memory storing instructions
   that, when executed, perform the method of any of embodiments 1 through 8.

---

## Negative Limitations

- The system MUST NOT silently merge divergent assessments into a single
  unattributed output.

- The system MUST NOT rank agents by historical accuracy across sessions.

- Escalation MUST NOT be suppressible by any agent; once triggered, only a human
  can resolve it.

---

## Variant Enumeration

**Agent types:** LLM-based, rule-based, human expert, hybrid.

**Convergence tests:** Unanimous agreement, supermajority, semantic similarity
above threshold, no material contradiction.

**Escalation triggers:** Safety flag, divergence severity, question class,
confidence floor, timeout, human request.

**Output formats:** Structured JSON, natural-language summary with tagged
attributions, decision tree with branches labeled by agent.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
