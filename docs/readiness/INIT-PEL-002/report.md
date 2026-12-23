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

# Readiness — INIT-PEL-002, candidate 1 (round 1)

## impact

Candidate 1 (`docs/prd/INIT-PEL-002/1.md`) is judged at stage `candidate-1`, round 1 of the stage's cap of 5. Fourteen questions were asked and answered by the PM this round (`docs/readiness/INIT-PEL-002/questions.md`, Q1–Q14). Q1 is a root answer (`scope-change`): open question OPQ-08 (a rider cancelling while still requested) goes to the Later list, and in phase 1 it is handled as a cancellation before pickup by a dispatcher. A root answer is not yet a decision in the candidate, so the paper goes back to its author to revise, folding Q1 and every other answer (Q2–Q14). Three answers wait in the decision packet (`docs/readiness/INIT-PEL-002/decisions.md`) as answers the PM brings from an outside party: the security engineer's handling rule (Q9), the driver partner council's base rule (Q10, assumption ASM-01, the kill assumption) and outside counsel's reading (Q11, assumption ASM-02).

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`): who might care, never as-built.

- peela-rides (owner peela-rides) — "a ride's lifecycle from request to completion": the request's states STA-01 requested, STA-02 allocated, STA-03 taken-over, and the rider's cancel (Q1).
- peela-drivers (owner peela-drivers) — "Driver availability and last known location; tells a driver about an assignment": assumption ASM-03 (carried to the impact map, Q12) and the driver's messages MSG-04 and MSG-05.
- peela-rider-app (owner peela-rider) — the rider's messages MSG-01 and MSG-03.
- peela-console (owner peela-ops-tools) — dispatchers' view, takeover, reassign and messages MSG-06 to MSG-11.
- No catalogue service names "the driver's app", "ops' peak report" or "ops' allocation records", which the candidate's seams and contracts CTR-01, CTR-03 and CTR-04 name (R13, not material): the impact map places them.

## questions

| Q | Targets | Kind | Answer | Answered by |
|---|---|---|---|---|
| Q1 | OPQ-08 | scope-change (root) | B — later; in phase 1 handled as a cancellation before pickup (MSG-09) | owner |
| Q2 | OPQ-01 | domain-state | A — keep trying 90 s, then flag to the desk; the rider keeps seeing a driver is being found | owner |
| Q3 | OPQ-02 | domain-state | A — 15 s; silence returns to requested, not kept as a decline | owner |
| Q4 | OPQ-03 | domain-state | A — dispatchers assign by hand as today until allocation runs again | owner |
| Q5 | OPQ-04 | user-visible | A — the rider's waiting view as today; MSG-03 words | owner |
| Q6 | OPQ-05 | user-visible | A — MSG-04 and MSG-05 words | owner |
| Q7 | OPQ-06 | user-visible | A — each dispatcher message names what happened and the next step | owner |
| Q8 | OPQ-07 | data-flow | A — history 12 months, operating the driver partnership; timing record 24 months, not-personal, holds takeovers | owner |
| Q9 | OPQ-09 | domain-state | A — accepted only from the holding driver or a dispatcher on shift, for the state they saw | owner, brought from the security engineer (Vikram Iyer) |
| Q10 | ASM-01 | assumption | C — open; the PM brings the council's answer from its January 2027 meeting, by the prd gate | owner (brought-by the council) |
| Q11 | ASM-02 | assumption | C — open; the PM brings counsel's reading by the prd gate | owner (brought-by counsel) |
| Q12 | ASM-03 | assumption | C — carried to the impact map; the tech lead checks it | owner |
| Q13 | ASM-04 | assumption | A — accepted risk; false if declines are above 11% of peak allocations over four weeks | owner |
| Q14 | H1 | exposure | A — basis operating the driver partnership; shown only to dispatchers on shift while the allocation is live | owner |

## eval

Scored blind on candidate 1, each answer above taken as settled (the quote cites the question).

### Pass 1 — delivery bar

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing"; why-now: "A national competitor launches in the city in April 2027"; budget 12 weeks; objective carried word for word |
| R2 | PASS | CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16 |
| R3 | PASS | REQ-03 "leaves the wait as OPQ-01 settles" — settled by Q2 (90 s, then flagged to the desk); REQ-07 by Q3 (15 s); REQ-05 by Q4 (hand assignment) |
| R4 | PASS | waiting CAP-01 bound 90 s (Q2); waiting CAP-02 bound 15 s (Q3); REQ-08, REQ-09, REQ-12, REQ-13, REQ-14, REQ-16 cover unauthorized, repeat, error, partial |
| R5 | PASS | rider, driver, dispatcher, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); the rider's cancel while requested decided by Q1 |
| R6 | PASS | CTR-01…CTR-04 with operation, field meaning, invariants and errors; "The rider app's view of a request and its allocated driver is as today: no new boundary there" |
| R7 | PASS | nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration "N/A — no data moves" |
| R7a | PASS | untrusted_input "a driver's decline of an allocated ride", "a dispatcher's takeover or reassign" — handling settled by Q9 |
| R7b | PASS | data_flows per-driver history and per-request timing record — retention and basis settled by Q8 |
| R8 | PASS | ASM-01 open, brought by the PM from the council by the prd gate (Q10); ASM-02 open, brought from counsel by the prd gate (Q11); ASM-03 carried to impact, tech lead (Q12); ASM-04 accepted-risk at release, "declines above 11% of peak allocations" (Q13) |
| R9 | PASS | OPQ-01…OPQ-09 each with owner, blocking, required-by, default; the exposure's basis guess-point settled by Q14 |
| R10 | PASS | Won't and Later lists with why; "Adjacent: none. No live PRD exists in docs/prd"; Discovered OPQ-08 |
| R11 | PASS | REQ-01 "The request moves to allocated (STA-02) with one driver" — results, no control, layout, storage or route |
| R12 | PASS | nfr Migration "requests in flight at launch stay with the dispatcher who holds them"; the rider's cancel while requested discovered and decided (Q1) |
| R13 | FAIL | seams "driver's app", "ops' peak report", "ops' allocation records" match no service in .prayog/service-catalog-drivestream-lab.yaml (not material; the impact map places them) |
| R14 | PASS | CAP-01 → JRN-01 … CAP-06 → JRN-05; each journey numbered, from the actor's trigger to what they see |
| R15 | PASS | "fewer than 6% of ride requests are cancelled by the rider before assignment (the rider's action)"; guardrail and kill carried from outline Q10; lands_in CTR-03, which holds takeovers for the kill (Q8) |
| R16 | PASS | MSG-01, MSG-03 settled by Q5; MSG-04, MSG-05 by Q6; MSG-07…MSG-11 by Q7, each naming what happened and the next step |
| R17 | PASS | STA-01…STA-03 carried from outline Q8; lifecycle carried from outline Q9; transitions after the bound, on silence and on the fallback settled by Q2, Q3, Q4 |
| R18 | PASS | CAPs serve SCP-01…SCP-03; Later word for word; discovered OPQ-08 decided by the PM: later (Q1) |

### Pass 2 — consistency

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | MSG-06 "names the ride, the driver and the rule's reason in plain terms" — words, no component or layout |
| V2 | PASS | none | "Adjacent: none. No live PRD exists in docs/prd"; no other in-flight candidate on this branch |
| V3 | FAIL | should-fix | REQ-01 "the rider sees the allocated driver, as today (MSG-02)" — "as today" points at behaviour this paper does not define |
| V4 | PASS | none | CTR-03 "requested, allocated, taken over, cancelled before allocation" vs REQ-15 "(and taken over, as OPQ-07 settles)" — reconciled by Q8 (the timing record holds takeovers) |
| V5 | FAIL | should-fix | prose cites the walk-time outline: actors "may decline it without penalty in the first release (outline Q8)"; nfr Privacy "(PDC-05, outline Q5)" |

### Pass 3 — manifest honesty

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | exposures[0].basis "asked in OPQ-07" did not hold (OPQ-07 asks only the two records) — settled by Q14 (PDC-06, operating the driver partnership); data_flows timing record vs CTR-03 settled by Q8; every other item holds |

**Counts:** material FAILs 0; Critical 0; lint `PASS docs/prd/INIT-PEL-002/1.md`. **Handover:** yes.

**Recommendation: revise** (candidate 1).

1. Q1 is an answered root question (`scope-change`, OPQ-08 → later) that applies to candidate 1 and is not yet a decision in it (R18): the candidate is revised, folding Q1 and every answer Q2–Q14.
2. V3 and V5 should-fix: define the rider's view of the allocated driver instead of "as today" (REQ-01, MSG-02), and drop the "outline Q<n>" citations from the prose.

## manifest

```json
{
  "id": "INIT-PEL-002",
  "stage": "candidate-1",
  "round": 1,
  "history": [],
  "escalation": null,
  "consistency": false,
  "context_gaps": {
    "1": 0
  },
  "read": [
    "brief",
    "docs/prd/INIT-PEL-002/1.md",
    "docs/outline/INIT-PEL-002.md",
    ".prayog/service-catalog-drivestream-lab.yaml",
    ".prayog/programme.json",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/stop.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/delivery-contract.lock.json",
    "prayog-skills/workflow.yaml"
  ],
  "sources": [
    {
      "artifact": "prd-candidate",
      "repo": "drivestream-lab/peela-meta",
      "path": "docs/prd/INIT-PEL-002/1.md",
      "commit": "0931b84dcf528753a39077b28818612ac0c0fe71",
      "status": "unsigned"
    },
    {
      "artifact": "outline",
      "repo": "drivestream-lab/peela-meta",
      "path": "docs/outline/INIT-PEL-002.md",
      "commit": "0931b84dcf528753a39077b28818612ac0c0fe71",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd-candidate",
      "what": "the candidate is the lane's own paper on its branch, not on the integration branch",
      "effect": "none: it is judged here and dropped at the prd gate"
    },
    {
      "source": "outline",
      "what": "the outline is the lane's own paper on its branch; it is signed with the PRD at the prd gate",
      "effect": "none expected: no answer this round changes what the outline decided"
    }
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing\"; why-now: \"A national competitor launches in the city in April 2027\"; budget 12 weeks; objective carried word for word"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-03 \"leaves the wait as OPQ-01 settles\" — settled by Q2 (90 s, then flagged to the desk); REQ-07 by Q3 (15 s); REQ-05 by Q4 (hand assignment)"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "waiting CAP-01 bound 90 s (Q2); waiting CAP-02 bound 15 s (Q3); REQ-08, REQ-09, REQ-12, REQ-13, REQ-14, REQ-16 cover unauthorized, repeat, error, partial"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "rider, driver, dispatcher, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); the rider's cancel while requested decided by Q1"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01…CTR-04 with operation, field meaning, invariants and errors; \"The rider app's view of a request and its allocated driver is as today: no new boundary there\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration \"N/A — no data moves\"",
          "material": false
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "untrusted_input \"a driver's decline of an allocated ride\", \"a dispatcher's takeover or reassign\" — handling settled by Q9"
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows per-driver history and per-request timing record — retention and basis settled by Q8"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-01 open, brought by the PM from the council by the prd gate (Q10); ASM-02 open, brought from counsel by the prd gate (Q11); ASM-03 carried to impact, tech lead (Q12); ASM-04 accepted-risk at release, \"declines above 11% of peak allocations\" (Q13)"
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01…OPQ-09 each with owner, blocking, required-by, default; the exposure's basis guess-point settled by Q14"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "Won't and Later lists with why; \"Adjacent: none. No live PRD exists in docs/prd\"; Discovered OPQ-08"
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01 \"The request moves to allocated (STA-02) with one driver\" — results, no control, layout, storage or route"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "nfr Migration \"requests in flight at launch stay with the dispatcher who holds them\"; the rider's cancel while requested discovered and decided (Q1)"
        },
        "R13": {
          "verdict": "FAIL",
          "quote": "seams \"driver's app\", \"ops' peak report\", \"ops' allocation records\" match no service in .prayog/service-catalog-drivestream-lab.yaml (not material; the impact map places them)"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "CAP-01 → JRN-01 … CAP-06 → JRN-05; each journey numbered, from the actor's trigger to what they see"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "\"fewer than 6% of ride requests are cancelled by the rider before assignment (the rider's action)\"; guardrail and kill carried from outline Q10; lands_in CTR-03, which holds takeovers for the kill (Q8)"
        },
        "R16": {
          "verdict": "PASS",
          "quote": "MSG-01, MSG-03 settled by Q5; MSG-04, MSG-05 by Q6; MSG-07…MSG-11 by Q7, each naming what happened and the next step"
        },
        "R17": {
          "verdict": "PASS",
          "quote": "STA-01…STA-03 carried from outline Q8; lifecycle carried from outline Q9; transitions after the bound, on silence and on the fallback settled by Q2, Q3, Q4"
        },
        "R18": {
          "verdict": "PASS",
          "quote": "CAPs serve SCP-01…SCP-03; Later word for word; discovered OPQ-08 decided by the PM: later (Q1)"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "MSG-06 \"names the ride, the driver and the rule's reason in plain terms\" — words, no component or layout"
        },
        "V2": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "\"Adjacent: none. No live PRD exists in docs/prd\"; no other in-flight candidate on this branch"
        },
        "V3": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "REQ-01 \"the rider sees the allocated driver, as today (MSG-02)\" — \"as today\" points at behaviour this paper does not define"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "CTR-03 \"requested, allocated, taken over, cancelled before allocation\" vs REQ-15 \"(and taken over, as OPQ-07 settles)\" — reconciled by Q8 (the timing record holds takeovers)"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "prose cites the walk-time outline: actors \"may decline it without penalty in the first release (outline Q8)\"; nfr Privacy \"(PDC-05, outline Q5)\""
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "exposures[0].basis \"asked in OPQ-07\" did not hold (OPQ-07 asks only the two records) — settled by Q14 (PDC-06, operating the driver partnership); data_flows timing record vs CTR-03 settled by Q8; every other item holds"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\"; never the driver's history numbers or declines",
          "holds": true,
          "prose_id": "REQ-10",
          "quote": "REQ-10 \"They see each allocation (ride, driver) and the rule's reason in plain terms (MSG-06); never the driver's history numbers or declines\"; audience internal; basis settled by Q14"
        }
      ],
      "data_checks": [
        {
          "data": "per-driver allocation history: rides allocated, idle time between rides, rides declined",
          "to": "ops' allocation records",
          "holds": true,
          "prose_id": "REQ-16",
          "quote": "REQ-16 \"The head of operations and the dispatch desk lead see it (CTR-04); anyone else, dispatchers on shift included, is refused\"; retention and basis by Q8"
        },
        {
          "data": "per-request timing record: requested, allocated, cancelled before allocation",
          "to": "ops' peak report",
          "holds": true,
          "prose_id": "REQ-15",
          "quote": "REQ-15 \"The per-request timing record holds when each happened\"; takeovers held, retention and basis settled by Q8"
        }
      ],
      "input_checks": [
        {
          "input": "a driver's decline of an allocated ride",
          "holds": true,
          "prose_id": "REQ-06",
          "quote": "REQ-06 \"a decline returns the request to requested (STA-01)… the decline is kept only in the per-driver history\"; handling by Q9"
        },
        {
          "input": "a dispatcher's takeover or reassign",
          "holds": true,
          "prose_id": "REQ-11",
          "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\"; handling by Q9"
        }
      ],
      "state_checks": [
        {
          "id": "STA-01",
          "holds": true,
          "prose_id": "REQ-03",
          "quote": "REQ-03 \"A request is in requested (STA-01) and no driver holds it yet\""
        },
        {
          "id": "STA-02",
          "holds": true,
          "prose_id": "REQ-01",
          "quote": "REQ-01 \"The request moves to allocated (STA-02) with one driver\""
        },
        {
          "id": "STA-03",
          "holds": true,
          "prose_id": "REQ-11",
          "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\""
        }
      ],
      "pending_decisions": []
    }
  ],
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "Q1 is an answered root question (scope-change: OPQ-08 later) applying to candidate 1 and not yet a decision in it: the revise folds Q1 and the answers Q2–Q14",
        "rows": [
          "R18"
        ]
      },
      {
        "id": "2",
        "text": "should-fix: REQ-01 and MSG-02 lean on an undefined \"as today\"; the prose cites walk-time outline questions",
        "rows": [
          "V3",
          "V5"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "findings"
  }
}
```
