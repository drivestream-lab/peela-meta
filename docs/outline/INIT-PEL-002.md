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
- **Driver** — receives each allocation and may decline it without penalty in the first release (Q8).
- **Dispatcher** — watches allocations in the ops console and takes over or reassigns (scope item SCP-03); sees each allocation's reason in plain terms, never a driver's history numbers or declines (Q6).
- **Head of operations and dispatch desk lead** — the only readers of the per-driver allocation history, for the base rule's review and drivers' complaints (Q5).

Left out by the brief but affected (C4): the driver partner council (agrees the base rule; chair Ramesh Pawar), outside counsel (whether a duty to explain exists), and dispatchers whose work changes (redeployment not decided by ops).

## outcome

A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing. It serves FY 2027 objectives 1 (12,000 rides a day) and 2 (a second city without a second dispatch desk). Must hold OBJ-01: allocation follows the driver partner council's base rule for what is fair (Q3). The first release cannot ship without SCP-01, SCP-02 and SCP-03.

## non-goals

Fares, pricing and surge; pooled or scheduled rides; rider and driver ratings; navigation and ETAs; driver onboarding and payouts; the second city's launch itself (all from the brief). Telling a driver why a ride was allocated is out unless counsel finds a duty to explain (Q2, Q11).

## success-measure

Counted in ops' peak report from the per-request timing record (Q5, Q10): at peak, over four weeks after launch, the median time to assignment is under 30 s; fewer than 6% of requests are cancelled before assignment; the desk handles the same volume or more with no extra dispatchers. **Guardrail:** 30-day driver churn not above 8.5%, and no more than 44% of drivers say assignments are unfair, read in Anika Rao's driver pulse survey four weeks after launch (the regular survey runs quarterly).

## why-now

A national competitor launches in the city in April 2027, and riders compare pickup times first (brief). If nothing ships, harm is high: riders keep waiting 3 min 40 s at peak and about 470 rides a day are lost, and peela cannot reach 12,000 rides a day or open a second city without about 15 dispatchers per peak shift and a second desk.

## kill-assumption

Fails if dispatchers take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch (Q10): the shape's allocations are not trusted or not fast, so dispatchers are back in the loop at every peak. The brief's main claim (the desk cannot keep up at peak) is observed. Two outside facts the shape rests on are parked to the prd gate, brought by the PM (Q11): the council's base rule (if none is agreed, the shape goes back to the shape choice) and counsel's reading on a duty to explain (if a duty is found, telling a driver why moves into phase 1).

## states

The primary entity is the allocation of a ride request to a driver (Q8):

- **requested** — the rider has asked and no driver holds it; the rider moves it in, a decline returns it here, the system or a dispatcher moves it out.
- **allocated** — one driver is given the ride by the base rule or by a dispatcher's reassign; pickup, a decline or a takeover moves it out.
- **taken-over** — a dispatcher holds the request and assigns it by hand, including, in phase 1, a driver gone offline or a cancellation before pickup.

Lifecycle (Q9): create **in** (SCP-01); change **in** (SCP-01 declines, SCP-03 dispatchers); retire **out** for phase 1 (cancellation before pickup by hand, phase 2); dependency lost **out** for phase 1 (driver offline by hand, phase 2).

## budget

12 weeks (2027-W01 to 2027-W12), by the competitor's April 2027 launch in the city (Q1).

## scope

Intent: every ride request gets a driver without a dispatcher, at peak too. In (phase 1): SCP-01, SCP-02, SCP-03. Out: the brief's six items and the driver-facing explanation unless counsel finds a duty. Later (phase 2, may flex): re-allocation after a driver goes offline or a cancellation before pickup; fairness tuning beyond the base rule. Settled by Q2.

## assumptions

None of the recommendations rested on an assumed or unchecked fact; the problem's evidence is observed. The two outside facts (the council's base rule, counsel's reading) are parked with the PM bringing them by the prd gate (§ kill-assumption).

## adjacent

None. No live PRD exists in docs/prd. INIT-PEL-001 is an earlier run of this same brief and will not ship; it was not opened (Q7).

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q3 | one job, for the rider; fairness is must-hold OBJ-01 and its guardrail |
| C2 | settled | — | brief: "a competitor launches in the city in April 2027" |
| C3 | asked | Q4 | four shapes; the system allocates, dispatchers override |
| C4 | asked | Q5, Q6 | two data flows kept; dispatchers see the reason in plain terms only |
| C5 | asked | Q7 | no live PRD; INIT-PEL-001 is an earlier run, not opened |
| C6 | asked | Q10, Q11 | kill at 20% takeovers or 90 s; council and counsel parked to the prd gate |
| C7 | asked | Q10 | the brief's three measures in ops' peak report; churn and pulse-survey guardrail |
| C8 | asked | Q8 | requested, allocated, taken-over; declines return to requested |
| C9 | asked | Q9 | create and change in; retire and dependency lost wait for phase 2 |
| C10 | asked | Q1 | 12 weeks |
| C11 | settled | — | brief: 19% cancelled at peak, about ₹82 lakh a year, hand assignment today |
| C12 | asked | Q2 | phase 1 SCP-01 to SCP-03; offline/cancel re-allocation and tuning later |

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

### Q11 — The council's base rule and counsel's reading, by when (round 3; targets: C6)

By when do the driver partner council's base rule and counsel's reading come back, and what happens if either says no?

| | Choice | Pros | Cons |
|---|---|---|---|
| **A** | Both by the prd gate: you bring the council's base rule and counsel's reading; if the council agrees no base rule, the shape goes back to the shape choice; if counsel finds a duty, telling a driver why moves into phase 1 | The PRD is signed on both answers, not a guess | The prd gate waits on the council's monthly meeting and on counsel |
| **B** | The council's base rule by the prd gate, counsel's reading by the start of the build; same consequences if no | The prd gate waits only on the council | If counsel finds a duty after the PRD is signed, the signed scope changes |

**Recommendation:** A — The shape rests on the council's rule and the first phase's scope rests on counsel's reading, so signing the PRD before either answer signs it on a guess. B saves time only if counsel finds no duty.

**Answer (owner):** "A. Both by the prd gate. I bring the council's base rule (from the chair, Ramesh Pawar; I've asked for the January council agenda) and counsel's reading (sent the question today). If the council agrees no base rule, the shape goes back to the shape choice. If counsel finds a duty, telling a driver why moves into phase 1."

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
      "what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\"; never the driver's history numbers or declines",
      "who": "dispatchers on shift, in the ops console",
      "q": "Q6"
    }
  ],
  "data_flows": [
    {
      "data": "per-driver allocation history: rides allocated, idle time between rides, rides declined",
      "to": "ops' allocation records",
      "who_can_see": "the head of operations and the dispatch desk lead only; never dispatchers on shift",
      "q": "Q5"
    },
    {
      "data": "per-request timing record: requested, allocated, cancelled before allocation",
      "to": "ops' peak report",
      "who_can_see": "ops",
      "q": "Q5"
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
      "mover": "the rider moves it in; a decline returns it here; the system (allocating) or a dispatcher (taking over) moves it out",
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
      "meaning": "a dispatcher holds the request and assigns it by hand, including a driver gone offline or a cancellation before pickup in phase 1",
      "mover": "a dispatcher moves it in and out (assigning or reassigning)",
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
      "value": "dispatchers take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch",
      "behaviour": "the system's allocations are not trusted or not fast, so dispatchers are back in the loop for every peak",
      "q": "Q10"
    },
    {
      "for": "guardrail",
      "value": "30-day driver churn not above 8.5%, and no more than 44% of drivers say assignments are unfair in Anika Rao's driver pulse survey four weeks after launch",
      "q": "Q10"
    }
  ],
  "assumptions": [],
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
      "q": "Q10"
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
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
