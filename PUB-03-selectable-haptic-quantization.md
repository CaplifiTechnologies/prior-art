# Selectable Haptic Quantization Ratio for Screen-Free Navigation

**Defensive Publication PUB-03**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Haptic feedback systems; accessibility; eyes-free interaction |
| **Venue** | Zenodo |
| **Prior art verdict** | ANTICIPATED |

---

## Abstract

A haptic feedback device providing a user-selectable quantization ratio between
input travel and feedback events. In a coarse mode, each feedback event (click,
tick, or vibration pulse) corresponds to a large content interval (e.g., 100
items). In a fine mode, each event corresponds to a single item. The user
switches modes explicitly or the system switches by context, enabling rapid
traversal of long content followed by precise landing, all without visual
display.

---

## Prior Art Cited

1. **Dell US 2021/0096663 A1** (filed 2019). Haptic device with positions
   creating feedback at first and second rotation increments, selected by a
   haptic feedback selector button. 24 teeth for fine, 12 for coarse.

2. **Logitech US 11,157,097 B1.** Modification of ratchet steps based on number
   of list elements, adjustable by user preference, application, or profile.

3. **Apple US 9,891,651.** Programmable detent frequency switching by application.

4. **NIO US 11,046,182.** Detent width inversely proportional to list length.

5. **Logitech SmartShift** (shipped 2015). Automatic ratio switching.

6. **Immersion Corporation foundational haptic patents** (1995-2003 priority).
   Expired.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The method MUST NOT require visual confirmation of position; feedback events
  alone convey distance traveled.

---

## Variant Enumeration

**Feedback type:** Mechanical click, vibration burst, electrotactile pulse,
temperature pulse, air-puff, bone-conduction tone.

**Ratio selection:** Explicit button, context-automatic, voice command, grip
pressure, tilt angle, proximity sensor, time-based (accelerate after sustained
input).

**Content types:** Phone contacts, playlist, text document, map coordinates,
radio frequencies, thermostat settings, cooking timer, medication schedule.

**Platforms:** Standalone device, phone peripheral, smartwatch app, game
controller accessory, assistive technology peripheral.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
