# Five-Inscription Governance Architecture for Community-Operated Computing Infrastructure

**Defensive Publication PUB-15**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Distributed systems governance; community-owned computing infrastructure |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo and at acequiaprotocol.org, 2026 until 2026-12-02) |

---

## Abstract

A governance architecture for community-operated computing infrastructure
organized around five co-equal inscriptions that must all agree for a governed
action to pass. The inscriptions are: (1) a published standard that holds no
keys and that any implementer can read; (2) the space between hardware, defining
the API boundary where one machine meets another; (3) the etch on the hardware,
silicon-level enforcement that is shut until a person opens it; (4) the record,
an append-only log where corrections append and originals are never erased; and
(5) doctrine, the same standard rendered in human-readable prose. Audit consists
of comparing the five: the drive matches the etch, the etch matches the space
between machines, and all match the published standard and the doctrine. A later
wave of commerce can change the face on top but inherits all five inscriptions.
Where any inscription disagrees with the doctrine, the act does not pass and the
disagreement is what gets repaired. The architecture applies a nesting model in
which a standards body publishes and may certify, but does not deliver service,
hold data, hold keys, or collect service revenue; an operator (mayordomo) runs
operations under the standard for a bounded time, auditable and replaceable; and
members (parciantes) hold shares and keys and can change the source the nodes
run. Collective choice is seated when more than one member can exercise that
power; until then the principle is named and the works are a blueprint with a
single holder.

---

## Prior Art Cited

1. **Elinor Ostrom**, "Governing the Commons" (1990) and "Design Principles in
   Long-Enduring Irrigation Institutions" (Water Resources Research, 1993).
   Eight design principles for long-enduring common-pool resource institutions.
   The contribution here is translating those principles into a machine-enforced
   architecture with deterministic compilation and five co-equal verification
   inscriptions.

2. **Acequia governance tradition**, Upper Rio Grande basin, centuries of
   continuous operation. Community governance of shared water infrastructure
   with named roles (mayordomo, parciantes, comision), annual reckoning (limpia),
   and proportional curtailment under shortage. The heritage vocabulary is
   offered where communities find meaning in it.

3. **Certificate Transparency** (RFC 6962, 2013). Append-only public logs for
   certificate issuance. The contribution here extends append-only logging from
   certificate issuance to all governed actions in a commons infrastructure.

4. **Acequia Protocol specification v0.2 and v0.3** (Gallegos, published
   July--November 2026 at acequiaprotocol.org and GitHub under CC BY 4.0).
   The source documents for this defensive publication.

---

## Claim-Form Embodiments

1. A governance architecture for computing infrastructure comprising five
   co-equal inscriptions: a published standard readable by any implementer that
   holds no operational keys; an API boundary specification defining how machines
   exchange governed calls; a hardware-level enforcement layer that is shut until
   a human opens it; an append-only record where corrections append and originals
   are never erased; and a doctrine inscription rendering the standard in
   human-readable prose; wherein audit comprises comparing the five inscriptions
   against one another and a governed action passes only when all five agree.

2. The architecture of embodiment 1, wherein the enforcement layer is
   deterministic code, not a language model, and does not originate actions on
   its own.

3. The architecture of embodiment 1, further comprising a nesting model in which
   a standards body publishes the standard and may certify operators against it
   but does not deliver service, hold operational data, hold operational keys, or
   collect service revenue.

4. The architecture of embodiment 3, wherein an operator runs the system for a
   bounded time under the standard, is auditable by the members, and is
   replaceable by collective choice of the members.

5. The architecture of embodiment 1, wherein members hold shares and keys, can
   change the source code the nodes run, can add or object to policy, and can
   invoke proportional curtailment under resource shortage.

6. The architecture of embodiment 1, wherein collective choice is seated only
   when more than one member can exercise governance power, and until that
   threshold the principle is named and the works are a blueprint with a single
   holder.

7. The architecture of embodiment 1, wherein the system operates in either an
   enforcing mode (gate blocks non-permitted actions) or an advisory mode (gate
   records and flags, human authority remains final), both using the same
   compilation, signing, and audit machinery.

8. The architecture of embodiment 1, wherein policy changes follow a lifecycle
   of proposal, deliberation, vote, ratification, deterministic compilation,
   multisig signing, and distribution, such that the same ratified vote input
   always produces the same machine-readable policy artifact.

9. The architecture of embodiment 8, wherein nodes accept only policy artifacts
   signed by an M-of-N multisig quorum of elected key-holders, and no single
   signer can install policy.

10. The architecture of embodiment 1, wherein surplus revenue, when it exists,
    flows to a treasury controlled by the governance multisig and is distributed
    per charter rules that are themselves policy artifacts enforced by the gate,
    making charter-violating disbursements structurally impossible.

11. The architecture of embodiment 1, wherein an annual review (la limpia)
    comprises audit log review, policy re-ratification, and signer rotation.

12. The architecture of embodiment 1, applied to a two-branch system wherein one
    branch governs civic computing at anchor institutions and a second branch
    governs environmental sensing and robotics in conservation areas, both
    sharing the same constitutional core.

---

## Negative Limitations

- The published standard (inscription 1) holds no operational keys and cannot
  unilaterally install policy on any node.
- The enforcement layer is not a language model and does not interpret intent,
  motive, or content semantics.
- The compiler is deterministic code: same input always produces the same
  artifact, with no inference and no discretion.
- Agent processes on nodes never hold signing keys or treasury credentials.
- Certification by the standards body does not move a key from the members to
  the standards body.

---

## Variants

- The append-only record may be anchored to a public blockchain attestation
  service for independent tamper evidence.
- The five-inscription audit may be automated via a monitor process that
  continuously compares inscriptions and raises to the council on disagreement.
- The nesting model may be extended to federations of communities, each
  operating its own node under a shared published standard.
- The heritage vocabulary may be replaced with any culturally appropriate
  terminology while preserving the structural roles.
- The advisory mode may serve as an on-ramp for existing institutions (libraries,
  water districts) where displacement of existing human authority would be wrong.
