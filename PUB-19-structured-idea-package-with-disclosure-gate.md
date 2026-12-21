# Structured Idea Package Format with Default-Closed Disclosure Gate

**Defensive Publication PUB-19**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Intellectual property management; structured idea capture for AI-assisted workflows |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo and at eclecticventures.net/hbi/, 2026 until 2026-12-02) |

---

## Abstract

A standardized package format for capturing ideas at an early ("half-baked")
stage of development, where the package comprises a directory named with a
slug and a date, containing a fixed set of files including a structured
metadata header, a problem statement, a proposed approach, prior art notes,
and a disclosure status field. The disclosure status defaults to "closed,"
meaning the package contents are not published or shared until a human
explicitly approves disclosure. AI agents that assist in idea development
are constrained to never change the disclosure status from closed to open;
only a human can approve that transition. A validation tool checks package
completeness and structural correctness. The format enables systematic
tracking of ideas from inception through development, with the disclosure
gate preventing premature exposure of potentially valuable intellectual
property during the AI-assisted ideation process.

---

## Prior Art Cited

1. **Invention disclosure forms** (traditional corporate IP management).
   Paper or digital forms for employees to report inventions to IP counsel.
   The contribution here is a machine-readable, version-controlled package
   format with an agent-enforced disclosure gate.

2. **RFC process** (IETF). Structured document format with status tracking
   (draft, proposed, standard). The contribution here applies similar
   structured progression to early-stage ideas with explicit AI-agent
   constraints on disclosure.

3. **HBI (Half-Baked Idea) specification** (Gallegos, published 2026 at
   eclecticventures.net/hbi/ and in CaplifiTechnologies/caplifi-agent-plugins
   GitHub repo under Apache-2.0). The source document for this publication.

---

## Claim-Form Embodiments

1. A method for managing ideas in an AI-assisted workflow, comprising:
   creating a structured package directory named with a slug identifier and
   a date; populating the directory with a fixed set of files including at
   least a metadata file, a problem statement, and a proposed approach;
   setting a disclosure status field in the metadata to a default-closed
   state; constraining AI agents operating on the package to never transition
   the disclosure status from closed to open; and requiring a human to
   explicitly approve any transition of the disclosure status to open before
   the package contents may be published or shared.

2. The method of embodiment 1, further comprising a validation tool that
   checks package completeness (all required files present), structural
   correctness (metadata fields populated), and disclosure status integrity
   (status has not been changed without human approval).

3. The method of embodiment 1, wherein the package further includes a prior
   art notes file in which the AI agent records related existing work
   discovered during idea development, so that prior art awareness is built
   into the ideation process.

4. The method of embodiment 1, wherein multiple packages may coexist in a
   single directory, each independently gated, so that partial disclosure
   (publishing some ideas while holding others) is structurally supported.

5. The method of embodiment 1, wherein the metadata includes a classification
   field indicating the idea's relationship to existing intellectual property
   claims, enabling automated screening before disclosure.

---

## Negative Limitations

- An AI agent never transitions disclosure status from closed to open.
- The validation tool does not evaluate the quality or novelty of the idea;
  it checks only structural completeness and gate integrity.
- The package format does not constitute a legal filing; it is an internal
  management tool that may feed into formal IP processes.

---

## Variants

- The package may include additional files such as diagrams, prototype code,
  or market analysis, with the same disclosure gate applying to all contents.
- The disclosure status may have intermediate states (e.g., "review" for
  internal IP counsel review) between closed and open.
- The validation tool may integrate with an IP protection registry to
  automatically screen package contents against existing claims before
  allowing disclosure.
- The slug-and-date naming convention may be extended with a version suffix
  for packages that evolve through multiple iterations before disclosure.
