# Destination-Aware Protected-Class Egress Policy Matrix

**Defensive Publication PUB-02**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Data-loss prevention for AI agent systems; context-dependent egress filtering |
| **Venue** | Zenodo |
| **Prior art verdict** | CROWDED |

---

## Abstract

A policy matrix with content sensitivity class on one axis and destination
surface category on the other. Identical content is permitted to a peer agent
under policy and denied to a public or third-party surface. Surfaces not present
in the classification default to denied (fail-closed). The matrix is evaluated
at egress time, not at content creation time, so the same content object may have
different egress outcomes depending on where it is being sent.

---

## Prior Art Cited

1. **Websense/Everfox US 9,609,001 B2** (priority 2007, active, expires
   2028-06-24). Claim 1: classification module + context module generating
   destination categorization + transmission policy module. FIG. 4 is the matrix.

2. **Google US 12,455,971** (priority 2022, granted 2025-10-28). Claim 1:
   destination-class gating on paste surface with content-sensitivity scan.
   Dependent claim 2: disabling clipboard for out-of-group destination.

3. **Microsoft Purview.** Sensitive service domain groups with per-group paste
   actions, non-editable Generative AI Websites group, allow-list with
   restrictions enforced on unlisted domains.

4. **Proofpoint US 2026/0003980** (priority 2024-06-27). AI-destination case.
   Explicitly fails open on unrecognized URL (teaching away from fail-closed).

5. **Netskope US 10,404,756.** Context-aware DLP keyed to destination.

---

## Claim-Form Embodiments

1. A method for egress control comprising: classifying content into one of a
   plurality of sensitivity classes; classifying a destination into one of a
   plurality of surface categories; evaluating a policy matrix indexed by the
   content's sensitivity class and the destination's surface category to produce
   a disposition selected from at least {permit, deny, escalate}; and applying
   said disposition to the egress event.

2. The method of embodiment 1, wherein a destination not mapped to any surface
   category is assigned a default disposition of deny (fail-closed).

3. The method of embodiment 1, wherein a destination not mapped to any surface
   category is assigned a disposition of escalate, suspending the egress until
   a human operator classifies the destination.

4. The method of embodiment 1, wherein the sensitivity classification
   distinguishes between content that IS a sensitive value and content that
   DISCUSSES a sensitive class by name without containing a sensitive value.

5. The method of embodiment 4, wherein discussion of a sensitive class is
   permitted to a broader set of surface categories than the sensitive value
   itself.

6. The method of embodiment 1, wherein surface categories include at least:
   internal peer agent, supervised internal tool, external API under contract,
   public internet endpoint, and unclassified.

7. The method of embodiment 1, wherein the matrix is evaluated at egress time
   per-event, such that the same content object produces different dispositions
   when sent to different destinations in sequence.

8. The method of embodiment 1, wherein the content classification and the
   destination classification are performed by independent classifiers, and the
   matrix evaluation is a deterministic lookup that neither classifier can
   override.

9. The method of embodiment 1, wherein the policy matrix is stored as a
   configuration artifact separate from the detection code, versionable and
   auditable independently.

10. The method of embodiment 1, applied to egress from an autonomous AI agent
    to a large-language-model API, to a tool-use function call, to a file write,
    to a network request, or to a human-facing chat interface.

11. The method of embodiment 1, wherein the escalate disposition suspends the
    agent's execution, preserves the pending action in a queue, and resumes only
    upon receiving a human decision token.

12. A system comprising one or more processors and memory storing instructions
    that, when executed, perform the method of any of embodiments 1 through 11.

---

## Negative Limitations

- A destination classified as unrecognized MUST NOT receive a permit disposition.

- The matrix evaluation MUST NOT be overridable by the content of the egress
  payload (the payload cannot instruct the gate to permit itself).

- The system MUST NOT conflate discussion of a sensitive class with containment
  of a sensitive value.

---

## Variant Enumeration

**Sensitivity classes:** Public, internal, confidential, restricted, secret,
top-secret; or any ordered or partially-ordered set.

**Surface categories:** Localhost, peer agent, internal service, contracted SaaS,
public web, unknown; or any enumerated set.

**Disposition actions:** Permit, deny, redact-and-permit, escalate-to-human,
log-only, quarantine, delay-and-notify.

**Matrix storage:** JSON configuration, YAML, database table, compiled policy
object, OPA/Rego policy, Cedar policy.

**Classification method:** Regex, exact match, ML classifier, embedding
similarity, keyword list, format detection, or any combination.

**Deployment:** In-process middleware, sidecar proxy, API gateway, browser
extension, agent framework plugin.

---

## Enablement Example

Matrix (simplified):

| | peer-agent | contracted-api | public-web | unknown |
|---|---|---|---|---|
| **public** | permit | permit | permit | permit |
| **internal** | permit | permit | deny | deny |
| **secret** | permit | deny | deny | deny |
| **credential** | deny | deny | deny | deny |

**Scenario A:** Agent sends `"The API key is sk-proj-abc123"` to `api.openai.com`
(classified: contracted-api). Content classification: credential (contains
actual key value). Matrix lookup: (credential, contracted-api) = deny. Egress
blocked.

**Scenario B:** Agent sends `"We use an API key for authentication"` to the
same destination. Content classification: internal (discusses credentials without
containing one). Matrix lookup: (internal, contracted-api) = permit. Egress
allowed.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
