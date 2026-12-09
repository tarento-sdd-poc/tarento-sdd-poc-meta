# Questions — project-portfolio

## Q1 of 3 — Who maintains records, and do maintainers see client names?

- question: Who holds the record maintainer role (open question OPQ-01), and may a maintainer who is not otherwise cleared see client names and full summaries?
- scenario: Requirement REQ-07 lets maintainers create and edit records, including the client name. Requirement REQ-06 says an uncleared viewer never receives the client name. Open question OPQ-01 (blocking) leaves open who maintainers are. If maintainers can be people outside pre-sales, delivery leadership and project members, they would see client names that the two-tier decision PDC-03 hides from everyone else. The PRD cannot settle this alone, because it decides who sees client identity.
- example: "Record maintainers are delivery leadership (any record) and project members (their own project's record). No one outside pre-sales, delivery leadership and a project's members sees a client name or full summary. That includes maintainers, the product owner and app administrators, and the exposure list says so."
- recommendation: A — It keeps one rule: only the cleared tier sees client identity. It uses the default OPQ-01 already carries. B can be added later by a revision once the backfill proves too slow.
- options:
  - A: Maintainers are drawn only from the cleared tier: delivery leadership edits any record, and project members edit their own project's record. No one outside the cleared tier sees a client name.. Pros: The exposure list stays as PDC-03 states it. REQ-06 and REQ-07 agree.. Cons: A project member can only fill in their own project. Backfilling past projects falls on delivery leadership..
  - B: A dedicated maintainer role (for example PMO staff) can edit and see every record, client name included, even if not otherwise cleared.. Pros: Backfill of 5 years is spread across a team. Data entry does not depend on leadership time.. Cons: A new group sees every client name. This is a new exposure that needs its own decision. REQ-06 must carve out maintainers..
  - C: Anyone cleared for a project may edit it. A dedicated maintainer role exists too, but it sees only the anonymised fields and cannot edit client names.. Pros: Limits what a maintainer sees.. Cons: Client name and full summary are entered by cleared people only. Maintainer-only drafts (REQ-07) become hard to use..
- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Maintainers are drawn only from the cleared tier: delivery leadership edits any record, and project members edit their own project's record. No one outside the cleared tier sees a client name.
- round: 1
- applies-to: 1

## Q2 of 3 — Keep a reference list of client projects to count coverage?

- question: Should the app keep a list of the company's client projects from the last 5 years, loaded by delivery leadership, so coverage has a real denominator?
- scenario: Success measure (a) is "share of client projects with a complete record". The app cannot know how many client projects exist unless someone gives it the list. The red team added decision PDC-07, which keeps that list with client names in the app's store (contract CTR-03), visible to maintainers, the product owner and app administrators. The PM has not decided it. It is a new data flow, so the PRD cannot decide it alone. Under the Q1 answer, the product owner and administrators would see client names on this list, even though they are not in the cleared tier.
- example: "Delivery leadership loads a reference list of client projects active or closed in the last 5 years: project key, project name, status and as-of date, with no client name. Coverage is complete records divided by list rows. Without a list the report says 'coverage unknown'."
- recommendation: B — It gives coverage the honest denominator that C lacks, and it adds no client-name exposure beyond the cleared tier chosen in Q1. A would widen that exposure for a figure that does not need the name.
- options:
  - A: Keep a loaded list with project key, name, client name, status and as-of date. Visible to maintainers, the product owner and app administrators.. Pros: Coverage has an honest denominator. A shrinking list cannot fake the 80% target.. Cons: Client names sit in a second place. The product owner and administrators see them, which widens the Q1 exposure..
  - B: Keep the list with the client name left out: project key, project name, status, as-of date.. Pros: Coverage stays honest. No new client-name exposure.. Cons: Delivery leadership must keep a key-to-name map elsewhere. Matching records to the list is harder to check..
  - C: Do not keep a list. Count coverage against the app's own drafts only.. Pros: No new data flow. Simplest build.. Cons: Coverage can be met by creating fewer drafts. It no longer measures backfill against reality..
- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: B — Keep the list with the client name left out: project key, project name, status, as-of date.
- round: 1
- applies-to: 1

## Q3 of 3 — When is the main claim (pre-sales will use it weekly) tested?

- question: Does the main claim, that pre-sales will use a project catalogue weekly, need evidence before the prd gate, or is the day-90 measure after release enough?
- scenario: Assumption ASM-01 is the kill assumption. Its evidence is "assumed — nobody has counted how often pre-sales seeks references today", and it is confirmed "PM, release", which means after the build. The readiness rule accepts a kill assumption with no evidence only if the prd gate confirms it or a spike is named. Success measure (b) can only be read after launch. Whether to build on an untested claim is the PM's call, so the PRD cannot decide it alone.
- example: "ASM-01 is confirmed by a spike before the prd gate: pre-sales report how many reference searches they ran in the last quarter. The threshold is at least one per week on average across the team. Below that, the shape is reconsidered before the build."
- recommendation: A — The build cost is high (two data stores, a directory sync and a tiered access model), and a count of past reference requests is cheap. C leaves the same gap in evidence, and B only learns the answer after launch.
- options:
  - A: Run a short spike before the prd gate: ask pre-sales how many reference requests they made in the last quarter, and how they found them. Confirm ASM-01 at the prd gate against a stated threshold.. Pros: Real evidence before spending build effort. Meets the readiness rule.. Cons: Takes pre-sales time and delays the gate by a few days. A small sample may mislead..
  - B: Accept the claim as untested and confirm it at release through the day-90 measure. Record the risk in the PRD.. Pros: No delay. The kill line is already defined.. Cons: The whole catalogue may be built for a need that does not exist. Fails the readiness rule unless the PM accepts the risk..
  - C: Make the PM confirm the claim at the prd gate from their own knowledge of pre-sales, with a written reason and no spike.. Pros: Fast. Matches the rule's "confirmed by the prd gate".. Cons: The reason is still an opinion, not a count. The evidence stays "assumed"..
- raiser: product-manager
- blocks: true
- kind: success
- answer: B — Accept the claim as untested and confirm it at release through the day-90 measure. Record the risk in the PRD.
- round: 1
- applies-to: 1

## Q4 of 4 — Should the usage log keep what people type into search?

- question: Should the usage log keep search text, given that pre-sales may type a client name and the product owner and app administrators can read the log?
- scenario: Requirement REQ-01 (search by text) lets any signed-in employee search by text. Pre-sales will often type a client name to check whether the company has worked for them. Requirement REQ-15 (usage event) and decision PDC-05 (who sees the usage log) keep that search text in the usage log, which the product owner and app administrators can read. Those two groups are outside the cleared tier. Decision PDC-12 (who maintains records) says no one outside the cleared tier sees a client name. So a client name typed into search would reach exactly the people PDC-12 excludes. Success measure (b) does not use search text.
- example: The usage log keeps, for each search or record open: the viewer's role, the event type, the filters applied, the project opened (for an open), and the time. It keeps no search text and no user identifier. The adoption report reads only role, event type and time.
- recommendation: A — The log needs no search text for either success measure, and A is the only option that keeps PDC-12 true as written. C leaks on any variant spelling of a client name.
- options:
  - A: Stop keeping search text. The log keeps role, event type, the filters used, the project opened and the time. Still no user id.. Pros: No client name reaches the product owner or administrators through the log. PDC-12 holds as written.. Cons: The product owner cannot see what pre-sales typed. This changes PDC-05..
  - B: Keep search text as it is and accept that the product owner and administrators may see a client name someone typed. Record it as an exposure and amend PDC-12.. Pros: Keeps every search term for demand insight. PDC-05 stands.. Cons: The "no one outside the cleared tier" rule gets an exception. Two more groups can see client names..
  - C: Keep search text, but replace any text that matches a client name or full-summary term with "[hidden]" before it is stored.. Pros: Most search text is kept. A matched client name does not reach the log.. Cons: Misspelled or partial names get through. The app must compare every search against hidden fields..
- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Stop keeping search text. The log keeps role, event type, the filters used, the project opened and the time. Still no user id.
- round: 1
- applies-to: 1

## Q5 of 5 — What may the reference list carry to name a project?

- question: Should the coverage reference list keep a project name column, given the only guard against a client name in it cannot work for projects that have no record yet?
- scenario: Decision PDC-07 (keep a reference list of client projects to count coverage) keeps a list of client projects from the last 5 years as the coverage denominator. It carries project key, project name, status and as-of date, "no client name". The product owner and app administrators can read the list, and both sit outside the cleared tier set by decision PDC-12 (who maintains records, and whether maintainers see client names). Requirement REQ-17 (load the reference list) rejects a row only if its project name contains "a client name of any record". But the list exists to count projects that do not have a complete record yet, and most of the 5-year backfill has no record at all. For those rows there is no client name to compare against, so a PMO export name like "Acme Bank payments revamp" passes straight through. The candidate states "no client name" in the data flows, in contract CTR-02 (reference-list load) and in PDC-07, but the enforcement cannot deliver it where it matters. The PRD cannot settle this alone, because it decides who sees client identity.
- example: "The reference list carries project key, status and as-of date for each client project active or closed in the last 5 years. It carries no project name and no client name. Delivery leadership keeps the key-to-name map outside the app. Rows without a key or with an unknown status are rejected and listed back by key."
- recommendation: A — It makes "no one outside the cleared tier sees a client name" true by construction rather than by a check that cannot see unrecorded projects. Coverage is a count, so it loses nothing the success measure needs. C keeps names but adds a second view and takes away a load right the PM did not ask to change.
- options:
  - A: Drop the project name from the list. It carries project key, status and as-of date only. Rejected rows are listed back by key.. Pros: No client name can enter the list. The "no client name" claim holds by construction. The coverage figure still works, since it needs only a count.. Cons: The product owner cannot see which projects are uncovered by name. Delivery leadership keeps the key-to-name map outside the app..
  - B: Keep the project name, checked only against names already in records. Record the residual leak as an exposure to the product owner and administrators.. Pros: No change to the candidate. The product owner sees readable project names.. Cons: A client name can still reach two groups PDC-12 excludes. PDC-12 needs an exception, and PDC-07's "no exposure" reason is false..
  - C: Keep the project name, but show it to delivery leadership only. The report, the product owner and administrators see the key only. Only delivery leadership loads the list.. Pros: Leadership can see which named projects lack records. The product owner and administrators never see a name.. Cons: Two views of one list to build. App administrators lose the load right (REQ-17, CTR-02)..
- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Drop the project name from the list. It carries project key, status and as-of date only. Rejected rows are listed back by key.
- round: 2
- applies-to: 1

## Q6 of 6 — Can a project key carry a client name?

- question: Should the PRD state that project keys are opaque identifiers with no client name, so the usage log and the reference list stay free of client identity?
- scenario: The usage log (requirement REQ-15, usage event) and the reference list (requirement REQ-17, load the reference list; contract CTR-02, reference-list load) store project keys, and the product owner and app administrators read both. The key is whatever the company directory and PMO records use (contract CTR-01, directory read, says the key on the record matches the directory's). Keys like "ACME-PAY-2023" are common practice, and the PRD never says Tarento's are not like that. If a key can carry a client name, the rule "no one outside the cleared tier sees a client name" (decision PDC-12, who maintains records), and the reasons behind decisions PDC-14 (no search text in the log) and PDC-15 (no project name in the list), would not hold. The PRD cannot settle this alone, because it decides who sees client identity.
- example: "ASM-06: Project keys are opaque identifiers assigned by the directory and PMO records. They carry no client name or client abbreviation. Confirmed by IT / directory admin and delivery leadership at the prd gate. If a key is found to carry a client name, the usage log and the reference list use an app-issued alias instead of the key, and delivery leadership keeps the key-to-alias map outside the app."
- recommendation: A — It costs one assumption that the prd gate can confirm with a quick look at existing keys, and it names its fallback (B) if the check fails. B adds build work for a risk that may not exist, and C undoes the guarantee you chose in Q1, Q4 and Q5.
- options:
  - A: Record an assumption (ASM-06): project keys are opaque identifiers with no client name. IT / directory admin and delivery leadership confirm it at the prd gate. If it is false, the default is the app-issued alias in B.. Pros: Cheap, and it matches how assumptions ASM-02 (client contracts) to ASM-05 (reference list exists) are handled. The exposure list and PDC-12 stay as written.. Cons: It depends on a fact about systems outside the app. Nothing in the app enforces it..
  - B: The app issues its own opaque alias per project. The usage log and the reference list store the alias, never the directory key. Delivery leadership holds the key-to-alias map outside the app.. Pros: "No client name" becomes true by construction, with no outside fact to rely on.. Cons: Adds a mapping step. The key matching in CTR-01 and the record's key constraint would change. More to build..
  - C: Accept that keys may carry a client name. Record it as an exposure to the product owner and administrators, and amend PDC-12 with an exception.. Pros: No new build or assumption. Keys stay readable in the report.. Cons: Two groups outside the cleared tier can see client names. This reopens what Q1, Q4 and Q5 closed..
- raiser: product-manager
- blocks: true
- kind: exposure
- answer: A — Record an assumption (ASM-06): project keys are opaque identifiers with no client name. IT / directory admin and delivery leadership confirm it at the prd gate. If it is false, the default is the app-issued alias in B.
- round: 4
- applies-to: 1

## Q7 of 8 — Round 5 is the cap: how does this loop end?

- question: Round 5 reached the cap with candidate 1 at handover yes and only R13 (seams match the catalogue) failing. Do you accept that risk and move on, extend, send it upstream, or stop?
- scenario: The loop runs at most 5 rounds. The facts now say "draft a rival", which would send it round again, so I may not loop silently. The only failing row, R13, will not clear by revising the PRD: the app repo is not in the catalogue, and that is open question OPQ-03 (which repo hosts the portfolio app), owned by the tech lead.
- example: "Readiness round 5 ended at the cap. Candidate 1 is handover yes, with R13 accepted as a risk: the portfolio app repo is not in the service catalogue (OPQ-03, tech lead), to be added before grounding. The PM accepted the risk and moves to the promote decision."
- recommendation: A — Only a non-material row is left, and the rule for that case is accept. The row cannot be fixed inside the PRD.
- options:
  - A: **Accept** — go on to promotion. R13 is recorded as an accepted risk: the app repo is not yet in the service catalogue.. Pros: Only a non-material row is left. The count fell 7 → 4 → 4 → 2 → 1, and a 6th round cannot fix R13.. Cons: The prd gate signer sees the R13 risk. The rival (n=2) is not drafted, and you must answer the promote question next..
  - B: **Extend** — one extra round, with a stated reason, to draft the rival and compare.. Pros: You get a second shape to compare, and the live-lookup rival removes a real data flow.. Cons: It spends a round on a row that stays failing. It can be used once only..
  - C: **Upstream** — reshape the outline with `/write-outline`.. Pros: It is the right path if you doubt the job itself (assumption ASM-01, the main claim, has no evidence).. Cons: It throws away five rounds of answers, and none of the failures came from the outline..
  - D: **Stop** — end with a reason.. Pros: It frees the team if the job is not worth building.. Cons: You have a handover-yes PRD, so stopping wastes it..
- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: A — Accept — go on to promotion. R13 is recorded as an accepted risk: the app repo is not yet in the service catalogue.
- round: 5
- applies-to: 1

## Q8 of 8 — Which candidate do you promote?

- question: Candidate 1 is the only candidate and is handover yes. Do you promote it, or send it back for revision?
- scenario: Round 5 ended with your accept (Q7). Promotion is your decision (`promote`), and `/write-prd` only carries it out. The red team found a rival shape (n=2: read the tier live from the directory, with no stored copy of roles or membership). Accepting at the cap means the rival is not drafted, so there is nothing to compare against.
- example: "Candidate 1 is promoted. Readiness ended at round 5 with handover yes. The accepted risk is R13: the portfolio app repo is not in the service catalogue (open question OPQ-03, tech lead). The PM weighed the rival of a live directory lookup and chose the stored directory copy for now."
- recommendation: A — The candidate passes every material row and you already accepted the one open risk. B only restarts a loop that has reached its cap.
- options:
  - A: **Promote candidate 1**. Pros: All 17 requirements, 4 data flows and 5 untrusted inputs hold against the prose, and the lint is clean. Six readiness answers are folded in.. Cons: The red-team rival is never tried. Assumption ASM-01 (the main claim) is untested, with the risk accepted in decision PDC-13. R13 stays open as an accepted risk..
  - B: **Neither — revise**. Pros: You could fold the live-directory idea into candidate 1.. Cons: Round 5 is the cap, and you already accepted at the cap. Another revise is another round, and you cannot extend again after an extension..
- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Promote candidate 1
- round: 5
- applies-to: 1
