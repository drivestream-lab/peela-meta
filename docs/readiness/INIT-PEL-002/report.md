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

# Readiness — INIT-PEL-002, candidate 2 (round 5; stage candidate-2, its round 3)

## impact

Candidate 2 (`docs/prd/INIT-PEL-002/2.md`), the red team's rival, was revised by `/write-prd-red` (d3eef9a) onto the amended outline (`docs/outline/INIT-PEL-002.md`). The latest candidate is 2, so this round judges at stage `candidate-2`, its third round (cap 5 per stage). Candidate 1 (`docs/prd/INIT-PEL-002/1.md`) is unchanged since round 4 and keeps its verdicts.

The revise carries outline Q12 to Q27 as decisions from the outline (PDC-12 to PDC-28, `source_stage: outline`, `carried_from` the readiness question), carries the outline's two assumptions word for word (ASM-03, ASM-04 with `from_outline`), and drops the reopening of PDC-10 (`reopens: []`; PDC-10 `replaced_by` PDC-28, as outline Q27 supersedes Q10's kill). `prayog lint prd` passes both candidates. Candidate 2's R8 and R15 now pass. V5 still fails (should fix): its prose cites the outline and bare outline question numbers five times. R13 fails (not material). No material FAIL, no Critical, a clean lint: candidate 2 is handover yes.

Both candidates are now handover yes. Since the outline carries Q27, candidate 1 has the same kill, the same takeover cause and the same MSG-12 as candidate 2: what candidate 2 set out to change is now in both (callout). Candidate 2 goes on to the comparison.

The decision packet (`docs/readiness/INIT-PEL-002/decisions.md`) holds the three answers the PM brings from outside parties: the security engineer's rule (PDC-20), the council's base rule (ASM-01) and counsel's reading (ASM-02). This round adds no entry: every answer in the log is the owner's (`answered-by: owner`), and none is given for the owner.

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`): who might care, never as-built.

- peela-rides (owner peela-rides): "a ride's lifecycle from request to completion". Cares about the request's states STA-01 requested, STA-02 allocated and STA-03 taken-over, and the takeover's cause (flagged or chosen).
- peela-drivers (owner peela-drivers): "Driver availability and last known location; tells a driver about an assignment". Cares about assumption ASM-03 (carried to the impact map) and the driver's messages MSG-04 and MSG-05.
- peela-rider-app (owner peela-rider): the rider's messages MSG-01 to MSG-03.
- peela-console (owner peela-ops-tools): the dispatchers' view, takeover, reassign, flagged rides (MSG-09), the on-shift refusal (REQ-17, MSG-12) and messages MSG-06 to MSG-11.
- No catalogue service names "the driver's app", "ops' peak report" or "ops' allocation records" (R13, not material). The impact map places them.

## questions

| Q | Round | Targets | Kind | Answer | Answered by |
|---|---|---|---|---|---|
| Q1–Q15 | 1–2 | OPQ-01…OPQ-10, ASM-01…ASM-04, H1 | as rounds 1–2 (applies-to 1) | carried into the amended outline as Q12–Q26, and into both candidates as PDC-12…PDC-26; scored, not asked again | owner |
| Q16 | 3 | PDC-10, PDC-19 | success | A: each takeover's cause goes in the timing record, and the kill counts only chosen takeovers; 20% and 90 s stay (applies-to 2; supersedes outline Q10, carried as outline Q27) | owner |

No question is asked this round:

- Candidate 2 opens nothing (`reopens: []`), its shape raises no new unknown, and it has no open product question (`open_questions: []`).
- ASM-01 (the kill assumption) and ASM-02 wait in the decision packet for the answers the PM brings (`brought-by`, Q10, Q11). They are not asked again.
- ASM-03 is carried to the impact map, and ASM-04 is an accepted risk with its signal. Both are decided in the outline (Q23, Q24).
- What candidate 2 still fails (V5, R13) needs no PM decision.

## eval

Each candidate is scored blind, alone, against the rubric in `references/checks.md` and the amended outline.

- **Candidate 1:** its text has not changed since round 4, so its rows keep round 4's verdicts.
- **Candidate 2:** the rows its revise touched are judged again: R8, R9, R15, R17, V4, V5 and H1 (summary, job, success-measure, ASM-03, ASM-04, PDC-10, PDC-12…PDC-28, challenge, open-questions, STA-03, states' transitions). Rows nobody touched keep round 4's verdict.

### Candidate 1 (handover yes)

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (PDC-03)"; why-now "A national competitor launches in the city in April 2027"; budget "12 weeks (2027-W01 to 2027-W12)" (PDC-01); objective carried word for word |
| R2 | PASS | CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16 |
| R3 | PASS | REQ-15 "each takeover's cause: flagged … or chosen, any other takeover a dispatcher makes (PDC-27)", evidence "inspection: peak report against the record for one peak, flagged and chosen takeovers counted apart"; REQ-17 "told it was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift (MSG-12, PDC-26)" |
| R4 | PASS | waiting CAP-01 bound "90 s, then flagged to the desk (PDC-13)"; waiting CAP-02 bound "15 s, then back to requested (PDC-14)"; CAP-04 unauthorized REQ-17 |
| R5 | PASS | rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17) |
| R6 | PASS | CTR-03 "each takeover's cause: flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen (PDC-27)"; CTR-01…CTR-04 with operation, invariants and errors |
| R7 | PASS | nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration "N/A — no data moves" |
| R7a | PASS | nfr Security "a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)" |
| R7b | PASS | nfr Privacy: timing record "kept 24 months, basis not-personal: it names no rider or driver (PDC-05, PDC-19, PDC-27)"; history "kept 12 months, basis operating the driver partnership" |
| R8 | PASS | ASM-01, ASM-02 open, the PM brings them by the prd gate (PDC-21, PDC-22); ASM-03 "carried to the impact map, where the tech lead checks it (PDC-23)" and ASM-04 "accepted risk (PDC-24)", both carried word for word from the outline (`from_outline`) |
| R9 | PASS | open-questions "None. Every user-visible outcome spec would otherwise guess is settled: MSG-12's words are PDC-26"; `open_questions: []` |
| R10 | PASS | Won't and Later lists with why; "Adjacent: none. No live PRD exists in docs/prd" |
| R11 | PASS | REQ-15 "each takeover's cause: flagged … or chosen": what is recorded, with no storage, route or field layout |
| R12 | PASS | nfr Migration "requests in flight at launch stay with the dispatcher who holds them"; off-shift staff (REQ-17); Discovered "none beyond the outline's scope … now in the outline's Later list (PDC-12)" |
| R13 | FAIL | seams "driver's app", "ops' allocation records, ops' peak report", "allocation": "none: no catalogue service names either" (not material; the impact map places them) |
| R14 | PASS | JRN-03 step 2 "the takeover is recorded as chosen (PDC-27)"; JRN-04 step 3 "recorded as flagged with its cause (PDC-27)"; JRN-05 step 1 "chosen and flagged counted apart" |
| R15 | PASS | Kill (PDC-28, `source_stage: outline`, q Q27): "fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch … Only chosen takeovers count", the outline's kill (Q27) word for word; success "cancelled by the rider before assignment (the rider's action)"; guardrail as Q10 |
| R16 | PASS | MSG-12 "says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift (PDC-26)"; MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18 |
| R17 | PASS | STA-03 "flagged in phase 1 (…) or chosen by a dispatcher (PDC-27)", the outline's state (Q8, Q27); "A move into taken-over is recorded with its cause"; lifecycle carried (PDC-09) |
| R18 | PASS | CAPs serve SCP-01…SCP-03; Later carried word for word, including "stopping allocation of a request the rider cancelled while it is still requested" (PDC-12) |

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-15 "each takeover's cause: flagged … or chosen"; MSG-12 is a wording rule: no field name, component or layout |
| V2 | PASS | none | "Adjacent: none. No live PRD exists in docs/prd"; candidate 2's manifest `supersedes: null` |
| V3 | PASS | none | kill "more than 20% of peak allocations … above 90 s, in the four weeks after launch" is bounded; REQ-15 "any other takeover a dispatcher makes" defines chosen |
| V4 | PASS | none | CTR-03 "each takeover's cause … (PDC-27)" agrees with REQ-15, STA-03, nfr Observability, nfr Privacy and `data_flows[1]`; summary "Kill (PDC-28)" agrees with success-measure |
| V5 | PASS | none | open-questions "MSG-12's words are PDC-26": no citation of another candidate or of readiness in the prose; ASM-03 "(Q23)" and ASM-04 "(Q24)" are the outline's assumptions carried word for word (rule 8) |
| H1 | PASS | none | `data_flows[1].data` "taken over with its cause" = REQ-15 and CTR-03; `exposures[0].basis` = PDC-25; `untrusted_input` handling = PDC-20 = REQ-08, REQ-17; `success.counted_by` "actor"; `assumptions[0].kills_shape` true = ASM-01 "kill"; every item holds |

**Counts:** material FAILs 0 (R13 fails, not material); Critical 0; lint `PASS docs/prd/INIT-PEL-002/1.md`. **Handover:** yes.

### Candidate 2 (handover yes)

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (PDC-03)"; why-now "A national competitor launches in the city in April 2027"; budget "12 weeks (2027-W01 to 2027-W12)" (PDC-01); objective "(outline, word for word)" matches |
| R2 | PASS | CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16 |
| R3 | PASS | REQ-15 "each takeover's cause: flagged … or chosen … ops' peak report counts the success measure from it, and the kill from the chosen takeovers (PDC-28)", evidence "inspection: peak report against the record for one peak, flagged and chosen takeovers counted apart" |
| R4 | PASS | waiting CAP-01 bound "90 s, then flagged to the desk (PDC-13)"; waiting CAP-02 bound "15 s, then back to requested (PDC-14)"; CAP-04 unauthorized REQ-17 |
| R5 | PASS | rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17) |
| R6 | PASS | CTR-03 "each takeover's cause: flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen (PDC-27)"; CTR-01…CTR-04 with operation, invariants and errors |
| R7 | PASS | nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration "N/A — no data moves" |
| R7a | PASS | nfr Security "a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)" |
| R7b | PASS | nfr Privacy: timing record "kept 24 months, basis not-personal: it names no rider or driver (PDC-19, PDC-27)"; history "kept 12 months, basis operating the driver partnership" |
| R8 | PASS | ASM-01 "open … the PM brings the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate (PDC-21)" and ASM-02 open (PDC-22), both waiting in the decision packet; ASM-03 "drivers' availability and last known location are known to the system when a request arrives; carried to the impact map, where the tech lead checks it (Q23)" and ASM-04 "drivers decline automatic allocations no more often than the 11% of dispatchers' calls they refuse today; accepted risk, shown false if … (Q24)", each with `from_outline` word for word, status carried (PDC-23) and accepted risk with `shown_false_by` (PDC-24) |
| R9 | PASS | open-questions "None. Every user-visible outcome spec would otherwise guess is settled: MSG-12's words are PDC-26"; `open_questions: []` |
| R10 | PASS | Won't and Later lists with why; "Adjacent: none. No live PRD exists in docs/prd"; Discovered "decided **later** by the PM (PDC-12)" |
| R11 | PASS | REQ-15 "each takeover's cause: flagged … or chosen": what is recorded, with no storage, route or field layout |
| R12 | PASS | nfr Migration "requests in flight at launch stay with the dispatcher who holds them"; off-shift staff (REQ-17); rider's cancel while requested decided later (PDC-12) |
| R13 | FAIL | seams "driver's app", "ops' allocation records, ops' peak report", "allocation": "none: no catalogue service names either" (not material; the impact map places them) |
| R14 | PASS | JRN-03 step 2 "the takeover is recorded as chosen"; JRN-04 step 3 "the takeover is recorded as flagged with its cause"; JRN-05 step 1 "chosen and flagged counted apart" |
| R15 | PASS | Kill (PDC-28, `source_stage: outline`, q Q27, PDC-10 `replaced_by` PDC-28): "fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch … Only chosen takeovers count", the outline's kill (Q27) word for word; success "cancelled by the rider before assignment (the rider's action)"; guardrail "30-day driver churn not above 8.5%, and no more than 44% of drivers say assignments are unfair" (Q10) |
| R16 | PASS | MSG-09 "says why the ride needs a dispatcher (driver offline, cancelled before pickup, or no driver within 90 s) and to take it over"; MSG-12 settled (PDC-26); MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18 |
| R17 | PASS | STA-03 "a dispatcher holds the request and assigns it by hand: flagged in phase 1 (a driver gone offline, a cancellation before pickup, or no driver within 90 s) or chosen by a dispatcher (PDC-27)", the outline's state (Q8, Q27); mover "a dispatcher on shift … only for the state they saw (PDC-20)" agrees with REQ-11, REQ-13, REQ-17; lifecycle carried (PDC-09) |
| R18 | PASS | CAPs serve SCP-01…SCP-03; Later carried word for word, including "stopping allocation of a request the rider cancelled while it is still requested" (PDC-12) |

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-15 "each takeover's cause: flagged … or chosen" is a requirement, with no field name or component |
| V2 | PASS | none | "Adjacent: none. No live PRD exists in docs/prd"; candidate 1's manifest `supersedes: null` |
| V3 | PASS | none | kill "more than 20% of peak allocations … above 90 s, in the four weeks after launch" is bounded; no vague-list hit in the touched cells |
| V4 | PASS | none | summary "Kill (PDC-28 …): dispatchers choose to take over more than 20% of peak allocations, or the peak median is above 90 s" agrees with success-measure, REQ-15, CTR-03, STA-03, nfr Observability and `data_flows[1]` |
| V5 | FAIL | should-fix | the prose cites the outline, a walk-time paper, and bare outline question numbers: summary "Kill (PDC-28, outline Q27)"; job "(PDC-28, PDC-27; outline Q27)"; success-measure "as outline Q27 supersedes Q10's kill"; open-questions "MSG-12's words are PDC-26 (outline Q26)"; states "Transitions the outline settled (Q13 to Q15, Q27)". The decision ids carry each rule, so nothing dangles. ASM-03 "(Q23)" and ASM-04 "(Q24)" are the outline's words carried (rule 8) and are not counted |
| H1 | PASS | none | `data_flows[1].data` "taken over with its cause" = REQ-15 and CTR-03; `exposures[0].basis` "operating the driver partnership" = PDC-25; `untrusted_input` handling = PDC-20 = REQ-08, REQ-17; `success.counted_by` "actor" = "cancelled by the rider before assignment (the rider's action)"; `assumptions[0].kills_shape` true = ASM-01 "kill"; `assumptions[2..3].from_outline` = the ASM-03, ASM-04 rows; `reopens: []` agrees with PDC-10 "replaced by PDC-28"; every item holds |

**Counts:** material FAILs 0 (R13 fails, not material); Critical 0; should-fix 1 (V5); lint `PASS docs/prd/INIT-PEL-002/2.md`. **Handover:** yes.

**Recommendation: handover.** Candidate 2 goes on to the comparison (`/evaluate-prd`) with candidate 1.

1. Candidate 2 is handover yes: no material FAIL, no Critical, a clean lint. R8 and R15 now pass, because its revise carries outline Q12 to Q27 (PDC-12 to PDC-28 `source_stage: outline`; ASM-03 and ASM-04 `from_outline`; PDC-10 replaced by PDC-28, not reopened).
2. Candidate 2 still fails V5 (should fix): its prose cites "outline Q27", "outline Q26" and "Q13 to Q15" in five places. Its author can fix this; it does not hold the handover.
3. Candidate 1 is handover yes (only R13, not material, fails; lint clean), as in round 4.

## manifest

```json
{
  "id": "INIT-PEL-002",
  "stage": "candidate-2",
  "round": 5,
  "history": [
    {"round": 1, "action": "revise", "candidate": 1, "failed": ["R13", "V3", "V5"], "consistency": false},
    {"round": 2, "action": "handover", "candidate": 1, "failed": ["R13"], "consistency": false},
    {"round": 3, "action": "reshape", "candidate": 2, "failed": ["R13", "R15", "V5"], "consistency": false},
    {"round": 4, "action": "revise", "candidate": 2, "failed": ["R8", "R13", "R15", "V5"], "consistency": false}
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0, "3": 0, "4": 0, "5": 0},
  "regressions": [],
  "folds": [],
  "read": [
    "brief",
    "docs/outline/INIT-PEL-002.md",
    "docs/prd/INIT-PEL-002/1.md",
    "docs/prd/INIT-PEL-002/2.md",
    "docs/readiness/INIT-PEL-002/report.md",
    "docs/readiness/INIT-PEL-002/questions.md",
    "docs/readiness/INIT-PEL-002/decisions.md",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-002/2.md", "commit": "d3eef9ae2ae05425ada1df6d4cf1c1c00a3b35c5", "status": "unsigned"},
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-002/1.md", "commit": "d3eef9ae2ae05425ada1df6d4cf1c1c00a3b35c5", "status": "unsigned"},
    {"artifact": "outline", "repo": "drivestream-lab/peela-meta", "path": "docs/outline/INIT-PEL-002.md", "commit": "d3eef9ae2ae05425ada1df6d4cf1c1c00a3b35c5", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "the candidates are the lane's own papers on its branch, not on the integration branch", "effect": "none: they are judged here and dropped at the prd gate"},
    {"source": "prd-candidate", "what": "since the amended outline carries Q27, candidate 1 has the same kill (PDC-28), takeover cause (PDC-27) and MSG-12 (PDC-26) as candidate 2; candidate 2's red_team still declares verdict rival, while its PDC-10 attack is 'Landed' in both", "effect": "the comparison (/evaluate-prd) weighs two candidates that no longer differ in shape, kill or record"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (PDC-03)\"; why-now: \"A national competitor launches in the city in April 2027\"; budget 12 weeks (PDC-01); objective carried word for word"},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16"},
        "R3": {"verdict": "PASS", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen, any other takeover a dispatcher makes (PDC-27) … the kill from the chosen takeovers (PDC-28)\", evidence \"inspection: peak report against the record for one peak, flagged and chosen takeovers counted apart\"; REQ-17 \"told it was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift (MSG-12, PDC-26)\""},
        "R4": {"verdict": "PASS", "quote": "waiting CAP-01 bound \"90 s, then flagged to the desk (PDC-13)\"; waiting CAP-02 bound \"15 s, then back to requested (PDC-14)\"; CAP-04 unauthorized REQ-17"},
        "R5": {"verdict": "PASS", "quote": "rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17)"},
        "R6": {"verdict": "PASS", "quote": "CTR-03 field meaning \"each takeover's cause: flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen (PDC-27)\"; CTR-01…CTR-04 with operation, invariants and errors"},
        "R7": {"verdict": "PASS", "material": false, "quote": "nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration \"N/A — no data moves\""},
        "R7a": {"verdict": "PASS", "quote": "nfr Security \"a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)\""},
        "R7b": {"verdict": "PASS", "quote": "nfr Privacy: timing record \"(requested, allocated, taken over with its cause, cancelled before allocation) … kept 24 months, basis not-personal: it names no rider or driver (PDC-05, PDC-19, PDC-27)\"; history \"kept 12 months, basis operating the driver partnership\""},
        "R8": {"verdict": "PASS", "quote": "ASM-01, ASM-02 open, the PM brings them by the prd gate (PDC-21, PDC-22); ASM-03 \"carried to the impact map, where the tech lead checks it (PDC-23)\" and ASM-04 \"accepted risk (PDC-24)\", both carried word for word from the outline (from_outline)"},
        "R9": {"verdict": "PASS", "quote": "open-questions \"None. Every user-visible outcome spec would otherwise guess is settled: MSG-12's words are PDC-26\"; manifest open_questions: []"},
        "R10": {"verdict": "PASS", "quote": "Won't and Later lists with why; \"Adjacent: none. No live PRD exists in docs/prd\""},
        "R11": {"verdict": "PASS", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\" — what is recorded, no storage, route or field layout"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"requests in flight at launch stay with the dispatcher who holds them\"; off-shift staff (REQ-17); Discovered \"none beyond the outline's scope … now in the outline's Later list (PDC-12)\""},
        "R13": {"verdict": "FAIL", "quote": "seams \"driver's app\", \"ops' allocation records, ops' peak report\", \"allocation\" — \"none: no catalogue service names either\" (not material; the impact map places them)"},
        "R14": {"verdict": "PASS", "quote": "JRN-03 step 2 \"the takeover is recorded as chosen (PDC-27)\"; JRN-04 step 3 \"the takeover is recorded as flagged with its cause (PDC-27)\"; JRN-05 step 1 \"chosen and flagged counted apart\""},
        "R15": {"verdict": "PASS", "quote": "Kill (PDC-28, source_stage outline, q Q27): \"fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch … Only chosen takeovers count\" — the outline's kill (Q27) word for word; success \"cancelled by the rider before assignment (the rider's action)\"; guardrail churn ≤ 8.5% and ≤ 44% unfair (Q10)"},
        "R16": {"verdict": "PASS", "quote": "MSG-12 \"says the takeover or reassign was refused because only dispatchers on shift can take over or reassign a ride, and to ask the dispatcher on shift (PDC-26)\"; MSG-09 \"says why the ride needs a dispatcher … and to take it over\"; MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18"},
        "R17": {"verdict": "PASS", "quote": "STA-03 \"flagged in phase 1 (a driver gone offline, a cancellation before pickup, or no driver within 90 s) or chosen by a dispatcher (PDC-27)\" — the outline's state (Q8, Q27); \"A move into taken-over is recorded with its cause: flagged when the request was flagged to the desk (MSG-09), chosen otherwise (PDC-27)\"; lifecycle carried (PDC-09)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01…SCP-03; Later carried word for word, including \"stopping allocation of a request the rider cancelled while it is still requested\" (PDC-12)"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\"; MSG-12 \"says the takeover or reassign was refused …\" — a requirement and a wording rule, no field name, component or layout"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent: none. No live PRD exists in docs/prd\"; candidate 2's manifest supersedes: null"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "kill \"more than 20% of peak allocations … above 90 s, in the four weeks after launch\" — bounded; REQ-15 \"any other takeover a dispatcher makes\" defines chosen; no vague-list hit in the cells the revise touched"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "CTR-03 \"each takeover's cause: flagged … or chosen (PDC-27)\" agrees with REQ-15, STA-03, nfr Observability \"each takeover's cause, flagged or chosen\", nfr Privacy and data_flows[1]; summary \"Kill (PDC-28)\" agrees with success-measure"},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "open-questions \"MSG-12's words are PDC-26\" — no citation of another candidate or of readiness in the prose; PDC-26, PDC-27, PDC-28 and MSG-12 defined; ASM-03 \"(Q23)\" and ASM-04 \"(Q24)\" are the outline's assumptions carried word for word (rule 8)"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "data_flows[1].data \"taken over with its cause\" = REQ-15 and CTR-03; exposures[0].basis \"operating the driver partnership\" = PDC-25; untrusted_input handling = PDC-20 = REQ-08, REQ-17; success.counted_by \"actor\" = \"cancelled by the rider before assignment (the rider's action)\"; assumptions[0].kills_shape true = ASM-01 \"kill\"; every item holds"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\"; never the driver's history numbers or declines", "holds": true, "prose_id": "REQ-10", "quote": "REQ-10 \"While an allocation is live they see it (ride, driver) and the rule's reason in plain terms (MSG-06); never the driver's history numbers or declines (PDC-25)\""}
      ],
      "data_checks": [
        {"data": "per-driver allocation history: rides allocated, idle time between rides, rides declined", "to": "ops' allocation records", "holds": true, "prose_id": "REQ-16", "quote": "REQ-16 \"it is kept 12 months, basis operating the driver partnership (PDC-19); anyone else, dispatchers on shift included, is refused (MSG-10)\""},
        {"data": "per-request timing record: requested, allocated, taken over with its cause (flagged: driver offline, cancelled before pickup, or no driver within 90 s; or chosen by a dispatcher), cancelled before allocation, with times", "to": "ops' peak report", "holds": true, "prose_id": "REQ-15", "quote": "REQ-15 \"The per-request timing record holds when each happened (CTR-03), and each takeover's cause … kept 24 months, basis not-personal (PDC-19)\""}
      ],
      "input_checks": [
        {"input": "a driver's decline of an allocated ride", "holds": true, "prose_id": "REQ-08", "quote": "REQ-08 \"a decline is accepted only from the driver who holds the allocation, for the state they saw (PDC-20)\""},
        {"input": "a dispatcher's takeover or reassign", "holds": true, "prose_id": "REQ-17", "quote": "REQ-17 \"A takeover or reassign comes from anyone who is not a dispatcher on shift … The action is refused and changes nothing (PDC-20)\""}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "REQ-03", "quote": "REQ-03 \"A request is in requested (STA-01) and no driver holds it yet\""},
        {"id": "STA-02", "holds": true, "prose_id": "REQ-01", "quote": "REQ-01 \"The request moves to allocated (STA-02) with one driver\""},
        {"id": "STA-03", "holds": true, "prose_id": "REQ-11", "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\"; JRN-03 step 2 \"recorded as chosen\", JRN-04 step 3 \"recorded as flagged with its cause\""}
      ],
      "pending_decisions": []
    },
    {
      "n": 2,
      "handover": "yes",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "job: \"A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (PDC-03)\"; why-now: \"A national competitor launches in the city in April 2027\"; budget \"12 weeks (2027-W01 to 2027-W12)\" (PDC-01); objective \"(outline, word for word)\" matches"},
        "R2": {"verdict": "PASS", "quote": "CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16"},
        "R3": {"verdict": "PASS", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen … ops' peak report counts the success measure from it, and the kill from the chosen takeovers (PDC-28)\", evidence \"inspection: peak report against the record for one peak, flagged and chosen takeovers counted apart\""},
        "R4": {"verdict": "PASS", "quote": "waiting CAP-01 bound \"90 s, then flagged to the desk (PDC-13)\"; waiting CAP-02 bound \"15 s, then back to requested (PDC-14)\"; CAP-04 unauthorized REQ-17"},
        "R5": {"verdict": "PASS", "quote": "rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17)"},
        "R6": {"verdict": "PASS", "quote": "CTR-03 field meaning \"each takeover's cause: flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen (PDC-27)\"; CTR-01…CTR-04 with operation, invariants and errors"},
        "R7": {"verdict": "PASS", "material": false, "quote": "nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration \"N/A — no data moves\""},
        "R7a": {"verdict": "PASS", "quote": "nfr Security \"a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)\""},
        "R7b": {"verdict": "PASS", "quote": "nfr Privacy: timing record \"(requested, allocated, taken over with its cause, cancelled before allocation) … kept 24 months, basis not-personal: it names no rider or driver (PDC-19, PDC-27)\"; history \"kept 12 months, basis operating the driver partnership\""},
        "R8": {"verdict": "PASS", "quote": "ASM-01 \"open … the PM brings the council's answer (chair Ramesh Pawar) from its January 2027 meeting, by the prd gate (PDC-21)\" and ASM-02 open (PDC-22), both in the decision packet; ASM-03 \"drivers' availability and last known location are known to the system when a request arrives; carried to the impact map, where the tech lead checks it (Q23)\" and ASM-04 \"drivers decline automatic allocations no more often than the 11% of dispatchers' calls they refuse today; accepted risk, shown false if … (Q24)\", each with from_outline word for word; carried (PDC-23) and accepted risk with shown_false_by (PDC-24)"},
        "R9": {"verdict": "PASS", "quote": "open-questions \"None. Every user-visible outcome spec would otherwise guess is settled: MSG-12's words are PDC-26\"; manifest open_questions: []"},
        "R10": {"verdict": "PASS", "quote": "Won't and Later lists with why; \"Adjacent: none. No live PRD exists in docs/prd\"; Discovered \"decided later by the PM (PDC-12)\""},
        "R11": {"verdict": "PASS", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\" — what is recorded, no storage, route or field layout"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"requests in flight at launch stay with the dispatcher who holds them\"; off-shift staff (REQ-17); rider's cancel while requested decided later (PDC-12)"},
        "R13": {"verdict": "FAIL", "quote": "seams \"driver's app\", \"ops' allocation records, ops' peak report\", \"allocation\" — \"none: no catalogue service names either\" (not material; the impact map places them)"},
        "R14": {"verdict": "PASS", "quote": "JRN-03 step 2 \"the takeover is recorded as chosen\"; JRN-04 step 3 \"the takeover is recorded as flagged with its cause\"; JRN-05 step 1 \"chosen and flagged counted apart\""},
        "R15": {"verdict": "PASS", "quote": "Kill (PDC-28, source_stage outline, q Q27; PDC-10 replaced_by PDC-28): \"fails if dispatchers choose to take over more than 20% of peak allocations, or the peak median time to assignment is above 90 s, in the four weeks after launch … Only chosen takeovers count\" — the outline's kill (Q27) word for word; success \"cancelled by the rider before assignment (the rider's action)\"; guardrail churn ≤ 8.5% and ≤ 44% unfair (Q10)"},
        "R16": {"verdict": "PASS", "quote": "MSG-09 \"says why the ride needs a dispatcher (driver offline, cancelled before pickup, or no driver within 90 s) and to take it over\"; MSG-12 settled (PDC-26); MSG-01…MSG-11 settled by PDC-16, PDC-17, PDC-18"},
        "R17": {"verdict": "PASS", "quote": "STA-03 \"a dispatcher holds the request and assigns it by hand: flagged in phase 1 (a driver gone offline, a cancellation before pickup, or no driver within 90 s) or chosen by a dispatcher (PDC-27)\" — the outline's state (Q8, Q27); mover \"a dispatcher on shift … only for the state they saw (PDC-20)\" agrees with REQ-11, REQ-13, REQ-17; lifecycle carried (PDC-09)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01…SCP-03; Later carried word for word, including \"stopping allocation of a request the rider cancelled while it is still requested\" (PDC-12)"},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\" — a requirement, no field name or component"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent: none. No live PRD exists in docs/prd\"; candidate 1's manifest supersedes: null"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "kill \"more than 20% of peak allocations … above 90 s, in the four weeks after launch\" — bounded; no vague-list hit in the touched cells"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "summary \"Kill (PDC-28 …): dispatchers choose to take over more than 20% of peak allocations, or the peak median is above 90 s\" agrees with success-measure, REQ-15, CTR-03, STA-03, nfr Observability and data_flows[1]"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "prose cites the outline and bare outline question numbers: summary \"Kill (PDC-28, outline Q27)\"; job \"(PDC-28, PDC-27; outline Q27)\"; success-measure \"as outline Q27 supersedes Q10's kill\"; open-questions \"MSG-12's words are PDC-26 (outline Q26)\"; states \"Transitions the outline settled (Q13 to Q15, Q27)\" — nothing dangles (the PDC ids carry each rule); ASM-03 \"(Q23)\" and ASM-04 \"(Q24)\" are the outline's carried words and are not counted"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "data_flows[1].data \"taken over with its cause\" = REQ-15 and CTR-03; exposures[0].basis \"operating the driver partnership\" = PDC-25; untrusted_input handling = PDC-20 = REQ-08, REQ-17; success.counted_by \"actor\" = \"cancelled by the rider before assignment (the rider's action)\"; assumptions[0].kills_shape true = ASM-01 \"kill\"; assumptions[2..3].from_outline = ASM-03, ASM-04 rows; reopens [] agrees with PDC-10 \"replaced by PDC-28\"; every item holds"}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "each allocation (ride, driver) and the base rule's reason in plain terms, e.g. \"longest-waiting nearby driver\"; never the driver's history numbers or declines", "holds": true, "prose_id": "REQ-10", "quote": "REQ-10 \"While an allocation is live they see it (ride, driver) and the rule's reason in plain terms (MSG-06); never the driver's history numbers or declines (PDC-25)\""}
      ],
      "data_checks": [
        {"data": "per-driver allocation history: rides allocated, idle time between rides, rides declined", "to": "ops' allocation records", "holds": true, "prose_id": "REQ-16", "quote": "REQ-16 \"it is kept 12 months, basis operating the driver partnership (PDC-19); anyone else, dispatchers on shift included, is refused (MSG-10)\""},
        {"data": "per-request timing record: requested, allocated, taken over with its cause (flagged: driver offline, cancelled before pickup, no driver within 90 s; or chosen by a dispatcher), cancelled before allocation", "to": "ops' peak report", "holds": true, "prose_id": "REQ-15", "quote": "REQ-15 \"The per-request timing record holds when each happened (CTR-03), and each takeover's cause … kept 24 months, basis not-personal (PDC-19)\""}
      ],
      "input_checks": [
        {"input": "a driver's decline of an allocated ride", "holds": true, "prose_id": "REQ-08", "quote": "REQ-08 \"a decline is accepted only from the driver who holds the allocation, for the state they saw (PDC-20)\""},
        {"input": "a dispatcher's takeover or reassign", "holds": true, "prose_id": "REQ-17", "quote": "REQ-17 \"A takeover or reassign comes from anyone who is not a dispatcher on shift … The action is refused and changes nothing (PDC-20)\""}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "REQ-03", "quote": "REQ-03 \"A request is in requested (STA-01) and no driver holds it yet\""},
        {"id": "STA-02", "holds": true, "prose_id": "REQ-01", "quote": "REQ-01 \"The request moves to allocated (STA-02) with one driver\""},
        {"id": "STA-03", "holds": true, "prose_id": "REQ-11", "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\"; JRN-03 step 2 \"the takeover is recorded as chosen\"; JRN-04 step 3 \"the takeover is recorded as flagged with its cause\"; REQ-17 only a dispatcher on shift moves it"}
      ],
      "pending_decisions": []
    }
  ],
  "recommend": {
    "action": "handover",
    "n": 2,
    "reasons": [
      {"id": "1", "text": "candidate 2 is handover yes: no material FAIL, no Critical, lint clean; R8 and R15 now pass, as its revise carries outline Q12 to Q27 (PDC-12 to PDC-28 from the outline, ASM-03 and ASM-04 from_outline, PDC-10 replaced by PDC-28)", "candidate": 2},
      {"id": "2", "text": "candidate 2 still fails V5 (should fix): its prose cites \"outline Q27\", \"outline Q26\" and \"Q13 to Q15\" in five places; it does not hold handover", "rows": ["V5"]},
      {"id": "3", "text": "candidate 1 is handover yes (only R13, not material, fails; lint clean)", "candidate": 1}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "pass"}
}
```
