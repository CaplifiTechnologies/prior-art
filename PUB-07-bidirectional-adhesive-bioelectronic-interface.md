# Single-Site Bidirectional Adhesive Bioelectronic Interface

**Defensive Publication PUB-07**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Bioelectronics; wearable computing; human-computer interaction |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

A wearable electrode system wherein the same individually addressable electrode
both detects biometric electrical signals from the skin (sensing mode) and
applies electrical stimulation to the skin (output mode). The electrode
alternates between modes or employs time-division multiplexing to perform both
functions at a single body site, eliminating the need for separate sensing and
stimulation hardware. Applications include bidirectional communication,
prosthetic interoperability, and volitional biosignal input.

---

## Prior Art Cited

1. **Kinaptic US 11,229,787 B2** (priority 2016). Claim 1: same individually
   addressable electrode detects biometric signals and applies stimulation.

2. **US 10,698,492** (Daniels). Same conductive patches detect and apply
   electrical activity; gaming and remote control applications.

3. **Xu, Akhtar, Bretl and Rogers**, *Advanced Materials*, Oct 2015.
   Sensorimotor prosthetic control.

4. **US 2018/0093091.** Stimulation-artifact rejection for same-site operation.

5. **Pedro Lopes**, CHI/UIST body of work. EMS as interaction modality.

6. **US 5,974,262 and US 10,427,042.** Adjacent art on volitional heart-rate
   modulation as input.

---

## Regulatory Note

Any device applying electrical current to skin, even for non-medical purposes,
is FDA Class II (21 CFR 890.5850, product codes NGX and NYZ). A 510(k) is
required before commercial distribution. This disclosure does not constitute a
product and is published for prior-art purposes only.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The system MUST NOT exceed limited-output current thresholds as defined by
  applicable regulatory classification.

- The system MUST NOT be marketed for therapeutic, diagnostic, or medical
  purposes without separate regulatory clearance.

---

## Variant Enumeration

**Electrode materials:** Ag/AgCl, conductive hydrogel, conductive polymer,
gold-plated flex PCB, graphene ink, carbon nanotube film.

**Body sites:** Forearm, wrist, fingertip, upper arm, calf, chest, behind ear.

**Multiplexing:** Time-division, frequency-division, spatial (adjacent electrodes
alternate roles).

**Communication:** Bluetooth LE, NFC, wired to phone, local RF.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
