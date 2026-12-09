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

Catalogue seams only. `config/service-catalog-tarento-sdd-poc.yaml` lists only the meta repo as live. The portfolio app repo is not in it (OPQ-03), so no CAP maps to a catalogue service yet (R13). The company directory is an external system (CTR-01). No as-built code was read.

## questions

| Q | Title | Answer | Folds into |
|---|---|---|---|
| Q1 | Who maintains records, and do maintainers see client names? | A — maintainers are drawn only from the cleared tier: delivery leadership edits any record, project members edit their own. No one outside the cleared tier sees a client name | candidate 1 (closes OPQ-01) |
| Q2 | Keep a reference list of client projects to count coverage? | B — keep the list without the client name: project key, project name, status, as-of date | candidate 1 (decides PDC-07) |
| Q3 | When is the main claim (pre-sales use weekly) tested? | B — accept the claim as untested; confirm at release by the day-90 measure; record the risk in the PRD | candidate 1 (ASM-01) |

## eval

### Candidate 1

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | why-now: "knowledge of closed projects decays as their teams leave" |
| R2 | PASS | every CAP-01..05 has a REQ (REQ-01..15 each cite a CAP) |
| R3 | PASS | REQ-04: "at 10 s it becomes a failure message with a retry" |
| R4 | FAIL (material) | negative-paths cites REQ-04 for "(CAP-01, CAP-02)", but REQ-04 is "Results are not ready within 2 s" for CAP-01 only; opening one record slowly or against a failing store has no visible state |
| R5 | PASS | actors table lists record maintainer, product owner, administrators, client |
| R6 | FAIL (material) | CTR-02 consumer "Product owner, app administrators" and CTR-03 provider "Delivery leadership" are people, not services or external systems |
| R7 | PASS | all eight areas specified or N/A with why ("Migration / compatibility: N/A — there is no prior system") |
| R7a | PASS | nfr Untrusted input: "search text is escaped when shown back and stored only in the usage log" |
| R7b | PASS | nfr Data flows table declares four flows with who, retention and basis |
| R8 | FAIL (material) | ASM-01 "Kill assumption" with evidence "assumed", confirm by "PM, release" — the readiness rule accepts only the prd gate or a spike (Q3: the PM accepted this; the PRD must record it) |
| R9 | PASS | OPQ-01 "Blocking yes … Default" |
| R10 | PASS | non-goals name J3–J5 and "Adjacent live PRDs: none" |
| R11 | PASS | REQ-01 "Matching complete records are listed with industry, domain…" has no control, layout or storage |
| R12 | PASS | REQ-02 inference through search, REQ-06 shared direct link are not in the brief |
| R13 | FAIL (not material) | seams: "App repo not yet in the service catalog (OPQ-03)" |
| R14 | PASS | every CAP lists JRN ids; JRN-01..05 are defined |
| R15 | PASS | "(b) Weeks in which a pre-sales user opens at least one full (named) record" counts an actor action |

| Row | Verdict | Evidence |
|---|---|---|
| V1 | PASS | REQ text states conditions and results, not solutions |
| V2 | N/A | "Adjacent live PRDs: none — `docs/prd/` holds no live PRD" |
| V3 | PASS | the only either/or result (REQ-14 "coverage unknown") is bounded by its own condition |
| V4 | FAIL (critical) | REQ-06 says an uncleared viewer gets no client name, while data flow 1 says full records are seen by "cleared tier and maintainers" and REQ-07 shows drafts to maintainers; Q1 says maintainers sit inside the cleared tier, which the candidate does not state |
| V5 | FAIL (should-fix) | constraints: "Roles and project membership come only from the company directory (outline Q4)"; PDC-07 source "red-team … readiness asks" cite walk-time papers |
| V6 | N/A | no red-team rival exists yet |

| Row | Verdict | Evidence |
|---|---|---|
| H1 | FAIL (critical) | exposure 1 ("client name … pre-sales, delivery leadership and members of that project") does not hold: REQ-07 shows drafts and edits to maintainers, and nfr data flow 1 says "cleared tier and maintainers" |

- **Item checks:** adjacent — none declared. Exposure 1 fails (above); exposures 2 and 3 hold (REQ-01; PDC-05). The four data flows and five untrusted inputs hold against the prose.
- **Material FAILs:** 3 (R4, R6, R8). **Critical:** 2 (V4, H1). Lint: clean.
- **Pending decision:** PDC-07 (data-flow) was put to the PM in Q2; it is answered but not yet in the candidate.
- **Handover: no.**

### Recommendation

Revise candidate 1, with these reasons:

1. Candidate 1 has 3 material FAILs (R4, R6, R8) and 2 Critical (V4, H1), so handover is no.
2. Q1, Q2 and Q3 are answered and apply to candidate 1, but none is a decision in it yet (OPQ-01, PDC-07, ASM-01).
3. Candidate 1 has no record-open waiting or failure state (R4); a requirement for CAP-02 is needed.

A red team is not run: handover is no, and the PM answers fold into candidate 1 first.

## manifest

```json
{
  "id": "project-portfolio", "round": 1, "history": [], "escalation": null,
  "read": ["docs/prd/project-portfolio/1.md", "config/service-catalog-tarento-sdd-poc.yaml"],
  "candidates": [
    {"n": 1, "handover": "no", "rows": {
      "R1": {"verdict": "PASS", "quote": "why-now: \"knowledge of closed projects decays as their teams leave\""},
      "R2": {"verdict": "PASS", "quote": "REQ-01..15 each cite a CAP"},
      "R3": {"verdict": "PASS", "quote": "REQ-04: \"at 10 s it becomes a failure message with a retry\""},
      "R4": {"verdict": "FAIL", "quote": "negative-paths cites REQ-04 for \"(CAP-01, CAP-02)\" but REQ-04 covers search results only"},
      "R5": {"verdict": "PASS", "quote": "actors table lists record maintainer, product owner, administrators, client"},
      "R6": {"verdict": "FAIL", "quote": "CTR-02 consumer \"Product owner, app administrators\" and CTR-03 provider \"Delivery leadership\" are people"},
      "R7": {"verdict": "PASS", "material": true, "quote": "all eight areas specified or N/A with why"},
      "R7a": {"verdict": "PASS", "quote": "nfr Untrusted input: \"search text is escaped when shown back\""},
      "R7b": {"verdict": "PASS", "quote": "nfr Data flows table declares four flows"},
      "R8": {"verdict": "FAIL", "quote": "ASM-01 \"Kill assumption\" evidence \"assumed\", confirm by \"PM, release\""},
      "R9": {"verdict": "PASS", "quote": "OPQ-01 \"Blocking yes\" with a default"},
      "R10": {"verdict": "PASS", "quote": "non-goals: \"Adjacent live PRDs: none\""},
      "R11": {"verdict": "PASS", "quote": "REQ-01 \"Matching complete records are listed with industry, domain\""},
      "R12": {"verdict": "PASS", "quote": "REQ-02 inference through search"},
      "R13": {"verdict": "FAIL", "quote": "seams: \"App repo not yet in the service catalog (OPQ-03)\""},
      "R14": {"verdict": "PASS", "quote": "every CAP lists JRN ids"},
      "R15": {"verdict": "PASS", "quote": "\"Weeks in which a pre-sales user opens at least one full (named) record\""},
      "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ text states conditions and results"},
      "V2": {"verdict": "N/A", "severity": "none", "quote": "\"Adjacent live PRDs: none\""},
      "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-14 \"coverage unknown\" bounded by its condition"},
      "V4": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-06 uncleared get no client name vs data flow 1 \"cleared tier and maintainers\""},
      "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "constraints \"(outline Q4)\""},
      "V6": {"verdict": "N/A", "severity": "none", "quote": "no rival exists"},
      "H1": {"verdict": "FAIL", "severity": "critical", "quote": "exposures[0] vs REQ-07 \"shown only to maintainers\""}
    },
    "adjacent_checks": [],
    "exposure_checks": [
      {"what": "client name and full project summary", "holds": false, "prose_id": "REQ-07", "quote": "until complete it is a draft, shown only to maintainers"},
      {"what": "industry, domain, tech stack, period, status and anonymised summary", "holds": true, "prose_id": "REQ-01", "quote": "Matching complete records are listed with industry, domain, stack, period, status and anonymised summary"},
      {"what": "search text typed by other employees (in the usage log)", "holds": true, "prose_id": "PDC-05", "quote": "Product owner and app administrators only"}
    ],
    "data_checks": [
      {"data": "project records including client name and full summary", "to": "server-store", "holds": true, "prose_id": "PDC-04", "quote": "Records in the server store"},
      {"data": "employee identity, roles and project membership", "to": "server-store", "holds": true, "prose_id": "REQ-11", "quote": "Their tier changes within 24 h"},
      {"data": "usage events: role, event, search text or project, time; no user id", "to": "log", "holds": true, "prose_id": "REQ-15", "quote": "kept with no user identifier"},
      {"data": "reference list of client projects (key, name, client, status, as-of date)", "to": "server-store", "holds": true, "prose_id": "PDC-07", "quote": "Keep a list loaded by delivery leadership (CTR-03)"}
    ],
    "input_checks": [
      {"input": "record fields entered by maintainers", "holds": true, "prose_id": "PDC-10", "quote": "Escape all maintainer and search text when shown"},
      {"input": "anonymised summary", "holds": true, "prose_id": "REQ-08", "quote": "The save is refused with a message naming the anonymised summary field"},
      {"input": "search text", "holds": true, "prose_id": "PDC-10", "quote": "Escape all maintainer and search text when shown"},
      {"input": "directory roles and membership", "holds": true, "prose_id": "CTR-01", "quote": "a missing role or membership means \"not cleared\""},
      {"input": "reference list rows", "holds": true, "prose_id": "CTR-03", "quote": "Rows without a project key or with an unknown status are rejected"}
    ]}
  ],
  "pending_decisions": [
    {"n": 1, "decision": "PDC-07", "q": "Q2"}
  ],
  "red_team": null,
  "recommend": {"action": "revise", "n": 1, "reasons": [
    {"id": "1", "text": "candidate 1 has 3 material FAILs (R4, R6, R8) and 2 Critical (V4, H1), so handover is no"},
    {"id": "2", "text": "Q1, Q2 and Q3 apply to candidate 1 but are not yet decisions in it (OPQ-01, PDC-07, ASM-01)"},
    {"id": "3", "text": "candidate 1 has no record-open waiting or failure state for CAP-02 (R4); a REQ is needed"}
  ]},
  "promote_decision": null,
  "red_team_skip": null,
  "handoff": {"stage": "run-readiness", "outcome": "findings", "next": "write-prd"}
}
```
