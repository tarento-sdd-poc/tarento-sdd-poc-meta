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
| Q6 | Can a project key carry a client name? | A — assume keys are opaque (ASM-06), confirmed at the prd gate; fallback is an app-issued alias | candidate 1 — folded (ASM-06, PDC-16) |
| Q7 | Round 5 is the cap: how does this loop end? | A — accept; R13 recorded as an accepted risk | escalation (no PRD change) |
| Q8 | Which candidate do you promote? | A — promote candidate 1 | promote decision (`/write-prd` promote) |

## eval

Round 5 (the cap). Round 4's R8 is resolved: ASM-06 and PDC-16 carry the Q6 answer. R13 still fails and is accepted (Q7).

### Candidate 1

| Row | Verdict | Quote |
|---|---|---|
| R1 | PASS | why-now: "knowledge of closed projects decays as their teams leave"; names a need, not a decision |
| R2 | PASS | CAP-05 → REQ-14, REQ-15, REQ-17; every REQ cites a CAP |
| R3 | PASS | REQ-16: "at 10 s it becomes a failure message with a retry" |
| R4 | PASS | REQ-11 waiting bound "within 24 h"; REQ-04, REQ-10, REQ-16 "at 10 s" |
| R5 | PASS | REQ-17 "anyone else tries to … direct attempts are refused"; actors table lists interns and contractors |
| R6 | PASS | CTR-01 provider "Company directory (IT)"; CTR-02 provider "PMO or finance project records (external system)" |
| R7 | PASS | nfr: "Migration / compatibility: N/A — there is no prior system or data format to migrate"; seven areas specified |
| R7a | PASS | nfr Untrusted input: "reference-list rows are validated for project key and status" |
| R7b | PASS | nfr Data flows table declares four flows with who, kept and basis |
| R8 | PASS | ASM-06 "Project keys are opaque identifiers"; confirm by "IT / directory admin and delivery leadership, prd gate"; ASM-01 status "overridden — the PM accepts the risk (PDC-13)" |
| R9 | PASS | OPQ-02 owner PM, blocking no, required-by spec, default 400 days |
| R10 | PASS | non-goals: "Adjacent live PRDs: none — docs/prd/ holds no live PRD" |
| R11 | PASS | REQ-01 "Matching complete records are listed with industry, domain, stack" |
| R12 | PASS | REQ-02 inference through search; REQ-06 shared direct link |
| R13 | FAIL (not material) | seams: "App repo not yet in the service catalog (OPQ-03)"; the catalogue lists only the meta repo |
| R14 | PASS | CAP-01 JRN-01, JRN-02 … all five JRN ids are defined |
| R15 | PASS | "Weeks in which a pre-sales user opens at least one full (named) record"; threshold ≥ 10 of 13 weeks, window 90 days |
| V1 | PASS | REQ text states conditions and observable results only |
| V2 | N/A | "Adjacent live PRDs: none"; docs/prd holds only this initiative |
| V3 | PASS | REQ-14 "or 'coverage unknown' when no list is loaded" is bounded by its own condition; no unbounded vague word |
| V4 | PASS | CTR-02 "no project name and no client name" agrees with REQ-17, PDC-15 and nfr Data flows |
| V5 | PASS | every cited id (CAP, REQ, JRN, CTR, OPQ-02, OPQ-03, ASM, PDC) is defined in this candidate |
| V6 | N/A | no rival PRD was drafted; the red-team rival is named only |
| H1 | PASS | success.counted_by actor = REQ-15 counts pre-sales opens; every exposure, data flow and input holds (see checks) |

- **Material FAILs:** 0. **Critical:** 0. Not material: R13 (accepted, Q7). Lint: clean.
- **Handover:** yes.

### Comparison

One candidate; no comparison.

### Recommendation

`promote` candidate 1, because:

1. candidate 1 is handover yes: R1–R15 (except R13, not material), V1–V6 and H1 all pass and the lint is clean.
2. the only failing row, R13, cannot be fixed inside candidate 1; the PM accepted it at the cap (Q7).

The PM answered the promote question (Q8): A, promote candidate 1.

## red-team

1. **Why:** without this job pre-sales keeps asking around; harm is low and compounding. Assumed, not observed (ASM-01 has no count).
2. **Simplicity:** a tagged SharePoint or Confluence list; insufficient because it cannot restrict client identity per role.
3. **Tradeoff:** a new app repo, a synced directory copy, a usage log, a loaded reference list and a tiered exposure to maintain.
4. **Assumption:** Assumption: pre-sales will open a named record in at least 10 of 13 weeks. Evidence: None.
5. **Failure:** Hard to un-build; the directory sync, the 400-day usage log and the records later initiatives build on persist.
6. **Alternative path (n=2):** Same two-tier catalogue, but roles and project membership are read live from the directory at sign-in and never stored, so there is no synced copy and no sync job; fail closed when the directory is unreachable. Removes cost: the data flow employee identity, roles and membership → server-store, with its 24 h sync and sync-age alert. Not drafted: the PM accepted at the cap (Q7) and promoted candidate 1 (Q8).

## manifest

```json
{
  "id": "project-portfolio",
  "round": 5,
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
    },
    {
      "round": 4,
      "action": "revise",
      "failed": [
        "R8",
        "R13"
      ]
    }
  ],
  "escalation": {
    "q": "Q7",
    "choice": "accept",
    "why": "A \u2014 Accept \u2014 go on to promotion. R13 is recorded as an accepted risk: the app repo is not yet in the service catalogue.",
    "accepted": [
      {
        "row": "R13",
        "risk": "The portfolio app repo is not in the service catalogue (OPQ-03, tech lead), so no CAP maps to a catalogue service until the repo is added before grounding."
      }
    ]
  },
  "read": [
    "docs/prd/project-portfolio/1.md",
    "docs/readiness/project-portfolio/questions.md",
    "docs/readiness/project-portfolio/report.md",
    "config/service-catalog-tarento-sdd-poc.yaml"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "why-now: \"knowledge of closed projects decays as their teams leave\"; names a need, not a decision"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-05 \u2192 REQ-14, REQ-15, REQ-17; every REQ cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-16: \"at 10 s it becomes a failure message with a retry\""
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-11 waiting bound \"within 24 h\"; REQ-04, REQ-10, REQ-16 \"at 10 s\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "REQ-17 \"anyone else tries to \u2026 direct attempts are refused\"; actors table lists interns and contractors"
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-01 provider \"Company directory (IT)\"; CTR-02 provider \"PMO or finance project records (external system)\""
        },
        "R7": {
          "verdict": "PASS",
          "quote": "nfr: \"Migration / compatibility: N/A \u2014 there is no prior system or data format to migrate\"; seven areas specified",
          "material": true
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Untrusted input: \"reference-list rows are validated for project key and status\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "nfr Data flows table declares four flows with who, kept and basis"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-06 \"Project keys are opaque identifiers\"; confirm by \"IT / directory admin and delivery leadership, prd gate\"; ASM-01 status \"overridden \u2014 the PM accepts the risk (PDC-13)\""
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-02 owner PM, blocking no, required-by spec, default 400 days"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"Adjacent live PRDs: none \u2014 docs/prd/ holds no live PRD\""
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
          "quote": "seams: \"App repo not yet in the service catalog (OPQ-03)\"; the catalogue lists only the meta repo"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "CAP-01 JRN-01, JRN-02 \u2026 all five JRN ids are defined"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "\"Weeks in which a pre-sales user opens at least one full (named) record\"; threshold \u2265 10 of 13 weeks, window 90 days"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ text states conditions and observable results only"
        },
        "V2": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "\"Adjacent live PRDs: none\"; docs/prd holds only this initiative"
        },
        "V3": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-14 \"or 'coverage unknown' when no list is loaded\" is bounded by its own condition; no unbounded vague word"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "CTR-02 \"no project name and no client name\" agrees with REQ-17, PDC-15 and nfr Data flows"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "every cited id (CAP, REQ, JRN, CTR, OPQ-02, OPQ-03, ASM, PDC) is defined in this candidate"
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no rival PRD was drafted; the red-team rival is named only"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "success.counted_by actor = REQ-15 counts pre-sales opens; every exposure, data flow and input holds (see checks)"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "client name and full project summary",
          "holds": true,
          "prose_id": "PDC-12",
          "quote": "PDC-12 \"no one outside the cleared tier sees a client name\"; REQ-17 rejects name columns; ASM-06 covers keys"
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
  "red_team": {
    "verdict": "SKIP",
    "rival_shape": "Same two-tier catalogue, but roles and project membership are read live from the directory at sign-in and never stored, so there is no synced copy and no sync job; fail closed when the directory is unreachable.",
    "same_job": true,
    "assumption": "Pre-sales will open a named record in at least 10 of 13 weeks. Evidence: None.",
    "removes_cost": "the data flow employee identity, roles and membership \u2192 server-store, with its 24 h sync and sync-age alert"
  },
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 is handover yes: R1\u2013R15 (except R13, not material), V1\u2013V6 and H1 all pass and the lint is clean"
      },
      {
        "id": "2",
        "text": "the only failing row, R13, cannot be fixed inside candidate 1; the PM accepted it at the cap (Q7)"
      }
    ]
  },
  "promote_decision": {
    "q": "Q8",
    "chosen_n": 1,
    "why": "A \u2014 Promote candidate 1",
    "answers": []
  },
  "red_team_skip": {
    "q": "Q9",
    "why": "A \u2014 Skip the rival. Record the skip with the PM's reason. The promoted candidate 1 stands and unred-teamed-prd clears."
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass",
    "next": "write-prd"
  }
}
```
