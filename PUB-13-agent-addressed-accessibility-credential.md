# Agent-Addressed Passive Accessibility Credential

**Defensive Publication PUB-13**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Assistive technology; wearable computing; agent-addressable identity |
| **Venue** | Zenodo |
| **Prior art verdict** | CROWDED |

---

## Abstract

A batteryless passive token (NFC tag, RFID tag, or similar) worn on the person
that carries a structured, machine-readable accessibility profile addressed to
autonomous agents and AI systems. The profile contains attend-to-me directives
(how the system should listen to, communicate with, and interact with the
wearer) rather than diagnostic or medical information. The profile is authored
and controlled by the wearer. The token operates without a server round-trip;
the full profile is stored on the token itself.

---

## Design Note

This publication deliberately omits the confidence-discount element from earlier
designs. The prior art search identified a design defect: a machine-executable
instruction to systematically discount a disabled person's utterances would,
once emitted as a context-free directive, be honored by systems in hiring,
policing, banking, and medical triage that the wearer never contemplated. The
recommended fix, adopted here: separate "how to attend to me" from "how much
my input counts," and build only the former.

---

## Prior Art Cited

1. **GPII / Cloud4all** (EU FP7, 2011-2015). Preference sets from wearable
   key-token including NFC ring, with server-side preferences. Stated
   motivation: users do not need to negotiate, explain, or justify their needs.

2. **ISO/IEC 24751-2 / IMS AccessForAll PNP.** Control category carries voice
   recognition profile, debounce keys, dwell time. Directive grammar with
   priorities (required, preferred, optionally use, prohibited).

3. **US 2007/0120683.** Batteryless induction-powered transponder on a human,
   storing directive content in own memory, no database lookup.

4. **Honda US 7,269,480.** Mobile robot reading worn RFID tag to select
   per-person communication content.

5. **ABLD / AREL** (published 2026-04-02). Batteryless NFC tag on
   clothing/lanyard carrying structured ADA accommodation profile.

6. **US 2024/0236633 A1** (priority 2023). Personal ID wearable with care
   instructions for non-verbal individuals in AI-inflected system.

7. **Hidden Disabilities Sunflower scheme.** Documented counterfeiting and abuse.

**What survives narrowly (only as combination):**
1. Attend-versus-disregard arbitration in continuous multi-party listening,
   keyed to wearer-declared policy.
2. Resolution with no server round-trip, payload on the tag.
3. The addressee is an autonomous agent's input pipeline, not an assistive-
   technology configuration stack.

**NOTE: The confidence-weighting element is excluded by design per the design
note above.**

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The profile MUST NOT contain diagnostic or medical information.

- The profile MUST NOT contain any instruction to discount, reduce, or
  differentially weight the wearer's input, utterances, or credibility.

- The token MUST NOT phone home or require network connectivity to function.

- The system MUST NOT infer disability status from the wearer's behavior; the
  profile is explicitly authored by the wearer, not inferred.

---

## Variant Enumeration

**Token form:** NFC sticker, RFID ring, wristband, lanyard badge, clothing tag,
shoe clip, hat pin, bracelet charm.

**Profile schema:** JSON-LD, CBOR, custom TLV, AccessForAll-derived.

**Reader types:** Smartphone NFC, dedicated scanner, embedded in robot/kiosk/
smart speaker, embedded in hearing aid or cochlear implant processor.

**Authentication:** None (open read), mutual NFC authentication, capability
token, time-limited session key.

**Mute mechanisms:** Physical sleeve, Faraday pouch, software disable via
companion app, remove and pocket.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
