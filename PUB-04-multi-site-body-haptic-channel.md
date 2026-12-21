# Multi-Site Body-Distributed Haptic Communication Channel

**Defensive Publication PUB-04**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Wearable communication devices; sensory substitution; accessibility |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

A communication system distributing haptic stimulation across multiple body
sites using heterogeneous actuators (vibrotactile, electrotactile,
mechanotactile). Each site is independently addressable for intensity and
frequency. A learnable symbol vocabulary maps to actuator patterns, enabling
text, navigation, and alert communication through the body without visual or
auditory display. The system is designed to operate with repurposed consumer
devices (retired phones, fitness bands) rather than purpose-built hardware.

---

## Prior Art Cited

1. **EP 3 063 502 A1** (priority 2013). Multiple stimulus modules at spatially
   separated positions, each controllable for intensity and frequency, operating
   in vibrotactile, electrotactile, and mechanotactile modes.

2. **TAPS** (Purdue). 39 phonemes and 500-word vocabulary on 4x6 tactor array.

3. **Neosensory** (~23 filings). Sensory substitution wearables.

4. **Bach-y-Rita** electrotactile sensory substitution (1969 onward).

5. **HyVE** hybrid vibro-electrotactile stimulation.

6. **Morse code as AAC access method** (ASHA professional guidance, decades).

7. **US 5,297,041.** Tactile communication in the accessibility lineage.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The system MUST NOT require a visual display for message reception.

- The system MUST NOT require purpose-built hardware; it MUST be operable with
  consumer devices already owned by the user.

---

## Variant Enumeration

**Body sites:** Wrist (left/right), upper arm, ankle, waist, shoulder, chest,
finger, behind ear, sole of foot.

**Actuator types:** Eccentric rotating mass, linear resonant actuator,
piezoelectric, electrotactile electrode, Peltier thermal, pneumatic bladder.

**Vocabularies:** Morse, Braille mapping, phoneme set, custom frequency-division,
spatial encoding (location = letter).

**Transport:** Bluetooth LE, Wi-Fi Direct, wired bus, near-field magnetic
induction.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
