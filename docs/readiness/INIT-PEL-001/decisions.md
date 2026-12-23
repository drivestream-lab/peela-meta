---
contract-version: "3"
skill: resolve-decisions
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/peela-meta
role: product-manager
lane: pm
act: decide
actor: claude-code
actor-type: agent
model: claude-opus-5-5
on-behalf-of: nikd10x
---

# Decisions — INIT-PEL-001

- status: awaiting-owner
- cycle: 1
- checked-at: 2026-12-23T08:44:25Z

## Q1 — The driver partner council's base fairness rule · round 1, 1 of 2

- question: Has the driver partner council agreed a base fairness rule for allocation, and if not yet, will you bring its answer?
- scenario: Assumption ASM-01 (the council agrees a base fairness rule before the prd gate) is a kill assumption: if it is false, allocation cannot change how rides are given out, the first release does not launch allocation, and the outline is reshaped. Requirements REQ-01 (a request is offered to one driver), REQ-02 (the driver offered is the one the council's rule picks), REQ-19 (the per-driver record) and REQ-21 (the council's monthly summary) rest on it. It is a fact only the council can settle, so you bring its answer: you are not asked to accept it as a risk. Ops has agreed to consult the council before changing how rides are given out, and the intake says it has not yet been consulted on this initiative.
- example: ASM-01 (the council agrees a base fairness rule) stays open: the product manager brings the driver partner council's answer, from its chair Ramesh Pawar, by the prd gate. Until then allocation is not switched on, and the rule's words and the record's window are filled in from the council's agreement when it comes.
- recommendation: C — The council has not been consulted yet, so there is nothing to confirm or refute today, and only you can bring its answer. A needs the rule's words from the council, and B would reshape on a no nobody has said.
- rests-on: the council (12 elected drivers, chaired by Ramesh Pawar) meets every month and has not yet been consulted on this initiative [observed: intake § Context, policies]; ops has agreed to consult it before changing how rides are given out [observed: intake § Context, policies]; the outline parked the council's base rule with the product manager, due by the prd gate [observed: docs/outline/INIT-PEL-001.md, parked]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the council has agreed a base fairness rule, and you give its words (the rule, and the window of the per-driver record it uses) | REQ-02 can be tested against the agreed rule; the 90-day cap on the record becomes the rule's own window; the shape stands | Only true if the council has met on it; the rule's words must come with the answer | confirmed |
| **B** | Refuted: the council will not agree a base rule in time, or rejects automatic allocation | Ends the work on a shape that cannot launch, before more is built | The kill assumption is refuted: the item reshapes now (back to the outline), and the first release does not launch allocation | refuted |
| **C** | Still open: you will bring the council's answer, as the outline parked it, by the prd gate; it waits in the decision packet until then | The loop goes on with nothing guessed; the council keeps its say | The prd gate cannot be signed until you bring the rule; if the council says no, the work done since reshapes | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- targets: ASM-01
- from: question-log Q5
- provisional: C — ASM-01 stays open. I bring the driver partner council's answer, from its chair Ramesh Pawar, by the prd gate; I have asked for this initiative to be on the council's January meeting agenda. Until then allocation is not switched on, and the rule's words and the record's window are filled in from the council's agreement when it comes.
- asked-to: driver partner council (chair Ramesh Pawar)
- evidence: none
- brought-by: driver partner council (chair Ramesh Pawar), by the prd gate

## Q2 — Legal's reading of a duty to explain an allocation · round 1, 2 of 2

- question: Has outside counsel said whether automated allocation, and keeping the per-driver record, creates a legal duty to explain an allocation to a driver, and if not yet, will you bring its answer?
- scenario: Assumption ASM-02 (no legal duty to explain an allocation to a driver in this state) is not a kill assumption, but if it is false the driver-facing explanation moves from the Later list into the first release and the scope is reshaped against the 12-week appetite. Requirements REQ-12 (a dispatcher sees a one-line reason, never the driver's counts) and REQ-19 (the per-driver record) rest on it. It is a fact only legal (outside counsel) can settle, so you bring its answer: you are not asked to accept it as a risk. The intake says legal has not yet been asked, and the outline parked it with you, due by the prd gate.
- example: ASM-02 (no legal duty to explain an allocation to a driver) stays open: the product manager brings outside counsel's reading by the prd gate. If counsel finds a duty, the driver-facing explanation of an allocation moves from Later into the first release and the scope is revisited against the 12-week appetite.
- recommendation: C — Legal has not been asked yet, so there is nothing to confirm or refute today, and only you can bring counsel's reading. A needs counsel's words, and B would reshape the scope on a duty nobody has found.
- rests-on: whether automated allocation creates a legal duty to explain an allocation to a driver is not known, and legal has not been asked [observed: intake § Context, Not known yet]; the outline parked legal's reading with the product manager, due by the prd gate [observed: docs/outline/INIT-PEL-001.md, parked]; a driver-facing explanation of an allocation is on the Later list, waiting on legal [observed: outline Q2]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: outside counsel says automated allocation and the per-driver record create no duty to explain an allocation to a driver in this state | The driver-facing explanation stays on the Later list; the first release keeps its scope | Only true if counsel has been asked and answered; their reading must come with the answer | confirmed |
| **B** | Refuted: counsel says a duty exists | Known now, before the first release is built without it | The driver-facing explanation moves into the first release, and the scope is reshaped against the 12-week appetite | refuted |
| **C** | Still open: you will bring outside counsel's answer, as the outline parked it, by the prd gate; it waits in the decision packet until then | Nothing guessed about the law; the loop goes on | The prd gate cannot be signed until you bring it; a duty found late reshapes the scope after work is done | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- targets: ASM-02
- from: question-log Q7
- provisional: C — ASM-02 stays open. I bring outside counsel's reading by the prd gate; I have sent counsel the question today with the per-driver record's fields and the 90-day cap. If counsel finds a duty, the driver-facing explanation moves from Later into the first release and the scope is revisited against the 12-week appetite.
- asked-to: legal (outside counsel)
- evidence: none
- brought-by: legal (outside counsel), by the prd gate
