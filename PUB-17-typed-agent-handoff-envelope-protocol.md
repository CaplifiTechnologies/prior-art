# Typed Agent Handoff Envelope with First-Token Protocol Discrimination

**Defensive Publication PUB-17**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Multi-agent systems; inter-agent communication protocols |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo and at eclecticventures.net/slopmd/, 2026 until 2026-12-02) |

---

## Abstract

A structured envelope format for passing work between AI agent sessions in which
the first token of the envelope determines the execution semantics: an INSTIGATE
envelope directs the receiving agent to execute the described work immediately,
while a HANDOFF envelope provides a brief for work the receiving agent should
plan and schedule but not begin without further authorization. The envelope
carries a typed payload including source agent identity, target agent identity or
routing hint, a kind classification (e.g., implement, review, counsel), a
human-readable summary, and an optional body with extended context. The protocol
enforces that irreversible work is never written into an ungated lane: an
INSTIGATE envelope that would cause irreversible side effects must pass through
a gate (e.g., a headgate or approval mechanism) before the receiving agent
executes. The same envelope format works across agent harnesses (e.g., Grok
Build, Claude Code) via per-harness manifest files that map to a shared skill
and command specification.

---

## Prior Art Cited

1. **FIPA ACL** (Foundation for Intelligent Physical Agents, Agent Communication
   Language, 2002). Standardized message types for inter-agent communication
   (inform, request, propose). The contribution here is the first-token protocol
   discrimination between execute-now and brief-only semantics, plus the gating
   requirement for irreversible work.

2. **Unix signals and job control** (POSIX). The concept of sending typed
   control messages between processes. The contribution here is extending the
   pattern to AI agent sessions with structured envelopes and execution-safety
   invariants.

3. **SLOP.md specification** (Gallegos, published 2026 at eclecticventures.net/
   slopmd/ and in CaplifiTechnologies/caplifi-agent-plugins GitHub repo under
   Apache-2.0). The source document for this defensive publication.

---

## Claim-Form Embodiments

1. A method for inter-agent communication comprising: encoding a work
   description in a structured envelope whose first token is a type discriminator
   selecting between at least two execution modes: a first mode (INSTIGATE) in
   which the receiving agent executes the work immediately, and a second mode
   (HANDOFF) in which the receiving agent plans or schedules the work without
   immediate execution; transmitting the envelope to a receiving agent; and at
   the receiving agent, parsing the first token to determine execution mode
   before processing the payload.

2. The method of embodiment 1, wherein the envelope further carries a source
   agent identifier, a target agent identifier or routing hint, a kind
   classification, a human-readable summary, and an optional body with extended
   context.

3. The method of embodiment 1, further comprising a gate check wherein an
   INSTIGATE envelope whose payload describes work with irreversible side effects
   is routed through an approval gate before the receiving agent executes, and
   the envelope is rejected if the gate denies.

4. The method of embodiment 1, wherein the same envelope schema is used across
   multiple agent harnesses, with per-harness manifest files mapping the shared
   schema to harness-specific skill and command invocation paths.

5. The method of embodiment 1, wherein a receiving agent that cannot parse the
   first token or receives an unknown type treats the envelope as a HANDOFF
   (brief-only), never as an INSTIGATE.

6. The method of embodiment 1, wherein the kind classification includes at
   least: implement (build work), review (architecture or code review), and
   counsel (judgment or advisory input).

7. The method of embodiment 1, wherein the envelope may be transmitted via a
   shared filesystem inbox, a relay service, or an in-process message bus,
   and the execution semantics are determined by the envelope content, not the
   transport.

---

## Negative Limitations

- The receiving agent never executes irreversible work from an INSTIGATE
  envelope without passing through a gate.
- An unknown or malformed first token is never treated as INSTIGATE.
- The envelope does not contain executable code; it contains a structured
  description of work for the receiving agent to interpret.
- The protocol does not mandate a specific transport; the envelope is
  transport-agnostic.

---

## Variants

- Additional first-token types may be defined (e.g., QUERY for information
  requests, CANCEL for work retraction) while preserving the first-token
  discrimination pattern.
- The gate check for irreversible INSTIGATE may be a headgate, a human approval
  prompt, or any deterministic authorization mechanism.
- The envelope may carry priority levels that the receiving agent uses for
  scheduling when multiple envelopes are queued.
- The body field may reference external documents by content hash rather than
  inlining them, for bandwidth efficiency.
- The routing hint may specify a capability requirement rather than a named
  agent, allowing a dispatcher to select the best-fit agent.
