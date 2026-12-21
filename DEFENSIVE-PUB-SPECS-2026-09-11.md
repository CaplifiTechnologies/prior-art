> **DRAFT / STAGED. NOT PUBLISHED.** Publication is Matt Gallegos's gate alone.
> Each publication follows the Section C3 requirements from the 2026-08-02 prior
> art search: enablement, numbered claim-form embodiments, explicit negative
> limitations, aggressive variant enumeration, machine-readable artifacts where
> applicable, and closest known art cited in the document itself.
>
> **Not legal advice. Not a clearance opinion.**

# Defensive Publication Specifications

**2026-09-11 · 16 publications across 3 batches**

**Publication format standard:** Each pub is structured for maximum examiner
reachability. Claim-form embodiments are numbered clauses written as claims so
examiners searching claim language find them. Negative limitations are stated
explicitly because they are how a later filer distinguishes. Variants are
enumerated aggressively because a later filer patents the variant you forgot.

**Venue plan (per publication):**
- Primary: Zenodo (free, real DOI, versioned, institutional preservation)
- Secondary: arXiv where topic fits (free, well-indexed)
- Protocol-shaped work: IETF Internet-Draft (free, permanently archived)
- Highest-value items: IP.com Prior Art Database (~$200-500, examiner-indexed)
- All: mirror to Software Heritage for implementation evidence

---

# BATCH 1 — ANTICIPATED INVENTIONS

These are dead for patent purposes. The goal is to establish the widest possible
prior art footprint so no later filer can patent any variant in our space.

---

## PUB-01: Custody-Safe Detection of Secret-Value Egress Using Length-and-Hash Fingerprints

**Field:** Computer data-loss prevention; egress filtering of credential values
from software processes.

**Abstract:** A method detects guarded secret values in outbound text while the
detecting process holds only a fingerprint of each secret -- its byte length and
a cryptographic hash -- never the plaintext. Detection slides a window of each
fingerprint's length across outbound text, hashes each window, and compares to
the stored digest. A match blocks or redacts the span and reports only a
non-secret identifier. The guard never becomes a custody location for the secret.

**Venue:** Zenodo (primary), IP.com (secondary -- highest value since this
overlaps the filed provisional's space and we want examiners to find it).

**Prior art cited** (hands examiners the Section 103 combination against any
later filer):
- Google Password Alert, Chrome extension, 2015-04-29, source on GitHub.
  `passwordLengths_` array stores watched lengths; `hashPassword_()` computes
  salted reduced-bit SHA-1; `checkPassword_()` hashes trailing N characters of
  keystroke buffer and compares. Destination-aware: permits on legitimate domain,
  alerts elsewhere.
- Shu, Yao, Bertino, "Privacy-Preserving Detection of Sensitive Data Exposure,"
  IEEE TIFS vol. 10 no. 5, May 2015. Slides window across outbound network
  traffic, hashes fragments with Rabin fingerprints, compares against precomputed
  digests so the detecting party never holds plaintext.
- Shu et al., "Fast Detection of Transformed Data Leaks," 2016. Extends to
  transformed (encoded, reformatted) leaks.
- Karp and Rabin, 1987. The foundational algorithm: precompute hash of pattern
  of length m, slide window of length m, hash each window, compare.
- Microsoft US 8,640,231 B2 (priority 2006). Granted claim compares hash of
  user input to hash of stored credential, conditioned on destination domain.

### Claim-form embodiments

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

### Negative limitations

- The detecting process MUST NOT store, log, or transmit the plaintext of any
  guarded secret at any point during detection.
- A match report MUST NOT contain the matched plaintext value.
- The system MUST NOT require the secret to conform to any predetermined format,
  pattern, or regular expression (format-agnostic detection).

### Variant enumeration

- Hash function: SHA-256, SHA-3, BLAKE2, BLAKE3, Rabin fingerprint, any
  collision-resistant hash, any MAC keyed with a device-local key.
- Window source: network socket buffer, clipboard contents, form field value,
  file write buffer, IPC channel, shared memory region, stdout/stderr stream.
- Secret source: OS keychain, hardware security module, environment variable
  (read-once), vault API (HashiCorp, AWS Secrets Manager, Azure Key Vault,
  1Password CLI), SSH agent, GPG keyring.
- Deployment: in-process library, sidecar proxy, kernel module, browser
  extension, IDE plugin, shell hook, git pre-commit hook.
- Response on match: block transmission, redact matched span with placeholder,
  truncate at match offset, quarantine for human review, log event without
  blocking (audit mode).
- Multiple secrets: parallel sliding windows, length-bucketed index for
  constant-time length lookup, Bloom filter pre-screen.

### Enablement example

Secret: an API key `sk-proj-abc123def456` (length 22).
Fingerprint: `{ id: "anthropic-api-key", length: 22, hash: SHA256("sk-proj-abc123def456") }`.
Outbound text: `"Please use key sk-proj-abc123def456 for auth"`.
Detection: slide 22-char window from offset 0. At offset 15, window =
`"sk-proj-abc123def456"`, SHA256 matches stored hash. Block egress. Report:
`"BLOCKED: anthropic-api-key detected at offset 15, length 22"`. The plaintext
never appears in the report.

---

## PUB-02: Destination-Aware Protected-Class Egress Policy Matrix

**Field:** Data-loss prevention for AI agent systems; context-dependent egress
filtering.

**Abstract:** A policy matrix with content sensitivity class on one axis and
destination surface category on the other. Identical content is permitted to a
peer agent under policy and denied to a public or third-party surface. Surfaces
not present in the classification default to denied (fail-closed). The matrix is
evaluated at egress time, not at content creation time, so the same content
object may have different egress outcomes depending on where it is being sent.

**Venue:** Zenodo (primary), IP.com (secondary).

**Prior art cited:**
- Websense/Everfox US 9,609,001 B2 (priority 2007, active, expires 2028-06-24).
  Claim 1: classification module + context module generating destination
  categorization + transmission policy module. FIG. 4 is the matrix.
- Google US 12,455,971 (priority 2022, granted 2025-10-28). Claim 1:
  destination-class gating on paste surface with content-sensitivity scan.
  Dependent claim 2: disabling clipboard for out-of-group destination.
- Microsoft Purview: sensitive service domain groups with per-group paste
  actions, non-editable Generative AI Websites group, allow-list with
  restrictions enforced on unlisted domains.
- Proofpoint US 2026/0003980 (priority 2024-06-27). AI-destination case.
  Explicitly fails open on unrecognized URL (teaching away from fail-closed).
- Netskope US 10,404,756. Context-aware DLP keyed to destination.

### Claim-form embodiments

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

### Negative limitations

- A destination classified as unrecognized MUST NOT receive a permit disposition.
- The matrix evaluation MUST NOT be overridable by the content of the egress
  payload (the payload cannot instruct the gate to permit itself).
- The system MUST NOT conflate discussion of a sensitive class with containment
  of a sensitive value.

### Variant enumeration

- Sensitivity classes: public, internal, confidential, restricted, secret,
  top-secret; or any ordered or partially-ordered set.
- Surface categories: localhost, peer agent, internal service, contracted SaaS,
  public web, unknown; or any enumerated set.
- Disposition actions: permit, deny, redact-and-permit, escalate-to-human,
  log-only, quarantine, delay-and-notify.
- Matrix storage: JSON configuration, YAML, database table, compiled policy
  object, OPA/Rego policy, Cedar policy.
- Classification method: regex, exact match, ML classifier, embedding similarity,
  keyword list, format detection, or any combination.
- Deployment: in-process middleware, sidecar proxy, API gateway, browser
  extension, agent framework plugin.

### Enablement example

Matrix (simplified):

| | peer-agent | contracted-api | public-web | unknown |
|---|---|---|---|---|
| public | permit | permit | permit | permit |
| internal | permit | permit | deny | deny |
| secret | permit | deny | deny | deny |
| credential | deny | deny | deny | deny |

Agent sends `"The API key is sk-proj-abc123"` to `api.openai.com` (classified:
contracted-api). Content classification: credential (contains actual key value).
Matrix lookup: (credential, contracted-api) = deny. Egress blocked.

Agent sends `"We use an API key for authentication"` to the same destination.
Content classification: internal (discusses credentials without containing one).
Matrix lookup: (internal, contracted-api) = permit. Egress allowed.

---

## PUB-03: Selectable Haptic Quantization Ratio for Screen-Free Navigation

**Field:** Haptic feedback systems; accessibility; eyes-free interaction.

**Abstract:** A haptic feedback device providing a user-selectable quantization
ratio between input travel and feedback events. In a coarse mode, each feedback
event (click, tick, or vibration pulse) corresponds to a large content interval
(e.g., 100 items). In a fine mode, each event corresponds to a single item.
The user switches modes explicitly or the system switches by context, enabling
rapid traversal of long content followed by precise landing, all without visual
display.

**Venue:** Zenodo.

**Prior art cited:**
- Dell US 2021/0096663 A1 (filed 2019). Haptic device with positions creating
  feedback at first and second rotation increments, selected by a haptic
  feedback selector button. 24 teeth for fine, 12 for coarse.
- Logitech US 11,157,097 B1. Modification of ratchet steps based on number of
  list elements, adjustable by user preference, application, or profile.
- Apple US 9,891,651. Programmable detent frequency switching by application.
- NIO US 11,046,182. Detent width inversely proportional to list length.
- Logitech SmartShift (shipped 2015). Automatic ratio switching.
- Immersion Corporation foundational haptic patents (1995-2003 priority). Expired.

### Claim-form embodiments

1. A method for navigating content by feel, comprising: providing haptic feedback
   events at a first quantization ratio mapping each feedback event to a first
   content interval; receiving a mode-selection input; and responsively providing
   haptic feedback events at a second quantization ratio mapping each event to a
   second, different content interval; wherein the user navigates by counting
   feedback events rather than by observing a visual display.

2. The method of embodiment 1, wherein the quantization ratios form a geometric
   series (e.g., 1:1, 1:10, 1:100).

3. The method of embodiment 1, wherein the quantization ratios form a decimal
   series corresponding to unit, tens, and hundreds positions.

4. The method of embodiment 1, wherein the mode-selection input is a physical
   button, a gesture on a touch surface, a voice command, a distinct input
   pattern (e.g., double-press, long-press), or a squeeze force threshold.

5. The method of embodiment 1, wherein the system automatically selects the
   quantization ratio based on the length of the content being navigated,
   starting coarser for longer content.

6. The method of embodiment 1, wherein the feedback events are tactile clicks
   from a mechanical detent mechanism, vibration pulses from a linear resonant
   actuator, or piezoelectric impulses.

7. The method of embodiment 1, applied to a rotary encoder, a linear slider, a
   touchpad swipe, or a squeeze-pressure input.

8. The method of embodiment 1, wherein the content is a list, a document, a
   timeline, a map, a menu tree, a frequency dial, or a numbered address.

9. The method of embodiment 1, wherein direction is encoded by distinct feedback
   waveforms (e.g., up-tick vs. down-tick).

10. The method of embodiment 1, wherein the device has no visual display and is
    operated entirely by tactile feedback.

11. The method of embodiment 1, implemented on a wrist-worn device, a ring, a
    clip-on rotary control, a repurposed fitness tracker, or a modified game
    controller.

### Negative limitations

- The method MUST NOT require visual confirmation of position; feedback events
  alone convey distance traveled.

### Variant enumeration

- Feedback type: mechanical click, vibration burst, electrotactile pulse,
  temperature pulse, air-puff, bone-conduction tone.
- Ratio selection: explicit button, context-automatic, voice command, grip
  pressure, tilt angle, proximity sensor, time-based (accelerate after sustained
  input).
- Content types: phone contacts, playlist, text document, map coordinates, radio
  frequencies, thermostat settings, cooking timer, medication schedule.
- Platforms: standalone device, phone peripheral, smartwatch app, game
  controller accessory, assistive technology peripheral.

---

## PUB-04: Multi-Site Body-Distributed Haptic Communication Channel

**Field:** Wearable communication devices; sensory substitution; accessibility.

**Abstract:** A communication system distributing haptic stimulation across
multiple body sites using heterogeneous actuators (vibrotactile, electrotactile,
mechanotactile). Each site is independently addressable for intensity and
frequency. A learnable symbol vocabulary maps to actuator patterns, enabling
text, navigation, and alert communication through the body without visual or
auditory display. The system is designed to operate with repurposed consumer
devices (retired phones, fitness bands) rather than purpose-built hardware.

**Venue:** Zenodo.

**Prior art cited:**
- EP 3 063 502 A1 (priority 2013). Multiple stimulus modules at spatially
  separated positions, each controllable for intensity and frequency, operating
  in vibrotactile, electrotactile, and mechanotactile modes.
- TAPS (Purdue). 39 phonemes and 500-word vocabulary on 4x6 tactor array.
- Neosensory (~23 filings). Sensory substitution wearables.
- Bach-y-Rita electrotactile sensory substitution (1969 onward).
- HyVE hybrid vibro-electrotactile stimulation.
- Morse code as AAC access method (ASHA professional guidance, decades).
- US 5,297,041. Tactile communication in the accessibility lineage.

### Claim-form embodiments

1. A method for communicating information through the body, comprising:
   distributing a plurality of haptic actuators across two or more body sites;
   defining a symbol vocabulary mapping symbols to spatiotemporal patterns of
   actuator activations across said body sites; encoding a message as a sequence
   of symbols from said vocabulary; and rendering the encoded message by
   activating actuators according to the spatiotemporal patterns.

2. The method of embodiment 1, wherein the actuators are heterogeneous,
   comprising two or more of: vibrotactile motors, electrotactile electrodes,
   mechanotactile pressure elements, and thermal elements.

3. The method of embodiment 1, wherein the actuators are housed in repurposed
   consumer devices including retired smartphones, fitness bands, or smartwatches
   that retain functional vibration motors.

4. The method of embodiment 1, further comprising a synchronization protocol
   that compensates for latency differences between heterogeneous actuators at
   different body sites.

5. The method of embodiment 4, wherein the synchronization protocol includes
   per-actuator calibration of onset latency and intensity scaling, performed
   automatically or during a user calibration session.

6. The method of embodiment 1, further comprising a graceful-degradation mode
   wherein loss of one or more actuators causes the vocabulary to fall back to
   a reduced symbol set deliverable on the remaining actuators without message
   loss.

7. The method of embodiment 1, wherein the symbol vocabulary is based on Morse
   code, Braille cell patterns, a Huffman-optimal code, or a custom learned
   alphabet.

8. The method of embodiment 1, wherein each body site is independently
   addressable for intensity, frequency, waveform shape, and duration.

9. The method of embodiment 1, applied to navigation (turn-by-turn directions),
   text messaging, alert notification, clock/timer feedback, or language
   translation.

10. The method of embodiment 1, wherein the system operates bidirectionally:
    the user inputs by tapping, squeezing, or moving the actuator housings,
    and receives by feeling the actuator output.

### Negative limitations

- The system MUST NOT require a visual display for message reception.
- The system MUST NOT require purpose-built hardware; it MUST be operable with
  consumer devices already owned by the user.

### Variant enumeration

- Body sites: wrist (left/right), upper arm, ankle, waist, shoulder, chest,
  finger, behind ear, sole of foot.
- Actuator types: eccentric rotating mass, linear resonant actuator,
  piezoelectric, electrotactile electrode, Peltier thermal, pneumatic bladder.
- Vocabularies: Morse, Braille mapping, phoneme set, custom frequency-division,
  spatial encoding (location = letter).
- Transport: Bluetooth LE, Wi-Fi Direct, wired bus, near-field magnetic
  induction.

---

## PUB-05: Tripartite Outcome Typing for Multi-Agent Judgment

**Field:** Multi-agent AI systems; collaborative decision-making.

**Abstract:** A multi-agent system in which every judgment event produces one of
exactly three typed outcomes: convergence (agents agree), divergence (agents
disagree and the disagreement is preserved with attribution), or escalation
(the question is routed to a human decision-maker). The system prohibits agents
from performing artificial consensus or artificial disagreement, though the
prohibition is a policy constraint with no specified detection mechanism.

**Venue:** Zenodo, arXiv.

**Prior art cited:**
- ARAT, arXiv:2607.19899, PAAMS 2026. Agents report independently to a routing
  agent emitting exactly three decision types including mandatory human
  escalation gated by a safety flag.
- DCI, arXiv:2603.11781. Typed epistemic acts, first-class tension objects,
  decision packets carrying minority report preserving dissent.
- Wawer and Chudziak, arXiv:2606.04223. Disagreement preserved and categorized
  into four typed states with disagreement-aware routing.
- Sela, arXiv:2604.26561. Names "artificial consensus" as the failure mode,
  preserves attribution, human coherence validation.
- Dung argumentation labelling (IN / OUT / UNDEC), 1995.

### Claim-form embodiments

1. A method for producing judgments in a multi-agent system, comprising: having
   each of a plurality of agents independently produce an assessment of a common
   question; comparing the assessments to determine whether they converge or
   diverge; producing a typed outcome record classified as one of: convergence,
   divergence, or escalation; wherein a divergence outcome preserves each
   agent's assessment with attribution to its author; and wherein an escalation
   outcome suspends further agent action and routes the question to a human.

2. The method of embodiment 1, wherein the type of the outcome record is a
   first-class datum that downstream processes can branch on, not an annotation
   or metadata.

3. The method of embodiment 1, wherein divergence records preserve the full text
   of each dissenting assessment, not merely the fact that disagreement occurred.

4. The method of embodiment 1, wherein the convergence threshold is configurable
   per question type.

5. The method of embodiment 1, further comprising a prohibition on agents
   modifying their assessments after observing other agents' assessments, unless
   explicitly entering a deliberation phase.

6. The method of embodiment 1, wherein the escalation disposition is triggered
   by any of: divergence exceeding a configured severity threshold, any agent
   setting a safety flag, the question matching a class of questions requiring
   human judgment, or low overall confidence.

7. The method of embodiment 1, wherein no accuracy ranking of agents across
   sessions is computed or stored, to prevent anchoring effects in future
   judgments.

8. The method of embodiment 1, applied to content moderation decisions,
   financial risk assessments, medical triage recommendations, code review
   verdicts, or legal case assessments.

9. A system comprising one or more processors and memory storing instructions
   that, when executed, perform the method of any of embodiments 1 through 8.

### Negative limitations

- The system MUST NOT silently merge divergent assessments into a single
  unattributed output.
- The system MUST NOT rank agents by historical accuracy across sessions.
- Escalation MUST NOT be suppressible by any agent; once triggered, only a human
  can resolve it.

### Variant enumeration

- Agent types: LLM-based, rule-based, human expert, hybrid.
- Convergence tests: unanimous agreement, supermajority, semantic similarity
  above threshold, no material contradiction.
- Escalation triggers: safety flag, divergence severity, question class,
  confidence floor, timeout, human request.
- Output formats: structured JSON, natural-language summary with tagged
  attributions, decision tree with branches labeled by agent.

---

## PUB-06: Single-Payer Multi-Provider AI Model Orchestrator

**Field:** Cloud computing; AI inference routing; SaaS billing architecture.

**Abstract:** An orchestration system that is the customer of record with
multiple AI model providers, routes user requests to providers based on cost,
capability, latency, or policy, and bills the end user a single consolidated
invoice. The orchestrator holds the provider accounts (with optional
bring-your-own-key for customers). Routing may substitute providers
transparently or by customer selection. The system includes a local/self-hosted
model as a floor provider for cost control and sovereignty.

**Venue:** Zenodo.

**Prior art cited:**
- OpenRouter (operating publicly since early 2023). Customers buy credits,
  platform fee, model providers as intended third-party beneficiaries, routing
  by default prioritizing price, fallbacks on by default, BYOK as taxed
  exception, local LLM support.
- Infobip US 2025/0165752 (priority 2023-11-22). Determining provider among
  plurality of LLM providers matching capability, auto mode selecting without
  per-request approval on least cost or fallback basis, local LLM models named
  alongside cloud providers.
- Gravitant/IBM US 2014/0280966 (priority 2013). Broker with predefined
  accounts, consolidated monthly bill across cloud providers.
- Telecom least-cost routing US 6,167,124 (priority 1995). Carrier substitution
  as aggregator leverage, single customer bill.
- FrugalGPT, arXiv:2305.05176, May 2023. Cost-driven substitution among
  commercial LLM APIs.

### Claim-form embodiments

1. A method for routing AI inference requests, comprising: maintaining accounts
   with a plurality of AI model providers; receiving a user request; selecting a
   provider based on one or more of cost, capability match, latency, geographic
   constraint, or policy; forwarding the request to the selected provider using
   the orchestrator's own credentials; receiving the response; and billing the
   user at a single rate that is independent of which provider was selected.

2. The method of embodiment 1, further comprising a local or self-hosted model
   as one of the plurality of providers, serving as a cost and sovereignty floor.

3. The method of embodiment 1, wherein the user may supply their own API key for
   one or more providers (bring-your-own-key), and the orchestrator routes using
   the user's key for that provider while using its own keys for others.

4. The method of embodiment 1, wherein provider selection is transparent to the
   user (the user does not choose and may not know which provider served the
   request).

5. The method of embodiment 1, wherein the user selects the provider or model
   explicitly per request, and the orchestrator routes accordingly.

6. The method of embodiment 1, further comprising fallback routing: if the
   primary selected provider returns an error or exceeds a latency threshold,
   the request is re-routed to an alternative provider automatically.

7. The method of embodiment 1, further comprising a published sub-processor list
   identifying all providers in the routing pool, updated with notice when
   providers are added or removed.

8. The method of embodiment 1, further comprising metering and rate limiting on
   a per-user, per-model, or per-provider basis.

9. The method of embodiment 1, further comprising a quality evaluation comparing
   responses from different providers on the same input, used to calibrate
   routing decisions.

10. The method of embodiment 1, applied to text generation, code completion,
    image generation, speech-to-text, embedding computation, or any AI model
    inference endpoint.

### Negative limitations

- The orchestrator MUST NOT present itself as the creator or developer of the
  underlying models.
- The orchestrator MUST NOT route user data through a provider's free/research
  tier where that tier's terms permit the provider to use submitted data for
  model development, without the user's explicit consent.

### Variant enumeration

- Routing strategies: least cost, lowest latency, round-robin, capability match,
  geographic affinity, load balancing, A/B testing, user preference.
- Provider types: cloud API (OpenAI, Anthropic, Google, Mistral, Cohere), cloud
  inference platform (AWS Bedrock, Azure AI, Groq, Together), self-hosted
  open-weights model (Llama, Mistral, Qwen), local on-device model.
- Billing: per-token, per-request, subscription, prepaid credits, usage-capped.
- BYOK variants: per-provider keys, per-model keys, key rotation, key escrow.

---

## PUB-07: Single-Site Bidirectional Adhesive Bioelectronic Interface

**Field:** Bioelectronics; wearable computing; human-computer interaction.

**Abstract:** A wearable electrode system wherein the same individually
addressable electrode both detects biometric electrical signals from the skin
(sensing mode) and applies electrical stimulation to the skin (output mode). The
electrode alternates between modes or employs time-division multiplexing to
perform both functions at a single body site, eliminating the need for separate
sensing and stimulation hardware. Applications include bidirectional
communication, prosthetic interoperability, and volitional biosignal input.

**Venue:** Zenodo.

**Prior art cited:**
- Kinaptic US 11,229,787 B2 (priority 2016). Claim 1: same individually
  addressable electrode detects biometric signals and applies stimulation.
- US 10,698,492 (Daniels). Same conductive patches detect and apply electrical
  activity; gaming and remote control applications.
- Xu, Akhtar, Bretl and Rogers, *Advanced Materials*, Oct 2015. Sensorimotor
  prosthetic control.
- US 2018/0093091. Stimulation-artifact rejection for same-site operation.
- Pedro Lopes, CHI/UIST body of work. EMS as interaction modality.
- US 5,974,262 and US 10,427,042. Adjacent art on volitional heart-rate
  modulation as input.

**Regulatory note:** Any device applying electrical current to skin, even for
non-medical purposes, is FDA Class II (21 CFR 890.5850, product codes NGX and
NYZ). A 510(k) is required before commercial distribution. This disclosure does
not constitute a product and is published for prior-art purposes only.

### Claim-form embodiments

1. A wearable system comprising: one or more adhesive electrodes at a body site,
   each electrode configured to operate in a sensing mode detecting biometric
   electrical signals and in a stimulation mode applying electrical stimulation,
   with time-division multiplexing between modes.

2. The system of embodiment 1, wherein stimulation artifacts in the sensing
   signal are rejected by a blanking interval, adaptive filtering, or
   template subtraction.

3. The system of embodiment 1, wherein the stimulation waveforms encode a
   message using distinguishable waveform signatures mapped to a symbol
   alphabet, such that different symbols produce different perceived sensations.

4. The system of embodiment 1, wherein the sensed biometric signal is a
   voluntary muscle contraction, a volitional heart-rate change, a galvanic
   skin response modulation, or an electrooculographic signal, interpreted as
   user input.

5. The system of embodiment 1, applied to: bidirectional communication between
   two wearers, prosthetic device control, gaming interaction, accessibility
   input, or biofeedback training.

6. The system of embodiment 1, wherein the limited output is constrained by a
   hardware current limiter that cannot be overridden by software, ensuring
   compliance with limited-output safety requirements.

7. The system of embodiment 1, implemented using flexible printed-circuit
   electrodes, conductive hydrogel patches, conductive fabric, or screen-printed
   conductive ink on adhesive substrate.

### Negative limitations

- The system MUST NOT exceed limited-output current thresholds as defined by
  applicable regulatory classification.
- The system MUST NOT be marketed for therapeutic, diagnostic, or medical
  purposes without separate regulatory clearance.

### Variant enumeration

- Electrode materials: Ag/AgCl, conductive hydrogel, conductive polymer,
  gold-plated flex PCB, graphene ink, carbon nanotube film.
- Body sites: forearm, wrist, fingertip, upper arm, calf, chest, behind ear.
- Multiplexing: time-division, frequency-division, spatial (adjacent electrodes
  alternate roles).
- Communication: Bluetooth LE, NFC, wired to phone, local RF.

---

## PUB-08: Post-Hoc Path Reconstruction Weighted for Self-Improvement

**Field:** Machine learning; reinforcement learning from self-generated data.

**Abstract:** A method for agent self-improvement in which the agent (a) attempts
a task, (b) after completion, reconstructs a structured path narrative explaining
how the task was accomplished, where the reconstruction is generated post-hoc
and need not be faithful to the actual execution trace, (c) weights the
reconstructed path by a success metric, and (d) feeds the weighted path back
into its own training or context for future tasks. The method explicitly embraces
the non-faithfulness of post-hoc reconstruction as a feature rather than a
defect.

**Venue:** arXiv (best fit for ML research), Zenodo.

**Prior art cited:**
- STaR (Zelikman et al., Mar 2022). The killer reference. Generates rationales,
  and where the answer is wrong, generates a rationale given the correct answer,
  then fine-tunes on rationales that yielded correct answers. Post-hoc
  rationalization mode is the defining characteristic.
- Hindsight Experience Replay (Andrychowicz et al., 2017). Relabels the goal
  on actual trajectories. Does NOT generate narratives or weight by success.
- Explanation-based learning (Mitchell et al., 1986). Solve, explain the
  successful trace, generalize, install.
- Soar chunking (Laird, Newell, Rosenbloom, 1986). Learning from retrospective
  analysis of successful problem-solving.
- Reward-weighted regression (Peters and Schaal, 2007); Advantage-weighted
  regression (Peng et al., 2019). Success-weighting is textbook.
- Generative Agents (Park et al., 2023). Assigns explicit importance to
  retrospective self-generated memories.
- Math-Shepherd. Per-step process reward scores on self-generated solutions.

### Claim-form embodiments

1. A method for agent self-improvement comprising: executing a task to produce
   an outcome; after execution, generating a structured path narrative purporting
   to explain the execution, wherein the narrative is generated post-hoc and may
   diverge from the actual execution trace; scoring the narrative by a success
   metric applied to the outcome; and incorporating the scored narrative into the
   agent's training data, context window, or memory for future tasks, with
   incorporation weighted by the success score.

2. The method of embodiment 1, wherein the success metric is a continuous value
   rather than a binary pass/fail.

3. The method of embodiment 1, wherein the success metric is a composite of
   outcome correctness, efficiency, and alignment with stated objectives.

4. The method of embodiment 1, wherein the path narrative is generated by the
   same agent that performed the task, using only the task description and the
   outcome, without access to an execution log.

5. The method of embodiment 1, wherein the path narrative is generated by a
   different agent or model than the one that performed the task.

6. The method of embodiment 1, applied iteratively: the agent performs successive
   tasks, generates and scores narratives, and accumulates weighted narratives
   over time, such that the distribution of stored narratives shifts toward
   higher-scoring approaches.

7. The method of embodiment 1, wherein narratives scoring below a threshold are
   discarded rather than stored with low weight.

8. The method of embodiment 1, wherein the structured path narrative includes
   decision points, alternatives considered, and stated reasons for choices,
   regardless of whether those were the actual reasons during execution.

9. The method of embodiment 1, applied to: code generation, theorem proving,
   creative writing, strategic planning, customer support, or any task with a
   measurable outcome.

### Negative limitations

- The method does NOT require the generated narrative to faithfully represent
  the actual execution trace; non-faithfulness is explicitly permitted.
- The method does NOT rank agents against each other; self-improvement applies
  within a single agent's trajectory.

### Variant enumeration

- Narrative generation: same agent, different agent, ensemble, human-in-loop.
- Success metrics: binary, continuous, multi-dimensional, human-rated, automated
  evaluator, composite.
- Incorporation: fine-tuning, in-context few-shot examples, retrieval-augmented
  memory, weighted sampling from a narrative database.
- Iteration: single pass, epoch-based, continuous online learning.

---

# BATCH 2 — CROWDED INVENTIONS

These have narrow surviving lanes. The goal is to publish the narrow lane
precisely, cite the crowding art, and enumerate variants of the narrow lane to
close off what is left. A later filer patents the variant you forgot.

---

## PUB-09: Sealed Independent Estimation with Attributed Bias Disclosure

**Field:** Collaborative forecasting; multi-agent judgment aggregation.

**Abstract:** A method for group estimation in which each participant (human or
agent) seals their estimate before any other estimate is visible, all estimates
are revealed simultaneously, and each participant is required to declare their
own known biases at the moment of reveal. The system enforces a prohibition on
accuracy ranking across sessions to prevent anchoring effects in future
estimates.

**Venue:** Zenodo, arXiv.

**Prior art cited:**
- Planning Poker (Grenning 2002, Cohn 2005) plus commercial implementations.
  Private independent estimate, simultaneous reveal, to defeat anchoring.
- Delphi / Wideband Delphi / e-Delphi, RAND 1950s onward. Independent
  estimates with controlled feedback and anonymity.
- Unanimous AI portfolio (~40 patents) including US 11,941,239 B2. Machine-
  implemented collaborative forecasting, priority 2014.
- Commit-reveal patent family: US 10,872,487; 11,069,171; 11,361,607;
  11,532,195; 11,580,808; 12,322,217. Cryptographic sealing mechanism.
- Structured Analytic Techniques (CIA/ODNI Tradecraft Primer 2009). Mandatory
  surfacing of one's own assumptions at judgment time.

**What survives narrowly:** Mandatory *attributed* self-bias declaration executed
at the reveal boundary, combined with an enforced prohibition on accuracy
ranking across sessions. Delphi runs on anonymity, so attribution is the
opposite design. No reference found prohibits accuracy ranking as an anchoring
control.

### Claim-form embodiments

1. A method for multi-party estimation comprising: receiving from each of a
   plurality of estimators a sealed estimate of a common quantity, each estimate
   sealed before any other estimate is visible to any estimator; simultaneously
   revealing all sealed estimates to all estimators; requiring each estimator to
   produce, at the moment of reveal, an attributed declaration of their own
   known biases, assumptions, or conflicts of interest bearing on the estimate;
   and recording each bias declaration alongside the estimate with attribution
   to the declaring estimator.

2. The method of embodiment 1, wherein the sealing is enforced by cryptographic
   commitment: each estimator publishes a hash of their estimate, and later
   reveals the estimate for verification against the published hash.

3. The method of embodiment 1, wherein the bias declaration is structured,
   comprising one or more of: financial interest, domain expertise or lack
   thereof, emotional attachment, recency bias source, anchoring source, and
   information asymmetry.

4. The method of embodiment 1, further comprising a prohibition on computing,
   storing, or displaying any accuracy ranking of estimators across estimation
   sessions.

5. The method of embodiment 4, wherein the prohibition is enforced by the system
   design: no estimator identity is linked to outcome accuracy in any persistent
   store, and historical estimates are stored without outcome labels.

6. The method of embodiment 1, further comprising a deliberation phase after
   reveal in which estimators may update their estimates, wherein any update is
   recorded alongside the original and the declared bias, preserving the full
   trajectory.

7. The method of embodiment 1, wherein the estimators are AI agents, human
   participants, or a mixture thereof.

8. The method of embodiment 1, wherein the common quantity is a probability,
   a date, a cost, a risk score, a duration, or any scalar or categorical value.

9. The method of embodiment 1, applied to software estimation, risk assessment,
   medical prognosis, financial forecasting, intelligence analysis, or project
   planning.

10. The method of embodiment 1, wherein the bias declaration is non-anonymous:
    each declaration is attributable to a named or identified estimator, in
    deliberate contrast to anonymous estimation protocols.

### Negative limitations

- The system MUST NOT compute or display any per-estimator accuracy ranking
  across sessions.
- The system MUST NOT reveal any estimate before all estimates are sealed.
- Bias declarations MUST NOT be anonymous; each is attributed to its author.

### Variant enumeration

- Sealing: cryptographic hash commitment, encrypted envelope, trusted third
  party, time-locked submission.
- Bias categories: financial, expertise, emotional, anchoring, information
  asymmetry, organizational pressure, cultural.
- Aggregation after reveal: simple average, median, weighted by self-reported
  confidence, deliberated consensus, no aggregation (preserve individual
  estimates).
- Participants: all human, all AI agent, mixed, sequential (Delphi-like rounds
  but with attribution and no ranking).

---

## PUB-10: Notification Escalation Ladder with Typed Terminal States (ESCALATE)

**Field:** Notification systems; incident management; alerting infrastructure.

**Abstract:** An alerting standard in which every notification that enters an
escalation ladder MUST terminate in one of a closed set of named terminal
states. Silence is not a permitted terminal state. The system provides a stable
deduplication identity per alert, an ordered ladder of escalation paths, typed
terminal states (acknowledged, resolved, exhausted), and a prohibition on
informational messages entering the escalation ladder.

**Venue:** IETF Internet-Draft (primary -- this is a protocol/standard), Zenodo.

**Prior art cited:**
- US 9,886,840 B2 (Swift Weather, priority 2014). Loops until acknowledgement
  or until all recipients' devices have been sent. Per-recipient ack status.
- US 7,836,081 B2 (Compressus, priority 2005). Escalation tree with ordered
  levels pursued until fulfillment, terminating in human intervention requiring
  physical acknowledgment, with verification appended to archive.
- US 8,762,190 B1 and family (PagerDuty, priority 2012). Escalation steps,
  notification methods, acknowledgement, re-notification, resolution.
- OASIS CAP v1.2 (2010). Typed message semantics: Alert / Update / Cancel /
  Ack / Error.
- PagerDuty `dedup_key` and PD-CEF. Deduplication identity as documented API.
- Everbridge (~160 notification patents, unswept -- cited as known gap).

**What survives narrowly:** The closed-set, write-required property: a
conformance rule making an implementation non-conformant if any alert record
exists without a terminal value.

### Claim-form embodiments

1. A method for managing notification escalation, comprising: assigning a stable
   deduplication identity to each alert event; classifying the alert as one of
   a set of actionable severity levels, excluding informational messages from
   escalation; escalating the alert through an ordered sequence of notification
   paths; and requiring that every alert record terminate in one of a closed set
   of named terminal states.

2. The method of embodiment 1, wherein the closed set of terminal states
   comprises at least: acknowledged (a recipient confirmed receipt), resolved
   (the underlying condition was addressed), and exhausted (all notification
   paths were attempted without acknowledgment).

3. The method of embodiment 1, wherein an alert record that has not reached a
   terminal state is classified as open, and the system provides a query
   interface returning all open alert records.

4. The method of embodiment 1, wherein silence (no response and no recorded
   outcome) is explicitly not a permitted terminal state; an alert that receives
   no response MUST transition to the exhausted terminal state.

5. The method of embodiment 1, wherein the deduplication identity is a content-
   derived hash or a system-assigned unique identifier, and subsequent
   occurrences of the same event increment a counter rather than creating a new
   alert record.

6. The method of embodiment 1, wherein informational messages are classified as
   a separate type that does not enter the escalation ladder, does not require
   a terminal state, and does not produce escalation fatigue.

7. The method of embodiment 1, wherein each step in the escalation ladder
   specifies a notification method (push notification, SMS, phone call, email,
   physical alarm, in-person dispatch), a timeout, and a next step if the
   timeout expires without acknowledgment.

8. The method of embodiment 1, wherein the exhausted terminal state triggers a
   secondary action: logging to a permanent audit record, activating a backup
   system, or initiating a welfare check.

9. The method of embodiment 1, wherein a conformance test verifies that no alert
   record in the system exists without a terminal-state value, and any such
   record constitutes a conformance failure.

10. The method of embodiment 1, applied to: incident management, medical alert
    systems, industrial safety, weather warning dissemination, cybersecurity
    alerting, or personal safety notification.

11. The method of embodiment 1, wherein the terminal state, the timestamp of
    transition, and the identity of the acknowledging party (if any) are stored
    in an append-only audit log.

### Negative limitations

- Silence MUST NOT be a permitted terminal state.
- Informational messages MUST NOT enter the escalation ladder.
- An alert record MUST NOT exist without a terminal-state value; absence of a
  terminal state is a conformance failure, not a valid state.

### Variant enumeration

- Terminal states: acknowledged, resolved, exhausted, superseded, retracted,
  muted-with-reason, deferred-to-date.
- Escalation paths: push, SMS, call, email, Slack/Teams, physical buzzer,
  in-person, all-channel simultaneous.
- Deduplication: content hash, source+type composite key, external ticket ID,
  time-windowed grouping.
- Severity levels: critical, warning, watch, advisory; or any ordered set.
- Deployment: standalone service, library, SaaS API, embedded in monitoring
  platform.

### Machine-readable artifact

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ESCALATE Alert Record",
  "type": "object",
  "required": ["dedup_id", "severity", "summary", "created_at", "terminal_state"],
  "properties": {
    "dedup_id": { "type": "string" },
    "severity": { "enum": ["critical", "warning", "watch"] },
    "summary": { "type": "string" },
    "created_at": { "type": "string", "format": "date-time" },
    "terminal_state": {
      "type": "object",
      "required": ["value", "at"],
      "properties": {
        "value": { "enum": ["acknowledged", "resolved", "exhausted"] },
        "at": { "type": "string", "format": "date-time" },
        "by": { "type": "string" }
      }
    },
    "escalation_log": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "step": { "type": "integer" },
          "method": { "type": "string" },
          "sent_at": { "type": "string", "format": "date-time" },
          "timeout_seconds": { "type": "integer" }
        }
      }
    }
  }
}
```

---

## PUB-11: Scale-Invariant Composable Visual Grammar

**Field:** Visual communication; machine-readable codes; information design.

**Abstract:** A visual symbol system in which atomic elements are simultaneously
human-recognizable semantic units and machine-decodable tokens. The same
grammar's composition operators produce a composite whose human meaning is a
compositional function of its atoms' meanings AND whose machine payload is a
compositional function of their encodings. The grammar operates at multiple
spatial scales: the coarsest scale encodes presence/category (recognizable from
a distance), finer scales encode specific detail (readable up close or by
camera).

**Venue:** Zenodo, IP.com.

**Prior art cited:**
- Apple US 11,755,854 B2 (priority 2020, granted 2023). Single marker with
  multiple sets of markings at different scales, coarsest = presence, next =
  category, finest = detail, decoded progressively.
- Zlango US 8,775,526 B2 (filed 2007). Bounded set of visual symbols whose
  meaning is modified by neighbors, composed into messages, carried as compact
  machine-readable codes.
- Xerox DataGlyph (1990-1995). Grammar of primitive marks composing into
  machine payload, designed as neutral texture.
- Digimarc. Aesthetically designed graphics that ARE the machine-readable code.
- d-touch (CHI 2009). Published the exact motivating problem: existing markers
  are not expressive to humans.

**What survives narrowly:** A claim where the human-semantic composition rule
is isomorphic to the machine-encoding composition rule -- a single atom is
simultaneously a complete human-glance-identifiable semantic unit and a machine-
decodable token, and the same grammar governs both.

### Claim-form embodiments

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

### Negative limitations

- The visual elements MUST NOT require a separate, visually distinct
  machine-readable code (e.g., a QR code alongside the visual); the visual
  element IS the code.
- The composition rules for human meaning and machine payload MUST be the same
  rules, not parallel independent systems.

### Variant enumeration

- Atomic element forms: geometric shapes, stylized icons, typographic glyphs,
  color patches, textured regions, topological features.
- Composition dimensions: spatial adjacency, layering, color combination,
  rotation, scale nesting.
- Machine decoding: computer vision, structured light, IR/UV fluorescence,
  depth sensing.
- Payload types: URL, identifier, authentication token, metadata record,
  instruction set.

---

## PUB-12: Actuator-Wear-Aware Input Codebook Optimization

**Field:** Assistive technology; input device design; information-theoretic
optimization.

**Abstract:** A method for optimizing the assignment of input symbols to
physical actuator sequences (button presses, switch activations) that
incorporates actuator wear as a cost term in the optimization. The codebook is
derived from a generalized Huffman coding where per-symbol cost includes not
only expected activation count (throughput) but also the remaining cycle life of
each specific actuator, the differential wear rate across heterogeneous
switches, and optionally the user's existing muscle memory for the current
platform. The codebook may be re-derived at runtime as actuator wear
progresses.

**Venue:** Zenodo, arXiv.

**Prior art cited:**
- arXiv:1606.02552 (Northeastern, 2016). Decision tree requiring fewest expected
  queries per decision sequence, posed as Huffman code with variable integer
  cost, solved with Golin's method. Expected queries = expected physical switch
  activations.
- H4-Writer (UIST 2011). Huffman coding to assign minimized key sequences
  across four physical buttons, eyes-free, covering modes and commands.
- Golin, Kenyon, Young (STOC 2002). General theory of optimal prefix-free codes
  with arbitrary unequal per-symbol costs.
- US 9,123,467. Tracks switching cycles and rotates which switches carry which
  operations to balance wear.

**What survives narrowly:** Placing actuator wear INSIDE the codebook
optimization as a cost term, with per-switch remaining-cycle-life telemetry
re-deriving the codebook at runtime.

### Claim-form embodiments

1. A method for assigning input symbols to actuator sequences, comprising:
   measuring or estimating the remaining cycle life of each of a plurality of
   physical actuators; computing a per-actuator cost that incorporates the
   remaining cycle life, such that actuators with fewer remaining cycles are
   assigned higher cost; deriving an optimal prefix-free code (codebook) over
   the symbol set using a generalized Huffman algorithm with per-actuator costs;
   and assigning the derived codebook to the input device.

2. The method of embodiment 1, wherein the codebook is re-derived at runtime
   when any actuator's remaining cycle life crosses a configured threshold.

3. The method of embodiment 1, wherein the actuators are heterogeneous (e.g.,
   different switch types, button sizes, or mechanical lifetimes) and the cost
   function reflects their different wear rates.

4. The method of embodiment 1, further comprising a muscle-memory preservation
   term that penalizes reassignment of high-frequency symbols to different
   actuator sequences, balancing wear optimization against user retraining cost.

5. The method of embodiment 1, wherein the remaining cycle life is estimated
   from a counter of activations since last replacement, a manufacturer-rated
   lifetime, and optionally a measured force-displacement curve indicating
   degradation.

6. The method of embodiment 1, wherein the symbol set includes characters,
   words, commands, navigation actions, or any discrete input vocabulary.

7. The method of embodiment 1, applied to: assistive technology switches,
   industrial control panels, musical instrument controllers, gaming
   controllers, or any multi-actuator input device with finite mechanical
   lifetime.

8. The method of embodiment 1, further comprising notification to the user when
   a codebook change is pending, with an option to defer the change.

### Negative limitations

- The optimization MUST NOT treat all actuators as having equal cost; per-
  actuator differentiation is required.
- Codebook changes MUST NOT occur without notifying the user.

### Variant enumeration

- Wear metrics: activation count, force degradation, contact resistance,
  debounce time increase, audible click volume change.
- Optimization algorithms: generalized Huffman, dynamic programming, simulated
  annealing, integer linear programming.
- Actuator types: mechanical switches, membrane buttons, capacitive touch,
  force-sensitive resistors, sip-and-puff, eye-gaze dwell targets.
- Preservation strategies: no change (rebuild from scratch), penalize high-
  frequency symbol reassignment, lock top-N symbols, gradual migration.

---

## PUB-13: Agent-Addressed Passive Accessibility Credential

**Field:** Assistive technology; wearable computing; agent-addressable identity.

**Abstract:** A batteryless passive token (NFC tag, RFID tag, or similar) worn
on the person that carries a structured, machine-readable accessibility profile
addressed to autonomous agents and AI systems. The profile contains attend-to-me
directives (how the system should listen to, communicate with, and interact with
the wearer) rather than diagnostic or medical information. The profile is
authored and controlled by the wearer. The token operates without a server
round-trip; the full profile is stored on the token itself.

**DESIGN NOTE: This publication deliberately omits the confidence-discount
element from earlier designs.** The prior art search identified a design defect:
a machine-executable instruction to systematically discount a disabled person's
utterances would, once emitted as a context-free directive, be honored by
systems in hiring, policing, banking, and medical triage that the wearer never
contemplated. The recommended fix, adopted here: separate "how to attend to me"
from "how much my input counts," and build only the former.

**Venue:** Zenodo, arXiv.

**Prior art cited:**
- GPII / Cloud4all (EU FP7, 2011-2015). Preference sets from wearable key-token
  including NFC ring, with server-side preferences. Stated motivation: users
  do not need to negotiate, explain, or justify their needs.
- ISO/IEC 24751-2 / IMS AccessForAll PNP. Control category carries voice
  recognition profile, debounce keys, dwell time. Directive grammar with
  priorities (required, preferred, optionally use, prohibited).
- US 2007/0120683. Batteryless induction-powered transponder on a human, storing
  directive content in own memory, no database lookup.
- Honda US 7,269,480. Mobile robot reading worn RFID tag to select per-person
  communication content.
- ABLD / AREL (published 2026-04-02). Batteryless NFC tag on clothing/lanyard
  carrying structured ADA accommodation profile.
- US 2024/0236633 A1 (priority 2023). Personal ID wearable with care
  instructions for non-verbal individuals in AI-inflected system.
- Hidden Disabilities Sunflower scheme. Documented counterfeiting and abuse.

**What survives narrowly (only as combination):**
1. Evidentiary weighting: a per-speaker confidence prior, as distinct from
   device configuration.
2. Attend-versus-disregard arbitration in continuous multi-party listening,
   keyed to wearer-declared policy.
3. Resolution with no server round-trip, payload on the tag.
4. The addressee is an autonomous agent's input pipeline, not an assistive-
   technology configuration stack.

**NOTE: This publication publishes #2, #3, #4 but OMITS #1 (confidence
weighting). The confidence element is excluded by design per the design note
above.**

### Claim-form embodiments

1. A wearable token system comprising: a batteryless passive token (NFC, RFID,
   or similar) worn on the person; a structured accessibility profile stored
   entirely on the token, authored and modifiable by the wearer; wherein the
   profile contains attend-to-me directives describing how an autonomous system
   should communicate with, listen to, and interact with the wearer.

2. The system of embodiment 1, wherein the attend-to-me directives include one
   or more of: preferred communication modality (speech, text, sign, symbol
   board), speech rate preference, pause tolerance (how long to wait before
   interpreting silence as turn completion), preferred vocabulary level,
   sensory preferences (volume, contrast, vibration), and interaction style
   (directive, conversational, minimal).

3. The system of embodiment 1, wherein the profile explicitly does NOT contain
   diagnostic information, medical history, or any instruction to discount,
   reduce, or differentially weight the wearer's input or utterances.

4. The system of embodiment 1, wherein the profile is read by an autonomous
   agent's input pipeline to configure how the agent attends to the wearer in
   a multi-party listening environment.

5. The system of embodiment 1, wherein the profile includes a multi-party
   arbitration policy: instructions for how the agent should handle the wearer's
   contributions in a group conversation (e.g., do not interrupt, allow extended
   pauses, confirm understanding before proceeding).

6. The system of embodiment 1, wherein the profile is resolved entirely from
   the token's on-board storage with no network request, no server lookup, and
   no cloud dependency.

7. The system of embodiment 1, wherein the wearer can update the profile using
   a companion app, an NFC-capable phone, or a kiosk, and the update is written
   directly to the token's memory.

8. The system of embodiment 1, further comprising a read-authentication
   mechanism requiring the reading system to present a capability or
   credential before the token releases its full profile, preventing
   unauthorized passive reads.

9. The system of embodiment 1, further comprising a physical mute: a switch,
   sleeve, or Faraday enclosure that the wearer can engage to prevent any read.

10. The system of embodiment 1, wherein the profile schema is versioned, and a
    reader encountering an unrecognized schema version falls back to a safe
    default interaction mode rather than failing.

11. The system of embodiment 1, applied to: interactions with conversational AI
    assistants, service robots, smart home systems, public kiosks, telehealth
    interfaces, or any autonomous system that interacts with people.

### Negative limitations

- The profile MUST NOT contain diagnostic or medical information.
- The profile MUST NOT contain any instruction to discount, reduce, or
  differentially weight the wearer's input, utterances, or credibility.
- The token MUST NOT phone home or require network connectivity to function.
- The system MUST NOT infer disability status from the wearer's behavior; the
  profile is explicitly authored by the wearer, not inferred.

### Variant enumeration

- Token form: NFC sticker, RFID ring, wristband, lanyard badge, clothing tag,
  shoe clip, hat pin, bracelet charm.
- Profile schema: JSON-LD, CBOR, custom TLV, AccessForAll-derived.
- Reader types: smartphone NFC, dedicated scanner, embedded in robot/kiosk/
  smart speaker, embedded in hearing aid or cochlear implant processor.
- Authentication: none (open read), mutual NFC authentication, capability
  token, time-limited session key.
- Mute mechanisms: physical sleeve, Faraday pouch, software disable via
  companion app, remove and pocket.

---

# BATCH 3 — SEQUENCING-SENSITIVE PUBLICATIONS

These publications interact with Tier 1 filing decisions. Publishing the
capability-bounded enclave (PUB-15) hands the Stachura continuation family a
target. Publishing structural-only admission (PUB-14) before the degradation-
ladder filing decision (Tier 1 #3) removes sequencing flexibility.

**MATT GATE: Review Tier 1 filing decisions before releasing Batch 3. Batch 1
and Batch 2 can publish immediately. Batch 3 waits.**

---

## PUB-14: Structural-Only Automatic Admission with Semantic Escalation

**Field:** Access control; AI agent security; prompt injection defense.

**Abstract:** A gate design rule for AI agent systems: automatic admission
(permit) derives only from structural checks (signature validity, format
compliance, length bounds, allowlisted identity). Semantic evaluation (meaning,
intent, content analysis) may deny or escalate, but MUST NOT produce an admit
verdict. The asymmetry is deliberate: a wrong deny costs friction, a wrong
escalation costs a human glance, a wrong admit is unrecoverable. The machine is
permitted only the recoverable mistakes.

**SEQUENCING NOTE:** Publish AFTER the degradation-ladder filing decision
(Tier 1 #3). This and D2 (PUB-15) share a design vocabulary that could inform
continuation claims against the degradation ladder.

**Venue:** Zenodo, IP.com (high value -- this is the core gate design).

**Prior art cited:**
- DMARC (RFC 7489) with DKIM (RFC 6376) and SPF (RFC 7208). Implements the
  exact asymmetry: automatic delivery authorization from structural and
  cryptographic checks, semantic layers may demote, `p=quarantine` is the
  middle verb.
- arXiv:2506.08837 (ETH Zurich, Google, Microsoft, IBM, Jun 2025). Six design
  patterns for securing LLM agents against prompt injections. All route
  automatic path through structurally constrained output, reserve human
  confirmation for consequential actions.
- CaMeL (Google DeepMind, ETH Zurich), arXiv:2503.18813 (Mar 2025). Capability
  metadata on every value, privileged model never sees raw untrusted data,
  deterministic policy enforcement, fallback to user confirmation.
- US 2026/0067335 A1 (Tran, filed 2025-11-09). Separating trusted from
  untrusted content, semantic classification with automatic redaction, human-
  in-the-loop interlock gating execution.
- Positive vs. negative security model doctrine (1990s onward).
- Microsoft Agent Governance Toolkit `EscalationHandler` (2025).

**What survives narrowly:** An implementation where ALLOW is unreachable from
the semantic evaluator by construction -- a capability token mintable only by
the structural verifier, or a type system in which the tuple
(SEMANTIC, ALLOW) is unrepresentable.

### Claim-form embodiments

1. A method for controlling actions in an AI agent system, comprising: receiving
   a proposed action; evaluating the proposed action against one or more
   structural checks (format compliance, signature validity, identity
   membership, length bounds); evaluating the proposed action against one or
   more semantic checks (content analysis, intent classification, meaning
   evaluation); wherein the structural checks may produce any of {admit, deny,
   escalate}; wherein the semantic checks may produce only {deny, escalate} and
   MUST NOT produce admit; and applying the resulting disposition to the action.

2. The method of embodiment 1, wherein the semantic evaluator is structurally
   incapable of producing an admit verdict: the admit capability token is a type
   that the semantic evaluator's interface cannot construct or return.

3. The method of embodiment 1, wherein an admit verdict requires a capability
   token that is mintable only by the structural verification module, and the
   action execution module requires said token as input.

4. The method of embodiment 1, wherein escalate suspends the agent's execution,
   preserves the proposed action in a queue, and resumes only upon receiving a
   human decision.

5. The method of embodiment 1, wherein deny is immediate and does not require
   human involvement.

6. The method of embodiment 1, wherein the structural checks and semantic checks
   are evaluated by independent modules that do not share state, such that a
   semantic check cannot influence whether a structural check produces admit.

7. The method of embodiment 1, applied to: tool-use function calls by an LLM
   agent, API requests, file system operations, network requests, database
   queries, or any side-effectful action an autonomous system proposes.

8. The method of embodiment 1, wherein the structural checks include:
   allowlisted caller identity, schema validation of the proposed action's
   parameters, cryptographic signature verification, rate limit compliance,
   and parameter bounds checking.

9. The method of embodiment 1, wherein the semantic checks include: prompt
   injection detection, content policy evaluation, intent classification,
   anomaly detection, and goal-alignment assessment.

10. The method of embodiment 1, further comprising an audit log recording every
    proposed action, which checks were applied, and the resulting disposition,
    in an append-only store.

11. A system comprising one or more processors and memory storing instructions
    that, when executed, perform the method of any of embodiments 1 through 10.

### Negative limitations

- The semantic evaluator MUST NOT produce an admit verdict under any
  circumstance.
- The payload of a proposed action MUST NOT be able to instruct the gate to
  admit itself (self-referential admit is prohibited).
- An action that passes structural checks but is denied or escalated by
  semantic checks MUST NOT be admitted; the semantic veto is not overridable by
  structural compliance.

### Variant enumeration

- Structural checks: signature, schema, allowlist, rate limit, length, format,
  timestamp freshness, certificate chain, capability token.
- Semantic checks: classifier (ML or rule-based), embedding similarity,
  LLM-as-judge, regex on content, named-entity detection, sentiment analysis.
- Dispositions: admit, deny, escalate, deny-with-explanation, escalate-with-
  context, quarantine, delay.
- Agent types: LLM-based, rule-based, hybrid, multi-agent orchestrator.
- Implementation: in-process middleware, sidecar, API gateway, kernel module,
  browser extension.

---

## PUB-15: Capability-Bounded Always-On Listening Enclave

**Field:** Privacy-preserving computing; ambient AI; voice assistant
architecture.

**Abstract:** An always-on ambient listening system in which the first stage
(enclave) is structurally incapable of semantic reasoning. The enclave can
recognize a wake word and a fixed safe word from a vocabulary of exactly those
items. The safe word operates inside the enclave rather than being recognized
downstream, so it functions even when the upper processing stage is unreachable
or compromised. The gate to the upper stage springs closed on a timer by
default, can be closed early by the upper stage itself, and the timeout is
bounded by a user preference that operates as a ceiling the system cannot
exceed.

**SEQUENCING NOTE:** The Stachura enclave family (US 10,002,259 B1, priority
2017) is individually owned, continuing since 2017, and produced a grant as
recently as 2025-03-11. Publishing this hands the applicant a target for
continuation claims. Publish ONLY after confirming the Stachura family status
and assessing FTO risk.

**Venue:** Zenodo, IP.com.

**Prior art cited:**
- US 10,002,259 B1 (Stachura, priority 2017). Gate-keeping module preventing
  external transmission, routing always-on audio to processor with limited
  language processing ability. The guarantee derives from what stage one CAN DO,
  not policy.
- US 10,204,624 B1 (Lenovo, priority 2017). Timeout limitations configurable
  by users.
- Amazon US 11,232,788. Two-stage conditional gating.
- Sonos US 12,327,549. Restricted-vocabulary local engine in parallel with
  wake-word detection.
- Apple Siri architecture. Always-on processor with 23-state probability
  distribution (phonemes, silence, noise), cannot transcribe or reason.
- Duress-word art: US 11,508,233, US 7,856,558. Duress phrase handled by
  normally-capable recognizer (not bounded enclave).

**What survives narrowly (as one combination):**
1. Stage-one vocabulary is exactly {wake word, fixed safe word}.
2. Safe word lives inside the bounded enclave, not recognized downstream.
3. Spring-back-closed on timeout.
4. Early close by upper stage.
5. User preference operates as a ceiling the system cannot exceed.

### Claim-form embodiments

1. A listening system comprising: a first processing stage (enclave) that is
   always on and structurally limited to recognizing a vocabulary of at most
   a wake word and one or more fixed safe words; a second processing stage
   capable of semantic reasoning; a gate between the stages that defaults to
   closed; wherein detection of the wake word by the first stage opens the gate
   for a bounded duration; wherein the first stage processes the safe word
   entirely within its own bounded capability, without forwarding to the second
   stage.

2. The system of embodiment 1, wherein the gate automatically closes (springs
   closed) after a configurable timeout, without requiring action from either
   processing stage.

3. The system of embodiment 1, wherein the second stage may close the gate
   early, before the timeout expires.

4. The system of embodiment 1, wherein the timeout duration is bounded by a
   user-configured preference that operates as a ceiling: the system may use
   a shorter duration but MUST NOT exceed the user's configured maximum.

5. The system of embodiment 1, wherein the first stage is structurally incapable
   of transcription, semantic understanding, speaker identification, or any
   language processing beyond recognizing the fixed vocabulary, by virtue of
   its model architecture, vocabulary size, or computational capacity.

6. The system of embodiment 1, wherein the safe word triggers an immediate
   action (e.g., close the gate, mute, delete buffered audio, alert) that
   executes entirely within the first stage and does not depend on the second
   stage being operational.

7. The system of embodiment 1, wherein the first stage is implemented on a
   dedicated low-power processor, a hardware enclave (e.g., ARM TrustZone,
   Intel SGX), or a separate chip that cannot be reprogrammed by the second
   stage.

8. The system of embodiment 1, wherein audio processed by the first stage that
   does not match the wake word or safe word is immediately discarded and never
   stored, transmitted, or made available to the second stage.

9. The system of embodiment 1, wherein the fixed vocabulary of the first stage
   is set at manufacturing or provisioning time and cannot be expanded by
   software update, firmware update, or remote configuration.

10. The system of embodiment 1, applied to: smart speakers, smart displays,
    in-vehicle assistants, wearable AI devices, security cameras with voice,
    or any ambient listening device.

### Negative limitations

- The first stage MUST NOT be capable of semantic reasoning, transcription,
  or speaker identification.
- The timeout MUST NOT exceed the user's configured ceiling under any
  circumstance, including system override or remote update.
- The safe word MUST NOT be processed by or forwarded to the second stage.
- The first stage's vocabulary MUST NOT be expandable by software or remote
  update.

### Variant enumeration

- First-stage implementations: keyword-spotting ASIC, small CNN, lookup table,
  template matching, analog matched filter.
- Safe word actions: close gate, mute all, delete buffer, alert owner, lock
  device, trigger privacy indicator.
- Gate mechanisms: hardware switch, register bit, interrupt, capability token.
- Timeout values: 5s, 15s, 30s, 60s, user-configurable with system maximum.
- Deployment: smart speaker, phone, laptop, car, doorbell, baby monitor,
  industrial sensor.

---

## PUB-16: Type-Enforced Separation of Collapsible Facts from Attributed Judgments with Human-Gated Collapse

**Field:** Multi-agent knowledge management; data provenance; collaborative AI.

**Abstract:** A knowledge representation system in which every information record
is typed as either a fact (collapsible) or a judgment (attributed, non-
collapsible). Facts from multiple agents may be merged into a single shared
representation. Judgments retain the identity of the agent or person who
produced them and CANNOT be merged into an unattributed aggregate. The only way
to collapse two or more attributed judgments into a single representation is
through a human-closure event: a deliberate human decision that produces a
closure token required as input to the merge operation. Without the closure
token, the merge operation is undefined over judgment-typed records.

**Venue:** Zenodo, arXiv, IP.com (high value -- this is the narrowest and most
defensible claim in the multi-agent judgment family).

**Prior art cited:**
- SML / Memory Grain context format (2026-03-04). Type-tagged grains, attribute
  beliefs to subject, consensus grain only under corroboration threshold.
- HINDSIGHT agent memory, arXiv:2512.12818 (Dec 2025). Hard type field routing
  across world / experience / opinion / observation, kept structurally distinct.
  Single-agent, no closure event.
- Nanopublications (Groth, Mons et al., ~2010). Typed named RDF graphs
  separating assertion from provenance. Never collapse.
- Nonmonotonic Multi-Context Systems (Brewka and Eiter, AAAI 2007). Contexts
  stay separate, information moves only by bridge rules.
- ATMS (de Kleer 1986) and US 4,918,621. Propositions labelled with supporting
  assumption sets, reasoning over conflicting contexts.
- W3C PROV-DM/PROV-O; PROV-AGENT arXiv:2508.02866. Attribution model.

**What survives narrowly:** The human-closure-gated collapse operator. A merge
that is structurally impossible for judgment-typed records without a capability
token minted by a human decision event.

### Claim-form embodiments

1. A method for managing knowledge in a multi-agent system, comprising:
   receiving information records from a plurality of agents; classifying each
   record as one of at least two types: fact-type (collapsible) or judgment-type
   (attributed, non-collapsible); permitting merge operations on fact-type
   records to produce a single shared representation; prohibiting merge
   operations on judgment-type records unless a human-closure token is provided;
   wherein the human-closure token is a capability minted exclusively by a
   human decision event and cannot be generated by any agent.

2. The method of embodiment 1, wherein the prohibition on merging judgment-type
   records is enforced by the type system: the merge function's type signature
   accepts only fact-type records, or accepts judgment-type records only when
   accompanied by a human-closure token parameter.

3. The method of embodiment 1, wherein a judgment-type record carries: the
   content of the judgment, the identity of the authoring agent or person, a
   timestamp, and optionally a confidence level and a rationale.

4. The method of embodiment 1, wherein a human-closure event comprises: a human
   reviewing two or more attributed judgments, making a decision, and causing
   the system to mint a closure token that records the human's identity, the
   judgments considered, and the resulting merged representation.

5. The method of embodiment 1, wherein the storage layer rejects any write that
   would collapse two or more attributed judgments into one unattributed record
   without a valid human-closure token.

6. The method of embodiment 1, wherein fact-type classification requires
   independent verification: a record is classified as fact only when
   corroborated by at least N independent sources or when derived from a
   trusted reference source.

7. The method of embodiment 1, further comprising a deliberation mode in which
   judgment-type records from different agents are presented side by side to a
   human, who may then issue a closure event or leave the judgments
   unresolved.

8. The method of embodiment 1, wherein the human-closure token is cryptograph-
   ically signed by the human's credential, timestamped, and logged in an
   append-only audit trail.

9. The method of embodiment 1, applied to: multi-agent research synthesis,
   intelligence analysis, medical case review, legal case assessment, financial
   risk evaluation, or any domain where preserving dissent matters.

10. The method of embodiment 1, wherein the type classification is immutable
    once assigned: a judgment-type record cannot be reclassified as fact-type
    by any agent, only by a human decision event.

11. A system comprising one or more processors, a typed storage layer, and
    instructions that, when executed, perform the method of any of embodiments
    1 through 10.

### Negative limitations

- Judgment-type records MUST NOT be merged without a human-closure token.
- No agent MUST be able to mint a human-closure token.
- A merged representation MUST NOT lose the identity of the original judgments
  that were merged; the closure event record preserves them.
- The type of a record (fact vs. judgment) MUST NOT be changeable by an agent.

### Variant enumeration

- Type hierarchy: fact, judgment, observation, hypothesis, speculation, with
  different merge rules per type.
- Closure events: single human decision, committee vote, quorum threshold,
  time-delayed auto-close with human veto window.
- Storage: relational database with type column and foreign-key constraint,
  graph database with typed edges, document store with schema validation,
  append-only log with type tags.
- Token format: JWT, CBOR-signed, on-chain attestation, simple UUID with
  database-enforced invariant.
- Agent types: LLM, rule-based, human expert, sensor, external API.

### Machine-readable artifact

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Typed Knowledge Record",
  "type": "object",
  "required": ["id", "record_type", "content", "author", "created_at"],
  "properties": {
    "id": { "type": "string", "format": "uuid" },
    "record_type": { "enum": ["fact", "judgment"] },
    "content": { "type": "string" },
    "author": { "type": "string" },
    "created_at": { "type": "string", "format": "date-time" },
    "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
    "rationale": { "type": "string" },
    "closure_token": {
      "type": "object",
      "description": "Required to merge judgment-type records. Absent = merge prohibited.",
      "required": ["human_id", "decided_at", "judgments_considered"],
      "properties": {
        "human_id": { "type": "string" },
        "decided_at": { "type": "string", "format": "date-time" },
        "judgments_considered": {
          "type": "array",
          "items": { "type": "string", "format": "uuid" },
          "minItems": 2
        },
        "merged_into": { "type": "string", "format": "uuid" },
        "signature": { "type": "string" }
      }
    }
  }
}
```

---

# PUBLICATION MANIFEST

| ID | Title | Batch | Verdict | Venue | Sequencing |
|----|-------|-------|---------|-------|------------|
| PUB-01 | Custody-safe secret-value egress detection | 1 | ANTICIPATED | Zenodo + IP.com | Immediate |
| PUB-02 | Destination-aware egress policy matrix | 1 | ANTICIPATED | Zenodo + IP.com | Immediate |
| PUB-03 | Selectable haptic quantization ratio | 1 | ANTICIPATED | Zenodo | Immediate |
| PUB-04 | Multi-site body-distributed haptic channel | 1 | ANTICIPATED | Zenodo | Immediate |
| PUB-05 | Tripartite outcome typing | 1 | ANTICIPATED | Zenodo + arXiv | Immediate |
| PUB-06 | Single-payer AI model orchestrator | 1 | ANTICIPATED | Zenodo | Immediate |
| PUB-07 | Bidirectional adhesive bioelectronic interface | 1 | ANTICIPATED | Zenodo | Immediate |
| PUB-08 | Post-hoc path reconstruction for self-improvement | 1 | ANTICIPATED | arXiv + Zenodo | Immediate |
| PUB-09 | Sealed estimation with attributed bias | 2 | CROWDED | Zenodo + arXiv | Immediate |
| PUB-10 | Notification escalation ladder (ESCALATE) | 2 | CROWDED | IETF I-D + Zenodo | Immediate |
| PUB-11 | Scale-invariant composable visual grammar | 2 | CROWDED | Zenodo + IP.com | Immediate |
| PUB-12 | Actuator-wear-aware codebook optimization | 2 | CROWDED | Zenodo + arXiv | Immediate |
| PUB-13 | Agent-addressed passive accessibility credential | 2 | CROWDED | Zenodo + arXiv | Immediate (design fix applied) |
| PUB-14 | Structural-only admission / semantic escalation | 3 | CROWDED | Zenodo + IP.com | **After Tier 1 #3 decision** |
| PUB-15 | Capability-bounded listening enclave | 3 | CROWDED | Zenodo + IP.com | **After Stachura FTO review** |
| PUB-16 | Fact/judgment separation with human-gated collapse | 3 | CROWDED | Zenodo + arXiv + IP.com | **After Tier 1 review** |

## Total: 16 defensive publications

- **Batch 1 (immediate):** 8 publications, ANTICIPATED, free venues
- **Batch 2 (immediate):** 5 publications, CROWDED with narrow lanes, free venues
- **Batch 3 (gated):** 3 publications, sequencing-sensitive, await Tier 1 decisions

## Not included (different track)

The following are published as open standards, not defensive publications:
- Acequia Protocol (IETF Internet-Draft)
- UIDC / AUP (IETF Internet-Draft)
- HBI standards family: ESCALATE, WARRANT, FCS, SMS (IETF or Zenodo)
- Query Protocol (already published as prior-art shield, CC0)

These serve a different strategic purpose (adoption and certification-mark
revenue) and follow a different publication format (specification, not
disclosure).

---

*Specifications drafted 2026-09-11. Not published. Not legal advice.
All publication decisions are Matt Gallegos's gate alone.*
