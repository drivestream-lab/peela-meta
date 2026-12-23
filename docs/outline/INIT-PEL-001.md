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
model: claude-opus-5-5
---

# Outline — INIT-PEL-001: every ride request gets a driver without a dispatcher, at peak too

## job

**Job 1 (rider-gets-a-driver):** a rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing (the PM's wording, Q3).
**Job 2 (dispatcher-steps-in):** a dispatcher can take over or reassign any single request from the ops console (Q3).

Who hurts: riders at peak wait a median 3 min 40 s for an assignment (9 min at the 90th percentile), and 19% of peak requests are cancelled before any driver is assigned; peela loses about 470 rides a day (about ₹82 lakh a year in commission); drivers report idle waits and dispatcher-dependent assignments (44% say assignments are unfair). Problem evidence (C11, observed, from the intake's context): the desk tops out near 630 assignments an hour against about 680 requests an hour at peak. Today a dispatcher picks a nearby online driver in the ops console and assigns each ride by hand.

Shapes considered (C3, Q3): **automatic allocation with step-in** (chosen); assisted dispatch (not chosen: keeps the desk's ceiling); open offer to nearby drivers (not chosen: rewards the nearest, fastest phones, the survey's top complaint); allocation without step-in (not chosen: step-in is the safety net for a fairness rule drivers have not lived with yet); no build, growing the desk (not chosen: the cost the objectives say to hold flat, and a second desk for a second city).

## actors

- **Rider** — makes a ride request in the rider app, may change its pickup point while it is open or offered, may cancel before or after a driver accepted (Q9, Q10, Q13).
- **Driver** (an online driver) — receives an offer from the allocation or from a dispatcher, accepts or declines it with no penalty in the first release (Q11); may cancel before pickup after accepting; is told when the rider cancels and stays online for the next offer (Q10).
- **Dispatcher** — sees every open request and its allocated driver in the ops console; takes over or reassigns any request; takes requests from the desk's queue, oldest first, holds them, offers them to a driver, and can put them back in the queue (Q11, Q12).
- **Dispatch desk lead** (Farhan Sheikh) — decides when the desk steps in; reads the per-driver record to answer a driver's complaint (Q4, Q5); takes over a request a dispatcher holds once its 2-minute overdue flag fires (Q14).
- **Acting desk lead** (whoever is acting as desk lead on a shift) — may take over an overdue held request, and nothing more: never reads the per-driver record; a complaint raised on their shift waits for the desk lead (Q14, Q15).
- **Head of operations** (Anika Rao) — raised the brief; reads the per-driver record to answer complaints; owns the ops dashboard measures.
- **Driver partner council** (chair Ramesh Pawar) — agrees the base fairness rule; receives a monthly summary with no driver names (Q5).
- **Legal** (outside counsel) — says whether automated allocation creates a duty to explain an allocation (parked).
- **Riders whose request finds no driver** — their request reaches needs a dispatcher (Q6).

Exposures and data flows are in the manifest (Q4, Q5, Q8, Q11, Q12, Q14, Q15).

## outcome

A rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing; a dispatcher can still take over or reassign any single request. It serves FY 2027 objectives 1 and 2 (12,000 rides a day; a second city without a second desk). It must hold OBJ-01 (the council's base fairness rule), OBJ-02 (dispatcher step-in, and the system stops offering a held request) and OBJ-03 (no decline penalty in the first release). The first release must carry SCP-01 and SCP-03; SCP-02 and SCP-04 may flex (Q2).

## non-goals

Out of scope (brief, Q2): fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch itself; dispatcher staffing. Each with its why in `scope`.

## success-measure

Counted on the ops dashboard, at peak, over the four weeks after launch (Q8): median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. Counting requests that reach needs a dispatcher and declined or unanswered offers is a new data flow to the ops dashboard (a seam for the PRD).

**Guardrail** (Q8): 30-day driver churn not above 8.5% over the same weeks; no more than 44% of drivers saying assignments are unfair in the driver pulse survey four weeks after launch (ops runs the pulse; the quarterly survey runs September, December, March, June — Anika Rao, via the PM, Q8).

## why-now

A national competitor launches in the city in April 2027, and riders compare pickup times first; FY 2027 objectives 1 and 2 cannot be met with hand assignment (about 15 dispatchers a peak shift at 12,000 rides a day, and a second desk for a second city). If nothing ships, harm is high: riders keep waiting and cancelling at peak (about ₹82 lakh a year lost), and the operator still cannot grow or open a second city without growing the desk (C2, brief).

## kill-assumption

Fails if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher, or more than 25% of offers are declined or unanswered (Q8). The wrong behaviour: the rule offers rides drivers refuse, so requests cycle and fall back to the desk. The brief's main claim — that the desk's hand assignment is the bottleneck — is observed (the intake's context: 630 an hour against 680). The checkable fact the shape dies on — that the council agrees a base fairness rule — is parked with the council, due by the prd gate.

## states

The primary entity is the **ride request** (Q6, amended on reshape by Q9–Q13, carried from readiness Q2, Q3, Q10, Q11, and Q13 asked; amended again by Q14, carried from readiness Q16):

- **open** — no driver offered or assigned; the rider creates it; the allocation moves it to offered; the assigned driver going offline or cancelling before pickup returns it here, or to needs a dispatcher while SCP-04 waits (Q10).
- **offered** — put to one driver; the driver accepts (assigned) or declines, and an unanswered offer counts as a decline (back to open, next driver) (Q6).
- **assigned** — a driver accepted, on an allocation offer or a dispatcher's offer; time to assignment ends here (Q11).
- **cancelled before assignment** — the rider cancelled while the request had no driver: open, offered or needs a dispatcher; counted in the under-6% measure; a dispatcher holding it sees the cancel and does nothing (Q9).
- **needs a dispatcher** — the desk has it, in its queue (held by no one, oldest first) or held by one named dispatcher; the allocation stops offering it; only the holder offers it to a driver, whose accept moves it to assigned and whose decline or no answer leaves it here; a holder can put it back in the queue; once the 2-minute overdue flag fires on a held request, the dispatch desk lead (or the acting desk lead) may take it over and becomes its holder, and the dispatcher who held it is told (Q11, Q12, Q14).
- **cancelled after assignment** — the rider cancelled after a driver accepted and before pickup; the request ends there; the driver is told and stays online; not counted as cancelled before assignment (Q13).

The PM's intent for the two limits, for the PRD to confirm (not outline thresholds, Q6): an offer unanswered for about 15 s counts as a decline; a request goes to needs a dispatcher after three declined or unanswered offers, or 60 s without an assignment, whichever comes first.

Lifecycle (C9, Q7): **create** in (SCP-01); **change** in — only the pickup point, only while open or offered: it withdraws any offer and allocation starts again (SCP-01); car type and drop-off do not change, the rider cancels and requests again; **retire** in — the request leaves allocation once assigned, cancelled before assignment, or cancelled after assignment (SCP-01, SCP-04); **dependency lost** in — the driver going offline (SCP-04, may flex), and while the allocation is unavailable every open request goes to needs a dispatcher and the desk assigns by hand (SCP-03).

## budget

12 weeks in total, by the competitor's April 2027 launch in the city — the PM's statement of worth, not an estimate (Q1).

## scope

Intent: every ride request gets a driver without a dispatcher, at peak too (Q2). In: SCP-01, SCP-02, SCP-03, SCP-04 — "the ride cancelled before pickup" in SCP-04 is either party's cancel after a driver accepted (Q10) (first release must: SCP-01, SCP-03; may flex: SCP-02 beyond the base rule, SCP-04). Out: seven items, each with why, in the manifest. Later (phase 2): consequences for frequent declines (after the council); a driver-facing explanation (after legal); fairness tuning beyond the base rule; showing the drop-off area before acceptance if post-accept cancellations rise (Q4); SCP-04 if it flexed. Settled by Q2 (and Q4 for the drop-off item).

## assumptions

None: every fact a recommendation rested on is observed (the intake's context or the PM's answers). The problem's evidence is observed. Two facts the PM cannot answer are parked (manifest `parked`): the council's base fairness rule, and legal's reading of any duty to explain an allocation — both due by the prd gate.

## adjacent

None: there are no live PRDs in `docs/prd/`.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q3 | Job written without the brief's solution words; the PM tightened job 1 to "assigned" |
| C2 | settled | — | Brief: competitor launches April 2027; objectives 1 and 2 need allocation that scales |
| C3 | asked | Q3 | Five shapes; automatic allocation with step-in chosen; bundle kept together |
| C4 | asked | Q4 | Exposures (Q4, Q5, Q11, Q12, Q14) and data flows (Q5, Q8, Q15) accepted; actors added (desk lead, acting desk lead) |
| C5 | settled | — | No live PRDs in docs/prd/ |
| C6 | asked | Q8 | Kill: more than 20% to needs a dispatcher or more than 25% of offers refused; council rule parked |
| C7 | asked | Q8 | Brief's success lines on the ops dashboard; guardrail churn 8.5% and pulse survey 44% |
| C8 | asked | Q6 | Six states of the ride request with movers; amended on reshape by Q9–Q12 and Q14 (carried from readiness) and Q13 |
| C9 | asked | Q7 | All four stages in, each with its SCP items |
| C10 | asked | Q1 | 12 weeks, by April 2027 |
| C11 | settled | — | Brief: 680 requests an hour against 630; 19% cancelled; ₹82 lakh a year; hand assignment today |
| C12 | asked | Q2 | In SCP-01–04 (must SCP-01, SCP-03); later and out named; SCP-04's cancel read by Q10 |

## questions

### Q1 — Appetite for INIT-PEL-001 (round 1; targets: C10; decision: budget)

- question: How many weeks is INIT-PEL-001 (the automatic driver allocation initiative) worth to you, in total, and by when?
- when: C10 (the budget check) sets the appetite before any shape is chosen; it is your statement of worth, never an estimate, and nothing is checked against it later. The brief already settles the problem (C11: 19% of peak requests cancelled before assignment, about 470 lost rides a day, about ₹82 lakh a year) and why now (C2: a competitor launches in the city in April 2027; the FY 2027 objectives cannot be met by hand assignment). The candidate shapes, listed here and not chosen until round 2: the system allocates each request to one driver and dispatchers step in from the ops console (the brief's way); the system proposes a ranked driver and a dispatcher confirms it; each request is offered to nearby online drivers and the first to accept gets it; or no build (grow the desk to about 15 dispatchers a peak shift).

| option | text | pros | cons |
|---|---|---|---|
| **A** | 12 weeks, by the competitor's April 2027 launch | Lands before riders start comparing pickup times with the competitor; leaves room for the council's monthly meeting to be consulted before launch | Tight for a fairness rule the council has not yet seen; the first phase must be narrow |
| **B** | 8 weeks, by mid-February 2027 | Earliest relief for the peak queue and the lost rides; a buffer before April | Leaves about two council meetings for agreeing what "fair" means; the likeliest to push fairness or step-in to a later phase |
| **C** | 20 weeks, by mid-May 2027 | Room for the council, legal's reading and a full step-in flow in one go | Lands after the competitor's April launch; about ₹22,500 a day of commission keeps being lost meanwhile |

- example: Appetite for INIT-PEL-001: 12 weeks in total, by the competitor's April 2027 launch in the city. The PM's statement of worth, not an estimate.
- recommendation: A — The competitor's April 2027 launch is the date that matters to riders, and 12 weeks reaches it while leaving time to consult the driver partner council, which meets monthly. B squeezes the council; C arrives after the competitor.
- rests-on: a national competitor launches in this city in April 2027 [observed: intake § Context, Why now]; lost commission is about ₹22,500 a day, ₹82 lakh a year [observed: intake § Context, Today, in numbers]; ops has agreed to consult the driver partner council, which meets every month, before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]
- answer (owner): "A — 12 weeks in total, by the competitor's April 2027 launch in the city. My statement of worth, not an estimate. Why: launching before the competitor is what riders will compare us on, and 12 weeks still lets the driver partner council meet on what "fair" means before launch; I'll accept a narrow first release to hold it."
- answered-by: owner

### Q2 — Scope and phases for INIT-PEL-001 (round 1; targets: C12; decision: scope-change)

- question: What does INIT-PEL-001 (the automatic driver allocation initiative) take on in its first release, what is out, and what waits for a later phase?
- when: C12 (the scope check) fixes what the item takes on before a shape is chosen. The brief names the intent ("every ride request gets a driver without a dispatcher, at peak too"), four in-scope items and six out-of-scope items, but no later phase. Two of its open facts bear on phasing: whether a driver who declines too often faces any consequence, and whether automated allocation creates a legal duty to explain an allocation to a driver (legal not yet asked). Your Q1 answer accepts a narrow first release to hold 12 weeks. The in-scope items as proposed: scope item SCP-01, allocate a driver to each new ride request; scope item SCP-02, an allocation rule fair to drivers, as the driver partner council agrees it; scope item SCP-03, dispatchers step in from the ops console (take over or reassign); scope item SCP-04, what happens when an allocated driver goes offline or the ride is cancelled before pickup. Out in every option: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch. You may also accept part of an option (for example, move one SCP item to later).

| option | text | pros | cons |
|---|---|---|---|
| **A** | First release SCP-01 to SCP-04; later: consequences for drivers who decline too often, and a driver-facing explanation of an allocation (both wait on the council and legal); out also: how many dispatchers stay and where the rest go (an ops staffing decision, not product) | A standalone first release: every request allocated, fairly, with step-in and the offline and cancel cases; keeps ops' promise to consult the council before changing how rides are given out | The decline loophole stays open in phase 1 (today 11% of dispatcher calls are refused); if legal finds an explanation duty, phase 2 becomes urgent |
| **B** | First release SCP-01, SCP-03, SCP-04 with an interim rule (nearest driver, longest idle first); later: the council-agreed fairness rule SCP-02, decline consequences and the driver-facing explanation | Narrowest first release; not held by the council's timing | Changes how rides are given out before the council is consulted, against ops' commitment; the guardrail "drivers must not feel it is less fair" is at risk from day one |
| **C** | One phase, nothing later: SCP-01 to SCP-04 plus decline consequences and the driver-facing explanation | Drivers get the whole rule set at once; no phase 2 | Waits on two answers nobody has yet (the council on declines, legal on explanation); the widest scope against a 12-week appetite |

- example: Scope of INIT-PEL-001 — intent: every ride request gets a driver without a dispatcher, at peak too. In: SCP-01 allocate a driver to each new ride request; SCP-02 an allocation rule fair to drivers as the council agrees it; SCP-03 dispatchers take over or reassign from the ops console; SCP-04 an allocated driver going offline, or the ride cancelled before pickup. Later: consequences for frequent declines; a driver-facing explanation of an allocation. Out: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; onboarding and payouts; the second city's launch; dispatcher staffing.
- recommendation: A — It is the narrowest first release that is useful on its own and still keeps the promise to consult the council before allocation changes; the two items that wait depend on answers from the council and legal. B breaks that promise, and C waits on both answers inside 12 weeks.
- rests-on: ops has agreed to consult the driver partner council before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]; whether drivers may decline too often, and with what consequence, is not known yet [observed: intake § Context, Not known yet]; whether automated allocation creates a legal duty to explain an allocation is not known and legal has not been asked [observed: intake § Context, Not known yet]; a narrow first release is acceptable within 12 weeks [observed: Q1]
- answer (owner): "First release must have: scope item SCP-01 (allocate a driver to each new ride request) and scope item SCP-03 (dispatchers take over or reassign from the ops console). In the first release, may flex: scope item SCP-02 — the first release ships the council-agreed base fairness rule; tuning beyond that base rule may move to phase 2. Scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) is in scope and may flex to phase 2 if the 12 weeks need it — until then dispatchers handle those cases by hand from the ops console. Decline in the first release: a driver may decline an allocated ride; it goes to the next eligible driver; no penalty for declining in the first release. Later (phase 2): consequences for drivers who decline too often (after the council); a driver-facing explanation of an allocation (after legal); fairness tuning beyond the base rule; SCP-04 if it flexed. Out: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch; dispatcher staffing (an ops decision, not this product). Why: SCP-01 and SCP-03 are the release — automatic allocation with a human override is what beats the desk's ceiling before April; keeping the council's base rule in the first release keeps our promise to consult them before changing how rides are given out; the offline/cancel cases are rare enough that dispatchers can carry them for a few weeks."
- answered-by: owner

### Q3 — The job and the shape for INIT-PEL-001 (round 2; targets: C1, C3; decision: shape)

- question: Is the job written right, and which shape does INIT-PEL-001 (the automatic driver allocation initiative) take: both jobs together in one shape, one job alone, or no build?
- when: C1 (job, not solution) and C3 (the solution-versus-job fork) are put to you because the brief names its own solution, and its ask holds two jobs. Job 1, rider gets a driver: a rider asking for a car now gets one online driver within seconds, at peak too, and the operator serves more requests without growing the desk. Job 2, dispatcher steps in: a dispatcher can take over or reassign any single request from the ops console. Fairness to drivers is not a job of its own here: it is a line every shape must keep (scope item SCP-02, the council's base rule), and declines go to the next eligible driver with no penalty (your Q2 answer). Two jobs make a bundle, so one shape below does a job alone and you decide split or keep together. Your Q2 answer already makes scope item SCP-01 (allocate a driver to each new ride request) and scope item SCP-03 (dispatchers take over or reassign) the first release; this question picks how the actor gets them. These jobs are my rewrite of the brief's sentence, so confirm them or correct them in your reply.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Automatic allocation with step-in: the system gives each request to one online driver under the base fairness rule, and a dispatcher can take over or reassign any request (both jobs) | No dispatcher is needed per request, so the desk's ceiling no longer limits peak; the human override stays; matches your first release | The fairness rule now decides every ride, so the council's base rule must be agreed before launch |
| **B** | Assisted dispatch: the system proposes a ranked driver for each request and a dispatcher confirms it in the ops console (both jobs, the desk stays in the loop) | Every ride still has a human decision; drivers keep dealing with the desk they know | Each request still needs a dispatcher's action, so the desk's size still bounds peak throughput and objective 2 (a second city without a second desk) is not met |
| **C** | Open offer: each request is shown to nearby online drivers and the first to accept gets it; dispatchers step in from the console (both jobs) | Drivers choose their rides; no allocation rule to agree up front | Favours the fastest phones and the drivers already closest, which is the survey's top complaint; harder to hold a fairness rule the council agrees |
| **D** | Split, job 1 alone: automatic allocation with no dispatcher step-in; step-in waits for a later phase | The smallest build; the fastest route to the April 2027 date | No human override when an allocation goes wrong, against the brief and your Q2 answer that step-in is in the first release |
| **E** | No build: grow the desk to about 15 dispatchers a peak shift | No change for drivers; nothing to agree with the council | The desk costs more each year, objective 2 still needs a second desk, and the wait at peak stays tied to staffing |

- example: Job 1 (rider gets a driver): a rider asking for a car now gets one online driver within seconds, at peak too, without the desk growing. Job 2 (dispatcher steps in): a dispatcher can take over or reassign any single request from the ops console. Chosen shape: automatic allocation with step-in, under the council-agreed base fairness rule; not chosen: assisted dispatch, open offer, allocation without step-in, and growing the desk.
- recommendation: A — It is the only shape that removes the dispatcher from each request, and that is what the desk's ceiling and objective 2 need, while it keeps the override you put in the first release. B keeps the ceiling, C works against the drivers' top fairness complaint, D drops step-in, and E grows the cost the objectives say to hold flat.
- rests-on: the desk tops out near 630 assignments an hour against about 680 requests an hour at peak, at about 70 an hour per dispatcher [observed: intake § Context, Today, in numbers]; 12,000 rides a day would need about 15 dispatchers a peak shift, and a second city its own desk [observed: intake § Context, Why now]; drivers' top complaints are long idle waits while newer drivers got rides, and being sent across the city for a pickup [observed: intake § Context, Drivers]; the cost of operations per ride, the desk included, is to be held flat or lower [observed: intake § Context, objective]; step-in is in the first release and declines carry no penalty [observed: Q2]
- answer (owner): "A — automatic allocation with step-in, under the council-agreed base fairness rule. Your two jobs are right, with one tightening to job 1: "a rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing" (assigned, not just shown). Job 2 as you wrote it. Keep the two jobs together in one shape — no split: step-in is our safety net for a fairness rule drivers haven't lived with yet. Not chosen: assisted dispatch (keeps the desk's ceiling), open offer (rewards the nearest, fastest phones — the survey's top complaint), allocation without step-in, growing the desk."
- answered-by: owner

### Q4 — What an allocated driver and a dispatcher see in INIT-PEL-001 (round 2; targets: C4, C12; decision: exposure)

- question: In INIT-PEL-001 (the automatic driver allocation initiative), what does a driver see of the rider when a ride is allocated, and what do dispatchers see of the system's allocations?
- when: C4 (actors can act) asks who else sees or receives what the chosen shape (automatic allocation with step-in, your Q3 answer) does. Round 2 now has three questions, not two: exposures and data flows are separate decisions, so the data the shape keeps comes next as its own question. Two exposures change with the shape. The first: an allocated driver now gets the rider's details from the system, not from a dispatcher's call, and may decline with no penalty (your Q2 answer), so whatever the offer shows before the driver accepts is seen by drivers who then decline. The second: dispatchers now see allocations they did not make, which step-in (scope item SCP-03, dispatchers take over or reassign) needs. Actors the brief leaves out, for you to correct: the dispatch desk lead, who decides when the desk steps in; the driver partner council, which agrees the base fairness rule; legal, not yet asked about a duty to explain an allocation; riders whose request finds no driver. Each exposure can be accepted on its own: pick an option, or mix them in your own words.

| option | text | pros | cons |
|---|---|---|---|
| **A** | The offer shows the pickup point and its distance; the rider's first name and drop-off show only once the driver accepts. Dispatchers see every open request and its allocated driver in the ops console | A declining driver learns only where the pickup is; no picking rides by destination; dispatchers can step in on any request | A driver cannot turn down a ride by destination before accepting, which may lead to later cancellations instead |
| **B** | The offer shows the pickup point, the drop-off and the rider's first name before the driver accepts. Dispatchers see every open request and its allocated driver | Drivers decide with the full picture, close to a dispatcher's call today | Every declining driver has seen the rider's name and destination; drivers can decline short rides freely, which works against the fairness rule |
| **C** | The offer as in A. Dispatchers see only requests the system flags to them (no driver found, the driver went offline, declined by several drivers) | Dispatchers see the least; their attention goes where step-in is needed | A dispatcher cannot spot a bad allocation the system did not flag, which weakens step-in as the safety net you chose in Q3 |

- example: Exposures of INIT-PEL-001: the allocation offer shows a driver the pickup point and its distance; the rider's first name and the drop-off show only after the driver accepts. Dispatchers see every open request and its allocated driver in the ops console, so they can step in on any of them.
- recommendation: A — Declines carry no penalty in the first release, so the offer should show a declining driver as little as it can and leave no room to pick rides by destination; and step-in as the safety net needs dispatchers to see every allocation. B shows more to drivers who decline, and C hides allocations from the people meant to catch them.
- rests-on: a driver may decline an allocated ride with no penalty in the first release [observed: Q2]; today a driver can refuse a dispatcher's call, and 11% of calls are refused [observed: intake § Context, Not known yet]; step-in is the safety net for a fairness rule drivers have not lived with yet [observed: Q3]; step-in means a dispatcher assigning a request themselves, or reassigning it to another driver, from the ops console [observed: intake § Context, Step in]
- answer (owner): "A. The allocation offer shows the driver the pickup point and its distance; the rider's first name and the drop-off show only once the driver accepts. Dispatchers see every open request and its allocated driver in the ops console, so they can step in on any of them. Fact (checked with Farhan Sheikh, dispatch desk lead, 2026-12-23): on a call today the dispatcher reads out the pickup point and the drop-off area (the locality, not the address); the rider's name is given only after the driver says yes. So A shows a declining driver less than today (no drop-off area); deliberate — with no decline penalty in the first release, showing the destination before acceptance would let drivers skip short rides, which works against the fairness rule. If post-accept cancellations rise, showing the drop-off area is a phase-2 tuning. Actors: add the dispatch desk lead (Farhan Sheikh) as the one who decides when the desk steps in; keep the council, legal and riders whose request finds no driver."
- answered-by: owner

### Q5 — The data INIT-PEL-001 keeps about drivers, and who sees it (round 2; targets: C4; decision: data-flow)

- question: To apply the base fairness rule, INIT-PEL-001 (the automatic driver allocation initiative) keeps a record of each driver's offers, accepts, declines and idle time: who may see it, and does a summary go to the driver partner council?
- when: C4 (actors can act) asks what data the chosen shape keeps or sends beyond the ride request. Automatic allocation with step-in (your Q3 answer) needs, per driver, a running record of offers, accepts, declines and idle time between rides: the base fairness rule (scope item SCP-02, the council-agreed base rule) cannot be applied without it. Drivers' last known location is already kept for matching, so it is not new. Declines carry no penalty in the first release (your Q2 answer), so a per-driver decline count seen on shift could become an informal penalty. How long the record is kept follows the window of the base rule the council agrees; whether keeping it creates a duty to explain an allocation to a driver is legal's to say and is not yet asked. Each flow can be accepted on its own: pick an option, or mix them in your own words.

| option | text | pros | cons |
|---|---|---|---|
| **A** | The per-driver record is used by the allocation and readable by the head of operations and the dispatch desk lead (to answer a driver's complaint), not shown to dispatchers on shift; a monthly summary with no driver names (idle-time spread, offers and declines per driver band) goes to the council | The rule can be applied and checked; the council sees whether it is fair; a decline cannot turn into a penalty on shift | Dispatchers stepping in cannot see why a driver was or was not chosen |
| **B** | As A, and dispatchers on shift also see each driver's record in the ops console | Dispatchers stepping in see the whole picture | Every dispatcher sees each driver's declines, which can become the penalty the first release rules out; the widest audience for personal data |
| **C** | The per-driver record is used by the allocation only and nobody reads it; no summary goes to the council | The least personal data seen by people | Nobody can answer a driver's fairness complaint or show the council that the rule is fair, against the guardrail that drivers must not feel it is less fair |

- example: Data flows of INIT-PEL-001: a per-driver record of offers, accepts, declines and idle time, kept for the window of the council's base fairness rule, used by the allocation and readable by the head of operations and the dispatch desk lead to answer complaints, not by dispatchers on shift. A monthly summary with no driver names goes to the driver partner council.
- recommendation: A — The council and the guardrail both need evidence that allocation is fair, and a driver's complaint needs someone who can read the record; keeping it off the shift screen stops declines becoming a penalty. B shows declines to every dispatcher, and C leaves no one able to show fairness.
- rests-on: ops has agreed to consult the driver partner council before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]; drivers' last known location is already kept by the drivers service [observed: .prayog/service-catalog-drivestream-lab.yaml, peela-drivers]; a driver may decline with no penalty in the first release [observed: Q2]; the dispatch desk lead decides when the desk steps in [observed: Q4]; whether automated allocation creates a legal duty to explain an allocation is not yet known [observed: intake § Context, Not known yet]
- answer (owner): "A, with two additions in my words: 1. The per-driver record (offers, accepts, declines, idle time) is used by the allocation and readable by the head of operations and the dispatch desk lead to answer a driver's complaint — not by dispatchers on shift. A monthly summary with no driver names (idle-time spread, offers and declines per driver band) goes to the driver partner council. 2. Addition: a dispatcher stepping in sees, for that one allocation, a one-line reason the rule gives (for example "nearest of the longest-idle drivers") — never the driver's counts. That answers your option A's con without turning declines into a penalty. 3. Addition: keep the record for the window the council's base rule uses, and never longer than 90 days, until the council agrees the window."
- answered-by: owner

### Q6 — The states of a ride request in INIT-PEL-001 (round 3; targets: C8; decision: domain-state)

- question: Which states does a ride request go through under INIT-PEL-001 (the automatic driver allocation initiative), what does each mean, and who moves it in and out?
- when: C8 (domain states) names every state of the primary entity, the ride request, before the outcome is set. The brief settles three: open ("open until a driver is assigned or the rider cancels"), assigned (a driver has accepted; time to assignment ends there) and cancelled before assignment (the rider cancels while the request has no driver), all from its glossary. It is silent on the rest: the time a request waits on one driver's answer (a declined offer goes to the next driver, glossary and your Q2 answer), what happens when no eligible driver accepts, and how a dispatcher's step-in (scope item SCP-03, take over or reassign) stops the system offering the same request at the same time. Scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) may flex to phase 2, with dispatchers handling those cases by hand until then (your Q2 answer). Round 3 has three questions: these states, then the lifecycle stages, then the success, kill and guardrail numbers.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Five states. Open: no driver yet; the rider makes it. Offered: the allocation has put it to one driver; that driver accepts (to assigned) or declines, and an offer left unanswered for a time the PRD sets counts as a decline (back to open, next driver). Assigned: a driver accepted. Cancelled before assignment: the rider cancelled while open or offered. Needs a dispatcher: no eligible driver accepted, or a dispatcher took it over or chose to reassign it; the allocation stops offering it and the dispatcher's assignment moves it to assigned. A driver going offline or the rider cancelling after assignment (SCP-04) sends it back to open, or to needs a dispatcher while SCP-04 waits | Every hand-off has one mover; the system and a dispatcher never act on the same request at once; covers the no-driver case | One more state than the brief names for dispatchers and the console to show |
| **B** | Four states: as A without needs a dispatcher; a request with no accepting driver stays open and keeps being offered until the rider cancels; a dispatcher steps in on any open or offered request directly | Fewer states; the closest to the brief's words | The system and a dispatcher can offer the same request to two drivers at once; a request nobody accepts just waits for the rider to give up, the cancellation the item exists to cut |
| **C** | As A, but a request with no accepting driver is cancelled by the system and the rider is told to try again, instead of going to a dispatcher | No request waits silently; no desk work for the no-driver case | Turns a hard-to-place ride into a lost ride; it counts against the cancelled-before-assignment measure the brief wants under 6% |

- example: States of a ride request in INIT-PEL-001: open (no driver yet; the rider makes it), offered (put to one driver; accepted, declined, or unanswered within the PRD's offer time), assigned (a driver accepted), cancelled before assignment (the rider cancelled while open or offered), needs a dispatcher (no eligible driver accepted, or a dispatcher took it over; the allocation stops offering it until the dispatcher assigns it). Offline or cancel after assignment returns it to open, or to needs a dispatcher while SCP-04 waits.
- recommendation: A — Step-in is the safety net you chose, and it works only if the system stops offering a request once a dispatcher holds it; the no-driver case then lands with a person instead of a lost rider. B lets two drivers get the same ride, and C turns hard rides into cancellations.
- rests-on: a ride request is open until a driver is assigned or the rider cancels, and assigned means accepted [observed: intake § Context, Ride request]; a declined ride goes to the next driver [observed: intake § Context, Decline]; step-in is the safety net and a dispatcher can take over or reassign any request [observed: Q3]; SCP-04 may flex to phase 2 with dispatchers handling those cases by hand [observed: Q2]; fewer than 6% cancelled before assignment is the brief's success line [observed: the intake, What success looks like]
- answer (owner): "A — the five states (open, offered, assigned, cancelled before assignment, needs a dispatcher), with your movers, and: once a dispatcher holds a request the allocation stops offering it; a driver going offline or the rider cancelling after assignment sends it back to open, or to needs a dispatcher while SCP-04 waits. My intent for the two limits, for the PRD to confirm (not outline thresholds): an offer left unanswered for about 15 seconds counts as a decline; a request goes to needs a dispatcher after three declined or unanswered offers, or 60 seconds without an assignment, whichever comes first. Why: our success line is a median under 30 s, so a request should not cycle through drivers for minutes before a person sees it."
- answered-by: owner

### Q7 — The lifecycle stages of a ride request in INIT-PEL-001 (round 3; targets: C9; decision: scope)

- question: For a ride request under INIT-PEL-001 (the automatic driver allocation initiative), which lifecycle stages does the first release take on: create, change, retire and dependency lost?
- when: C9 (lifecycle) marks each stage of the ride request in, out or n/a; a stage in or out is a scope you decide. Create is the request the rider makes, which starts allocation (scope item SCP-01, allocate a driver to each new ride request). Change is the request's details changing while it is open or offered, for example a new pickup point. Retire is the request leaving allocation: assigned, or cancelled. Dependency lost covers two cases: the assigned driver goes offline (scope item SCP-04, which may flex to phase 2 with dispatchers handling it by hand), and the allocation itself being unavailable, when open requests would otherwise wait with no one offering them. The states are your Q6 answer, with needs a dispatcher as the place a person takes over (scope item SCP-03, dispatchers take over or reassign). Each stage can be decided on its own: pick an option, or mix them in your own words.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Create in (SCP-01). Change in: a changed pickup point withdraws any offer and allocation starts again (SCP-01). Retire in: the request leaves allocation once assigned or cancelled (SCP-01). Dependency lost in: the driver going offline (SCP-04, may flex), and while the allocation is unavailable every open request goes to needs a dispatcher and the desk assigns by hand (SCP-03) | No request is stranded by an edit or an outage; the desk is the fallback it already knows how to be | The change and outage paths add work to a 12-week first release |
| **B** | As A, but change out: a request's details cannot change once made; a rider who needs a different pickup point cancels and requests again | Narrower first release; one less path to build and test | Each such case counts as a cancellation before assignment, the measure the brief wants under 6% |
| **C** | As A, but the allocation being unavailable is out: the first release has no fallback for it | Narrowest; no outage path to build | In an outage every open request waits with no one offering it, exactly the peak harm the item exists to remove, and dispatchers have no signal to take over |

- example: Lifecycle of a ride request in INIT-PEL-001: create in (the rider's request starts allocation, SCP-01); change in (a changed pickup point withdraws any offer and allocation restarts, SCP-01); retire in (the request leaves allocation once assigned or cancelled, SCP-01); dependency lost in (a driver going offline, SCP-04, may flex; and while the allocation is unavailable, open requests go to needs a dispatcher for the desk to assign by hand, SCP-03).
- recommendation: A — Step-in is the safety net you chose, and an outage is when it is most needed, so the desk should get every open request then; a changed pickup should not cost a cancellation. B counts edits against the 6% line, and C leaves requests stranded in an outage.
- rests-on: a request goes to needs a dispatcher when no eligible driver accepts, and the allocation stops offering it there [observed: Q6]; step-in is the safety net for a rule drivers have not lived with yet [observed: Q3]; SCP-04 may flex to phase 2 with dispatchers handling it by hand [observed: Q2]; fewer than 6% cancelled before assignment is the brief's success line [observed: the intake, What success looks like]
- answer (owner): "A — create in, change in (only the pickup point, and only while the request is open or offered: it withdraws any offer and allocation starts again), retire in, dependency lost in (the driver going offline under SCP-04, which may flex; and while the allocation is unavailable every open request goes to needs a dispatcher and the desk assigns by hand). Why: an outage at peak is exactly when the desk must get every request, and a rider fixing a wrong pin should not count as a cancellation. Other request details (car type, drop-off) do not change once made — the rider cancels and requests again; that is rare and acceptable."
- answered-by: owner

### Q8 — Success, kill and guardrail numbers for INIT-PEL-001 (round 3; targets: C6, C7, C4; decision: success)

- question: What does INIT-PEL-001 (the automatic driver allocation initiative) count as success, what number says the chosen shape has failed, and what must not get worse?
- when: C7 (success is measurable) needs an outcome for the actor, what is counted, the threshold, the window, where the count lands, and a guardrail; C6 (kill assumption) needs a "fails if" threshold and what the shape does wrong if it fails. The brief gives the success lines (at peak, over four weeks after launch: median time to assignment under 30 s, fewer than 6% cancelled before assignment, the desk handling the same volume or more with no extra dispatchers) and a guardrail in words (drivers must not feel it is less fair; churn must not rise), but no kill number and no number for "fair". Time to assignment is already the ops dashboard's measure; counting requests that reach needs a dispatcher (your Q6 answer) and declined offers is new, so it is a new data flow to the ops dashboard for the PRD to carry. What "fair" means stays the council's, and is parked with it to the prd gate, not asked here. Today's baselines: median 3 min 40 s at peak, 19% cancelled before assignment, churn 8.5% a month, 44% of surveyed drivers saying assignments are unfair, 11% of dispatcher calls refused.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Success: the brief's three lines, at peak over the four weeks after launch, on the ops dashboard. Guardrail: 30-day driver churn not above 8.5% over the same weeks, and no more than 44% of drivers saying assignments are unfair in the first driver survey after launch. Kill: fails if, over the first two weeks at peak, more than 25% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered; the wrong behaviour is a rule that offers rides drivers refuse, so requests cycle and fall back to the desk | Uses your numbers for success; the guardrail holds today's baselines; the kill shows within two weeks, before the four-week success window ends | The 25% kill lines are my numbers, not yours; the survey guardrail waits on the next survey date |
| **B** | Success as A. Guardrail: churn not above 8.5% only. Kill: fails if the median time to assignment at peak is above 60 s after two weeks | The simplest set to count; all from the ops dashboard and churn | The kill cannot tell a refused-rides rule from a slow one; no fairness number at all against a fairness promise |
| **C** | Success as A, plus objective 3 directly: more than 70% of drivers say assignments are fair in the first survey after launch. Guardrail and kill as A | Ties the item to the board's fairness objective, not only to holding the line | A 26-point swing from today in one survey is a hard bar for a first release whose fairness rule is only the council's base rule |

- example: Success for INIT-PEL-001, at peak over the four weeks after launch, on the ops dashboard: median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. Guardrail: 30-day driver churn not above 8.5%, and no more than 44% of drivers saying assignments are unfair in the first survey after launch. Kill: fails if, over the first two weeks at peak, more than 25% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered — the rule offers rides drivers refuse.
- recommendation: A — It keeps your success lines, turns "must not feel less fair" into today's numbers, and gives a kill that names the shape's own failure: a rule drivers refuse, more than twice today's 11% refusals. B has no fairness number, and C sets a fairness bar the base rule is not built to reach in one release.
- rests-on: the success lines and their window [observed: the intake, What success looks like]; time to assignment is the ops dashboard's measure [observed: intake § Context, Time to assignment]; churn is 8.5% a month and 44% of surveyed drivers say assignments are unfair [observed: intake § Context, Drivers]; 11% of dispatcher calls are refused today [observed: intake § Context, Not known yet]; the board's objective 3 is churn under 6% and "fair" above 70% [observed: intake § Context, objective]; a request reaches needs a dispatcher after three declined or unanswered offers or 60 s [observed: Q6]
- answer (owner): "A, with my own kill number and the survey fact. Success (at peak, over the four weeks after launch, on the ops dashboard): median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. Guardrail: 30-day driver churn not above 8.5% over the same weeks; and no more than 44% of drivers saying assignments are unfair in the driver pulse survey four weeks after launch. Kill (my numbers, yours were close): fails if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher, or more than 25% of offers are declined or unanswered — the rule offers rides drivers refuse, so requests cycle and fall back to the desk. 20% because the desk only gets headroom back if four in five requests never need it. Fact for the survey (from Anika Rao, ops, today): the driver survey runs quarterly (September, December, March, June); ops will run a short pulse survey of the same question four weeks after launch, so the guardrail does not wait for the next quarter. Why not C: 70% "fair" is the board's year-end target; one release on the council's base rule should hold the line, not be judged on the full swing."
- answered-by: owner

### Q9 — A rider cancelling while a dispatcher holds the request (round 3; targets: C8; decision: domain-state; carried from readiness Q2, not asked again)

- question: When the rider cancels while their request is in needs a dispatcher, which state does it end in, and is it counted as cancelled before assignment?
- when: Open question OPQ-02 (a cancel while held, blocking, yours): requirement REQ-16 (the rider cancels) covers a cancel while the request is open or offered only, and says "a cancel while a dispatcher holds it follows OPQ-02". The state STA-04 (cancelled before assignment) carries the outline's words "the rider cancelled while open or offered", so a request in STA-05 (needs a dispatcher) that the rider cancels fits none of the five states. The brief's glossary is wider: "cancelled before assignment: the rider cancels while the request has no driver yet". Option A widens STA-04 from the outline's words to the glossary's. That changes a state the outline decided (outline Q6), so the answer names it (`supersedes: outline Q6`) and the outline is amended through reshape before the PRD carries it. Option C keeps the outline's states as they are.

| option | text | pros | cons |
|---|---|---|---|
| **A** | The request goes to cancelled before assignment (STA-04, widened to "while the request has no driver: open, offered or needs a dispatcher"); it counts in the under-6% cancellation measure; the dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees MSG-15 (the cancel is confirmed, they can request again) | Matches the brief's glossary; the success measure counts every rider who gave up before a driver, including the ones the desk was too slow for | Changes the outline's state meaning, so the outline is amended (reshape) before the next candidate |
| **B** | A sixth state, "cancelled while held", kept out of the cancellation measure; otherwise as A | The cancellation measure stays exactly the outline's | Hides riders the desk was too slow for from the under-6% line; adds a state for every consumer of the ride statuses; also changes the outline's states (reshape) |
| **C** | The rider cannot cancel while a dispatcher holds the request: the cancel is refused with MSG-14 (says what cannot be done now and to wait), and the dispatcher assigns or the rider waits | Keeps the outline's five states unchanged; no reshape | A rider who wants to leave is held in the app against their will, the opposite of what the item is for; they will close the app anyway, and the request is assigned to a driver who finds no rider |

- example: When the rider cancels while their request is in needs a dispatcher, the request is cancelled before assignment, the same as a cancel while open or offered: it counts in the share of requests cancelled before assignment. The dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees that the request is cancelled and that they can request again.
- recommendation: A — A rider who gives up while the desk holds their request is exactly the cancellation the item exists to cut, so the measure must count it, and the brief's own glossary already calls it cancelled before assignment. B hides that failure, and C traps the rider and sends a driver to an empty pickup.
- rests-on: cancelled before assignment means the rider cancels while the request has no driver yet [observed: intake § Context, Cancelled before assignment]; the outline's state reads "the rider cancelled while open or offered" [observed: outline Q6]; fewer than 6% of requests cancelled before assignment is a success line [observed: outline Q8]
- answer (owner): "A — a rider cancelling while the request is in needs a dispatcher ends in cancelled before assignment, widened to "the rider cancels while the request has no driver: open, offered or needs a dispatcher"; it counts in the under-6% measure; the dispatcher holding it sees that the rider cancelled and does nothing; the rider sees the cancel confirmed and that they can request again. supersedes: outline Q6. I accept that this amends the outline (reshape) — the glossary already meant this. Why: a rider who gives up while the desk holds them is exactly the cancellation this item exists to cut; hiding it or trapping the rider is worse."
- answered-by: owner
- carried-from: readiness Q2

### Q10 — Who "the ride cancelled before pickup" is, and where each cancel goes (round 3; targets: C8, C12; decision: domain-state; carried from readiness Q3, not asked again)

- question: In scope item SCP-04, is "the ride cancelled before pickup" the assigned driver cancelling, the rider cancelling after assignment, or both, and where does each one send the request?
- when: Open question OPQ-03 (blocking, yours): scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) does not say who cancels. Requirement REQ-18 (the ride cancelled after assignment) and journey JRN-06 (the allocated driver drops out before pickup) wait on it. The outline's states (outline Q6) read "a driver going offline or the rider cancelling after assignment sends it back to open", so as written a rider who cancels after a driver accepted would have their request offered to drivers again. Options A and B change that outline line, so the answer names it (`supersedes: outline Q6`). Your Q2 answer already amends the same outline question through reshape. Option C keeps the outline's words.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both are covered, differently. The assigned driver cancelling before pickup sends the request back to open (domain state STA-01) and allocation starts again, or to needs a dispatcher (domain state STA-05) while SCP-04 waits, and the rider sees MSG-16 (their driver cannot come, a new driver is being found). The rider cancelling after assignment ends the request: it leaves allocation as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer | Each cancel has one meaning; a driver cancel never strands the rider; a rider cancel never sends a driver to an empty pickup; the driver goes back to the pool at once | Changes the outline's line on a rider cancel after assignment; one new driver message |
| **B** | SCP-04's "cancelled before pickup" is the assigned driver cancelling only, handled as in A; a rider cancelling after assignment is not this item's: it works as it does today, with nothing new for the driver | Narrowest; no new message | Leaves unsaid whether a driver whose rider cancelled is offered the next ride at once, which the allocation needs to know; still changes the outline's line |
| **C** | As the outline reads: either cancel after assignment sends the request back to open and allocation starts again | Keeps the outline's words; no change to outline Q6 from this answer | A rider who cancelled gets their request offered to new drivers, who drive to a pickup where nobody is waiting |

- example: The ride cancelled before pickup is either party's cancel after a driver accepted. When the assigned driver cancels before pickup, the request goes back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits), and the rider sees that their driver can no longer come and a new driver is being found. When the rider cancels after assignment, the request ends as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer.
- recommendation: A — A driver's cancel and a rider's cancel mean opposite things for the request, so they need opposite moves, and the allocation must know the driver is free again. B leaves the driver's return to the pool unsaid, and C sends drivers to riders who have left.
- rests-on: the outline reads "a driver going offline or the rider cancelling after assignment sends it back to open, or to needs a dispatcher while SCP-04 waits" [observed: outline Q6]; SCP-04 may flex to phase 2 with dispatchers handling these cases by hand [observed: outline Q2]; a ride request is open until a driver is assigned or the rider cancels [observed: intake § Context, Ride request]
- answer (owner): "A — the ride cancelled before pickup is either party's cancel after a driver accepted. The assigned driver cancelling before pickup sends the request back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits); the rider sees that their driver can no longer come and a new driver is being found. The rider cancelling after assignment ends the request as cancelled, not counted as cancelled before assignment; the driver is told the rider cancelled and stays online for the next offer. supersedes: outline Q6. Why: the two cancels mean opposite things; my outline line sending a rider's own cancel back to open was wrong."
- answered-by: owner
- carried-from: readiness Q3

### Q11 — Can a driver refuse a dispatcher's assignment (round 3; targets: C8, C4; decision: domain-state; carried from readiness Q10, not asked again)

- question: When a dispatcher assigns a held request to a driver, does that driver accept or decline it as they would an offer, or is the dispatcher's assignment final?
- when: Requirement REQ-09 (a request in needs a dispatcher) moves it to assigned (domain state STA-03) on the dispatcher's assignment, and the driver sees message MSG-09 ("a dispatcher assigned them this ride"). Nothing lets that driver accept or decline. But STA-03 means "a driver has accepted the request; time to assignment ends here". Today a driver can refuse a dispatcher's call, and 11% of calls are refused. Your outline Q4 fact says the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes. Candidate 1 leaves this unsaid, so spec would guess what the driver sees and whether they can say no. That leaves the negative-paths row R4 (a driver refusing the assignment has no path) and the open-questions row R9 (a guess-point with no open question) failing.

| option | text | pros | cons |
|---|---|---|---|
| **A** | A dispatcher's assignment reaches the driver as an offer: they see the pickup point and its distance and accept or decline, with no penalty, within the 15 s offer window. On accept the request is assigned (STA-03), time to assignment ends, and they see the rider's first name, pickup and drop-off (MSG-09). On a decline or no answer the request stays in needs a dispatcher, and the dispatcher sees that the driver declined and picks another | Assigned keeps one meaning (a driver accepted); no-penalty declines hold for every ride; the desk no longer phones drivers | A held request can take more than one try at the desk; one more message, to the dispatcher whose driver declined |
| **B** | As today: the dispatcher agrees the ride with the driver by phone first, then assigns it in the ops console; the assignment is final when made, and the driver sees MSG-09 | No new path; the closest to how the desk works now | Every held request costs a call; the driver's yes is never in the system, so time to assignment ends when the dispatcher types it, not when the driver accepted |
| **C** | The dispatcher's assignment is final with no accept: the driver sees MSG-09 and must take the ride | Fastest for the desk; one try per held request | A driver who cannot take it has no way to say so; contradicts assigned meaning "a driver accepted", and works against no-penalty declines in the first release |

- example: When a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver.
- recommendation: A — It keeps assigned meaning accepted, which the time-to-assignment measure needs, and gives every driver the same no-penalty decline whoever offered the ride. B keeps the desk on the phone and loses the accept from the record, and C takes away a refusal drivers have today.
- rests-on: today a driver can refuse a dispatcher's call, and 11% of calls are refused [observed: intake § Context, Not known yet]; on a call today the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes [observed: outline Q4]; time to assignment ends when a driver is assigned (accepted) [observed: intake § Context, Time to assignment]; a driver may decline an allocated ride with no penalty in the first release [observed: outline Q2]; an offer unanswered for 15 s counts as a decline [observed: Q1]
- answer (owner): "A — when a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver. supersedes: outline Q6 (the dispatcher's assignment no longer moves it straight to assigned). Why: assigned must mean a driver accepted, for the measure and for no-penalty declines; and the desk stops phoning drivers."
- answered-by: owner
- carried-from: readiness Q10

### Q12 — Who holds a request that reaches the desk (round 3; targets: C8, C4; decision: domain-state; carried from readiness Q11, not asked again)

- question: When the allocation sends a request to needs a dispatcher, is it held by a named dispatcher or does it wait in the desk's queue until one takes it, and what stops two dispatchers acting on it at once?
- when: The domain state STA-05 (needs a dispatcher) means "a person holds the request". Requirement REQ-07 (offers run out, time runs out, or no eligible driver) moves a request there with no person named: the desk sees it flagged. Requirement REQ-13 (a second dispatcher is refused on a request "another dispatcher already holds") and message MSG-13 ("already held, and by whom") read "holds" as one named dispatcher. So the one state is read two ways, and the states row R17 fails. With your Q10 answer a dispatcher's assignment is now an offer to a driver, and requirement REQ-03 allows at most one driver offered at a time. If two dispatchers could act on the same queued request, two drivers could be offered it at once.

| option | text | pros | cons |
|---|---|---|---|
| **A** | One state, two moments: a request the allocation sends to needs a dispatcher waits in the desk's queue, held by no one; the first dispatcher who takes it becomes its holder, and others see who holds it (a second is refused with MSG-13); a dispatcher who takes over an allocated request holds it at once; a holder can put a request back in the queue. STA-05 then means "the desk has the request, in its queue or held by a named dispatcher; the allocation stops offering it" | Every request in the desk has one meaning and at most one holder; no two dispatchers can offer it to two drivers; matches how the desk picks work today | Rewords STA-05 from the outline's words (`supersedes: outline Q6`); one more act (put back in the queue) for the console |
| **B** | Every request reaching needs a dispatcher is given at once to a named dispatcher on shift, in turn; nobody else may act on it unless they take it over | Keeps "a person holds it" literally true at every moment | Needs the desk's shift roster, which candidate 1 does not have; a busy dispatcher gets requests an idle one could take, so held waits grow at peak |
| **C** | No holder: any dispatcher may act on any request in needs a dispatcher, and the first driver's accept wins; a second dispatcher's offer is withdrawn | No taking step; the fastest for one request | Two drivers can be offered the same request at once, against REQ-03; MSG-13 and REQ-13 lose their meaning; also rewords STA-05 |

- example: A request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue.
- recommendation: A — It gives the state one meaning while keeping at most one driver offered at a time, which your Q10 answer made a live risk at the desk. B needs a roster this item does not have and slows the desk at peak, and C lets two drivers race for one ride.
- rests-on: needs a dispatcher means "a person holds the request: no eligible driver accepted, a dispatcher took it over or chose to reassign it, or the allocation is unavailable" [observed: outline Q6]; a second dispatcher is refused on a request another dispatcher already holds, and a request is offered to at most one driver at a time [observed: docs/prd/INIT-PEL-001/1.md, REQ-13 and REQ-03]; a dispatcher's assignment reaches the driver as an offer [observed: Q10]
- answer (owner): "A — a request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue, oldest first, until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue. The 2-minute overdue flag (Q4) counts from when the request entered needs a dispatcher, whether queued or held. supersedes: outline Q6. Why: one meaning for the state and never two drivers offered one ride; it is how the desk picks work today."
- answered-by: owner
- carried-from: readiness Q11

### Q13 — Where a request ends when the rider cancels after a driver accepted (round 3; targets: C8; decision: domain-state)

- question: When the rider cancels after a driver accepted, is that a state of its own in the outline's states of a ride request, or does the request just leave allocation?
- when: Your answer to readiness Q3 (carried into the outline as Q10) says that the rider cancelling after assignment "ends the request as cancelled, not counted as cancelled before assignment", and that the driver is told and stays online for the next offer. The outline's five states (outline Q6) have no state for that end. "Assigned" (a driver accepted) says only that the request leaves allocation at pickup. Your readiness Q2 answer widened "cancelled before assignment" to mean "the rider cancels while the request has no driver: open, offered or needs a dispatcher", so this cancel cannot land there. C8 (domain states) needs every state the shape touches named, with its meaning and who moves it. Your answer gives the move but not whether it is a state, and the outline cannot decide that for you. Readiness Q2 already noted that a new state adds one for every consumer of the ride statuses.

| option | text | pros | cons |
|---|---|---|---|
| **A** | A sixth state, "cancelled after assignment": the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment | Every way a request ends has one named state with one meaning and one mover; the ops dashboard tells the two cancels apart by state | One more state for every consumer of the ride statuses (the rider app, the ops console) to show |
| **B** | No new state: the rider's cancel moves the request out of assigned and out of allocation (the lifecycle's retire stage), into whatever cancelled status a ride has today. The outline keeps five states | Five states; this answer adds nothing new for the ride-status consumers | The end of a request the allocation touched has no meaning or mover in the outline, so the PRD and spec must take it from today's ride statuses, which nobody in this lane has read |
| **C** | One "cancelled" state for both cancels: the rider cancelled before pickup, and the state records whether a driver had accepted. The under-6% line counts only the cancels with no driver | One state for one rider act | Undoes the meaning you gave "cancelled before assignment" in readiness Q2; the success measure then depends on a recorded field, not on the state |

- example: Cancelled after assignment: the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment.
- recommendation: A — Your readiness Q3 answer gives this end its own meaning, kept apart from the under-6% measure, and a state with one mover is how the outline already records the other ends. B leaves that end to statuses nobody here has read, and C reverses your readiness Q2 answer.
- rests-on: the rider cancelling after assignment ends the request as cancelled, not counted as cancelled before assignment, and the driver is told and stays online [observed: readiness Q3]; "cancelled before assignment" means the rider cancels while the request has no driver: open, offered or needs a dispatcher [observed: readiness Q2]; "assigned" means a driver accepted, and the request leaves allocation at pickup [observed: outline Q6]; a new state adds one for every consumer of the ride statuses [observed: readiness Q2, option B]; fewer than 6% of requests cancelled before assignment is a success line [observed: outline Q8]
- answer (owner): "A — a sixth state, "cancelled after assignment": the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment. Why: every end of a request gets one named state with one meaning and one mover, and the dashboard can tell the two cancels apart; the rider app and console already show today's cancelled status, so the extra state is cheap."
- answered-by: owner

### Q14 — Who can take over a held request whose holder does not act (round 3; targets: C8, C4; decision: scope-change; carried from readiness Q16, not asked again)

- question: When a dispatcher holds a request and does not offer it, and the 2-minute overdue flag fires, can anyone else take it over, and who?
- when: Message MSG-18 (the overdue flag) goes to the desk and the dispatch desk lead and "says to offer it to a driver now". But requirement REQ-13 (acting on a request another dispatcher holds) refuses everyone but the holder, and only the holder can put it back in the queue (requirement REQ-26). Nothing ends the request automatically (product decision PDC-18, readiness Q4). So a request held by a dispatcher who stepped away stays with nobody able to act on it while the rider waits, and the message tells the desk lead to do something they cannot do. That fails the user-facing row R16 (a message that presumes a permission the PRD lacks), the negative-paths row R4 (capability CAP-09 has no path for a holder who does not act) and the open-questions row R9 (spec would guess). Objective line OBJ-02 says "a dispatcher can take over or reassign any request". Who holds a request was decided in outline Q12 ("only the holder can offer it; another dispatcher who tries sees that it is held and by whom"). Options A and B let someone else take a held request, so the answer names `supersedes: outline Q12`: the outline is amended through reshape before candidate 1 is revised again. Option C keeps the outline and moves the take-over to a later phase.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Bring in, desk lead only: once the 2-minute overdue flag fires on a held request, the dispatch desk lead (only) may take it over; it is then held by the desk lead, who offers it to a driver; the dispatcher who held it sees a new message saying the desk lead has taken the request and they need do nothing more. MSG-18 tells the desk lead they can take it over, and tells the other dispatchers who holds it | OBJ-02 holds for every request; the narrowest new permission, one person, and only after the wait is already overdue; no two dispatchers race for one request | Changes outline Q12's holder rule (reshape before the next revise); one new act and one new message for the ops console; a held request waits on the desk lead being on shift |
| **B** | Bring in, any dispatcher: once the 2-minute overdue flag fires on a held request, any dispatcher on shift may take it over, as from the queue; the first holds it and the holder is told | The overdue request reaches whoever is free soonest | Changes outline Q12 (reshape); several dispatchers can try at once, so a second is refused with message MSG-13 (already held, by whom) again; weakens the one-holder rule you chose to stop two drivers being offered one ride |
| **C** | Later: in the first release only the holder acts; MSG-18 tells the other dispatchers and the desk lead who holds it and to ask that dispatcher to offer it now or put it back; a desk lead's take-over of a held request goes on the PRD's Later list | Keeps the outline's states; no reshape; no new permission to build | A held request whose holder has stepped away has no bound; the rider waits; OBJ-02's "any request" does not hold for held requests in the first release, so the candidate breaks a must-hold line |

- example: When the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead, may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before.
- recommendation: A — OBJ-02 is a must-hold line, so a held request nobody acts on needs someone who can take it, and A gives that power to one person only after the wait is overdue, keeping one holder at a time. B opens the race the holder rule was meant to stop, and C leaves the rider stuck and breaks OBJ-02.
- rests-on: a dispatcher can take over or reassign any request, and once a dispatcher holds it the system stops offering it [observed: outline objective, OBJ-02]; only the holder can offer a held request and another dispatcher who tries sees it is held and by whom [observed: outline Q12]; a request 2 minutes in needs a dispatcher with no assignment is flagged overdue to the desk and the dispatch desk lead, and nothing ends it automatically [observed: readiness Q4]; the dispatch desk lead decides when the desk steps in [observed: outline Q4]
- answer (owner): "A — when the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead (or whoever is acting as desk lead on that shift), may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before. supersedes: outline Q12. I accept the reshape. Why: OBJ-02 must hold for every request, and one person after an overdue wait keeps one holder at a time."
- answered-by: owner
- carried-from: readiness Q16

### Q15 — What an acting desk lead may do besides taking over an overdue request (round 3; targets: C4; decision: data-flow)

- question: When someone acts as dispatch desk lead on a shift, do they hold only the take-over of an overdue held request, or also the desk lead's reading of the per-driver record?
- when: Your answer to readiness Q16, carried into this outline as Q14, lets the dispatch desk lead "or whoever is acting as desk lead on that shift" take over a request a dispatcher holds once the 2-minute overdue flag fires. The desk runs three shifts, so on most shifts the acting desk lead is someone other than Farhan Sheikh, most likely a dispatcher on shift. Outline Q5 made the per-driver record (each driver's offers, accepts, declines and idle time) readable by the head of operations and the dispatch desk lead to answer a driver's complaint, and kept it off dispatchers on shift so that a decline cannot turn into an informal penalty. The outline does not say whether "the dispatch desk lead" in that data flow includes whoever is acting, and who sees drivers' personal data is your decision, not the outline's.

| option | text | pros | cons |
|---|---|---|---|
| **A** | Take-over only: whoever is acting as desk lead on a shift may take over an overdue held request (Q14) and nothing more; the per-driver record stays readable by the head of operations and the dispatch desk lead (Farhan Sheikh's role) only, never by an acting desk lead or a dispatcher on shift | No new reader of drivers' declines and idle time; the line Q5 drew around the shift screen holds; a complaint is answered after the ride, so it can wait for the desk lead | Two kinds of desk lead in the ops console's permissions; a complaint raised on a shift the desk lead does not work waits for them |
| **B** | The whole role for the shift: whoever is acting as desk lead holds every desk lead power while acting, the take-over and reading the per-driver record to answer a driver's complaint | One role with one set of powers; a complaint can be answered on any shift | A dispatcher who acts as lead one day and works the shift the next has read drivers' decline counts, the informal penalty Q5 kept off the shift screen; more readers of personal data |

- example: Whoever is acting as dispatch desk lead on a shift may take over a request a dispatcher holds once the 2-minute overdue flag fires, and nothing more. The per-driver record of offers, accepts, declines and idle time stays readable only by the head of operations and the dispatch desk lead, never by an acting desk lead or a dispatcher on shift.
- recommendation: A — The take-over is what the rider needs on every shift, while a complaint is answered after the ride and can wait for the desk lead; A gives the acting lead only that. B puts drivers' decline counts in the hands of people who work the shift, which is the penalty Q5 kept out.
- rests-on: the per-driver record is readable by the head of operations and the dispatch desk lead to answer a driver's complaint, not by dispatchers on shift [observed: outline Q5]; the dispatch desk lead, or whoever is acting as desk lead on that shift, may take over a held request once the 2-minute overdue flag fires [observed: readiness Q16]; the desk has 26 dispatchers on three shifts, 9 at each peak [observed: intake § Context, Today, in numbers]; a driver may decline an allocated ride with no penalty in the first release [observed: outline Q2]
- answer (owner): "A — take-over only. Whoever is acting as dispatch desk lead on a shift may take over a request a dispatcher holds once the 2-minute overdue flag fires, and nothing more. The per-driver record of offers, accepts, declines and idle time stays readable only by the head of operations and the dispatch desk lead, never by an acting desk lead or a dispatcher on shift. A complaint raised on a shift the desk lead doesn't work waits for the desk lead."
- answered-by: owner


## manifest

```json
{
  "id": "INIT-PEL-001",
  "status": "complete",
  "read": [
    "brief",
    ".prayog/programme.json",
    ".prayog/service-catalog-drivestream-lab.yaml",
    "docs/readiness/INIT-PEL-001/questions.md"
  ],
  "jobs": [
    {
      "name": "rider-gets-a-driver",
      "actor": "rider"
    },
    {
      "name": "dispatcher-steps-in",
      "actor": "dispatcher"
    }
  ],
  "objective": {
    "outcome": "A rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing; a dispatcher can still take over or reassign any single request",
    "measure": "At peak, over the four weeks after launch, on the ops dashboard: median time to assignment, the share of requests cancelled before assignment, and the volume the desk handles with no extra dispatchers",
    "must_hold": [
      {
        "id": "OBJ-01",
        "line": "Every allocation follows the base fairness rule the driver partner council agrees"
      },
      {
        "id": "OBJ-02",
        "line": "A dispatcher can take over or reassign any request, and once a dispatcher holds it the system stops offering it"
      },
      {
        "id": "OBJ-03",
        "line": "A driver may decline an allocated ride with no penalty in the first release"
      }
    ],
    "first_release_must": [
      "SCP-01",
      "SCP-03"
    ],
    "may_flex": [
      "SCP-02",
      "SCP-04"
    ],
    "serves": {
      "programme": "FY 2027 objectives 1 (grow completed rides from 7,600 to 12,000 a day by December 2027) and 2 (launch a second city by Q3 2027 without building a second dispatch desk)",
      "jobs": [
        "rider-gets-a-driver",
        "dispatcher-steps-in"
      ]
    }
  },
  "shapes": [
    {
      "name": "automatic-allocation-with-step-in",
      "jobs": [
        "rider-gets-a-driver",
        "dispatcher-steps-in"
      ],
      "verdict": "chosen",
      "q": "Q3",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "assisted-dispatch",
      "jobs": [
        "rider-gets-a-driver",
        "dispatcher-steps-in"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "open-offer",
      "jobs": [
        "rider-gets-a-driver",
        "dispatcher-steps-in"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "allocation-without-step-in",
      "jobs": [
        "rider-gets-a-driver"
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
      "what": "The allocation offer: the pickup point and its distance (the rider's first name and drop-off only after the driver accepts)",
      "who": "Drivers offered the ride, including those who decline",
      "q": "Q4"
    },
    {
      "what": "Every open request and its allocated driver, in the ops console",
      "who": "Dispatchers on shift",
      "q": "Q4"
    },
    {
      "what": "A one-line reason the rule gives for one allocation (never the driver's counts)",
      "who": "A dispatcher stepping in on that request",
      "q": "Q5"
    },
    {
      "what": "A dispatcher's offer of a held request: the pickup point and its distance (the rider's first name and drop-off only after the driver accepts)",
      "who": "The driver the dispatcher offers it to, including one who declines",
      "q": "Q11"
    },
    {
      "what": "That the driver declined or did not answer that one dispatcher's offer (never the driver's counts)",
      "who": "The dispatcher who made the offer",
      "q": "Q11"
    },
    {
      "what": "That a request in needs a dispatcher is held, and by which named dispatcher",
      "who": "Other dispatchers who try to act on it",
      "q": "Q12"
    },
    {
      "what": "That the dispatch desk lead (or the acting desk lead) has taken over a request they held, and they need do nothing more",
      "who": "The dispatcher who held the overdue request",
      "q": "Q14"
    }
  ],
  "data_flows": [
    {
      "data": "Per-driver record of offers, accepts, declines and idle time, kept for the base rule's window and never longer than 90 days until the council agrees the window",
      "to": "the allocation",
      "who_can_see": "The head of operations and the dispatch desk lead, to answer a driver's complaint; never an acting desk lead or dispatchers on shift",
      "q": "Q15"
    },
    {
      "data": "Monthly summary with no driver names: idle-time spread, offers and declines per driver band",
      "to": "the driver partner council",
      "who_can_see": "The council's members",
      "q": "Q5"
    },
    {
      "data": "Counts of requests reaching needs a dispatcher and of declined or unanswered offers",
      "to": "the ops dashboard",
      "who_can_see": "Ops",
      "q": "Q8"
    }
  ],
  "problem": {
    "frequency": "At peak about 680 requests an hour against a desk ceiling near 630; 19% of peak requests (about 780 a day) are cancelled before any driver is assigned",
    "cost": "About 470 lost rides a day: about ₹22,500 a day, ₹82 lakh a year in commission, to peela; riders wait a median 3 min 40 s at peak; 44% of surveyed drivers say assignments are unfair",
    "source": "The intake's context: ops figures from Anika Rao (head of operations), revenue and cost figures from Meera Iyer (finance), the September driver survey (n = 412)",
    "evidence": "observed",
    "workaround": "A dispatcher picks a nearby online driver in the ops console and assigns each ride by hand; 9 dispatchers at each peak",
    "settled_by": "brief"
  },
  "why_now": {
    "trigger": "A national competitor launches in the city in April 2027; FY 2027 objectives 1 and 2 cannot be met with hand assignment",
    "settled_by": "brief"
  },
  "budget": {
    "weeks": 12,
    "by": "the competitor's April 2027 launch in the city",
    "q": "Q1"
  },
  "scope": {
    "intent": "Every ride request gets a driver without a dispatcher, at peak too",
    "q": "Q2",
    "in": [
      {
        "id": "SCP-01",
        "what": "Allocate a driver to each new ride request automatically, under the council-agreed base fairness rule",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-02",
        "what": "The council-agreed base fairness rule for allocation (tuning beyond the base rule may move to phase 2)",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-03",
        "what": "Dispatchers take over or reassign any request from the ops console, seeing a one-line reason for the allocation",
        "settled_by": "Q2"
      },
      {
        "id": "SCP-04",
        "what": "An allocated driver going offline, or the ride cancelled before pickup by either party after a driver accepted (may flex to phase 2; dispatchers handle these by hand until then)",
        "settled_by": "Q10"
      }
    ],
    "out": [
      {
        "what": "Fares, pricing and surge",
        "why": "Not part of giving a request a driver",
        "settled_by": "brief"
      },
      {
        "what": "Pooled or scheduled rides",
        "why": "peela offers neither; the job is a car now",
        "settled_by": "brief"
      },
      {
        "what": "Rider and driver ratings",
        "why": "Not needed to allocate a ride",
        "settled_by": "brief"
      },
      {
        "what": "Navigation and ETAs",
        "why": "After assignment; not part of allocation",
        "settled_by": "brief"
      },
      {
        "what": "Driver onboarding and payouts",
        "why": "Not part of allocation",
        "settled_by": "brief"
      },
      {
        "what": "The second city's launch itself",
        "why": "This item makes allocation scale; the launch is its own work",
        "settled_by": "brief"
      },
      {
        "what": "Dispatcher staffing: how many dispatchers stay and where the rest go",
        "why": "An ops staffing decision, not this product",
        "settled_by": "Q2"
      }
    ],
    "later": [
      {
        "what": "Consequences for drivers who decline too often",
        "why": "Waits on the driver partner council",
        "settled_by": "Q2"
      },
      {
        "what": "A driver-facing explanation of an allocation",
        "why": "Waits on legal's reading of any duty to explain",
        "settled_by": "Q2"
      },
      {
        "what": "Fairness tuning beyond the council's base rule",
        "why": "The first release ships the base rule; tuning follows real use",
        "settled_by": "Q2"
      },
      {
        "what": "Showing the drop-off area in the offer before acceptance",
        "why": "Only if post-accept cancellations rise; the first release shows a declining driver less than today on purpose",
        "settled_by": "Q4"
      }
    ]
  },
  "states": [
    {
      "name": "open",
      "meaning": "The rider has asked for a car now and no driver is offered or assigned",
      "mover": "The rider creates it; the allocation moves it to offered; the rider's cancel moves it to cancelled before assignment; the assigned driver going offline or cancelling before pickup returns it here (or to needs a dispatcher while SCP-04 waits)",
      "settled_by": "Q10",
      "scope": [
        "SCP-01",
        "SCP-04"
      ]
    },
    {
      "name": "offered",
      "meaning": "The allocation has put the request to one driver, who has not yet answered",
      "mover": "The allocation moves it in; the driver accepts (to assigned) or declines; an unanswered offer counts as a decline (back to open, next driver); after repeated declines or too long without assignment it moves to needs a dispatcher; a pickup change withdraws the offer; the rider's cancel moves it to cancelled before assignment",
      "settled_by": "Q6",
      "scope": [
        "SCP-01",
        "SCP-02"
      ]
    },
    {
      "name": "assigned",
      "meaning": "A driver has accepted the request; time to assignment ends here",
      "mover": "The driver's accept of an allocation offer or of a dispatcher's offer moves it in; it leaves allocation at pickup; the driver going offline or cancelling before pickup moves it back to open, or to needs a dispatcher while SCP-04 waits; the rider's cancel moves it to cancelled after assignment",
      "settled_by": "Q11",
      "scope": [
        "SCP-01",
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "cancelled before assignment",
      "meaning": "The rider cancelled while the request had no driver: open, offered or needs a dispatcher; counted in the share cancelled before assignment",
      "mover": "The rider; a dispatcher holding it sees that the rider cancelled and does nothing",
      "settled_by": "Q9",
      "scope": [
        "SCP-01",
        "SCP-03"
      ]
    },
    {
      "name": "needs a dispatcher",
      "meaning": "The desk has the request, in its queue (held by no one) or held by one named dispatcher; the allocation stops offering it",
      "mover": "The allocation (offers run out, time runs out, or it is unavailable) puts it in the desk's queue, oldest first; a dispatcher who takes it from the queue, or takes over an allocated request, holds it; only the holder offers it to a driver, and the driver's accept moves it to assigned (a decline or no answer leaves it here); a holder can put it back in the queue; once the 2-minute overdue flag fires on a held request, the dispatch desk lead (or whoever is acting as desk lead on that shift) may take it over and becomes its holder, and the dispatcher who held it is told; the rider's cancel moves it to cancelled before assignment",
      "settled_by": "Q14",
      "scope": [
        "SCP-03",
        "SCP-04"
      ]
    },
    {
      "name": "cancelled after assignment",
      "meaning": "The rider cancelled after a driver accepted and before pickup; the request ends; not counted as cancelled before assignment",
      "mover": "The rider; the driver is told the rider cancelled and stays online for the next offer",
      "settled_by": "Q13",
      "scope": [
        "SCP-04"
      ]
    }
  ],
  "lifecycle": {
    "entity": "ride request",
    "stages": {
      "create": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01"
        ]
      },
      "retire": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-01",
          "SCP-04"
        ]
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q7",
        "scp": [
          "SCP-03",
          "SCP-04"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "At peak over the four weeks after launch, on the ops dashboard: median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers",
      "q": "Q8"
    },
    {
      "for": "kill",
      "value": "Over the first two weeks at peak, more than 20% of requests reach needs a dispatcher, or more than 25% of offers are declined or unanswered",
      "behaviour": "The rule offers rides drivers refuse, so requests cycle and fall back to the desk",
      "q": "Q8"
    },
    {
      "for": "guardrail",
      "value": "30-day driver churn not above 8.5% over the four weeks after launch; no more than 44% of drivers saying assignments are unfair in the driver pulse survey four weeks after launch",
      "q": "Q8"
    }
  ],
  "assumptions": [],
  "parked": [
    {
      "check": "C6",
      "fact": "The driver partner council agrees a base fairness rule for allocation (what \"fair\" means to drivers)",
      "who": "driver partner council (chair Ramesh Pawar), brought by the product manager",
      "by": "prd gate",
      "if_no": "Allocation cannot change how rides are given out (ops' commitment to consult the council); the first release does not launch allocation, and the outline is reshaped"
    },
    {
      "check": "C4",
      "fact": "Whether automated allocation, and keeping the per-driver record, creates a legal duty to explain an allocation to a driver in this state",
      "who": "legal (outside counsel), brought by the product manager",
      "by": "prd gate",
      "if_no": "If a duty exists, the driver-facing explanation moves from later into the first release and the scope is reshaped against the 12-week appetite"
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
      "q": "Q3"
    },
    "C4": {
      "verdict": "asked",
      "q": "Q4"
    },
    "C5": {
      "verdict": "settled"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q8"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q8"
    },
    "C8": {
      "verdict": "asked",
      "q": "Q6"
    },
    "C9": {
      "verdict": "asked",
      "q": "Q7"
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
      "kind": "budget",
      "round": 1,
      "question": "How many weeks is INIT-PEL-001 (the automatic driver allocation initiative) worth to you, in total, and by when?",
      "scenario": "C10 (the budget check) sets the appetite before any shape is chosen; it is your statement of worth, never an estimate, and nothing is checked against it later. The brief already settles the problem (C11: 19% of peak requests cancelled before assignment, about 470 lost rides a day, about ₹82 lakh a year) and why now (C2: a competitor launches in the city in April 2027; the FY 2027 objectives cannot be met by hand assignment). The candidate shapes, listed here and not chosen until round 2: the system allocates each request to one driver and dispatchers step in from the ops console (the brief's way); the system proposes a ranked driver and a dispatcher confirms it; each request is offered to nearby online drivers and the first to accept gets it; or no build (grow the desk to about 15 dispatchers a peak shift).",
      "example": "Appetite for INIT-PEL-001: 12 weeks in total, by the competitor's April 2027 launch in the city. The PM's statement of worth, not an estimate.",
      "options": [
        {
          "id": "A",
          "text": "12 weeks, by the competitor's April 2027 launch",
          "pros": "Lands before riders start comparing pickup times with the competitor; leaves room for the council's monthly meeting to be consulted before launch",
          "cons": "Tight for a fairness rule the council has not yet seen; the first phase must be narrow"
        },
        {
          "id": "B",
          "text": "8 weeks, by mid-February 2027",
          "pros": "Earliest relief for the peak queue and the lost rides; a buffer before April",
          "cons": "Leaves about two council meetings for agreeing what \"fair\" means; the likeliest to push fairness or step-in to a later phase"
        },
        {
          "id": "C",
          "text": "20 weeks, by mid-May 2027",
          "pros": "Room for the council, legal's reading and a full step-in flow in one go",
          "cons": "Lands after the competitor's April launch; about ₹22,500 a day of commission keeps being lost meanwhile"
        }
      ],
      "recommendation": "A — The competitor's April 2027 launch is the date that matters to riders, and 12 weeks reaches it while leaving time to consult the driver partner council, which meets monthly. B squeezes the council; C arrives after the competitor.",
      "rests_on": "a national competitor launches in this city in April 2027 [observed: intake § Context, Why now]; lost commission is about ₹22,500 a day, ₹82 lakh a year [observed: intake § Context, Today, in numbers]; ops has agreed to consult the driver partner council, which meets every month, before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]",
      "answer": "A — 12 weeks in total, by the competitor's April 2027 launch in the city. My statement of worth, not an estimate. Why: launching before the competitor is what riders will compare us on, and 12 weeks still lets the driver partner council meet on what \"fair\" means before launch; I'll accept a narrow first release to hold it.",
      "answered_by": "owner"
    },
    {
      "id": "Q2",
      "targets": [
        "C12"
      ],
      "kind": "scope-change",
      "round": 1,
      "question": "What does INIT-PEL-001 (the automatic driver allocation initiative) take on in its first release, what is out, and what waits for a later phase?",
      "scenario": "C12 (the scope check) fixes what the item takes on before a shape is chosen. The brief names the intent (\"every ride request gets a driver without a dispatcher, at peak too\"), four in-scope items and six out-of-scope items, but no later phase. Two of its open facts bear on phasing: whether a driver who declines too often faces any consequence, and whether automated allocation creates a legal duty to explain an allocation to a driver (legal not yet asked). Your Q1 answer accepts a narrow first release to hold 12 weeks. The in-scope items as proposed: scope item SCP-01, allocate a driver to each new ride request; scope item SCP-02, an allocation rule fair to drivers, as the driver partner council agrees it; scope item SCP-03, dispatchers step in from the ops console (take over or reassign); scope item SCP-04, what happens when an allocated driver goes offline or the ride is cancelled before pickup. Out in every option: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch. You may also accept part of an option (for example, move one SCP item to later).",
      "example": "Scope of INIT-PEL-001 — intent: every ride request gets a driver without a dispatcher, at peak too. In: SCP-01 allocate a driver to each new ride request; SCP-02 an allocation rule fair to drivers as the council agrees it; SCP-03 dispatchers take over or reassign from the ops console; SCP-04 an allocated driver going offline, or the ride cancelled before pickup. Later: consequences for frequent declines; a driver-facing explanation of an allocation. Out: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; onboarding and payouts; the second city's launch; dispatcher staffing.",
      "options": [
        {
          "id": "A",
          "text": "First release SCP-01 to SCP-04; later: consequences for drivers who decline too often, and a driver-facing explanation of an allocation (both wait on the council and legal); out also: how many dispatchers stay and where the rest go (an ops staffing decision, not product)",
          "pros": "A standalone first release: every request allocated, fairly, with step-in and the offline and cancel cases; keeps ops' promise to consult the council before changing how rides are given out",
          "cons": "The decline loophole stays open in phase 1 (today 11% of dispatcher calls are refused); if legal finds an explanation duty, phase 2 becomes urgent"
        },
        {
          "id": "B",
          "text": "First release SCP-01, SCP-03, SCP-04 with an interim rule (nearest driver, longest idle first); later: the council-agreed fairness rule SCP-02, decline consequences and the driver-facing explanation",
          "pros": "Narrowest first release; not held by the council's timing",
          "cons": "Changes how rides are given out before the council is consulted, against ops' commitment; the guardrail \"drivers must not feel it is less fair\" is at risk from day one"
        },
        {
          "id": "C",
          "text": "One phase, nothing later: SCP-01 to SCP-04 plus decline consequences and the driver-facing explanation",
          "pros": "Drivers get the whole rule set at once; no phase 2",
          "cons": "Waits on two answers nobody has yet (the council on declines, legal on explanation); the widest scope against a 12-week appetite"
        }
      ],
      "recommendation": "A — It is the narrowest first release that is useful on its own and still keeps the promise to consult the council before allocation changes; the two items that wait depend on answers from the council and legal. B breaks that promise, and C waits on both answers inside 12 weeks.",
      "rests_on": "ops has agreed to consult the driver partner council before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]; whether drivers may decline too often, and with what consequence, is not known yet [observed: intake § Context, Not known yet]; whether automated allocation creates a legal duty to explain an allocation is not known and legal has not been asked [observed: intake § Context, Not known yet]; a narrow first release is acceptable within 12 weeks [observed: Q1]",
      "answer": "First release must have: scope item SCP-01 (allocate a driver to each new ride request) and scope item SCP-03 (dispatchers take over or reassign from the ops console). In the first release, may flex: scope item SCP-02 — the first release ships the council-agreed base fairness rule; tuning beyond that base rule may move to phase 2. Scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) is in scope and may flex to phase 2 if the 12 weeks need it — until then dispatchers handle those cases by hand from the ops console. Decline in the first release: a driver may decline an allocated ride; it goes to the next eligible driver; no penalty for declining in the first release. Later (phase 2): consequences for drivers who decline too often (after the council); a driver-facing explanation of an allocation (after legal); fairness tuning beyond the base rule; SCP-04 if it flexed. Out: fares, pricing and surge; pooled or scheduled rides; ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch; dispatcher staffing (an ops decision, not this product). Why: SCP-01 and SCP-03 are the release — automatic allocation with a human override is what beats the desk's ceiling before April; keeping the council's base rule in the first release keeps our promise to consult them before changing how rides are given out; the offline/cancel cases are rare enough that dispatchers can carry them for a few weeks.",
      "answered_by": "owner"
    },
    {
      "id": "Q3",
      "targets": [
        "C1",
        "C3"
      ],
      "kind": "shape",
      "round": 2,
      "question": "Is the job written right, and which shape does INIT-PEL-001 (the automatic driver allocation initiative) take: both jobs together in one shape, one job alone, or no build?",
      "scenario": "C1 (job, not solution) and C3 (the solution-versus-job fork) are put to you because the brief names its own solution, and its ask holds two jobs. Job 1, rider gets a driver: a rider asking for a car now gets one online driver within seconds, at peak too, and the operator serves more requests without growing the desk. Job 2, dispatcher steps in: a dispatcher can take over or reassign any single request from the ops console. Fairness to drivers is not a job of its own here: it is a line every shape must keep (scope item SCP-02, the council's base rule), and declines go to the next eligible driver with no penalty (your Q2 answer). Two jobs make a bundle, so one shape below does a job alone and you decide split or keep together. Your Q2 answer already makes scope item SCP-01 (allocate a driver to each new ride request) and scope item SCP-03 (dispatchers take over or reassign) the first release; this question picks how the actor gets them. These jobs are my rewrite of the brief's sentence, so confirm them or correct them in your reply.",
      "example": "Job 1 (rider gets a driver): a rider asking for a car now gets one online driver within seconds, at peak too, without the desk growing. Job 2 (dispatcher steps in): a dispatcher can take over or reassign any single request from the ops console. Chosen shape: automatic allocation with step-in, under the council-agreed base fairness rule; not chosen: assisted dispatch, open offer, allocation without step-in, and growing the desk.",
      "options": [
        {
          "id": "A",
          "text": "Automatic allocation with step-in: the system gives each request to one online driver under the base fairness rule, and a dispatcher can take over or reassign any request (both jobs)",
          "pros": "No dispatcher is needed per request, so the desk's ceiling no longer limits peak; the human override stays; matches your first release",
          "cons": "The fairness rule now decides every ride, so the council's base rule must be agreed before launch"
        },
        {
          "id": "B",
          "text": "Assisted dispatch: the system proposes a ranked driver for each request and a dispatcher confirms it in the ops console (both jobs, the desk stays in the loop)",
          "pros": "Every ride still has a human decision; drivers keep dealing with the desk they know",
          "cons": "Each request still needs a dispatcher's action, so the desk's size still bounds peak throughput and objective 2 (a second city without a second desk) is not met"
        },
        {
          "id": "C",
          "text": "Open offer: each request is shown to nearby online drivers and the first to accept gets it; dispatchers step in from the console (both jobs)",
          "pros": "Drivers choose their rides; no allocation rule to agree up front",
          "cons": "Favours the fastest phones and the drivers already closest, which is the survey's top complaint; harder to hold a fairness rule the council agrees"
        },
        {
          "id": "D",
          "text": "Split, job 1 alone: automatic allocation with no dispatcher step-in; step-in waits for a later phase",
          "pros": "The smallest build; the fastest route to the April 2027 date",
          "cons": "No human override when an allocation goes wrong, against the brief and your Q2 answer that step-in is in the first release"
        },
        {
          "id": "E",
          "text": "No build: grow the desk to about 15 dispatchers a peak shift",
          "pros": "No change for drivers; nothing to agree with the council",
          "cons": "The desk costs more each year, objective 2 still needs a second desk, and the wait at peak stays tied to staffing"
        }
      ],
      "recommendation": "A — It is the only shape that removes the dispatcher from each request, and that is what the desk's ceiling and objective 2 need, while it keeps the override you put in the first release. B keeps the ceiling, C works against the drivers' top fairness complaint, D drops step-in, and E grows the cost the objectives say to hold flat.",
      "rests_on": "the desk tops out near 630 assignments an hour against about 680 requests an hour at peak, at about 70 an hour per dispatcher [observed: intake § Context, Today, in numbers]; 12,000 rides a day would need about 15 dispatchers a peak shift, and a second city its own desk [observed: intake § Context, Why now]; drivers' top complaints are long idle waits while newer drivers got rides, and being sent across the city for a pickup [observed: intake § Context, Drivers]; the cost of operations per ride, the desk included, is to be held flat or lower [observed: intake § Context, objective]; step-in is in the first release and declines carry no penalty [observed: Q2]",
      "answer": "A — automatic allocation with step-in, under the council-agreed base fairness rule. Your two jobs are right, with one tightening to job 1: \"a rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing\" (assigned, not just shown). Job 2 as you wrote it. Keep the two jobs together in one shape — no split: step-in is our safety net for a fairness rule drivers haven't lived with yet. Not chosen: assisted dispatch (keeps the desk's ceiling), open offer (rewards the nearest, fastest phones — the survey's top complaint), allocation without step-in, growing the desk.",
      "answered_by": "owner"
    },
    {
      "id": "Q4",
      "targets": [
        "C4",
        "C12"
      ],
      "kind": "exposure",
      "round": 2,
      "question": "In INIT-PEL-001 (the automatic driver allocation initiative), what does a driver see of the rider when a ride is allocated, and what do dispatchers see of the system's allocations?",
      "scenario": "C4 (actors can act) asks who else sees or receives what the chosen shape (automatic allocation with step-in, your Q3 answer) does. Round 2 now has three questions, not two: exposures and data flows are separate decisions, so the data the shape keeps comes next as its own question. Two exposures change with the shape. The first: an allocated driver now gets the rider's details from the system, not from a dispatcher's call, and may decline with no penalty (your Q2 answer), so whatever the offer shows before the driver accepts is seen by drivers who then decline. The second: dispatchers now see allocations they did not make, which step-in (scope item SCP-03, dispatchers take over or reassign) needs. Actors the brief leaves out, for you to correct: the dispatch desk lead, who decides when the desk steps in; the driver partner council, which agrees the base fairness rule; legal, not yet asked about a duty to explain an allocation; riders whose request finds no driver. Each exposure can be accepted on its own: pick an option, or mix them in your own words.",
      "example": "Exposures of INIT-PEL-001: the allocation offer shows a driver the pickup point and its distance; the rider's first name and the drop-off show only after the driver accepts. Dispatchers see every open request and its allocated driver in the ops console, so they can step in on any of them.",
      "options": [
        {
          "id": "A",
          "text": "The offer shows the pickup point and its distance; the rider's first name and drop-off show only once the driver accepts. Dispatchers see every open request and its allocated driver in the ops console",
          "pros": "A declining driver learns only where the pickup is; no picking rides by destination; dispatchers can step in on any request",
          "cons": "A driver cannot turn down a ride by destination before accepting, which may lead to later cancellations instead"
        },
        {
          "id": "B",
          "text": "The offer shows the pickup point, the drop-off and the rider's first name before the driver accepts. Dispatchers see every open request and its allocated driver",
          "pros": "Drivers decide with the full picture, close to a dispatcher's call today",
          "cons": "Every declining driver has seen the rider's name and destination; drivers can decline short rides freely, which works against the fairness rule"
        },
        {
          "id": "C",
          "text": "The offer as in A. Dispatchers see only requests the system flags to them (no driver found, the driver went offline, declined by several drivers)",
          "pros": "Dispatchers see the least; their attention goes where step-in is needed",
          "cons": "A dispatcher cannot spot a bad allocation the system did not flag, which weakens step-in as the safety net you chose in Q3"
        }
      ],
      "recommendation": "A — Declines carry no penalty in the first release, so the offer should show a declining driver as little as it can and leave no room to pick rides by destination; and step-in as the safety net needs dispatchers to see every allocation. B shows more to drivers who decline, and C hides allocations from the people meant to catch them.",
      "rests_on": "a driver may decline an allocated ride with no penalty in the first release [observed: Q2]; today a driver can refuse a dispatcher's call, and 11% of calls are refused [observed: intake § Context, Not known yet]; step-in is the safety net for a fairness rule drivers have not lived with yet [observed: Q3]; step-in means a dispatcher assigning a request themselves, or reassigning it to another driver, from the ops console [observed: intake § Context, Step in]",
      "answer": "A. The allocation offer shows the driver the pickup point and its distance; the rider's first name and the drop-off show only once the driver accepts. Dispatchers see every open request and its allocated driver in the ops console, so they can step in on any of them. Fact (checked with Farhan Sheikh, dispatch desk lead, 2026-12-23): on a call today the dispatcher reads out the pickup point and the drop-off area (the locality, not the address); the rider's name is given only after the driver says yes. So A shows a declining driver less than today (no drop-off area); deliberate — with no decline penalty in the first release, showing the destination before acceptance would let drivers skip short rides, which works against the fairness rule. If post-accept cancellations rise, showing the drop-off area is a phase-2 tuning. Actors: add the dispatch desk lead (Farhan Sheikh) as the one who decides when the desk steps in; keep the council, legal and riders whose request finds no driver.",
      "answered_by": "owner"
    },
    {
      "id": "Q5",
      "targets": [
        "C4"
      ],
      "kind": "data-flow",
      "round": 2,
      "question": "To apply the base fairness rule, INIT-PEL-001 (the automatic driver allocation initiative) keeps a record of each driver's offers, accepts, declines and idle time: who may see it, and does a summary go to the driver partner council?",
      "scenario": "C4 (actors can act) asks what data the chosen shape keeps or sends beyond the ride request. Automatic allocation with step-in (your Q3 answer) needs, per driver, a running record of offers, accepts, declines and idle time between rides: the base fairness rule (scope item SCP-02, the council-agreed base rule) cannot be applied without it. Drivers' last known location is already kept for matching, so it is not new. Declines carry no penalty in the first release (your Q2 answer), so a per-driver decline count seen on shift could become an informal penalty. How long the record is kept follows the window of the base rule the council agrees; whether keeping it creates a duty to explain an allocation to a driver is legal's to say and is not yet asked. Each flow can be accepted on its own: pick an option, or mix them in your own words.",
      "example": "Data flows of INIT-PEL-001: a per-driver record of offers, accepts, declines and idle time, kept for the window of the council's base fairness rule, used by the allocation and readable by the head of operations and the dispatch desk lead to answer complaints, not by dispatchers on shift. A monthly summary with no driver names goes to the driver partner council.",
      "options": [
        {
          "id": "A",
          "text": "The per-driver record is used by the allocation and readable by the head of operations and the dispatch desk lead (to answer a driver's complaint), not shown to dispatchers on shift; a monthly summary with no driver names (idle-time spread, offers and declines per driver band) goes to the council",
          "pros": "The rule can be applied and checked; the council sees whether it is fair; a decline cannot turn into a penalty on shift",
          "cons": "Dispatchers stepping in cannot see why a driver was or was not chosen"
        },
        {
          "id": "B",
          "text": "As A, and dispatchers on shift also see each driver's record in the ops console",
          "pros": "Dispatchers stepping in see the whole picture",
          "cons": "Every dispatcher sees each driver's declines, which can become the penalty the first release rules out; the widest audience for personal data"
        },
        {
          "id": "C",
          "text": "The per-driver record is used by the allocation only and nobody reads it; no summary goes to the council",
          "pros": "The least personal data seen by people",
          "cons": "Nobody can answer a driver's fairness complaint or show the council that the rule is fair, against the guardrail that drivers must not feel it is less fair"
        }
      ],
      "recommendation": "A — The council and the guardrail both need evidence that allocation is fair, and a driver's complaint needs someone who can read the record; keeping it off the shift screen stops declines becoming a penalty. B shows declines to every dispatcher, and C leaves no one able to show fairness.",
      "rests_on": "ops has agreed to consult the driver partner council before changing how rides are given out [observed: intake § Context, consult it before changing how rides are given out]; drivers' last known location is already kept by the drivers service [observed: .prayog/service-catalog-drivestream-lab.yaml, peela-drivers]; a driver may decline with no penalty in the first release [observed: Q2]; the dispatch desk lead decides when the desk steps in [observed: Q4]; whether automated allocation creates a legal duty to explain an allocation is not yet known [observed: intake § Context, Not known yet]",
      "answer": "A, with two additions in my words: 1. The per-driver record (offers, accepts, declines, idle time) is used by the allocation and readable by the head of operations and the dispatch desk lead to answer a driver's complaint — not by dispatchers on shift. A monthly summary with no driver names (idle-time spread, offers and declines per driver band) goes to the driver partner council. 2. Addition: a dispatcher stepping in sees, for that one allocation, a one-line reason the rule gives (for example \"nearest of the longest-idle drivers\") — never the driver's counts. That answers your option A's con without turning declines into a penalty. 3. Addition: keep the record for the window the council's base rule uses, and never longer than 90 days, until the council agrees the window.",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "targets": [
        "C8"
      ],
      "kind": "domain-state",
      "round": 3,
      "question": "Which states does a ride request go through under INIT-PEL-001 (the automatic driver allocation initiative), what does each mean, and who moves it in and out?",
      "scenario": "C8 (domain states) names every state of the primary entity, the ride request, before the outcome is set. The brief settles three: open (\"open until a driver is assigned or the rider cancels\"), assigned (a driver has accepted; time to assignment ends there) and cancelled before assignment (the rider cancels while the request has no driver), all from its glossary. It is silent on the rest: the time a request waits on one driver's answer (a declined offer goes to the next driver, glossary and your Q2 answer), what happens when no eligible driver accepts, and how a dispatcher's step-in (scope item SCP-03, take over or reassign) stops the system offering the same request at the same time. Scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) may flex to phase 2, with dispatchers handling those cases by hand until then (your Q2 answer). Round 3 has three questions: these states, then the lifecycle stages, then the success, kill and guardrail numbers.",
      "example": "States of a ride request in INIT-PEL-001: open (no driver yet; the rider makes it), offered (put to one driver; accepted, declined, or unanswered within the PRD's offer time), assigned (a driver accepted), cancelled before assignment (the rider cancelled while open or offered), needs a dispatcher (no eligible driver accepted, or a dispatcher took it over; the allocation stops offering it until the dispatcher assigns it). Offline or cancel after assignment returns it to open, or to needs a dispatcher while SCP-04 waits.",
      "options": [
        {
          "id": "A",
          "text": "Five states. Open: no driver yet; the rider makes it. Offered: the allocation has put it to one driver; that driver accepts (to assigned) or declines, and an offer left unanswered for a time the PRD sets counts as a decline (back to open, next driver). Assigned: a driver accepted. Cancelled before assignment: the rider cancelled while open or offered. Needs a dispatcher: no eligible driver accepted, or a dispatcher took it over or chose to reassign it; the allocation stops offering it and the dispatcher's assignment moves it to assigned. A driver going offline or the rider cancelling after assignment (SCP-04) sends it back to open, or to needs a dispatcher while SCP-04 waits",
          "pros": "Every hand-off has one mover; the system and a dispatcher never act on the same request at once; covers the no-driver case",
          "cons": "One more state than the brief names for dispatchers and the console to show"
        },
        {
          "id": "B",
          "text": "Four states: as A without needs a dispatcher; a request with no accepting driver stays open and keeps being offered until the rider cancels; a dispatcher steps in on any open or offered request directly",
          "pros": "Fewer states; the closest to the brief's words",
          "cons": "The system and a dispatcher can offer the same request to two drivers at once; a request nobody accepts just waits for the rider to give up, the cancellation the item exists to cut"
        },
        {
          "id": "C",
          "text": "As A, but a request with no accepting driver is cancelled by the system and the rider is told to try again, instead of going to a dispatcher",
          "pros": "No request waits silently; no desk work for the no-driver case",
          "cons": "Turns a hard-to-place ride into a lost ride; it counts against the cancelled-before-assignment measure the brief wants under 6%"
        }
      ],
      "recommendation": "A — Step-in is the safety net you chose, and it works only if the system stops offering a request once a dispatcher holds it; the no-driver case then lands with a person instead of a lost rider. B lets two drivers get the same ride, and C turns hard rides into cancellations.",
      "rests_on": "a ride request is open until a driver is assigned or the rider cancels, and assigned means accepted [observed: intake § Context, Ride request]; a declined ride goes to the next driver [observed: intake § Context, Decline]; step-in is the safety net and a dispatcher can take over or reassign any request [observed: Q3]; SCP-04 may flex to phase 2 with dispatchers handling those cases by hand [observed: Q2]; fewer than 6% cancelled before assignment is the brief's success line [observed: the intake, What success looks like]",
      "answer": "A — the five states (open, offered, assigned, cancelled before assignment, needs a dispatcher), with your movers, and: once a dispatcher holds a request the allocation stops offering it; a driver going offline or the rider cancelling after assignment sends it back to open, or to needs a dispatcher while SCP-04 waits. My intent for the two limits, for the PRD to confirm (not outline thresholds): an offer left unanswered for about 15 seconds counts as a decline; a request goes to needs a dispatcher after three declined or unanswered offers, or 60 seconds without an assignment, whichever comes first. Why: our success line is a median under 30 s, so a request should not cycle through drivers for minutes before a person sees it.",
      "answered_by": "owner"
    },
    {
      "id": "Q7",
      "targets": [
        "C9"
      ],
      "kind": "scope",
      "round": 3,
      "question": "For a ride request under INIT-PEL-001 (the automatic driver allocation initiative), which lifecycle stages does the first release take on: create, change, retire and dependency lost?",
      "scenario": "C9 (lifecycle) marks each stage of the ride request in, out or n/a; a stage in or out is a scope you decide. Create is the request the rider makes, which starts allocation (scope item SCP-01, allocate a driver to each new ride request). Change is the request's details changing while it is open or offered, for example a new pickup point. Retire is the request leaving allocation: assigned, or cancelled. Dependency lost covers two cases: the assigned driver goes offline (scope item SCP-04, which may flex to phase 2 with dispatchers handling it by hand), and the allocation itself being unavailable, when open requests would otherwise wait with no one offering them. The states are your Q6 answer, with needs a dispatcher as the place a person takes over (scope item SCP-03, dispatchers take over or reassign). Each stage can be decided on its own: pick an option, or mix them in your own words.",
      "example": "Lifecycle of a ride request in INIT-PEL-001: create in (the rider's request starts allocation, SCP-01); change in (a changed pickup point withdraws any offer and allocation restarts, SCP-01); retire in (the request leaves allocation once assigned or cancelled, SCP-01); dependency lost in (a driver going offline, SCP-04, may flex; and while the allocation is unavailable, open requests go to needs a dispatcher for the desk to assign by hand, SCP-03).",
      "options": [
        {
          "id": "A",
          "text": "Create in (SCP-01). Change in: a changed pickup point withdraws any offer and allocation starts again (SCP-01). Retire in: the request leaves allocation once assigned or cancelled (SCP-01). Dependency lost in: the driver going offline (SCP-04, may flex), and while the allocation is unavailable every open request goes to needs a dispatcher and the desk assigns by hand (SCP-03)",
          "pros": "No request is stranded by an edit or an outage; the desk is the fallback it already knows how to be",
          "cons": "The change and outage paths add work to a 12-week first release"
        },
        {
          "id": "B",
          "text": "As A, but change out: a request's details cannot change once made; a rider who needs a different pickup point cancels and requests again",
          "pros": "Narrower first release; one less path to build and test",
          "cons": "Each such case counts as a cancellation before assignment, the measure the brief wants under 6%"
        },
        {
          "id": "C",
          "text": "As A, but the allocation being unavailable is out: the first release has no fallback for it",
          "pros": "Narrowest; no outage path to build",
          "cons": "In an outage every open request waits with no one offering it, exactly the peak harm the item exists to remove, and dispatchers have no signal to take over"
        }
      ],
      "recommendation": "A — Step-in is the safety net you chose, and an outage is when it is most needed, so the desk should get every open request then; a changed pickup should not cost a cancellation. B counts edits against the 6% line, and C leaves requests stranded in an outage.",
      "rests_on": "a request goes to needs a dispatcher when no eligible driver accepts, and the allocation stops offering it there [observed: Q6]; step-in is the safety net for a rule drivers have not lived with yet [observed: Q3]; SCP-04 may flex to phase 2 with dispatchers handling it by hand [observed: Q2]; fewer than 6% cancelled before assignment is the brief's success line [observed: the intake, What success looks like]",
      "answer": "A — create in, change in (only the pickup point, and only while the request is open or offered: it withdraws any offer and allocation starts again), retire in, dependency lost in (the driver going offline under SCP-04, which may flex; and while the allocation is unavailable every open request goes to needs a dispatcher and the desk assigns by hand). Why: an outage at peak is exactly when the desk must get every request, and a rider fixing a wrong pin should not count as a cancellation. Other request details (car type, drop-off) do not change once made — the rider cancels and requests again; that is rare and acceptable.",
      "answered_by": "owner"
    },
    {
      "id": "Q8",
      "targets": [
        "C6",
        "C7",
        "C4"
      ],
      "kind": "success",
      "round": 3,
      "question": "What does INIT-PEL-001 (the automatic driver allocation initiative) count as success, what number says the chosen shape has failed, and what must not get worse?",
      "scenario": "C7 (success is measurable) needs an outcome for the actor, what is counted, the threshold, the window, where the count lands, and a guardrail; C6 (kill assumption) needs a \"fails if\" threshold and what the shape does wrong if it fails. The brief gives the success lines (at peak, over four weeks after launch: median time to assignment under 30 s, fewer than 6% cancelled before assignment, the desk handling the same volume or more with no extra dispatchers) and a guardrail in words (drivers must not feel it is less fair; churn must not rise), but no kill number and no number for \"fair\". Time to assignment is already the ops dashboard's measure; counting requests that reach needs a dispatcher (your Q6 answer) and declined offers is new, so it is a new data flow to the ops dashboard for the PRD to carry. What \"fair\" means stays the council's, and is parked with it to the prd gate, not asked here. Today's baselines: median 3 min 40 s at peak, 19% cancelled before assignment, churn 8.5% a month, 44% of surveyed drivers saying assignments are unfair, 11% of dispatcher calls refused.",
      "example": "Success for INIT-PEL-001, at peak over the four weeks after launch, on the ops dashboard: median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. Guardrail: 30-day driver churn not above 8.5%, and no more than 44% of drivers saying assignments are unfair in the first survey after launch. Kill: fails if, over the first two weeks at peak, more than 25% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered — the rule offers rides drivers refuse.",
      "options": [
        {
          "id": "A",
          "text": "Success: the brief's three lines, at peak over the four weeks after launch, on the ops dashboard. Guardrail: 30-day driver churn not above 8.5% over the same weeks, and no more than 44% of drivers saying assignments are unfair in the first driver survey after launch. Kill: fails if, over the first two weeks at peak, more than 25% of requests reach needs a dispatcher or more than 25% of offers are declined or unanswered; the wrong behaviour is a rule that offers rides drivers refuse, so requests cycle and fall back to the desk",
          "pros": "Uses your numbers for success; the guardrail holds today's baselines; the kill shows within two weeks, before the four-week success window ends",
          "cons": "The 25% kill lines are my numbers, not yours; the survey guardrail waits on the next survey date"
        },
        {
          "id": "B",
          "text": "Success as A. Guardrail: churn not above 8.5% only. Kill: fails if the median time to assignment at peak is above 60 s after two weeks",
          "pros": "The simplest set to count; all from the ops dashboard and churn",
          "cons": "The kill cannot tell a refused-rides rule from a slow one; no fairness number at all against a fairness promise"
        },
        {
          "id": "C",
          "text": "Success as A, plus objective 3 directly: more than 70% of drivers say assignments are fair in the first survey after launch. Guardrail and kill as A",
          "pros": "Ties the item to the board's fairness objective, not only to holding the line",
          "cons": "A 26-point swing from today in one survey is a hard bar for a first release whose fairness rule is only the council's base rule"
        }
      ],
      "recommendation": "A — It keeps your success lines, turns \"must not feel less fair\" into today's numbers, and gives a kill that names the shape's own failure: a rule drivers refuse, more than twice today's 11% refusals. B has no fairness number, and C sets a fairness bar the base rule is not built to reach in one release.",
      "rests_on": "the success lines and their window [observed: the intake, What success looks like]; time to assignment is the ops dashboard's measure [observed: intake § Context, Time to assignment]; churn is 8.5% a month and 44% of surveyed drivers say assignments are unfair [observed: intake § Context, Drivers]; 11% of dispatcher calls are refused today [observed: intake § Context, Not known yet]; the board's objective 3 is churn under 6% and \"fair\" above 70% [observed: intake § Context, objective]; a request reaches needs a dispatcher after three declined or unanswered offers or 60 s [observed: Q6]",
      "answer": "A, with my own kill number and the survey fact. Success (at peak, over the four weeks after launch, on the ops dashboard): median time to assignment under 30 s; fewer than 6% of requests cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. Guardrail: 30-day driver churn not above 8.5% over the same weeks; and no more than 44% of drivers saying assignments are unfair in the driver pulse survey four weeks after launch. Kill (my numbers, yours were close): fails if, over the first two weeks at peak, more than 20% of requests reach needs a dispatcher, or more than 25% of offers are declined or unanswered — the rule offers rides drivers refuse, so requests cycle and fall back to the desk. 20% because the desk only gets headroom back if four in five requests never need it. Fact for the survey (from Anika Rao, ops, today): the driver survey runs quarterly (September, December, March, June); ops will run a short pulse survey of the same question four weeks after launch, so the guardrail does not wait for the next quarter. Why not C: 70% \"fair\" is the board's year-end target; one release on the council's base rule should hold the line, not be judged on the full swing.",
      "answered_by": "owner"
    },
    {
      "id": "Q9",
      "targets": [
        "C8"
      ],
      "kind": "domain-state",
      "round": 3,
      "carried_from": "readiness Q2",
      "question": "When the rider cancels while their request is in needs a dispatcher, which state does it end in, and is it counted as cancelled before assignment?",
      "scenario": "Open question OPQ-02 (a cancel while held, blocking, yours): requirement REQ-16 (the rider cancels) covers a cancel while the request is open or offered only, and says \"a cancel while a dispatcher holds it follows OPQ-02\". The state STA-04 (cancelled before assignment) carries the outline's words \"the rider cancelled while open or offered\", so a request in STA-05 (needs a dispatcher) that the rider cancels fits none of the five states. The brief's glossary is wider: \"cancelled before assignment: the rider cancels while the request has no driver yet\". Option A widens STA-04 from the outline's words to the glossary's. That changes a state the outline decided (outline Q6), so the answer names it (`supersedes: outline Q6`) and the outline is amended through reshape before the PRD carries it. Option C keeps the outline's states as they are.",
      "example": "When the rider cancels while their request is in needs a dispatcher, the request is cancelled before assignment, the same as a cancel while open or offered: it counts in the share of requests cancelled before assignment. The dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees that the request is cancelled and that they can request again.",
      "options": [
        {
          "id": "A",
          "text": "The request goes to cancelled before assignment (STA-04, widened to \"while the request has no driver: open, offered or needs a dispatcher\"); it counts in the under-6% cancellation measure; the dispatcher holding it sees that the rider cancelled and need do nothing; the rider sees MSG-15 (the cancel is confirmed, they can request again)",
          "pros": "Matches the brief's glossary; the success measure counts every rider who gave up before a driver, including the ones the desk was too slow for",
          "cons": "Changes the outline's state meaning, so the outline is amended (reshape) before the next candidate"
        },
        {
          "id": "B",
          "text": "A sixth state, \"cancelled while held\", kept out of the cancellation measure; otherwise as A",
          "pros": "The cancellation measure stays exactly the outline's",
          "cons": "Hides riders the desk was too slow for from the under-6% line; adds a state for every consumer of the ride statuses; also changes the outline's states (reshape)"
        },
        {
          "id": "C",
          "text": "The rider cannot cancel while a dispatcher holds the request: the cancel is refused with MSG-14 (says what cannot be done now and to wait), and the dispatcher assigns or the rider waits",
          "pros": "Keeps the outline's five states unchanged; no reshape",
          "cons": "A rider who wants to leave is held in the app against their will, the opposite of what the item is for; they will close the app anyway, and the request is assigned to a driver who finds no rider"
        }
      ],
      "recommendation": "A — A rider who gives up while the desk holds their request is exactly the cancellation the item exists to cut, so the measure must count it, and the brief's own glossary already calls it cancelled before assignment. B hides that failure, and C traps the rider and sends a driver to an empty pickup.",
      "rests_on": "cancelled before assignment means the rider cancels while the request has no driver yet [observed: intake § Context, Cancelled before assignment]; the outline's state reads \"the rider cancelled while open or offered\" [observed: outline Q6]; fewer than 6% of requests cancelled before assignment is a success line [observed: outline Q8]",
      "answer": "A — a rider cancelling while the request is in needs a dispatcher ends in cancelled before assignment, widened to \"the rider cancels while the request has no driver: open, offered or needs a dispatcher\"; it counts in the under-6% measure; the dispatcher holding it sees that the rider cancelled and does nothing; the rider sees the cancel confirmed and that they can request again. supersedes: outline Q6. I accept that this amends the outline (reshape) — the glossary already meant this. Why: a rider who gives up while the desk holds them is exactly the cancellation this item exists to cut; hiding it or trapping the rider is worse.",
      "answered_by": "owner"
    },
    {
      "id": "Q10",
      "targets": [
        "C8",
        "C12"
      ],
      "kind": "domain-state",
      "round": 3,
      "carried_from": "readiness Q3",
      "question": "In scope item SCP-04, is \"the ride cancelled before pickup\" the assigned driver cancelling, the rider cancelling after assignment, or both, and where does each one send the request?",
      "scenario": "Open question OPQ-03 (blocking, yours): scope item SCP-04 (an allocated driver going offline, or the ride cancelled before pickup) does not say who cancels. Requirement REQ-18 (the ride cancelled after assignment) and journey JRN-06 (the allocated driver drops out before pickup) wait on it. The outline's states (outline Q6) read \"a driver going offline or the rider cancelling after assignment sends it back to open\", so as written a rider who cancels after a driver accepted would have their request offered to drivers again. Options A and B change that outline line, so the answer names it (`supersedes: outline Q6`). Your Q2 answer already amends the same outline question through reshape. Option C keeps the outline's words.",
      "example": "The ride cancelled before pickup is either party's cancel after a driver accepted. When the assigned driver cancels before pickup, the request goes back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits), and the rider sees that their driver can no longer come and a new driver is being found. When the rider cancels after assignment, the request ends as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer.",
      "options": [
        {
          "id": "A",
          "text": "Both are covered, differently. The assigned driver cancelling before pickup sends the request back to open (domain state STA-01) and allocation starts again, or to needs a dispatcher (domain state STA-05) while SCP-04 waits, and the rider sees MSG-16 (their driver cannot come, a new driver is being found). The rider cancelling after assignment ends the request: it leaves allocation as cancelled, is not counted as cancelled before assignment, and the driver is told the rider cancelled and stays online for the next offer",
          "pros": "Each cancel has one meaning; a driver cancel never strands the rider; a rider cancel never sends a driver to an empty pickup; the driver goes back to the pool at once",
          "cons": "Changes the outline's line on a rider cancel after assignment; one new driver message"
        },
        {
          "id": "B",
          "text": "SCP-04's \"cancelled before pickup\" is the assigned driver cancelling only, handled as in A; a rider cancelling after assignment is not this item's: it works as it does today, with nothing new for the driver",
          "pros": "Narrowest; no new message",
          "cons": "Leaves unsaid whether a driver whose rider cancelled is offered the next ride at once, which the allocation needs to know; still changes the outline's line"
        },
        {
          "id": "C",
          "text": "As the outline reads: either cancel after assignment sends the request back to open and allocation starts again",
          "pros": "Keeps the outline's words; no change to outline Q6 from this answer",
          "cons": "A rider who cancelled gets their request offered to new drivers, who drive to a pickup where nobody is waiting"
        }
      ],
      "recommendation": "A — A driver's cancel and a rider's cancel mean opposite things for the request, so they need opposite moves, and the allocation must know the driver is free again. B leaves the driver's return to the pool unsaid, and C sends drivers to riders who have left.",
      "rests_on": "the outline reads \"a driver going offline or the rider cancelling after assignment sends it back to open, or to needs a dispatcher while SCP-04 waits\" [observed: outline Q6]; SCP-04 may flex to phase 2 with dispatchers handling these cases by hand [observed: outline Q2]; a ride request is open until a driver is assigned or the rider cancels [observed: intake § Context, Ride request]",
      "answer": "A — the ride cancelled before pickup is either party's cancel after a driver accepted. The assigned driver cancelling before pickup sends the request back to open and allocation starts again (or to needs a dispatcher while SCP-04 waits); the rider sees that their driver can no longer come and a new driver is being found. The rider cancelling after assignment ends the request as cancelled, not counted as cancelled before assignment; the driver is told the rider cancelled and stays online for the next offer. supersedes: outline Q6. Why: the two cancels mean opposite things; my outline line sending a rider's own cancel back to open was wrong.",
      "answered_by": "owner"
    },
    {
      "id": "Q11",
      "targets": [
        "C8",
        "C4"
      ],
      "kind": "domain-state",
      "round": 3,
      "carried_from": "readiness Q10",
      "question": "When a dispatcher assigns a held request to a driver, does that driver accept or decline it as they would an offer, or is the dispatcher's assignment final?",
      "scenario": "Requirement REQ-09 (a request in needs a dispatcher) moves it to assigned (domain state STA-03) on the dispatcher's assignment, and the driver sees message MSG-09 (\"a dispatcher assigned them this ride\"). Nothing lets that driver accept or decline. But STA-03 means \"a driver has accepted the request; time to assignment ends here\". Today a driver can refuse a dispatcher's call, and 11% of calls are refused. Your outline Q4 fact says the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes. Candidate 1 leaves this unsaid, so spec would guess what the driver sees and whether they can say no. That leaves the negative-paths row R4 (a driver refusing the assignment has no path) and the open-questions row R9 (a guess-point with no open question) failing.",
      "example": "When a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver.",
      "options": [
        {
          "id": "A",
          "text": "A dispatcher's assignment reaches the driver as an offer: they see the pickup point and its distance and accept or decline, with no penalty, within the 15 s offer window. On accept the request is assigned (STA-03), time to assignment ends, and they see the rider's first name, pickup and drop-off (MSG-09). On a decline or no answer the request stays in needs a dispatcher, and the dispatcher sees that the driver declined and picks another",
          "pros": "Assigned keeps one meaning (a driver accepted); no-penalty declines hold for every ride; the desk no longer phones drivers",
          "cons": "A held request can take more than one try at the desk; one more message, to the dispatcher whose driver declined"
        },
        {
          "id": "B",
          "text": "As today: the dispatcher agrees the ride with the driver by phone first, then assigns it in the ops console; the assignment is final when made, and the driver sees MSG-09",
          "pros": "No new path; the closest to how the desk works now",
          "cons": "Every held request costs a call; the driver's yes is never in the system, so time to assignment ends when the dispatcher types it, not when the driver accepted"
        },
        {
          "id": "C",
          "text": "The dispatcher's assignment is final with no accept: the driver sees MSG-09 and must take the ride",
          "pros": "Fastest for the desk; one try per held request",
          "cons": "A driver who cannot take it has no way to say so; contradicts assigned meaning \"a driver accepted\", and works against no-penalty declines in the first release"
        }
      ],
      "recommendation": "A — It keeps assigned meaning accepted, which the time-to-assignment measure needs, and gives every driver the same no-penalty decline whoever offered the ride. B keeps the desk on the phone and loses the accept from the record, and C takes away a refusal drivers have today.",
      "rests_on": "today a driver can refuse a dispatcher's call, and 11% of calls are refused [observed: intake § Context, Not known yet]; on a call today the dispatcher reads out the pickup and the drop-off area and gives the rider's name only after the driver says yes [observed: outline Q4]; time to assignment ends when a driver is assigned (accepted) [observed: intake § Context, Time to assignment]; a driver may decline an allocated ride with no penalty in the first release [observed: outline Q2]; an offer unanswered for 15 s counts as a decline [observed: Q1]",
      "answer": "A — when a dispatcher assigns a held request, the chosen driver receives it as an offer: the pickup point and its distance, to accept or decline with no penalty within 15 s. If they accept, the request is assigned and they see the rider's first name, pickup and drop-off. If they decline or do not answer, the request stays in needs a dispatcher and the dispatcher is told the driver declined, so they can choose another driver. supersedes: outline Q6 (the dispatcher's assignment no longer moves it straight to assigned). Why: assigned must mean a driver accepted, for the measure and for no-penalty declines; and the desk stops phoning drivers.",
      "answered_by": "owner"
    },
    {
      "id": "Q12",
      "targets": [
        "C8",
        "C4"
      ],
      "kind": "domain-state",
      "round": 3,
      "carried_from": "readiness Q11",
      "question": "When the allocation sends a request to needs a dispatcher, is it held by a named dispatcher or does it wait in the desk's queue until one takes it, and what stops two dispatchers acting on it at once?",
      "scenario": "The domain state STA-05 (needs a dispatcher) means \"a person holds the request\". Requirement REQ-07 (offers run out, time runs out, or no eligible driver) moves a request there with no person named: the desk sees it flagged. Requirement REQ-13 (a second dispatcher is refused on a request \"another dispatcher already holds\") and message MSG-13 (\"already held, and by whom\") read \"holds\" as one named dispatcher. So the one state is read two ways, and the states row R17 fails. With your Q10 answer a dispatcher's assignment is now an offer to a driver, and requirement REQ-03 allows at most one driver offered at a time. If two dispatchers could act on the same queued request, two drivers could be offered it at once.",
      "example": "A request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue.",
      "options": [
        {
          "id": "A",
          "text": "One state, two moments: a request the allocation sends to needs a dispatcher waits in the desk's queue, held by no one; the first dispatcher who takes it becomes its holder, and others see who holds it (a second is refused with MSG-13); a dispatcher who takes over an allocated request holds it at once; a holder can put a request back in the queue. STA-05 then means \"the desk has the request, in its queue or held by a named dispatcher; the allocation stops offering it\"",
          "pros": "Every request in the desk has one meaning and at most one holder; no two dispatchers can offer it to two drivers; matches how the desk picks work today",
          "cons": "Rewords STA-05 from the outline's words (`supersedes: outline Q6`); one more act (put back in the queue) for the console"
        },
        {
          "id": "B",
          "text": "Every request reaching needs a dispatcher is given at once to a named dispatcher on shift, in turn; nobody else may act on it unless they take it over",
          "pros": "Keeps \"a person holds it\" literally true at every moment",
          "cons": "Needs the desk's shift roster, which candidate 1 does not have; a busy dispatcher gets requests an idle one could take, so held waits grow at peak"
        },
        {
          "id": "C",
          "text": "No holder: any dispatcher may act on any request in needs a dispatcher, and the first driver's accept wins; a second dispatcher's offer is withdrawn",
          "pros": "No taking step; the fastest for one request",
          "cons": "Two drivers can be offered the same request at once, against REQ-03; MSG-13 and REQ-13 lose their meaning; also rewords STA-05"
        }
      ],
      "recommendation": "A — It gives the state one meaning while keeping at most one driver offered at a time, which your Q10 answer made a live risk at the desk. B needs a roster this item does not have and slows the desk at peak, and C lets two drivers race for one ride.",
      "rests_on": "needs a dispatcher means \"a person holds the request: no eligible driver accepted, a dispatcher took it over or chose to reassign it, or the allocation is unavailable\" [observed: outline Q6]; a second dispatcher is refused on a request another dispatcher already holds, and a request is offered to at most one driver at a time [observed: docs/prd/INIT-PEL-001/1.md, REQ-13 and REQ-03]; a dispatcher's assignment reaches the driver as an offer [observed: Q10]",
      "answer": "A — a request in needs a dispatcher is either in the desk's queue, held by no one, or held by one named dispatcher. A request the allocation sends to the desk waits in the queue, oldest first, until a dispatcher takes it; a dispatcher who takes over an allocated request holds it at once. Only the holder can offer it to a driver; another dispatcher who tries sees that it is held and by whom. A holder can put the request back in the queue. The 2-minute overdue flag (Q4) counts from when the request entered needs a dispatcher, whether queued or held. supersedes: outline Q6. Why: one meaning for the state and never two drivers offered one ride; it is how the desk picks work today.",
      "answered_by": "owner"
    },
    {
      "id": "Q13",
      "targets": [
        "C8"
      ],
      "kind": "domain-state",
      "round": 3,
      "question": "When the rider cancels after a driver accepted, is that a state of its own in the outline's states of a ride request, or does the request just leave allocation?",
      "scenario": "Your answer to readiness Q3 (carried into the outline as Q10) says that the rider cancelling after assignment \"ends the request as cancelled, not counted as cancelled before assignment\", and that the driver is told and stays online for the next offer. The outline's five states (outline Q6) have no state for that end. \"Assigned\" (a driver accepted) says only that the request leaves allocation at pickup. Your readiness Q2 answer widened \"cancelled before assignment\" to mean \"the rider cancels while the request has no driver: open, offered or needs a dispatcher\", so this cancel cannot land there. C8 (domain states) needs every state the shape touches named, with its meaning and who moves it. Your answer gives the move but not whether it is a state, and the outline cannot decide that for you. Readiness Q2 already noted that a new state adds one for every consumer of the ride statuses.",
      "example": "Cancelled after assignment: the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment.",
      "options": [
        {
          "id": "A",
          "text": "A sixth state, \"cancelled after assignment\": the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment",
          "pros": "Every way a request ends has one named state with one meaning and one mover; the ops dashboard tells the two cancels apart by state",
          "cons": "One more state for every consumer of the ride statuses (the rider app, the ops console) to show"
        },
        {
          "id": "B",
          "text": "No new state: the rider's cancel moves the request out of assigned and out of allocation (the lifecycle's retire stage), into whatever cancelled status a ride has today. The outline keeps five states",
          "pros": "Five states; this answer adds nothing new for the ride-status consumers",
          "cons": "The end of a request the allocation touched has no meaning or mover in the outline, so the PRD and spec must take it from today's ride statuses, which nobody in this lane has read"
        },
        {
          "id": "C",
          "text": "One \"cancelled\" state for both cancels: the rider cancelled before pickup, and the state records whether a driver had accepted. The under-6% line counts only the cancels with no driver",
          "pros": "One state for one rider act",
          "cons": "Undoes the meaning you gave \"cancelled before assignment\" in readiness Q2; the success measure then depends on a recorded field, not on the state"
        }
      ],
      "recommendation": "A — Your readiness Q3 answer gives this end its own meaning, kept apart from the under-6% measure, and a state with one mover is how the outline already records the other ends. B leaves that end to statuses nobody here has read, and C reverses your readiness Q2 answer.",
      "rests_on": "the rider cancelling after assignment ends the request as cancelled, not counted as cancelled before assignment, and the driver is told and stays online [observed: readiness Q3]; \"cancelled before assignment\" means the rider cancels while the request has no driver: open, offered or needs a dispatcher [observed: readiness Q2]; \"assigned\" means a driver accepted, and the request leaves allocation at pickup [observed: outline Q6]; a new state adds one for every consumer of the ride statuses [observed: readiness Q2, option B]; fewer than 6% of requests cancelled before assignment is a success line [observed: outline Q8]",
      "answer": "A — a sixth state, \"cancelled after assignment\": the rider cancelled after a driver accepted and before pickup. The rider moves the request in, and it ends there. The driver is told the rider cancelled and stays online for the next offer. It is not counted as cancelled before assignment. Why: every end of a request gets one named state with one meaning and one mover, and the dashboard can tell the two cancels apart; the rider app and console already show today's cancelled status, so the extra state is cheap.",
      "answered_by": "owner"
    },
    {
      "id": "Q14",
      "targets": [
        "C8",
        "C4"
      ],
      "kind": "scope-change",
      "round": 3,
      "carried_from": "readiness Q16",
      "question": "When a dispatcher holds a request and does not offer it, and the 2-minute overdue flag fires, can anyone else take it over, and who?",
      "scenario": "Message MSG-18 (the overdue flag) goes to the desk and the dispatch desk lead and \"says to offer it to a driver now\". But requirement REQ-13 (acting on a request another dispatcher holds) refuses everyone but the holder, and only the holder can put it back in the queue (requirement REQ-26). Nothing ends the request automatically (product decision PDC-18, readiness Q4). So a request held by a dispatcher who stepped away stays with nobody able to act on it while the rider waits, and the message tells the desk lead to do something they cannot do. That fails the user-facing row R16 (a message that presumes a permission the PRD lacks), the negative-paths row R4 (capability CAP-09 has no path for a holder who does not act) and the open-questions row R9 (spec would guess). Objective line OBJ-02 says \"a dispatcher can take over or reassign any request\". Who holds a request was decided in outline Q12 (\"only the holder can offer it; another dispatcher who tries sees that it is held and by whom\"). Options A and B let someone else take a held request, so the answer names `supersedes: outline Q12`: the outline is amended through reshape before candidate 1 is revised again. Option C keeps the outline and moves the take-over to a later phase.",
      "example": "When the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead, may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before.",
      "options": [
        {
          "id": "A",
          "text": "Bring in, desk lead only: once the 2-minute overdue flag fires on a held request, the dispatch desk lead (only) may take it over; it is then held by the desk lead, who offers it to a driver; the dispatcher who held it sees a new message saying the desk lead has taken the request and they need do nothing more. MSG-18 tells the desk lead they can take it over, and tells the other dispatchers who holds it",
          "pros": "OBJ-02 holds for every request; the narrowest new permission, one person, and only after the wait is already overdue; no two dispatchers race for one request",
          "cons": "Changes outline Q12's holder rule (reshape before the next revise); one new act and one new message for the ops console; a held request waits on the desk lead being on shift"
        },
        {
          "id": "B",
          "text": "Bring in, any dispatcher: once the 2-minute overdue flag fires on a held request, any dispatcher on shift may take it over, as from the queue; the first holds it and the holder is told",
          "pros": "The overdue request reaches whoever is free soonest",
          "cons": "Changes outline Q12 (reshape); several dispatchers can try at once, so a second is refused with message MSG-13 (already held, by whom) again; weakens the one-holder rule you chose to stop two drivers being offered one ride"
        },
        {
          "id": "C",
          "text": "Later: in the first release only the holder acts; MSG-18 tells the other dispatchers and the desk lead who holds it and to ask that dispatcher to offer it now or put it back; a desk lead's take-over of a held request goes on the PRD's Later list",
          "pros": "Keeps the outline's states; no reshape; no new permission to build",
          "cons": "A held request whose holder has stepped away has no bound; the rider waits; OBJ-02's \"any request\" does not hold for held requests in the first release, so the candidate breaks a must-hold line"
        }
      ],
      "recommendation": "A — OBJ-02 is a must-hold line, so a held request nobody acts on needs someone who can take it, and A gives that power to one person only after the wait is overdue, keeping one holder at a time. B opens the race the holder rule was meant to stop, and C leaves the rider stuck and breaks OBJ-02.",
      "rests_on": "a dispatcher can take over or reassign any request, and once a dispatcher holds it the system stops offering it [observed: outline objective, OBJ-02]; only the holder can offer a held request and another dispatcher who tries sees it is held and by whom [observed: outline Q12]; a request 2 minutes in needs a dispatcher with no assignment is flagged overdue to the desk and the dispatch desk lead, and nothing ends it automatically [observed: readiness Q4]; the dispatch desk lead decides when the desk steps in [observed: outline Q4]",
      "answer": "A — when the 2-minute overdue flag fires on a request a dispatcher holds, the dispatch desk lead, and only the desk lead (or whoever is acting as desk lead on that shift), may take it over. The request is then held by the desk lead, who offers it to a driver. The dispatcher who held it is told the desk lead has taken the request and they need do nothing more. Other dispatchers see who holds it, as before. supersedes: outline Q12. I accept the reshape. Why: OBJ-02 must hold for every request, and one person after an overdue wait keeps one holder at a time.",
      "answered_by": "owner"
    },
    {
      "id": "Q15",
      "targets": [
        "C4"
      ],
      "kind": "data-flow",
      "round": 3,
      "question": "When someone acts as dispatch desk lead on a shift, do they hold only the take-over of an overdue held request, or also the desk lead's reading of the per-driver record?",
      "scenario": "Your answer to readiness Q16, carried into this outline as Q14, lets the dispatch desk lead \"or whoever is acting as desk lead on that shift\" take over a request a dispatcher holds once the 2-minute overdue flag fires. The desk runs three shifts, so on most shifts the acting desk lead is someone other than Farhan Sheikh, most likely a dispatcher on shift. Outline Q5 made the per-driver record (each driver's offers, accepts, declines and idle time) readable by the head of operations and the dispatch desk lead to answer a driver's complaint, and kept it off dispatchers on shift so that a decline cannot turn into an informal penalty. The outline does not say whether \"the dispatch desk lead\" in that data flow includes whoever is acting, and who sees drivers' personal data is your decision, not the outline's.",
      "example": "Whoever is acting as dispatch desk lead on a shift may take over a request a dispatcher holds once the 2-minute overdue flag fires, and nothing more. The per-driver record of offers, accepts, declines and idle time stays readable only by the head of operations and the dispatch desk lead, never by an acting desk lead or a dispatcher on shift.",
      "options": [
        {
          "id": "A",
          "text": "Take-over only: whoever is acting as desk lead on a shift may take over an overdue held request (Q14) and nothing more; the per-driver record stays readable by the head of operations and the dispatch desk lead (Farhan Sheikh's role) only, never by an acting desk lead or a dispatcher on shift",
          "pros": "No new reader of drivers' declines and idle time; the line Q5 drew around the shift screen holds; a complaint is answered after the ride, so it can wait for the desk lead",
          "cons": "Two kinds of desk lead in the ops console's permissions; a complaint raised on a shift the desk lead does not work waits for them"
        },
        {
          "id": "B",
          "text": "The whole role for the shift: whoever is acting as desk lead holds every desk lead power while acting, the take-over and reading the per-driver record to answer a driver's complaint",
          "pros": "One role with one set of powers; a complaint can be answered on any shift",
          "cons": "A dispatcher who acts as lead one day and works the shift the next has read drivers' decline counts, the informal penalty Q5 kept off the shift screen; more readers of personal data"
        }
      ],
      "recommendation": "A — The take-over is what the rider needs on every shift, while a complaint is answered after the ride and can wait for the desk lead; A gives the acting lead only that. B puts drivers' decline counts in the hands of people who work the shift, which is the penalty Q5 kept out.",
      "rests_on": "the per-driver record is readable by the head of operations and the dispatch desk lead to answer a driver's complaint, not by dispatchers on shift [observed: outline Q5]; the dispatch desk lead, or whoever is acting as desk lead on that shift, may take over a held request once the 2-minute overdue flag fires [observed: readiness Q16]; the desk has 26 dispatchers on three shifts, 9 at each peak [observed: intake § Context, Today, in numbers]; a driver may decline an allocated ride with no penalty in the first release [observed: outline Q2]",
      "answer": "A — take-over only. Whoever is acting as dispatch desk lead on a shift may take over a request a dispatcher holds once the 2-minute overdue flag fires, and nothing more. The per-driver record of offers, accepts, declines and idle time stays readable only by the head of operations and the dispatch desk lead, never by an acting desk lead or a dispatcher on shift. A complaint raised on a shift the desk lead doesn't work waits for the desk lead.",
      "answered_by": "owner"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
