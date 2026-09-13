# Positional Fidelity as Validation Criterion: The Thomas Test

Author: Matt Gallegos
Organization: Caplifi Technologies
Date: September 13, 2026
License: CC0 1.0 (public-domain dedication for prior-art effect)
Version: 0.1

---

## Abstract

This document proposes a validation criterion for document folding
systems: a fold mechanism passes if and only if it preserves positional
fidelity across resolution levels. The Gospel of Thomas serves as the
reference test case because it carries meaning in four dimensions
simultaneously -- content, position, relationship, and structure --
making it maximally demanding. A system that preserves Thomas faithfully
can preserve anything.

---

## 0. The constraint

Any folding mechanism that preserves only content and loses positional
structure fails. Content preservation is necessary and insufficient.

The Gospel of Thomas is a 114-saying text chosen not as a convenient
example but because its architecture makes the same claims a proper
folding system should make: fidelity is positional, sequence carries
derivation, and collapsing structure destroys knowledge that content
alone cannot reconstruct.

---

## 1. The four dimensions

### Dimension 1 -- Content
What each saying says. The semantic payload. This is what every document
system preserves.

### Dimension 2 -- Position
Where each saying sits in the sequence of 114. Saying number is not an
index. It is a coordinate. The meaning of a saying changes depending on
where it sits relative to the center, the beginning, the end, and other
sayings.

### Dimension 3 -- Relationship
How sayings relate to each other through their positions:

- **Chiastic mirrors.** Sayings whose numbers sum to 115 are thematic
  pairs reflected across the center of the text (between sayings 57 and
  58). Examples observed:
  - 2 + 113 = 115. Process of knowing (seek/find/trouble/astonish/reign)
    paired with object of knowing (Kingdom is spread upon the earth).
  - 18 + 97 = 115. Provenance as salvation (stand at the beginning, know
    the end) paired with lost provenance as destruction (the jar leaking
    meal unnoticed).
  - Every sum-115 pair is a candidate syzygy -- the same principle in
    complementary form, structurally paired across the centerline.

- **Golden section.** 114 x 0.618 = 70.4. Saying 70 (bring forth what
  is inside you or it will destroy you) sits at the golden cut. 114 x
  0.382 = 43.5. Saying 42 (be passersby) sits at the complement. The
  two most structurally dense sayings -- the irreducible imperative and
  the irreducible posture -- placed at the golden ratio of the sequence.

- **The unpaired saying.** Saying 42 is three words ("be passersby")
  with no complement. It functions as a minimum representation -- no
  content, signals presence. It pairs with every other saying without
  belonging to any.

### Dimension 4 -- Structure
What the total count and its factorization encode:

- 114 = 2 x 3 x 19
- 2 = the syzygy. Paired knowing as the minimum generative unit.
- 3 = the triad. Stages of emanation, modes of knowing, phases of the
  seeking process.
- 19 = prime. Encodes unity (Arabic abjad value of wahid). The
  irreducible one.
- The text's length encodes its thesis: pair x triad x unity.

---

## 2. What fails the test

**Thematic rearrangement.** Grouping sayings by topic (Kingdom sayings,
wisdom sayings, parable sayings) destroys dimensions 2, 3, and 4. The
chiastic mirrors break. The golden cut disappears. The factor structure
becomes noise.

**Content-only folding.** A system that folds Thomas to a summary of
its themes preserves dimension 1 and destroys everything else.

**Sequence-preserving content folding.** A system that keeps sayings in
order but folds their content preserves dimensions 1 and 2 but still
destroys 3 and 4 unless the positional metadata is explicitly preserved
and the fold mechanism knows how to maintain relational computability.

---

## 3. What passes the test

A fold of Thomas passes if and only if:

1. At full resolution, all four dimensions are present and computable.
2. At any reduced resolution, the positional metadata survives:
   - Every unit retains its saying number.
   - The total count (114) is recoverable from the structure.
   - Sum-to-115 pairs are computable from any resolution that includes
     saying numbers.
   - The golden section is locatable.
3. At label resolution, each saying retains its number and a label that
   preserves enough to identify the saying without carrying its content.
4. At handle resolution, each saying retains its number and content
   address. The relational structure (chiastic mirrors, golden section,
   factor structure) is computable from handle-resolution data alone,
   because position is metadata, not content.
5. After any fold/unfold cycle, the relational computations produce
   identical results to the full.

**The critical insight: position is not content.** Position is metadata
that must survive independently of content resolution. A handle that
carries a saying number and a content address preserves the relational
structure of the text perfectly -- because the relationships are between
positions, not between meanings.

---

## 4. Design implications for fold classes

A new fold class property is needed: **positional invariants.**

A fold class declaration should include:
- `positional_metadata`: fields that survive to handle regardless of
  content resolution. For Thomas: `{saying_number, total_count,
  sequence_position}`.
- `relational_indices`: declared relationships between units that are
  computable from positional metadata alone. For Thomas:
  `{chiastic_pair: sum_to(115), golden_section: [70, 42],
  factor_structure: [2, 3, 19]}`.
- `positional_fold_rule`: whether position changes meaning under
  different rendering contexts. For Thomas: position is invariant -- no
  rendering may reorder the sayings.

---

## 5. Thomas as validation artifact

The practical proposal: build the first real folding structure using the
Gospel of Thomas as the source material.

Why Thomas:
- Public domain. No consent gate issues.
- Short (114 units, well-bounded).
- Carries meaning in all four dimensions, testing every axis a folding
  system claims to preserve.
- Maximally demanding -- a document that loses meaning at every level of
  structural collapse.

Build order:
1. Create the full: all 114 sayings with content, saying number,
   positional metadata, declared relational indices.
2. Generate reduced at two values per saying.
3. Generate label for each saying (a title or key phrase, numbered).
4. Generate handle for each saying (number + content address only).
5. Verify: compute chiastic pairs, golden section, factor structure
   at every resolution level. Pass = identical results.
6. Build a rendering context that deliberately reorders (thematic) versus
   one that preserves sequence (structural). Verify the structural
   rendering preserves all four dimensions and the thematic rendering
   explicitly declares which dimensions it sacrifices.

---

## 6. Open questions

1. Are there other sum-to-N patterns besides 115? Does the center shift
   if the controversial saying 114 is treated as a later addition?
2. Can relational indices be *discovered* rather than declared? If a
   system could detect that sum-115 pairs are thematically correlated
   without being told, that would be a relevance scoring mechanism with
   structural grounding.
3. Does the factor structure of the total count generalize? If a
   120-unit document (2^3 x 3 x 5) is encountered, does that
   factorization carry meaning, or is it specific to Thomas?
4. How does positional metadata interact with nesting? If a saying
   contains a parable that contains an image, the saying number is
   top-tier, but nested units need their own positional encoding.
5. Is the golden section placement of sayings 70 and 42 a real
   structural feature or a projected coincidence? The relational index
   should carry epistemic status (`hypothesized` vs `verified`). The
   fold mechanism should preserve the possibility of either answer.
