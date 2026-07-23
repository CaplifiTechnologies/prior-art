# The Query Protocol — Paired-Judgment Standard
### A typed, no-winner-rank record for human/machine judgment on one question

**Defensive publication** · Caplifi Technologies · Author: Matthew Gallegos
**Priority:** whitepaper v0.1 dated **June 2026**; private authorship evidence **2026-06-13** (cloud-timestamped); half-baked-idea log `query-protocol-2026-06`
**Evidence anchor:** GTV chain `caplifi-ip-priority-2026-07-23`, root `sha256:44f7722b…`
**Status:** Open by design. Spec free to implement (RSS-style); trademark reserved on the name/mark (Bluetooth-style). Published to establish prior art.

---

## Abstract

Query is an open standard for **paired judgment**: two minds — typically one human and one machine — answer the same question, and both answers are kept in a single two-sided record, signed on each face, with the **delta between them scored and retained**. The protocol does not rank the responders and does not pick a winner. Its guarantee is narrow and strong: that both sides answered the same question under the same terms, and that their disagreement is preserved in a machine-readable form. Where two judgments part is the informative datum; standard formats erase it. Query is a format that keeps it.

## The problem

A vote ends as a number (53–47) that names a winner and discards which parts of the question were agreed, contested, or never answered. The same flattening hits a single judgment: a confident yes and a reluctant yes read identically; a deliberate abstention, a missing answer, and a recording error all collapse to one blank. The most interesting thing in any decision — where two minds diverge — is exactly what our formats wipe off the page.

## The invention (claims)

1. **Two-sided token.** The unit is one record holding: `question` (with provenance), `human` answer, `machine` answer, `sig.h`/`sig.m` (a signature per face), `stamp`, and `delta` (the scored, **signed** distance between the two answers). Human-yes/machine-no is a distinct event from human-no/machine-yes; the record keeps direction.

2. **Three-valued atom.** Under every answer sits `T`, `F`, and `X`, with deltas following Kleene three-valued logic. The `X` is deliberately split into *absent*, *withheld*, and *lost-to-error* — refusing the single-null mistake.

3. **No winner-rank; the delta is the asset.** The protocol never elects a responder or averages the answers. It standardizes the *record* of disagreement, not the *election* — making the responder pluggable (laureate vs. frontier model, town council vs. local model) at every scale.

4. **Composite answers decompose to atoms.** Wider answer spaces are not new primitives: a ranking of k options is its pairwise `T`/`F` choices (distance = agreement rate over pairs); a circular preference surfaces as a self-contradicting composite the schema catches per responder.

5. **Delta as a map, not a percentage.** A multi-axis answer's delta is a per-axis string (agree/disagree by index), so consensus output becomes a map of *which axes are settled, contested, or unsignaled* — disagreement addressable by index. Settled axes may be **inherited** (carried forward, tagged, staled) so a community converges incrementally instead of re-litigating everything.

6. **Surfaces over an invariant.** One spec, many renderings: a table game whose finished pair is the record; an on-chain two-sided token; an open standard. The protocol is the invariant; everything a person touches is a surface over it.

## Relation to prior art

Kleene three-valued logic and pairwise-decomposition (Kendall-tau-style) are settled mathematics, used but not claimed. The contribution is the **two-sided signed-delta judgment token with a split typed null, no winner-rank, provenance-bearing questions, and axis-indexed inheritable consensus** as a single standardized record for human/machine paired judgment. Extensions (a tripartite mint family; collapse-on-agree / attribute-on-split rendering) are noted as later work and are **not** disclosed here.

## Defensive-publication statement

The spec is placed in the public record to establish prior art and to seed adoption, in the manner of an open standard; the trademark on the name and mark is the control point. Anyone may implement it. — *M. Gallegos, Caplifi Technologies · whitepaper June 2026, public disclosure 2026-07-23.*
