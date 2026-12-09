---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.7
profile: github
kind: initiative
repo: tarento-sdd-poc/tarento-sdd-poc-meta
role: product-manager
lane: pm
model: claude-sonnet-5-5
---

# Readiness report — project-portfolio

## impact

One candidate (1). No other PRD is live in `docs/prd/`, and no other initiative's candidate was read, so there is no adjacent line to change or contradict.

## grounding

Catalogue seams only. `config/service-catalog-tarento-sdd-poc.yaml` lists only the meta repo as live. The portfolio app repo is not in it (OPQ-03), so no CAP maps to a catalogue service yet (R13). The company directory and the PMO or finance records are external systems (CTR-01, CTR-02). No as-built code was read.

## questions

| Q | Title | Answer | Folds into |
|---|---|---|---|
| Q1 | Who maintains records, and do maintainers see client names? | A — maintainers drawn only from the cleared tier | candidate 1 — folded (PDC-12) |
| Q2 | Keep a reference list of client projects to count coverage? | B — keep it without the client name | candidate 1 — folded (PDC-07) |
| Q3 | When is the main claim tested? | B — accept untested; confirm at release | candidate 1 — folded (PDC-13) |
| Q4 | Should the usage log keep what people type into search? | A — no search text in the log | candidate 1 — folded (PDC-14, REQ-15) |
| Q5 | What may the reference list carry to name a project? | A — project key, status, as-of date only; no project name | candidate 1 — not yet folded (REQ-17, CTR-02, PDC-07, nfr Data flows, data_flows) |

## eval

Round 3. Round 2's R5, V4 (usage log) and H1 (usage log, `lands_in`) are resolved: REQ-17 now covers loading the reference list, and Q4 is folded as PDC-14.

### Candidate 1

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | why-now: "knowledge of closed projects decays as their teams leave"; no decision named as the reason |
| R2 | PASS | CAP-05 → REQ-14, REQ-15, REQ-17; every REQ cites a CAP |
| R3 | PASS | REQ-16: "at 10 s it becomes a failure message with a retry" |
| R4 | PASS | REQ-17 covers invalid rows, unauthorized loader and reload; REQ-04, REQ-10, REQ-16 carry a 10 s waiting bound |
| R5 | PASS | REQ-17: "anyone else tries to … direct attempts are refused" |
| R6 | PASS | CTR-01 provider "Company directory (IT)"; CTR-02 provider "PMO or finance project records (external system)" |
| R7 | PASS | nfr: all eight areas specified; "Migration / compatibility: N/A — there is no prior system" |
| R7a | PASS | nfr Untrusted input: "reference-list rows are validated, including that a project name carries no client name (CTR-02, REQ-17)" |
| R7b | PASS | nfr Data flows table declares four flows with who, kept, basis |
| R8 | PASS | ASM-01 "overridden — the PM accepts the risk (PDC-13)"; ASM-04 confirm by "Delivery leadership, prd gate" |
| R9 | PASS | OPQ-02 owner PM, blocking no, required-by spec, default 400 days |
| R10 | PASS | non-goals: "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01 "Matching complete records are listed with industry, domain, stack…" |
| R12 | PASS | REQ-02 inference through search; REQ-06 shared direct link |
| R13 | FAIL (not material) | seams: "App repo not yet in the service catalog (OPQ-03)" |
| R14 | PASS | CAP-01 JRN-01, JRN-02 … all five JRN ids defined |
| R15 | PASS | "Weeks in which a pre-sales user opens at least one full (named) record" |

| Row | Verdict | Evidence |
|---|---|---|
| V1 | PASS | REQ text states conditions and observable results |
| V2 | N/A | "Adjacent live PRDs: none" |
| V3 | PASS | REQ-14 "or 'coverage unknown' when no list is loaded" is bounded by its condition |
| V4 | FAIL (critical) | PDC-07 "adds no exposure beyond the cleared tier" and CTR-02 "never the client name" vs REQ-17 "a project name containing a client name of any record": the list counts projects with no record yet, so for them nothing is checked and a client name reaches the product owner and administrators, against PDC-12 |
| V5 | FAIL (should-fix) | shapes table "chosen (Q2)" cites a bare walk-time question id; no rule depends on it |
| V6 | N/A | no red-team rival exists |

| Row | Verdict | Evidence |
|---|---|---|
| H1 | FAIL (critical) | data_flows[3] "no client name" vs REQ-17: the rule is checked only against names of existing records |

- **Item checks:** adjacent — none declared. Exposure 1 (client name and full summary) fails: a reference-list project name can carry a client name to the product owner and administrators. Exposure 2 holds. Data flows 1–3 hold; data flow 4 (reference list) fails. Input checks hold except reference-list rows, which are "validated" only against names already in records.
- **Resolved by Q5 (A), still to fold:** drop the project name from the list (key, status, as-of date only), reject rows by key, update REQ-17, CTR-02, PDC-07, nfr Untrusted input and Data flows, `data_flows` and `untrusted_input`.
- **Also for the revise (no PM decision needed):** replace "chosen (Q2)" in the shapes table (V5); CTR-02's "report history" of earlier as-of dates has no REQ that shows it.
- **Material FAILs:** 0. **Critical:** 2 (V4, H1). Not material: R13. Should-fix: V5. Lint: clean.
- **Handover: no.**

### Recommendation

Revise candidate 1, with these reasons:

1. Candidate 1 has 0 material FAILs but 2 Critical (V4, H1), so handover is no.
2. Q5 is answered (A: the reference list carries no project name) and applies to candidate 1, but is not yet a decision in it (REQ-17, CTR-02, PDC-07, nfr Data flows).

A red team is not run: handover is no, and the PM's answer folds into candidate 1 first.

## manifest

```json
{
  "id": "project-portfolio",
  "round": 3,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": [
        "R4",
        "R6",
        "R8",
        "R13",
        "V4",
        "V5",
        "H1"
      ]
    },
    {
      "round": 2,
      "action": "revise",
      "failed": [
        "R5",
        "R13",
        "V4",
        "H1"
      ]
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/project-portfolio/1.md",
    "docs/readiness/project-portfolio/questions.md",
    "docs/readiness/project-portfolio/report.md",
    "config/service-catalog-tarento-sdd-poc.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "why-now: \"knowledge of closed projects decays as their teams leave\"; no decision named as the reason"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-05 → REQ-14, REQ-15, REQ-17; every REQ cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-16: \"at 10 s it becomes a failure message with a retry\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-17 covers invalid rows, unauthorized loader and reload; REQ-16, REQ-04, REQ-10 cover waiting with a 10 s bound"
        },
        "R5": {
          "verdict": "PASS",
          "quote": "REQ-17 \"Delivery leadership or an app administrator loads or replaces the reference list; anyone else tries to … direct attempts are refused\""
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 provider \"Company directory (IT)\"; CTR-02 provider \"PMO or finance project records (external system)\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: all eight areas specified; \"Migration / compatibility: N/A — there is no prior system\"",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Untrusted input: \"reference-list rows are validated, including that a project name carries no client name (CTR-02, REQ-17)\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Data flows table declares four flows with who, kept, basis"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-01 status \"overridden — the PM accepts the risk (PDC-13)\"; ASM-04 confirm by \"Delivery leadership, prd gate\""
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-02 owner PM, blocking no, required-by spec, default 400 days"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"Adjacent live PRDs: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01 \"Matching complete records are listed with industry, domain, stack\""
        },
        "R12": {
          "verdict": "PASS",
          "quote": "REQ-02 inference through search; REQ-06 shared direct link"
        },
        "R13": {
          "verdict": "FAIL",
          "quote": "seams: \"App repo not yet in the service catalog (OPQ-03)\""
        },
        "R14": {
          "verdict": "PASS",
          "quote": "CAP-01 JRN-01, JRN-02 … all five JRN ids defined"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "\"Weeks in which a pre-sales user opens at least one full (named) record\""
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ text states conditions and observable results"
        },
        "V2": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "\"Adjacent live PRDs: none\"; docs/prd holds only this initiative"
        },
        "V3": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-14 \"or 'coverage unknown' when no list is loaded\" is bounded by its condition; no unbounded vague word"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "PDC-07 \"leaving the client name out adds no exposure beyond the cleared tier\" and CTR-02 \"the project name is the anonymised label, never the client name\" vs REQ-17 \"a project name containing a client name of any record\" — the list counts projects with no record yet, so for them nothing is checked and a client name reaches the product owner and administrators (PDC-12 \"no one outside the cleared tier sees a client name\")"
        },
        "V5": {
          "verdict": "FAIL",
          "severity": "should-fix",
          "quote": "shapes table: \"chosen (Q2)\" cites a bare walk-time question id; no rule depends on it"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival exists"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "data_flows[3] \"reference list of client projects (key, name, status, as-of date; no client name)\" vs REQ-17 / CTR-02: the no-client-name rule is checked only against names of existing records, so it does not hold for projects without a record"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "client name and full project summary",
          "holds": false,
          "prose_id": "REQ-17",
          "quote": "PDC-12 \"no one outside the cleared tier sees a client name\" vs a reference-list project name read by the product owner and administrators"
        },
        {
          "what": "industry, domain, tech stack, period, status and anonymised summary",
          "holds": true,
          "prose_id": "REQ-01",
          "quote": "Matching complete records are listed with industry, domain, stack, period, status and anonymised summary"
        }
      ],
      "data_checks": [
        {
          "data": "project records including client name and full summary",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-04",
          "quote": "Records in the server store"
        },
        {
          "data": "employee identity, roles and project membership",
          "to": "server-store",
          "holds": true,
          "prose_id": "REQ-11",
          "quote": "Their tier changes within 24 h"
        },
        {
          "data": "usage events: role, event type, filters applied, project key opened, time; no user id, no search text",
          "to": "log",
          "holds": true,
          "prose_id": "REQ-15",
          "quote": "REQ-15 \"A usage event (role, event type, the filters applied, the project key opened, time) is kept with no user identifier and no search text\""
        },
        {
          "data": "reference list of client projects (key, name, status, as-of date; no client name)",
          "to": "server-store",
          "holds": false,
          "prose_id": "REQ-17",
          "quote": "a project name containing a client name of any record (any case) is rejected — nothing is checked for a project with no record"
        }
      ],
      "input_checks": [
        {
          "input": "record fields entered by maintainers",
          "holds": true,
          "prose_id": "PDC-10",
          "quote": "Escape all maintainer and search text when shown"
        },
        {
          "input": "anonymised summary",
          "holds": true,
          "prose_id": "REQ-08",
          "quote": "The save is refused with a message naming the anonymised summary field"
        },
        {
          "input": "search text",
          "holds": true,
          "prose_id": "PDC-10",
          "quote": "search text is escaped when shown back and is not stored (PDC-14)"
        },
        {
          "input": "directory roles and membership",
          "holds": true,
          "prose_id": "CTR-01",
          "quote": "a missing role or membership means \"not cleared\""
        },
        {
          "input": "reference list rows",
          "holds": false,
          "prose_id": "REQ-17",
          "quote": "a project name containing a client name of any record is rejected; a name not in any record passes"
        }
      ],
      "pending_decisions": []
    }
  ],
  "red_team": null,
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 has 0 material FAILs but 2 Critical (V4, H1), so handover is no"
      },
      {
        "id": "2",
        "text": "Q5 is answered (A: the reference list carries no project name) and applies to candidate 1, but is not yet a decision in it (REQ-17, CTR-02, PDC-07, nfr Data flows)"
      }
    ]
  },
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {
    "stage": "run-readiness",
    "outcome": "findings",
    "next": "write-prd"
  }
}
```
