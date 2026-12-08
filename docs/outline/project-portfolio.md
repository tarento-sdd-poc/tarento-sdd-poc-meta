---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.7
profile: github
kind: initiative
repo: tarento-sdd-poc/tarento-sdd-poc-meta
role: product-manager
lane: pm
model: claude-opus-5-5
---

# Outline — project-portfolio

An internal, searchable record of every present and past client project the
company has delivered. It starts as a catalogue for pre-sales and all
employees, and becomes the base that later onboarding, induction and
commercial views build on.

## job

**Job (problem):** When someone in the company needs to know *what we have
done before*, there is no single place to find it. Examples: pre-sales needs a
reference project in a given industry or domain, or an employee wants to know
which projects used a given stack. Today the answer lives in people's heads,
scattered documents and past proposals.

Jobs the brief contains (a bundle; split decided in Q2):

| Id | Job | Actor |
|---|---|---|
| J1 | Find a past or present project by industry or domain to use as a case study or reference | Pre-sales |
| J2 | See what projects the company has run, and their tech stack, at a basic level | Any employee (incl. interns) |
| J3 | Get up to speed on a project newly joined: architecture, team, roles | New joiner to a project |
| J4 | Run a joining checklist and induction for a new joiner | HR / Ops |
| J5 | See a project's commercial information alongside its other details | Project manager |

Shapes considered for the job:

| Shape | Jobs | Verdict | Reason (about the job) |
|---|---|---|---|
| everything-together: one role-tiered app for J1–J5 | J1–J5 | not chosen | Needs role-tiered access, people data, commercial data and a workflow before any job gets value |
| **catalogue-first**: searchable project record, two-tier visibility | J1, J2 | **chosen (Q2)** | Builds the project record every other job depends on, using the least sensitive data |
| onboarding-first: per-project packs and HR checklist, active projects only | J3, J4 | not chosen | Drops past projects, which is the part of the job only this record can serve |
| no-build: tagged SharePoint/Confluence list and existing HR process | — | not chosen | Can't restrict client identity per role, so sensitive fields would be left out and J1 weakened |

## problem

Pre-sales cannot reliably find a reference project for a given industry or
domain, and employees cannot see what the company has delivered. Knowledge of
past projects is lost as people move on or leave. Who hurts: pre-sales
(slower, weaker proposals) and the organisation (repeated discovery, lost
credentials).

## why-now

**No trigger.** The brief names no date, deal or event; it is an early-stage
idea. If nothing ships, the harm is **low but compounding**: pre-sales keeps
asking around for references, and knowledge of closed projects decays as
their teams leave. Nothing breaks on a date.

## actors

| Actor | Can act? | Action in this initiative |
|---|---|---|
| Pre-sales | Yes, once the directory marks the role | Search by industry, domain or stack; open full records including client name |
| Delivery leadership | Yes, directory role | Same as pre-sales; owns record backfill (see parked) |
| Project members | Yes, if the directory holds project membership (parked) | See their own project's full record |
| Any employee, incl. interns and contractors | Yes | Browse the anonymised view |
| Record maintainers (who enter or edit records) | Left out by the brief | Must be named in the PRD; coverage depends on them |

Actors the brief leaves out who are affected: **clients**, whose identity is
exposed internally (restricted by Q3); **record maintainers**, whom the brief
never names but whom success depends on; **IT / directory admins**, who are
the source of roles and membership (Q4).

## users

Primary: pre-sales (J1). Secondary: all employees (J2). New joiners, HR/Ops
and project managers are users of later initiatives, not this one.

## outcome

Pre-sales finds a relevant reference project by industry or domain from one
place, without asking around. Any employee can see what the company has
delivered and with which stacks, without seeing client identities they are
not cleared for.

## non-goals

- Project onboarding packs (architecture, team, roles), J3: later initiative.
- HR/Ops joiner checklist and induction, J4: later initiative.
- Commercial information and the project manager's view, J5: later initiative.
- A wiki or document store. This is a structured project record, not Confluence.
- Hand-maintained role or team lists inside the app (Q4: directory only).
- Per-person usage tracking (Q4: anonymised by role only).

## out-of-scope

Same as `non-goals`. In addition: case-study write-ups themselves (the
catalogue points to a reference project; it does not author marketing
material), and any client-facing access.

## adjacent

None. `docs/prd/` holds no live PRD (`*.md`), so no constraint, requirement or
non-goal of another initiative is touched.

## kill-assumption

**Main claim:** "A central project record will let pre-sales find case
studies and let the organisation see its projects." Evidence status:
**assumed**. Nobody has counted how often pre-sales looks for references or
how long it takes today.

**Fails if** at day 90 after launch, record coverage of client projects active
or closed in the last 5 years is **below 50%**, **or** pre-sales opens full
(named) records in **fewer than 4 of 13 weeks** (Q5).

Checkable facts this shape can die on, to be settled before the prd gate:

1. Client contracts allow naming the client internally to pre-sales,
   leadership and project members, and using the project as a reference.
   Owner: Legal / contracts. If no: the client name is hidden from everyone
   except leadership, and J1 weakens to anonymised references.
2. The company directory holds project membership and the pre-sales and
   leadership roles. Owner: IT / directory admin. If no: a spike
   (`docs/spike/`) finds another synced source (resourcing or PMO system);
   hand-entered lists are excluded by Q4.
3. Someone owns the backfill of 5 years of project records. Owner: delivery
   leadership. If no: the 80% coverage target is unreachable and the kill
   line is likely hit.

## success-measure

**Outcome for the actor:** pre-sales repeatedly uses the catalogue to find
named reference projects.

- **Counted:** (a) share of client projects active or closed in the last 5
  years that have a complete record; (b) weeks in which a pre-sales user
  opens at least one full (named) record.
- **Threshold:** (a) ≥ 80%; (b) ≥ 10 of 13 weeks.
- **Window:** the first 90 days after launch.
- **Where it lands:** (a) a coverage report on the app's project store; (b)
  the anonymised usage log (role + event, no user id). That log is a new
  data flow (Q4) and a seam for the PRD.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 Job, not solution | asked | Q2 | The brief bundles five jobs (J1–J5) for five actors; the PM chose J1 + J2 |
| C2 Why now | settled | — | No trigger in the brief; harm of doing nothing is low but compounding |
| C3 Solution vs job fork | asked | Q2 | Four shapes incl. no-build; the PM chose catalogue-first |
| C4 Actors can act | asked | Q3, Q4 | Client identity exposed to staff (Q3); roles, records and usage data kept (Q4) |
| C5 Adjacent / non-goals | settled | — | No live PRD in `docs/prd/` |
| C6 Kill assumption | asked | Q5 | Main claim assumed; kill threshold from the PM; three checkable facts parked |
| C7 Success measurable | asked | Q5 | Coverage plus pre-sales weekly use, 90 days, coverage report + usage log |

## questions

**Q1 — Initiative id.** Options: A `project-portfolio`, B `project-registry`,
C `project-onboarding-hub`. Recommendation: A, because it names the asset
every job depends on and stays right whichever shape Q2 picks. **Answer:**
"A" → `project-portfolio`.

**Q2 — Which job ships first, or all together? (C1, C3)** Options: A
everything together; B catalogue first (J1 + J2); C onboarding first (J3 +
J4); D no build. Recommendation: B, because every other job needs a complete
project record first and the catalogue builds it with the least sensitive
data. **Answer:** "B" → *Catalogue first: a searchable record of every
project, with onboarding, induction and commercials as later initiatives on
the same record.*

**Q3 — Who sees client identity in the catalogue? (C4)** Options: A all
employees see everything; B two tiers; C per-project named/confidential flag;
D pre-sales and leadership only. Recommendation: B, because it keeps both jobs
whole while restricting client identity by default. **Answer:** "B" → *All
employees see industry, domain, tech stack, period, status and an anonymised
summary; the client name and full summary are visible only to pre-sales,
delivery leadership and that project's members.*

**Q4 — What data does the catalogue keep, and where do roles come from?
(C4)** Options: A directory sync + per-person usage log; B directory sync +
anonymised usage log; C hand-entered roles + anonymised log; D directory sync,
no usage log. Recommendation: B, because directory-sourced roles keep the Q3
restriction trustworthy and anonymised usage avoids monitoring data.
**Answer:** "B" → *Project records kept in the app's server store; employee
role and project membership synced from the company directory, never entered
by hand; usage logged as role + event with no user identifier.*

**Q5 — Success and kill thresholds (C6, C7).** Options: A 80% coverage and
≥10/13 weeks, kill <50% or <4/13; B looser 60% and 6/13; C the PM's own
numbers; D use my number. Recommendation: A, because it ties success to
repeated pre-sales use, and the coverage floor catches empty-catalogue failure.
**Answer:** "A" → *Success: by day 90, ≥80% of client projects active or
closed in the last 5 years have a complete record, and pre-sales opens a full
record in ≥10 of 13 weeks. Kill: at day 90, coverage below 50% or fewer than
4 of 13 weeks.*

## manifest

```json
{
  "id": "project-portfolio",
  "status": "complete",
  "read": ["brief", "config/service-catalog-tarento-sdd-poc.yaml"],
  "jobs": [
    {"name": "find-reference-project", "actor": "pre-sales"},
    {"name": "browse-portfolio", "actor": "any employee"},
    {"name": "project-ramp-up", "actor": "new joiner to a project"},
    {"name": "joiner-induction", "actor": "hr-ops"},
    {"name": "project-commercials", "actor": "project manager"}
  ],
  "shapes": [
    {"name": "everything-together", "jobs": ["find-reference-project", "browse-portfolio", "project-ramp-up", "joiner-induction", "project-commercials"], "verdict": "not-chosen"},
    {"name": "catalogue-first", "jobs": ["find-reference-project", "browse-portfolio"], "verdict": "chosen", "q": "Q2"},
    {"name": "onboarding-first", "jobs": ["project-ramp-up", "joiner-induction"], "verdict": "not-chosen"},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "client name and full project summary", "who": "pre-sales, delivery leadership and members of that project", "q": "Q3"},
    {"what": "project industry, domain, tech stack, period, status and anonymised summary", "who": "all employees including interns and contractors", "q": "Q3"}
  ],
  "data_flows": [
    {"data": "project records including client name and full summary", "to": "server-store", "who_can_see": "full: pre-sales, delivery leadership, project members; anonymised: all employees", "q": "Q4"},
    {"data": "employee identity, role and project membership synced from the company directory", "to": "server-store", "who_can_see": "the app for access decisions; app administrators", "q": "Q4"},
    {"data": "usage events as role + event (search term, project viewed), no user id", "to": "log", "who_can_see": "product owner and app administrators", "q": "Q4"}
  ],
  "thresholds": [
    {"for": "success", "value": "by day 90 after launch: >=80% of client projects active or closed in the last 5 years have a complete record, and pre-sales opens a full record in >=10 of 13 weeks", "q": "Q5"},
    {"for": "kill", "value": "at day 90 after launch: record coverage below 50% or pre-sales full-record opens in fewer than 4 of 13 weeks", "q": "Q5"}
  ],
  "parked": [
    {"check": "C6", "fact": "client contracts allow naming the client internally to pre-sales, leadership and project members, and using the project as a reference", "who": "Legal / contracts", "by": "prd gate", "if_no": "client name hidden from all but leadership; J1 weakens to anonymised references"},
    {"check": "C6", "fact": "the company directory holds project membership and the pre-sales and leadership roles", "who": "IT / directory admin", "by": "prd gate", "if_no": "spike in docs/spike/ to find another synced source (resourcing or PMO system); hand entry is excluded by Q4"},
    {"check": "C6", "fact": "a named owner commits to backfilling 5 years of project records", "who": "delivery leadership", "by": "prd gate", "if_no": "80% coverage is unreachable and the kill threshold is likely hit"}
  ],
  "challenge": {
    "C1": {"verdict": "asked", "q": "Q2"},
    "C2": {"verdict": "settled"},
    "C3": {"verdict": "asked", "q": "Q2"},
    "C4": {"verdict": "asked", "q": "Q3"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q5"},
    "C7": {"verdict": "asked", "q": "Q5"}
  },
  "questions": [
    {"id": "Q1", "checks": [], "question": "What id should this initiative carry?",
     "scenario": "First initiative in this repo; every later artifact keys off the id, so it must stay stable if scope narrows.",
     "options": [
       {"id": "A", "text": "project-portfolio", "pros": "names the asset; survives any shape choice", "cons": "generic; may clash with a finance portfolio initiative"},
       {"id": "B", "text": "project-registry", "pros": "signals single source of truth", "cons": "reads as plumbing; undersells onboarding and pre-sales"},
       {"id": "C", "text": "project-onboarding-hub", "pros": "matches the HR/Ops and joiner jobs", "cons": "wrong if the catalogue ships first"}
     ],
     "recommendation": "A — names the project record every job depends on, so it stays right whichever shape is chosen",
     "answer": "A — project-portfolio"},
    {"id": "Q2", "checks": ["C1", "C3"], "question": "Should this initiative do all four jobs, or start with a subset?",
     "scenario": "The brief bundles case-study search, employee browsing, project onboarding, HR induction and a PM commercial view; they differ in data, risk and upkeep.",
     "options": [
       {"id": "A", "text": "Everything together: one role-tiered app for J1-J4 plus commercials", "pros": "one product; every persona served at launch", "cons": "largest scope; access control, people and commercial data before any value"},
       {"id": "B", "text": "Catalogue first (J1 + J2): searchable record of every project; onboarding, induction and commercials later on the same record", "pros": "builds the shared record with low-sensitivity data; clear pre-sales outcome", "cons": "joiners and HR/Ops wait; tiered access deferred"},
       {"id": "C", "text": "Onboarding first (J3 + J4) for active projects", "pros": "recurring felt pain; HR/Ops drives adoption", "cons": "loses past projects; people data from day one; may overlap HR tools"},
       {"id": "D", "text": "No build: tagged SharePoint/Confluence list plus existing HR process", "pros": "near-zero cost; tests upkeep discipline", "cons": "no per-persona access; not the intended product"}
     ],
     "recommendation": "B — every other job needs a complete project record first, and the catalogue builds it with the least sensitive data",
     "answer": "B — Catalogue first (J1 + J2): a searchable record of every project; onboarding, induction and commercials become later initiatives on the same record"},
    {"id": "Q3", "checks": ["C4"], "question": "In the catalogue, who can see which client a project was for, and its summary?",
     "scenario": "An intern searching 'banking' could see client names and summaries they did not enter; some contracts restrict naming the client.",
     "options": [
       {"id": "A", "text": "All employees see everything", "pros": "simplest; best discovery", "cons": "may breach NDAs; hard to undo"},
       {"id": "B", "text": "Two tiers: all employees see industry, domain, stack, period, status and an anonymised summary; client name and full summary only for pre-sales, delivery leadership and project members", "pros": "keeps both jobs; protects identity by default; first brick of tiered access", "cons": "needs role data and an anonymised summary per project"},
       {"id": "C", "text": "Per-project named/confidential flag set by the owner", "pros": "matches the real mix of contracts", "cons": "wrong default leaks; more complex"},
       {"id": "D", "text": "Catalogue for pre-sales and leadership only", "pros": "lowest exposure", "cons": "drops J2"}
     ],
     "recommendation": "B — keeps both chosen jobs while restricting client identity by default until contracts are checked",
     "answer": "B — All employees see industry, domain, tech stack, period, status and an anonymised summary; the client name and full summary are visible only to pre-sales, delivery leadership and that project's members"},
    {"id": "Q4", "checks": ["C4"], "question": "Which data flows are accepted: project records, roles and membership, usage events?",
     "scenario": "Two-tier access needs to know who is pre-sales, leadership or a project member; measuring success needs usage events.",
     "options": [
       {"id": "A", "text": "Records + roles synced from the directory + usage logged per person", "pros": "roles current; richest adoption data", "cons": "employee monitoring data; may need privacy sign-off"},
       {"id": "B", "text": "Records + roles synced from the directory + usage logged as role + event with no user id", "pros": "counts persona adoption without tracking individuals", "cons": "no per-user follow-up; depends on directory holding membership"},
       {"id": "C", "text": "Records + roles entered by hand + anonymised usage", "pros": "no integration", "cons": "stale lists weaken the client-name restriction"},
       {"id": "D", "text": "Records + roles synced from the directory, no usage log", "pros": "smallest footprint", "cons": "success becomes anecdotal"}
     ],
     "recommendation": "B — directory roles keep the Q3 restriction trustworthy; anonymised usage counts adoption without monitoring data",
     "answer": "B — Project records kept in the app's server store; employee role and project membership synced from the company directory, never entered by hand; usage logged as role + event with no user identifier"},
    {"id": "Q5", "checks": ["C6", "C7"], "question": "What numbers say this worked, and what numbers say stop?",
     "scenario": "The main claim is assumed; the catalogue can die quietly from empty records or unused search.",
     "options": [
       {"id": "A", "text": "Success: by day 90, >=80% coverage (last 5 years) and pre-sales full-record opens in >=10 of 13 weeks; kill: <50% coverage or <4 of 13 weeks", "pros": "measures asset and actor outcome; weekly use hard to fake", "cons": "estimate, not data; needs a backfill owner"},
       {"id": "B", "text": "Looser: 60% coverage and >=6 of 13 weeks; kill <30% or <2 weeks", "pros": "easier while habits form", "cons": "a 60%-complete catalogue may not do the job"},
       {"id": "C", "text": "The PM gives their own numbers", "pros": "grounded in real volumes", "cons": "numbers may not exist yet"},
       {"id": "D", "text": "Use your number: take A as written", "pros": "unblocks now", "cons": "rests on an estimate"}
     ],
     "recommendation": "A — ties success to repeated pre-sales use, and the coverage floor catches the empty-catalogue failure",
     "answer": "A — Success: by day 90, >=80% of client projects active or closed in the last 5 years have a complete record, and pre-sales opens a full record in >=10 of 13 weeks. Kill: at day 90, coverage below 50% or fewer than 4 of 13 weeks"}
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass", "next": "outline"}
}
```
