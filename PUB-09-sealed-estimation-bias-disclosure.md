# Sealed Independent Estimation with Attributed Bias Disclosure

**Defensive Publication PUB-09**

| | |
|---|---|
| **Author** | Matt Gallegos |
| **Date** | 2026-09-11 |
| **License** | CC0 1.0 Universal (Public Domain Dedication) |
| **Field** | Collaborative forecasting; multi-agent judgment aggregation |
| **Venue** | Zenodo |
| **Prior art verdict** | CROWDED |

---

## Abstract

A method for group estimation in which each participant (human or agent) seals
their estimate before any other estimate is visible, all estimates are revealed
simultaneously, and each participant is required to declare their own known
biases at the moment of reveal. The system enforces a prohibition on accuracy
ranking across sessions to prevent anchoring effects in future estimates.

---

## Prior Art Cited

1. **Planning Poker** (Grenning 2002, Cohn 2005) plus commercial
   implementations. Private independent estimate, simultaneous reveal, to
   defeat anchoring.

2. **Delphi / Wideband Delphi / e-Delphi** (RAND 1950s onward). Independent
   estimates with controlled feedback and anonymity.

3. **Unanimous AI portfolio** (~40 patents) including US 11,941,239 B2.
   Machine-implemented collaborative forecasting, priority 2014.

4. **Commit-reveal patent family:** US 10,872,487; 11,069,171; 11,361,607;
   11,532,195; 11,580,808; 12,322,217. Cryptographic sealing mechanism.

5. **Structured Analytic Techniques** (CIA/ODNI Tradecraft Primer 2009).
   Mandatory surfacing of one's own assumptions at judgment time.

**What survives narrowly:** Mandatory *attributed* self-bias declaration
executed at the reveal boundary, combined with an enforced prohibition on
accuracy ranking across sessions. Delphi runs on anonymity, so attribution is
the opposite design. No reference found prohibits accuracy ranking as an
anchoring control.

---

## Claim-Form Embodiments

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

---

## Negative Limitations

- The system MUST NOT compute or display any per-estimator accuracy ranking
  across sessions.

- The system MUST NOT reveal any estimate before all estimates are sealed.

- Bias declarations MUST NOT be anonymous; each is attributed to its author.

---

## Variant Enumeration

**Sealing:** Cryptographic hash commitment, encrypted envelope, trusted third
party, time-locked submission.

**Bias categories:** Financial, expertise, emotional, anchoring, information
asymmetry, organizational pressure, cultural.

**Aggregation after reveal:** Simple average, median, weighted by self-reported
confidence, deliberated consensus, no aggregation (preserve individual
estimates).

**Participants:** All human, all AI agent, mixed, sequential (Delphi-like rounds
but with attribution and no ranking).

---

*This document is a defensive publication establishing prior art under
35 U.S.C. SS 102(a)(1). It is published under CC0 1.0 Universal (Public Domain
Dedication). The author explicitly dedicates this disclosure to the public
domain to prevent others from obtaining patent rights on the described methods.
The 12-month grace period under the America Invents Act preserves the author's
option to file a U.S. provisional patent application within 12 months of this
publication date.*
