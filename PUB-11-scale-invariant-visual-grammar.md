# Scale-Invariant Composable Visual Grammar

**Defensive Publication PUB-11**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Visual communication; machine-readable codes; information design |
| **Venue** | Zenodo |
| **Prior art verdict** | CROWDED |

---

## Abstract

A visual symbol system in which atomic elements are simultaneously
human-recognizable semantic units and machine-decodable tokens. The same
grammar's composition operators produce a composite whose human meaning is a
compositional function of its atoms' meanings AND whose machine payload is a
compositional function of their encodings. The grammar operates at multiple
spatial scales: the coarsest scale encodes presence/category (recognizable from
a distance), finer scales encode specific detail (readable up close or by
camera).

**What survives narrowly:** A claim where the human-semantic composition rule
is isomorphic to the machine-encoding composition rule -- a single atom is
simultaneously a complete human-glance-identifiable semantic unit and a machine-
decodable token, and the same grammar governs both.

---

## Prior Art Cited

1. **Apple US 11,755,854 B2** (priority 2020, granted 2023). Single marker with
   multiple sets of markings at different scales, coarsest = presence, next =
   category, finest = detail, decoded progressively.

2. **Zlango US 8,775,526 B2** (filed 2007). Bounded set of visual symbols whose
   meaning is modified by neighbors, composed into messages, carried as compact
   machine-readable codes.

3. **Xerox DataGlyph** (1990-1995). Grammar of primitive marks composing into
   machine payload, designed as neutral texture.

4. **Digimarc.** Aesthetically designed graphics that ARE the machine-readable
   code.

5. **d-touch** (CHI 2009). Published the exact motivating problem: existing
   markers are not expressive to humans.

---

## Claim-Form Embodiments

1. A visual communication system comprising: a defined set of atomic visual
   elements, each element being simultaneously (a) recognizable by a human
   observer as a meaningful semantic unit and (b) decodable by a machine vision
   system as a data token; a set of composition rules that produce composite
   visual arrangements from atomic elements; wherein the human-perceived meaning
   of a composite is a defined function of the meanings of its constituent atoms
   under the same composition rules that determine the machine-decoded payload.

2. The system of embodiment 1, wherein each atomic element operates at multiple
   spatial scales: at a first, coarsest scale the element conveys
   presence/absence or broad category; at a second, finer scale the element
   conveys specific identity; at a third, finest scale the element encodes a
   machine-readable data payload.

3. The system of embodiment 1, wherein the composition rules include at least:
   adjacency (elements side by side combine meanings), containment (element
   inside another modifies it), sequence (ordered left-to-right or top-to-bottom
   reading), and negation or absence (a slot left empty carries meaning).

4. The system of embodiment 1, wherein the machine-decoded payload is a
   structured data record comprising at minimum an identity, a type, and an
   optional data payload.

5. The system of embodiment 1, wherein the visual elements are designed to be
   aesthetically integrated into the surface they appear on (product packaging,
   signage, clothing, architecture) rather than appearing as an obviously
   machine-readable code.

6. The system of embodiment 1, wherein decoding is performed by a smartphone
   camera application, a dedicated scanner, or a computer vision pipeline.

7. The system of embodiment 1, wherein the visual elements are produced by
   printing, embossing, laser engraving, screen display, projection, or
   hand-drawing with a template.

8. The system of embodiment 1, applied to: product authentication, wayfinding,
   accessibility signage, brand identity, event credentials, or interactive
   exhibits.

9. The system of embodiment 1, wherein the grammar is extensible: new atomic
   elements can be added to the set without invalidating existing composites.

---

## Negative Limitations

- The visual elements MUST NOT require a separate, visually distinct
  machine-readable code (e.g., a QR code alongside the visual); the visual
  element IS the code.

- The composition rules for human meaning and machine payload MUST be the same
  rules, not parallel independent systems.

---

## Variant Enumeration

**Atomic element forms:** Geometric shapes, stylized icons, typographic glyphs,
color patches, textured regions, topological features.

**Composition dimensions:** Spatial adjacency, layering, color combination,
rotation, scale nesting.

**Machine decoding:** Computer vision, structured light, IR/UV fluorescence,
depth sensing.

**Payload types:** URL, identifier, authentication token, metadata record,
instruction set.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
