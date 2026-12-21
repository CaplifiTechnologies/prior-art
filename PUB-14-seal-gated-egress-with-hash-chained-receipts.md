# Seal-Gated Egress Control with Hash-Chained Receipt Log

**Defensive Publication PUB-14**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-12-02 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Computer security; access-control gates for outbound data channels |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED (published in public GitHub repo 2026 until 2026-12-02) |

---

## Abstract

A method and system for controlling egress from a computing environment in which
a gate defaults to a sealed (deny-all) state and transitions to an open state
only upon presentation of a human-held secret (a "seal") that is never stored in
plaintext. The gate enforces a fixed set of deterministic rules: absence of state
is sealed, empty segments are denied, failed checks are deny, discovery is deny
while sealed, close is automatic and always takes effect, and open requires the
human seal with a bounded time-to-live. Every state transition -- open, close,
reseal, and rotate -- appends a line to a hash-chained receipt log in which each
entry carries a sequence number and a SHA-256 hash of the previous entry. A torn
or missing chain reseals the gate. The gate stores only an HMAC-SHA-256 of the
human secret, never the secret itself, and the receipt log records only the first
16 hex characters of the seal's hash, never the seal. The system treats channels
generically -- a socket, a file, a letter, and a model reply are the same kind
of fact -- so the same gate logic applies across all egress surfaces.

---

## Prior Art Cited

1. **Traditional Unix file permissions and umask.** Default-deny model where
   permissions must be explicitly granted; absence of permission is denial. The
   contribution here is extending the resting-sealed principle to egress channels
   with hash-chained audit and human-seal gating.

2. **SELinux mandatory access controls** (NSA, 2000). Policy-based enforcement
   where default deny is structural. This publication adds time-bounded open
   states with automatic resealing and append-only receipt chains.

3. **Certificate Transparency** (Laurie, Langley, Kasper, 2013, RFC 6962).
   Append-only Merkle tree for TLS certificates. This publication applies
   hash-chaining to individual gate transitions rather than certificate issuance,
   with the additional constraint that a broken chain forces resealing.

4. **Headgate Egress specification v0.1** (Gallegos, published July 2026 on
   GitHub under CC BY 4.0 at CaplifiTechnologies/headgate-egress). The source
   document for this defensive publication. Reference implementation in Python.

---

## Claim-Form Embodiments

1. A method for controlling egress from a computing environment, comprising:
   maintaining a gate that defaults to a sealed state in which all admission
   requests and peer-discovery requests are denied; transitioning the gate to an
   open state only upon presentation of a secret value that matches a stored
   HMAC-SHA-256 digest of a human-configured seal; enforcing a time-to-live on
   the open state such that the gate automatically reseals when the TTL expires;
   and appending each state transition to a hash-chained receipt log.

2. The method of embodiment 1, wherein the hash-chained receipt log comprises
   entries each carrying a monotonic sequence number and a SHA-256 hash of the
   preceding entry, such that a missing, truncated, or non-sequential entry
   causes the gate to reseal.

3. The method of embodiment 1, wherein the gate treats absence of a state file,
   an unreadable state file, a file that is not the expected record format, or a
   record whose open is not matched by a receipt, as equivalent to the sealed
   state.

4. The method of embodiment 1, wherein admission of a zero-length segment is
   denied in both sealed and open states.

5. The method of embodiment 1, wherein the close operation does not require the
   human seal and always takes effect, with the sealed state written before
   the receipt is recorded.

6. The method of embodiment 1, wherein the receipt log records only the first
   16 hexadecimal characters of the SHA-256 of the stored seal MAC, never the
   seal value itself or its full hash.

7. The method of embodiment 1, wherein discovery actions (peer discovery, remote
   service discovery) are denied while the gate is sealed, so that the existence
   of peers behind the gate is not disclosed.

8. The method of embodiment 1, wherein the gate treats channels generically such
   that a network socket, a file write, a physical letter, and a language-model
   reply are governed by the same admission logic.

9. The method of embodiment 1, wherein failed checks -- including exceptions,
   timeouts, and malformed inputs -- result in deny and resealing, never partial
   allow.

10. The method of embodiment 1, wherein seal rotation requires presentation of
    both the current seal and the new seal, and initial seal configuration is
    permitted only when no seal exists.

11. The method of embodiment 1, wherein a torn final receipt line (lacking a
    trailing newline) is treated as never having been a record and is set aside
    without trust.

12. The method of embodiment 1, wherein an action that is not admission,
    discovery, open, or close produces an ABSTAIN result that grants nothing.

---

## Negative Limitations

- The gate is not a language model and does not originate actions.
- The gate does not store, transmit, or log the human seal in any form other
  than its HMAC-SHA-256 digest.
- The gate does not interpret motive, intent, or content semantics of the
  segments it admits or denies.
- The TTL on an open state is at most 86,400 seconds (24 hours); a request
  for a longer TTL is denied.
- The gate does not distinguish channel types; all channels are governed by
  the same rules.

---

## Variants

- The hash-chained receipt log may be periodically anchored to an external
  append-only record (e.g., a blockchain attestation service) for independent
  tamper evidence.
- The human seal may be replaced by a hardware security module (HSM) attestation
  while preserving the same HMAC-based verification protocol.
- Multiple gates may be composed in series, each with its own seal and receipt
  chain, for defense-in-depth egress control.
- The TTL may be dynamically adjusted within the 86,400-second ceiling based
  on risk classification of the channel or segment type.
- The gate may operate in advisory mode, logging decisions without enforcing
  them, while using the same receipt chain machinery.
