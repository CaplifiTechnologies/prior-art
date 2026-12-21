# Deterministic Policy Compilation from Ratified Community Vote to Machine-Enforced Gate Artifact

**Defensive Publication PUB-16**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Policy enforcement systems; deterministic compilation of governance decisions |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo and at acequiaprotocol.org, 2026 until 2026-12-02) |

---

## Abstract

A method for translating a ratified community vote into a machine-readable
policy artifact using a deterministic compiler that produces the same output
for the same input, with no inference and no discretion. The compiled artifact
is then signed by an M-of-N multisig quorum of elected key-holders before
distribution to nodes, where a fail-closed headgate intercepts every governed
action and checks it against the signed artifact before execution. The headgate
denies any action not explicitly permitted by the artifact, denies any action
when the artifact is missing, unsigned, or has an invalid signature, and logs
every decision to a hash-chained audit spine. The method separates the human
steward (who keeps operations running) from the compiler (which translates
votes), so that neither decides policy -- only the ratified vote does.

---

## Prior Art Cited

1. **Role-based access control (RBAC)** (Sandhu et al., 1996). Policy-based
   access control where roles determine permissions. The contribution here is
   that the policy originates from a community vote rather than an administrator,
   and compilation is provably deterministic.

2. **Smart contracts on Ethereum** (Buterin, 2014). Deterministic execution of
   agreed-upon rules on a shared ledger. The contribution here applies
   deterministic compilation to local-first governance without requiring a
   blockchain for execution, only optionally for audit anchoring.

3. **Acequia Protocol specification v0.2** (Gallegos, published July 2026 on
   GitHub under CC BY 4.0). The source document for this defensive publication.

---

## Claim-Form Embodiments

1. A method for enforcing community governance decisions on computing
   infrastructure, comprising: receiving a ratified vote record specifying
   permitted and denied actions; compiling the vote record into a machine-readable
   policy artifact using a deterministic compiler that produces identical output
   for identical input; signing the artifact with an M-of-N multisig quorum of
   elected key-holders; distributing the signed artifact to one or more nodes;
   and intercepting each governed action at a fail-closed gate that checks the
   action against the signed artifact and denies any action not explicitly
   permitted.

2. The method of embodiment 1, wherein the compiler is deterministic code that
   performs no inference, exercises no discretion, and whose output can be
   independently verified by re-running the compiler on the same input.

3. The method of embodiment 1, wherein the gate denies by default: a missing
   artifact, an unsigned artifact, an artifact with an invalid or expired
   signature, or an action not covered by any rule in the artifact, all result
   in denial.

4. The method of embodiment 1, wherein the gate intercepts tool calls, data
   access requests, external API calls, expenditures, and disbursements --
   all governed action categories -- before execution.

5. The method of embodiment 1, wherein the vote record specifies data
   boundaries (e.g., patron queries may not be exported) and spending limits
   (e.g., zero dollars per day), and the compiler translates these into
   machine-enforced rules in the artifact.

6. The method of embodiment 1, wherein the human steward operates the system
   within policy but has no policy authority, and the compiler translates votes
   but has no operational authority, so that the separation of concerns prevents
   either from quietly becoming the policy maker.

7. The method of embodiment 1, wherein each gate decision is appended to a
   hash-chained audit log, and the log is periodically anchored to an external
   tamper-evident record.

8. The method of embodiment 1, wherein shortage on a governed resource curtails
   every share proportionally, and refusing a request does not forfeit the share.

---

## Negative Limitations

- The compiler never exercises discretion; it is a pure function from vote to
  artifact.
- The gate never originates actions; it only permits or denies actions proposed
  by other components.
- No single signer can install policy; the M-of-N quorum is required.
- Agent processes never hold signing keys; keys reside with elected human
  key-holders.
- The method does not require a blockchain for execution; blockchain anchoring
  is optional and limited to audit evidence.

---

## Variants

- The vote record format may use any structured serialization (JSON, CBOR,
  Protocol Buffers) provided the compiler is deterministic over that format.
- The M-of-N quorum threshold may be adjusted by the community charter, from
  simple majority to supermajority to unanimity.
- The artifact may include time-bounded rules that automatically expire,
  requiring re-ratification.
- Multiple compilers may be run independently and their outputs compared
  bitwise as a correctness check.
- The gate may operate in advisory mode for institutional on-ramp, logging
  decisions without enforcing them.
