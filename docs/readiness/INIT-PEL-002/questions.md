---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/peela-meta
role: product-manager
lane: pm
act: judge
actor: claude-code
actor-type: agent
model: claude-opus-5-5
on-behalf-of: nikd10x
---

# Questions — INIT-PEL-002

## Q1 — A rider who cancels while a driver is still being found · round 1, 1 of 14

- question: When a rider cancels a request that is still in state STA-01 (requested), before any driver holds it, does phase 1 stop allocating it (bring-in), wait for phase 2 (later), or leave it out of this item (cut)?
- scenario: Discovered surface, open question OPQ-08. Under shape decision PDC-04 the system allocates every request by the council's base rule within seconds, so a rider who cancels while still requested can have a driver allocated to a ride nobody wants. The outline's Q9 put the lifecycle stage retire (a cancellation before pickup) out of phase 1, handled by a dispatcher by hand until phase 2; requirement REQ-14 and message MSG-09 flag only an *allocated* ride the rider cancels. State STA-01's movers, carried from the outline's Q8, do not include a rider's cancel. Only you decide cut, later or bring-in.
- example: Later: stopping allocation of a request the rider cancelled while it is still requested — in phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher (MSG-09), who frees them by hand.
- recommendation: B — The job is the rider getting a driver, and a rider who cancelled no longer needs one, so the job does not fail without it; B keeps the phasing you set in the outline and gives the case a by-hand path. A needs the outline amended before the candidate can carry it, and C leaves drivers stranded.
- rests-on: retire (a cancellation before pickup) is out of phase 1 and handled by a dispatcher by hand until phase 2 [observed: outline Q9]; the job is a rider getting a driver within seconds without the desk growing [observed: outline Q3]; dispatchers are flagged an allocated ride cancelled before pickup [observed: docs/prd/INIT-PEL-002/1.md REQ-14]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring-in: in phase 1 the system stops allocating a request the rider cancelled while it is still requested; no driver is told of it | No driver is sent to a cancelled ride; nothing reaches the desk | Changes what the outline decided (retire out of phase 1, Q9; the movers of requested, Q8): the outline is amended first (reshape), and phase 1 grows inside the 12 weeks |
| **B** | Later: it joins the Later list with re-allocation; in phase 1 a request cancelled while still requested is handled like any cancellation before pickup — if a driver gets it, the ride is flagged to a dispatcher (REQ-14, MSG-09), who frees the driver by hand | Keeps the outline's phasing (Q2, Q9) as decided; no reshape | A driver can be told of a ride the rider already cancelled until a dispatcher frees them; those flags add to the desk's peak volume |
| **C** | Cut: not this item; nothing in phase 1 handles it | Smallest phase 1 | A driver allocated to a cancelled ride is never freed by anyone, which works against the drivers' guardrail and the base rule's idle-time record |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: B — Later: stopping allocation of a request the rider cancelled while it is still requested joins the Later list with re-allocation. In phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher (MSG-09), who frees them by hand. The job doesn't fail without it, and I keep the outline's phasing (no reshape).
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-08

## Q2 — When no driver can be found for a request · round 1, 2 of 14

- question: When the council's base rule finds no driver for a request, how long does the system keep trying, and what happens then?
- scenario: Open question OPQ-01. Requirements REQ-03 and REQ-04 keep a request in state STA-01 (requested) and try again, but the candidate leaves the bound and what follows it unsettled, so the rider's wait has no end and journey JRN-01 step 5 cannot say what the rider sees. Your kill line is a peak median above 90 s (outline Q10), and dispatchers already step in from the ops console (scope item SCP-03).
- example: When the base rule finds no driver, the system keeps trying for 90 s; then the request is flagged to the desk for a dispatcher to take over, and the rider keeps seeing that a driver is being found.
- recommendation: A — It gives the wait a duration that matches your 90 s kill line and keeps the rider in the queue with a person as the fallback, which SCP-03 already provides. B turns riders away that the desk could serve; C has no bound at all.
- rests-on: the kill line is a peak median time to assignment above 90 s [observed: outline Q10]; dispatchers watch allocations and take over from the ops console [observed: outline Q4]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The system keeps trying by the base rule for 90 s; then the request is flagged to the desk for a dispatcher to take over, and the rider keeps seeing that a driver is being found | No rider is dropped; the bound matches the kill line; a dispatcher can still find a driver by hand | Each flagged request adds to the desk's peak volume |
| **B** | The system keeps trying for 90 s; then the request ends and the rider is told no driver is free and to request again | Nothing reaches the desk; the rider knows where they stand at once | A rider who could have been served by hand is turned away, which counts against the share cancelled before assignment |
| **C** | The system keeps trying until the rider cancels; no bound and no desk flag | Simplest; a driver nearby may come online | The wait has no bound (fails the waiting rule), and riders who wait longest are the ones who cancel today |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — The system keeps trying for 90 s, then flags the request to the desk; the rider keeps seeing that a driver is being found.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-01

## Q3 — How long an allocated driver has to answer · round 1, 3 of 14

- question: How long does an allocated driver have to take or decline a ride, and what does silence mean?
- scenario: Open question OPQ-02. Requirement REQ-07 moves a ride away from a driver who neither takes nor declines it (or cannot be reached), but the window and the meaning of silence are unsettled. Your outline answer Q5 keeps declines only for the base rule's review, never as an informal penalty, and your success line is a peak median time to assignment under 30 s (Q10).
- example: An allocated driver has 15 s to take or decline the ride; silence returns the request to requested, the next driver is allocated by the base rule, and silence is not kept as a decline.
- recommendation: A — 15 s keeps a silent driver well inside the 30 s median target, and not recording silence keeps a lost signal from becoming the penalty you ruled out. B records what may be no choice at all; C spends the whole target on one driver.
- rests-on: the success line is a peak median time to assignment under 30 s [observed: outline Q10]; a decline must not turn into an informal penalty [observed: outline Q5]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 15 s; silence returns the request to domain state STA-01 (requested) and is not kept as a decline | A rider loses at most 15 s to a silent driver; a lost signal never counts against a driver | A driver who ignores rides is not seen in the history |
| **B** | 15 s; silence returns the request to requested and is kept as a decline in the per-driver history | The base rule's review sees drivers who ignore rides | A driver out of signal is recorded as declining, the informal penalty your Q5 answer rules out |
| **C** | 30 s; silence returns the request to requested and is not kept as a decline | More time for a driver to see the ride | One silent driver alone uses up the whole 30 s median target |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — 15 s; silence returns the request to requested and is not kept as a decline.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-02

## Q4 — How requests are assigned when automatic allocation cannot run · round 1, 4 of 14

- question: When automatic allocation cannot run (it is down, or cannot read drivers' availability), how are new requests assigned?
- scenario: Open question OPQ-03. Requirement REQ-05 says new requests are assigned "as OPQ-03 settles" and message MSG-11 tells dispatchers allocation is paused; the nfr Rollback line already says turning allocation off returns new requests to hand assignment. At peak the desk tops out near 630 assignments an hour against about 680 requests, so hand assignment is slower but works.
- example: When automatic allocation cannot run, dispatchers assign new requests by hand in the ops console, as today, until it runs again; requests already allocated stay with their driver.
- recommendation: A — The desk already assigns every ride by hand, so it is a fallback that works on day one and matches the rollback line. B leaves riders with an unbounded wait; C adds a second rule exactly when things are failing.
- rests-on: the desk tops out near 630 assignments an hour against about 680 peak requests [observed: intake § Context, One dispatcher sustains about 70 assignments an hour, so the desk tops out near 630 an hour at peak against 680 requests.]; turning allocation off returns new requests to hand assignment [observed: docs/prd/INIT-PEL-002/1.md nfr Rollback]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Dispatchers assign new requests by hand in the ops console, as today, until allocation runs again; requests already allocated stay with their driver | Riders still get drivers; it is the desk's current work, so nothing new is learned under pressure | At peak the queue grows as it does today while allocation is down |
| **B** | New requests wait in requested until allocation runs again; the rider keeps seeing that a driver is being found | No desk load; one path for every request | A long outage leaves every rider waiting with no bound, against the waiting rule |
| **C** | Dispatchers assign by hand only the requests older than the no-driver bound (Q2's answer); the rest wait for allocation | The desk handles only the oldest | Two rules at once while the system is down, and a short outage still waits |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — Dispatchers assign by hand, as today, until allocation runs again; requests already allocated stay with their driver.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-03

## Q5 — What the rider is told while a driver is found, and when none is free · round 1, 5 of 14

- question: What does the rider see while a driver is being found, and when no driver can be allocated?
- scenario: Open question OPQ-04, for messages MSG-01 (a driver is being found) and MSG-03 (no driver can be allocated). Message MSG-03 shows under requirement REQ-04 when the base rule finds no online driver and keeps trying; what follows the bound is your answer to Q2. Today 19% of peak requests are cancelled before any driver is assigned. The words are a two-way door; what each message says it means is the decision.
- example: MSG-01: the rider app's waiting view, as today. MSG-03, when no driver can be allocated: "No driver is free near you right now. We're still looking — you can keep waiting or cancel."
- recommendation: A — It says what happened and gives both next steps without promising a time the desk may need to exceed. B binds the words to a bound you may tune; C leaves the rider who waits longest with nothing said.
- rests-on: 19% of peak requests are cancelled before any driver is assigned [observed: intake § Context, Requests the rider cancels before any driver is assigned]; MSG-03 shows when the base rule finds no online driver and keeps trying [observed: docs/prd/INIT-PEL-002/1.md REQ-04]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | MSG-01: the rider app's waiting view as today; MSG-03: "No driver is free near you right now. We're still looking — you can keep waiting or cancel." | Tells the rider what happened and both next steps; the app's waiting view does not change | The rider keeps waiting with no time given |
| **B** | As A, and MSG-03 also says how long the search goes on: "No driver is free near you right now. We'll keep looking for up to 90 seconds — you can keep waiting or cancel." | The rider knows the wait is bounded | Ties the words to the bound; a bound changed later changes the copy too |
| **C** | MSG-01 as today; no MSG-03 — the rider sees the waiting view until a driver is allocated | No new copy | A rider with nobody nearby is told nothing, the wait-with-nothing-said that fails the message rule |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — MSG-01: the rider app's waiting view as today; MSG-03: "No driver is free near you right now. We're still looking — you can keep waiting or cancel."
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-04

## Q6 — What the driver is told of an allocation, and when it is no longer theirs · round 1, 6 of 14

- question: What does the driver see when a ride is allocated to them, and when it is no longer theirs?
- scenario: Open question OPQ-05, for messages MSG-04 (a ride is allocated to the driver) and MSG-05 (the ride is no longer theirs: they declined, did not answer in time, a dispatcher took it over, or their late decline came after a reassign). Your outline answer Q8 lets a driver decline without penalty in the first release; telling a driver why a ride was allocated to them is out unless counsel finds a duty (Q2).
- example: MSG-04: the pickup and the words "You can decline this ride without penalty". MSG-05: "This ride has gone to another driver. You're still in the queue."
- recommendation: A — It states the no-penalty rule where the driver decides and tells them they keep their place, which is what they need next. B names dispatchers on the screen drivers already distrust; C hides the rule you chose in Q8.
- rests-on: a driver may decline without penalty in the first release [observed: outline Q8]; 44% of drivers say assignments are unfair or depend on the dispatcher [observed: intake § Context, Drivers]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | MSG-04: the pickup and "You can decline this ride without penalty"; MSG-05: "This ride has gone to another driver. You're still in the queue." | Says the no-penalty rule at the moment it matters, and that the driver keeps their place | MSG-05 reads the same whether the driver declined or a dispatcher took the ride |
| **B** | As A, but MSG-05 names why: "You declined this ride", "The time to answer ran out" or "A dispatcher has reassigned this ride", each with "You're still in the queue." | The driver knows what happened each time | Three texts; "a dispatcher has reassigned" may read as a dispatcher's pick, the complaint 44% of drivers make |
| **C** | MSG-04: the pickup only, no line about declining; MSG-05 as A | Shortest allocation screen | Drivers are not told the no-penalty rule, so declines may feel risky and the council's terms are not visible |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — MSG-04: the pickup and "You can decline this ride without penalty"; MSG-05: "This ride has gone to another driver. You're still in the queue."
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-05

## Q7 — What dispatchers are told when an action is refused or a ride needs them · round 1, 7 of 14

- question: What do dispatchers see when a reassign is refused, an action is stale, a ride needs a dispatcher, allocation is paused, or the driver history is refused?
- scenario: Open question OPQ-06, for messages MSG-07 (a reassign to an offline or busy driver is refused, requirement REQ-12), MSG-08 (another dispatcher acted first, requirement REQ-13), MSG-09 (an allocated ride needs a dispatcher, requirement REQ-14), MSG-10 (the per-driver history is refused, requirement REQ-16) and MSG-11 (automatic allocation is paused, requirement REQ-05). Each must say what happened and what the dispatcher can do next; MSG-08 and MSG-10 name no next step yet.
- example: MSG-07 names the driver and why they cannot take the ride, and says to pick another. MSG-08 says who holds the request now, and to leave it or ask them. MSG-09 says why the ride needs a dispatcher (driver offline, or cancelled before pickup) and to take it over. MSG-10 says the history is open only to the head of operations and the desk lead, and to ask them. MSG-11 says allocation is paused and to assign by hand.
- recommendation: A — Every message names what happened and the next step, which is what dispatchers need to act inside a peak. B leaves two refusals with no next step; C adds a notice the fallback in Q4 does not need to work.
- rests-on: dispatchers take over or reassign from the ops console [observed: outline Q4]; the per-driver history is readable only by the head of operations and the dispatch desk lead [observed: outline Q5]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand | Every refusal and flag gives the dispatcher their next move | Five wording rules for spec to turn into words |
| **B** | As A for MSG-07, MSG-09 and MSG-11; MSG-08 and MSG-10 say only what happened (who holds it; who may read it) | Shorter texts | A refusal with no next step fails the message rule; a dispatcher refused the history may keep trying |
| **C** | As A, and MSG-11 also tells dispatchers when allocation is running again | The desk knows when to stop assigning by hand | Adds a sixth message, a "resumed" notice, to the console |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-06

## Q8 — How long the two records are kept, on what basis, and whether takeovers are recorded · round 1, 8 of 14

- question: How long are the per-driver allocation history and the per-request timing record kept, on what basis, and does the timing record also hold takeovers so the kill can be counted?
- scenario: Open question OPQ-07, for the two data flows your outline answer Q5 decided (decision PDC-05): the per-driver allocation history (rides allocated, idle time between rides, rides declined), read only by the head of operations and the dispatch desk lead; and the per-request timing record, read by ops in the peak report. The candidate disagrees with itself on takeovers: contract CTR-03 and the nfr Observability line record "taken over", while requirement REQ-15 and the manifest's data flow wait on this question. Your kill line counts dispatchers taking over more than 20% of peak allocations (outline Q10), so without takeovers in the record the kill cannot be counted. You may accept the terms for one record and not the other.
- example: The per-driver allocation history is kept 12 months, basis operating the driver partnership, readable only by the head of operations and the dispatch desk lead, for the base rule's review and drivers' complaints. The per-request timing record holds requested, allocated, taken over and cancelled before allocation, with times; it is kept 24 months, basis not-personal, and ops' peak report counts success and the kill from it.
- recommendation: A — It settles both records now, puts takeovers where the kill is counted, and keeps the history long enough to answer a complaint or review a season. B is too short for a review; C holds the paper on a second outside answer for terms you can set yourself.
- rests-on: the history is readable only by the head of operations and the dispatch desk lead, and the timing record is visible to ops in the peak report [observed: outline Q5]; the kill counts dispatchers taking over more than 20% of peak allocations [observed: outline Q10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both: history kept 12 months, basis operating the driver partnership, for the base rule's review and drivers' complaints; timing record kept 24 months, basis not-personal (no rider or driver named), and it holds takeovers | Both records settled; the kill and success are both counted; a year of history covers a complaint about any season | Ops holds a year of each driver's declines and idle time |
| **B** | Timing record as A (24 months, not-personal, with takeovers); history kept 3 months, basis operating the driver partnership | Holds the least about each driver; the kill is still counted | A complaint or a base-rule review older than 3 months has no record to check |
| **C** | Timing record as A; the history's retention and basis wait for the council's base rule, which you bring with assumption ASM-01 | The council sees the rules for the record that is about drivers before it is fixed | The history's terms stay open until the council answers, so the paper cannot hand over before then |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — History kept 12 months, basis operating the driver partnership. Timing record kept 24 months, not-personal, and it holds takeovers.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-07

## Q9 — How a driver's decline and a dispatcher's action are made safe · round 1, 9 of 14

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
- answer: A — Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing. (The security engineer's call: Vikram Iyer, security engineer, confirmed A to the PM by message on 2026-12-23; brought by the PM.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-09
- brought-by: security engineer (Vikram Iyer), by 2026-12-23 (given)

## Q10 — Whether the driver partner council agrees a base rule · round 1, 10 of 14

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
- answer: C — ASM-01 stays open. I bring the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if no base rule, the shape goes back to the shape choice.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01
- asked-to: the PM, from the driver partner council (chair Ramesh Pawar)
- evidence: none
- brought-by: driver partner council (chair Ramesh Pawar), by the prd gate

## Q11 — Whether automated allocation creates a duty to explain · round 1, 11 of 14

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
- answer: C — ASM-02 stays open. I bring counsel's reading by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02
- asked-to: the PM, from outside counsel
- evidence: none
- brought-by: outside counsel, by the prd gate

## Q12 — Whether drivers' availability and location are known when a request arrives · round 1, 12 of 14

- question: Are drivers' availability and last known location known to the system when a request arrives, so the base rule can pick a driver?
- scenario: Assumption ASM-03, a code fact: requirements REQ-01, REQ-02 and REQ-05 rest on it, and if it is false allocation needs a new source of driver availability, more work inside the 12 weeks. This lane does not read the service code; the service catalogue describes peela-drivers as "Driver availability and last known location", which is a description, not a check of the code. No decision of this lane rests on it: the shape, the scope and the budget stand either way. The tech lead reads the code at the impact map.
- example: ASM-03 is carried to the impact map: the tech lead checks that drivers' availability and last known location are known when a request arrives; if not, allocation needs a new source of driver availability.
- recommendation: C — No decision of this lane rests on it, and the impact map is the first lane that reads the code, so carrying it puts the check with the tech lead without holding the PRD. A and B need a code check nobody in this lane can make.
- rests-on: peela-drivers is described as "Driver availability and last known location" [observed: .prayog/service-catalog-drivestream-lab.yaml]; the tech lead confirms it at the impact map [observed: docs/prd/INIT-PEL-002/1.md ASM-03]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tech lead has checked the code and both are known at request time | Settled now; the impact map starts from it | Nobody has read the code yet, so this needs the tech lead's check before it can be chosen | confirmed |
| **B** | Refuted: the tech lead has checked and one of them is not known at request time | The extra work is known before the PRD is signed | Allocation needs a new source of driver availability inside the 12 weeks | refuted |
| **C** | Carried to the impact map: the tech lead checks it there; if it is false, allocation needs a new source of driver availability, more work in the 12 weeks | No wait in this lane; checked by the role that reads the code | If false, the work grows after the PRD is signed | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — Carried to the impact map; the tech lead checks it there.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03
- asked-to: tech-lead
- evidence: none

## Q13 — Whether drivers decline automatic allocations no more than today · round 1, 13 of 14

- question: Do you go on knowing that drivers may decline automatic allocations more often than the 11% of dispatchers' calls they refuse today, and how will it show?
- scenario: Assumption ASM-04, a bet only real use settles: requirements REQ-06 and REQ-09 let a driver decline without penalty and allocate the next driver; if drivers decline more than today, declines push the median time to assignment toward the 90 s kill. Today 11% of dispatchers' calls are refused. Nothing can check it before launch.
- example: ASM-04 is an accepted risk, checked at release: it shows false if declines are above 11% of peak allocations in the per-driver history over the four weeks after launch.
- recommendation: A — It is a bet on drivers' behaviour that only live peaks settle, and the per-driver history already counts declines, so the signal costs nothing extra. B reopens the no-penalty rule you chose in Q8 on a belief no data supports yet.
- rests-on: today 11% of dispatchers' calls are refused [observed: intake § Context, Today a driver can refuse a dispatcher's call; 11% of calls are refused.]; a driver may decline without penalty in the first release [observed: outline Q8]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk: go on without a check; it shows false if declines are above 11% of peak allocations in the per-driver history over the four weeks after launch | No delay; the signal is read from a record phase 1 keeps | If drivers decline far more, riders wait longer and the kill may trip in the first four weeks | accepted-risk |
| **B** | Refuted: you already know drivers will decline automatic allocations more than dispatchers' calls | The shape plans for it now | Declines need a limit, which only the council's base rule (assumption ASM-01) can set, so REQ-06 and REQ-09 change and the no-penalty first release is reopened | refuted |

- raiser: product-manager
- blocks: false
- kind: assumption
- answer: A — Accepted risk, checked at release: false if declines are above 11% of peak allocations over the four weeks after launch.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-04
- evidence: assumed

## Q14 — The basis for showing dispatchers each allocation and its reason · round 1, 14 of 14

- question: On what basis do dispatchers on shift see each allocation (ride, driver) and the base rule's reason in plain terms?
- scenario: Your outline answer Q6 (decision PDC-06) settled what dispatchers see: each allocation and the rule's reason in plain terms, e.g. "longest-waiting nearby driver", never a driver's history numbers or declines. Its basis was never decided: the candidate's manifest says the exposure's basis is asked in open question OPQ-07, but OPQ-07 asks only about the two records' retention and basis, not about what dispatchers see. The exposure names a driver and a reason drawn from their idle time and location, so it is personal data shown to internal staff, and readiness row H1 (manifest honesty) fails until its basis is settled.
- example: Dispatchers on shift see each allocation (ride, driver) and the base rule's reason in plain terms while the allocation is live; basis: operating the driver partnership.
- recommendation: A — Dispatchers see it only to step in on a live ride, which is the partnership's operation, and it uses the basis you set for the drivers' records. B adds a consent surface phase 1 does not have.
- rests-on: dispatchers see each allocation and the rule's reason in plain terms, never history numbers or declines [observed: outline Q6]; the exposure's basis is declared as asked in OPQ-07 while OPQ-07 asks only about the two records [observed: docs/prd/INIT-PEL-002/1.md manifest exposures, OPQ-07]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Basis: operating the driver partnership, the same basis as the per-driver history; shown only to dispatchers on shift, only while the allocation is live | One basis for everything about drivers; matches who sees it and why (stepping in) | Ties the exposure to the history's basis, so a change to one is a change to both |
| **B** | Basis: the driver's consent, asked when the driver goes online | The driver chooses whether dispatchers see the reason | A new consent step in the driver's surface that phase 1 does not have: new scope, and a driver who says no cannot be stepped in for |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Basis operating the driver partnership; shown only to dispatchers on shift while the allocation is live.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: H1

## Q15 — What a person sees when their takeover or reassign is refused for not being on shift · round 2, 1 of 1

- question: What does message MSG-12 tell a person whose takeover or reassign is refused because they are not a dispatcher on shift?
- scenario: Open question OPQ-10 (blocking, yours), raised by the revise: requirement REQ-17 refuses a takeover or reassign from anyone who is not a dispatcher on shift and changes nothing, under the handling rule of decision PDC-20 (the security engineer's rule you brought in Q9). Its message MSG-12 has no settled meaning yet: it must say what happened and what the person can do next, and the candidate cannot choose that next step alone. The person refused may be an off-shift dispatcher, the dispatch desk lead or the head of operations; the candidate defines no shift roster and no way to start a shift, so the next step must not presume either.
- example: MSG-12 — a takeover or reassign comes from someone not a dispatcher on shift: says the action was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; for example "Only dispatchers on shift can take over or reassign a ride. Ask the dispatcher on shift."
- recommendation: A — It is the candidate's own default and follows the same rule as the other dispatcher messages (message MSG-07 through message MSG-11), what happened and the next step, with a step every refused person can take. B and C each presume a console surface (a shift roster, a start-shift action) the candidate does not have.
- rests-on: a takeover or reassign from anyone not a dispatcher on shift is refused and changes nothing [observed: docs/prd/INIT-PEL-002/1.md REQ-17, PDC-20]; dispatchers' messages each name what happened and the next step [observed: Q7]; the candidate defines no shift roster or start-shift action [observed: docs/prd/INIT-PEL-002/1.md requirements, messages]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift | Names what happened and a next step anyone refused can take, like the other dispatcher messages, message MSG-07 through message MSG-11; presumes no new surface | Does not name who is on shift, so the person finds them on the desk |
| **B** | As A, and MSG-12 also names the dispatchers on shift now | The person knows whom to ask at once | Presumes the console knows and shows who is on shift by name, a surface the candidate does not have: new scope hidden in a message |
| **C** | MSG-12 says the action was refused because they are not on shift, and to start their shift before acting | An off-shift dispatcher can act themselves | Presumes a "start shift" action the candidate does not define, and gives the desk lead and head of operations no next step |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A — MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: OPQ-10

## Q16 — Which takeovers the kill counts · round 3, 1 of 1

- question: Does the kill line count every takeover in the per-request timing record, or only the takeovers a dispatcher chooses?
- scenario: The red team attacked candidate 1's kill (decision PDC-10, your outline answer Q10): it fails if dispatchers take over more than 20% of peak allocations, counted from the per-request timing record (contract CTR-03; decision PDC-19, your readiness answer Q8). The kill is meant to show that dispatchers do not trust the system's allocations. But phase 1 also sends rides to a dispatcher by design: requirement REQ-14 has a dispatcher take over (state STA-03, taken-over) every allocated ride whose driver goes offline or whose rider cancels before pickup, including the request cancelled while still requested that a driver then gets (decision PDC-12), and the ride is flagged to them by message MSG-09. CTR-03 records only that a takeover happened, not why. So those forced takeovers count toward the 20% with the takeovers a dispatcher chooses. The kill could fire on allocations dispatchers trust, or a real loss of trust could hide among the forced ones. The brief gives no rate for a driver going offline after assignment or a cancellation after assignment, so how close the forced cases come to 20% is not known. This question reopens your kill (PDC-10) and the timing record (PDC-19), which only you decide. Your answer decides whether candidate 2 is a rival or a no-rival record.
- example: Kill (PDC-10, as amended by Q16): fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch. The per-request timing record holds each takeover's cause, flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen, so the kill counts only chosen takeovers (PDC-19).
- recommendation: A — It makes the kill measure what you set it to catch, without moving any phase 2 work forward, and it stays right whatever the forced rate is. B costs scope inside the 12 weeks that you already declined in Q9. C leaves the kill counting rides that phase 1 sends to the desk by design.
- rests-on: in phase 1 a dispatcher takes over every allocated ride whose driver goes offline or whose rider cancels before pickup [observed: docs/prd/INIT-PEL-002/1.md REQ-14]; the timing record holds requested, allocated, taken over and cancelled before allocation, with no cause [observed: docs/prd/INIT-PEL-002/1.md CTR-03]; the kill is counted from that record [observed: readiness Q8]; the kill is meant to show allocations that are not trusted or not fast [observed: outline Q10]; you kept re-allocation in phase 2 [observed: outline Q2, Q9]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Rival: the per-request timing record also holds why each takeover happened: flagged (driver offline, cancelled before pickup, or no driver within 90 s, message MSG-09) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations. The numbers stay 20% and 90 s. | The kill counts only what it is meant to: dispatchers not trusting the system's allocations. It holds whatever the forced rate turns out to be, and the phasing stays as you set it (Q2, Q9) | One more field in the timing record, and candidate 2 goes through readiness and the comparison with candidate 1 |
| **B** | Rival: re-allocation when an allocated driver goes offline or the ride is cancelled before pickup comes into phase 1 (the may-flex item, was scope item SCP-04), so those rides are never taken over by hand. The kill stays as written | Removes the forced takeovers from the kill and from the desk, which also serves the second city | Reopens the phasing you set in Q2 and Q9 (decisions PDC-02, PDC-09, PDC-12), and adds work inside the same 12 weeks |
| **C** | No rival on this point: the kill counts every takeover, as candidate 1 has it. You read the 20% knowing it includes the forced cases | No change. Candidate 2 is the no-rival record | The kill's signal stays mixed. If forced takeovers are common at peak, the kill may fire on a trusted system or miss distrust |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A. The per-request timing record holds each takeover's cause: flagged (driver offline, cancelled before pickup, or no driver within 90 s) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations; 20% and 90 s stay. The kill should measure distrust, not the work phase 1 sends to the desk by design.
- answered-by: owner
- round: 3
- applies-to: 2
- targets: PDC-10, PDC-19
- supersedes: outline Q10

## Q17 — Which PRD candidate to promote · round 5, 1 of 1

- question: Which candidate goes on as the PRD for INIT-PEL-002: candidate 1 or candidate 2?
- scenario: Readiness handed over both candidates. Candidate 2 was the red team's rival on one point only — the kill line counting takeovers phase 1 sends to the desk by design — and your answer (readiness Q16, carried into the outline as Q27) put that fix into the outline itself, so both candidates now carry it: decision PDC-27 (the per-request timing record holds each takeover's cause, flagged or chosen) and decision PDC-28 (the kill counts only chosen takeovers; 20% and 90 s stay). Compared row by row, the two are even on evaluation rows E1 job, E2 cost, E3 risk and E4 reversal: the same shape, the same six capabilities and 17 requirements, the same three states, the same four assumptions and the same rollback. They differ only on row E5 readiness: candidate 1 fails only readiness row R13 (catalogue seams, not material), while candidate 2 also fails row V5 (should-fix: its prose cites the outline and bare outline question numbers five times), and candidate 2's state table for STA-01 (requested) drops the movers the outline settled (a driver's 15 s silence, the 90 s flag to the desk, hand assignment while allocation cannot run), which candidate 1 keeps. Only you promote; the comparison recommends.
- example: Promote candidate 1. Both candidates carry the same shape, kill and record since the outline took Q27; candidate 1 is the readier one (V5 passes), so it goes on as the PRD.
- recommendation: A — What candidate 2 set out to change is now in both, so the only difference is quality, and readiness found candidate 1 readier. B promotes a should-fix finding and a thinner state table for no difference in job, cost, risk or reversal.
- rests-on: both candidates carry PDC-27 and PDC-28 from outline Q27 [observed: docs/prd/INIT-PEL-002/1.md and 2.md § decisions]; candidate 1 fails only R13, candidate 2 fails R13 and V5 [observed: docs/readiness/INIT-PEL-002/report.md § eval]; the two have the same capabilities, requirements, states and assumptions [observed: docs/prd/INIT-PEL-002/1.md and 2.md § capabilities, requirements, states, assumptions]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1 (`docs/prd/INIT-PEL-002/1.md`) | Readier (only R13, not material, fails); carries the takeover cause and the chosen-only kill (PDC-27, PDC-28) like candidate 2; its state table carries the outline's movers of requested in full | Candidate 2's red-team record (its attacks and what holds) stays in candidate 2's file, not in the promoted PRD |
| **B** | Promote candidate 2 (`docs/prd/INIT-PEL-002/2.md`) | Carries the red team's record with it (attacks on the kill, assumption ASM-01, product decision PDC-04, assumption ASM-04, product decision PDC-09, and what holds) | Fails V5 (should-fix), so its prose citations of the outline go into the live PRD unless fixed; its STA-01 row is thinner than the outline's state |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A. Promote candidate 1. Since the outline took Q27, both candidates carry the same shape, kill and record. Candidate 1 is the readier one: V5 passes, and its STA-01 row carries the outline's movers in full. So it goes on as the PRD.
- answered-by: owner
- round: 5
- applies-to: 1, 2
- targets: E1, E2, E3, E4, E5
