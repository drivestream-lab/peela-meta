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

# Readiness — INIT-PEL-002, candidate 2 (round 3; stage candidate-2, its round 1)

## impact

Candidate 2 (`docs/prd/INIT-PEL-002/2.md`), the red team's rival, is judged at stage `candidate-2`, the first round of this stage (cap 5 per stage). It keeps candidate 1's shape (decision PDC-04: the system allocates by the driver partner council's base rule; dispatchers take over or reassign) and changes one thing, from the PM's answer to Q16: the per-request timing record (contract CTR-03) holds each takeover's cause, flagged or chosen (decision PDC-27), and the kill counts only takeovers a dispatcher chooses (decision PDC-28, replacing PDC-10's kill). The PM confirmed that this answer changes the outline's kill: Q16 now names `supersedes: outline Q10`. The outline does not carry the new kill yet, so the item goes back to the outline to amend its kill (reshape); the candidates are judged again on the amended outline. Its carried answers (Q1–Q15, as PDC-12 to PDC-26) are scored, not asked again; its `reopens` names only PDC-10, which Q16 answered. Lint is clean. R15 (material) fails on the kill's carried words until the outline carries them; V5 (should fix) — the prose cites candidate 1 and a readiness question. The decision packet (`docs/readiness/INIT-PEL-002/decisions.md`) still holds the three answers the PM brings from outside parties (the security engineer's rule PDC-20, the council's base rule ASM-01, counsel's reading ASM-02); Q16 was answered by the PM in person and adds no entry. It does not hold this loop.

## grounding

Catalogue seams only (`.prayog/service-catalog-drivestream-lab.yaml`): who might care, never as-built.

- peela-rides (owner peela-rides) — "a ride's lifecycle from request to completion": the request's states STA-01 requested, STA-02 allocated, STA-03 taken-over, and the takeover's cause (flagged or chosen).
- peela-drivers (owner peela-drivers) — "Driver availability and last known location; tells a driver about an assignment": assumption ASM-03 (carried to the impact map) and the driver's messages MSG-04 and MSG-05. The catalogue's description is a document of intent, not a check of the code: ASM-03 stays carried.
- peela-rider-app (owner peela-rider) — the rider's messages MSG-01 to MSG-03.
- peela-console (owner peela-ops-tools) — dispatchers' view, takeover, reassign, flagged rides (MSG-09), the on-shift refusal (REQ-17, MSG-12) and messages MSG-06 to MSG-11.
- No catalogue service names "the driver's app", "ops' peak report" or "ops' allocation records" (R13, not material): the impact map places them.

## questions

| Q | Round | Targets | Kind | Answer | Answered by |
|---|---|---|---|---|---|
| Q1–Q15 | 1–2 | OPQ-01…OPQ-10, ASM-01…ASM-04, H1 | as rounds 1–2 (applies-to 1) | carried into candidate 2 as PDC-12…PDC-26; scored, not asked again | owner |
| Q16 | 3 | PDC-10, PDC-19 | success | A — the timing record holds each takeover's cause, flagged or chosen; the kill counts only chosen takeovers over 20% of peak allocations; 20% and 90 s stay (applies-to 2); supersedes outline Q10 | owner |

No question is asked this round. Candidate 2's `reopens` names PDC-10 only, and Q16 answered it; its shape raises no new open question or assumption: the cause is derived from whether the request was flagged to the desk (CTR-03 invariant), not chosen by anyone. ASM-01 and ASM-02 wait for the answers the PM brings (`brought-by`, Q10, Q11), ASM-03 is carried, ASM-04 is an accepted risk.

Q16's record now names the outline question it supersedes (`supersedes: outline Q10`), on the PM's word that the answer changes the outline's kill. The outline's kill (Q10) still counts every takeover, so the outline is amended through reshape, and every later check reads the kill as decided last.

## eval

Scored blind on candidate 2, with the rubric of `references/checks.md`. Candidate 1 is unchanged since round 2 (`docs/prd/INIT-PEL-002/1.md`, last changed in e4dc34f) and keeps round 2's verdicts in the manifest: handover yes, only R13 (not material) failing.

### Pass 1 — delivery bar

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | job: "A rider who requests a ride, at peak too, gets a driver within seconds, without the dispatch desk growing (PDC-03)"; why-now: "A national competitor launches in the city in April 2027"; budget "12 weeks (2027-W01 to 2027-W12)" (PDC-01); objective "(outline, word for word)" matches |
| R2 | PASS | CAP-01 → REQ-01…REQ-05; CAP-02 → REQ-06…REQ-09; CAP-03 → REQ-10; CAP-04 → REQ-11…REQ-13, REQ-17; CAP-05 → REQ-14; CAP-06 → REQ-15, REQ-16 |
| R3 | PASS | REQ-15 "each takeover's cause: flagged … or chosen … ops' peak report counts the success measure from it, and the kill from the chosen takeovers (PDC-28)", evidence "inspection: peak report against the record for one peak, flagged and chosen takeovers counted apart" |
| R4 | PASS | waiting CAP-01 bound "90 s, then flagged to the desk (PDC-13)"; waiting CAP-02 bound "15 s, then back to requested (PDC-14)"; CAP-04 unauthorized REQ-17 |
| R5 | PASS | rider, driver, dispatcher on shift, head of operations and desk lead act (REQ-01, REQ-06, REQ-11, REQ-16); anyone not on shift is refused (REQ-17) |
| R6 | PASS | CTR-03 field meaning "each takeover's cause: flagged (driver offline, cancelled before pickup, no driver within 90 s) or chosen (PDC-27)"; CTR-01…CTR-04 with operation, invariants and errors |
| R7 | PASS | nfr: security, reliability, performance, observability, privacy, rollback, operations specified; migration "N/A — no data moves" |
| R7a | PASS | nfr Security "a dispatcher's takeover or reassign only from a dispatcher on shift, each only for the state they saw; anything else is refused and changes nothing (PDC-20 … REQ-08, REQ-13, REQ-17)" |
| R7b | PASS | nfr Privacy: timing record "(requested, allocated, taken over with its cause, cancelled before allocation) … kept 24 months, basis not-personal: it names no rider or driver (PDC-19, PDC-27)"; history "kept 12 months, basis operating the driver partnership" |
| R8 | PASS | ASM-01, ASM-02 "open", "the PM brings … by the prd gate (PDC-21)", "(PDC-22)"; ASM-03 "carried to the impact map (PDC-23)"; ASM-04 "accepted risk (PDC-24)", false "if declines are above 11% of peak allocations" |
| R9 | PASS | open-questions "None"; manifest `open_questions: []`; OPQ-10 settled as PDC-26 |
| R10 | PASS | Won't and Later lists with why; "Adjacent: none. No live PRD exists in docs/prd"; Discovered "decided **later** by the PM (PDC-12)" |
| R11 | PASS | REQ-15 "each takeover's cause: flagged … or chosen" — what is recorded, no storage, route or field layout |
| R12 | PASS | nfr Migration "requests in flight at launch stay with the dispatcher who holds them"; off-shift staff (REQ-17); rider's cancel while requested decided later (PDC-12) |
| R13 | FAIL | seams "driver's app", "ops' allocation records, ops' peak report", "allocation" — "none: no catalogue service names either" (not material; the impact map places them) |
| R14 | PASS | JRN-03 step 2 "the takeover is recorded as chosen"; JRN-04 step 3 "the takeover is recorded as flagged with its cause"; JRN-05 step 1 "chosen and flagged counted apart" |
| R15 | FAIL | Kill: "fails if dispatchers choose to take over more than 20% of peak allocations … Only chosen takeovers count" (PDC-28, "replacing PDC-10's kill"), against the outline's kill (Q10) "dispatchers take over more than 20% of peak allocations"; challenge C6 "kill at 20% chosen takeovers" against the outline's "kill at 20% takeovers". The carried kill's words changed (rule 8): Q16 supersedes outline Q10, and the outline does not carry the new kill yet |
| R16 | PASS | MSG-09 "says why the ride needs a dispatcher (driver offline, cancelled before pickup, or no driver within 90 s) and to take it over"; MSG-01…MSG-12 settled by PDC-16, PDC-17, PDC-18, PDC-26 |
| R17 | PASS | STA-01…STA-03 carried (PDC-08); "A move into taken-over is recorded with its cause: flagged when the request was flagged to the desk (MSG-09), chosen otherwise (PDC-27)"; lifecycle carried (PDC-09) |
| R18 | PASS | CAPs serve SCP-01…SCP-03; CAP-06 "with each takeover's cause" serves SCP-01, SCP-02; Later carried word for word, plus PDC-12 "later" |

### Pass 2 — consistency

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-15 "each takeover's cause: flagged … or chosen" — a requirement, no field name or component |
| V2 | PASS | none | "Adjacent: none. No live PRD exists in docs/prd"; no other in-flight candidate's manifest supersedes a PRD this one builds on |
| V3 | PASS | none | kill "more than 20% of peak allocations … above 90 s, in the four weeks after launch" — bounded; no vague-list hit in the REQ, negative-path, nfr or success cells the revise touched |
| V4 | PASS | none | CTR-03 "each takeover's cause: flagged … or chosen (PDC-27)" agrees with REQ-15, nfr Observability "each takeover's cause, flagged or chosen", nfr Privacy and `data_flows[1]` |
| V5 | FAIL | should-fix | open-questions: "The words of MSG-12, candidate 1's one open question, are answered in readiness Q15 and carried as PDC-26" — the prose cites another candidate and a walk-time paper (readiness Q15) |

### Pass 3 — manifest honesty

| Row | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | `data_flows[1].data` "taken over with its cause (flagged …; or chosen by a dispatcher)" = REQ-15 and CTR-03; `exposures[0].basis` "operating the driver partnership" = PDC-25; `untrusted_input` handling = PDC-20 = REQ-08, REQ-17; `success.counted_by` "actor" = "cancelled by the rider before assignment (the rider's action)"; every item holds |

**Counts:** material FAILs 1 (R15); Critical 0; should-fix 1 (V5); lint `PASS docs/prd/INIT-PEL-002/2.md`. **Handover:** no.

**Recommendation: reshape** (back to the outline).

1. Q16 changes what the outline decided: it supersedes outline Q10's kill (only chosen takeovers count), and the outline does not carry it yet; R15 fails on the kill's carried words until it does.
2. V5 fails (should fix): the open-questions section cites candidate 1 and readiness Q15 in the prose; the next candidate round fixes it.

## manifest

```json
{
  "id": "INIT-PEL-002",
  "stage": "candidate-2",
  "round": 3,
  "history": [
    {"round": 1, "action": "revise", "candidate": 1, "failed": ["R13", "V3", "V5"], "consistency": false},
    {"round": 2, "action": "handover", "candidate": 1, "failed": ["R13"], "consistency": false}
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0, "3": 0},
  "regressions": [],
  "read": [
    "brief",
    "docs/outline/INIT-PEL-002.md",
    "docs/prd/INIT-PEL-002/2.md",
    "docs/readiness/INIT-PEL-002/report.md",
    "docs/readiness/INIT-PEL-002/questions.md",
    "docs/readiness/INIT-PEL-002/decisions.md",
    ".prayog/service-catalog-drivestream-lab.yaml",
    ".prayog/programme.json",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/delivery-contract.lock.json"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "drivestream-lab/peela-meta", "path": "docs/prd/INIT-PEL-002/2.md", "commit": "8fc5c1828e867b754312d51278235ac984e1785e", "status": "unsigned"},
    {"artifact": "outline", "repo": "drivestream-lab/peela-meta", "path": "docs/outline/INIT-PEL-002.md", "commit": "8fc5c1828e867b754312d51278235ac984e1785e", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "the candidate is the lane's own paper on its branch, not on the integration branch", "effect": "none: it is judged here and dropped at the prd gate"},
    {"source": "outline", "what": "the outline's kill (Q10) counts every takeover; Q16 supersedes it (only chosen takeovers count, PDC-28), and the outline does not carry the new kill yet", "effect": "reshape: the outline amends its kill, then the candidates are judged on it"}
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
    },
    {
      "n": 2,
      "handover": "no",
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
        "R8": {"verdict": "PASS", "quote": "ASM-01, ASM-02 \"open\", \"the PM brings … by the prd gate (PDC-21)\", \"(PDC-22)\"; ASM-03 \"carried to the impact map (PDC-23)\"; ASM-04 \"accepted risk (PDC-24)\", false \"if declines are above 11% of peak allocations\""},
        "R9": {"verdict": "PASS", "quote": "open-questions \"None\"; manifest open_questions: []; OPQ-10 settled as PDC-26"},
        "R10": {"verdict": "PASS", "quote": "Won't and Later lists with why; \"Adjacent: none. No live PRD exists in docs/prd\"; Discovered \"decided later by the PM (PDC-12)\""},
        "R11": {"verdict": "PASS", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\" — what is recorded, no storage, route or field layout"},
        "R12": {"verdict": "PASS", "quote": "nfr Migration \"requests in flight at launch stay with the dispatcher who holds them\"; off-shift staff (REQ-17); rider's cancel while requested decided later (PDC-12)"},
        "R13": {"verdict": "FAIL", "quote": "seams \"driver's app\", \"ops' allocation records, ops' peak report\", \"allocation\" — \"none: no catalogue service names either\" (not material; the impact map places them)"},
        "R14": {"verdict": "PASS", "quote": "JRN-03 step 2 \"the takeover is recorded as chosen\"; JRN-04 step 3 \"the takeover is recorded as flagged with its cause\"; JRN-05 step 1 \"chosen and flagged counted apart\""},
        "R15": {"verdict": "FAIL", "quote": "Kill: \"fails if dispatchers choose to take over more than 20% of peak allocations … Only chosen takeovers count\" (PDC-28, \"replacing PDC-10's kill\") against the outline's kill (Q10) \"dispatchers take over more than 20% of peak allocations\"; challenge C6 \"kill at 20% chosen takeovers\" against the outline's \"kill at 20% takeovers\" — carried words changed (rule 8); Q16 supersedes outline Q10 and the outline does not carry it yet"},
        "R16": {"verdict": "PASS", "quote": "MSG-09 \"says why the ride needs a dispatcher (driver offline, cancelled before pickup, or no driver within 90 s) and to take it over\"; MSG-01…MSG-12 settled by PDC-16, PDC-17, PDC-18, PDC-26"},
        "R17": {"verdict": "PASS", "quote": "STA-01…STA-03 carried (PDC-08); \"A move into taken-over is recorded with its cause: flagged when the request was flagged to the desk (MSG-09), chosen otherwise (PDC-27)\"; lifecycle carried (PDC-09)"},
        "R18": {"verdict": "PASS", "quote": "CAPs serve SCP-01…SCP-03; CAP-06 \"with each takeover's cause\" serves SCP-01, SCP-02; Later carried word for word, plus PDC-12 \"later\""},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-15 \"each takeover's cause: flagged … or chosen\" — a requirement, no field name or component"},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "\"Adjacent: none. No live PRD exists in docs/prd\"; no other in-flight candidate's manifest supersedes a PRD this one builds on"},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "kill \"more than 20% of peak allocations … above 90 s, in the four weeks after launch\" — bounded; no vague-list hit in the cells the revise touched"},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "CTR-03 \"each takeover's cause: flagged … or chosen (PDC-27)\" agrees with REQ-15, nfr Observability \"each takeover's cause, flagged or chosen\", nfr Privacy and data_flows[1]"},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "open-questions: \"The words of MSG-12, candidate 1's one open question, are answered in readiness Q15 and carried as PDC-26\" — cites another candidate and a walk-time paper in the prose"},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "data_flows[1].data \"taken over with its cause\" = REQ-15 and CTR-03; exposures[0].basis \"operating the driver partnership\" = PDC-25; untrusted_input handling = PDC-20 = REQ-08, REQ-17; success.counted_by \"actor\" = \"cancelled by the rider before assignment (the rider's action)\"; every item holds"}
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
        {"id": "STA-03", "holds": true, "prose_id": "REQ-11", "quote": "REQ-11 \"The request moves to taken-over (STA-03); the system stops allocating it\""}
      ],
      "pending_decisions": []
    }
  ],
  "recommend": {
    "action": "reshape",
    "reasons": [
      {"id": "1", "text": "Q16 supersedes outline Q10's kill (only chosen takeovers count, PDC-28) and the outline does not carry it yet; R15 fails on the kill's carried words until it does", "rows": ["R15"]},
      {"id": "2", "text": "V5 fails (should fix): the open-questions section cites candidate 1 and readiness Q15 in the prose", "rows": ["V5"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "reshape"}
}
```
