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

# Readiness — INIT-PEL-002, candidate 1 (round 2)

## impact

Candidate 1 (`docs/prd/INIT-PEL-002/1.md`), revised after round 1, is judged at stage `candidate-1`, round 2 of the stage's cap of 5. The revise folded the round 1 answers Q1–Q14 as decisions PDC-12 to PDC-25 and fixed the two should-fix rows (V3: requirement REQ-01 no longer leans on "as today"; V5: the prose no longer cites outline questions). It also added, from the security engineer's handling rule PDC-20, requirement REQ-17 (a takeover or reassign from anyone not a dispatcher on shift is refused), its message MSG-12 and the blocking open question OPQ-10 on what MSG-12 says. One question was asked this round (Q15) and the PM answered it: MSG-12 says the action was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; OPQ-10 closes. Every material row passes and lint is clean: the paper hands over. The decision packet (`docs/readiness/INIT-PEL-002/decisions.md`) still holds the three answers the PM brings from outside parties (the security engineer's rule, the council's base rule ASM-01, counsel's reading ASM-02); it does not hold this loop.

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`): who might care, never as-built.

- peela-rides (owner peela-rides) — "a ride's lifecycle from request to completion": the request's states STA-01 requested, STA-02 allocated, STA-03 taken-over.
- peela-drivers (owner peela-drivers) — "tells a driver about an assignment": assumption ASM-03 (carried to the impact map) and the driver's messages MSG-04 and MSG-05.
- peela-rider-app (owner peela-rider) — the rider's messages MSG-01 to MSG-03.
- peela-console (owner peela-ops-tools) — dispatchers' view, takeover, reassign, the on-shift refusal (REQ-17, MSG-12) and messages MSG-06 to MSG-11.
- No catalogue service names "the driver's app", "ops' peak report" or "ops' allocation records" (R13, not material): the impact map places them.

## questions

| Q | Round | Targets | Kind | Answer | Answered by |
|---|---|---|---|---|---|
| Q1–Q14 | 1 | OPQ-01…OPQ-09, ASM-01…ASM-04, H1 | as round 1 | folded by the revise as PDC-12…PDC-25 | owner |
| Q15 | 2 | OPQ-10 | user-visible | A — MSG-12 says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift | owner |

Recap of Q15, its fold: Recorded Q15 → MSG-12: says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; REQ-17 keeps its refusal; OPQ-10 closes.

## eval

Scored blind on candidate 1. Round 2 re-judges what the revise touched and what Q15 decides; a row whose text nobody touched keeps round 1's verdict.

### Pass 1 — delivery bar

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing"; why-now: "A national competitor launches in the city in April 2027"; budget 12 weeks (PDC-01); objective carried word for word |
| R2 | PASS | CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16 |
| R3 | PASS | REQ-03 "the system keeps trying by the base rule for 90 s; when no driver holds it by then, the request is flagged to the desk"; REQ-07 "within 15 s"; REQ-17 "The action is refused and changes nothing (PDC-20); they are told it was refused (MSG-12)" |
| R4 | PASS | waiting CAP-01 bound "90 s, then flagged to the desk (PDC-13)"; waiting CAP-02 bound "15 s, then back to requested (PDC-14)"; CAP-04 unauthorized REQ-17 |
| R5 | PASS | rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17) |
| R6 | PASS | CTR-01…CTR-04 with operation, field meaning, invariants and errors; CTR-02 errors "not a dispatcher on shift (REQ-17)" |
| R7 | PASS | nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration "N/A — no data moves" |
| R7a | PASS | nfr Security "a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)" |
| R7b | PASS | nfr Privacy: history "kept 12 months, basis operating the driver partnership"; timing record "kept 24 months, basis not-personal" (PDC-19) |
| R8 | PASS | ASM-01, ASM-02 open, the PM brings them by the prd gate (PDC-21, PDC-22); ASM-03 "carried to the impact map (PDC-23)"; ASM-04 "accepted risk (PDC-24)" with shown_false_by "declines above 11% of peak allocations" |
| R9 | PASS | OPQ-10 "owner PM, blocking yes, required by prd, default says the action was refused because only dispatchers on shift can take over or reassign a ride" — settled by Q15 |
| R10 | PASS | Won't and Later lists with why; "Adjacent: none. No live PRD exists in docs/prd"; Discovered "decided later by the PM (PDC-12)" |
| R11 | PASS | REQ-17 "The action is refused and changes nothing" — a result, no control, layout, storage or route |
| R12 | PASS | nfr Migration "requests in flight at launch stay with the dispatcher who holds them"; off-shift staff considered (REQ-17); rider's cancel while requested decided later (PDC-12) |
| R13 | FAIL | seams "driver's app", "ops' allocation records, ops' peak report", "allocation" — "none: no catalogue service names either" (not material; the impact map places them) |
| R14 | PASS | CAP-04 → JRN-03, JRN-04; JRN-03 step 6 "Someone not on shift who tries to take over or reassign is refused and sees MSG-12" |
| R15 | PASS | "fewer than 6% of ride requests are cancelled by the rider before assignment (the rider's action)"; guardrail churn ≤ 8.5% and ≤ 44% unfair; kill "more than 20% of peak allocations" taken over or median above 90 s, "counted there (PDC-19)" |
| R16 | PASS | MSG-12 "what happened and what they can do next — words wait on OPQ-10", settled by Q15: refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18 |
| R17 | PASS | STA-01…STA-03 carried (PDC-08); "Transitions the readiness answers settled: a driver's silence for 15 s returns an allocated request to requested … (PDC-14)"; lifecycle carried (PDC-09) |
| R18 | PASS | CAPs serve SCP-01…SCP-03; REQ-17 serves SCP-03 "dispatchers stepping in from the ops console"; Later carried, plus PDC-12 "later" |

### Pass 2 — consistency

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | MSG-12 "what happened and what they can do next" — words, no component or layout |
| V2 | PASS | none | "Adjacent: none. No live PRD exists in docs/prd"; no other in-flight candidate on this branch |
| V3 | PASS | none | REQ-01 now "the rider sees that a driver is allocated and which driver (MSG-02)"; REQ-05 defines "a dispatcher picks a nearby online driver and assigns the ride, today's workaround" |
| V4 | PASS | none | CTR-03 "requested, allocated, taken over, cancelled before allocation" agrees with REQ-15 and nfr Observability |
| V5 | PASS | none | summary "**Shape (PDC-04):**" — the outline-question citations are gone from the prose; every cited id defined |

### Pass 3 — manifest honesty

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | negative_paths CAP-04 "unauthorized": "REQ-17" matches REQ-17; exposures[0].basis "operating the driver partnership" = PDC-25; untrusted_input handling = PDC-20 = REQ-08, REQ-13, REQ-17; every item holds |

**Counts:** material FAILs 0; Critical 0; lint `PASS docs/prd/INIT-PEL-002/1.md`. **Handover:** yes.

**Recommendation: handover** (candidate 1).

1. Candidate 1 is handover yes: every material R row passes, V1–V5 and H1 pass, lint is clean; only R13 (not material) fails.
2. OPQ-10, the one open product question, is settled by Q15 (MSG-12) and folds into the candidate on its way on.

## manifest

```json
{
  "id": "INIT-PEL-002",
  "stage": "candidate-1",
  "round": 2,
  "history": [
    {"round": 1, "action": "revise", "candidate": 1, "failed": ["R13", "V3", "V5"], "consistency": false}
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0},
  "regressions": [],
  "read": [
    "brief",
    "docs/prd/INIT-PEL-002/1.md",
    "docs/readiness/INIT-PEL-002/report.md",
    "docs/readiness/INIT-PEL-002/questions.md",
    "docs/readiness/INIT-PEL-002/decisions.md",
    ".prayog/service-catalog-drivestream-lab.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-002/1.md", "commit": "e4dc34ff2e3a2a6ed63cd6fc9148788698d38501", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "the candidate is the lane's own paper on its branch, not on the integration branch", "effect": "none: it is judged here and dropped at the prd gate"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing\"; why-now: \"A national competitor launches in the city in April 2027\"; budget 12 weeks (PDC-01); objective carried word for word"},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16"},
        "R3": {"verdict": "PASS", "quote": "REQ-03 \"the system keeps trying by the base rule for 90 s; when no driver holds it by then, the request is flagged to the desk\"; REQ-07 \"within 15 s\"; REQ-17 \"The action is refused and changes nothing (PDC-20); they are told it was refused (MSG-12)\""},
        "R4": {"verdict": "PASS", "quote": "waiting CAP-01 bound \"90 s, then flagged to the desk (PDC-13)\"; waiting CAP-02 bound \"15 s, then back to requested (PDC-14)\"; CAP-04 unauthorized REQ-17"},
        "R5": {"verdict": "PASS", "quote": "rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17)"},
        "R6": {"verdict": "PASS", "quote": "CTR-01…CTR-04 with operation, field meaning, invariants and errors; CTR-02 errors \"not a dispatcher on shift (REQ-17)\""},
        "R7": {"verdict": "PASS", "material": false, "quote": "nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration \"N/A — no data moves\""},
        "R7a": {"verdict": "PASS", "quote": "nfr Security \"a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)\""},
        "R7b": {"verdict": "PASS", "quote": "nfr Privacy: history \"kept 12 months, basis operating the driver partnership\"; timing record \"kept 24 months, basis not-personal\" (PDC-19)"},
        "R8": {"verdict": "PASS", "quote": "ASM-01, ASM-02 open, the PM brings them by the prd gate (PDC-21, PDC-22); ASM-03 \"carried to the impact map (PDC-23)\"; ASM-04 \"accepted risk (PDC-24)\" with shown_false_by \"declines above 11% of peak allocations\""},
        "R9": {"verdict": "PASS", "quote": "OPQ-10 \"owner PM, blocking yes, required by prd, default says the action was refused because only dispatchers on shift can take over or reassign a ride\" — settled by Q15"},
        "R10": {"verdict": "PASS", "quote": "Won't and Later lists with why; \"Adjacent: none. No live PRD exists in docs/prd\"; Discovered \"decided later by the PM (PDC-12)\""},
        "R11": {"verdict": "PASS", "quote": "REQ-17 \"The action is refused and changes nothing\" — a result, no control, layout, storage or route"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"requests in flight at launch stay with the dispatcher who holds them\"; off-shift staff considered (REQ-17); rider's cancel while requested decided later (PDC-12)"},
        "R13": {"verdict": "FAIL", "quote": "seams \"driver's app\", \"ops' allocation records, ops' peak report\", \"allocation\" — \"none: no catalogue service names either\" (not material; the impact map places them)"},
        "R14": {"verdict": "PASS", "quote": "CAP-04 → JRN-03, JRN-04; JRN-03 step 6 \"Someone not on shift who tries to take over or reassign is refused and sees MSG-12\""},
        "R15": {"verdict": "PASS", "quote": "\"fewer than 6% of ride requests are cancelled by the rider before assignment (the rider's action)\"; guardrail churn ≤ 8.5% and ≤ 44% unfair; kill \"more than 20% of peak allocations\" taken over or median above 90 s, \"counted there (PDC-19)\""},
        "R16": {"verdict": "PASS", "quote": "MSG-12 \"what happened and what they can do next — words wait on OPQ-10\", settled by Q15: refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift; MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18"},
        "R17": {"verdict": "PASS", "quote": "STA-01…STA-03 carried (PDC-08); \"Transitions the readiness answers settled: a driver's silence for 15 s returns an allocated request to requested … (PDC-14)\"; lifecycle carried (PDC-09)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01…SCP-03; REQ-17 serves SCP-03 \"dispatchers stepping in from the ops console\"; Later carried, plus PDC-12 \"later\""},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "MSG-12 \"what happened and what they can do next\" — words, no component or layout"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent: none. No live PRD exists in docs/prd\"; no other in-flight candidate on this branch"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-01 now \"the rider sees that a driver is allocated and which driver (MSG-02)\"; REQ-05 defines \"a dispatcher picks a nearby online driver and assigns the ride, today's workaround\""},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "CTR-03 \"requested, allocated, taken over, cancelled before allocation\" agrees with REQ-15 and nfr Observability"},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "summary \"Shape (PDC-04):\" — the outline-question citations are gone from the prose; every cited id defined"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "negative_paths CAP-04 \"unauthorized\": \"REQ-17\" matches REQ-17; exposures[0].basis \"operating the driver partnership\" = PDC-25; untrusted_input handling = PDC-20 = REQ-08, REQ-13, REQ-17; every item holds"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\"; never the driver's history numbers or declines", "holds": true, "prose_id": "REQ-10", "quote": "REQ-10 \"While an allocation is live they see it (ride, driver) and the rule's reason in plain terms (MSG-06); never the driver's history numbers or declines (PDC-25)\""}
      ],
      "data_checks": [
        {"data": "per-driver allocation history: rides allocated, idle time between rides, rides declined", "to": "ops' allocation records", "holds": true, "prose_id": "REQ-16", "quote": "REQ-16 \"it is kept 12 months, basis operating the driver partnership (PDC-19); anyone else, dispatchers on shift included, is refused (MSG-10)\""},
        {"data": "per-request timing record: requested, allocated, taken over, cancelled before allocation", "to": "ops' peak report", "holds": true, "prose_id": "REQ-15", "quote": "REQ-15 \"The per-request timing record holds when each happened (CTR-03), kept 24 months, basis not-personal (PDC-19)\""}
      ],
      "input_checks": [
        {"input": "a driver's decline of an allocated ride", "holds": true, "prose_id": "REQ-08", "quote": "REQ-08 \"a decline is accepted only from the driver who holds the allocation, for the state they saw (PDC-20)\""},
        {"input": "a dispatcher's takeover or reassign", "holds": true, "prose_id": "REQ-17", "quote": "REQ-17 \"A takeover or reassign comes from anyone who is not a dispatcher on shift … The action is refused and changes nothing (PDC-20)\""}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "REQ-03", "quote": "REQ-03 \"A request is in requested (STA-01) and no driver holds it yet\""},
        {"id": "STA-02", "holds": true, "prose_id": "REQ-01", "quote": "REQ-01 \"The request moves to allocated (STA-02) with one driver\""},
        {"id": "STA-03", "holds": true, "prose_id": "REQ-11", "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\""}
      ],
      "pending_decisions": []
    }
  ],
  "folds": [
    {"q": "Q15", "option": "A", "change": "MSG-12: says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift", "targets": ["MSG-12", "REQ-17"], "closes": ["OPQ-10"], "new": []}
  ],
  "recommend": {
    "action": "handover",
    "reasons": [
      {"id": "1", "text": "candidate 1 is handover yes: every material R row, V1–V5 and H1 pass and lint is clean; only R13 (not material) fails", "candidate": 1},
      {"id": "2", "text": "OPQ-10 is settled by Q15 (MSG-12) and folds on the way on", "rows": ["R9", "R16"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "pass"}
}
```
