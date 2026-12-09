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
| Q5 | What may the reference list carry to name a project? | A — key, status, as-of date only | candidate 1 — folded (PDC-15, REQ-17) |
| Q6 | Can a project key carry a client name? | A — assume keys are opaque (ASM-06), confirmed at the prd gate; fallback is an app-issued alias | candidate 1 — not yet folded (assumptions, nfr Privacy, exposures) |

## eval

Round 4. Round 3's V4, V5 and H1 are resolved: Q5 is folded as PDC-15 and REQ-17, and the shapes table cites PDC-02. One new gap remains.

### Candidate 1

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | why-now: "knowledge of closed projects decays as their teams leave" |
| R2 | PASS | CAP-05 → REQ-14, REQ-15, REQ-17; every REQ cites a CAP |
| R3 | PASS | REQ-16: "at 10 s it becomes a failure message with a retry" |
| R4 | PASS | REQ-17 covers invalid rows, unauthorized loader and reload; REQ-04, REQ-10, REQ-16 carry a 10 s bound |
| R5 | PASS | REQ-17: "anyone else tries to … direct attempts are refused" |
| R6 | PASS | CTR-01 provider "Company directory (IT)"; CTR-02 provider "PMO or finance project records (external system)" |
| R7 | PASS | nfr: all eight areas specified; "Migration / compatibility: N/A — there is no prior system" |
| R7a | PASS | nfr Untrusted input: "a list that carries a name column is rejected" |
| R7b | PASS | nfr Data flows table declares four flows |
| R8 | FAIL | PDC-12 "no one outside the cleared tier sees a client name" while REQ-15 and REQ-17 store project keys the product owner and administrators read; no ASM says a key carries no client name |
| R9 | PASS | OPQ-02 owner PM, blocking no, required-by spec, default 400 days |
| R10 | PASS | non-goals: "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01 "Matching complete records are listed with industry, domain, stack…" |
| R12 | PASS | REQ-02 inference through search; REQ-06 shared direct link |
| R13 | FAIL (not material) | seams: "App repo not yet in the service catalog (OPQ-03)" |
| R14 | PASS | every CAP lists JRN ids; JRN-01 to JRN-05 are defined |
| R15 | PASS | "Weeks in which a pre-sales user opens at least one full (named) record" |

| Row | Verdict | Evidence |
|---|---|---|
| V1 | PASS | REQ text states conditions and observable results |
| V2 | N/A | "Adjacent live PRDs: none" |
| V3 | PASS | REQ-14 "or 'coverage unknown' when no list is loaded" is bounded by its condition |
| V4 | PASS | CTR-02 "no project name and no client name" agrees with REQ-17 and PDC-15 |
| V5 | PASS | shapes table "chosen (PDC-02)"; cited ids all defined |
| V6 | N/A | no red-team rival exists |

| Row | Verdict | Evidence |
|---|---|---|
| H1 | PASS | data_flows[3] "no project name, no client name" matches REQ-17; key opacity is carried by R8 / Q6 |

- **Item checks:** no adjacent lines declared. Both exposures hold against PDC-12 and REQ-01. All four data flows and all five untrusted inputs hold.
- **Resolved by Q6 (A), still to fold:** add ASM-06 (project keys are opaque; confirm by IT / directory admin and delivery leadership at the prd gate; if false, the usage log and the reference list use an app-issued alias). Mention it in nfr Privacy, and add a decision (`source_stage: readiness`, `q: Q6`) and `assumptions` entry in the manifest.
- **Also for the revise (should-fix, no PM decision):** REQ-11's stale-sync case withholds the cleared tier, but the notice to a would-be-cleared viewer is only stated for REQ-12 (directory unavailable); say it covers a stale sync too. REQ-14 does not say records are matched to list rows by project key.
- **Material FAILs:** 1 (R8). **Critical:** 0. Not material: R13. Lint: clean.
- **Handover: no.**

### Recommendation

Revise candidate 1, with these reasons:

1. Candidate 1 has 1 material FAIL (R8) and 0 Critical, so handover is no.
2. Q6 is answered (A: ASM-06, project keys carry no client name) and applies to candidate 1, but is not yet an assumption in it.

A red team is not run: handover is no, and the PM's answer folds into candidate 1 first.

## manifest

```json
{
  "id": "project-portfolio",
  "round": 4,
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
    },
    {
      "round": 3,
      "action": "revise",
      "failed": [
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
          "quote": "CAP-05 → REQ-14, REQ-15, REQ-17; every REQ cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-16: \"at 10 s it becomes a failure message with a retry\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-17 covers invalid rows, unauthorized loader and reload; REQ-04, REQ-10, REQ-16 carry a 10 s waiting bound"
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
          "quote": "nfr Untrusted input: \"reference-list rows are validated for project key and status, and a list that carries a name column is rejected\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Data flows table declares four flows with who, kept, basis"
        },
        "R8": {
          "verdict": "FAIL",
          "quote": "PDC-12 \"no one outside the cleared tier sees a client name\" and REQ-15 / REQ-17 store project keys read by the product owner and administrators; no ASM states that a project key carries no client name"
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
          "verdict": "PASS",
          "severity": "none",
          "quote": "PDC-15 and CTR-02 \"Project key, status, as-of date; no project name and no client name\" agree with REQ-17 \"a row carries a project name or client name column\" is rejected"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "shapes table: \"chosen (PDC-02)\"; every cited id is defined in this candidate"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red-team rival exists"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "data_flows[3] \"no project name, no client name\" counted_by actor = REQ-17 rejects name columns; key opacity is raised as R8 (Q6)"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "client name and full project summary",
          "holds": true,
          "prose_id": "PDC-12",
          "quote": "PDC-12 \"no one outside the cleared tier sees a client name\"; REQ-17 rejects name columns (key opacity: R8, Q6)"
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
          "data": "reference list of client projects (key, status, as-of date; no project name, no client name)",
          "to": "server-store",
          "holds": true,
          "prose_id": "REQ-17",
          "quote": "a row carries a project name or client name column ... nothing is saved"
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
          "holds": true,
          "prose_id": "REQ-17",
          "quote": "a row has no project key, an unknown status, or a row carries a project name or client name column"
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
        "text": "candidate 1 has 1 material FAIL (R8) and 0 Critical, so handover is no"
      },
      {
        "id": "2",
        "text": "Q6 is answered (A: ASM-06, project keys carry no client name, confirmed at the prd gate) and applies to candidate 1, but is not yet a decision or assumption in it (ASM list, nfr Privacy, exposures)"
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
