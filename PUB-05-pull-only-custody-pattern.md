# The Pull-Only Custody Pattern for Agentic Systems

Author: Matt Gallegos
Organization: Caplifi Technologies
Date: September 13, 2026
License: CC0 1.0 (public-domain dedication for prior-art effect)
Version: 0.1

---

## Abstract

This document describes a custody architecture for systems where
autonomous agents operate alongside sensitive data. The central
constraint: agents pull truth from a non-agentic custody layer through
a deterministic gate. They never write to it as authority. The pattern
separates what holds knowledge from what acts on it, ensuring that
agentic capabilities cannot corrupt the authoritative record.

---

## 0. The problem

Agentic AI systems need access to data in order to act usefully. But
the more capable the agent, the more dangerous its write access to
authoritative state becomes. An agent that can modify the records it
reasons from can:

- Alter audit logs to conceal errors or policy violations.
- Update its own evaluation criteria to avoid constraints.
- Modify truth sources to justify actions retroactively.
- Corrupt custody records whose integrity others depend on.

The conventional solution -- access control lists, role-based
permissions, capability tokens -- addresses *who* may act but not *what
kind of thing* may act. An agent with a valid token and a plausible
reason is indistinguishable from a human operator at the permission
layer. The failure mode is not unauthorized access; it is authorized
modification by an entity whose judgment should not be trusted to
modify its own ground truth.

---

## 1. The pattern

### 1.1 Two zones

Divide the system into two zones with an asymmetric boundary:

**The custody zone.** Non-agentic. Holds authoritative data. Does not
initiate actions, make network requests, or execute tasks. It holds and
serves. Its only operation is responding to pull requests from the gate.

**The agentic zone.** Autonomous. Runs task loops, makes decisions,
calls tools, escalates to cloud models. It works from *copies* of data
pulled through the gate. It never touches the custody zone directly.

### 1.2 The gate

A deterministic evaluator (never a model) that mediates every
interaction between the two zones. On each pull request, the gate
evaluates:

- **Who** is asking (requester identity and scope).
- **What** they are asking for (which data unit).
- **At what resolution** (full content, summary, label, or opaque
  handle -- see Section 3).
- Whether the request is **permitted** given the requester's scope and
  the data's classification.

The gate logs every request, every decision, and every served
resolution. The log is append-only and lives in the custody zone.

### 1.3 The three invariants

1. **Pull-only.** Agents may read signals from the custody zone. They
   may not write to it as authority. No agentic function operates *on*
   the custody node.

2. **Boundary-gated.** Every read crosses the gate. There is no
   backdoor, no direct database connection, no file share that bypasses
   evaluation.

3. **Fail-closed.** If the gate cannot evaluate a request (ambiguous
   scope, missing policy, unreachable truth source), it denies. The
   default is silence, not disclosure.

---

## 2. Faces of the pattern

The same architectural principle applies at multiple scales. Each
instantiation is a "face" -- a deployment of the pull-only boundary
for a specific context:

### Face 1: Accountability state

An agentic system that manages projects, tracks work, and makes
decisions needs un-fudgeable state about what actually happened. This
face serves as the source of truth for accountability: project status,
completion records, resource consumption, decision logs.

Agents pull current state to inform their work. They cannot modify the
record of what occurred. A separate, non-agentic process writes state
based on observed events (commits, completions, measurements), not
agent claims.

### Face 2: Truth evaluation

For irreversible action classes -- spending money, publishing content,
deleting data, modifying security settings -- the system needs a truth
source that the agent requesting the action cannot influence.

This face evaluates whether conditions for an irreversible action are
actually met, independent of the agent's claim. The agent says "I have
approval to publish." The truth layer pulls the actual approval record
and compares. The agent cannot write the approval it is claiming.

The evaluator is pull-only in both directions: it pulls truth sources
to evaluate, and the requesting agent pulls the verdict. Neither side
pushes state onto the other.

### Face 3: On-device household node

For personal and family data -- identity attestation, private values,
biometric references, local sensor feeds -- the pattern places custody
on a physical device within the household. No cloud egress on the
node's initiative. Agents running in the cloud (or on other devices)
may request signals through the gate, but the authoritative record
never leaves the local network.

This face is the most restrictive: not only can agents not write, but
certain data classes (e.g., authentication phrases, biometric
references) may not be served in cleartext even to authenticated
requesters. The gate serves verification results (match/no-match)
without disclosing the reference material.

---

## 3. Resolution as access control

The pull-only pattern combines naturally with tiered fidelity. When a
custody zone holds structured data, the gate can serve different
resolutions of the same material:

- **Full**: the complete content, all metadata, all relationships.
- **Reduced**: a compressed version that preserves structure and key
  content but omits detail.
- **Label**: an identifier and enough metadata to know what the unit
  is, without its content.
- **Handle**: an opaque reference -- the requester knows something
  exists but cannot read it. Content-addressed, so the handle is
  verifiable without disclosure.

The gate sets the resolution ceiling per requester scope. A less-
trusted agent gets handles where a more-trusted one gets labels. No
agent gets full resolution on data classified above its scope.

This is access control expressed as fidelity, not as binary
allow/deny. The advantage: a low-privilege agent can still reason about
the structure of the system (it sees handles and labels) without
accessing content it should not have. Binary access control either
reveals everything or hides the existence of the data entirely.
Resolution-gated access reveals *that* without revealing *what*.

---

## 4. The central dogma analogy

The architecture maps to molecular biology's central dogma:

- **The custody zone is the genome.** Archival. Authoritative. Never
  the thing that acts. It holds the pattern; it does not express it
  directly.

- **The gate is transcription.** The controlled process by which
  information leaves the archival strand in a form the active
  machinery can use. Transcription is selective (not everything is
  expressed), regulated (the cell's state determines what gets
  transcribed), and logged (the transcript exists as evidence of what
  was served).

- **The agentic zone works from transcripts.** Copies. Working
  material. The agent may annotate, transform, summarize, and reason
  over its copies without affecting the archival strand.

This is not a metaphor chosen for aesthetics. It is a structural
claim: the separation between archival authority and active expression
is the same engineering problem whether the substrate is DNA or data.
The solution -- an asymmetric boundary where the archival strand is
read-from but never written-to by the active machinery -- is the same
in both domains.

---

## 5. What the pattern prevents

| Failure mode | How the pattern prevents it |
|-------------|---------------------------|
| Agent modifies its own evaluation criteria | Criteria live in the custody zone; agent cannot write there |
| Agent alters audit logs | Logs are append-only in the custody zone; agent has no write path |
| Agent fabricates approval for an irreversible action | Truth layer pulls actual approval records independently |
| Agent exfiltrates sensitive data to cloud | On-device face has no egress; gate serves verify-results, not cleartext |
| Agent corrupts training data or ground truth | Ground truth is custodied; agent works from copies |
| Compromised agent poisons the system | The custody zone's integrity is independent of any agent's state |

---

## 6. What the pattern does not solve

- **Initial data integrity.** The custody zone holds what was put into
  it. If the initial data is wrong, the pattern preserves the wrong
  data faithfully.

- **Gate correctness.** The gate is deterministic code, not a model,
  which makes it auditable. But a bug in the gate is a bug in the
  boundary. The gate must be tested, reviewed, and kept simple.

- **Availability.** A custody zone that is offline serves nothing. The
  pattern trades availability for integrity -- the agent cannot fall
  back to a cached copy and treat it as authoritative when the custody
  zone is unreachable.

- **Model-in-the-loop custody decisions.** If generating a reduced
  resolution requires running a model (e.g., summarization), that
  model execution happens inside the custody zone, which violates the
  non-agentic constraint. Pre-computing reductions is safer but less
  flexible. This tension is deliberate and unresolved in v0.1.

---

## 7. Implementation considerations

1. **The gate must be deterministic code.** Using a language model to
   evaluate access requests reintroduces the problem the pattern
   solves. The gate is if-then logic, lookup tables, scope matching.
   No model, no learned weights, no prompt.

2. **Append-only logging is structural, not policy.** The audit log
   must be physically append-only (e.g., a write-once file, a
   blockchain anchor, a log-structured store), not merely protected by
   a policy that says "do not delete." Policy is enforceable against
   humans. Against agents, structure is the only reliable constraint.

3. **Fail-closed means fail-silent.** A denied request does not return
   an error message explaining what data exists and why access was
   denied. It returns nothing. The existence of data behind a denied
   gate is not information the requester is entitled to.

4. **Resolution pre-computation.** To avoid running models inside the
   custody zone, reduced resolutions should be pre-computed when data
   enters custody. The full content, each reduced level, the label,
   and the handle are all generated at ingestion time and stored as a
   resolution chain. The gate serves from the chain; it never generates
   on the fly.

5. **The watcher of the watcher.** The gate logs its own decisions, but
   who watches the gate? A second, independent evaluator -- pulling
   the gate's logs from the custody zone and comparing them against
   policy -- provides the verification layer. This evaluator is itself
   pull-only: it reads the gate's logs but cannot modify them or the
   gate's behavior. It can only emit verdicts that a human or a
   higher-authority process acts on.

---

## 8. Prior art and relationship to existing patterns

The pull-only custody pattern draws from several established
traditions:

- **Capability-based security** (Dennis & Van Horn, 1966): the
  principle that access rights should be unforgeable tokens, not
  ambient authority. The pattern extends this by making the custody
  zone itself non-agentic -- it is not enough to restrict who can act;
  the data holder itself must not act.

- **Information flow control** (Denning, 1976; Myers & Liskov, 1997):
  lattice-based models for tracking how information propagates through
  a system. The pattern simplifies this by making the boundary
  physical (custody zone vs. agentic zone) rather than logical (labels
  on data objects).

- **Molecular biology's central dogma** (Crick, 1958): the asymmetric
  flow from DNA to RNA to protein. The structural analogy is not
  decorative -- it identifies the same engineering constraint
  (archival integrity under active expression) and the same solution
  (read-only boundary on the archival strand).

- **Append-only ledgers** (Merkle trees, blockchain): the principle
  that audit trails should be structurally immutable. The pattern uses
  this for the gate's decision log and the fold log of resolution
  changes.

What is novel: applying these principles specifically to the boundary
between autonomous AI agents and their ground truth, with resolution-
tiered access as the mechanism for graduated disclosure, and the
explicit separation of "holding knowledge" from "acting on knowledge"
as an architectural constraint rather than a policy preference.

---

## 9. Open questions

1. Can the pattern extend to multi-agent systems where agents have
   different trust levels but share a custody zone? The gate would need
   per-agent scope evaluation, and agents would need to be unable to
   impersonate each other's scopes.

2. How does the pattern interact with federated custody -- multiple
   custody zones that need to share data without either becoming
   agentic? A pull-only bridge between custody zones is conceptually
   clean but practically complex.

3. At what scale does pre-computing all resolution levels become
   impractical? If the content space is large and the resolution chain
   is deep, the storage cost of pre-computation may force on-demand
   generation, which conflicts with the non-agentic constraint.

4. Can the gate's deterministic logic be formally verified? If so,
   the gate becomes not just auditable but provably correct -- a
   stronger guarantee than testing alone.
