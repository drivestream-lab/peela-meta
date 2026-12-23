---
contract-version: "3"
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/peela-meta
intake-digest: sha256:6a69ff64ef70a3ea7cf0a9fe19121ac19ea12d8c471fdfb69cef9591fe3dd496
context-check: complete
role: product-manager
lane: ops
act: triage
actor: claude-code
actor-type: agent
on-behalf-of: nikd10x
contributors: none
model: claude-opus-5-5
---

## intake

**Title:** Every ride request gets a driver without a dispatcher, at peak too
**Labels:** `kind/initiative`

Intake from Anika Rao, head of operations:

At peak, riders wait too long for a driver and the dispatch desk can't keep up. Today a rider requests a ride in
the app, and a dispatcher picks a nearby online driver in the ops console and assigns the ride. The desk tops out
near 630 assignments an hour, but peak brings about 680 requests an hour. The median wait for an assignment at
peak is 3 min 40 s, and 19% of peak requests are cancelled before any driver is assigned. About 470 of those
riders a day don't come back: roughly ₹82 lakh a year in lost commission. Drivers complain too: 44% say
assignments are unfair or depend on the dispatcher, and driver churn is 8.5% a month.

We want the system to allocate a driver to every ride request automatically. Allocation should be fair to
drivers, and dispatchers must still be able to step in.

Business goal: this is how we meet the FY 2027 objectives (the context). Growing to 12,000 rides a day and opening a
second city both need allocation that scales without growing the desk.

What success looks like to me, measured at peak over four weeks after launch:
- the median time to assignment is under 30 s;
- fewer than 6% of requests are cancelled before assignment;
- the desk handles the same volume or more with no extra dispatchers.

What must not get worse: drivers must not feel it is less fair. The council has to agree to what "fair" means,
and churn must not rise.

Intent: every ride request gets a driver without a dispatcher, at peak too.

In scope: allocating a driver to each new ride request; what "fair to drivers" means for allocation; dispatchers
stepping in from the ops console (take over or reassign); what happens when an allocated driver goes offline or
the ride is cancelled before pickup.

Out of scope: fares, pricing and surge; pooled or scheduled rides; rider and driver ratings; navigation and ETAs;
driver onboarding and payouts; the second city's launch itself.

Deadline pressure: a competitor launches in the city in April 2027.

<!-- prayog-board: INIT-PEL-001 -->

## context

### objective

**Company objectives, FY 2027 (board-approved, November 2026)**

1. **Grow completed rides from 7,600 to 12,000 a day by December 2027** in this city.
2. **Launch a second city by Q3 2027** without building a second dispatch desk.
3. **Bring driver churn under 6%** and raise "assignments are fair" in the survey above 70%.
4. **Hold the cost of operations per ride flat or lower**, including the dispatch desk.

**Why now**

- A national competitor announced its launch in this city for April 2027. Riders compare pickup times first.
- Objectives 1 and 2 cannot be met with hand assignment: at 12,000 rides a day the peak desk would need about 15
  dispatchers per shift, and a second city would need its own desk.

### actors

**Who peela is**

- A city ride-hailing operator in one metro, live for 26 months. Cars only (hatchback and sedan); no autos,
  bikes, pooling or scheduled rides.
- Drivers are independent partners. peela takes a 20% commission on the fare. The average fare is ₹240, so
  peela earns about ₹48 for each completed ride.
- The business has two sides. Riders choose the app that gets them a car fastest. Drivers stay with the operator
  that keeps them busy and treats them fairly. Losing either side costs the other.

**People**

| Person | Role | What they can answer |
|---|---|---|
| Anika Rao | Head of operations; raised the brief | desk numbers, dispatcher workflow, peak operations |
| Farhan Sheikh | Dispatch desk lead | how dispatchers pick drivers today, when they step in |
| Ramesh Pawar | Chair, driver partner council | what drivers will accept as fair |
| Meera Iyer | Finance | revenue and cost figures above |
| Legal (outside counsel) | — | whether automated allocation has labour or transparency duties in this state: **not yet asked** |

### facts

**Today, in numbers**

| Measure | Off-peak | Peak (08:00–10:30, 17:30–21:00) |
|---|---|---|
| Ride requests per day | 4,600 | 4,100 over 6 hours (about 680 an hour) |
| Online drivers | 650 | 1,050 |
| Median time from request to assignment | 35 s | 3 min 40 s |
| 90th percentile time to assignment | 1 min 50 s | 9 min |
| Requests the rider cancels before any driver is assigned | 4% | 19% |

- About 7,600 rides a day are completed today.
- Peak cancellations before assignment are about 780 rides a day. Roughly 60% of those riders do not request again
  within 15 minutes. That is about 470 lost rides a day: ₹22,500 a day, about ₹82 lakh a year in commission.
- The dispatch desk has 26 dispatchers on three shifts, 9 at each peak. One dispatcher sustains about 70
  assignments an hour, so the desk tops out near 630 an hour at peak against 680 requests. The queue grows
  through every peak.
- The desk costs ₹1.25 crore a year.

**Drivers**

- 1,900 active drivers a month. 30-day driver churn is 8.5%. The company target is under 6%.
- In the September driver survey (n = 412), 44% said assignments are "unfair" or "depend on the dispatcher".
  The top complaints were long idle waits while newer drivers got rides, and being sent across the city for a pickup.
- Idle time between rides at peak, per driver: the median is 9 min, but the slowest 20% of drivers wait over 25 min.

**Not known yet**

- What "fair" means to drivers: the council has not been asked.
- Whether drivers may decline an allocated ride, and what happens if they decline too often. Today a driver can
  refuse a dispatcher's call; 11% of calls are refused.
- Whether automated allocation creates a legal duty to explain an allocation to a driver.
- How many dispatchers are needed once allocation is automatic. Ops expects to redeploy them to driver support,
  not to cut jobs. This is not yet decided.

### policies

- The driver partner council (12 elected drivers, chaired by Ramesh Pawar) meets every month. Ops has agreed to
  consult it before changing how rides are given out. It has not yet been consulted on this initiative.

### glossary

- **Ride request**: a rider asking for a car now from the rider app; it is open until a driver is assigned or the rider cancels.
- **Assignment / allocation**: giving one open ride request to one online driver. Today a dispatcher does it by hand ("assignment"); this initiative makes the system do it ("allocation"). Same act, different actor.
- **Time to assignment**: seconds from the request being made to a driver being assigned (accepted); the ops dashboard's measure.
- **Cancelled before assignment**: the rider cancels while the request has no driver yet.
- **Online driver**: a driver signed in and marked available for rides in the driver app.
- **Peak**: 08:00–10:30 and 17:30–21:00 on any day.
- **Dispatcher / the desk**: the ops staff who assign rides by hand from the ops console; the desk is all of them on shift.
- **Step in**: a dispatcher taking over an allocation — assigning a request themselves, or reassigning it to another driver — from the ops console.
- **Decline**: a driver refusing an allocated ride in the driver app; the ride then goes to the next driver.
- **Fair**: deliberately not defined here — what drivers accept as fair is the driver partner council's to say, and is open.

## context-check

| part | status |
|---|---|
| objective | given |
| actors | given |
| facts | given |
| policies | given |
| glossary | given |
