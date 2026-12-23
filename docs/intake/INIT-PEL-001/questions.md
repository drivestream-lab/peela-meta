---
contract-version: "3"
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: drivestream-lab/peela-meta
role: product-manager
lane: ops
act: triage
actor: claude-code
actor-type: agent
model: claude-opus-5-5
on-behalf-of: nikd10x
---

# Questions — INIT-PEL-001

## Q1 — Kind, attributes, id and intake repo for the automatic driver allocation ask · round 1, 1 of 1

- question: What kind and attributes is Anika Rao's automatic-driver-allocation ask, which id does it take, and which repo holds its intake issue?
- scenario: Anika Rao (head of operations) asks for the system to allocate a driver to every ride request automatically, fair to drivers, with dispatchers able to step in; it serves the board-approved FY 2027 objectives (12,000 rides a day, a second city without a second desk) and touches the rides, drivers, console and rider-app repos. No intake issue exists yet, so this run files one; the kind fixes the item's path and its id format, and triage is the product manager's decision (`ask: always`), so the run cannot settle it alone. Proposed ids: INIT-PEL-001 (the initiative id: first free number in programme PEL, from INIT-{prog}-{nnn}) or ENH-PEL-001 (the enhancement id: first free number, from ENH-{prog}-{nnn}); no PEL item id is in use in any programme repo's issues, branches, pull request heads or merge subjects.
- example: INIT-PEL-001 is an initiative: automatic driver allocation for every ride request, fair to drivers and overridable by dispatchers, to meet the FY 2027 objectives of 12,000 rides a day and a second city without a second dispatch desk. Intake issue on drivestream-lab/peela-meta; no attributes.
- recommendation: A — The ask is a new cross-repo capability driven by board-approved programme objectives and carries business context that only an initiative stores at triage; the peak numbers are outcomes the PRD will carry, not a reason for the performance attribute. An initiative's intake lives in the meta repo.
- rests-on: the ask serves the FY 2027 objectives 1 and 2 and needs allocation that scales without growing the desk [observed: the intake text and its context, § Company objectives, FY 2027]; only the initiative kind stores context at triage [observed: prayog-skills/delivery-contract.yaml artifacts.intake.context_kinds]; INIT-PEL-001 and ENH-PEL-001 are the next free ids [observed: prayog ids propose over every programme repo's intake markers, branches, pull request heads and merge subjects]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Kind `initiative`, no attributes, id INIT-PEL-001, intake issue filed on drivestream-lab/peela-meta | Matches a programme-objective-driven, multi-repo, new-capability ask with business context (objectives, actors, facts, policies); the context is stored with the intake for later lanes | The full PM lane (outline, PRD, readiness) runs before any build, which is slower against the April 2027 competitor launch |
| **B** | Kind `initiative`, attribute `performance`, id INIT-PEL-001, intake issue filed on drivestream-lab/peela-meta | Flags the peak-throughput side (680 requests an hour, median wait under 30 s) for later lanes | The ask is a new allocation capability, not tuning an existing one; the performance attribute adds checks the ask may not need |
| **C** | Kind `enhancement`, no attributes, id ENH-PEL-001, intake issue filed on drivestream-lab/peela-meta | Treats it as a change to the existing ride-request flow; lighter framing | Drops the context (objectives, actors, policies) that only an initiative stores at triage, though the ask rests on the FY 2027 objectives and an open council decision on fairness |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: A — Kind `initiative`, no attributes, id INIT-PEL-001, intake issue filed on drivestream-lab/peela-meta. Why: a new cross-repo capability driven by the board-approved FY 2027 objectives, with business context only an initiative stores at triage; the peak figures are outcomes the PRD will carry, not a reason for the performance attribute.
- answered-by: owner
- round: 1
- applies-to: 1

## Q2 — The context's missing glossary for INIT-PEL-001 · round 1, 2 of 2

- question: The context you gave for INIT-PEL-001 (the automatic driver allocation initiative) has no glossary: store it with the glossary `missing`, or add one now?
- scenario: This run stores your context once, under the contract's five parts, each in your words: **objective** (Company objectives, FY 2027, and Why now), **actors** (Who peela is and the People table), **facts** (Today, in numbers; Drivers; Not known yet), **policies** (the commitment that ops consults the driver partner council before changing how rides are given out, in the Drivers section). The **glossary** is not in it. Once stored, the intake never changes: a term defined later arrives only as an answer to a question. The round count was raised from 1 to 2 because this check comes after the triage answer.
- example: Context-check for INIT-PEL-001: objective, actors, facts and policies given; glossary missing (warned, not refused).
- recommendation: A — Missing context is a warning, never a stop, and the terms that matter most (what "fair" means, whether a driver may decline) are open with the council and legal anyway, so the PM lane will ask them as questions. Option B needs definitions only you hold.
- rests-on: the context has no glossary section [observed: the context text as given, its headings]; a missing part is stored as `missing` and warned, never refused [observed: .claude/skills/triage-item/SKILL.md § The intake]; what "fair" means to drivers is not yet known [observed: the context text, § Not known yet]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Store the context as given; glossary stored `missing` (context-check `missing: glossary`, warned `context-missing`, never refused) | No delay; your text goes in unchanged | Terms like "assignment" versus "allocation", "peak", "fair", "step in" and "online driver" stay undefined; later PM-lane questions they would have answered are tagged as context gaps and listed at the PRD gate |
| **B** | You add a glossary now, in your words, stored as `given` (context-check `complete`) | Later lanes read one meaning per term; fewer context-gap questions | Needs your definitions before the intake is stored; it holds the triage until you give them |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: B — I add a glossary now; store the context with glossary `given`. The mapping of my headings onto objective / actors / facts / policies is right; keep it. Glossary: Ride request: a rider asking for a car now from the rider app; it is open until a driver is assigned or the rider cancels. Assignment / allocation: giving one open ride request to one online driver; today a dispatcher does it by hand ("assignment"); this initiative makes the system do it ("allocation"); same act, different actor. Time to assignment: seconds from the request being made to a driver being assigned (accepted); the ops dashboard's measure. Cancelled before assignment: the rider cancels while the request has no driver yet. Online driver: a driver signed in and marked available for rides in the driver app. Peak: 08:00–10:30 and 17:30–21:00 on any day. Dispatcher / the desk: the ops staff who assign rides by hand from the ops console; the desk is all of them on shift. Step in: a dispatcher taking over an allocation — assigning a request themselves, or reassigning it to another driver — from the ops console. Decline: a driver refusing an allocated ride in the driver app; the ride then goes to the next driver. Fair: deliberately not defined here — what drivers accept as fair is the driver partner council's to say, and is open. Why B: the PRD and design lanes will lean on "assignment" vs "allocation", "step in" and "decline"; one meaning per term now saves questions later. "Fair" stays open on purpose.
- answered-by: owner
- round: 1
- applies-to: 1
