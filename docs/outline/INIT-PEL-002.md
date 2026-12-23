---
contract-version: "3"
skill: write-outline
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/peela-meta
role: product-manager
lane: pm
act: author
actor: claude-code
actor-type: agent
on-behalf-of: nikd10x
contributors: none
model: claude-opus-5-5
---

# Outline — INIT-PEL-002: every ride request gets a driver, at peak too

## job

A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (Q3). Allocating automatically with dispatchers able to step in is one way to do it; the shapes weighed are in § challenge (C3) and Q4.

**Problem and evidence (C11, settled by the brief).** At peak (08:00–10:30, 17:30–21:00) about 680 requests an hour arrive and the desk tops out near 630 assignments an hour, so the queue grows through every peak. The median wait for an assignment at peak is 3 min 40 s (90th percentile 9 min), and 19% of peak requests, about 780 a day, are cancelled before any driver is assigned. About 470 of those riders do not request again within 15 minutes: ₹22,500 a day, about ₹82 lakh a year in lost commission. Drivers hurt too: 44% (September survey, n = 412) say assignments are unfair or depend on the dispatcher, and 30-day churn is 8.5%. Source: the intake's context (Today, in numbers; Drivers; Finance for the money figures); status observed. **Today** a dispatcher picks a nearby online driver in the ops console and assigns the ride.

## actors

- **Rider** — requests a ride in the rider app and sees the allocated driver, as today.
- **Driver** — receives each allocation and may decline it without penalty in the first release (Q8), with 15 s to answer (Q14); is told "You can decline this ride without penalty" and, when a ride is no longer theirs, "This ride has gone to another driver. You're still in the queue." (Q17).
- **Dispatcher** — watches allocations in the ops console and takes over or reassigns (scope item SCP-03), only while on shift (Q20); sees each allocation's reason in plain terms while it is live, never a driver's history numbers or declines (Q6, Q25); every refusal or flag they see names what happened and the next step (Q18, Q26).
- **Head of operations and dispatch desk lead** — the only readers of the per-driver allocation history, for the base rule's review and drivers' complaints (Q5, Q19).

The rider is told while a driver is found as today, and "No driver is free near you right now. We're still looking — you can keep waiting or cancel." when none can be allocated (Q16).

Left out by the brief but affected (C4): the driver partner council (agrees the base rule; chair Ramesh Pawar), outside counsel (whether a duty to explain exists), and dispatchers whose work changes (redeployment not decided by ops).

## outcome

A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing. It serves FY 2027 objectives 1 (12,000 rides a day) and 2 (a second city without a second dispatch desk). Must hold OBJ-01: allocation follows the driver partner council's base rule for what is fair (Q3). The first release cannot ship without SCP-01, SCP-02 and SCP-03.

## non-goals

Fares, pricing and surge; pooled or scheduled rides; rider and driver ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch itself (all from the brief). Telling a driver why a ride was allocated is out unless counsel finds a duty to explain (Q2, Q11).

## success-measure

Counted in ops' peak report from the per-request timing record (Q5, Q10; kept 24 months, not-personal, Q19): at peak, over four weeks after launch, the median time to assignment is under 30 s; fewer than 6% of requests are cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. **Guardrail:** 30-day driver churn not above 8.5%, and no more than 44% of drivers say assignments are unfair, read in Anika Rao's driver pulse survey four weeks after launch (the regular survey runs quarterly).

## why-now

A national competitor launches in the city in April 2027, and riders compare pickup times first (brief). If nothing ships, harm is high: riders keep waiting 3 min 40 s at peak and about 470 rides a day are lost, and peela cannot reach 12,000 rides a day or open a second city without about 15 dispatchers per peak shift and a second desk.

## kill-assumption

Fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch (Q27, carried from readiness Q16, which supersedes Q10's kill): the shape's allocations are not trusted or not fast, so dispatchers are back in the loop at every peak. Only chosen takeovers count: the takeovers phase 1 sends to the desk by design (flagged: driver offline, cancelled before pickup, or no driver within 90 s) are recorded with their cause in the per-request timing record and left out of the count, so the kill measures distrust, not the work phase 1 sends to the desk (Q27). The brief's main claim (the desk cannot keep up at peak) is observed. Two outside facts the shape rests on are parked to the prd gate, brought by the PM (Q11): the council's base rule (if none is agreed, the shape goes back to the shape choice) and counsel's reading on a duty to explain (if a duty is found, telling a driver why moves into phase 1).

## states

The primary entity is the allocation of a ride request to a driver (Q8):

- **requested** — the rider has asked and no driver holds it; the rider moves it in, a decline returns it here, and so does a driver's silence after 15 s, which is not kept as a decline (Q14); the system or a dispatcher moves it out. When the base rule finds no driver, the system keeps trying for 90 s, then flags it to the desk for a dispatcher to take over (Q13). When automatic allocation cannot run, dispatchers assign new requests by hand, as today (Q15).
- **allocated** — one driver is given the ride by the base rule or by a dispatcher's reassign; pickup, a decline, the driver's silence or a takeover moves it out.
- **taken-over** — a dispatcher holds the request and assigns it by hand, including, in phase 1, a driver gone offline, a cancellation before pickup, or no driver within 90 s (each flagged to the desk), or a takeover a dispatcher chooses. A decline, takeover or reassign is accepted only from the driver who holds the allocation or a dispatcher on shift, and only for the state they saw (Q20).

Lifecycle (Q9): create **in** (SCP-01); change **in** (SCP-01 declines, SCP-03 dispatchers); retire **out** for phase 1 (cancellation before pickup by hand, phase 2); dependency lost **out** for phase 1 (driver offline by hand, phase 2).

## budget

12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch in the city (Q1).

## scope

Intent: every ride request gets a driver without a dispatcher, at peak too. In (phase 1): SCP-01, SCP-02, SCP-03. Out: the brief's six items and the driver-facing explanation unless counsel finds a duty. Later (phase 2, may flex): re-allocation after a driver goes offline or a cancellation before pickup; stopping allocation of a request the rider cancelled while it is still requested (Q12); fairness tuning beyond the base rule. Settled by Q2 and Q12.

## assumptions

The problem's evidence is observed. The two outside facts (the council's base rule, counsel's reading) are parked with the PM bringing them by the prd gate (§ kill-assumption; Q21, Q22). Two facts carried from readiness:

- Drivers' availability and last known location are known to the system when a request arrives — unchecked (none); carried to the impact map, where the tech lead checks it; if false, allocation needs a new source of driver availability (Q23).
- Drivers decline automatic allocations no more often than the 11% of dispatchers' calls they refuse today — assumed; an accepted risk, shown false if declines are above 11% of peak allocations over the four weeks after launch (Q24).

## adjacent

None. No live PRD exists in docs/prd. INIT-PEL-001 is an earlier run of this same brief and will not ship; it was not opened (Q7).

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q3 | one job, for the rider; fairness is must-hold OBJ-01 and its guardrail |
| C2 | settled | — | brief: "a competitor launches in the city in April 2027" |
| C3 | asked | Q4 | four shapes; the system allocates, dispatchers override |
| C4 | asked | Q5, Q6, Q16–Q19, Q25, Q26 | two data flows kept, with retention and basis (Q19); dispatchers see the reason in plain terms only, basis operating the driver partnership (Q25); messages carried from readiness |
| C5 | asked | Q7 | no live PRD; INIT-PEL-001 is an earlier run, not opened |
| C6 | asked | Q27, Q10, Q11, Q21–Q24 | kill at 20% chosen takeovers or 90 s (Q27 supersedes Q10's kill); council and counsel parked to the prd gate |
| C7 | asked | Q10 | the brief's three measures in ops' peak report; churn and pulse-survey guardrail |
| C8 | asked | Q8, Q13–Q15, Q20 | requested, allocated, taken-over; declines and 15 s silence return to requested; 90 s then the desk |
| C9 | asked | Q9, Q12 | create and change in; retire and dependency lost wait for phase 2; a cancel while requested waits too |
| C10 | asked | Q1 | 12 weeks |
| C11 | settled | — | brief: 19% cancelled at peak, about ₹82 lakh a year, hand assignment today |
| C12 | asked | Q2, Q12 | phase 1 SCP-01 to SCP-03; offline/cancel re-allocation, a cancel while requested, and tuning later |

## questions

### Q1 — Appetite for automatic driver allocation (round 1; targets: C10)

How many weeks is INIT-PEL-002 (every ride request gets a driver without a dispatcher, at peak too) worth to you, and by when?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | 8 weeks (2027-W01 to 2027-W08), by the end of February 2027 | About six weeks of live peaks before the competitor arrives | Leaves room for only one or two council meetings to agree what "fair" means |
| **B** | 12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch | Lands before the competitor; room for two or three council meetings | Little live time before the competitor arrives |
| **C** | 20 weeks (2027-W01 to 2027-W20), by mid-May 2027 | Most room for the fairness rule and the dispatcher override | Ships after the competitor launches, while riders compare pickup times first |

**Recommendation:** B — The 470 rides a day lost at peak (about ₹82 lakh a year) and a competitor arriving in April make the item worth a full quarter, and worth most if it is live before April. A leaves too few council meetings to agree what "fair" means; C lands after the competitor.

**Answer (owner):** "B. 12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch in the city."

### Q2 — Scope and phases (round 1; targets: C12)

Do the four in-scope items of INIT-PEL-002 ship in one phase, and does anything wait for a later phase?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | One phase: SCP-01 to SCP-04 ship together; later is empty; the six out items stay out | Everything the job needs ships at once, before the competitor | The fairness rule (SCP-02) has to be agreed with the council before launch, so the council's timing gates the release |
| **B** | Phase 1: SCP-01, SCP-03, SCP-04, allocating no less fairly than today; later: SCP-02, the council-agreed fairness rule | Phase 1 does not wait on the council | Changes how rides are given out before the council is consulted, against the policy ops agreed; drivers' top complaint stays |
| **C** | Phase 1: SCP-01 to SCP-04; later: telling a driver why each ride was allocated to them | Records the explanation work as known and deferred; phase 1 is still whole | If legal finds a duty to explain, the later item has to move into phase 1 |

**Recommendation:** A — The job needs all four items, and the agreed policy means the council is consulted before allocation changes anyway, so moving fairness later (B) saves no time and breaks the policy. C defers an item whose need rests on a legal reading nobody has asked for yet.

**Answer (owner):** "Phase 1 (first release must): scope item SCP-01, allocating a driver to each new ride request; scope item SCP-02, what "fair to drivers" means for allocation, as the council's base rule (ops agreed to consult the council before changing how rides are given out, so the base rule ships in phase 1); scope item SCP-03, dispatchers stepping in from the ops console (take over or reassign). Later (phase 2, may flex): scope item SCP-04, re-allocation when an allocated driver goes offline or the ride is cancelled before pickup (dispatchers handle these by hand meanwhile); fairness tuning beyond the council's base rule. Out: the six out items stay out. Telling a driver why a ride was allocated is not in this item unless counsel finds a duty to explain; counsel is being asked, and I'll bring the answer."

### Q3 — One job or two: riders' wait and drivers' fairness (round 2; targets: C1, OBJ-01)

Is "fair to drivers" a second job of INIT-PEL-002, or a rule the one job must keep?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | One job, for the rider, as worded above; the council's base rule for fairness is a rule every shape must keep, and "drivers must not feel it is less fair" is its guardrail | One outcome and one measure set; fairness can never be traded away by a shape | This item does not aim to raise "assignments are fair" above 70% (objective 3); that waits for the later fairness tuning |
| **B** | Two jobs kept together: the rider job above, and "a driver gets rides on terms the council agrees are fair", for the driver | Serves objectives 1 to 3 at once; fairness is counted as an outcome, not only guarded | Two outcomes to measure and a survey to count fairness, inside a 12-week appetite |
| **C** | Two jobs, split: this item does the rider job with the base rule as a must-keep rule; raising drivers' sense of fairness becomes its own initiative | Keeps this item small and the fairness work whole elsewhere | A second item to triage; the fairness tuning you put in this item's later phase moves out of it |

**Recommendation:** A — Your brief's intent is a single sentence about riders getting a driver, and it names fairness under "what must not get worse", which is a rule to keep and a guardrail, not a second outcome. B doubles what is measured in the same 12 weeks, and C moves out the fairness tuning you just placed in this item's later phase.

**Answer (owner):** "A. One job, for the rider: "a rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing". Must hold: allocation follows the driver partner council's base rule for what is fair. "Drivers must not feel it is less fair" is its guardrail."

### Q4 — Which shape gets every request a driver (round 2; targets: C3)

Which shape does INIT-PEL-002 take to get every ride request a driver, at peak too?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | The system allocates a driver to every request by the council's base rule; dispatchers watch and take over or reassign from the ops console | The only shape whose throughput does not grow with the desk; a second city needs no second desk | Drivers get rides from a rule, not a person: the council has to agree the rule before launch |
| **B** | The system proposes a driver for each request; a dispatcher confirms it in one click | A person still decides every ride; smaller change for drivers | Throughput still grows only with dispatchers, so 12,000 rides a day and a second city still need more desk |
| **C** | Each request is offered to nearby online drivers and the first to accept gets it | No desk in the loop; drivers choose | Rewards the driver who taps first and stands near demand, the opposite of the idle-wait complaint |
| **D** | No build: grow the desk | Nothing to build; drivers keep a person assigning | About 15 dispatchers per peak shift at 12,000 rides a day and a second desk for a second city; objective 2 fails |

**Recommendation:** A — Objectives 1 and 2 need allocation that scales without the desk, which only A and C give, and C works against drivers' top complaint (long idle waits while others got rides). B and D keep throughput tied to the number of dispatchers.

**Answer (owner):** "A. The system allocates a driver to every ride request by the council's base rule. Dispatchers watch allocations and take over or reassign from the ops console."

### Q5 — Records the allocation keeps (round 2; targets: C4)

Which records beyond the ride request itself does INIT-PEL-002 keep: a per-driver allocation history, a per-request timing record, or both?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Keep both D1 and D2 | The base rule can weigh idle time over a shift, and success is counted per request | Ops holds a per-driver history it does not hold today, which the council will want to see the rules for |
| **B** | Keep D2 only; the base rule uses only what is true now (time since a driver's last ride, distance) | No per-driver history is kept | The rule cannot see who waited longest across a shift, the top complaint |
| **C** | Keep D1 only; success is counted from the rides' own records | Only the record fairness needs is new | Success is counted only if the rides' records already hold the allocation time, which nobody has checked |

**Recommendation:** A — Drivers' top complaint is long idle waits while others got rides, which a rule can weigh only with a history, and your success measure counts time to allocation per request at peak. B leaves the complaint unseen; C leaves the count on an unchecked record.

**Answer (owner):** "A, with one restriction. Keep both records: D2, the per-request timing record, visible to ops in the peak report. D1, the per-driver allocation history (rides allocated, idle time, declines), readable only by the head of operations and the dispatch desk lead, to apply the base rule's review and to answer a driver's complaint. Never by dispatchers on shift: a decline must not turn into an informal penalty."

### Q6 — What dispatchers see of an allocation (round 2; targets: C4)

What does a dispatcher see in the ops console about an allocation the system made?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Dispatchers see each allocation (ride, driver) and its reason: the driver's idle time and distance under the base rule | They can see a bad allocation and step in for a reason | Shows each driver's idle history to dispatchers, who drivers already say pick favourites |
| **B** | Dispatchers see each allocation (ride, driver) without its reason | Least shown; drivers' history stays in ops' records | Dispatchers step in on a hunch, not on the rule's reason |
| **C** | As A, and each driver also sees the reason for their own allocations | Same reason seen on both sides | It is the explanation you kept out pending counsel |

**Recommendation:** A — Stepping in is only useful when the dispatcher can see why the rule chose a driver, and the reason is the council's agreed rule, not a dispatcher's choice. C reopens the explanation you kept out pending counsel.

**Answer (owner):** "Dispatchers see each allocation (ride, driver) and the rule's reason in plain terms, e.g. "longest-waiting nearby driver". They do not see the driver's history numbers or declines. Drivers don't see the reason (that's out unless counsel finds a duty)."

### Q7 — INIT-PEL-001, the other initiative on allocation (round 2; targets: C5)

How does the outline treat INIT-PEL-001, which has a PRD candidate on its own branch?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | INIT-PEL-001 is an earlier run of this brief: not opened; adjacent is "none" | Nothing borrowed from another run; this item stands on your answers alone | If INIT-PEL-001 ships too, two items change how rides are given out with no conflict named |
| **B** | INIT-PEL-001 is a rival in flight: I open its candidate only to quote the lines that conflict, and you accept each line's effect in a later question | Conflicts are named before the prd gate | One more question, and its candidate's choices sit in front of this item |

**Recommendation:** B — Two items changing how rides are given out in the same programme collide unless the conflict is named, and B names it at the cost of one question. A is right only if INIT-PEL-001 will not ship, which you know and the files do not say.

**Answer (owner):** "A. INIT-PEL-001 is an earlier run of this same brief and will not ship. Don't open it; adjacent is none."

### Q8 — States of a ride request, and drivers declining (round 3; targets: C8)

What states does a ride request pass through from request to pickup, and what happens when an allocated driver declines?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | A driver may decline; the request goes back to requested and the system allocates the next driver by the base rule; the decline is kept in the per-driver history for the base rule's review only | Keeps the freedom drivers have today; a decline costs the rider seconds, not a desk call | What "declines too often" means is left to the council's base rule |
| **B** | A driver may not decline an allocation: allocated means the driver takes the ride | Every allocation sticks; fastest for riders | Takes away a freedom drivers have today, a change the council must agree before launch |
| **C** | A driver may decline; the request goes to a dispatcher, who takes it over by hand | A person handles each decline | At 11% of about 680 peak requests an hour, about 75 an hour return to the desk |

**Recommendation:** A — It keeps the freedom drivers have today, so the council is not asked to accept a new duty, and it keeps declines off the desk. B changes drivers' terms before the council has spoken; C sends about 75 requests an hour back to dispatchers at peak.

**Answer (owner):** "A. A driver may decline with no penalty in the first release. The request returns to requested, and the system allocates the next driver by the base rule. The decline is kept only for the base rule's review."

### Q9 — Lifecycle of an allocation, stage by stage (round 3; targets: C9)

Which stages of an allocation's life does phase 1 of INIT-PEL-002 handle, stage by stage?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Create in (scope item SCP-01); change in (scope item SCP-01 for declines, scope item SCP-03 for dispatchers); retire out and dependency lost out for phase 1, a dispatcher by hand, waiting for phase 2 | Exactly the phases you set in Q2 | Until phase 2 a driver whose ride was cancelled waits for a dispatcher to free them |
| **B** | As A, but retire in: when a rider cancels before pickup, the driver is freed and counted as waiting again by the base rule | Drivers' waiting time stays true for the base rule without a desk call | Pulls part of a phase 2 item into phase 1, inside the same 12 weeks |
| **C** | As A, but dependency lost in: when the allocated driver goes offline, the system allocates the next driver by the base rule | Riders whose driver vanishes are not left for the desk at peak | Pulls the other phase 2 item into phase 1, inside the same 12 weeks |

**Recommendation:** A — It is the phasing you chose in Q2, and dispatchers already handle cancellations and offline drivers by hand today. B and C each pull a phase 2 item forward inside the same appetite.

**Answer (owner):** "A. Create is in (scope item SCP-01). Change is in (scope item SCP-01 for declines, scope item SCP-03 for dispatchers). Retire and dependency lost are out of phase 1: a dispatcher handles them by hand until phase 2."

### Q10 — Success, guardrail and kill numbers (round 3; targets: C6, C7)

What numbers count INIT-PEL-002 as a success, guard drivers' fairness, and kill the shape?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Success as your brief, counted in ops' peak report; guardrail: 30-day churn not above 8.5% and the share saying "unfair" not above 44% in a driver survey in the four weeks; kill: dispatchers take over more than 20% of peak allocations, or the peak median is above 90 s, in the four weeks | Every number starts from today's measured value; the kill catches allocations dispatchers do not trust | Needs a driver survey inside the four weeks |
| **B** | As A, but the kill at more than 10% of peak allocations taken over | Catches distrust of the rule sooner | A launch-week spike of takeovers may kill a shape that would settle |
| **C** | As A, but the guardrail is churn only (not above 8.5%); no survey | No survey to run | "Feel less fair" is not counted, only its late effect on churn |

**Recommendation:** A — Success is your brief's own numbers, and the guardrail and kill start from today's measured values, so none is invented. B kills on launch noise; C counts fairness only once drivers have already left.

**Answer (owner):** "A. Success as my brief, counted in ops' peak report. Guardrail: 30-day churn not above 8.5%, and no more than 44% of drivers say assignments are unfair. The fairness read is Anika Rao's driver pulse survey four weeks after launch (the regular driver survey runs quarterly). Kill: dispatchers take over more than 20% of peak allocations, or the peak median is above 90 s, in the four weeks. These are my numbers."

Its kill is superseded by Q27 (carried from readiness Q16): only takeovers a dispatcher chooses count; 20% and 90 s stay. Success and the guardrail stand as answered here.

### Q11 — The council's base rule and counsel's reading, by when (round 3; targets: C6)

By when do the driver partner council's base rule and counsel's reading come back, and what happens if either says no?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Both by the prd gate: you bring the council's base rule and counsel's reading; if the council agrees no base rule, the shape goes back to the shape choice; if counsel finds a duty, telling a driver why moves into phase 1 | The PRD is signed on both answers, not a guess | The prd gate waits on the council's monthly meeting and on counsel |
| **B** | The council's base rule by the prd gate, counsel's reading by the start of the build; same consequences if no | The prd gate waits only on the council | If counsel finds a duty after the PRD is signed, the signed scope changes |

**Recommendation:** A — The shape rests on the council's rule and the first phase's scope rests on counsel's reading, so signing the PRD before either answer signs it on a guess. B saves time only if counsel finds no duty.

**Answer (owner):** "A. Both by the prd gate. I bring the council's base rule (from the chair, Ramesh Pawar; I've asked for the January council agenda) and counsel's reading (sent the question today). If the council agrees no base rule, the shape goes back to the shape choice. If counsel finds a duty, telling a driver why moves into phase 1."

### Carried from readiness (reshape)

`/run-readiness` sent candidate 2 back (`reshape`): readiness Q16 supersedes Q10's kill. Every answered readiness question is carried below with its answer, never asked again (`carried_from` in the manifest). Inside the carried texts, "outline Qn" is this outline's question and a bare "Qn" is the readiness question it names (readiness Qn is carried here as Q(n+11)).

### Q12 — carried from readiness Q1 (targets: C12, C9)

When a rider cancels a request that is still in state STA-01 (requested), before any driver holds it, does phase 1 stop allocating it (bring-in), wait for phase 2 (later), or leave it out of this item (cut)?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Bring-in: in phase 1 the system stops allocating a request the rider cancelled while it is still requested; no driver is told of it | No driver is sent to a cancelled ride; nothing reaches the desk | Changes what the outline decided (retire out of phase 1, Q9; the movers of requested, Q8): the outline is amended first (reshape), and phase 1 grows inside the 12 weeks |
| **B** | Later: it joins the Later list with re-allocation; in phase 1 a request cancelled while still requested is handled like any cancellation before pickup — if a driver gets it, the ride is flagged to a dispatcher (REQ-14, MSG-09), who frees the driver by hand | Keeps the outline's phasing (Q2, Q9) as decided; no reshape | A driver can be told of a ride the rider already cancelled until a dispatcher frees them; those flags add to the desk's peak volume |
| **C** | Cut: not this item; nothing in phase 1 handles it | Smallest phase 1 | A driver allocated to a cancelled ride is never freed by anyone, which works against the drivers' guardrail and the base rule's idle-time record |

**Recommendation:** B — The job is the rider getting a driver, and a rider who cancelled no longer needs one, so the job does not fail without it; B keeps the phasing you set in the outline and gives the case a by-hand path. A needs the outline amended before the candidate can carry it, and C leaves drivers stranded.

**Answer (owner):** "B — Later: stopping allocation of a request the rider cancelled while it is still requested joins the Later list with re-allocation. In phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher (MSG-09), who frees them by hand. The job doesn't fail without it, and I keep the outline's phasing (no reshape)."

### Q13 — carried from readiness Q2 (targets: C8)

When the council's base rule finds no driver for a request, how long does the system keep trying, and what happens then?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | The system keeps trying by the base rule for 90 s; then the request is flagged to the desk for a dispatcher to take over, and the rider keeps seeing that a driver is being found | No rider is dropped; the bound matches the kill line; a dispatcher can still find a driver by hand | Each flagged request adds to the desk's peak volume |
| **B** | The system keeps trying for 90 s; then the request ends and the rider is told no driver is free and to request again | Nothing reaches the desk; the rider knows where they stand at once | A rider who could have been served by hand is turned away, which counts against the share cancelled before assignment |
| **C** | The system keeps trying until the rider cancels; no bound and no desk flag | Simplest; a driver nearby may come online | The wait has no bound (fails the waiting rule), and riders who wait longest are the ones who cancel today |

**Recommendation:** A — It gives the wait a duration that matches your 90 s kill line and keeps the rider in the queue with a person as the fallback, which SCP-03 already provides. B turns riders away that the desk could serve; C has no bound at all.

**Answer (owner):** "A — The system keeps trying for 90 s, then flags the request to the desk; the rider keeps seeing that a driver is being found."

### Q14 — carried from readiness Q3 (targets: C8)

How long does an allocated driver have to take or decline a ride, and what does silence mean?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | 15 s; silence returns the request to domain state STA-01 (requested) and is not kept as a decline | A rider loses at most 15 s to a silent driver; a lost signal never counts against a driver | A driver who ignores rides is not seen in the history |
| **B** | 15 s; silence returns the request to requested and is kept as a decline in the per-driver history | The base rule's review sees drivers who ignore rides | A driver out of signal is recorded as declining, the informal penalty your Q5 answer rules out |
| **C** | 30 s; silence returns the request to requested and is not kept as a decline | More time for a driver to see the ride | One silent driver alone uses up the whole 30 s median target |

**Recommendation:** A — 15 s keeps a silent driver well inside the 30 s median target, and not recording silence keeps a lost signal from becoming the penalty you ruled out. B records what may be no choice at all; C spends the whole target on one driver.

**Answer (owner):** "A — 15 s; silence returns the request to requested and is not kept as a decline."

### Q15 — carried from readiness Q4 (targets: C8)

When automatic allocation cannot run (it is down, or cannot read drivers' availability), how are new requests assigned?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Dispatchers assign new requests by hand in the ops console, as today, until allocation runs again; requests already allocated stay with their driver | Riders still get drivers; it is the desk's current work, so nothing new is learned under pressure | At peak the queue grows as it does today while allocation is down |
| **B** | New requests wait in requested until allocation runs again; the rider keeps seeing that a driver is being found | No desk load; one path for every request | A long outage leaves every rider waiting with no bound, against the waiting rule |
| **C** | Dispatchers assign by hand only the requests older than the no-driver bound (Q2's answer); the rest wait for allocation | The desk handles only the oldest | Two rules at once while the system is down, and a short outage still waits |

**Recommendation:** A — The desk already assigns every ride by hand, so it is a fallback that works on day one and matches the rollback line. B leaves riders with an unbounded wait; C adds a second rule exactly when things are failing.

**Answer (owner):** "A — Dispatchers assign by hand, as today, until allocation runs again; requests already allocated stay with their driver."

### Q16 — carried from readiness Q5 (targets: C4)

What does the rider see while a driver is being found, and when no driver can be allocated?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | MSG-01: the rider app's waiting view as today; MSG-03: "No driver is free near you right now. We're still looking — you can keep waiting or cancel." | Tells the rider what happened and both next steps; the app's waiting view does not change | The rider keeps waiting with no time given |
| **B** | As A, and MSG-03 also says how long the search goes on: "No driver is free near you right now. We'll keep looking for up to 90 seconds — you can keep waiting or cancel." | The rider knows the wait is bounded | Ties the words to the bound; a bound changed later changes the copy too |
| **C** | MSG-01 as today; no MSG-03 — the rider sees the waiting view until a driver is allocated | No new copy | A rider with nobody nearby is told nothing, the wait-with-nothing-said that fails the message rule |

**Recommendation:** A — It says what happened and gives both next steps without promising a time the desk may need to exceed. B binds the words to a bound you may tune; C leaves the rider who waits longest with nothing said.

**Answer (owner):** "A — MSG-01: the rider app's waiting view as today; MSG-03: "No driver is free near you right now. We're still looking — you can keep waiting or cancel.""

### Q17 — carried from readiness Q6 (targets: C4)

What does the driver see when a ride is allocated to them, and when it is no longer theirs?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | MSG-04: the pickup and "You can decline this ride without penalty"; MSG-05: "This ride has gone to another driver. You're still in the queue." | Says the no-penalty rule at the moment it matters, and that the driver keeps their place | MSG-05 reads the same whether the driver declined or a dispatcher took the ride |
| **B** | As A, but MSG-05 names why: "You declined this ride", "The time to answer ran out" or "A dispatcher has reassigned this ride", each with "You're still in the queue." | The driver knows what happened each time | Three texts; "a dispatcher has reassigned" may read as a dispatcher's pick, the complaint 44% of drivers make |
| **C** | MSG-04: the pickup only, no line about declining; MSG-05 as A | Shortest allocation screen | Drivers are not told the no-penalty rule, so declines may feel risky and the council's terms are not visible |

**Recommendation:** A — It states the no-penalty rule where the driver decides and tells them they keep their place, which is what they need next. B names dispatchers on the screen drivers already distrust; C hides the rule you chose in Q8.

**Answer (owner):** "A — MSG-04: the pickup and "You can decline this ride without penalty"; MSG-05: "This ride has gone to another driver. You're still in the queue.""

### Q18 — carried from readiness Q7 (targets: C4)

What do dispatchers see when a reassign is refused, an action is stale, a ride needs a dispatcher, allocation is paused, or the driver history is refused?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand | Every refusal and flag gives the dispatcher their next move | Five wording rules for spec to turn into words |
| **B** | As A for MSG-07, MSG-09 and MSG-11; MSG-08 and MSG-10 say only what happened (who holds it; who may read it) | Shorter texts | A refusal with no next step fails the message rule; a dispatcher refused the history may keep trying |
| **C** | As A, and MSG-11 also tells dispatchers when allocation is running again | The desk knows when to stop assigning by hand | Adds a sixth message, a "resumed" notice, to the console |

**Recommendation:** A — Every message names what happened and the next step, which is what dispatchers need to act inside a peak. B leaves two refusals with no next step; C adds a notice the fallback in Q4 does not need to work.

**Answer (owner):** "A — Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand"

### Q19 — carried from readiness Q8 (targets: C4)

How long are the per-driver allocation history and the per-request timing record kept, on what basis, and does the timing record also hold takeovers so the kill can be counted?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Both: history kept 12 months, basis operating the driver partnership, for the base rule's review and drivers' complaints; timing record kept 24 months, basis not-personal (no rider or driver named), and it holds takeovers | Both records settled; the kill and success are both counted; a year of history covers a complaint about any season | Ops holds a year of each driver's declines and idle time |
| **B** | Timing record as A (24 months, not-personal, with takeovers); history kept 3 months, basis operating the driver partnership | Holds the least about each driver; the kill is still counted | A complaint or a base-rule review older than 3 months has no record to check |
| **C** | Timing record as A; the history's retention and basis wait for the council's base rule, which you bring with assumption ASM-01 | The council sees the rules for the record that is about drivers before it is fixed | The history's terms stay open until the council answers, so the paper cannot hand over before then |

**Recommendation:** A — It settles both records now, puts takeovers where the kill is counted, and keeps the history long enough to answer a complaint or review a season. B is too short for a review; C holds the paper on a second outside answer for terms you can set yourself.

**Answer (owner):** "A — History kept 12 months, basis operating the driver partnership. Timing record kept 24 months, not-personal, and it holds takeovers."

### Q20 — carried from readiness Q9 (targets: C8)

How are a driver's decline and a dispatcher's takeover or reassign made safe before they change a request?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing | One rule covers both inputs and matches REQ-08 and REQ-13 | A dispatcher off shift who sees a problem cannot act |
| **B** | As A, and every accepted decline and dispatcher action is also kept with who made it and when | The base rule's review and a complaint can see who changed a request | A new record of dispatchers' actions: a data flow with its own retention and basis to decide |
| **C** | As A, but any dispatcher account may act, on shift or not | The desk lead can step in from home | Widens who can change a ride beyond the people working the peak |

**Recommendation:** A — It is the rule REQ-08 and REQ-13 already need, stated once for both inputs. B adds a record whose terms nobody has decided; C widens who can change a ride.

**Answer (owner):** "A — Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing. (The security engineer's call: Vikram Iyer, security engineer, confirmed A to the PM by message on 2026-12-23; brought by the PM.)"

### Q21 — carried from readiness Q10 (targets: C6)

Has the driver partner council agreed a base rule for automatic allocation, and if not yet, who brings its answer and by when?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Confirmed: the council has agreed a base rule, and you bring its words (declared by the council) | The shape and REQ-02 stand as written; the rule's words go into the PRD | Only true if the council has met on it; it has not been consulted yet |
| **B** | Refuted: the council will not agree a base rule for automatic allocation | Known now, before more work is spent on this shape | The shape goes back to the shape choice: reshape, through the outline |
| **C** | Open — you bring the council's answer from its January meeting, by the prd gate; it waits in the decision packet and does not hold this loop | The paper goes on while the council meets, as you set in Q11 | If the council says no at the gate, the work done after this round on this shape is reshaped |

**Recommendation:** C — The council has not been consulted and next meets in January, so the answer cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need an answer the council has not given yet.

**Answer (owner):** "C — ASM-01 stays open. I bring the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if no base rule, the shape goes back to the shape choice."

### Q22 — carried from readiness Q11 (targets: C6)

Has outside counsel said whether automated allocation creates a legal duty to explain an allocation to a driver, and if not yet, who brings the reading and by when?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Confirmed: counsel finds no duty to explain (declared by outside counsel) | The explanation stays out; phase 1 stands as written | Only true if counsel has answered |
| **B** | Refuted: counsel finds a duty to explain an allocation to a driver | Known now: telling a driver why moves into phase 1 before more is built | Phase 1 grows inside the same 12 weeks: a new capability, its requirements and the driver's message |
| **C** | Open — you bring counsel's reading by the prd gate; it waits in the decision packet and does not hold this loop | The paper goes on while counsel reads, as you set in Q11 | If counsel finds a duty at the gate, phase 1's scope changes late |

**Recommendation:** C — Counsel was sent the question only when the outline was written, so its reading cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need a reading counsel has not given yet.

**Answer (owner):** "C — ASM-02 stays open. I bring counsel's reading by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1."

### Q23 — carried from readiness Q12 (targets: C6)

Are drivers' availability and last known location known to the system when a request arrives, so the base rule can pick a driver?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Confirmed: the tech lead has checked the code and both are known at request time | Settled now; the impact map starts from it | Nobody has read the code yet, so this needs the tech lead's check before it can be chosen |
| **B** | Refuted: the tech lead has checked and one of them is not known at request time | The extra work is known before the PRD is signed | Allocation needs a new source of driver availability inside the 12 weeks |
| **C** | Carried to the impact map: the tech lead checks it there; if it is false, allocation needs a new source of driver availability, more work in the 12 weeks | No wait in this lane; checked by the role that reads the code | If false, the work grows after the PRD is signed |

**Recommendation:** C — No decision of this lane rests on it, and the impact map is the first lane that reads the code, so carrying it puts the check with the tech lead without holding the PRD. A and B need a code check nobody in this lane can make.

**Answer (owner):** "C — Carried to the impact map; the tech lead checks it there."

### Q24 — carried from readiness Q13 (targets: C6)

Do you go on knowing that drivers may decline automatic allocations more often than the 11% of dispatchers' calls they refuse today, and how will it show?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Accepted risk: go on without a check; it shows false if declines are above 11% of peak allocations in the per-driver history over the four weeks after launch | No delay; the signal is read from a record phase 1 keeps | If drivers decline far more, riders wait longer and the kill may trip in the first four weeks |
| **B** | Refuted: you already know drivers will decline automatic allocations more than dispatchers' calls | The shape plans for it now | Declines need a limit, which only the council's base rule (assumption ASM-01) can set, so REQ-06 and REQ-09 change and the no-penalty first release is reopened |

**Recommendation:** A — It is a bet on drivers' behaviour that only live peaks settle, and the per-driver history already counts declines, so the signal costs nothing extra. B reopens the no-penalty rule you chose in Q8 on a belief no data supports yet.

**Answer (owner):** "A — Accepted risk, checked at release: false if declines are above 11% of peak allocations over the four weeks after launch."

### Q25 — carried from readiness Q14 (targets: C4)

On what basis do dispatchers on shift see each allocation (ride, driver) and the base rule's reason in plain terms?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Basis: operating the driver partnership, the same basis as the per-driver history; shown only to dispatchers on shift, only while the allocation is live | One basis for everything about drivers; matches who sees it and why (stepping in) | Ties the exposure to the history's basis, so a change to one is a change to both |
| **B** | Basis: the driver's consent, asked when the driver goes online | The driver chooses whether dispatchers see the reason | A new consent step in the driver's surface that phase 1 does not have: new scope, and a driver who says no cannot be stepped in for |

**Recommendation:** A — Dispatchers see it only to step in on a live ride, which is the partnership's operation, and it uses the basis you set for the drivers' records. B adds a consent surface phase 1 does not have.

**Answer (owner):** "A — Basis operating the driver partnership; shown only to dispatchers on shift while the allocation is live."

### Q26 — carried from readiness Q15 (targets: C4)

What does message MSG-12 tell a person whose takeover or reassign is refused because they are not a dispatcher on shift?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift | Names what happened and a next step anyone refused can take, like the other dispatcher messages, message MSG-07 through message MSG-11; presumes no new surface | Does not name who is on shift, so the person finds them on the desk |
| **B** | As A, and MSG-12 also names the dispatchers on shift now | The person knows whom to ask at once | Presumes the console knows and shows who is on shift by name, a surface the candidate does not have: new scope hidden in a message |
| **C** | MSG-12 says the action was refused because they are not on shift, and to start their shift before acting | An off-shift dispatcher can act themselves | Presumes a "start shift" action the candidate does not define, and gives the desk lead and head of operations no next step |

**Recommendation:** A — It is the candidate's own default and follows the same rule as the other dispatcher messages (message MSG-07 through message MSG-11), what happened and the next step, with a step every refused person can take. B and C each presume a console surface (a shift roster, a start-shift action) the candidate does not have.

**Answer (owner):** "A — MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift."

### Q27 — carried from readiness Q16 (targets: C6, C4)

Does the kill line count every takeover in the per-request timing record, or only the takeovers a dispatcher chooses?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Rival: the per-request timing record also holds why each takeover happened: flagged (driver offline, cancelled before pickup, or no driver within 90 s, message MSG-09) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations. The numbers stay 20% and 90 s. | The kill counts only what it is meant to: dispatchers not trusting the system's allocations. It holds whatever the forced rate turns out to be, and the phasing stays as you set it (Q2, Q9) | One more field in the timing record, and candidate 2 goes through readiness and the comparison with candidate 1 |
| **B** | Rival: re-allocation when an allocated driver goes offline or the ride is cancelled before pickup comes into phase 1 (the may-flex item, was scope item SCP-04), so those rides are never taken over by hand. The kill stays as written | Removes the forced takeovers from the kill and from the desk, which also serves the second city | Reopens the phasing you set in Q2 and Q9 (decisions PDC-02, PDC-09, PDC-12), and adds work inside the same 12 weeks |
| **C** | No rival on this point: the kill counts every takeover, as candidate 1 has it. You read the 20% knowing it includes the forced cases | No change. Candidate 2 is the no-rival record | The kill's signal stays mixed. If forced takeovers are common at peak, the kill may fire on a trusted system or miss distrust |

**Recommendation:** A — It makes the kill measure what you set it to catch, without moving any phase 2 work forward, and it stays right whatever the forced rate is. B costs scope inside the 12 weeks that you already declined in Q9. C leaves the kill counting rides that phase 1 sends to the desk by design.

**Answer (owner):** "A. The per-request timing record holds each takeover's cause: flagged (driver offline, cancelled before pickup, or no driver within 90 s) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations; 20% and 90 s stay. The kill should measure distrust, not the work phase 1 sends to the desk by design."

## manifest

```json
{
  "id": "INIT-PEL-002",
  "status": "complete",
  "read": [
    "brief",
    ".prayog/programme.json",
    ".prayog/service-catalog-drivestream-lab.yaml"
  ],
  "jobs": [
    {
      "name": "rider-gets-a-driver-at-peak",
      "actor": "rider"
    }
  ],
  "objective": {
    "outcome": "a rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing",
    "measure": "at peak, over four weeks after launch: median time to assignment, share of requests cancelled before assignment, and desk volume per dispatcher, counted in ops' peak report",
    "must_hold": [
      {
        "id": "OBJ-01",
        "line": "allocation follows the driver partner council's base rule for what is fair"
      }
    ],
    "first_release_must": [
      "SCP-01",
      "SCP-02",
      "SCP-03"
    ],
    "may_flex": [
      "re-allocation when an allocated driver goes offline or the ride is cancelled before pickup (was SCP-04)",
      "fairness tuning beyond the council's base rule"
    ],
    "serves": {
      "programme": "Grow completed rides from 7,600 to 12,000 a day by December 2027 in this city; launch a second city by Q3 2027 without building a second dispatch desk",
      "jobs": [
        "rider-gets-a-driver-at-peak"
      ]
    }
  },
  "shapes": [
    {
      "name": "system-allocates-dispatchers-override",
      "jobs": [
        "rider-gets-a-driver-at-peak"
      ],
      "verdict": "chosen",
      "q": "Q4",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03"
      ]
    },
    {
      "name": "system-proposes-dispatcher-confirms",
      "jobs": [
        "rider-gets-a-driver-at-peak"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "offer-to-nearby-drivers-first-accepts",
      "jobs": [
        "rider-gets-a-driver-at-peak"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "no-build",
      "jobs": [],
      "verdict": "not-chosen"
    }
  ],
  "adjacent": [],
  "exposures": [
    {
      "what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\", only while the allocation is live; never the driver's history numbers or declines; basis: operating the driver partnership",
      "who": "dispatchers on shift, in the ops console",
      "q": "Q25"
    }
  ],
  "data_flows": [
    {
      "data": "per-driver allocation history: rides allocated, idle time between rides, rides declined (not silence); kept 12 months, basis operating the driver partnership",
      "to": "ops' allocation records",
      "who_can_see": "the head of operations and the dispatch desk lead only; never dispatchers on shift",
      "q": "Q19"
    },
    {
      "data": "per-request timing record: requested, allocated, taken over with its cause (flagged: driver offline, cancelled before pickup, or no driver within 90 s; or chosen by a dispatcher), cancelled before allocation, with times; kept 24 months, not-personal (no rider or driver named)",
      "to": "ops' peak report",
      "who_can_see": "ops",
      "q": "Q27"
    }
  ],
  "problem": {
    "frequency": "19% of peak requests, about 780 a day, are cancelled before any driver is assigned; median wait for an assignment at peak is 3 min 40 s",
    "cost": "about 470 lost rides a day, ₹22,500 a day, about ₹82 lakh a year in commission to peela; drivers: 44% say assignments are unfair or depend on the dispatcher, 30-day churn 8.5%",
    "source": "intake § Context, Today, in numbers and Drivers (Finance for revenue and cost figures; September driver survey, n = 412)",
    "evidence": "observed",
    "workaround": "a dispatcher picks a nearby online driver in the ops console and assigns the ride; the desk tops out near 630 an hour against about 680 peak requests",
    "settled_by": "brief"
  },
  "why_now": {
    "trigger": "a national competitor launches in the city in April 2027",
    "settled_by": "brief"
  },
  "budget": {
    "weeks": 12,
    "calendar": "2027-W01–2027-W12",
    "by": "the competitor's April 2027 launch in the city",
    "q": "Q1"
  },
  "scope": {
    "intent": "every ride request gets a driver without a dispatcher, at peak too",
    "q": "Q2",
    "in": [
      {
        "id": "SCP-01",
        "what": "allocating a driver to each new ride request",
        "settled_by": "brief"
      },
      {
        "id": "SCP-02",
        "what": "what \"fair to drivers\" means for allocation, as the driver partner council's base rule",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-03",
        "what": "dispatchers stepping in from the ops console (take over or reassign)",
        "settled_by": "brief"
      }
    ],
    "out": [
      {
        "what": "fares, pricing and surge",
        "why": "not how a driver is allocated",
        "settled_by": "brief"
      },
      {
        "what": "pooled or scheduled rides",
        "why": "peela runs neither; the job is the on-demand request",
        "settled_by": "brief"
      },
      {
        "what": "rider and driver ratings",
        "why": "not needed to allocate a driver",
        "settled_by": "brief"
      },
      {
        "what": "navigation and ETAs",
        "why": "after allocation, not part of it",
        "settled_by": "brief"
      },
      {
        "what": "driver onboarding and payouts",
        "why": "not part of allocating a ride",
        "settled_by": "brief"
      },
      {
        "what": "the second city's launch itself",
        "why": "this item makes allocation scale; the launch is its own work",
        "settled_by": "brief"
      },
      {
        "what": "telling a driver why a ride was allocated to them",
        "why": "out unless outside counsel finds a duty to explain; then it moves into phase 1",
        "settled_by": "Q2"
      }
    ],
    "later": [
      {
        "what": "re-allocation when an allocated driver goes offline or the ride is cancelled before pickup (was SCP-04)",
        "why": "dispatchers handle these by hand meanwhile; phase 1 ships without it",
        "settled_by": "Q2"
      },
      {
        "what": "stopping allocation of a request the rider cancelled while it is still requested",
        "why": "the job does not fail without it; in phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher, who frees them by hand",
        "settled_by": "Q12"
      },
      {
        "what": "fairness tuning beyond the council's base rule",
        "why": "phase 1 ships the council's base rule; tuning follows real use",
        "settled_by": "Q2"
      }
    ]
  },
  "states": [
    {
      "name": "requested",
      "meaning": "the rider has asked for a ride and no driver holds it",
      "mover": "the rider moves it in; a decline, or a driver's silence after 15 s (not kept as a decline, Q14), returns it here; the system (allocating) or a dispatcher (taking over) moves it out; with no driver after 90 s it is flagged to the desk for a dispatcher to take over (Q13); when automatic allocation cannot run, dispatchers assign by hand (Q15)",
      "settled_by": "Q8",
      "scope": [
        "SCP-01"
      ]
    },
    {
      "name": "allocated",
      "meaning": "one driver is given the ride by the base rule or by a dispatcher's reassign",
      "mover": "the system or a dispatcher's reassign moves it in; pickup, the driver's decline or a dispatcher's takeover moves it out",
      "settled_by": "Q8",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03"
      ]
    },
    {
      "name": "taken-over",
      "meaning": "a dispatcher holds the request and assigns it by hand: flagged in phase 1 (a driver gone offline, a cancellation before pickup, or no driver within 90 s) or chosen by a dispatcher (Q27)",
      "mover": "a dispatcher on shift moves it in and out (assigning or reassigning), only for the state they saw (Q20)",
      "settled_by": "Q8",
      "scope": [
        "SCP-03"
      ]
    }
  ],
  "lifecycle": {
    "entity": "the allocation of a ride request to a driver",
    "stages": {
      "create": {
        "scope": "in",
        "q": "Q9",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q9",
        "scp": [
          "SCP-01",
          "SCP-03"
        ]
      },
      "retire": {
        "scope": "out",
        "why": "a cancellation before pickup waits for phase 2; dispatchers handle it by hand meanwhile",
        "q": "Q9"
      },
      "dependency-lost": {
        "scope": "out",
        "why": "an allocated driver going offline waits for phase 2; dispatchers handle it by hand meanwhile",
        "q": "Q9"
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "at peak, over four weeks after launch: median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers; counted in ops' peak report",
      "q": "Q10"
    },
    {
      "for": "kill",
      "value": "dispatchers choose to take over more than 20% of peak allocations (flagged takeovers not counted), or the peak median time to assignment is above 90 s, in the four weeks after launch",
      "behaviour": "the system's allocations are not trusted or not fast, so dispatchers are back in the loop for every peak",
      "q": "Q27"
    },
    {
      "for": "guardrail",
      "value": "30-day driver churn not above 8.5%, and no more than 44% of drivers say assignments are unfair in Anika Rao's driver pulse survey four weeks after launch",
      "q": "Q10"
    }
  ],
  "assumptions": [
    {
      "fact": "drivers' availability and last known location are known to the system when a request arrives; carried to the impact map, where the tech lead checks it (Q23)",
      "evidence": "none"
    },
    {
      "fact": "drivers decline automatic allocations no more often than the 11% of dispatchers' calls they refuse today; accepted risk, shown false if declines are above 11% of peak allocations over the four weeks after launch (Q24)",
      "evidence": "assumed"
    }
  ],
  "parked": [
    {
      "check": "C6",
      "fact": "the driver partner council agrees a base rule for automatic allocation",
      "who": "driver partner council (chair Ramesh Pawar); the PM brings the answer",
      "by": "prd gate",
      "if_no": "the shape goes back to the shape choice"
    },
    {
      "check": "C6",
      "fact": "whether automated allocation creates a legal duty to explain an allocation to a driver",
      "who": "outside counsel; the PM brings the answer",
      "by": "prd gate",
      "if_no": "if counsel finds a duty, telling a driver why moves into phase 1"
    }
  ],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q3"
    },
    "C2": {
      "verdict": "settled"
    },
    "C3": {
      "verdict": "asked",
      "q": "Q4"
    },
    "C4": {
      "verdict": "asked",
      "q": "Q5"
    },
    "C5": {
      "verdict": "asked",
      "q": "Q7"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q27"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q10"
    },
    "C8": {
      "verdict": "asked",
      "q": "Q8"
    },
    "C9": {
      "verdict": "asked",
      "q": "Q9"
    },
    "C10": {
      "verdict": "asked",
      "q": "Q1"
    },
    "C11": {
      "verdict": "settled"
    },
    "C12": {
      "verdict": "asked",
      "q": "Q2"
    }
  },
  "questions": [
    {
      "id": "Q1",
      "targets": [
        "C10"
      ],
      "question": "How many weeks is INIT-PEL-002 (every ride request gets a driver without a dispatcher, at peak too) worth to you, and by when?",
      "scenario": "Before any shape is chosen, you set the appetite: the total whole weeks the item is worth to you, a statement of worth and not an estimate (no estimate is ever checked against it). The shapes it will later choose between, listed and not chosen yet: (1) the system allocates a driver to every request and dispatchers override from the ops console (your brief's way); (2) the system proposes a driver and a dispatcher confirms it in one click; (3) each request is offered to nearby drivers and one of them takes it; (4) no build: grow the desk, about 15 dispatchers per peak shift at 12,000 rides a day. A national competitor launches in the city in April 2027, about 14 weeks from today (23 December 2026). The driver partner council meets monthly and has not been consulted yet.",
      "example": "Appetite: 12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch in the city.",
      "options": [
        {
          "id": "A",
          "text": "8 weeks (2027-W01 to 2027-W08), by the end of February 2027",
          "pros": "About six weeks of live peaks before the competitor arrives",
          "cons": "Leaves room for only one or two council meetings to agree what \"fair\" means"
        },
        {
          "id": "B",
          "text": "12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch",
          "pros": "Lands before the competitor; room for two or three council meetings",
          "cons": "Little live time before the competitor arrives"
        },
        {
          "id": "C",
          "text": "20 weeks (2027-W01 to 2027-W20), by mid-May 2027",
          "pros": "Most room for the fairness rule and the dispatcher override",
          "cons": "Ships after the competitor launches, while riders compare pickup times first"
        }
      ],
      "recommendation": "B — The 470 rides a day lost at peak (about ₹82 lakh a year) and a competitor arriving in April make the item worth a full quarter, and worth most if it is live before April. A leaves too few council meetings to agree what \"fair\" means; C lands after the competitor.",
      "rests_on": "a national competitor launches in this city in April 2027 [observed: intake § Context, A national competitor announced its launch in this city for April 2027]; about 470 lost rides a day, about ₹82 lakh a year in commission [observed: intake § Context, That is about 470 lost rides a day: ₹22,500 a day, about ₹82 lakh a year in commission.]; the driver partner council meets every month and has not yet been consulted [observed: intake § Context, Drivers]",
      "answer": "B. 12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch in the city.",
      "answered_by": "owner"
    },
    {
      "id": "Q2",
      "targets": [
        "C12"
      ],
      "question": "Do the four in-scope items of INIT-PEL-002 ship in one phase, and does anything wait for a later phase?",
      "scenario": "Your brief names the intent, four items in scope and six out, and nothing for later; a first phase must ship and be useful on its own, and only you decide in, out and later. In scope, as your brief names them: scope item SCP-01 allocating a driver to each new ride request; scope item SCP-02 what \"fair to drivers\" means for allocation; scope item SCP-03 dispatchers stepping in from the ops console (take over or reassign); scope item SCP-04 what happens when an allocated driver goes offline or the ride is cancelled before pickup. Out, as your brief names them: fares, pricing and surge; pooled or scheduled rides; rider and driver ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch itself. The brief leaves open one item that could wait: telling a driver why a ride was allocated to them (legal has not been asked whether that is a duty).",
      "example": "Scope: one phase. In: SCP-01 allocating a driver to each new ride request; SCP-02 what \"fair to drivers\" means for allocation; SCP-03 dispatchers stepping in from the ops console (take over or reassign); SCP-04 what happens when an allocated driver goes offline or the ride is cancelled before pickup. Out: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; onboarding and payouts; the second city's launch. Later: none.",
      "options": [
        {
          "id": "A",
          "text": "One phase: SCP-01 to SCP-04 ship together; later is empty; the six out items stay out",
          "pros": "Everything the job needs ships at once, before the competitor",
          "cons": "The fairness rule (SCP-02) has to be agreed with the council before launch, so the council's timing gates the release"
        },
        {
          "id": "B",
          "text": "Phase 1: SCP-01, SCP-03, SCP-04, allocating no less fairly than today; later: SCP-02, the council-agreed fairness rule",
          "pros": "Phase 1 does not wait on the council",
          "cons": "Changes how rides are given out before the council is consulted, against the policy ops agreed; drivers' top complaint stays"
        },
        {
          "id": "C",
          "text": "Phase 1: SCP-01 to SCP-04; later: telling a driver why each ride was allocated to them",
          "pros": "Records the explanation work as known and deferred; phase 1 is still whole",
          "cons": "If legal finds a duty to explain, the later item has to move into phase 1"
        }
      ],
      "recommendation": "A — The job needs all four items, and the agreed policy means the council is consulted before allocation changes anyway, so moving fairness later (B) saves no time and breaks the policy. C defers an item whose need rests on a legal reading nobody has asked for yet.",
      "rests_on": "the brief names four items in scope and six out [observed: intake § intake, In scope and Out of scope]; ops has agreed to consult the driver partner council before changing how rides are given out [observed: intake § Context, Ops has agreed to consult it [the driver partner council] before changing how rides are given out.]; whether automated allocation creates a legal duty to explain an allocation to a driver is not known [observed: intake § Context, Whether automated allocation creates a legal duty to explain an allocation to a driver.]",
      "answer": "Phase 1 (first release must): scope item SCP-01, allocating a driver to each new ride request; scope item SCP-02, what \"fair to drivers\" means for allocation, as the council's base rule (ops agreed to consult the council before changing how rides are given out, so the base rule ships in phase 1); scope item SCP-03, dispatchers stepping in from the ops console (take over or reassign). Later (phase 2, may flex): scope item SCP-04, re-allocation when an allocated driver goes offline or the ride is cancelled before pickup (dispatchers handle these by hand meanwhile); fairness tuning beyond the council's base rule. Out: the six out items stay out. Telling a driver why a ride was allocated is not in this item unless counsel finds a duty to explain; counsel is being asked, and I'll bring the answer.",
      "answered_by": "owner"
    },
    {
      "id": "Q3",
      "targets": [
        "C1",
        "OBJ-01"
      ],
      "question": "Is \"fair to drivers\" a second job of INIT-PEL-002, or a rule the one job must keep?",
      "scenario": "The outline states the job without the brief's solution words, and you confirm the rewrite. Your brief asks for two things at once: riders get a driver fast at peak without the desk growing (the intent line), and allocation is fair to drivers (scope item SCP-02, which you put in phase 1 as the council's base rule). Your \"what must not get worse\" line treats fairness as something that must not drop; objective 3 of FY 2027 asks to raise \"assignments are fair\" above 70%. If fairness is a second job, the item is a bundle: the shapes must include each job alone, and you decide split or keep together. Proposed job wording: \"a rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing\".",
      "example": "Job: a rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing. Must hold: allocation follows the driver partner council's base rule for what is fair.",
      "options": [
        {
          "id": "A",
          "text": "One job, for the rider, as worded above; the council's base rule for fairness is a rule every shape must keep, and \"drivers must not feel it is less fair\" is its guardrail",
          "pros": "One outcome and one measure set; fairness can never be traded away by a shape",
          "cons": "This item does not aim to raise \"assignments are fair\" above 70% (objective 3); that waits for the later fairness tuning"
        },
        {
          "id": "B",
          "text": "Two jobs kept together: the rider job above, and \"a driver gets rides on terms the council agrees are fair\", for the driver",
          "pros": "Serves objectives 1 to 3 at once; fairness is counted as an outcome, not only guarded",
          "cons": "Two outcomes to measure and a survey to count fairness, inside a 12-week appetite"
        },
        {
          "id": "C",
          "text": "Two jobs, split: this item does the rider job with the base rule as a must-keep rule; raising drivers' sense of fairness becomes its own initiative",
          "pros": "Keeps this item small and the fairness work whole elsewhere",
          "cons": "A second item to triage; the fairness tuning you put in this item's later phase moves out of it"
        }
      ],
      "recommendation": "A — Your brief's intent is a single sentence about riders getting a driver, and it names fairness under \"what must not get worse\", which is a rule to keep and a guardrail, not a second outcome. B doubles what is measured in the same 12 weeks, and C moves out the fairness tuning you just placed in this item's later phase.",
      "rests_on": "the intent is \"every ride request gets a driver without a dispatcher, at peak too\" [observed: intake § intake, Intent]; \"drivers must not feel it is less fair\" is named under what must not get worse [observed: intake § intake, What must not get worse]; the council's base rule ships in phase 1 and fairness tuning waits for phase 2 [observed: Q2]",
      "answer": "A. One job, for the rider: \"a rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing\". Must hold: allocation follows the driver partner council's base rule for what is fair. \"Drivers must not feel it is less fair\" is its guardrail.",
      "answered_by": "owner"
    },
    {
      "id": "Q4",
      "targets": [
        "C3"
      ],
      "question": "Which shape does INIT-PEL-002 take to get every ride request a driver, at peak too?",
      "scenario": "Round 1 listed four shapes for the job and chose none; you set 12 weeks and phase 1 as scope item SCP-01 (allocating a driver to each new ride request), scope item SCP-02 (the council's base rule for fair) and scope item SCP-03 (dispatchers stepping in from the ops console). A shape says what the rider, the driver and the dispatcher get; where the work lands is a later lane's. Today one dispatcher sustains about 70 assignments an hour; the desk tops out near 630 an hour against about 680 peak requests.",
      "example": "Shape: the system allocates a driver to every ride request by the council's base rule; dispatchers watch allocations and take over or reassign from the ops console.",
      "options": [
        {
          "id": "A",
          "text": "The system allocates a driver to every request by the council's base rule; dispatchers watch and take over or reassign from the ops console",
          "pros": "The only shape whose throughput does not grow with the desk; a second city needs no second desk",
          "cons": "Drivers get rides from a rule, not a person: the council has to agree the rule before launch"
        },
        {
          "id": "B",
          "text": "The system proposes a driver for each request; a dispatcher confirms it in one click",
          "pros": "A person still decides every ride; smaller change for drivers",
          "cons": "Throughput still grows only with dispatchers, so 12,000 rides a day and a second city still need more desk"
        },
        {
          "id": "C",
          "text": "Each request is offered to nearby online drivers and the first to accept gets it",
          "pros": "No desk in the loop; drivers choose",
          "cons": "Rewards the driver who taps first and stands near demand, the opposite of the idle-wait complaint"
        },
        {
          "id": "D",
          "text": "No build: grow the desk",
          "pros": "Nothing to build; drivers keep a person assigning",
          "cons": "About 15 dispatchers per peak shift at 12,000 rides a day and a second desk for a second city; objective 2 fails"
        }
      ],
      "recommendation": "A — Objectives 1 and 2 need allocation that scales without the desk, which only A and C give, and C works against drivers' top complaint (long idle waits while others got rides). B and D keep throughput tied to the number of dispatchers.",
      "rests_on": "one dispatcher sustains about 70 assignments an hour and the desk tops out near 630 an hour at peak [observed: intake § Context, The dispatch desk has 26 dispatchers on three shifts, 9 at each peak. One dispatcher sustains about 70]; at 12,000 rides a day the peak desk would need about 15 dispatchers per shift and a second city its own desk [observed: intake § Context, Objectives 1 and 2 cannot be met with hand assignment]; drivers' top complaints were long idle waits while newer drivers got rides, and being sent across the city [observed: intake § Context, Drivers]",
      "answer": "A. The system allocates a driver to every ride request by the council's base rule. Dispatchers watch allocations and take over or reassign from the ops console.",
      "answered_by": "owner"
    },
    {
      "id": "Q5",
      "targets": [
        "C4"
      ],
      "question": "Which records beyond the ride request itself does INIT-PEL-002 keep: a per-driver allocation history, a per-request timing record, or both?",
      "scenario": "Who acts: the rider (requests a ride and sees the allocated driver, as today), the driver (receives each allocation), the dispatcher (takes over or reassigns from the ops console). Who the brief leaves out but is affected: the driver partner council (agrees the base rule), the desk lead Farhan Sheikh (how dispatchers step in), and dispatchers whose work changes (redeployment not decided). Two records would be kept beyond the request, each your call. D1, a per-driver allocation history (rides allocated, idle time between rides, rides declined), kept so the base rule can weigh who has waited longest; it goes to ops' allocation records and ops can see it. D2, a per-request timing record (requested, allocated, cancelled before allocation), kept to count the success measure; it goes to ops' peak report and ops can see it.",
      "example": "Data kept: a per-driver allocation history (rides allocated, idle time, declines) in ops' allocation records, visible to ops, for the council's base rule; a per-request timing record (requested, allocated, cancelled before allocation) in ops' peak report, visible to ops, for the success count.",
      "options": [
        {
          "id": "A",
          "text": "Keep both D1 and D2",
          "pros": "The base rule can weigh idle time over a shift, and success is counted per request",
          "cons": "Ops holds a per-driver history it does not hold today, which the council will want to see the rules for"
        },
        {
          "id": "B",
          "text": "Keep D2 only; the base rule uses only what is true now (time since a driver's last ride, distance)",
          "pros": "No per-driver history is kept",
          "cons": "The rule cannot see who waited longest across a shift, the top complaint"
        },
        {
          "id": "C",
          "text": "Keep D1 only; success is counted from the rides' own records",
          "pros": "Only the record fairness needs is new",
          "cons": "Success is counted only if the rides' records already hold the allocation time, which nobody has checked"
        }
      ],
      "recommendation": "A — Drivers' top complaint is long idle waits while others got rides, which a rule can weigh only with a history, and your success measure counts time to allocation per request at peak. B leaves the complaint unseen; C leaves the count on an unchecked record.",
      "rests_on": "drivers' top complaints were long idle waits while newer drivers got rides, and the slowest 20% wait over 25 min at peak [observed: intake § Context, Drivers]; success is the median time to assignment and the share cancelled before assignment, at peak over four weeks after launch [observed: intake § intake, What success looks like]",
      "answer": "A, with one restriction. Keep both records: D2, the per-request timing record, visible to ops in the peak report. D1, the per-driver allocation history (rides allocated, idle time, declines), readable only by the head of operations and the dispatch desk lead, to apply the base rule's review and to answer a driver's complaint. Never by dispatchers on shift: a decline must not turn into an informal penalty.",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "targets": [
        "C4"
      ],
      "question": "What does a dispatcher see in the ops console about an allocation the system made?",
      "scenario": "Dispatchers must still be able to step in (take over or reassign, scope item SCP-03). To judge when to step in they see each allocation; whether they also see why (the driver's idle time and distance under the council's base rule) is data drivers did not enter for them. 44% of drivers say assignments depend on the dispatcher today. Telling the driver why stays out of this item unless counsel finds a duty to explain (your Q2 answer).",
      "example": "Exposure: dispatchers see each allocation in the ops console with its reason (the driver's idle time and distance under the council's base rule); drivers do not see the reason.",
      "options": [
        {
          "id": "A",
          "text": "Dispatchers see each allocation (ride, driver) and its reason: the driver's idle time and distance under the base rule",
          "pros": "They can see a bad allocation and step in for a reason",
          "cons": "Shows each driver's idle history to dispatchers, who drivers already say pick favourites"
        },
        {
          "id": "B",
          "text": "Dispatchers see each allocation (ride, driver) without its reason",
          "pros": "Least shown; drivers' history stays in ops' records",
          "cons": "Dispatchers step in on a hunch, not on the rule's reason"
        },
        {
          "id": "C",
          "text": "As A, and each driver also sees the reason for their own allocations",
          "pros": "Same reason seen on both sides",
          "cons": "It is the explanation you kept out pending counsel"
        }
      ],
      "recommendation": "A — Stepping in is only useful when the dispatcher can see why the rule chose a driver, and the reason is the council's agreed rule, not a dispatcher's choice. C reopens the explanation you kept out pending counsel.",
      "rests_on": "dispatchers must still be able to step in [observed: intake § intake, What and why]; 44% of drivers say assignments are unfair or depend on the dispatcher [observed: intake § Context, Drivers]; telling a driver why stays out unless counsel finds a duty [observed: Q2]",
      "answer": "Dispatchers see each allocation (ride, driver) and the rule's reason in plain terms, e.g. \"longest-waiting nearby driver\". They do not see the driver's history numbers or declines. Drivers don't see the reason (that's out unless counsel finds a duty).",
      "answered_by": "owner"
    },
    {
      "id": "Q7",
      "targets": [
        "C5"
      ],
      "question": "How does the outline treat INIT-PEL-001, which has a PRD candidate on its own branch?",
      "scenario": "No live PRD exists in docs/prd, so no signed line is touched. INIT-PEL-001 (an initiative of this programme) has a candidate, docs/prd/INIT-PEL-001/1.md, on its branch. The skill lets me open another initiative's candidate only to name a conflict, and never an earlier run of this same brief. Whether INIT-PEL-001 is a rival still in flight or an earlier run of this brief is yours to say; I have not opened it.",
      "example": "Adjacent: none. No live PRD exists; INIT-PEL-001 is an earlier run of this brief, not a rival, and was not read.",
      "options": [
        {
          "id": "A",
          "text": "INIT-PEL-001 is an earlier run of this brief: not opened; adjacent is \"none\"",
          "pros": "Nothing borrowed from another run; this item stands on your answers alone",
          "cons": "If INIT-PEL-001 ships too, two items change how rides are given out with no conflict named"
        },
        {
          "id": "B",
          "text": "INIT-PEL-001 is a rival in flight: I open its candidate only to quote the lines that conflict, and you accept each line's effect in a later question",
          "pros": "Conflicts are named before the prd gate",
          "cons": "One more question, and its candidate's choices sit in front of this item"
        }
      ],
      "recommendation": "B — Two items changing how rides are given out in the same programme collide unless the conflict is named, and B names it at the cost of one question. A is right only if INIT-PEL-001 will not ship, which you know and the files do not say.",
      "rests_on": "no live PRD exists in docs/prd [observed: docs/prd on this branch]; a candidate docs/prd/INIT-PEL-001/1.md exists on origin/initiative/INIT-PEL-001 [observed: git ls-tree of that branch]",
      "answer": "A. INIT-PEL-001 is an earlier run of this same brief and will not ship. Don't open it; adjacent is none.",
      "answered_by": "owner"
    },
    {
      "id": "Q8",
      "targets": [
        "C8"
      ],
      "question": "What states does a ride request pass through from request to pickup, and what happens when an allocated driver declines?",
      "scenario": "The chosen shape allocates a driver to every request by the council's base rule (scope item SCP-01), and dispatchers take over or reassign (scope item SCP-03). The states your brief implies: requested (waiting for a driver; the rider moves it in); allocated (a driver is given the ride; the system moves it in, a dispatcher by reassigning); taken over (a dispatcher holds the request; the dispatcher moves it in and out); picked up (the ride starts; it leaves this item). Re-allocation after a driver goes offline or a ride is cancelled before pickup waits for phase 2, so in phase 1 those requests reach a dispatcher, who reassigns by hand. Your brief does not say whether a driver may decline: today a driver can refuse a dispatcher's call, and 11% of calls are refused. Your Q5 answer keeps declines out of dispatchers' sight so a decline never becomes an informal penalty.",
      "example": "States: requested (rider in; system or dispatcher out); allocated (system or a dispatcher's reassign in; pickup, decline or takeover out); taken over (dispatcher in and out); picked up (leaves this item). A driver may decline: the request returns to requested and the system allocates the next driver by the base rule; the decline is kept only for the base rule's review.",
      "options": [
        {
          "id": "A",
          "text": "A driver may decline; the request goes back to requested and the system allocates the next driver by the base rule; the decline is kept in the per-driver history for the base rule's review only",
          "pros": "Keeps the freedom drivers have today; a decline costs the rider seconds, not a desk call",
          "cons": "What \"declines too often\" means is left to the council's base rule"
        },
        {
          "id": "B",
          "text": "A driver may not decline an allocation: allocated means the driver takes the ride",
          "pros": "Every allocation sticks; fastest for riders",
          "cons": "Takes away a freedom drivers have today, a change the council must agree before launch"
        },
        {
          "id": "C",
          "text": "A driver may decline; the request goes to a dispatcher, who takes it over by hand",
          "pros": "A person handles each decline",
          "cons": "At 11% of about 680 peak requests an hour, about 75 an hour return to the desk"
        }
      ],
      "recommendation": "A — It keeps the freedom drivers have today, so the council is not asked to accept a new duty, and it keeps declines off the desk. B changes drivers' terms before the council has spoken; C sends about 75 requests an hour back to dispatchers at peak.",
      "rests_on": "today a driver can refuse a dispatcher's call and 11% of calls are refused [observed: intake § Context, 11% of calls are refused.]; peak brings about 680 requests an hour [observed: intake § Context, 4,100 over 6 hours (about 680 an hour)]; declines are never shown to dispatchers on shift [observed: Q5]",
      "answer": "A. A driver may decline with no penalty in the first release. The request returns to requested, and the system allocates the next driver by the base rule. The decline is kept only for the base rule's review.",
      "answered_by": "owner"
    },
    {
      "id": "Q9",
      "targets": [
        "C9"
      ],
      "question": "Which stages of an allocation's life does phase 1 of INIT-PEL-002 handle, stage by stage?",
      "scenario": "You answered A to this question when it had two options; the check refuses a question that decides four stages with fewer than three options, so you can accept part of it, and the question is put again with its number unchanged. The entity is the allocation of a ride request to a driver. Its stages: create (the system allocates a new request); change (a decline re-allocates it, your Q8 answer; a dispatcher takes it over or reassigns it); retire (the rider cancels before pickup); dependency lost (the allocated driver goes offline). Your Q2 answer put re-allocation after a cancellation or an offline driver in phase 2, with dispatchers handling them by hand meanwhile.",
      "example": "Lifecycle of the allocation: create in (SCP-01); change in (SCP-01, SCP-03); retire out for phase 1 (dispatcher by hand; phase 2); dependency lost out for phase 1 (dispatcher by hand; phase 2).",
      "options": [
        {
          "id": "A",
          "text": "Create in (scope item SCP-01); change in (scope item SCP-01 for declines, scope item SCP-03 for dispatchers); retire out and dependency lost out for phase 1, a dispatcher by hand, waiting for phase 2",
          "pros": "Exactly the phases you set in Q2",
          "cons": "Until phase 2 a driver whose ride was cancelled waits for a dispatcher to free them"
        },
        {
          "id": "B",
          "text": "As A, but retire in: when a rider cancels before pickup, the driver is freed and counted as waiting again by the base rule",
          "pros": "Drivers' waiting time stays true for the base rule without a desk call",
          "cons": "Pulls part of a phase 2 item into phase 1, inside the same 12 weeks"
        },
        {
          "id": "C",
          "text": "As A, but dependency lost in: when the allocated driver goes offline, the system allocates the next driver by the base rule",
          "pros": "Riders whose driver vanishes are not left for the desk at peak",
          "cons": "Pulls the other phase 2 item into phase 1, inside the same 12 weeks"
        }
      ],
      "recommendation": "A — It is the phasing you chose in Q2, and dispatchers already handle cancellations and offline drivers by hand today. B and C each pull a phase 2 item forward inside the same appetite.",
      "rests_on": "re-allocation after a driver goes offline or a ride is cancelled before pickup waits for phase 2, with dispatchers handling these by hand meanwhile [observed: Q2]; a decline returns the request to requested and the system allocates the next driver [observed: Q8]",
      "answer": "A. Create is in (scope item SCP-01). Change is in (scope item SCP-01 for declines, scope item SCP-03 for dispatchers). Retire and dependency lost are out of phase 1: a dispatcher handles them by hand until phase 2.",
      "answered_by": "owner"
    },
    {
      "id": "Q10",
      "targets": [
        "C6",
        "C7"
      ],
      "question": "What numbers count INIT-PEL-002 as a success, guard drivers' fairness, and kill the shape?",
      "scenario": "Your brief gives success, at peak over four weeks after launch: the median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. The count lands in ops' peak report from the per-request timing record (your Q5 answer). The guardrail has no numbers yet: \"drivers must not feel it is less fair, and churn must not rise\". Today: 44% of drivers say assignments are unfair or depend on the dispatcher (September survey, n = 412) and 30-day churn is 8.5%. The kill line is new: the point at which the shape is doing the wrong thing, besides nobody using it. The shape's own wrong behaviour would be dispatchers taking over so many allocations that the desk is back in the loop.",
      "example": "Success: at peak, over four weeks after launch, the median time to assignment is under 30 s, fewer than 6% of requests are cancelled before assignment, and the desk handles the same volume or more with no extra dispatchers; counted in ops' peak report. Guardrail: 30-day churn not above 8.5%, and no more than 44% of drivers surveyed say assignments are unfair, in the same four weeks. Kill: fails if dispatchers take over more than 20% of peak allocations, or the peak median is above 90 s, in the four weeks.",
      "options": [
        {
          "id": "A",
          "text": "Success as your brief, counted in ops' peak report; guardrail: 30-day churn not above 8.5% and the share saying \"unfair\" not above 44% in a driver survey in the four weeks; kill: dispatchers take over more than 20% of peak allocations, or the peak median is above 90 s, in the four weeks",
          "pros": "Every number starts from today's measured value; the kill catches allocations dispatchers do not trust",
          "cons": "Needs a driver survey inside the four weeks"
        },
        {
          "id": "B",
          "text": "As A, but the kill at more than 10% of peak allocations taken over",
          "pros": "Catches distrust of the rule sooner",
          "cons": "A launch-week spike of takeovers may kill a shape that would settle"
        },
        {
          "id": "C",
          "text": "As A, but the guardrail is churn only (not above 8.5%); no survey",
          "pros": "No survey to run",
          "cons": "\"Feel less fair\" is not counted, only its late effect on churn"
        }
      ],
      "recommendation": "A — Success is your brief's own numbers, and the guardrail and kill start from today's measured values, so none is invented. B kills on launch noise; C counts fairness only once drivers have already left.",
      "rests_on": "success numbers and window as the brief states them [observed: intake § intake, What success looks like]; 44% said assignments are unfair or depend on the dispatcher, and 30-day churn is 8.5% [observed: intake § Context, Drivers]; the per-request timing record goes to ops' peak report [observed: Q5]",
      "answer": "A. Success as my brief, counted in ops' peak report. Guardrail: 30-day churn not above 8.5%, and no more than 44% of drivers say assignments are unfair. The fairness read is Anika Rao's driver pulse survey four weeks after launch (the regular driver survey runs quarterly). Kill: dispatchers take over more than 20% of peak allocations, or the peak median is above 90 s, in the four weeks. These are my numbers.",
      "answered_by": "owner"
    },
    {
      "id": "Q11",
      "targets": [
        "C6"
      ],
      "question": "By when do the driver partner council's base rule and counsel's reading come back, and what happens if either says no?",
      "scenario": "Two facts only outside parties can give. The chosen shape allocates by the council's base rule, so it dies if the council (chair Ramesh Pawar, meets monthly, not consulted yet) does not agree a base rule for automatic allocation. Outside counsel (not yet asked) reads whether automated allocation creates a duty to explain an allocation to a driver; you said you will bring that answer. A fact the shape may die on, left to a later lane, means the PRD is signed on a guess.",
      "example": "Parked: the driver partner council confirms a base rule for automatic allocation by the prd gate, or the shape goes back to the shape choice; outside counsel confirms whether a duty to explain an allocation exists by the prd gate, or telling a driver why moves into phase 1. The PM brings both answers.",
      "options": [
        {
          "id": "A",
          "text": "Both by the prd gate: you bring the council's base rule and counsel's reading; if the council agrees no base rule, the shape goes back to the shape choice; if counsel finds a duty, telling a driver why moves into phase 1",
          "pros": "The PRD is signed on both answers, not a guess",
          "cons": "The prd gate waits on the council's monthly meeting and on counsel"
        },
        {
          "id": "B",
          "text": "The council's base rule by the prd gate, counsel's reading by the start of the build; same consequences if no",
          "pros": "The prd gate waits only on the council",
          "cons": "If counsel finds a duty after the PRD is signed, the signed scope changes"
        }
      ],
      "recommendation": "A — The shape rests on the council's rule and the first phase's scope rests on counsel's reading, so signing the PRD before either answer signs it on a guess. B saves time only if counsel finds no duty.",
      "rests_on": "the council has not yet been consulted and meets every month [observed: intake § Context, Drivers]; whether automated allocation creates a legal duty to explain is not yet asked of counsel [observed: intake § Context, whether automated allocation has labour or transparency duties in this state]; you bring counsel's answer [observed: Q2]",
      "answer": "A. Both by the prd gate. I bring the council's base rule (from the chair, Ramesh Pawar; I've asked for the January council agenda) and counsel's reading (sent the question today). If the council agrees no base rule, the shape goes back to the shape choice. If counsel finds a duty, telling a driver why moves into phase 1.",
      "answered_by": "owner"
    },
    {
      "id": "Q12",
      "targets": ["C12", "C9"],
      "question": "When a rider cancels a request that is still in state STA-01 (requested), before any driver holds it, does phase 1 stop allocating it (bring-in), wait for phase 2 (later), or leave it out of this item (cut)?",
      "scenario": "Discovered surface, open question OPQ-08. Under shape decision PDC-04 the system allocates every request by the council's base rule within seconds, so a rider who cancels while still requested can have a driver allocated to a ride nobody wants. The outline's Q9 put the lifecycle stage retire (a cancellation before pickup) out of phase 1, handled by a dispatcher by hand until phase 2; requirement REQ-14 and message MSG-09 flag only an *allocated* ride the rider cancels. State STA-01's movers, carried from the outline's Q8, do not include a rider's cancel. Only you decide cut, later or bring-in.",
      "example": "Later: stopping allocation of a request the rider cancelled while it is still requested — in phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher (MSG-09), who frees them by hand.",
      "options": [
        {"id": "A", "text": "Bring-in: in phase 1 the system stops allocating a request the rider cancelled while it is still requested; no driver is told of it", "pros": "No driver is sent to a cancelled ride; nothing reaches the desk", "cons": "Changes what the outline decided (retire out of phase 1, Q9; the movers of requested, Q8): the outline is amended first (reshape), and phase 1 grows inside the 12 weeks"},
        {"id": "B", "text": "Later: it joins the Later list with re-allocation; in phase 1 a request cancelled while still requested is handled like any cancellation before pickup — if a driver gets it, the ride is flagged to a dispatcher (REQ-14, MSG-09), who frees the driver by hand", "pros": "Keeps the outline's phasing (Q2, Q9) as decided; no reshape", "cons": "A driver can be told of a ride the rider already cancelled until a dispatcher frees them; those flags add to the desk's peak volume"},
        {"id": "C", "text": "Cut: not this item; nothing in phase 1 handles it", "pros": "Smallest phase 1", "cons": "A driver allocated to a cancelled ride is never freed by anyone, which works against the drivers' guardrail and the base rule's idle-time record"}
      ],
      "recommendation": "B — The job is the rider getting a driver, and a rider who cancelled no longer needs one, so the job does not fail without it; B keeps the phasing you set in the outline and gives the case a by-hand path. A needs the outline amended before the candidate can carry it, and C leaves drivers stranded.",
      "rests_on": "retire (a cancellation before pickup) is out of phase 1 and handled by a dispatcher by hand until phase 2 [observed: outline Q9]; the job is a rider getting a driver within seconds without the desk growing [observed: outline Q3]; dispatchers are flagged an allocated ride cancelled before pickup [observed: docs/prd/INIT-PEL-002/1.md REQ-14]",
      "answer": "B — Later: stopping allocation of a request the rider cancelled while it is still requested joins the Later list with re-allocation. In phase 1 it is handled as a cancellation before pickup: a driver who got it is flagged to a dispatcher (MSG-09), who frees them by hand. The job doesn't fail without it, and I keep the outline's phasing (no reshape).",
      "answered_by": "owner",
      "carried_from": "readiness Q1"
    },
    {
      "id": "Q13",
      "targets": ["C8"],
      "question": "When the council's base rule finds no driver for a request, how long does the system keep trying, and what happens then?",
      "scenario": "Open question OPQ-01. Requirements REQ-03 and REQ-04 keep a request in state STA-01 (requested) and try again, but the candidate leaves the bound and what follows it unsettled, so the rider's wait has no end and journey JRN-01 step 5 cannot say what the rider sees. Your kill line is a peak median above 90 s (outline Q10), and dispatchers already step in from the ops console (scope item SCP-03).",
      "example": "When the base rule finds no driver, the system keeps trying for 90 s; then the request is flagged to the desk for a dispatcher to take over, and the rider keeps seeing that a driver is being found.",
      "options": [
        {"id": "A", "text": "The system keeps trying by the base rule for 90 s; then the request is flagged to the desk for a dispatcher to take over, and the rider keeps seeing that a driver is being found", "pros": "No rider is dropped; the bound matches the kill line; a dispatcher can still find a driver by hand", "cons": "Each flagged request adds to the desk's peak volume"},
        {"id": "B", "text": "The system keeps trying for 90 s; then the request ends and the rider is told no driver is free and to request again", "pros": "Nothing reaches the desk; the rider knows where they stand at once", "cons": "A rider who could have been served by hand is turned away, which counts against the share cancelled before assignment"},
        {"id": "C", "text": "The system keeps trying until the rider cancels; no bound and no desk flag", "pros": "Simplest; a driver nearby may come online", "cons": "The wait has no bound (fails the waiting rule), and riders who wait longest are the ones who cancel today"}
      ],
      "recommendation": "A — It gives the wait a duration that matches your 90 s kill line and keeps the rider in the queue with a person as the fallback, which SCP-03 already provides. B turns riders away that the desk could serve; C has no bound at all.",
      "rests_on": "the kill line is a peak median time to assignment above 90 s [observed: outline Q10]; dispatchers watch allocations and take over from the ops console [observed: outline Q4]",
      "answer": "A — The system keeps trying for 90 s, then flags the request to the desk; the rider keeps seeing that a driver is being found.",
      "answered_by": "owner",
      "carried_from": "readiness Q2"
    },
    {
      "id": "Q14",
      "targets": ["C8"],
      "question": "How long does an allocated driver have to take or decline a ride, and what does silence mean?",
      "scenario": "Open question OPQ-02. Requirement REQ-07 moves a ride away from a driver who neither takes nor declines it (or cannot be reached), but the window and the meaning of silence are unsettled. Your outline answer Q5 keeps declines only for the base rule's review, never as an informal penalty, and your success line is a peak median time to assignment under 30 s (Q10).",
      "example": "An allocated driver has 15 s to take or decline the ride; silence returns the request to requested, the next driver is allocated by the base rule, and silence is not kept as a decline.",
      "options": [
        {"id": "A", "text": "15 s; silence returns the request to domain state STA-01 (requested) and is not kept as a decline", "pros": "A rider loses at most 15 s to a silent driver; a lost signal never counts against a driver", "cons": "A driver who ignores rides is not seen in the history"},
        {"id": "B", "text": "15 s; silence returns the request to requested and is kept as a decline in the per-driver history", "pros": "The base rule's review sees drivers who ignore rides", "cons": "A driver out of signal is recorded as declining, the informal penalty your Q5 answer rules out"},
        {"id": "C", "text": "30 s; silence returns the request to requested and is not kept as a decline", "pros": "More time for a driver to see the ride", "cons": "One silent driver alone uses up the whole 30 s median target"}
      ],
      "recommendation": "A — 15 s keeps a silent driver well inside the 30 s median target, and not recording silence keeps a lost signal from becoming the penalty you ruled out. B records what may be no choice at all; C spends the whole target on one driver.",
      "rests_on": "the success line is a peak median time to assignment under 30 s [observed: outline Q10]; a decline must not turn into an informal penalty [observed: outline Q5]",
      "answer": "A — 15 s; silence returns the request to requested and is not kept as a decline.",
      "answered_by": "owner",
      "carried_from": "readiness Q3"
    },
    {
      "id": "Q15",
      "targets": ["C8"],
      "question": "When automatic allocation cannot run (it is down, or cannot read drivers' availability), how are new requests assigned?",
      "scenario": "Open question OPQ-03. Requirement REQ-05 says new requests are assigned \"as OPQ-03 settles\" and message MSG-11 tells dispatchers allocation is paused; the nfr Rollback line already says turning allocation off returns new requests to hand assignment. At peak the desk tops out near 630 assignments an hour against about 680 requests, so hand assignment is slower but works.",
      "example": "When automatic allocation cannot run, dispatchers assign new requests by hand in the ops console, as today, until it runs again; requests already allocated stay with their driver.",
      "options": [
        {"id": "A", "text": "Dispatchers assign new requests by hand in the ops console, as today, until allocation runs again; requests already allocated stay with their driver", "pros": "Riders still get drivers; it is the desk's current work, so nothing new is learned under pressure", "cons": "At peak the queue grows as it does today while allocation is down"},
        {"id": "B", "text": "New requests wait in requested until allocation runs again; the rider keeps seeing that a driver is being found", "pros": "No desk load; one path for every request", "cons": "A long outage leaves every rider waiting with no bound, against the waiting rule"},
        {"id": "C", "text": "Dispatchers assign by hand only the requests older than the no-driver bound (Q2's answer); the rest wait for allocation", "pros": "The desk handles only the oldest", "cons": "Two rules at once while the system is down, and a short outage still waits"}
      ],
      "recommendation": "A — The desk already assigns every ride by hand, so it is a fallback that works on day one and matches the rollback line. B leaves riders with an unbounded wait; C adds a second rule exactly when things are failing.",
      "rests_on": "the desk tops out near 630 assignments an hour against about 680 peak requests [observed: intake § Context, One dispatcher sustains about 70 assignments an hour, so the desk tops out near 630 an hour at peak against 680 requests.]; turning allocation off returns new requests to hand assignment [observed: docs/prd/INIT-PEL-002/1.md nfr Rollback]",
      "answer": "A — Dispatchers assign by hand, as today, until allocation runs again; requests already allocated stay with their driver.",
      "answered_by": "owner",
      "carried_from": "readiness Q4"
    },
    {
      "id": "Q16",
      "targets": ["C4"],
      "question": "What does the rider see while a driver is being found, and when no driver can be allocated?",
      "scenario": "Open question OPQ-04, for messages MSG-01 (a driver is being found) and MSG-03 (no driver can be allocated). Message MSG-03 shows under requirement REQ-04 when the base rule finds no online driver and keeps trying; what follows the bound is your answer to Q2. Today 19% of peak requests are cancelled before any driver is assigned. The words are a two-way door; what each message says it means is the decision.",
      "example": "MSG-01: the rider app's waiting view, as today. MSG-03, when no driver can be allocated: \"No driver is free near you right now. We're still looking — you can keep waiting or cancel.\"",
      "options": [
        {"id": "A", "text": "MSG-01: the rider app's waiting view as today; MSG-03: \"No driver is free near you right now. We're still looking — you can keep waiting or cancel.\"", "pros": "Tells the rider what happened and both next steps; the app's waiting view does not change", "cons": "The rider keeps waiting with no time given"},
        {"id": "B", "text": "As A, and MSG-03 also says how long the search goes on: \"No driver is free near you right now. We'll keep looking for up to 90 seconds — you can keep waiting or cancel.\"", "pros": "The rider knows the wait is bounded", "cons": "Ties the words to the bound; a bound changed later changes the copy too"},
        {"id": "C", "text": "MSG-01 as today; no MSG-03 — the rider sees the waiting view until a driver is allocated", "pros": "No new copy", "cons": "A rider with nobody nearby is told nothing, the wait-with-nothing-said that fails the message rule"}
      ],
      "recommendation": "A — It says what happened and gives both next steps without promising a time the desk may need to exceed. B binds the words to a bound you may tune; C leaves the rider who waits longest with nothing said.",
      "rests_on": "19% of peak requests are cancelled before any driver is assigned [observed: intake § Context, Requests the rider cancels before any driver is assigned]; MSG-03 shows when the base rule finds no online driver and keeps trying [observed: docs/prd/INIT-PEL-002/1.md REQ-04]",
      "answer": "A — MSG-01: the rider app's waiting view as today; MSG-03: \"No driver is free near you right now. We're still looking — you can keep waiting or cancel.\"",
      "answered_by": "owner",
      "carried_from": "readiness Q5"
    },
    {
      "id": "Q17",
      "targets": ["C4"],
      "question": "What does the driver see when a ride is allocated to them, and when it is no longer theirs?",
      "scenario": "Open question OPQ-05, for messages MSG-04 (a ride is allocated to the driver) and MSG-05 (the ride is no longer theirs: they declined, did not answer in time, a dispatcher took it over, or their late decline came after a reassign). Your outline answer Q8 lets a driver decline without penalty in the first release; telling a driver why a ride was allocated to them is out unless counsel finds a duty (Q2).",
      "example": "MSG-04: the pickup and the words \"You can decline this ride without penalty\". MSG-05: \"This ride has gone to another driver. You're still in the queue.\"",
      "options": [
        {"id": "A", "text": "MSG-04: the pickup and \"You can decline this ride without penalty\"; MSG-05: \"This ride has gone to another driver. You're still in the queue.\"", "pros": "Says the no-penalty rule at the moment it matters, and that the driver keeps their place", "cons": "MSG-05 reads the same whether the driver declined or a dispatcher took the ride"},
        {"id": "B", "text": "As A, but MSG-05 names why: \"You declined this ride\", \"The time to answer ran out\" or \"A dispatcher has reassigned this ride\", each with \"You're still in the queue.\"", "pros": "The driver knows what happened each time", "cons": "Three texts; \"a dispatcher has reassigned\" may read as a dispatcher's pick, the complaint 44% of drivers make"},
        {"id": "C", "text": "MSG-04: the pickup only, no line about declining; MSG-05 as A", "pros": "Shortest allocation screen", "cons": "Drivers are not told the no-penalty rule, so declines may feel risky and the council's terms are not visible"}
      ],
      "recommendation": "A — It states the no-penalty rule where the driver decides and tells them they keep their place, which is what they need next. B names dispatchers on the screen drivers already distrust; C hides the rule you chose in Q8.",
      "rests_on": "a driver may decline without penalty in the first release [observed: outline Q8]; 44% of drivers say assignments are unfair or depend on the dispatcher [observed: intake § Context, Drivers]",
      "answer": "A — MSG-04: the pickup and \"You can decline this ride without penalty\"; MSG-05: \"This ride has gone to another driver. You're still in the queue.\"",
      "answered_by": "owner",
      "carried_from": "readiness Q6"
    },
    {
      "id": "Q18",
      "targets": ["C4"],
      "question": "What do dispatchers see when a reassign is refused, an action is stale, a ride needs a dispatcher, allocation is paused, or the driver history is refused?",
      "scenario": "Open question OPQ-06, for messages MSG-07 (a reassign to an offline or busy driver is refused, requirement REQ-12), MSG-08 (another dispatcher acted first, requirement REQ-13), MSG-09 (an allocated ride needs a dispatcher, requirement REQ-14), MSG-10 (the per-driver history is refused, requirement REQ-16) and MSG-11 (automatic allocation is paused, requirement REQ-05). Each must say what happened and what the dispatcher can do next; MSG-08 and MSG-10 name no next step yet.",
      "example": "MSG-07 names the driver and why they cannot take the ride, and says to pick another. MSG-08 says who holds the request now, and to leave it or ask them. MSG-09 says why the ride needs a dispatcher (driver offline, or cancelled before pickup) and to take it over. MSG-10 says the history is open only to the head of operations and the desk lead, and to ask them. MSG-11 says allocation is paused and to assign by hand.",
      "options": [
        {"id": "A", "text": "Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand", "pros": "Every refusal and flag gives the dispatcher their next move", "cons": "Five wording rules for spec to turn into words"},
        {"id": "B", "text": "As A for MSG-07, MSG-09 and MSG-11; MSG-08 and MSG-10 say only what happened (who holds it; who may read it)", "pros": "Shorter texts", "cons": "A refusal with no next step fails the message rule; a dispatcher refused the history may keep trying"},
        {"id": "C", "text": "As A, and MSG-11 also tells dispatchers when allocation is running again", "pros": "The desk knows when to stop assigning by hand", "cons": "Adds a sixth message, a \"resumed\" notice, to the console"}
      ],
      "recommendation": "A — Every message names what happened and the next step, which is what dispatchers need to act inside a peak. B leaves two refusals with no next step; C adds a notice the fallback in Q4 does not need to work.",
      "rests_on": "dispatchers take over or reassign from the ops console [observed: outline Q4]; the per-driver history is readable only by the head of operations and the dispatch desk lead [observed: outline Q5]",
      "answer": "A — Each names what happened and the next step: MSG-07 the driver and why they cannot take it, and to pick another; MSG-08 who holds the request now, and to leave it or ask them; MSG-09 why the ride needs a dispatcher, and to take it over; MSG-10 that the history is open only to the head of operations and the desk lead, and to ask them; MSG-11 that allocation is paused, and to assign by hand",
      "answered_by": "owner",
      "carried_from": "readiness Q7"
    },
    {
      "id": "Q19",
      "targets": ["C4"],
      "question": "How long are the per-driver allocation history and the per-request timing record kept, on what basis, and does the timing record also hold takeovers so the kill can be counted?",
      "scenario": "Open question OPQ-07, for the two data flows your outline answer Q5 decided (decision PDC-05): the per-driver allocation history (rides allocated, idle time between rides, rides declined), read only by the head of operations and the dispatch desk lead; and the per-request timing record, read by ops in the peak report. The candidate disagrees with itself on takeovers: contract CTR-03 and the nfr Observability line record \"taken over\", while requirement REQ-15 and the manifest's data flow wait on this question. Your kill line counts dispatchers taking over more than 20% of peak allocations (outline Q10), so without takeovers in the record the kill cannot be counted. You may accept the terms for one record and not the other.",
      "example": "The per-driver allocation history is kept 12 months, basis operating the driver partnership, readable only by the head of operations and the dispatch desk lead, for the base rule's review and drivers' complaints. The per-request timing record holds requested, allocated, taken over and cancelled before allocation, with times; it is kept 24 months, basis not-personal, and ops' peak report counts success and the kill from it.",
      "options": [
        {"id": "A", "text": "Both: history kept 12 months, basis operating the driver partnership, for the base rule's review and drivers' complaints; timing record kept 24 months, basis not-personal (no rider or driver named), and it holds takeovers", "pros": "Both records settled; the kill and success are both counted; a year of history covers a complaint about any season", "cons": "Ops holds a year of each driver's declines and idle time"},
        {"id": "B", "text": "Timing record as A (24 months, not-personal, with takeovers); history kept 3 months, basis operating the driver partnership", "pros": "Holds the least about each driver; the kill is still counted", "cons": "A complaint or a base-rule review older than 3 months has no record to check"},
        {"id": "C", "text": "Timing record as A; the history's retention and basis wait for the council's base rule, which you bring with assumption ASM-01", "pros": "The council sees the rules for the record that is about drivers before it is fixed", "cons": "The history's terms stay open until the council answers, so the paper cannot hand over before then"}
      ],
      "recommendation": "A — It settles both records now, puts takeovers where the kill is counted, and keeps the history long enough to answer a complaint or review a season. B is too short for a review; C holds the paper on a second outside answer for terms you can set yourself.",
      "rests_on": "the history is readable only by the head of operations and the dispatch desk lead, and the timing record is visible to ops in the peak report [observed: outline Q5]; the kill counts dispatchers taking over more than 20% of peak allocations [observed: outline Q10]",
      "answer": "A — History kept 12 months, basis operating the driver partnership. Timing record kept 24 months, not-personal, and it holds takeovers.",
      "answered_by": "owner",
      "carried_from": "readiness Q8"
    },
    {
      "id": "Q20",
      "targets": ["C8"],
      "question": "How are a driver's decline and a dispatcher's takeover or reassign made safe before they change a request?",
      "scenario": "Open question OPQ-09, for the two untrusted inputs the candidate names: a driver's decline (stored in the per-driver history, and it returns the request to requested) and a dispatcher's takeover or reassign (it changes the request's state and its driver). Requirements REQ-08 and REQ-13 already refuse a decline from a driver who does not hold the ride and a stale dispatcher action; the handling rule itself is unsettled. The contract gives the kind security-handling to the security engineer, while the candidate names you as the owner of OPQ-09: answer it yourself, or say you will bring the security engineer's answer.",
      "example": "A driver's decline is accepted only from the driver who holds that allocation, and a dispatcher's takeover or reassign only from a dispatcher on shift, and each only for the state they saw; anything else is refused and changes nothing.",
      "options": [
        {"id": "A", "text": "Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing", "pros": "One rule covers both inputs and matches REQ-08 and REQ-13", "cons": "A dispatcher off shift who sees a problem cannot act"},
        {"id": "B", "text": "As A, and every accepted decline and dispatcher action is also kept with who made it and when", "pros": "The base rule's review and a complaint can see who changed a request", "cons": "A new record of dispatchers' actions: a data flow with its own retention and basis to decide"},
        {"id": "C", "text": "As A, but any dispatcher account may act, on shift or not", "pros": "The desk lead can step in from home", "cons": "Widens who can change a ride beyond the people working the peak"}
      ],
      "recommendation": "A — It is the rule REQ-08 and REQ-13 already need, stated once for both inputs. B adds a record whose terms nobody has decided; C widens who can change a ride.",
      "rests_on": "a decline counts only from the driver holding that allocation, and an action applies only to the state the dispatcher saw [observed: docs/prd/INIT-PEL-002/1.md CTR-01, CTR-02]",
      "answer": "A — Accepted only from the driver who holds the allocation, or from a dispatcher on shift, and only for the state they saw; anything else is refused and changes nothing. (The security engineer's call: Vikram Iyer, security engineer, confirmed A to the PM by message on 2026-12-23; brought by the PM.)",
      "answered_by": "owner",
      "carried_from": "readiness Q9"
    },
    {
      "id": "Q21",
      "targets": ["C6"],
      "question": "Has the driver partner council agreed a base rule for automatic allocation, and if not yet, who brings its answer and by when?",
      "scenario": "Assumption ASM-01, the kill assumption: the chosen shape (decision PDC-04) allocates every request by the council's base rule, and must-hold line OBJ-01 says allocation follows it; if the council agrees no base rule, the shape goes back to the shape choice. It is an outside party's answer (the council, chair Ramesh Pawar), so only you can bring it; the council has not been consulted and meets monthly, and in the outline (Q11) you asked for the January agenda and set the prd gate as the deadline. Requirements REQ-02, REQ-06 and REQ-09 rest on it.",
      "example": "ASM-01 stays open: the PM brings the driver partner council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if the council agrees no base rule, the shape goes back to the shape choice.",
      "options": [
        {"id": "A", "text": "Confirmed: the council has agreed a base rule, and you bring its words (declared by the council)", "pros": "The shape and REQ-02 stand as written; the rule's words go into the PRD", "cons": "Only true if the council has met on it; it has not been consulted yet"},
        {"id": "B", "text": "Refuted: the council will not agree a base rule for automatic allocation", "pros": "Known now, before more work is spent on this shape", "cons": "The shape goes back to the shape choice: reshape, through the outline"},
        {"id": "C", "text": "Open — you bring the council's answer from its January meeting, by the prd gate; it waits in the decision packet and does not hold this loop", "pros": "The paper goes on while the council meets, as you set in Q11", "cons": "If the council says no at the gate, the work done after this round on this shape is reshaped"}
      ],
      "recommendation": "C — The council has not been consulted and next meets in January, so the answer cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need an answer the council has not given yet.",
      "rests_on": "the council has not yet been consulted and meets every month [observed: intake § Context, Drivers]; the PM brings the council's base rule by the prd gate, having asked for the January agenda [observed: outline Q11]",
      "answer": "C — ASM-01 stays open. I bring the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate; if no base rule, the shape goes back to the shape choice.",
      "answered_by": "owner",
      "carried_from": "readiness Q10"
    },
    {
      "id": "Q22",
      "targets": ["C6"],
      "question": "Has outside counsel said whether automated allocation creates a legal duty to explain an allocation to a driver, and if not yet, who brings the reading and by when?",
      "scenario": "Assumption ASM-02: the candidate keeps \"telling a driver why a ride was allocated to them\" out of phase 1, on the belief that automated allocation creates no legal duty to explain; if counsel finds a duty, that moves into phase 1 inside the 12 weeks. It is an outside party's answer, so only you can bring it; in the outline (Q11) you sent counsel the question and set the prd gate as the deadline. Requirement REQ-10 rests on it.",
      "example": "ASM-02 stays open: the PM brings outside counsel's reading on a duty to explain an allocation to a driver, by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1.",
      "options": [
        {"id": "A", "text": "Confirmed: counsel finds no duty to explain (declared by outside counsel)", "pros": "The explanation stays out; phase 1 stands as written", "cons": "Only true if counsel has answered"},
        {"id": "B", "text": "Refuted: counsel finds a duty to explain an allocation to a driver", "pros": "Known now: telling a driver why moves into phase 1 before more is built", "cons": "Phase 1 grows inside the same 12 weeks: a new capability, its requirements and the driver's message"},
        {"id": "C", "text": "Open — you bring counsel's reading by the prd gate; it waits in the decision packet and does not hold this loop", "pros": "The paper goes on while counsel reads, as you set in Q11", "cons": "If counsel finds a duty at the gate, phase 1's scope changes late"}
      ],
      "recommendation": "C — Counsel was sent the question only when the outline was written, so its reading cannot be confirmed or refuted today; C records who brings it and by when, as your Q11 answer set. A and B need a reading counsel has not given yet.",
      "rests_on": "counsel was sent the question and the PM brings the reading by the prd gate [observed: outline Q11]; whether automated allocation creates a legal duty to explain is not known [observed: intake § Context, Whether automated allocation creates a legal duty to explain an allocation to a driver.]",
      "answer": "C — ASM-02 stays open. I bring counsel's reading by the prd gate; if counsel finds a duty, telling a driver why moves into phase 1.",
      "answered_by": "owner",
      "carried_from": "readiness Q11"
    },
    {
      "id": "Q23",
      "targets": ["C6"],
      "question": "Are drivers' availability and last known location known to the system when a request arrives, so the base rule can pick a driver?",
      "scenario": "Assumption ASM-03, a code fact: requirements REQ-01, REQ-02 and REQ-05 rest on it, and if it is false allocation needs a new source of driver availability, more work inside the 12 weeks. This lane does not read the service code; the service catalogue describes peela-drivers as \"Driver availability and last known location\", which is a description, not a check of the code. No decision of this lane rests on it: the shape, the scope and the budget stand either way. The tech lead reads the code at the impact map.",
      "example": "ASM-03 is carried to the impact map: the tech lead checks that drivers' availability and last known location are known when a request arrives; if not, allocation needs a new source of driver availability.",
      "options": [
        {"id": "A", "text": "Confirmed: the tech lead has checked the code and both are known at request time", "pros": "Settled now; the impact map starts from it", "cons": "Nobody has read the code yet, so this needs the tech lead's check before it can be chosen"},
        {"id": "B", "text": "Refuted: the tech lead has checked and one of them is not known at request time", "pros": "The extra work is known before the PRD is signed", "cons": "Allocation needs a new source of driver availability inside the 12 weeks"},
        {"id": "C", "text": "Carried to the impact map: the tech lead checks it there; if it is false, allocation needs a new source of driver availability, more work in the 12 weeks", "pros": "No wait in this lane; checked by the role that reads the code", "cons": "If false, the work grows after the PRD is signed"}
      ],
      "recommendation": "C — No decision of this lane rests on it, and the impact map is the first lane that reads the code, so carrying it puts the check with the tech lead without holding the PRD. A and B need a code check nobody in this lane can make.",
      "rests_on": "peela-drivers is described as \"Driver availability and last known location\" [observed: .prayog/service-catalog-drivestream-lab.yaml]; the tech lead confirms it at the impact map [observed: docs/prd/INIT-PEL-002/1.md ASM-03]",
      "answer": "C — Carried to the impact map; the tech lead checks it there.",
      "answered_by": "owner",
      "carried_from": "readiness Q12"
    },
    {
      "id": "Q24",
      "targets": ["C6"],
      "question": "Do you go on knowing that drivers may decline automatic allocations more often than the 11% of dispatchers' calls they refuse today, and how will it show?",
      "scenario": "Assumption ASM-04, a bet only real use settles: requirements REQ-06 and REQ-09 let a driver decline without penalty and allocate the next driver; if drivers decline more than today, declines push the median time to assignment toward the 90 s kill. Today 11% of dispatchers' calls are refused. Nothing can check it before launch.",
      "example": "ASM-04 is an accepted risk, checked at release: it shows false if declines are above 11% of peak allocations in the per-driver history over the four weeks after launch.",
      "options": [
        {"id": "A", "text": "Accepted risk: go on without a check; it shows false if declines are above 11% of peak allocations in the per-driver history over the four weeks after launch", "pros": "No delay; the signal is read from a record phase 1 keeps", "cons": "If drivers decline far more, riders wait longer and the kill may trip in the first four weeks"},
        {"id": "B", "text": "Refuted: you already know drivers will decline automatic allocations more than dispatchers' calls", "pros": "The shape plans for it now", "cons": "Declines need a limit, which only the council's base rule (assumption ASM-01) can set, so REQ-06 and REQ-09 change and the no-penalty first release is reopened"}
      ],
      "recommendation": "A — It is a bet on drivers' behaviour that only live peaks settle, and the per-driver history already counts declines, so the signal costs nothing extra. B reopens the no-penalty rule you chose in Q8 on a belief no data supports yet.",
      "rests_on": "today 11% of dispatchers' calls are refused [observed: intake § Context, Today a driver can refuse a dispatcher's call; 11% of calls are refused.]; a driver may decline without penalty in the first release [observed: outline Q8]",
      "answer": "A — Accepted risk, checked at release: false if declines are above 11% of peak allocations over the four weeks after launch.",
      "answered_by": "owner",
      "carried_from": "readiness Q13"
    },
    {
      "id": "Q25",
      "targets": ["C4"],
      "question": "On what basis do dispatchers on shift see each allocation (ride, driver) and the base rule's reason in plain terms?",
      "scenario": "Your outline answer Q6 (decision PDC-06) settled what dispatchers see: each allocation and the rule's reason in plain terms, e.g. \"longest-waiting nearby driver\", never a driver's history numbers or declines. Its basis was never decided: the candidate's manifest says the exposure's basis is asked in open question OPQ-07, but OPQ-07 asks only about the two records' retention and basis, not about what dispatchers see. The exposure names a driver and a reason drawn from their idle time and location, so it is personal data shown to internal staff, and readiness row H1 (manifest honesty) fails until its basis is settled.",
      "example": "Dispatchers on shift see each allocation (ride, driver) and the base rule's reason in plain terms while the allocation is live; basis: operating the driver partnership.",
      "options": [
        {"id": "A", "text": "Basis: operating the driver partnership, the same basis as the per-driver history; shown only to dispatchers on shift, only while the allocation is live", "pros": "One basis for everything about drivers; matches who sees it and why (stepping in)", "cons": "Ties the exposure to the history's basis, so a change to one is a change to both"},
        {"id": "B", "text": "Basis: the driver's consent, asked when the driver goes online", "pros": "The driver chooses whether dispatchers see the reason", "cons": "A new consent step in the driver's surface that phase 1 does not have: new scope, and a driver who says no cannot be stepped in for"}
      ],
      "recommendation": "A — Dispatchers see it only to step in on a live ride, which is the partnership's operation, and it uses the basis you set for the drivers' records. B adds a consent surface phase 1 does not have.",
      "rests_on": "dispatchers see each allocation and the rule's reason in plain terms, never history numbers or declines [observed: outline Q6]; the exposure's basis is declared as asked in OPQ-07 while OPQ-07 asks only about the two records [observed: docs/prd/INIT-PEL-002/1.md manifest exposures, OPQ-07]",
      "answer": "A — Basis operating the driver partnership; shown only to dispatchers on shift while the allocation is live.",
      "answered_by": "owner",
      "carried_from": "readiness Q14"
    },
    {
      "id": "Q26",
      "targets": ["C4"],
      "question": "What does message MSG-12 tell a person whose takeover or reassign is refused because they are not a dispatcher on shift?",
      "scenario": "Open question OPQ-10 (blocking, yours), raised by the revise: requirement REQ-17 refuses a takeover or reassign from anyone who is not a dispatcher on shift and changes nothing, under the handling rule of decision PDC-20 (the security engineer's rule you brought in Q9). Its message MSG-12 has no settled meaning yet: it must say what happened and what the person can do next, and the candidate cannot choose that next step alone. The person refused may be an off-shift dispatcher, the dispatch desk lead or the head of operations; the candidate defines no shift roster and no way to start a shift, so the next step must not presume either.",
      "example": "MSG-12 — a takeover or reassign comes from someone not a dispatcher on shift: says the action was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; for example \"Only dispatchers on shift can take over or reassign a ride. Ask the dispatcher on shift.\"",
      "options": [
        {"id": "A", "text": "MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift", "pros": "Names what happened and a next step anyone refused can take, like the other dispatcher messages, message MSG-07 through message MSG-11; presumes no new surface", "cons": "Does not name who is on shift, so the person finds them on the desk"},
        {"id": "B", "text": "As A, and MSG-12 also names the dispatchers on shift now", "pros": "The person knows whom to ask at once", "cons": "Presumes the console knows and shows who is on shift by name, a surface the candidate does not have: new scope hidden in a message"},
        {"id": "C", "text": "MSG-12 says the action was refused because they are not on shift, and to start their shift before acting", "pros": "An off-shift dispatcher can act themselves", "cons": "Presumes a \"start shift\" action the candidate does not define, and gives the desk lead and head of operations no next step"}
      ],
      "recommendation": "A — It is the candidate's own default and follows the same rule as the other dispatcher messages (message MSG-07 through message MSG-11), what happened and the next step, with a step every refused person can take. B and C each presume a console surface (a shift roster, a start-shift action) the candidate does not have.",
      "rests_on": "a takeover or reassign from anyone not a dispatcher on shift is refused and changes nothing [observed: docs/prd/INIT-PEL-002/1.md REQ-17, PDC-20]; dispatchers' messages each name what happened and the next step [observed: Q7]; the candidate defines no shift roster or start-shift action [observed: docs/prd/INIT-PEL-002/1.md requirements, messages]",
      "answer": "A — MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift.",
      "answered_by": "owner",
      "carried_from": "readiness Q15"
    },
    {
      "id": "Q27",
      "targets": ["C6", "C4"],
      "question": "Does the kill line count every takeover in the per-request timing record, or only the takeovers a dispatcher chooses?",
      "scenario": "The red team attacked candidate 1's kill (decision PDC-10, your outline answer Q10): it fails if dispatchers take over more than 20% of peak allocations, counted from the per-request timing record (contract CTR-03; decision PDC-19, your readiness answer Q8). The kill is meant to show that dispatchers do not trust the system's allocations. But phase 1 also sends rides to a dispatcher by design: requirement REQ-14 has a dispatcher take over (state STA-03, taken-over) every allocated ride whose driver goes offline or whose rider cancels before pickup, including the request cancelled while still requested that a driver then gets (decision PDC-12), and the ride is flagged to them by message MSG-09. CTR-03 records only that a takeover happened, not why. So those forced takeovers count toward the 20% with the takeovers a dispatcher chooses. The kill could fire on allocations dispatchers trust, or a real loss of trust could hide among the forced ones. The brief gives no rate for a driver going offline after assignment or a cancellation after assignment, so how close the forced cases come to 20% is not known. This question reopens your kill (PDC-10) and the timing record (PDC-19), which only you decide. Your answer decides whether candidate 2 is a rival or a no-rival record.",
      "example": "Kill (PDC-10, as amended by Q16): fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch. The per-request timing record holds each takeover's cause, flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen, so the kill counts only chosen takeovers (PDC-19).",
      "options": [
        {"id": "A", "text": "Rival: the per-request timing record also holds why each takeover happened: flagged (driver offline, cancelled before pickup, or no driver within 90 s, message MSG-09) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations. The numbers stay 20% and 90 s.", "pros": "The kill counts only what it is meant to: dispatchers not trusting the system's allocations. It holds whatever the forced rate turns out to be, and the phasing stays as you set it (Q2, Q9)", "cons": "One more field in the timing record, and candidate 2 goes through readiness and the comparison with candidate 1"},
        {"id": "B", "text": "Rival: re-allocation when an allocated driver goes offline or the ride is cancelled before pickup comes into phase 1 (the may-flex item, was scope item SCP-04), so those rides are never taken over by hand. The kill stays as written", "pros": "Removes the forced takeovers from the kill and from the desk, which also serves the second city", "cons": "Reopens the phasing you set in Q2 and Q9 (decisions PDC-02, PDC-09, PDC-12), and adds work inside the same 12 weeks"},
        {"id": "C", "text": "No rival on this point: the kill counts every takeover, as candidate 1 has it. You read the 20% knowing it includes the forced cases", "pros": "No change. Candidate 2 is the no-rival record", "cons": "The kill's signal stays mixed. If forced takeovers are common at peak, the kill may fire on a trusted system or miss distrust"}
      ],
      "recommendation": "A — It makes the kill measure what you set it to catch, without moving any phase 2 work forward, and it stays right whatever the forced rate is. B costs scope inside the 12 weeks that you already declined in Q9. C leaves the kill counting rides that phase 1 sends to the desk by design.",
      "rests_on": "in phase 1 a dispatcher takes over every allocated ride whose driver goes offline or whose rider cancels before pickup [observed: docs/prd/INIT-PEL-002/1.md REQ-14]; the timing record holds requested, allocated, taken over and cancelled before allocation, with no cause [observed: docs/prd/INIT-PEL-002/1.md CTR-03]; the kill is counted from that record [observed: readiness Q8]; the kill is meant to show allocations that are not trusted or not fast [observed: outline Q10]; you kept re-allocation in phase 2 [observed: outline Q2, Q9]",
      "answer": "A. The per-request timing record holds each takeover's cause: flagged (driver offline, cancelled before pickup, or no driver within 90 s) or chosen by a dispatcher. The kill counts only chosen takeovers over 20% of peak allocations; 20% and 90 s stay. The kill should measure distrust, not the work phase 1 sends to the desk by design.",
      "answered_by": "owner",
      "carried_from": "readiness Q16"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
