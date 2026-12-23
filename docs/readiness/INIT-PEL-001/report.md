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

# Readiness — INIT-PEL-001, candidate 1 (stage candidate-1, round 1)

## impact

Candidate 1 is the automatic allocation with step-in shape (PDC-03). Round 1 asked 13 questions (Q1–Q13 in the question log), all answered by the owner. Four answers change the ride request's states as the outline decided them (outline Q6): a rider's cancel while a dispatcher holds the request ends in cancelled before assignment (Q2); a driver's cancel and a rider's cancel after assignment move the request differently (Q3); a dispatcher's assignment is an offer the driver accepts or declines (Q10); a request in needs a dispatcher is queued or held by one named dispatcher (Q11). Each names `supersedes: outline Q6`, and the outline does not carry them yet, so the item reshapes: the outline is amended before the next candidate. The other answers settle the offer window and limits (Q1), the rider's view and the 2-minute overdue bound while held (Q4), the per-driver record's day-one start (Q12), and two exposures (Q9, Q13). ASM-01 (the council's base rule) and ASM-02 (legal's reading) stay open; the owner brings both by the prd gate, and both wait in the decision packet. ASM-03 is an accepted risk read at release; ASM-04 and ASM-05 are carried to the impact lane.

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`), who might care — not as-built:

- peela-rides (ride lifecycle, rides-api, ride-events): the five states and their movers, changed by Q2, Q3, Q10, Q11.
- peela-drivers (driver availability and last known location; tells a driver about an assignment): offers, including a dispatcher's offer (Q10); ASM-04 carried.
- peela-console (dispatchers assign drivers): the desk queue and holder (Q11), the overdue flag (Q4), the one-line reason (Q9).
- peela-rider-app (request and follow a ride): the held-request view (Q4); receives state and time, never the mover (Q13).
- peela-common (RideStatus): the new states; ASM-05 carried.
- Not in the catalogue: the allocation itself, the driver app and the ops dashboard (R13).

## questions

Thirteen questions in round 1, each recorded in `docs/readiness/INIT-PEL-001/questions.md` with `answered-by: owner`:

| Q | Targets | Answer | Lands |
|---|---|---|---|
| Q1 | OPQ-01 | A: 15 s per offer; three offers or 60 s from the request; a pickup change restarts neither | plain |
| Q2 | OPQ-02 | A: a cancel while held is cancelled before assignment (widened) | supersedes outline Q6 |
| Q3 | OPQ-03 | A: driver cancel back to open; rider cancel after assignment ends the request | supersedes outline Q6 |
| Q4 | OPQ-04 | A with 2 min: the rider is told a person has it; overdue flag after 2 min held | plain |
| Q5 | ASM-01 | C: open, the owner brings the council's answer by the prd gate | decision packet (brought) |
| Q6 | ASM-03 | A: accepted risk, read at release on the kill lines | plain |
| Q7 | ASM-02 | C: open, the owner brings counsel's reading by the prd gate | decision packet (brought) |
| Q8 | ASM-04, ASM-05 | C: both carried to the impact lane (tech lead) | plain |
| Q9 | PDC-06, H1 | A: the one-line reason is personal data, basis step-in | plain |
| Q10 | R4, R9 | A: a dispatcher's assignment is an offer the driver accepts or declines | supersedes outline Q6 |
| Q11 | R17 | A: needs a dispatcher is queued or held by one named dispatcher | supersedes outline Q6 |
| Q12 | R12 | A: the per-driver record starts empty at switch-on | plain |
| Q13 | H1 | A: the rider app receives state and time, never the mover | plain |

## eval

Candidate 1, scored with the round's answers as settled (each such quote cites its question). `prayog lint prd` on candidate 1: PASS.

### Pass 1 — R1–R18

| Row | Verdict | Material | Quote |
|---|---|---|---|
| R1 | PASS | yes | job: "a rider asking for a car now gets one online driver assigned within seconds"; why-now: "A national competitor launches in the city in April 2027"; budget "12 weeks in total" (PDC-01, outline Q1); objective carried word for word |
| R2 | PASS | yes | CAP-01–CAP-08 each have REQs (REQ-01–REQ-22); every REQ cites a CAP |
| R3 | PASS | yes | REQ-06/REQ-07 bounds settled by Q1 (15 s; three offers or 60 s); REQ-09's result settled by Q4 |
| R4 | PASS | yes | CAP-03 waiting bound "2 minutes in needs a dispatcher" (Q4); a driver declining a dispatcher's offer keeps the request in needs a dispatcher (Q10) |
| R5 | PASS | yes | actors: rider, driver, dispatcher, desk lead, head of operations, council, legal, the allocation — each with its acts (REQ-01–REQ-22) |
| R6 | FAIL | yes | CTR-05: consumer "the driver partner council (a monthly message to people)" — a person is not a contract party; the summary is a data flow |
| R7 | PASS | yes | nfr: security, reliability, performance, observability, privacy, migration, rollback, operations all specified |
| R7a | PASS | yes | untrusted_input: the pickup point "taken as a location, never as text to render as markup" (PDC-11), nfr Security |
| R7b | PASS | yes | data_flows: per-driver record, council summary, dashboard counts, each with who sees it, retention and basis; no pre-switch-on data enters the record (Q12) |
| R8 | PASS | yes | ASM-01, ASM-02 open with brought-by the owner (Q5, Q7); ASM-03 accepted-risk with shown_false_by (Q6); ASM-04, ASM-05 carried to impact (Q8) |
| R9 | PASS | yes | OPQ-01–OPQ-04 answered (Q1–Q4); the dispatcher-assignment guess-point settled by Q10 |
| R10 | PASS | yes | Won't: seven items with why; "Adjacent live PRDs: none" |
| R11 | PASS | yes | REQ text names results ("The request goes to needs a dispatcher (STA-05)"), no control, layout or storage |
| R12 | PASS | yes | requests in flight: nfr Migration "a request a dispatcher is handling when allocation is switched on stays with that dispatcher"; old data: the record starts empty (Q12) |
| R13 | FAIL | no | seams: "The allocation, the per-driver record, the council summary — not settled — the impact map's"; the driver app and the ops dashboard "not in the service catalog" |
| R14 | PASS | yes | JRN-01–JRN-08, numbered steps from the actor's trigger to what they see; every CAP lists a JRN |
| R15 | PASS | yes | success "median time to assignment … under 30 s"; guardrail "30-day driver churn not above 8.5%"; kill "more than 20% of requests reach needs a dispatcher" — carried from outline Q8; lands_in CTR-04 |
| R16 | PASS | yes | MSG-01–MSG-17 each say what happened and what to do next; MSG-08 settled by Q4 |
| R17 | PASS | yes | STA-01–STA-05 with one meaning and a mover each once Q2, Q3, Q10, Q11 are folded; those answers supersede outline Q6, which the reshape amends |
| R18 | PASS | yes | CAPs serve SCP-01–SCP-04; Later carried word for word ("Consequences for drivers who decline too often"…); discovered: none |

### Pass 2 — V1–V5

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | MSG rows state wording rules ("Says a driver is being found for them and that they can wait or cancel"), no component or layout |
| V2 | PASS | none | "Adjacent live PRDs: none — there are no live PRDs in docs/prd/"; no other in-flight candidates |
| V3 | FAIL | should-fix | REQ-22 "desk volume is counted as today" (no referent for today's count); negative path REQ-07 "at once" (no bound) |
| V4 | PASS | none | summary, requirements, contracts and nfr agree (e.g. success "lands through CTR-04 (REQ-22)", nfr Observability "(CTR-03)") |
| V5 | FAIL | should-fix | prose cites the walk-time outline: nfr Privacy "(REQ-04, outline Q4)"; negative paths REQ-12 "Same as above (outline Q5)" |

### Pass 3 — H1

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | exposures: PDC-06 basis corrected to personal data on the basis of step-in (Q9); CTR-03's mover goes only to the allocation and the console, never peela-rider-app (Q13); success.counted_by actor = REQ-04 "on accept … time to assignment ends"; ASM-01 and ASM-03 kills_shape true as the prose says "Kill assumption" |

**Counts:** material FAILs 1 (R6); Critical 0; lint clean. **Handover: no.**

### Recommendation: reshape

1. Q2, Q3, Q10 and Q11 change the ride request's states as the outline decided them (`supersedes: outline Q6`), and the outline does not carry them yet: the outline is amended (`/write-outline`) before candidate 1 is revised.
2. R6 fails: CTR-05 makes the driver partner council (people) a contract consumer; the monthly summary is a data flow, not a contract — the next candidate's fix.

## manifest

```json
{
  "id": "INIT-PEL-001",
  "stage": "candidate-1",
  "round": 1,
  "history": [],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0},
  "read": [
    "docs/prd/INIT-PEL-001/1.md",
    "docs/outline/INIT-PEL-001.md",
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
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-001/1.md", "commit": "07f9bf35ab1df9753f9170f220d45b3cd07a05c2", "status": "unsigned"},
    {"artifact": "outline", "repo": "drivestream-lab/peela-meta", "path": "docs/outline/INIT-PEL-001.md", "commit": "07f9bf35ab1df9753f9170f220d45b3cd07a05c2", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "candidate 1 is this lane's own paper on the work branch; no gate signs it (it drops at the prd gate)", "effect": "none: it is the paper this stage judges"},
    {"source": "outline", "what": "the outline is this lane's own paper on the work branch; no gate signs it (it drops at the prd gate)", "effect": "Q2, Q3, Q10 and Q11 supersede outline Q6: the outline is amended through reshape"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "material": false, "quote": "job: \"a rider asking for a car now gets one online driver assigned within seconds\"; budget \"12 weeks in total\" (PDC-01)"},
        "R2": {"verdict": "PASS", "quote": "CAP-01–CAP-08 each have REQs; every REQ cites a CAP"},
        "R3": {"verdict": "PASS", "quote": "REQ-06/REQ-07 bounds settled by Q1; REQ-09 result settled by Q4"},
        "R4": {"verdict": "PASS", "quote": "CAP-03 waiting bound 2 minutes in needs a dispatcher (Q4); REQ-09 a driver declining a dispatcher's offer keeps the request held (Q10)"},
        "R5": {"verdict": "PASS", "quote": "actors: rider, driver, dispatcher, desk lead, head of operations, council, legal, the allocation"},
        "R6": {"verdict": "FAIL", "material": true, "quote": "CTR-05: consumer \"the driver partner council (a monthly message to people)\" — a person is not a contract party"},
        "R7": {"verdict": "PASS", "material": false, "quote": "nfr: all eight areas specified"},
        "R7a": {"verdict": "PASS", "quote": "untrusted_input: pickup point \"taken as a location, never as text to render as markup\" (PDC-11)"},
        "R7b": {"verdict": "PASS", "quote": "data_flows: per-driver record, council summary, dashboard counts with who sees, retention, basis; REQ-19 record starts empty (Q12)"},
        "R8": {"verdict": "PASS", "quote": "ASM-01, ASM-02 open brought by the owner (Q5, Q7); ASM-03 accepted-risk (Q6); ASM-04, ASM-05 carried to impact (Q8)"},
        "R9": {"verdict": "PASS", "quote": "OPQ-01–OPQ-04 answered (Q1–Q4); REQ-09 dispatcher assignment settled by Q10"},
        "R10": {"verdict": "PASS", "quote": "Won't: seven items with why; \"Adjacent live PRDs: none\""},
        "R11": {"verdict": "PASS", "quote": "REQ-07 \"The request goes to needs a dispatcher (STA-05)\" — results, no controls"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"a request a dispatcher is handling when allocation is switched on stays with that dispatcher\"; REQ-19 record starts empty (Q12)"},
        "R13": {"verdict": "FAIL", "quote": "seams: the allocation \"not settled — the impact map's\"; the driver app and the ops dashboard \"not in the service catalog\""},
        "R14": {"verdict": "PASS", "quote": "JRN-01–JRN-08 numbered from the trigger to what the actor sees"},
        "R15": {"verdict": "PASS", "quote": "success \"median time to assignment … under 30 s\"; guardrail \"churn not above 8.5%\"; kill \"more than 20% of requests reach needs a dispatcher\"; lands_in CTR-04"},
        "R16": {"verdict": "PASS", "quote": "MSG-01–MSG-17 say what happened and what to do next; MSG-08 settled by Q4"},
        "R17": {"verdict": "PASS", "quote": "STA-01–STA-05 one meaning and mover each once Q2, Q3, Q10, Q11 are folded (supersede outline Q6)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01–SCP-04; Later carried word for word; discovered: none"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "MSG-01 \"Says a driver is being found for them and that they can wait or cancel\""},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent live PRDs: none\"; no in-flight candidates"},
        "V3": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-22 \"desk volume is counted as today\"; negative path REQ-07 \"at once\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "success lands \"through CTR-04 (REQ-22)\"; nfr Observability \"(CTR-03)\""},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "nfr Privacy \"(REQ-04, outline Q4)\"; negative path REQ-12 \"Same as above (outline Q5)\""},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "PDC-06 exposure basis personal, step-in (Q9); CTR-03 mover never to peela-rider-app (Q13); counted_by actor = REQ-04 accept"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "The allocation offer: the pickup point and its distance (the rider's first name and drop-off only after the driver accepts)", "holds": true, "prose_id": "REQ-04", "quote": "The driver sees MSG-02 with the pickup point and its distance only; on accept … the driver then sees the rider's first name and the drop-off"},
        {"what": "Every open request and its allocated driver, in the ops console", "holds": true, "prose_id": "REQ-10", "quote": "They see every open, offered and needs-a-dispatcher request and its allocated driver"},
        {"what": "A one-line reason the rule gives for one allocation (never the driver's counts)", "holds": true, "prose_id": "REQ-12", "quote": "They see a one-line reason the rule gives for that allocation (MSG-12), never the driver's counts — basis set to step-in, personal data about the driver (Q9)"}
      ],
      "data_checks": [
        {"data": "Per-driver record of offers, accepts, declines and idle time, kept for the base rule's window and never longer than 90 days until the council agrees the window", "to": "the allocation", "holds": true, "prose_id": "REQ-19", "quote": "kept for the base rule's window and never longer than 90 days until the council agrees the window"},
        {"data": "Monthly summary with no driver names: idle-time spread, offers and declines per driver band", "to": "the driver partner council", "holds": true, "prose_id": "REQ-21", "quote": "The council receives a summary with no driver names: idle-time spread, offers and declines per driver band"},
        {"data": "Counts of requests reaching needs a dispatcher and of declined or unanswered offers", "to": "the ops dashboard", "holds": true, "prose_id": "REQ-22", "quote": "The ops dashboard counts … requests reaching needs a dispatcher and declined or unanswered offers"}
      ],
      "input_checks": [
        {"input": "the pickup point the rider sets or changes in the rider app", "holds": true, "prose_id": "REQ-14", "quote": "The rider changes the pickup point while the request is open or offered … allocation starts again for the new pickup point"}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "REQ-05", "quote": "The request goes back to open (STA-01) and on to the next eligible driver"},
        {"id": "STA-02", "holds": true, "prose_id": "REQ-01", "quote": "the allocation offers it to one eligible online driver (STA-02)"},
        {"id": "STA-03", "holds": true, "prose_id": "REQ-04", "quote": "on accept the request is assigned (STA-03), time to assignment ends — a dispatcher's assignment is an offer too (Q10)"},
        {"id": "STA-04", "holds": true, "prose_id": "REQ-16", "quote": "It is cancelled before assignment (STA-04) — widened to a cancel while held (Q2)"},
        {"id": "STA-05", "holds": true, "prose_id": "REQ-07", "quote": "The request goes to needs a dispatcher (STA-05) — queued or held by one named dispatcher (Q11)"}
      ],
      "pending_decisions": []
    }
  ],
  "recommend": {
    "action": "reshape",
    "reasons": [
      {"id": "1", "text": "Q2, Q3, Q10 and Q11 change the ride request's states as outline Q6 decided them (supersedes: outline Q6); the outline does not carry them yet", "candidate": 1},
      {"id": "2", "text": "R6 fails: CTR-05 makes the driver partner council, people, a contract consumer; the monthly summary is a data flow", "rows": ["R6"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "reshape"}
}
```
