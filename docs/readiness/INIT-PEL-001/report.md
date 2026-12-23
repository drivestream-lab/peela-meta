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
on-behalf-of: nikd10x
contributors: none
model: claude-opus-5-5
---

# Readiness — INIT-PEL-001, candidate 1 (stage candidate-1, round 2)

## impact

Candidate 1, revised after round 1, is the automatic allocation with step-in shape (PDC-03) with six states of the ride request (STA-01–STA-06) and the desk's queue and holder (CAP-09). Round 1's findings are fixed: CTR-05 is gone and the council's summary is a data flow (R6); REQ-22's "as today" and the unbounded "at once" are gone (V3); the prose no longer cites the outline for meaning (V5). Round 2 asked four questions (Q14–Q17), all answered by the owner. Q14 settles what the desk's volume counts (OPQ-05) and Q15 where the offer limits count from after a driver drops out (OPQ-06). Q16 lets the dispatch desk lead (or whoever is acting as desk lead on that shift) take over a held request once the 2-minute overdue flag fires, so OBJ-02 holds for every request; it changes who holds a request in needs a dispatcher as outline Q12 decided it (`supersedes: outline Q12`), and the outline does not carry it yet, so the item reshapes. Q17 keeps the record of who moved each request for 90 days. With the answers settled every material row passes; the outline is amended before candidate 1 is revised. ASM-01 (the council's base rule) and ASM-02 (legal's reading) stay open in the decision packet, brought by the owner; they were not asked again.

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`), who might care — not as-built:

- peela-console (dispatchers assign drivers): the desk lead's take-over of an overdue held request and the message to the holder it was taken from (Q16); MSG-18's new wording; the mover shown in the console, kept 90 days (Q17).
- peela-rides (ride lifecycle, rides-api, ride-events): the limits restarting when a request goes back to open (Q15); the mover kept with each move for 90 days, then dropped (Q17).
- peela-drivers (tells a driver about an assignment): offers after a request goes back to open (Q15).
- peela-rider-app: unchanged by this round; never receives the mover (Q13, Q17).
- Not in the catalogue: the allocation itself, the driver app and the ops dashboard (R13); the dashboard counts the desk's volume as Q14 settles.

## questions

Four questions in round 2, each recorded in `docs/readiness/INIT-PEL-001/questions.md` with `answered-by: owner`:

| Q | Targets | Answer | Lands |
|---|---|---|---|
| Q14 | OPQ-05 | A: every request assigned at peak per hour, by the allocation or a dispatcher, at least about 630 an hour with no more than 9 dispatchers on shift | plain (fold) |
| Q15 | OPQ-06 | A: back to open restarts both limits — three offers or 60 s from that moment; time to assignment still counts from the request | plain (fold) |
| Q16 | R16, R4, R9 | A: once overdue, the desk lead (or acting desk lead) may take over a held request; the holder is told | root (scope-change), supersedes outline Q12 |
| Q17 | R7b | B: the mover kept 90 days, readable by the allocation and the ops console, never the rider app; then dropped | plain (fold) |

ASM-01 and ASM-02 were not asked again: the owner brings both (round 1 Q5, Q7), and they wait in the decision packet. No answer in this round was given for the owner, so the packet has no new entry.

## eval

Candidate 1, scored with the round's answers as settled (each such quote cites its question). From round 2 on the same candidate, only what the revise touched and what the answers decide is re-judged. `prayog lint prd` on candidate 1: PASS.

### Pass 1 — R1–R18

| Row | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | objective carried word for word: "A rider asking for a car now gets one online driver assigned within seconds, at peak too, without the desk growing; a dispatcher can still take over or reassign any single request"; budget "12 weeks in total, by the competitor's April 2027 launch" (PDC-01); OBJ-02 holds for held requests once Q16 is folded |
| R2 | PASS | yes | CAP-01–CAP-09 each have REQs; CAP-09 has REQ-23–REQ-26; every REQ cites a CAP |
| R3 | PASS | yes | REQ-07 "within the 5 s a first offer takes"; REQ-22's desk volume settled by Q14 |
| R4 | PASS | yes | CAP-06 waiting: back to open, "three declined or unanswered offers or 60 s from going back to open" (Q15); CAP-09: a held request whose holder does not act is taken over by the desk lead once overdue (Q16) |
| R5 | PASS | yes | actors: rider, driver, dispatcher, desk lead, head of operations, council, legal, the allocation — each with its acts; the desk lead's take-over (Q16) |
| R6 | PASS | yes | "The council's monthly summary (REQ-21) is a message to people, not a contract between systems: it is declared as a data flow" |
| R7 | PASS | yes | nfr: all eight areas specified |
| R7a | PASS | yes | untrusted_input: the pickup point "taken as a location, never as text to render as markup" (PDC-11) |
| R7b | PASS | yes | data_flows: per-driver record, council summary, dashboard counts; the mover record kept 90 days, readable by the allocation and the ops console, never the rider app (Q17) |
| R8 | PASS | yes | ASM-01, ASM-02 open, brought by the owner (round 1 Q5, Q7); ASM-03 accepted-risk with shown_false_by; ASM-04, ASM-05 carried to impact |
| R9 | PASS | yes | OPQ-05 answered (Q14), OPQ-06 answered (Q15); the held request with an idle holder settled by Q16 |
| R10 | PASS | yes | Won't: seven items with why; Later word for word; "Adjacent live PRDs: none" |
| R11 | PASS | yes | REQ-25 "They hold it: only they may offer it or put it back" — results, no control or layout |
| R12 | PASS | yes | nfr Migration "a request a dispatcher is handling when allocation is switched on stays with that dispatcher"; REQ-19 "starts empty at switch-on" |
| R13 | FAIL | no | seams: "The allocation, the per-driver record, the council summary — not settled — the impact map's"; the driver app and the ops dashboard "not in the service catalog" |
| R14 | PASS | yes | JRN-01–JRN-08 numbered from the actor's trigger to what they see; CAP-09 lists JRN-03, JRN-04 |
| R15 | PASS | yes | success "median … under 30 s", "fewer than 6%", the desk's volume as Q14 settles; guardrail "30-day driver churn not above 8.5%"; kill "more than 20% of requests reach needs a dispatcher" — carried from outline Q8; lands through CTR-04 |
| R16 | PASS | yes | MSG-01–MSG-23 say what happened and what to do next; MSG-18 to the desk lead says they can take over an overdue held request, and the holder is told it was taken (Q16) |
| R17 | PASS | yes | STA-01–STA-06 one meaning and one mover each; STA-02's limits restart on back to open (Q15); STA-05's holder can be the desk lead once overdue (Q16, supersedes outline Q12) |
| R18 | PASS | yes | CAPs serve SCP-01–SCP-04; Later carried word for word; the desk lead's take-over decided by the PM as bring-in within SCP-03 (Q16) |

### Pass 2 — V1–V5

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | MSG-20 "Says that driver declined or did not answer, that the request is still theirs, and to offer it to another driver" — words, no component |
| V2 | PASS | none | "Adjacent live PRDs: none — there are no live PRDs in docs/prd/"; no other in-flight candidates |
| V3 | PASS | none | REQ-07 negative path bounded "within the 5 s a first offer takes"; REQ-22 "what that volume counts: OPQ-05" settled by Q14; the remaining "at once" hits (REQ-03, REQ-25) are simultaneity, not speed |
| V4 | PASS | none | nfr Performance "within 5 s" agrees with REQ-07's negative path; success "lands on the ops dashboard through CTR-04 (REQ-22)" |
| V5 | PASS | none | no prose citation of the outline or readiness for meaning; cited ids defined (lint `dangling-id` clean); no closed OPQ cited |

### Pass 3 — H1

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | seven exposures, three data flows, one untrusted input and six states hold against the prose (manifest checks); success.counted_by actor = REQ-04 "on accept … time to assignment ends"; ASM-01 and ASM-03 kills_shape true as the prose says "Kill assumption" |

**Counts:** material FAILs 0; Critical 0; lint clean. **Handover: yes** (R13 fails, not material).

### Recommendation: reshape

1. Q16 changes who holds a request in needs a dispatcher as outline Q12 decided it (`supersedes: outline Q12`): once the 2-minute overdue flag fires, the dispatch desk lead may take over a held request. The outline does not carry it yet, so it is amended (`/write-outline`) before candidate 1 is revised.

## manifest

```json
{
  "id": "INIT-PEL-001",
  "stage": "candidate-1",
  "round": 2,
  "history": [
    {"round": 1, "action": "reshape", "candidate": 1, "failed": ["R6", "R13", "V3", "V5"], "consistency": false}
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0},
  "regressions": [],
  "read": [
    "docs/prd/INIT-PEL-001/1.md",
    "docs/outline/INIT-PEL-001.md",
    "docs/readiness/INIT-PEL-001/report.md",
    "docs/readiness/INIT-PEL-001/questions.md",
    "docs/readiness/INIT-PEL-001/decisions.md",
    "brief",
    ".prayog/service-catalog-drivestream-lab.yaml",
    ".prayog/programme.json",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-001/1.md", "commit": "8a9ef8712a7336f86aef0125bbea662c2f51df07", "status": "unsigned"},
    {"artifact": "outline", "repo": "drivestream-lab/peela-meta", "path": "docs/outline/INIT-PEL-001.md", "commit": "8a9ef8712a7336f86aef0125bbea662c2f51df07", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "candidate 1 is this lane's own paper on the work branch; no gate signs it (it drops at the prd gate)", "effect": "none: it is the paper this stage judges"},
    {"source": "outline", "what": "the outline is this lane's own paper on the work branch; no gate signs it (it drops at the prd gate)", "effect": "Q16 supersedes outline Q12: the outline is amended through reshape"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "material": false, "quote": "objective carried word for word; budget \"12 weeks in total\" (PDC-01); OBJ-02 holds for held requests once Q16 is folded"},
        "R2": {"verdict": "PASS", "quote": "CAP-01–CAP-09 each have REQs; CAP-09 has REQ-23–REQ-26; every REQ cites a CAP"},
        "R3": {"verdict": "PASS", "quote": "REQ-07 \"within the 5 s a first offer takes\"; REQ-22 desk volume settled by Q14"},
        "R4": {"verdict": "PASS", "quote": "CAP-06 waiting: three offers or 60 s from going back to open (Q15); CAP-09 idle holder: desk lead takes over once overdue (Q16)"},
        "R5": {"verdict": "PASS", "quote": "actors: rider, driver, dispatcher, desk lead, head of operations, council, legal, the allocation; desk lead take-over (Q16)"},
        "R6": {"verdict": "PASS", "material": false, "quote": "\"The council's monthly summary (REQ-21) is a message to people, not a contract between systems: it is declared as a data flow\""},
        "R7": {"verdict": "PASS", "material": false, "quote": "nfr: all eight areas specified"},
        "R7a": {"verdict": "PASS", "quote": "untrusted_input: pickup point \"taken as a location, never as text to render as markup\" (PDC-11)"},
        "R7b": {"verdict": "PASS", "quote": "data_flows: per-driver record, council summary, dashboard counts; mover record kept 90 days, allocation and ops console only (Q17)"},
        "R8": {"verdict": "PASS", "quote": "ASM-01, ASM-02 open brought by the owner (round 1 Q5, Q7); ASM-03 accepted-risk; ASM-04, ASM-05 carried to impact"},
        "R9": {"verdict": "PASS", "quote": "OPQ-05 answered (Q14); OPQ-06 answered (Q15); idle holder settled by Q16"},
        "R10": {"verdict": "PASS", "quote": "Won't: seven items with why; Later word for word; \"Adjacent live PRDs: none\""},
        "R11": {"verdict": "PASS", "quote": "REQ-25 \"They hold it: only they may offer it or put it back\" — results, no controls"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"a request a dispatcher is handling when allocation is switched on stays with that dispatcher\"; REQ-19 starts empty at switch-on"},
        "R13": {"verdict": "FAIL", "quote": "seams: the allocation \"not settled — the impact map's\"; the driver app and the ops dashboard \"not in the service catalog\""},
        "R14": {"verdict": "PASS", "quote": "JRN-01–JRN-08 numbered from the trigger to what the actor sees; CAP-09 lists JRN-03, JRN-04"},
        "R15": {"verdict": "PASS", "quote": "success median under 30 s, fewer than 6%, desk volume as Q14 settles; guardrail churn not above 8.5%; kill more than 20% to needs a dispatcher; lands_in CTR-04"},
        "R16": {"verdict": "PASS", "quote": "MSG-01–MSG-23 say what happened and what to do next; MSG-18 to the desk lead and the holder's message settled by Q16"},
        "R17": {"verdict": "PASS", "quote": "STA-01–STA-06 one meaning and mover each; STA-02 limits restart on back to open (Q15); STA-05 holder can be the desk lead once overdue (Q16, supersedes outline Q12)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01–SCP-04; Later word for word; desk lead take-over brought in within SCP-03 by the PM (Q16)"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "MSG-20 \"Says that driver declined or did not answer, that the request is still theirs, and to offer it to another driver\""},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent live PRDs: none\"; no in-flight candidates"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-07 negative path \"within the 5 s a first offer takes\"; REQ-22 volume settled by Q14; REQ-03, REQ-25 \"at once\" is simultaneity"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "nfr Performance \"within 5 s\" agrees with REQ-07; success lands \"through CTR-04 (REQ-22)\""},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "no prose citation of the outline or readiness for meaning; no closed OPQ cited"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "REQ-10 shows every open request and its allocated driver as declared; counted_by actor = REQ-04 accept; ASM-01, ASM-03 kills_shape true as prose says"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "The allocation offer: the pickup point and its distance (the rider's first name and drop-off only after the driver accepts)", "holds": true, "prose_id": "REQ-04", "quote": "The driver sees MSG-02 with the pickup point and its distance only … on accept … the driver then sees the rider's first name and the drop-off"},
        {"what": "Every open request and its allocated driver, in the ops console", "holds": true, "prose_id": "REQ-10", "quote": "They see every open, offered and needs-a-dispatcher request and its allocated driver"},
        {"what": "A one-line reason the rule gives for allocating one request to that driver (never the driver's counts), not kept beyond the request", "holds": true, "prose_id": "REQ-12", "quote": "the reason is shown only to the dispatcher stepping in on that request and is not kept beyond the request (PDC-23)"},
        {"what": "A dispatcher's offer of a held request: the pickup point and its distance (the rider's first name and drop-off only after the driver accepts)", "holds": true, "prose_id": "REQ-23", "quote": "The driver sees MSG-02: the pickup point and its distance only, 15 s to answer, no penalty for declining"},
        {"what": "That the driver declined or did not answer that one dispatcher's offer (never the driver's counts)", "holds": true, "prose_id": "REQ-24", "quote": "the dispatcher sees MSG-20 and may offer it to another driver (PDC-14)"},
        {"what": "That a request in needs a dispatcher is held, and by which named dispatcher", "holds": true, "prose_id": "REQ-13", "quote": "It is refused and they see MSG-13 naming who holds it"},
        {"what": "Who moved each request (the allocation, the driver, the rider or a named dispatcher) and when", "holds": true, "prose_id": "CTR-03", "quote": "who moved it never goes to peela-rider-app (PDC-25)"}
      ],
      "data_checks": [
        {"data": "Per-driver record of offers, accepts, declines and idle time, empty at switch-on with no data from before it, kept for the base rule's window and never longer than 90 days until the council agrees the window", "to": "the allocation", "holds": true, "prose_id": "REQ-19", "quote": "starts empty at switch-on … kept for the base rule's window and never longer than 90 days until the council agrees the window"},
        {"data": "Monthly summary with no driver names: idle-time spread, offers and declines per driver band", "to": "the driver partner council", "holds": true, "prose_id": "REQ-21", "quote": "The council receives a summary with no driver names: idle-time spread, offers and declines per driver band"},
        {"data": "Counts of requests reaching needs a dispatcher and of declined or unanswered offers", "to": "the ops dashboard", "holds": true, "prose_id": "REQ-22", "quote": "The ops dashboard counts … requests reaching needs a dispatcher and declined or unanswered offers"}
      ],
      "input_checks": [
        {"input": "the pickup point the rider sets or changes in the rider app", "holds": true, "prose_id": "REQ-14", "quote": "The rider changes the pickup point while the request is open or offered … allocation starts again for the new pickup point"}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "REQ-05", "quote": "The request goes back to open (STA-01) and on to the next eligible driver"},
        {"id": "STA-02", "holds": true, "prose_id": "REQ-01", "quote": "the allocation offers it to one eligible online driver (STA-02)"},
        {"id": "STA-03", "holds": true, "prose_id": "REQ-23", "quote": "on accept the request is assigned (STA-03), time to assignment ends"},
        {"id": "STA-04", "holds": true, "prose_id": "REQ-16", "quote": "The rider cancels while the request has no driver: open, offered or needs a dispatcher … It is cancelled before assignment (STA-04)"},
        {"id": "STA-05", "holds": true, "prose_id": "REQ-07", "quote": "The request goes to needs a dispatcher (STA-05), into the desk's queue, held by no one, oldest first"},
        {"id": "STA-06", "holds": true, "prose_id": "REQ-27", "quote": "The request is cancelled after assignment (STA-06) and ends there"}
      ],
      "pending_decisions": []
    }
  ],
  "folds": [
    {"q": "Q14", "option": "A", "change": "The desk handles the same volume or more with no extra dispatchers: every request assigned at peak, by the allocation or by a dispatcher, counted per hour on the ops dashboard, is at least today's desk ceiling of about 630 an hour, with no more than today's 9 dispatchers on shift at each peak, over the four weeks after launch", "targets": ["REQ-22", "CTR-04"], "closes": ["OPQ-05"], "new": []},
    {"q": "Q15", "option": "A", "change": "When the assigned driver goes offline or cancels before pickup, the request goes back to open and both limits start again from that moment: it goes to needs a dispatcher after three declined or unanswered offers, or 60 s from going back to open, whichever comes first; time to assignment still counts from when the rider made the request", "targets": ["REQ-17", "REQ-18", "STA-02"], "closes": ["OPQ-06"], "new": []},
    {"q": "Q17", "option": "B", "change": "Every move of a ride request records who moved it (the allocation, the driver, the rider or a named dispatcher) and when; the mover is kept for 90 days, readable by the allocation and the ops console (dispatchers on shift and the dispatch desk lead), never the rider app; after 90 days each move keeps its state and time without the mover; basis: answering complaints and counting the measures", "targets": ["CTR-03"], "closes": [], "new": []}
  ],
  "recommend": {
    "action": "reshape",
    "reasons": [
      {"id": "1", "text": "Q16 changes who holds a request in needs a dispatcher as outline Q12 decided it (supersedes: outline Q12): once overdue, the dispatch desk lead may take over a held request; the outline does not carry it yet", "candidate": 1}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "reshape"}
}
```
