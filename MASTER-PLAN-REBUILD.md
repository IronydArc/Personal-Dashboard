# Personal Dashboard — Master Plan Rebuild

**Status:** Review draft — do not implement until the owner has checked the open questions and verified application requirements.  
**Draft date:** 2 December 2026  
**Purpose:** Replace the dashboard's stale, fragmented plans with one maintainable roadmap connecting career/freelancing, Erasmus preparation, Chinese-language familiarity, and the Learning Guide.

## 1. What this draft is based on

### Confirmed by the owner

- The dashboard should become the master plan for:
  1. Career and freelancing, including portfolio/projects and job hunting.
  2. Studying abroad, with Erasmus as the priority and a China language-program application also attempted.
- For the current application cycle, the intent is to try both paths without IELTS or HSK certificates.
- Ask the target Erasmus programme(s) for an English-test exemption based on UoPeople being English-taught. Do not book IELTS or HSK now.
- Expected UoPeople degree completion: February 2027. The owner reports 117 credits and says they are 3 credits away; verify the exact graduation requirement and status with UoPeople.
- Available capacity for the next three months is approximately 40 hours per week across the competing priorities. The owner expects more availability afterwards, but has not specified a number.
- Chinese is for familiarity and preparation, not currently an HSK exam target.
- The Learning Guide is the main learning reference, especially its Data, Automation & AI, Backend, DevOps, and mathematics material.

### Existing dashboard facts to re-check, not carry forward as truth

- The dashboard's plan content is hardcoded in `Personal-Dashboard/index.html`; it is not loaded from a separate plan data file.
- Completion state is stored in this browser's `localStorage` under `strategy-dashboard-checks`. Other keys include `pf-gate` and `pf-track`. The checked state is therefore browser/device-specific and should be backed up before changing task identifiers.
- The existing dashboard contains dates and claims tied to July 2026, an EMAI 2027-intake application, a 2028 reapplication, an HSK target, and an IELTS booking/sitting. Those are stale or conflict with the owner's updated direction.
- The dashboard currently centers Erasmus Mundus AI (EMAI), but the owner has not reconfirmed that EMAI is the only or primary target programme.
- The Learning Guide has 165 chapters, 145 published and 20 stubs according to its current manifest. It is a learning resource, not automatically accredited coursework or ECTS credit.

## 2. Proposed master-plan strategy

### Priority order

1. **Protect this application cycle:** establish actual programme requirements and deadlines immediately. Attempt applications without exam certificates only where the programme explicitly permits it, or confirms how pending evidence/exemption requests are handled.
2. **Build career evidence that compounds:** prioritize freelance-ready, demonstrable work in data, AI, and automation. Select a small number of substantial outcomes rather than carrying forward every legacy project.
3. **Strengthen Erasmus readiness:** degree completion, transcript/eligibility audit, programme-specific requirements, evidence of relevant work, and application materials. Do not claim that self-study or a portfolio satisfies formal academic-credit requirements unless the programme confirms this in writing.
4. **Keep China open without making it the study focus:** attempt the current language-program application if requirements and deadlines allow. Learn Chinese steadily for familiarity; do not make HSK preparation or an exam a commitment.
5. **Use the Learning Guide selectively:** follow a project-led path rather than completing all ten tracks before building anything.

### Proposed dashboard categories

Replace the separate, overlapping “Study Abroad”, “Portfolio Building”, and “Programming” plans with these linked workstreams:

1. **Career & Freelancing — primary career workstream**
   - Service direction and target-client/problem definition.
   - Freelance pipeline: offer, proof, outreach/proposals, follow-up, delivery, testimonials/case studies.
   - Portfolio projects chosen to demonstrate useful data/AI/automation work.
   - Job/contract search as a related option; freelance delivery is the stated first priority.
2. **Erasmus Applications — primary study-abroad route**
   - Programme shortlist and current-cycle deadlines.
   - Formal eligibility/ECTS audit and written clarifications.
   - English-test exemption requests and alternative evidence.
   - Application documents, recommendations, submission, and next-cycle decision.
3. **China Language Programme — parallel, conditional application**
   - Confirm current-cycle route, institution, application deadline, and whether HSK is mandatory or may be pending/waived.
   - Prepare application materials only after requirements are verified.
   - Chinese familiarity routine, without HSK exam milestones.
4. **UoPeople Degree & Academic Record — shared dependency**
   - Confirm remaining credits, course completion, graduation date, transcript availability, and credential documents.
   - Maintain academic progress and assemble records needed by applications.
5. **Learning Guide — shared skills roadmap**
   - Data/AI and automation skills linked to specific career or Erasmus evidence outcomes.
   - Track prerequisites, study sessions, and finished artifacts; avoid treating reading completion alone as a career or admissions result.

The Home screen should show the next verified deadline, the few current actions across all workstreams, degree status, and a short weekly review—not a long list of expired monthly tasks.

## 3. Timeline proposal

Dates below are planning windows based on the current date and the owner's stated constraints. **They are not scholarship or admissions deadlines.** Replace every application date with the programme's published date or a written confirmation.

### Phase 0 — Revalidate and protect the current cycle
**2–8 December 2026**

- Confirm whether the intended Erasmus target is EMAI, other Erasmus Mundus programmes, or both; retrieve each programme's official current-cycle deadline and requirements.
- Ask each target Erasmus programme whether it accepts UoPeople English-medium evidence in place of IELTS/TOEFL, what evidence it requires, and whether an exemption decision can arrive after submission.
- Contact UoPeople for an official English-medium instruction letter or other acceptable proof. This is supporting evidence, not an assumed waiver.
- Confirm China language-program options, application route, official deadline, HSK requirement, and whether an application without an HSK certificate can be submitted or completed later.
- Confirm UoPeople's remaining degree requirements and February 2027 completion expectation.
- Export/back up dashboard checklist state before modifying tasks. Record counts and preserve completed items only when their meaning remains the same.
- Mark old dashboard deadlines and exam tasks as **expired / needs review**, not done.

**Exit condition:** A dated, source-linked requirements sheet for each target programme and a confirmed degree-completion path.

### Phase 1 — Current-cycle applications, if eligible
**9 December 2026–January 2027, or the verified programme deadlines**

- Prepare a reusable application folder: current CV, transcript, degree-status evidence, recommendation requests, project evidence, and programme-specific statements.
- Submit an Erasmus application for the current cycle only if the verified deadline and requirements make submission viable. If an English certificate is absent, proceed only under that programme's documented rule or written guidance.
- Submit a China language-program application only if the verified route allows the current application without an HSK certificate, or gives an acceptable later-submission/waiver route. Do not infer this from a different scholarship or university.
- Track each application as **not started / preparing / submitted / awaiting decision / not proceeding**, with evidence and date.
- Keep Chinese familiarization light and sustainable; no HSK target, registration, or exam task.

**Exit condition:** Applications submitted where permitted, or a recorded reason and next-cycle decision for each route.

### Phase 2 — Degree completion and compounding career evidence
**December 2026–February 2027**

- Complete the reported remaining UoPeople credits and confirm February graduation expectations with the university.
- Obtain official transcripts and degree/completion documentation as soon as available.
- Choose **one primary portfolio project** that can produce a real, reviewable outcome for both freelance credibility and the Erasmus application narrative. Possible directions to validate:
  - a data analysis/decision-support case study, using only data cleared for public use; or
  - an n8n/API automation with measurable time or reliability improvement; or
  - a small applied AI/data product with a transparent evaluation, documented limits, and a usable demo.
- Treat the options above as candidates, not commitments. Select based on available data, client demand, feasibility, and relevance to chosen Erasmus programmes.
- Create a freelance offer around the chosen skill/outcome. Build a repeatable prospecting and follow-up routine; do not make unverified promises about client numbers or income.
- Request written permission before publishing any Yever work, client information, or derived data. If permission is unavailable, use a neutral/public dataset instead.

**Exit condition:** Degree requirements are on track or a blocker is documented; one portfolio artifact is published or has a defined, testable delivery milestone; freelance offer and outreach materials are ready.

### Phase 3 — Review results and re-plan
**February–March 2027**

- Record outcomes for both current-cycle applications when officially available; do not assume a result date.
- If an offer is received, make the decision against actual funding, eligibility, visa, start-date, and degree conditions.
- If both applications are unsuccessful or not viable, set Erasmus as the primary next-cycle route and keep China as a parallel option, as the owner requested.
- For the next Erasmus cycle, work backward from each confirmed deadline. Prioritize academic eligibility, relevant project evidence, recommendations, English-exemption response, and programme-specific application quality.
- Reassess weekly capacity after the first three-month period. Do not encode a higher number until the owner confirms it.

**Exit condition:** A next-cycle plan with verified dates, a clear Erasmus-first order, and any China application work explicitly bounded so it does not displace Erasmus preparation.

### Phase 4 — Next verified application cycle
**Dates: set only after programme calendars are confirmed**

- Maintain an Erasmus-first application calendar and evidence checklist.
- Continue the strongest career project or replace it only when evidence shows a better fit.
- Attempt China applications in parallel only where the requirements and timing are compatible with the priority order.
- Make IELTS/TOEFL or HSK an action only if a target programme requires it, an exemption is denied/unavailable, and the owner chooses to sit the exam.

## 4. Learning Guide alignment

Use the guide as a just-in-time curriculum, with each learning block attached to a work or application outcome:

| Need | Learning Guide areas to use | Evidence/outcome |
|---|---|---|
| Data handling and analysis | `05-data/`, relevant `02-math/`, and foundations as needed | A reproducible analysis with a clear question, data provenance, method, limitations, and decision-oriented result |
| Applied AI / ML | `07-automation-ai/`, relevant math, and data chapters | A small evaluated AI/data project with baseline, test cases, measured results, and honest limitations |
| Automation and integration | `07-automation-ai/`, `04-backend/`, `06-devops/` as needed | A reliable workflow/API integration with logs, retries, clear permissions, and a demonstrated user benefit |
| Professional delivery | `00-orientation/`, `01-foundations/`, frontend/backend/testing/DevOps chapters as required by the project | Clean repository, reproducible setup, tests, documentation, accessible demo, and deployment where useful |
| Erasmus academic fit | `ROADMAP.md`, relevant math/data/AI chapters | Learning evidence and project context; **not a substitute for accredited credits unless the programme confirms recognition** |

Recommended learning rule: select a project first, then study its prerequisites; avoid trying to finish all published chapters before publishing useful work. Stubs are upcoming content, not blockers to starting a project.

## 5. Proposed dashboard task design

Use outcome-focused phases and short, verifiable tasks. Examples to adapt after the owner validates requirements:

### Erasmus Applications

- Confirm target programme(s) and official current-cycle deadline.
- Request English-medium instruction evidence from UoPeople.
- Send exemption question to each Erasmus programme; save replies and evidence requirements.
- Map transcript/course descriptions against each programme's academic eligibility criteria.
- Confirm which requirements are hard gates and which allow later evidence or committee review.
- Prepare and submit current-cycle application if eligible.
- Record outcome and next-cycle action.

### China Language Programme

- Select the exact current-cycle scholarship/programme route to investigate.
- Confirm deadline, application channel, HSK requirement, and pending-certificate rules from official sources.
- Apply this cycle only if the verified rules permit the owner's current evidence.
- Maintain Chinese familiarity as a separate, non-exam study habit.

### Career & Freelancing

- Choose one service/problem area informed by actual client demand and existing strengths.
- Select one flagship project with a finished artifact and measurable result.
- Clear data/IP/permission before publishing.
- Publish a case study and reproducible repository/demo.
- Prepare a concise service offer and outreach materials.
- Track prospects, follow-ups, conversations, proposals, and delivered work without inventing target counts.

### Degree & Learning

- Confirm the final UoPeople credit/course requirements and graduation date.
- Obtain current transcript and course descriptions for applications.
- Use the Learning Guide to study only the skills required for the selected project/application evidence.
- Link study sessions from the Study Tracker to the applicable project or workstream where practical; do not duplicate time records manually.

## 6. Time and review rules

- For **2 December 2026–2 March 2027**, treat approximately **40 hours per week as the total available capacity** across degree work, applications, career/freelancing, Learning Guide study, and Chinese.
- Do not assign all 40 hours to the dashboard's listed projects. First record fixed commitments and deadlines, then allocate remaining hours in a weekly review.
- Use the Study Tracker for actual time spent; the dashboard should hold goals, deliverables, and deadlines rather than a second manually maintained time log.
- After 2 March 2027, revisit capacity with the owner. “More available” is not a numeric allocation.
- Review the plan weekly: completed outcomes, next actions, blockers, deadline changes, and whether a project still serves both career and Erasmus priorities.

## 7. Data safety and eventual implementation notes

- This file is a proposal only. Do not change the live dashboard or deploy a new plan from it until the owner edits and approves the content.
- Before any implementation, export and preserve the existing `strategy-dashboard-checks` value and relevant portfolio state. The live plan definitions are separate from this browser-only completion data.
- Create new stable task IDs. Preserve an old completed check only if the new task represents the same outcome; do not mark a changed or expired task complete just because its old checkbox was checked.
- Prefer explicit statuses (`active`, `needs verification`, `waiting`, `completed`, `deferred`, `archived`) over implied progress from calendar position.
- Store source URLs and a checked-on date for programme requirements. Treat deadlines and test policies as cycle-specific.
- Keep the dashboard's plan content separate from presentation in a later rebuild, so dates and task lists can be maintained without editing a large HTML file.

## 8. Owner review checklist

Please edit or confirm these before implementation:

- [ ] Is EMAI still the primary Erasmus target, or should the plan cover a broader shortlist of Erasmus Mundus Data/AI programmes?
- [ ] Which exact China language programme/scholarship route should be attempted this cycle?
- [ ] What do the target Erasmus programmes and UoPeople say about an English-medium exemption and submitting without an IELTS/TOEFL certificate?
- [ ] What do the China programme(s) say about submitting without an HSK certificate?
- [ ] Is February 2027 still the expected degree completion date, and what exact credits/courses remain?
- [ ] Which candidate project best serves both real freelance demand and the Erasmus narrative?
- [ ] Are there fixed weekly commitments within the approximately 40-hour total for the next three months that must be protected?
- [ ] After the first three months, what weekly capacity should be used in the roadmap?

---

**Review rule:** Any requirement, date, or eligibility statement not explicitly confirmed by the owner or a current official programme source stays marked for verification. This document intentionally does not promise that either application will accept missing test certificates.
