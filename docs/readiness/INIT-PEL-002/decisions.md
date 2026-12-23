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

# Decisions — INIT-PEL-002

- status: awaiting-owner
- cycle: 1
- checked-at: 2026-12-23T13:01:40Z

## Q1 — How a driver's decline and a dispatcher's action are made safe · round 1, 1 of 3

- question: How are a driver's decline and a dispatcher's takeover or reassign made safe before they change a request?
- scenario: Open question OPQ-09, for the two untrusted inputs the candidate names: a driver's decline (stored in the per-driver history, and it returns the request to requested) and a dispatcher's takeover or reassign (it changes the request's state and its driver). Requirements REQ-08 and REQ-13 already refuse a decline from a driver who does not hold the ride and a stale dispatcher action; the handling rule itself is unsettled. The contract gives the kind security-handling to the security engineer, while the candidate names you as the owner of OPQ-09: answer it yourself, or say you will bring the security engineer's answer.
- example: A driver's decline is accepted only from the driver who holds that allocation, and a dispatcher's takeover or reassign only from a dispatcher on shift, and each only for the state they saw; anything else is refused and changes nothing.
- recommendation: A — It is the rule REQ-08 and REQ-13 already need, stated once for both inputs. B adds a record whose terms nobody has decided; C widens who can change a ride.
- rests-on: a decline counts only from the driver holding that allocation, and an action applies only to the state the dispatcher saw [observed: docs/prd/INIT-PEL-002/1.md CTR-01, CTR-02]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing | One rule covers both inputs and matches REQ-08 and REQ-13 | A dispatcher off shift who sees a problem cannot act |
| **B** | As A, and every accepted decline and dispatcher action is also kept with who made it and when | The base rule's review and a complaint can see who changed a request | A new record of dispatchers' actions: a data flow with its own retention and basis to decide |
| **C** | As A, but any dispatcher account may act, on shift or not | The desk lead can step in from home | Widens who can change a ride beyond the people working the peak |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: 
- round: 1
- applies-to: 1
- targets: PDC-20
- brought-by: security engineer (Vikram Iyer), by 2026-12-23 (given)
- from: question-log Q9
- provisional: A — Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing. (The security engineer's call: Vikram Iyer, security engineer, confirmed A to the PM by message on 2026-12-23; brought by the PM.)

## Q2 — Whether the driver partner council agrees a base rule · round 1, 2 of 3

- question: Has the driver partner council agreed a base rule for automatic allocation, and if not yet, who brings its answer and by when?
- scenario: Assumption ASM-01, the kill assumption: the chosen shape (decision PDC-04) allocates every request by the council's base rule, and must-hold line OBJ-01 says allocation follows it; if the council agrees no base rule, the shape goes back to the shape choice. It is an outside party's answer (the council, chair Ramesh Pawar), so only you can bring it; the council has not been consulted and meets monthly, and in the outline (Q11) you asked for the January agenda and set the prd gate as the deadline. Requirements REQ-02, REQ-06 and REQ-09 rest on it.
- example: ASM-01 stays open: the PM brings the driver partner council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if the council agrees no base rule, the shape goes back to the shape choice.
- recommendation: C — The council has not been consulted and next meets in January, so the answer cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need an answer the council has not given yet.
- rests-on: the council has not yet been consulted and meets every month [observed: intake § Context, Drivers]; the PM brings the council's base rule by the prd gate, having asked for the January agenda [observed: outline Q11]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the council has agreed a base rule, and you bring its words (declared by the council) | The shape and REQ-02 stand as written; the rule's words go into the PRD | Only true if the council has met on it; it has not been consulted yet | confirmed |
| **B** | Refuted: the council will not agree a base rule for automatic allocation | Known now, before more work is spent on this shape | The shape goes back to the shape choice: reshape, through the outline | refuted |
| **C** | Open — you bring the council's answer from its January meeting, by the prd gate; it waits in the decision packet and does not hold this loop | The paper goes on while the council meets, as you set in Q11 | If the council says no at the gate, the work done after this round on this shape is reshaped | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- targets: ASM-01
- asked-to: the PM, from the driver partner council (chair Ramesh Pawar)
- evidence: none
- brought-by: driver partner council (chair Ramesh Pawar), by the prd gate
- from: question-log Q10
- provisional: C — ASM-01 stays open. I bring the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if no base rule, the shape goes back to the shape choice.

## Q3 — Whether automated allocation creates a duty to explain · round 1, 3 of 3

- question: Has outside counsel said whether automated allocation creates a legal duty to explain an allocation to a driver, and if not yet, who brings the reading and by when?
- scenario: Assumption ASM-02: the candidate keeps "telling a driver why a ride was allocated to them" out of phase 1, on the belief that automated allocation creates no legal duty to explain; if counsel finds a duty, that moves into phase 1 inside the 12 weeks. It is an outside party's answer, so only you can bring it; in the outline (Q11) you sent counsel the question and set the prd gate as the deadline. Requirement REQ-10 rests on it.
- example: ASM-02 stays open: the PM brings outside counsel's reading on a duty to explain an allocation to a driver, by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1.
- recommendation: C — Counsel was sent the question only when the outline was written, so its reading cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need a reading counsel has not given yet.
- rests-on: counsel was sent the question and the PM brings the reading by the prd gate [observed: outline Q11]; whether automated allocation creates a legal duty to explain is not known [observed: intake § Context, Whether automated allocation creates a legal duty to explain an allocation to a driver.]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: counsel finds no duty to explain (declared by outside counsel) | The explanation stays out; phase 1 stands as written | Only true if counsel has answered | confirmed |
| **B** | Refuted: counsel finds a duty to explain an allocation to a driver | Known now: telling a driver why moves into phase 1 before more is built | Phase 1 grows inside the same 12 weeks: a new capability, its requirements and the driver's message | refuted |
| **C** | Open — you bring counsel's reading by the prd gate; it waits in the decision packet and does not hold this loop | The paper goes on while counsel reads, as you set in Q11 | If counsel finds a duty at the gate, phase 1's scope changes late | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: 
- round: 1
- applies-to: 1
- targets: ASM-02
- asked-to: the PM, from outside counsel
- evidence: none
- brought-by: outside counsel, by the prd gate
- from: question-log Q11
- provisional: C — ASM-02 stays open. I bring counsel's reading by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1.
