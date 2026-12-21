# Actuator-Wear-Aware Input Codebook Optimization

**Defensive Publication PUB-12**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Assistive technology; input device design; information-theoretic optimization |
| **Venue** | Zenodo |
| **Prior art verdict** | CROWDED |

---

## Abstract

A method for optimizing the assignment of input symbols to physical actuator
sequences (button presses, switch activations) that incorporates actuator wear
as a cost term in the optimization. The codebook is derived from a generalized
Huffman coding where per-symbol cost includes not only expected activation count
(throughput) but also the remaining cycle life of each specific actuator, the
differential wear rate across heterogeneous switches, and optionally the user's
existing muscle memory for the current platform. The codebook may be re-derived
at runtime as actuator wear progresses.

**What survives narrowly:** Placing actuator wear INSIDE the codebook
optimization as a cost term, with per-switch remaining-cycle-life telemetry
re-deriving the codebook at runtime.

---

## Prior Art Cited

1. **arXiv:1606.02552** (Northeastern, 2016). Decision tree requiring fewest
   expected queries per decision sequence, posed as Huffman code with variable
   integer cost, solved with Golin's method. Expected queries = expected
   physical switch activations.

2. **H4-Writer** (UIST 2011). Huffman coding to assign minimized key sequences
   across four physical buttons, eyes-free, covering modes and commands.

3. **Golin, Kenyon, Young** (STOC 2002). General theory of optimal prefix-free
   codes with arbitrary unequal per-symbol costs.

4. **US 9,123,467.** Tracks switching cycles and rotates which switches carry
   which operations to balance wear.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The optimization MUST NOT treat all actuators as having equal cost; per-
  actuator differentiation is required.

- Codebook changes MUST NOT occur without notifying the user.

---

## Variant Enumeration

**Wear metrics:** Activation count, force degradation, contact resistance,
debounce time increase, audible click volume change.

**Optimization algorithms:** Generalized Huffman, dynamic programming, simulated
annealing, integer linear programming.

**Actuator types:** Mechanical switches, membrane buttons, capacitive touch,
force-sensitive resistors, sip-and-puff, eye-gaze dwell targets.

**Preservation strategies:** No change (rebuild from scratch), penalize high-
frequency symbol reassignment, lock top-N symbols, gradual migration.

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
