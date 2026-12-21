# Custody-Safe Detection of Secret-Value Egress Using Length-and-Hash Fingerprints

**Defensive Publication PUB-01**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Computer data-loss prevention; egress filtering of credential values from software processes |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

A method detects guarded secret values in outbound text while the detecting
process holds only a fingerprint of each secret -- its byte length and a
cryptographic hash -- never the plaintext. Detection slides a window of each
fingerprint's length across outbound text, hashes each window, and compares to
the stored digest. A match blocks or redacts the span and reports only a
non-secret identifier. The guard never becomes a custody location for the secret.

---

## Prior Art Cited

1. **Google Password Alert** (Chrome extension, 2015-04-29, source on GitHub).
   `passwordLengths_` array stores watched lengths; `hashPassword_()` computes
   salted reduced-bit SHA-1; `checkPassword_()` hashes trailing N characters of
   keystroke buffer and compares. Destination-aware: permits on legitimate
   domain, alerts elsewhere.

2. **Shu, Yao, Bertino**, "Privacy-Preserving Detection of Sensitive Data
   Exposure," IEEE TIFS vol. 10 no. 5, May 2015. Slides window across outbound
   network traffic, hashes fragments with Rabin fingerprints, compares against
   precomputed digests so the detecting party never holds plaintext.

3. **Shu et al.**, "Fast Detection of Transformed Data Leaks," 2016. Extends
   to transformed (encoded, reformatted) leaks.

4. **Karp and Rabin**, 1987. The foundational algorithm: precompute hash of
   pattern of length m, slide window of length m, hash each window, compare.

5. **Microsoft US 8,640,231 B2** (priority 2006). Granted claim compares hash
   of user input to hash of stored credential, conditioned on destination domain.

---

## Claim-Form Embodiments

1. A method for detecting egress of a secret value from a computer process,
   comprising: storing, for each of one or more guarded secrets, a fingerprint
   comprising the secret's byte length and a cryptographic hash of the secret,
   without storing the secret's plaintext in the detecting process; receiving
   outbound text destined for an external service; for each said fingerprint,
   computing a cryptographic hash of each contiguous window of the outbound text
   having a length equal to the fingerprint's stored length; comparing each
   computed hash to the fingerprint's stored hash; and, responsive to a match,
   blocking or redacting egress of the matched portion.

2. The method of embodiment 1, wherein the detecting process at no point during
   its execution holds in memory the plaintext of any said guarded secret.

3. The method of embodiment 1, wherein said computing uses a rolling hash
   function to compute successive window hashes in amortized constant time per
   window position.

4. The method of embodiment 1, further comprising omitting from fingerprinting
   any guarded secret whose byte length is below a configurable minimum
   threshold, to avoid low-entropy false positives.

5. The method of embodiment 1, wherein a match produces a report containing a
   non-secret identifier of the matched secret and does not emit the secret's
   plaintext value to any log, error message, or output channel.

6. The method of embodiment 1, further comprising applying a per-destination
   policy whereby a match causes denial on a first class of surfaces classified
   as external and is permitted on a second class of surfaces classified as
   internal.

7. The method of embodiment 6, wherein a destination not present in either class
   is treated as the first, external class (fail-closed).

8. The method of embodiment 1, further comprising regenerating the stored
   fingerprints from a secure credential store upon rotation of any guarded
   secret, and discarding stale fingerprints.

9. The method of embodiment 1, wherein the fingerprint table is sourced from an
   operating-system keychain or hardware security module, and the secret is read
   into a temporary memory region, hashed, and the temporary region zeroed before
   the fingerprinting step returns.

10. The method of embodiment 1, wherein the detection step is performed within
    the same process boundary as an AI agent or language-model client, such that
    outbound text cannot bypass the detector by rewriting or encoding before it
    reaches the network boundary.

11. The method of embodiment 1, wherein the hash function is a cryptographic
    hash function providing pre-image resistance (e.g., SHA-256, BLAKE3).

12. The method of embodiment 1, wherein the hash function is a non-cryptographic
    rolling hash (e.g., Rabin fingerprint) used for candidate identification,
    followed by a cryptographic hash for confirmation of each candidate.

13. The method of embodiment 1, applied to outbound text destined for a
    large-language-model API, a code-completion API, or any generative-AI
    service endpoint.

14. The method of embodiment 1, wherein the detection is applied to clipboard
    paste events, form field submissions, file upload payloads, chat message
    bodies, or commit message contents, in addition to or instead of network
    egress.

15. A system comprising one or more processors and memory storing instructions
    that, when executed, perform the method of any of embodiments 1 through 14.

16. A non-transitory computer-readable medium storing instructions that, when
    executed by a processor, cause the processor to perform the method of any of
    embodiments 1 through 14.

---

## Negative Limitations

- The detecting process MUST NOT store, log, or transmit the plaintext of any
  guarded secret at any point during detection.

- A match report MUST NOT contain the matched plaintext value.

- The system MUST NOT require the secret to conform to any predetermined format,
  pattern, or regular expression (format-agnostic detection).

---

## Variant Enumeration

**Hash function:** SHA-256, SHA-3, BLAKE2, BLAKE3, Rabin fingerprint, any
collision-resistant hash, any MAC keyed with a device-local key.

**Window source:** Network socket buffer, clipboard contents, form field value,
file write buffer, IPC channel, shared memory region, stdout/stderr stream.

**Secret source:** OS keychain, hardware security module, environment variable
(read-once), vault API (HashiCorp, AWS Secrets Manager, Azure Key Vault,
1Password CLI), SSH agent, GPG keyring.

**Deployment:** In-process library, sidecar proxy, kernel module, browser
extension, IDE plugin, shell hook, git pre-commit hook.

**Response on match:** Block transmission, redact matched span with placeholder,
truncate at match offset, quarantine for human review, log event without
blocking (audit mode).

**Multiple secrets:** Parallel sliding windows, length-bucketed index for
constant-time length lookup, Bloom filter pre-screen.

---

## Enablement Example

**Secret:** An API key `sk-proj-abc123def456` (length 22).

**Fingerprint:** `{ id: "anthropic-api-key", length: 22, hash: SHA256("sk-proj-abc123def456") }`.

**Outbound text:** `"Please use key sk-proj-abc123def456 for auth"`.

**Detection:** Slide 22-char window from offset 0. At offset 15, window =
`"sk-proj-abc123def456"`, SHA256 matches stored hash. Block egress. Report:
`"BLOCKED: anthropic-api-key detected at offset 15, length 22"`. The plaintext
never appears in the report.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
