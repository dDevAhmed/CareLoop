# CareLoop

**A closed-loop screening-to-care coordination prototype**

CareLoop explores how screening programmes can move beyond simply notifying people of abnormal results. It models the follow-up journey—from result notification and acknowledgement through referral, appointment attendance, diagnostic disposition, and documented closure—while making overdue cases, barriers, and next actions visible to care teams.

Built as a prototype for the **Future Health Digital Innovation Challenge (Abu Dhabi)**.

> **Prototype and safety notice**
> CareLoop is an innovation demonstrator, not a clinically approved product. It is not intended for diagnosis, autonomous triage, treatment decisions, or real patient care. Its included patient records and case timelines are synthetic; do not enter real patient information. Regulatory clearance and production integrations have not been established. See [Limitations](docs/LIMITATIONS.md).

## Why CareLoop?

A message sent is not necessarily received, understood, or acted on. A referral created is not necessarily accepted, attended, or resolved. CareLoop models those gaps as an explicit workflow, with named ownership, escalation, barrier logging, and evidence required before a case is considered closed.

## What the prototype includes

- **Closed-loop case workflow:** Explicit states and controlled transitions from result issuance through clinical resolution.
- **Case ownership and audit events:** Transitions require an actor/role and create append-only case events.
- **Closure safeguards:** A case cannot be marked closed simply because notification, referral, or appointment booking occurred. Clinical resolution or an authorized alternative closure path is required.
- **SLA and urgency tracking:** Jurisdiction-specific working-day calendars and deadlines, overdue detection, and critical-case escalation.
- **Outreach escalation:** A modeled multi-step outreach ladder with contact outcomes and barrier tracking (such as transport, cost, anxiety, or communication difficulties).
- **Navigator and clinician workspaces:** Prioritized work queues and follow-up actions.
- **Referral coordination:** Tracks referral acceptance, appointments, attendance, and reassignment scenarios.
- **Health-equity analytics:** Follow-up metrics, attrition stages, barrier summaries, and demographic gap views with small-group suppression.
- **Synthetic cohort and simulation:** Reproducible sample cases and scenario projections for demo and evaluation purposes.
- **Bilingual interface concepts:** English and Arabic language support, including RTL layout, with a comprehension-check workflow.
- **Human-reviewed message drafts:** A local deterministic mock AI provider produces draft outreach messages. The prototype does not call an external AI service; drafts remain in an approval workflow.
- **FHIR R4-style representations:** Demonstration endpoints for workflow resources such as `Task`, `ServiceRequest`, `Appointment`, and `Communication`. These are not production EHR/HIE integrations.

## How the workflow works

```mermaid
flowchart TD
    A[Screening result imported] --> B[Notify patient]
    B --> C{Acknowledged and understood?}
    C -- No --> D[Outreach and barrier tracking]
    D --> C
    C -- Yes --> E[Confirmatory test / referral]
    E --> F[Referral accepted]
    F --> G[Appointment booked]
    G --> H[Attendance recorded]
    H --> I[Diagnostic disposition documented]
    I --> J[Treatment or surveillance plan]
    J --> K[Case closure]
    D --> L[Escalation to care team]
    L --> E
```

The state machine enforces the documented transition rules. Cases may also follow explicitly authorized alternative closure paths, with a recorded authorizer, reason, and note. Automated agents do not close cases or make clinical decisions.

## Architecture at a glance

| Area | Responsibility |
|---|---|
| State machine | Validates allowed milestones and closure preconditions |
| SLA engine | Calculates due dates, urgency, and working-day deadlines using the active pack |
| Outreach engine | Selects follow-up actions, records contact outcomes, and tracks barriers |
| Metrics engine | Calculates completion rates, time-to-resolution statistics, attrition, and equity summaries |
| Audit chain | Creates SHA-256-linked entries and verifies chain integrity |
| AI provider | Local deterministic mock for draft messages, with human review |
| FHIR converter | Maps workflow data into FHIR R4-style demonstration resources |
| CSV importer | Validates batch data and reports duplicate/invalid rows |

The core engine is designed to avoid embedding jurisdiction-specific rules. Runtime **Jurisdiction Packs** supply pathway targets, calendars, language settings, and demographic dimensions.

### Included jurisdiction packs

- **Abu Dhabi:** Screening pathways, target timelines, Arabic/English, and a Monday–Friday working calendar.
- **WHO reference:** Reference pathways and international benchmark values.
- **Low-resource setting:** Configurable community pathways and a Sunday-only weekend rule.

Rules carry verification status. A pack's inclusion is not a claim that every rule has been independently verified or approved for clinical use.

## Technology

- Next.js 15 · React 19 · TypeScript
- Prisma 5 · SQLite/demo data store
- Vitest
- Tailwind CSS
- Zod

## Getting started

### Requirements

- Node.js 20 or newer
- npm 10 or newer

### Install

```bash
npm ci
```

### Reset the demo dataset

```bash
npm run demo:reset
``

This restores the deterministic local demo baseline.

### Run the tests

```bash
npm test
```

### Type-check and build

```bash
npx tsc --noEmit
npm run build
```

### Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Repository guide

- `src/engine/` — domain engines (state transitions, SLAs, outreach, metrics, audit chain, AI mock, FHIR conversion, CSV import)
- `src/packs/` — jurisdiction packs and pack validation
- `src/scripts/` — deterministic seed and demo reset scripts
- `src/tests/` — integration, safety, and phase tests
- `docs/` — architecture, state model, data assumptions, evidence references, limitations, safety, demo script, simulation, and pilot roadmap

Start with:
- [Architecture](docs/ARCHITECTURE.md)
- [Case state model](docs/CASE_STATE_MODEL.md)
- [Safety and escalation](docs/SAFETY_AND_ESCALATION.md)
- [Responsible AI](docs/RESPONSIBLE_AI.md)
- [Data and assumptions](docs/DATA_AND_ASSUMPTIONS_DECLARATION.md)
- [Data sources](docs/DATA_SOURCES.md)
- [Limitations](docs/LIMITATIONS.md)
- [Demo script](docs/DEMO_SCRIPT.md)
- [Simulation report](docs/SIMULATION_REPORT.md)
- [Pilot roadmap](docs/PILOT_PATH.md)

## Safety, privacy, and limitations

- **Synthetic data only:** Included records are generated for demonstration and testing. No real patient data should be used.
- **No clinical authorization:** The platform has not been approved or cleared as a medical device or clinical service.
- **Human oversight:** Draft outreach messages require human review; AI is not permitted to close cases or determine diagnoses.
- **Simulated integrations:** External messaging, identity, and health-information-exchange integrations are not production-connected.
- **Evidence and simulations:** Published studies and modeled assumptions are not evidence that CareLoop itself improves patient outcomes. Simulation outputs are projections under stated assumptions—not clinical results.
- **Small-group privacy:** Analytics suppress small demographic groups to reduce privacy risk.

Read [Limitations](docs/LIMITATIONS.md) and [Data & Assumptions](docs/DATA_AND_ASSUMPTIONS_DECLARATION.md) before using or presenting the prototype.

## Project status

CareLoop is a challenge prototype and engineering exploration. It demonstrates a workflow and safety-oriented architecture; production deployment would require clinical, regulatory, security, privacy, interoperability, and operational validation, plus real integration and infrastructure work.

## License

See [LICENSES.md](LICENSES.md) for licensing and third-party notices.
