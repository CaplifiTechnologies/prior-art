# Single-Payer Multi-Provider AI Model Orchestrator

**Defensive Publication PUB-06**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Cloud computing; AI inference routing; SaaS billing architecture |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

An orchestration system that is the customer of record with multiple AI model
providers, routes user requests to providers based on cost, capability, latency,
or policy, and bills the end user a single consolidated invoice. The orchestrator
holds the provider accounts (with optional bring-your-own-key for customers).
Routing may substitute providers transparently or by customer selection. The
system includes a local/self-hosted model as a floor provider for cost control
and sovereignty.

---

## Prior Art Cited

1. **OpenRouter** (operating publicly since early 2023). Customers buy credits,
   platform fee, model providers as intended third-party beneficiaries, routing
   by default prioritizing price, fallbacks on by default, BYOK as taxed
   exception, local LLM support.

2. **Infobip US 2025/0165752** (priority 2023-11-22). Determining provider
   among plurality of LLM providers matching capability, auto mode selecting
   without per-request approval on least cost or fallback basis, local LLM
   models named alongside cloud providers.

3. **Gravitant/IBM US 2014/0280966** (priority 2013). Broker with predefined
   accounts, consolidated monthly bill across cloud providers.

4. **Telecom least-cost routing US 6,167,124** (priority 1995). Carrier
   substitution as aggregator leverage, single customer bill.

5. **FrugalGPT** (arXiv:2305.05176, May 2023). Cost-driven substitution among
   commercial LLM APIs.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The orchestrator MUST NOT present itself as the creator or developer of the
  underlying models.

- The orchestrator MUST NOT route user data through a provider's free/research
  tier where that tier's terms permit the provider to use submitted data for
  model development, without the user's explicit consent.

---

## Variant Enumeration

**Routing strategies:** Least cost, lowest latency, round-robin, capability
match, geographic affinity, load balancing, A/B testing, user preference.

**Provider types:** Cloud API (OpenAI, Anthropic, Google, Mistral, Cohere),
cloud inference platform (AWS Bedrock, Azure AI, Groq, Together), self-hosted
open-weights model (Llama, Mistral, Qwen), local on-device model.

**Billing:** Per-token, per-request, subscription, prepaid credits, usage-capped.

**BYOK variants:** Per-provider keys, per-model keys, key rotation, key escrow.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
