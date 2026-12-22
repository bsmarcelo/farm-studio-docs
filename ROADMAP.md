# FarmStudio roadmap

Status as of 8 December 2026, checked against `master` of `farm-studio-api`.
Stories stay the source of business rules and acceptance criteria. This file
only sets the order, the PR slicing and the reviews.

Sizes: XS, S, M, L (from the story files).

## How each PR goes

1. Branch from an updated `master`: `feature/`, `bugfix/` or `chore/` plus the
   story ID.
2. Read the story, plan, and get the plan approved before coding.
3. Implement with tests. For a bug, add a test that fails before the fix.
4. Run `make build` and `make test`; add `make test-integration` for new
   handlers or repositories. Frontend: `pnpm lint`, `pnpm test`, `pnpm build`.
5. Run the reviewers listed for the PR, then `/codex:review --base master`.
   Where marked **adversarial**, also run `/codex:adversarial-review`.
6. Try the feature in the running app (`make aspire`).
7. Tick the story's criteria, update its status, and tick the box here.

Commit format and quality gates are in
[the implementation guide](stories/reproductive-indices/plans/guia-de-implementacao.md),
sections 3 and 4. Migrations merge one at a time.

## Wave 1 — Stop losing data

- [x] **1.1 Event and heat forms save for real** (S, frontend only)
  - Done: merged in PR #284.
  - Story: [live-data FE-UC-01](stories/live-data-rollout/FE-UC-01-events-live-data.md),
    only CA-03, CA-04, CA-06, and CA-05 for the animal's own history.
  - Branch: `bugfix/events-forms-not-saving`
  - The API and the `useCreateAnimalEvent` hook already exist.
  - CA-04 asks for the title "Cio observado". The repository rules require
    English for stored event titles, so use "Heat observed" and write the
    notes in English too. Notes are limited to 500 characters.
  - The event list stays mocked until 7.1, so a saved event shows on the
    animal profile, not yet on the Events page.
  - Reviewers: code.

## Wave 2 — Small fixes a farmer will notice

- [x] **2.1 Overdue births stay on the dashboard** (S + S)
  - Done: merged in PR #285.
  - Stories: [calving UC-05](stories/calving-date-estimation/UC-05-overdue-births-query.md),
    [FE-UC-04](stories/calving-date-estimation/FE-UC-04-overdue-births-indicator.md)
  - Branch: `bugfix/overdue-births`
  - Reviewers: security, code.
- [x] **2.2 Nitrogen alerts use the API levels** (S, frontend only)
  - Done: merged in PR #286.
  - Story: US-QA-05 in [the QA backlog](farmstudio-qa-user-stories.md)
  - Branch: `bugfix/us-qa-05-nitrogen-levels`
  - The screen colours at 60% and 30%; the API flags at 20% and 10%.
  - Reviewers: code.

## Wave 3 — Finish the indices screen

| Done | PR | Stories | Size | Needs | Reviewers |
|---|---|---|---|---|---|
| [x] | 3.1 | IND-17 overdue DG card | M | — | code |
| [x] | 3.2 | IND-16 cycle chart and table | L | — | code |
| [x] | 3.3 | IND-10 tenant and performance tests | L | — | security, code, **adversarial** |
| [x] | 3.4a | Show small samples marked "Low sample" (SDD D24) | M | — | code |
| [x] | 3.4b | IND-20 losses tab, IND-21 intervals tab | M + S | 3.4a | code |
| [x] | 3.4c-1 | IND-25 backend: count every registered service (SDD D25). Merged in PR #298. | L | 3.4a | code, **adversarial** |
| [x] | 3.4c-2 | IND-25 frontend: admissions notice, empty states, cycle marks, quality line. Merged in PR #300. | M | 3.4c-1 | code |
| [x] | 3.4d | Merged in PR #301. Fix KPI status chips overflowing the cards at 320 px: "Cannot be estimated" on days open overflows on a real phone; "Low sample" only overflowed in Storybook at 1200 px, so the narrow stories now run at a phone viewport (found in 3.4c-2, not caused by it); also hide the "C3*" chart tick labels from screen readers in the shared LineChart when it has no `pointButtons` | S | 3.4c-2 | code |
| [ ] | 3.5 | IND-19 segments tab (also: served females by method, parked from 3.4c) | L | — | code |
| [ ] | 3.6 | IND-22 accessibility and prototype check | M | 3.1, 3.2, 3.4b, 3.5 | code |
| [ ] | 3.7 | IND-23 validation with a real farm, Analytics tab move | M | 3.3, 3.4c-2, 3.6 | code |

3.1 done: merged in PR #287. 3.2 done: merged in PRs #288 and #289.
3.3 done: merged in PR #290.

Start looking for the farm for 3.7 during this wave. It depends on a person,
not on code. Before real data goes in, revisit the "empty database, no data
compatibility" decision of 14 October 2026.

## Wave 4 — Embryo transfer and IVF calves

- [ ] **4.0 Design RIP-28** with the `architect` agent. The guide requires an
  approved plan, including what happens to the standalone embryo transfer.
- [ ] **4.1 [RIP-28](stories/reproductive-indices/stories/RIP-28-associar-embriao-a-receptora-na-te.md)**,
  closing the rest of RIP-23 and RIP-29 (L, **migration**)
  - Reviewers: migration, DDD, security, code, **adversarial**.
  - Check every nested `EmbryoId` and `RecipientId` against the farm.
  - Embryo transfer events are never changed or deleted.
- [ ] **4.2 [RIP-30](stories/reproductive-indices/stories/RIP-30-cria-de-fiv-com-genetica-externa-e-grau-de-sangue.md)**
  IVF calf with external genetics (L, migration possible)
  - Reviewers: DDD, security, code.

## Wave 5 — Expected calving date at registration

- [ ] **5.1** [UC-03](stories/calving-date-estimation/UC-03-gestation-constant.md),
  [UC-01](stories/calving-date-estimation/UC-01-ai-registration-response.md),
  [UC-02](stories/calving-date-estimation/UC-02-controlled-mating-response.md)
  (XS + S + S, backend)
- [ ] **5.2** [FE-UC-01](stories/calving-date-estimation/FE-UC-01-insemination-confirmation-display.md)
  (S, frontend)

## Wave 6 — Dashboard and Analytics without fake data

- [ ] **6.0 Write the story.** The dashboard and the Analytics milk and herd
  tabs show hard-coded values. Decide what to show, hide or remove. Milk
  figures depend on wave 7.

## Wave 7 — Real events and milk

| Done | PR | Stories ([folder](stories/live-data-rollout/ROADMAP.md)) | Size | Needs |
|---|---|---|---|---|
| [ ] | 7.1 | UC-01 event feed, rest of FE-UC-01 | S + S | 1.1 |
| [ ] | 7.2 | UC-02 record milking session | S | — |
| [ ] | 7.3 | UC-03 milk summary, UC-04 production series | M + M | 7.2 |
| [ ] | 7.4 | FE-UC-02 milk page | M | 7.2, 7.3 |

Reviewers: security and code for the backend, code for the frontend.

## Not scheduled: needs a decision first

| Item | Question to answer |
|---|---|
| US-12 | Should cancelling or correcting a record return the straws to stock? |
| US-10 | Should a cross outside the table warn or block, and who can override? |
| US-15 | Is the inbreeding alert needed for the first release? |
| US-16 | Where would bull evaluation data come from? |
| US-14 | Is offline use required in the field? It is a large piece of work. |
| Farm map (live-data UC-05) | Needs design with the `architect` first. |

US items are in
[the MVP stories](farmstudio-mvp-user-stories-invest.md).

## Follow-ups from 1.1: stories still to write

Left out of `bugfix/events-forms-not-saving` on 6 December 2026.

| Item | Problem today | What it needs |
|---|---|---|
| Saved events missing from the Events page | The timeline and counts are still mock data. | Nothing new: covered by 7.1. |
| Searchable animal picker | Animal lists stop at 1,000, and load one request per 50 animals. | A picker backed by the API's search and paging (frontend). |
| Duplicate events on retry | If the response is lost after the server saved, retrying records the event twice. The client also sets no request timeout, so a form can stay open on a stalled connection. | Idempotent event creation (backend), then a timeout (frontend). |
| Reproduction forms hide on a failed refresh | Mating, insemination, OPU and ET forms can replace their fields with an error even when the list is already loaded. | The same fix the event and heat forms got (frontend). |
| Reproduction forms default to the UTC date | After 21:00 in Brazil they show tomorrow. | Default to the local date (frontend). |

## Follow-ups from 2.1: stories still to write

Found on `bugfix/overdue-births` on 6 December 2026.

| Item | Problem today | What it needs |
|---|---|---|
| Overdue count uses the UTC date | After 21:00 in Brazil a cow due today shows as 1 day overdue. | Decide which time zone defines "today" for a farm (backend). |
| No way to record a stillbirth on a pregnancy in the app | The API has the endpoint, but no screen calls it, and the birth screen's "stillborn" vitality is not saved. The cow stays overdue. | A stillbirth action that calls the endpoint (frontend). |
| A calving record leaves the pregnancy open | Recording one on the animal profile does not close an open pregnancy, so the cow stays overdue. | Decide whether to block it or point to the birth screen. |

## Working in parallel

Keep one story at a time for waves 1 and 2 and the first story of wave 3.
After that, if the second AI is catching real problems, let Claude and Codex
take separate stories in separate git worktrees and review each other. Pair a
backend story with a frontend one, and never run two migrations at once.

## Follow-ups from UXF-18: stories still to write

Found on `bugfix/UXF-18-impossible-data` on 21 December 2026.

| Item | Problem today | What it needs |
|---|---|---|
| Edit an animal's breed (UXF-33) | The edit screen and `UpdateAnimal` cannot change the breed. Since UXF-18, genealogy or blood that contradicts the stored breed is refused, so a wrong breed cannot be corrected. | Breed in the edit screen and `UpdateAnimal`, revalidated with the UXF-18 rules; decide which changes are allowed (backend and frontend). |
| Retire with a date before a recorded service | Retiring an animal on a date earlier than a service already recorded is accepted. | Refuse it, like the birth-date check (backend). |
| Calving record needs more than 24 months, genealogy about 20.5 | The calving record and the calf registration disagree on the dam's minimum age. | Decide one rule (backend). |
| Orphan external parents | The add-animal screen creates external parents before the calf. A refused calf leaves them behind, more likely since UXF-18. | Create parents and calf in one request (backend and frontend). |
| Checks not covered | Grandparent ages, OPU donor age and date, a dam that left the herd before the calf was born, and protocols created with an underage animal (refused only at the service step). | One story per rule, after confirming each with the specialist. |
| Records saved before the rules | Old impossible records stay editable and nothing was cleaned. | A report of the records that break the new rules, then a decision on each (backend). |
