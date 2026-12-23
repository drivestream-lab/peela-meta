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

# Questions — INIT-PEL-001

## Q1 — The offer window and the limits before a request goes to the desk · round 1, 1 of 12

- question: How long may one driver leave an offer unanswered, after how many offers or how long does a request go to a dispatcher, and does a pickup change restart those counts?
- scenario: Open question OPQ-01 (the offer window and limits, blocking, yours) holds three numbers candidate 1 only carries as your intent from the outline: requirement REQ-06 (an unanswered offer counts as a decline) waits on the offer window, and requirement REQ-07 (a request goes to the state STA-05, needs a dispatcher) waits on the count of offers and the time limit. Requirement REQ-14 (the rider moves the pickup point) keeps the request's clock running but does not say whether the count of offers restarts. Spec would otherwise guess how long a driver has to answer and how long a rider waits before a person sees the request, both of which the rider and the driver see.
- example: An offer left unanswered for 15 s counts as a decline and the request goes to the next eligible driver. A request goes to needs a dispatcher after three declined or unanswered offers, or 60 s from when the rider made it, whichever comes first. A change of pickup point withdraws any pending offer and restarts allocation for the new point, but neither the count of offers nor the 60 s clock restarts.
- recommendation: A — It is the intent you gave and keeps the rider's wait before a person sees the request bounded at 60 s whatever the rider does. B lets the two limits pull against each other, and C trades the drivers' time to answer against the kill line.
- rests-on: an offer unanswered for about 15 s counts as a decline, and three declined or unanswered offers or 60 s send a request to a dispatcher, whichever first [observed: outline Q6]; time to assignment counts from the request being made [observed: intake § Context, Time to assignment]; the kill line is more than 25% of offers declined or unanswered over the first two weeks at peak [observed: outline Q8]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 15 s per offer, then it counts as a decline; a request goes to needs a dispatcher after three declined or unanswered offers or 60 s from the request, whichever comes first; a pickup change restarts neither the offer count nor the clock | Your stated intent; a rider never waits more than 60 s before a person sees the request; three 15 s offers fit inside 60 s | A rider who moves the pin late may reach the desk with only one offer made for the new point |
| **B** | 15 s per offer and three offers or 60 s, as A, but a pickup change restarts the count of offers (the 60 s clock still runs from the request) | The new pickup point gets its own three offers before the desk takes it | The rider's request can reach the desk on the clock while offers for the new point are still out, so the two limits cross more often |
| **C** | 12 s per offer; three declined or unanswered offers or 45 s from the request, whichever comes first; a pickup change restarts neither | More of the wait falls inside the 30 s success median; the desk sees stuck requests sooner | Drivers on the road get less time to answer, so more offers go unanswered against the kill line of 25% declined or unanswered |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — 15 s per offer, then it counts as a decline and goes to the next eligible driver; a request goes to needs a dispatcher after three declined or unanswered offers, or 60 s from when the rider made it, whichever comes first; a pickup change withdraws any pending offer and restarts allocation for the new point, but restarts neither the offer count nor the 60 s clock. Why: the rider's wait before a person sees the request stays bounded at 60 s whatever they do; a late pin move with one offer left is a case the desk handles.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-01

## Q2 — A rider cancelling while a dispatcher holds the request · round 1, 2 of 12

- question: When the rider cancels while their request is in needs a dispatcher, which state does it end in, and is it counted as cancelled before assignment?
- scenario: Open question OPQ-02 (a cancel while held, blocking, yours): requirement REQ-16 (the rider cancels) covers a cancel while the request is open or offered only, and says "a cancel while a dispatcher holds it follows OPQ-02". The state STA-04 (cancelled before assignment) carries the outline's words "the rider cancelled while open or offered", so a request in STA-05 (needs a dispatcher) that the rider cancels fits none of the five states. The brief's glossary is wider: "cancelled before assignment: the rider cancels while the request has no driver yet". Option A widens STA-04 from the outline's words to the glossary's. That changes a state the outline decided (outline Q6), so the answer names it (`supersedes: outline Q6`) and the outline is amended through reshape before the PRD carries it. Option C keeps the outline's states as they are.
- example: When the rider cancels while their request is in needs a dispatcher, the request is cancelled before assignment, the same as a cancel while open or offered: it counts in the share of requests cancelled before assignment. The dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees that the request is cancelled and that they can request again.
- recommendation: A — A rider who gives up while the desk holds their request is exactly the cancellation the item exists to cut, so the measure must count it, and the brief's own glossary already calls it cancelled before assignment. B hides that failure, and C traps the rider and sends a driver to an empty pickup.
- rests-on: cancelled before assignment means the rider cancels while the request has no driver yet [observed: intake § Context, Cancelled before assignment]; the outline's state reads "the rider cancelled while open or offered" [observed: outline Q6]; fewer than 6% of requests cancelled before assignment is a success line [observed: outline Q8]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The request goes to cancelled before assignment (STA-04, widened to "while the request has no driver: open, offered or needs a dispatcher"); it counts in the under-6% cancellation measure; the dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees MSG-15 (the cancel is confirmed, they can request again) | Matches the brief's glossary; the success measure counts every rider who gave up before a driver, including the ones the desk was too slow for | Changes the outline's state meaning, so the outline is amended (reshape) before the next candidate |
| **B** | A sixth state, "cancelled while held", kept out of the cancellation measure; otherwise as A | The cancellation measure stays exactly the outline's | Hides riders the desk was too slow for from the under-6% line; adds a state for every consumer of the ride statuses; also changes the outline's states (reshape) |
| **C** | The rider cannot cancel while a dispatcher holds the request: the cancel is refused with MSG-14 (says what cannot be done now and to wait), and the dispatcher assigns or the rider waits | Keeps the outline's five states unchanged; no reshape | A rider who wants to leave is held in the app against their will, the opposite of what the item is for; they will close the app anyway, and the request is assigned to a driver who finds no rider |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — a rider cancelling while the request is in needs a dispatcher ends in cancelled before assignment, widened to "the rider cancels while the request has no driver: open, offered or needs a dispatcher"; it counts in the under-6% measure; the dispatcher holding it sees that the rider cancelled and does nothing; the rider sees the cancel confirmed and that they can request again. supersedes: outline Q6. I accept that this amends the outline (reshape) — the glossary already meant this. Why: a rider who gives up while the desk holds them is exactly the cancellation this item exists to cut; hiding it or trapping the rider is worse.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-02
- supersedes: outline Q6

## Q3 — Who "the ride cancelled before pickup" is, and where each cancel goes · round 1, 3 of 12

- question: In scope item SCP-04, is "the ride cancelled before pickup" the assigned driver cancelling, the rider cancelling after assignment, or both, and where does each one send the request?
- scenario: Open question OPQ-03 (blocking, yours): scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) does not say who cancels. Requirement REQ-18 (the ride cancelled after assignment) and journey JRN-06 (the allocated driver drops out before pickup) wait on it. The outline's states (outline Q6) read "a driver going offline or the rider cancelling after assignment sends it back to open", so as written a rider who cancels after a driver accepted would have their request offered to drivers again. Options A and B change that outline line, so the answer names it (`supersedes: outline Q6`). Your Q2 answer already amends the same outline question through reshape. Option C keeps the outline's words.
- example: The ride cancelled before pickup is either party's cancel after a driver accepted. When the assigned driver cancels before pickup, the request goes back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits), and the rider sees that their driver can no longer come and a new driver is being found. When the rider cancels after assignment, the request ends as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer.
- recommendation: A — A driver's cancel and a rider's cancel mean opposite things for the request, so they need opposite moves, and the allocation must know the driver is free again. B leaves the driver's return to the pool unsaid, and C sends drivers to riders who have left.
- rests-on: the outline reads "a driver going offline or the rider cancelling after assignment sends it back to open, or to needs a dispatcher while SCP-04 waits" [observed: outline Q6]; SCP-04 may flex to phase 2 with dispatchers handling these cases by hand [observed: outline Q2]; a ride request is open until a driver is assigned or the rider cancels [observed: intake § Context, Ride request]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both are covered, differently. The assigned driver cancelling before pickup sends the request back to open (domain state STA-01) and allocation starts again, or to needs a dispatcher (domain state STA-05) while SCP-04 waits, and the rider sees MSG-16 (their driver cannot come, a new driver is being found). The rider cancelling after assignment ends the request: it leaves allocation as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer | Each cancel has one meaning; a driver cancel never strands the rider; a rider cancel never sends a driver to an empty pickup; the driver goes back to the pool at once | Changes the outline's line on a rider cancel after assignment; one new driver message |
| **B** | SCP-04's "cancelled before pickup" is the assigned driver cancelling only, handled as in A; a rider cancelling after assignment is not this item's: it works as it does today, with nothing new for the driver | Narrowest; no new message | Leaves unsaid whether a driver whose rider cancelled is offered the next ride at once, which the allocation needs to know; still changes the outline's line |
| **C** | As the outline reads: either cancel after assignment sends the request back to open and allocation starts again | Keeps the outline's words; no change to outline Q6 from this answer | A rider who cancelled gets their request offered to new drivers, who drive to a pickup where nobody is waiting |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — the ride cancelled before pickup is either party's cancel after a driver accepted. The assigned driver cancelling before pickup sends the request back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits); the rider sees that their driver can no longer come and a new driver is being found. The rider cancelling after assignment ends the request as cancelled, not counted as cancelled before assignment; the driver is told the rider cancelled and stays online for the next offer. supersedes: outline Q6. Why: the two cancels mean opposite things; my outline line sending a rider's own cancel back to open was wrong.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-03
- supersedes: outline Q6

## Q4 — What the rider sees while a dispatcher holds the request, and for how long · round 1, 4 of 12

- question: While a request is in needs a dispatcher, what does the rider see, and after how long held does the wait count as a failure?
- scenario: Open question OPQ-04 (blocking, yours): requirement REQ-09 (a request in needs a dispatcher) and the message MSG-08 (to the rider while a dispatcher holds the request) wait on it. The waiting path for capability CAP-03 (hand a request to the desk) has "OPQ-04" where its bound should be, and the rubric needs that bound to be a duration. Riders whose request reaches the desk are the ones most likely to cancel. The outline (outline Q6) turned down having the system cancel a request nobody accepts, so an automatic end would change what the outline decided (option C names it). Your Q2 and Q3 answers already amend outline Q6 through reshape.
- example: While a dispatcher holds the request, the rider sees that a person at peela is finding them a driver, how long they have waited, and that they can wait or cancel. If 3 minutes pass in needs a dispatcher with no assignment, the request is flagged overdue to the desk and the dispatch desk lead, and the rider is told it is still being worked on and that they can cancel. Nothing ends the request automatically.
- recommendation: A — 3 min held plus the 60 s before the desk is already past today's peak median of 3 min 40 s, so that is where the wait becomes worse than today and the desk lead must see it. B leaves the rider uninformed with no bound, and C brings back the system cancel you turned down in the outline.
- rests-on: the median time to assignment at peak today is 3 min 40 s [observed: intake § Context, Today, in numbers]; a request goes to needs a dispatcher after three declined or unanswered offers or 60 s [observed: Q1]; the outline turned down cancelling by the system a request nobody accepts [observed: outline Q6]; the dispatch desk lead decides when the desk steps in [observed: outline Q4]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The rider sees MSG-08: a person at peela is finding them a driver, how long they have waited, and that they can wait or cancel. If 3 min pass in needs a dispatcher with no assignment, the request is flagged overdue to the desk and the dispatch desk lead, and the rider is told it is still being worked on and that they can cancel. Nothing ends the request automatically | The rider knows a person has it; the failure point is a duration the desk can act on; keeps the outline's choice of no system cancel | No hard end, so a rider who keeps waiting can wait past 4 min at peak |
| **B** | The rider keeps seeing MSG-01 (a driver is being found; wait or cancel), unchanged, with no bound; the desk sees the oldest held requests first and the dashboard counts the wait (candidate 1's default) | Nothing new for the rider; the smallest change | No duration before failure, so the waiting path still fails the rubric; the rider is not told anything has changed |
| **C** | MSG-08 as in A; after 5 min held with no assignment the request ends and the rider is told no driver could be found and that they can request again | A hard bound; no rider waits forever | Adds a system cancel the outline turned down (`supersedes: outline Q6`); turns hard-to-place rides into lost rides that count against the under-6% line |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: A, with a 2-minute bound — while a dispatcher holds the request the rider sees that a person at peela is finding them a driver, how long they have waited, and that they can wait or cancel. If 2 minutes pass in needs a dispatcher with no assignment, the request is flagged overdue to the desk and the dispatch desk lead, and the rider is told it is still being worked on and that they can cancel. Nothing ends the request automatically. Why 2 not 3: 60 s plus 2 min keeps even the worst held ride under today's 3 min 40 s peak median, so "overdue" fires before we are worse than today, not after.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: OPQ-04

## Q5 — The driver partner council's base fairness rule · round 1, 5 of 12

- question: Has the driver partner council agreed a base fairness rule for allocation, and if not yet, will you bring its answer?
- scenario: Assumption ASM-01 (the council agrees a base fairness rule before the prd gate) is a kill assumption: if it is false, allocation cannot change how rides are given out, the first release does not launch allocation, and the outline is reshaped. Requirements REQ-01 (a request is offered to one driver), REQ-02 (the driver offered is the one the council's rule picks), REQ-19 (the per-driver record) and REQ-21 (the council's monthly summary) rest on it. It is a fact only the council can settle, so you bring its answer: you are not asked to accept it as a risk. Ops has agreed to consult the council before changing how rides are given out, and the intake says it has not yet been consulted on this initiative.
- example: ASM-01 (the council agrees a base fairness rule) stays open: the product manager brings the driver partner council's answer, from its chair Ramesh Pawar, by the prd gate. Until then allocation is not switched on, and the rule's words and the record's window are filled in from the council's agreement when it comes.
- recommendation: C — The council has not been consulted yet, so there is nothing to confirm or refute today, and only you can bring its answer. A needs the rule's words from the council, and B would reshape on a no nobody has said.
- rests-on: the council (12 elected drivers, chaired by Ramesh Pawar) meets every month and has not yet been consulted on this initiative [observed: intake § Context, It has not yet been consulted on this initiative]; ops has agreed to consult it before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]; the outline parked the council's base rule with the product manager, due by the prd gate [observed: docs/outline/INIT-PEL-001.md, parked]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the council has agreed a base fairness rule, and you give its words (the rule, and the window of the per-driver record it uses) | REQ-02 can be tested against the agreed rule; the 90-day cap on the record becomes the rule's own window; the shape stands | Only true if the council has met on it; the rule's words must come with the answer | confirmed |
| **B** | Refuted: the council will not agree a base rule in time, or rejects automatic allocation | Ends the work on a shape that cannot launch, before more is built | The kill assumption is refuted: the item reshapes now (back to the outline), and the first release does not launch allocation | refuted |
| **C** | Still open: you will bring the council's answer, as the outline parked it, by the prd gate; it waits in the decision packet until then | The loop goes on with nothing guessed; the council keeps its say | The prd gate cannot be signed until you bring the rule; if the council says no, the work done since reshapes | open |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C — ASM-01 stays open. I bring the driver partner council's answer, from its chair Ramesh Pawar, by the prd gate; I have asked for this initiative to be on the council's January meeting agenda. Until then allocation is not switched on, and the rule's words and the record's window are filled in from the council's agreement when it comes. Why: the council has not been consulted yet, so there is nothing to confirm or refute today.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01
- asked-to: driver partner council (chair Ramesh Pawar), brought by the product manager
- evidence: none
- brought-by: driver partner council (chair Ramesh Pawar), by the prd gate

## Q6 — Drivers accepting the offers the base rule makes · round 1, 6 of 12

- question: Do you go on with the bet that drivers accept the offers the council's base rule makes, read from the kill lines in the first two weeks after launch?
- scenario: Assumption ASM-03 (drivers accept the offers the base rule makes) is a kill assumption and a bet: only real use can show it, because drivers have not lived with an allocation rule. If it is false, the rule offers rides drivers refuse, requests cycle and fall back to the desk, and the shape is reopened. Requirements REQ-01 (a request is offered to one driver), REQ-05 (a decline goes to the next driver, no penalty) and REQ-07 (a request goes to needs a dispatcher) rest on it. Today 11% of dispatcher calls are refused. No check before launch can settle it, so it is not put to anyone to check. The real choices are to go on knowingly with a named signal, or to say you already know it is false.
- example: ASM-03 (drivers accept the offers the base rule makes) is an accepted risk, read at release: it is shown false if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered, counted on the ops dashboard. The product manager accepts it knowing the shape is reopened if either line is crossed.
- recommendation: A — Nothing before launch can show how drivers answer a rule they have not lived with, and the outline's kill lines already read it within two weeks. B needs evidence of refusal that nobody has today: 11% of dispatcher calls are refused, well under the 25% line.
- rests-on: drivers have not lived with an allocation rule, and today 11% of dispatcher calls are refused [observed: intake § Context, Not known yet]; the kill lines are more than 20% of requests to needs a dispatcher or more than 25% of offers declined or unanswered over the first two weeks at peak [observed: outline Q8]; a driver may decline with no penalty in the first release [observed: outline Q2]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Accepted risk, read at release: go on, and it is shown false if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered (the ops dashboard, the outline's kill lines) | The bet is named with its own kill signal, read two weeks in, before the four-week success window ends; no delay now | If drivers refuse the rule, two weeks of peak riders wait for the desk to catch the fallback, and the shape is reopened then | accepted-risk |
| **B** | Refuted: you already have evidence that drivers will refuse rides the rule offers (from the council, the desk or the survey) | Stops a shape drivers will not use before it is built | The kill assumption is refuted: the item reshapes now, back to the outline | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — ASM-03 (drivers accept the offers the base rule makes) is an accepted risk, read at release: it is shown false if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered, counted on the ops dashboard. I accept it knowing the shape is reopened if either line is crossed. Why: nothing before launch can show how drivers answer a rule they have not lived with; today's 11% refusals are well under the line.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03
- evidence: assumed

## Q7 — Legal's reading of a duty to explain an allocation · round 1, 7 of 12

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
- answer: C — ASM-02 stays open. I bring outside counsel's reading by the prd gate; I have sent counsel the question today with the per-driver record's fields and the 90-day cap. If counsel finds a duty, the driver-facing explanation moves from Later into the first release and the scope is revisited against the 12-week appetite. Why: legal has not been asked before today, so there is nothing to confirm or refute yet.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02
- asked-to: legal (outside counsel), brought by the product manager
- evidence: none
- brought-by: legal (outside counsel), by the prd gate

## Q8 — Two code facts: driver location for matching, and the new ride states · round 1, 8 of 12

- question: Do the two code facts candidate 1 rests on go to the impact lane for the tech lead to check, or must they be checked before this lane hands over?
- scenario: Assumption ASM-04 says the drivers service (peela-drivers) already keeps each online driver's availability and last known location in a form the allocation can match on. If false, a new location flow is needed and the data flows and scope are revisited. Requirements REQ-01 (a request is offered to one driver) and REQ-17 (the assigned driver goes offline) rest on it. Assumption ASM-05 says a ride request's states can carry offered and needs a dispatcher alongside today's states, and the ops console and rider app can show them. If false, the new states are a breaking change for every consumer of the ride statuses, decided in the solution lane. Requirements REQ-07, REQ-09 and REQ-10 rest on it. Neither is a kill assumption, and this lane does not read the code: the service catalogue says peela-drivers keeps "driver availability and last known location" and peela-common holds "RideStatus", but only the code shows the rest. No decision of this lane changes with them, so each can be carried to the impact lane, where the tech lead closes it. Each can be decided on its own: name an assumption in your reply to treat it differently.
- example: ASM-04 (driver availability and location usable for matching) and ASM-05 (the ride statuses can carry offered and needs a dispatcher) are code facts carried to the impact lane: the tech lead checks each in peela-drivers and peela-common. If ASM-04 is false, a new location flow comes back to the product manager as a data-flow decision; if ASM-05 is false, the breaking change to the ride statuses is decided in the solution lane.
- recommendation: C — Neither kills the shape and no decision here changes with them, so the lane that reads the code should close them, and the catalogue already names the location data and the ride statuses. A and B would hold the PM lane on a code read it does not make.
- rests-on: peela-drivers keeps driver availability and last known location, and peela-common holds the ride statuses [observed: .prayog/service-catalog-drivestream-lab.yaml]; neither ASM-04 nor ASM-05 is a kill assumption [observed: docs/prd/INIT-PEL-001/1.md, assumptions]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the tech lead has read peela-drivers and peela-common now, and both hold as written | The shape's data and states are settled before the prd gate | Holds this lane until the tech lead reads code the PM lane does not read | confirmed |
| **B** | Refuted: the tech lead's read shows one or both do not hold (a new location flow, or a breaking change to the ride statuses) | Known before the PRD is signed | Reopens the data flows (ASM-04) or hands a breaking change to the solution lane (ASM-05) now | refuted |
| **C** | Carried, both: each goes to the impact lane, where the tech lead checks it in the code; if ASM-04 is false a new location flow comes back as a data-flow decision, and if ASM-05 is false the solution lane decides the breaking change | The PM lane goes on without reading code; the lane that reads the code closes them in its own register | If ASM-04 is false, the PRD's data flows change after the prd gate | carried |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: C, both carried — ASM-04 and ASM-05 are code facts carried to the impact lane: the tech lead checks each in peela-drivers and peela-common. If ASM-04 is false, a new location flow comes back to me as a data-flow decision; if ASM-05 is false, the breaking change to the ride statuses is decided in the solution lane. Why: neither kills the shape, and my Q5 data-flow decision rested on the catalogue's word, not the code.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-04, ASM-05
- item-closes: ASM-04=carried, ASM-05=carried
- asked-to: tech-lead
- evidence: ASM-04=none, ASM-05=none

## Q9 — Is the dispatcher's one-line reason personal data about the driver · round 1, 9 of 12

- question: The one-line reason a dispatcher sees for an allocation says why this driver was chosen: do you treat it as personal data about that driver, with its basis, or narrow it so it says nothing about the driver?
- scenario: Decision PDC-06 (the one-line reason a dispatcher sees, your outline Q5 addition) shows a dispatcher stepping in "a one-line reason the rule gives for that allocation, never the driver's counts". Message MSG-12 makes it "the rule's own words for why this driver", and your example was "nearest of the longest-idle drivers". Candidate 1's manifest declares this exposure with basis `not-personal`. A reason about why one named driver was picked ("longest-idle") is information about that driver, so the manifest does not match the prose: the honesty row H1 fails as a critical finding. Who sees it (dispatchers stepping in) is already your decision. This question settles what the reason may say and on what basis.
- example: A dispatcher stepping in on one request sees a one-line reason the base rule gives for allocating it to that driver (for example "nearest of the longest-idle drivers"), never the driver's counts. The reason is personal data about the allocated driver: it is shown only to the dispatcher stepping in on that request, on the basis of step-in, and it is not kept beyond the request.
- recommendation: A — It keeps what you decided in the outline and only makes the label true, which is what H1 needs. B weakens the safety net step-in is for, and C undoes your outline addition and the scope line.
- rests-on: a dispatcher stepping in sees, for that one allocation, a one-line reason the rule gives, for example "nearest of the longest-idle drivers", never the driver's counts [observed: outline Q5]; the manifest declares that exposure with basis not-personal [observed: docs/prd/INIT-PEL-001/1.md, manifest exposures]; step-in is the safety net for a rule drivers have not lived with yet [observed: outline Q3]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the reason as decided, and record it as personal data about the allocated driver: shown only to the dispatcher stepping in on that one request, on the basis of step-in (judging and correcting an allocation), never the driver's counts, not kept beyond the request | Dispatchers get the reason you asked for; the manifest says truthfully what is shown and why | One more personal exposure to drivers' data, to every dispatcher who steps in |
| **B** | Narrow the reason so it names only the part of the rule that decided, never a fact about the driver (for example "picked by the base rule: nearest eligible driver"), so it stays not personal | No personal data on the shift screen; declines and idle time cannot leak into it | Dispatchers learn less about why this driver and not another, which weakens step-in as a check on the rule |
| **C** | Show the reason only to the dispatch desk lead, not to dispatchers on shift | The reason sits with the two roles that already read the per-driver record | Dispatchers stepping in see no reason, the con you added the reason to fix in outline Q5; changes scope item SCP-03's "seeing a one-line reason" |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — a dispatcher stepping in on one request sees a one-line reason the base rule gives for allocating it to that driver (for example "nearest of the longest-idle drivers"), never the driver's counts. The reason is personal data about the allocated driver: shown only to the dispatcher stepping in on that request, on the basis of step-in (judging and correcting an allocation), and not kept beyond the request. Why: the label must be true, and step-in only works as a check if the dispatcher can see why this driver.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-06, H1

## Q10 — Can a driver refuse a dispatcher's assignment · round 1, 10 of 13

- question: When a dispatcher assigns a held request to a driver, does that driver accept or decline it as they would an offer, or is the dispatcher's assignment final?
- scenario: Requirement REQ-09 (a request in needs a dispatcher) moves it to assigned (domain state STA-03) on the dispatcher's assignment, and the driver sees message MSG-09 ("a dispatcher assigned them this ride"). Nothing lets that driver accept or decline. But STA-03 means "a driver has accepted the request; time to assignment ends here". Today a driver can refuse a dispatcher's call, and 11% of calls are refused. Your outline Q4 fact says the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes. Candidate 1 leaves this unsaid, so spec would guess what the driver sees and whether they can say no. That leaves the negative-paths row R4 (a driver refusing the assignment has no path) and the open-questions row R9 (a guess-point with no open question) failing.
- example: When a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver.
- recommendation: A — It keeps assigned meaning accepted, which the time-to-assignment measure needs, and gives every driver the same no-penalty decline whoever offered the ride. B keeps the desk on the phone and loses the accept from the record, and C takes away a refusal drivers have today.
- rests-on: today a driver can refuse a dispatcher's call, and 11% of calls are refused [observed: intake § Context, Not known yet]; on a call today the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes [observed: outline Q4]; time to assignment ends when a driver is assigned (accepted) [observed: intake § Context, Time to assignment]; a driver may decline an allocated ride with no penalty in the first release [observed: outline Q2]; an offer unanswered for 15 s counts as a decline [observed: Q1]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | A dispatcher's assignment reaches the driver as an offer: they see the pickup point and its distance and accept or decline, with no penalty, within the 15 s offer window. On accept the request is assigned (STA-03), time to assignment ends, and they see the rider's first name, pickup and drop-off (MSG-09). On a decline or no answer the request stays in needs a dispatcher, and the dispatcher sees that the driver declined and picks another | Assigned keeps one meaning (a driver accepted); no-penalty declines hold for every ride; the desk no longer phones drivers | A held request can take more than one try at the desk; one more message, to the dispatcher whose driver declined |
| **B** | As today: the dispatcher agrees the ride with the driver by phone first, then assigns it in the ops console; the assignment is final when made, and the driver sees MSG-09 | No new path; the closest to how the desk works now | Every held request costs a call; the driver's yes is never in the system, so time to assignment ends when the dispatcher types it, not when the driver accepted |
| **C** | The dispatcher's assignment is final with no accept: the driver sees MSG-09 and must take the ride | Fastest for the desk; one try per held request | A driver who cannot take it has no way to say so; contradicts assigned meaning "a driver accepted", and works against no-penalty declines in the first release |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — when a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver. supersedes: outline Q6 (the dispatcher's assignment no longer moves it straight to assigned). Why: assigned must mean a driver accepted, for the measure and for no-penalty declines; and the desk stops phoning drivers.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R4, R9
- supersedes: outline Q6

## Q11 — Who holds a request that reaches the desk · round 1, 11 of 13

- question: When the allocation sends a request to needs a dispatcher, is it held by a named dispatcher or does it wait in the desk's queue until one takes it, and what stops two dispatchers acting on it at once?
- scenario: The domain state STA-05 (needs a dispatcher) means "a person holds the request". Requirement REQ-07 (offers run out, time runs out, or no eligible driver) moves a request there with no person named: the desk sees it flagged. Requirement REQ-13 (a second dispatcher is refused on a request "another dispatcher already holds") and message MSG-13 ("already held, and by whom") read "holds" as one named dispatcher. So the one state is read two ways, and the states row R17 fails. With your Q10 answer a dispatcher's assignment is now an offer to a driver, and requirement REQ-03 allows at most one driver offered at a time. If two dispatchers could act on the same queued request, two drivers could be offered it at once.
- example: A request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue.
- recommendation: A — It gives the state one meaning while keeping at most one driver offered at a time, which your Q10 answer made a live risk at the desk. B needs a roster this item does not have and slows the desk at peak, and C lets two drivers race for one ride.
- rests-on: needs a dispatcher means "a person holds the request: no eligible driver accepted, a dispatcher took it over or chose to reassign it, or the allocation is unavailable" [observed: outline Q6]; a second dispatcher is refused on a request another dispatcher already holds, and a request is offered to at most one driver at a time [observed: docs/prd/INIT-PEL-001/1.md, REQ-13 and REQ-03]; a dispatcher's assignment reaches the driver as an offer [observed: Q10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | One state, two moments: a request the allocation sends to needs a dispatcher waits in the desk's queue, held by no one; the first dispatcher who takes it becomes its holder, and others see who holds it (a second is refused with MSG-13); a dispatcher who takes over an allocated request holds it at once; a holder can put a request back in the queue. STA-05 then means "the desk has the request, in its queue or held by a named dispatcher; the allocation stops offering it" | Every request in the desk has one meaning and at most one holder; no two dispatchers can offer it to two drivers; matches how the desk picks work today | Rewords STA-05 from the outline's words (`supersedes: outline Q6`); one more act (put back in the queue) for the console |
| **B** | Every request reaching needs a dispatcher is given at once to a named dispatcher on shift, in turn; nobody else may act on it unless they take it over | Keeps "a person holds it" literally true at every moment | Needs the desk's shift roster, which candidate 1 does not have; a busy dispatcher gets requests an idle one could take, so held waits grow at peak |
| **C** | No holder: any dispatcher may act on any request in needs a dispatcher, and the first driver's accept wins; a second dispatcher's offer is withdrawn | No taking step; the fastest for one request | Two drivers can be offered the same request at once, against REQ-03; MSG-13 and REQ-13 lose their meaning; also rewords STA-05 |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — a request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue, oldest first, until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue. The 2-minute overdue flag (Q4) counts from when the request entered needs a dispatcher, whether queued or held. supersedes: outline Q6. Why: one meaning for the state and never two drivers offered one ride; it is how the desk picks work today.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R17
- supersedes: outline Q6

## Q12 — The per-driver record on the day allocation is switched on · round 1, 12 of 13

- question: On the day allocation is switched on the per-driver record is empty: does it start empty, with every driver equal, or is it filled from rides already in peela's records?
- scenario: Requirement REQ-19 (the per-driver record of offers, accepts, declines and idle time) says the record "is what the allocation applies the rule from", kept for the base rule's window and never longer than 90 days. At switch-on there is no record yet. Candidate 1 does not say how the rule decides before it has any history, which is part of what already exists when the shape lands, so the whole-product row R12 fails. Filling it from past rides would be a new flow of old data into the record, which is your data-flow decision. Whether past rides hold what the record needs is a code fact nobody has checked, so that option cannot be the recommendation. What "fair" means stays the council's (assumption ASM-01, which you bring).
- example: The per-driver record starts empty when allocation is switched on. Every driver starts equal, and the base rule applies only what the record has gathered since switch-on, with idle time counted from switch-on. No data from before switch-on enters the record.
- recommendation: A — It is the only start that needs no unchecked fact and no new flow of old data, and it treats every driver alike on day one. B rests on what past rides hold, which nobody has checked, and C leaves day one to spec's guess.
- rests-on: the per-driver record is what the allocation applies the rule from, kept for the rule's window and never longer than 90 days [observed: docs/prd/INIT-PEL-001/1.md, REQ-19]; what "fair" means is the driver partner council's to say, and is open [observed: intake § Context, Fair]; at peak the median idle time is 9 min and the slowest 20% of drivers wait over 25 min [observed: intake § Context, Drivers]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Start empty at switch-on: every driver starts equal, and the rule applies only what the record has gathered since switch-on, idle time counted from switch-on; no past data enters the record | No old data flows into the record; every driver gets the same start, easy to explain to the council; nothing rests on what past rides hold | For the first days the rule has little history to be fair with, so a driver who was idle long before switch-on gets no credit for it |
| **B** | Fill the record at switch-on from the last weeks of peela's ride records (within the 90-day cap): each driver's past assignments, refusals and idle time | The rule is fair from the first ride; drivers idle long before switch-on get their due | A new flow of old data into the record, read by two roles and applied to drivers; rests on past rides holding refusals and idle time, which nobody has checked; dispatcher-era refusals feed a rule that promises no-penalty declines |
| **C** | Let the council's base rule say how it starts: you bring that with the council's answer to ASM-01, and until then candidate 1 records "starts as the council's rule says" | The council decides fairness from the first day too | The next candidate still cannot say what the allocation does on day one; spec would guess until the council answers |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — the per-driver record starts empty when allocation is switched on. Every driver starts equal, and the base rule applies only what the record has gathered since switch-on, with idle time counted from switch-on. No data from before switch-on enters the record. I will put this start to the council alongside the base rule (ASM-01); if the council asks for a different start, that comes back as its answer. Why: no unchecked fact, no new flow of old data, and dispatcher-era refusals must not feed a rule that promises no-penalty declines.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R12

## Q13 — Who moved a request, sent to the rider app · round 1, 13 of 13

- question: Contract CTR-03 sends every state change with who moved it to the rider app: may the rider's app receive the named dispatcher or driver who moved their request?
- scenario: Contract CTR-03 (a request's state changes, from peela-rides to the allocation, peela-rider-app and peela-console) carries the state, who moved it and when. The nfr Observability line says the mover is "the allocation, the driver, the rider or a named dispatcher". So the rider app, on the rider's own phone, receives the name of the dispatcher who took over or held their request. Candidate 1's manifest lists no exposure for that, so the honesty row H1 fails a second time (an exposure the shape makes that is not declared). The console and the allocation need the mover to count and to answer complaints. The rider app only needs the state, and message MSG-08 (to the rider while a dispatcher holds the request) tells the rider "a person at peela" has the request. What reaches the rider is your exposure decision.
- example: The rider app receives each change of its request's state and when it happened, never who moved it. Who moved a request (the allocation, the driver, the rider or a named dispatcher) goes only to the allocation and the ops console, where the desk lead answers complaints and the dashboard counts.
- recommendation: A — The rider needs the state, not the mover, so sending names to riders' phones adds an exposure with no use. B sends a field nothing in candidate 1 reads, and C exposes staff names to riders.
- rests-on: CTR-03 sends the state, who moved it and when to the allocation, peela-rider-app and peela-console [observed: docs/prd/INIT-PEL-001/1.md, contracts]; the mover may be a named dispatcher [observed: docs/prd/INIT-PEL-001/1.md, nfr Observability]; while a dispatcher holds the request the rider is told a person at peela is finding them a driver [observed: Q4]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The rider app receives each state change and when, never who moved it; the allocation and the ops console receive who moved it, as now | No staff or driver identity reaches riders' phones beyond what the rider is already shown of their assigned driver; nothing new to declare | The rider app cannot tell a take-over by a dispatcher from offers running out (MSG-08 says the same either way) |
| **B** | The rider app receives the mover's role only (the allocation, a driver, the rider or a dispatcher), never a name | MSG-08 can say why a person has the request; still no names | A role field the rider app does not need today, sent to every rider's phone |
| **C** | The rider app receives who moved it, names included, and candidate 1 declares it as an exposure of dispatchers' names to riders (external) with its basis | Nothing withheld from the rider's own request record | Staff names on riders' phones with no use the PRD names; a new personal exposure to declare and defend |

- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — the rider app receives each change of its request's state and when it happened, never who moved it. Who moved a request (the allocation, the driver, the rider or a named dispatcher) goes only to the allocation and the ops console, where the desk lead answers complaints and the dashboard counts. Why: the rider needs the state, not the mover; staff names on riders' phones have no use.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: H1

## Q14 — What "the volume the desk handles" counts · round 2, 1 of 4

- question: Once the allocation places most requests, what does the success line "the desk handles the same volume or more with no extra dispatchers" count, and against what number today?
- scenario: Open question OPQ-05 (blocking, yours, kind success) holds the third success line, carried word for word from the outline. Requirement REQ-22 (the ops dashboard counts) and contract CTR-04 (counts to the ops dashboard) say "what that volume counts: OPQ-05", so the counted thing, its baseline and the dispatchers it is held against are not yet set. Today the desk tops out near 630 assignments an hour at peak with 9 dispatchers, against about 680 requests an hour. After launch most requests never reach the desk, so "the desk's volume" can be read as everything assigned at peak (by the allocation or a dispatcher) or only what dispatchers place themselves; the two readings pull opposite ways against the kill line (more than 20% of requests reaching needs a dispatcher, the state STA-05). Spec would otherwise guess how the third success line is read on the dashboard.
- example: The desk handles the same volume or more with no extra dispatchers: every request assigned at peak, by the allocation or by a dispatcher, counted per hour on the ops dashboard, is at least today's desk ceiling of about 630 an hour, with no more than today's 9 dispatchers on shift at each peak, over the four weeks after launch.
- recommendation: A — It reads the line as the throughput the job promises and holds it to a number you have today, which is stricter than today's actual assignments. B waits on a baseline nobody has yet, and C turns the line against your kill threshold.
- rests-on: the desk tops out near 630 assignments an hour at peak with 9 dispatchers, against about 680 requests an hour [observed: intake § Context, Today, in numbers]; 19% of peak requests are cancelled before assignment [observed: intake § Context, Today, in numbers]; the kill line is more than 20% of requests reaching needs a dispatcher over the first two weeks at peak [observed: outline Q8]; the dashboard counts are taken from the request records [observed: docs/prd/INIT-PEL-001/1.md, CTR-04]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The volume is every request assigned at peak, per hour, by the allocation or by a dispatcher; the line holds when it is at least today's desk ceiling of about 630 an hour with no more than today's 9 dispatchers on shift at each peak | Counts the throughput the job is about, from the request records the dashboard already counts from; today's number is known now; stricter than today's actual assignments (about 550 an hour once 19% cancel) | Counts the allocation's work as the desk's, so it says little about how the desk itself keeps up with what reaches it |
| **B** | As A, but held against the same count from the request records over the four peak weeks before launch, with no more than the dispatchers on shift then | Compares like with like, same season and demand | The baseline is not known until launch nears, and it is today's actual assignments, not the ceiling, so the bar is lower |
| **C** | The volume is only the requests a dispatcher assigns from needs a dispatcher, per dispatcher on shift per peak hour, against today's about 70 an hour per dispatcher | Shows whether the desk keeps pace with what reaches it | "The same or more" then rewards more requests reaching the desk, against the kill line of more than 20% reaching needs a dispatcher |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — the desk handles the same volume or more with no extra dispatchers: every request assigned at peak, by the allocation or by a dispatcher, counted per hour on the ops dashboard, is at least today's desk ceiling of about 630 an hour, with no more than today's 9 dispatchers on shift at each peak, over the four weeks after launch. Why: the line is about throughput without growing the desk; whether the desk keeps up with what reaches it is already watched by the kill line and the 2-minute overdue flag.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: OPQ-05

## Q15 — Where the limits count from when a request goes back to open after its driver dropped out · round 2, 2 of 4

- question: When the assigned driver goes offline or cancels before pickup and the request goes back to open, do the three-offer and 60 s limits start again from that moment, or keep counting from when the rider made the request?
- scenario: Open question OPQ-06 (blocking, yours, kind domain-state) holds requirements REQ-17 (the assigned driver goes offline before pickup) and REQ-18 (the assigned driver cancels before pickup): both say "allocation starts again (its limits as OPQ-06 settles)". The waiting bound of capability CAP-06 (after a driver accepted and before pickup) reads "counted from the moment OPQ-06 settles", and the state STA-02 (offered) moves to needs a dispatcher (domain state STA-05) "after three declined or unanswered offers or 60 s from the request". If the limits keep counting from the request, a driver who drops out more than 60 s after the request sends it straight to the desk without a single new offer. The rider has already been told their driver can no longer come and a new driver is being found (message MSG-16). Spec would otherwise guess how long that rider waits before a person sees the request.
- example: When the assigned driver goes offline or cancels before pickup, the request goes back to open and both limits start again from that moment: it goes to needs a dispatcher after three declined or unanswered offers, or 60 s from going back to open, whichever comes first. Time to assignment still counts from when the rider made the request.
- recommendation: A — A dropped ride is a new search for a new driver, and A gives it the same try every request gets while the rider is told one is being found. B sends a ride dropped after the first minute to the desk and inflates the kill count, and C sets numbers nobody has evidence for.
- rests-on: a request goes to needs a dispatcher after three declined or unanswered offers or 60 s from the request, an offer lasting 15 s [observed: Q1]; the rider whose driver dropped out sees MSG-16, that a new driver is being found and they can wait or cancel [observed: docs/prd/INIT-PEL-001/1.md, REQ-17]; the kill line is more than 20% of requests reaching needs a dispatcher over the first two weeks at peak [observed: outline Q8]; time to assignment counts from the request being made [observed: intake § Context, Time to assignment]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both limits start again when the request goes back to open: three declined or unanswered offers, or 60 s from that moment, whichever comes first, then needs a dispatcher; time to assignment still counts from the rider's request | The dropped ride gets a real try with new drivers, as MSG-16 tells the rider; the desk only sees it if allocation fails again | The rider's whole wait can be their first wait plus up to 60 s more before a person sees it |
| **B** | Both limits keep counting from when the rider made the request, so a request that comes back to open after 60 s goes straight to needs a dispatcher | The rider's wait before a person sees the request stays bounded at 60 s from the request, as for every other request | A ride dropped more than 60 s after the request lands on the desk with no new offer, adds desk work, counts toward the kill line of more than 20% reaching needs a dispatcher, and MSG-16's "a new driver is being found" is then the desk's work |
| **C** | The limits start again from the moment it goes back to open, but shorter: two declined or unanswered offers, or 30 s, whichever comes first | A dropped rider reaches a person sooner than in A, and still gets a new offer first | New numbers nobody has data on; two 15 s offers fill the 30 s, so one silent driver costs half the try |

- raiser: product-manager
- blocks: true
- kind: domain-state
- answer: A — when the assigned driver goes offline or cancels before pickup, the request goes back to open and both limits start again from that moment: it goes to needs a dispatcher after three declined or unanswered offers, or 60 s from going back to open, whichever comes first. Time to assignment still counts from when the rider made the request. Why: a dropped ride is a new search, and the rider has been told a new driver is being found.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: OPQ-06

## Q16 — Who can take over a held request whose holder does not act · round 2, 3 of 4

- question: When a dispatcher holds a request and does not offer it, and the 2-minute overdue flag fires, can anyone else take it over, and who?
- scenario: Message MSG-18 (the overdue flag) goes to the desk and the dispatch desk lead and "says to offer it to a driver now". But requirement REQ-13 (acting on a request another dispatcher holds) refuses everyone but the holder, and only the holder can put it back in the queue (requirement REQ-26). Nothing ends the request automatically (product decision PDC-18, readiness Q4). So a request held by a dispatcher who stepped away stays with nobody able to act on it while the rider waits, and the message tells the desk lead to do something they cannot do. That fails the user-facing row R16 (a message that presumes a permission the PRD lacks), the negative-paths row R4 (capability CAP-09 has no path for a holder who does not act) and the open-questions row R9 (spec would guess). Objective line OBJ-02 says "a dispatcher can take over or reassign any request". Who holds a request was decided in outline Q12 ("only the holder can offer it; another dispatcher who tries sees that it is held and by whom"). Options A and B let someone else take a held request, so the answer names `supersedes: outline Q12`: the outline is amended through reshape before candidate 1 is revised again. Option C keeps the outline and moves the take-over to a later phase.
- example: When the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead, may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before.
- recommendation: A — OBJ-02 is a must-hold line, so a held request nobody acts on needs someone who can take it, and A gives that power to one person only after the wait is overdue, keeping one holder at a time. B opens the race the holder rule was meant to stop, and C leaves the rider stuck and breaks OBJ-02.
- rests-on: a dispatcher can take over or reassign any request, and once a dispatcher holds it the system stops offering it [observed: outline objective, OBJ-02]; only the holder can offer a held request and another dispatcher who tries sees it is held and by whom [observed: outline Q12]; a request 2 minutes in needs a dispatcher with no assignment is flagged overdue to the desk and the dispatch desk lead, and nothing ends it automatically [observed: Q4]; the dispatch desk lead decides when the desk steps in [observed: outline Q4]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in, desk lead only: once the 2-minute overdue flag fires on a held request, the dispatch desk lead (only) may take it over; it is then held by the desk lead, who offers it to a driver; the dispatcher who held it sees a new message saying the desk lead has taken the request and they need do nothing more. MSG-18 tells the desk lead they can take it over, and tells the other dispatchers who holds it | OBJ-02 holds for every request; the narrowest new permission, one person, and only after the wait is already overdue; no two dispatchers race for one request | Changes outline Q12's holder rule (reshape before the next revise); one new act and one new message for the ops console; a held request waits on the desk lead being on shift |
| **B** | Bring in, any dispatcher: once the 2-minute overdue flag fires on a held request, any dispatcher on shift may take it over, as from the queue; the first holds it and the holder is told | The overdue request reaches whoever is free soonest | Changes outline Q12 (reshape); several dispatchers can try at once, so a second is refused with message MSG-13 (already held, by whom) again; weakens the one-holder rule you chose to stop two drivers being offered one ride |
| **C** | Later: in the first release only the holder acts; MSG-18 tells the other dispatchers and the desk lead who holds it and to ask that dispatcher to offer it now or put it back; a desk lead's take-over of a held request goes on the PRD's Later list | Keeps the outline's states; no reshape; no new permission to build | A held request whose holder has stepped away has no bound; the rider waits; OBJ-02's "any request" does not hold for held requests in the first release, so the candidate breaks a must-hold line |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — when the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead (or whoever is acting as desk lead on that shift), may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before. supersedes: outline Q12. I accept the reshape. Why: OBJ-02 must hold for every request, and one person after an overdue wait keeps one holder at a time.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: R16, R4, R9
- supersedes: outline Q12

## Q17 — How long the record of who moved each request is kept · round 2, 4 of 4

- question: The record of who moved each ride request (the allocation, the driver, the rider or a named dispatcher) and when: how long is it kept, and who can read it while it is?
- scenario: The nfr Observability line of candidate 1 says "every move of a request records its mover (the allocation, the driver, the rider or a named dispatcher) and when … so the desk lead can answer a complaint and the dashboard can count", and contract CTR-03 (a request's state changes) carries it to the allocation and the ops console only (product decision PDC-25, your Q13 answer). Answering a complaint happens after the ride, so the record is kept beyond the request, and it names drivers and dispatchers: personal data. Candidate 1 declares it as an exposure but not as a data flow, and nowhere says how long it is kept, so the data-flows row R7b fails. Keeping it is a one-way door (data kept), so it is yours. The per-driver record already has a cap: the base rule's window and never longer than 90 days until the council agrees the window (product decision PDC-05). The dashboard counts (contract CTR-04) need only counts, never names.
- example: Every move of a ride request records who moved it (the allocation, the driver, the rider or a named dispatcher) and when. The mover is kept for 90 days, readable by the allocation and the ops console (dispatchers on shift and the dispatch desk lead), never the rider app; after 90 days each move keeps its state and time without the mover. Basis: answering complaints and counting the measures.
- recommendation: B — It keeps the names exactly as long as the per-driver record a complaint is answered from, with a known end. A rests on a retention nobody here has checked, and C takes away the complaint the record exists for.
- rests-on: the per-driver record is kept for the base rule's window and never longer than 90 days until the council agrees the window [observed: outline Q5]; who moved a request goes only to the allocation and the ops console, never the rider app [observed: Q13]; every move records its mover so the desk lead can answer a complaint and the dashboard can count [observed: docs/prd/INIT-PEL-001/1.md, nfr Observability]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Kept with the ride request for as long as ride records are kept today, readable by the allocation and the ops console (dispatchers on shift and the desk lead) | One retention for the whole request; nothing new to expire | How long ride records are kept today is not in any paper this lane has read, so the length is unknown; dispatchers' and drivers' names may be kept far longer than a complaint needs |
| **B** | The mover is kept for 90 days, the same cap as the per-driver record, readable by the allocation and the ops console (dispatchers on shift and the desk lead); after 90 days each move keeps its state and time without the mover | A complaint about a take-over or a cancel can be answered for as long as the per-driver record can; names go after a known time; counts are unaffected | One more expiry to build and test; a complaint raised after 90 days cannot name who moved the request |
| **C** | The mover is not kept beyond the request: it is shown live in the ops console and used for the counts, then dropped when the request ends | The least personal data kept | After the ride, nobody can see which dispatcher took over or reassigned a request, so the desk lead cannot answer a complaint about a step-in, against what nfr Observability says the record is for |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: B — every move of a ride request records who moved it (the allocation, the driver, the rider or a named dispatcher) and when. The mover is kept for 90 days, readable by the allocation and the ops console (dispatchers on shift and the dispatch desk lead), never the rider app; after 90 days each move keeps its state and time without the mover. Basis: answering complaints and counting the measures. Why: a known end, matching the per-driver record a complaint is answered from.
- answered-by: owner
- round: 2
- applies-to: 1
- targets: R7b
