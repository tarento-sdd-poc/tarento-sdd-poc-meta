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
| Q4 | Should the usage log keep what people type into search? | A — stop keeping search text; keep role, event type, filters, project opened, time | candidate 1 — not yet folded (REQ-15, PDC-05, nfr Privacy, exposures) |

## eval

Round 2. Round 1's Q1–Q3 are now decisions in the candidate; R4, R6, R8 and V5 from round 1 are resolved.

### Candidate 1

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | why-now: "knowledge of closed projects decays as their teams leave"; no decision named as the reason |
| R2 | PASS | CAP-03 → REQ-07..10; CAP-05 → REQ-14, REQ-15; every REQ cites a CAP |
| R3 | PASS | REQ-16: "at 10 s it becomes a failure message with a retry" |
| R4 | PASS | REQ-16 covers a slow or failing record open; REQ-04 covers search; REQ-10 covers save ("failure message" at 10 s) |
| R5 | FAIL (material) | CTR-02: "Only delivery leadership and app administrators can load it" — no REQ, actor row or negative path covers loading the reference list (unauthorized loader, invalid rows, replace) |
| R6 | PASS | CTR-01 provider "Company directory (IT)"; CTR-02 provider "PMO or finance project records (external system)" |
| R7 | PASS | nfr: all eight areas specified; "Migration / compatibility: N/A — there is no prior system" |
| R7a | PASS | nfr Untrusted input: "reference-list rows are validated (CTR-02)" |
| R7b | PASS | nfr Data flows table declares four flows with who, kept, basis |
| R8 | PASS | ASM-01 status "overridden — the PM accepts the risk (PDC-13)"; ASM-04 confirm by "Delivery leadership, prd gate" |
| R9 | PASS | OPQ-02 owner PM, blocking no, required-by spec, default 400 days |
| R10 | PASS | non-goals: "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01 "Matching complete records are listed with industry, domain, stack" |
| R12 | PASS | REQ-02 inference through search; REQ-06 shared direct link |
| R13 | FAIL (not material) | seams: "App repo not yet in the service catalog (OPQ-03)" |
| R14 | PASS | CAP-01 JRN-01, JRN-02 … all five JRN ids defined |
| R15 | PASS | "Weeks in which a pre-sales user opens at least one full (named) record" |

| Row | Verdict | Evidence |
|---|---|---|
| V1 | PASS | REQ text states conditions and observable results |
| V2 | N/A | "Adjacent live PRDs: none"; docs/prd holds only this initiative |
| V3 | PASS | REQ-14 "or 'coverage unknown' when no list is loaded" is bounded by its condition |
| V4 | FAIL (critical) | PDC-12 "no one outside the cleared tier sees a client name" vs REQ-15 "(role, event type, search text or project, time)" and nfr Privacy "Search text is free text and may contain names, so the log is visible only to the product owner and app administrators" |
| V5 | PASS | Source column and "(outline)" labels are provenance; lint clean; no rule depends on them |
| V6 | N/A | no red-team rival exists |

| Row | Verdict | Evidence |
|---|---|---|
| H1 | FAIL (critical) | exposures[0] "client name and full project summary" (pre-sales, delivery leadership, project members) vs nfr Privacy / PDC-05 "Search text … visible only to the product owner and app administrators"; success.lands_in "pm-notes" vs prose "Adoption report (REQ-14)" |

- **Item checks:** adjacent — none declared. Exposure 1 fails: the usage log keeps search text, pre-sales can type a client name into search, and the product owner and app administrators read the log (Q4 settles this as A). Exposures 2 and 3 hold. The four data flows and five untrusted inputs hold against the prose. Separately, manifest `success.lands_in` says "pm-notes" while the prose lands both measures in the in-app adoption report (REQ-14, REQ-15).
- **Also for the revise (no PM decision needed):** a requirement for loading the reference list (R5); the project name on a loaded row is stated never to be the client name but nothing checks it, although the product owner and administrators can see the list — validate it the way REQ-08 validates the anonymised summary.
- **Material FAILs:** 1 (R5). **Critical:** 2 (V4, H1). Not material: R13. Lint: clean.
- **Handover: no.**

### Recommendation

Revise candidate 1, with these reasons:

1. Candidate 1 has 1 material FAIL (R5) and 2 Critical (V4, H1), so handover is no.
2. Q4 is answered (A: no search text in the usage log) and applies to candidate 1, but is not yet a decision in it (REQ-15, PDC-05).
3. Candidate 1 has no requirement for loading the reference list (R5, CTR-02): who may load it, invalid rows, replacing it.

A red team is not run: handover is no, and the PM's answer folds into candidate 1 first.

## manifest

```json
{
  "id": "project-portfolio",
  "round": 2,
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
          "quote": "CAP-03 → REQ-07..10; CAP-05 → REQ-14, REQ-15; every REQ cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-16: \"at 10 s it becomes a failure message with a retry\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-16 covers a slow or failing record open; REQ-04 covers search; REQ-10 covers save (\"failure message\" at 10 s)"
        },
        "R5": {
          "verdict": "FAIL",
          "quote": "CTR-02: \"Only delivery leadership and app administrators can load it\" — no REQ, actor row or negative path covers loading the reference list (unauthorized loader, invalid rows, replace)",
          "material": true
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
          "quote": "nfr Untrusted input: \"reference-list rows are validated (CTR-02)\""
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
          "quote": "REQ-14 \"or 'coverage unknown' when no list is loaded\" is bounded by its condition"
        },
        "V4": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "PDC-12 \"no one outside the cleared tier sees a client name\" vs REQ-15 \"(role, event type, search text or project, time)\" and nfr Privacy \"Search text is free text and may contain names, so the log is visible only to the product owner and app administrators\""
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "Source column and \"(outline)\" labels are provenance; lint clean; no rule depends on them"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival exists"
        },
        "H1": {
          "verdict": "FAIL",
          "severity": "critical",
          "quote": "exposures[0] \"client name and full project summary\" (pre-sales, delivery leadership, project members) vs nfr Privacy / PDC-05 \"Search text … visible only to the product owner and app administrators\"; success.lands_in \"pm-notes\" vs prose \"Adoption report (REQ-14)\""
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "client name and full project summary",
          "holds": false,
          "prose_id": "PDC-05",
          "quote": "Search text is free text and may contain names, so the log is visible only to the product owner and app administrators"
        },
        {
          "what": "industry, domain, tech stack, period, status and anonymised summary",
          "holds": true,
          "prose_id": "REQ-01",
          "quote": "Matching complete records are listed with industry, domain, stack, period, status and anonymised summary"
        },
        {
          "what": "search text typed by other employees (in the usage log)",
          "holds": true,
          "prose_id": "PDC-05",
          "quote": "Product owner and app administrators only"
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
          "data": "usage events: role, event, search text or project, time; no user id",
          "to": "log",
          "holds": true,
          "prose_id": "REQ-15",
          "quote": "A usage event (role, event type, search text or project, time) is kept with no user identifier"
        },
        {
          "data": "reference list of client projects (key, name, status, as-of date; no client name)",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-07",
          "quote": "Keep a list without client name: project key, project name, status, as-of date"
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
          "quote": "Escape all maintainer and search text when shown"
        },
        {
          "input": "directory roles and membership",
          "holds": true,
          "prose_id": "CTR-01",
          "quote": "a missing role or membership means \"not cleared\""
        },
        {
          "input": "reference list rows",
          "holds": true,
          "prose_id": "CTR-02",
          "quote": "Rows without a project key or with an unknown status are rejected and listed back to the loader"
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
        "text": "candidate 1 has 1 material FAIL (R5) and 2 Critical (V4, H1), so handover is no"
      },
      {
        "id": "2",
        "text": "Q4 is answered (A: no search text in the usage log) and applies to candidate 1, but is not yet a decision in it (REQ-15, PDC-05)"
      },
      {
        "id": "3",
        "text": "candidate 1 has no requirement for loading the reference list (R5, CTR-02): who may load it, invalid rows, replacing it"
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
