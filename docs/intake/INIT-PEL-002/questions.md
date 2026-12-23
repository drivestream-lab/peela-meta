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

# Questions — INIT-PEL-002

## Q1 — Kind, attributes and id for the automatic driver allocation ask · round 1, 1 of 1

- question: Which kind, attributes and item id does Anika Rao's automatic driver allocation ask get, filed as its intake issue on drivestream-lab/peela-meta?
- scenario: Anika Rao (head of operations) asks that every ride request gets a driver allocated automatically, fair to drivers, with dispatchers able to step in, to meet the FY 2027 objectives (12,000 rides a day, a second city without a second desk). INIT-PEL-001 (the existing initiative for the same problem) stays as it is: this is a new item, not a revision of it. The kind sets the item's whole path (its graph in workflow.yaml) and the id format, so the skill cannot choose it for the product manager. An initiative's intake issue goes on the meta repo, drivestream-lab/peela-meta. The next free initiative number programme-wide is 002 (INIT-PEL-002), the next free enhancement number is 001 (ENH-PEL-001).
- example: Initiative INIT-PEL-002, attribute performance: automatic allocation of a driver to every ride request, fair to drivers, with dispatcher override, so peak demand (about 680 requests an hour, growing toward 12,000 rides a day and a second city) is met without growing the dispatch desk.
- recommendation: A — The ask serves the programme's FY 2027 objectives and changes several repos, which is an initiative's shape, and its success is measured at peak load, which the performance attribute names for every later lane. B loses that signal and C drops the programme context the work depends on.
- rests-on: the ask serves the FY 2027 objectives 1 and 2 [observed: the PM's intake text, Business goal]; success is a median under 30 s at peak against about 680 requests an hour [observed: the PM's intake text, What success looks like; the PM's context text, Today, in numbers]; the next free initiative number programme-wide is 002 [observed: prayog ids propose over the intake issue bodies, branches, pull request heads and merge subjects of every programme repo]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Kind `initiative`, attribute `performance`, id INIT-PEL-002, intake issue on drivestream-lab/peela-meta | Matches an ask that serves board-approved company objectives and reaches the rider app, the ops console and the dispatch behind them; `performance` flags the peak load (680 requests an hour, 12,000 rides a day) and the under-30 s target for every later lane | Adds the performance attribute's attention to every later lane even if the solution turns out to be light on load |
| **B** | Kind `initiative`, no attributes, id INIT-PEL-002, intake issue on drivestream-lab/peela-meta | Same full path as A with nothing extra to carry | The peak throughput and the under-30 s median are the ask's core success measures, and no attribute would say so to the design and spec lanes |
| **C** | Kind `enhancement`, attribute `performance`, id ENH-PEL-001, intake issue on drivestream-lab/peela-meta | Treats it as a change to the existing dispatch flow, a smaller-sounding item | The ask replaces how rides are given out across several repos and needs the programme context (objectives, the driver council, legal); an initiative is the kind that brings that context at triage, an enhancement does not |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: B. Kind initiative, no attributes, id INIT-PEL-002, intake issue on drivestream-lab/peela-meta. The peak load reaches the later lanes through the objective and the success measures; I don't want an attribute on it.
- answered-by: owner
- round: 1
- applies-to: 1

## Q2 — Missing context parts before the intake of INIT-PEL-002 is stored · round 1, 2 of 2

- question: The programme context for INIT-PEL-002 (automatic driver allocation) gives no policies part and no glossary part: how should the intake store them?
- scenario: Round 1 now has two questions, not one: this one was raised by the context check after Q1. The intake of INIT-PEL-002 stores your context text in five parts (objective, actors, facts, policies, glossary), each in your words, and never changes once stored. Your text gives the objective (Company objectives, FY 2027), the actors (Who peela is, Drivers, People) and the facts with their sources (Today, in numbers; the September driver survey; Finance for the revenue and cost figures; Why now; Not known yet). It has no policies section and no glossary. One line already reads as a policy, in your words under Drivers: "Ops has agreed to consult it before changing how rides are given out." A part still missing is stored as `missing` and warned (`context-missing`), never refused; later lanes then ask what it would have answered, and each such question is counted as a context gap at the PRD gate.
- example: Context for INIT-PEL-002: objective, actors and facts as the PM gave them; policies: "Ops has agreed to consult [the driver partner council] before changing how rides are given out"; glossary: missing.
- recommendation: C — The council consultation is an agreed rule that the fairness part of the ask depends on, and storing it as a policy keeps your words while making it visible as one. A leaves it buried as a fact, and B waits on text only you can write.
- rests-on: the context text has no policies or glossary section [observed: the PM's context text]; ops has agreed to consult the council before changing how rides are given out, and it has not yet been consulted [observed: the PM's context text, Drivers]; a missing part is warned, never refused [observed: triage-item SKILL.md § The intake]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Store the text as given: policies and glossary stored `missing`, the council-consultation line stays under facts | Your text goes in exactly as written; nothing waits | The one rule ops has agreed to (consult the driver partner council before changing how rides are given out) is not recorded as a policy, and later lanes see policies as missing |
| **B** | You add a policies part and a glossary part now, in your own words, before it is stored | The fullest context: fewer context gaps later (for example what "assignment", "peak" and "churn" mean, and the rules on drivers declining a ride) | Waits on text only you can write; anything not known yet (whether drivers may decline) still cannot go in |
| **C** | Store the council-consultation line, in your words, under policies (moved from facts, not copied); glossary stored `missing` | The agreed council consultation is recorded as the policy it is, so the fairness work starts from it; nothing waits | The glossary stays missing and warned; the policies part holds only that one rule, and any other policy ops follows arrives later as an answer |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: C. Store the council-consultation line under policies, in my words, moved from facts (not copied): "Ops has agreed to consult it before changing how rides are given out", where "it" is the driver partner council. Store the glossary as missing.
- answered-by: owner
- round: 1
- applies-to: 1
