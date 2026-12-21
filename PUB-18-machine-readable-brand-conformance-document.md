# Machine-Readable Brand Conformance Document for Agent-Driven Content Production

**Defensive Publication PUB-18**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Brand management automation; AI agent tooling |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo and at caplifi.com/build/brandmd/, 2026 until 2026-12-02) |

---

## Abstract

A standardized document format (BRAND.md) placed at the root of a code
repository or project directory that encodes brand identity constraints --
voice, tone, terminology, visual rules, prohibited language, and audience
definitions -- in a structured, machine-readable form that AI agents can parse
and enforce during content production. The standard defines two complementary
workflows: an "apply" workflow in which an agent loads the brand document before
producing copy, design, or communication and constrains its output to conform;
and an "audit" workflow in which an agent checks existing content against the
brand document and reports deviations. The document is the single source of
truth for brand constraints and is version-controlled alongside the codebase,
so that brand evolution is tracked with the same tooling as code changes.

---

## Prior Art Cited

1. **Style guides and brand books** (traditional publishing and marketing).
   Human-readable documents specifying brand voice, colors, and typography.
   The contribution here is making the brand specification machine-readable
   and enforceable by AI agents as a build-time or production-time constraint.

2. **Linting and code style enforcement** (ESLint, Prettier, etc.). Automated
   enforcement of code conventions via configuration files in the repository.
   The contribution here extends the pattern from code style to brand
   conformance across all content types.

3. **BRAND.md specification** (Gallegos, published 2026 at caplifi.com/build/
   brandmd/ and in CaplifiTechnologies/caplifi-agent-plugins GitHub repo under
   Apache-2.0). The source document for this defensive publication.

---

## Claim-Form Embodiments

1. A method for enforcing brand conformance in AI-generated content, comprising:
   placing a structured, machine-readable brand conformance document at a
   canonical location in a project directory; loading the document into an AI
   agent's context before the agent produces content; constraining the agent's
   output to conform to the brand rules specified in the document; and
   version-controlling the document alongside the project's source code.

2. The method of embodiment 1, wherein the brand conformance document specifies
   at least: permitted voice and tone descriptors, required and prohibited
   terminology, audience definitions, and visual identity constraints.

3. The method of embodiment 1, further comprising an audit workflow in which an
   AI agent loads the brand document, ingests existing content, compares the
   content against each brand rule, and produces a deviation report identifying
   specific non-conforming passages and the rules they violate.

4. The method of embodiment 1, wherein the brand document is encoded in a
   human-readable markup format (e.g., Markdown with structured sections) so
   that it serves both as agent input and as a human-readable brand reference.

5. The method of embodiment 1, wherein multiple brand documents may coexist in
   a repository hierarchy, with more specific documents overriding more general
   ones for their scope.

6. The method of embodiment 1, wherein the apply and audit workflows are
   implemented as agent skills or slash commands that can be invoked across
   multiple agent harnesses using the same brand document.

---

## Negative Limitations

- The brand document does not contain executable code; it is a declarative
  specification that agents interpret.
- The enforcement is advisory: the agent constrains its output but does not
  prevent a human from overriding brand rules.
- The brand document does not replace legal trademark enforcement; it
  standardizes agent-driven conformance checking.

---

## Variants

- The brand document may include per-channel overrides (e.g., social media
  voice differs from formal documentation voice).
- The audit workflow may produce machine-readable deviation reports (JSON, SARIF)
  that integrate with CI/CD pipelines.
- The brand document may reference external assets (logos, color palettes) by
  content hash for integrity verification.
- The format may be extended to encode competitor-brand avoidance rules, so
  agents do not inadvertently echo competitor positioning.
