# Test strategy: UniPlace acceptance testing

Author: Abdulrahman Al-Mutawah (60102286). Version 1, 11/29/2026.

## Risks and scope

| ID | Risk | Requirements | Likelihood | Impact | Priority |
|---|---|---|---|---|---|
| R1 | A user sees or changes someone else's data | USR-05, SEC-05 | Medium | High | High |
| R2 | Ineligible students can apply, or eligible ones are refused | APP-04, STU-04, REL-01 | High | High | High |
| R3 | Forbidden state changes or duplicate applications | APP-03, APP-05, APP-06 | High | High | High |
| R4 | Seats are over-filled or offers expire wrongly | OFF-02 to OFF-04 | Medium | High | High |
| R5 | Allowance is calculated wrongly | OFF-05, OFF-07 | High | High | High |
| R6 | Interviews overlap or fall outside allowed times | INT-02, INT-03 | High | Medium | High |
| R7 | Portal and Engine disagree (fields, time zones, failures) | APP-09, INT-05, REL-01 | High | High | High |
| R8 | Weak login, session or input protection | USR-02 to USR-04, SEC-02 to SEC-07 | Medium | High | High |
| R9 | AI Assistant leaks data, is manipulated or blocks applying | AI-03 to AI-06 | Medium | Medium | Medium |
| R10 | Slow pages with many records or users | PERF-01 to PERF-05 | Medium | Medium | Medium |
| R11 | Wrong reports, dashboard or notifications | ADM-02, ADM-04, NOT-01 | Medium | Low | Low |
| R12 | Confusing messages or browser differences | USA-01 to USA-08, COMP-01 | Medium | Low | Low |

Project risks: one tester, about two days of effort, a daily AI request limit, and demo data that depends on the first start date.

**In depth:** the three primary modules and their links to the Engine.
**Targeted checks:** access control, AI Assistant, one or two performance checks.
**Exploratory only:** reports, notifications, usability.
**Out of scope:** the full 50-user load test (PERF-03) and testing across all browsers and operating systems (COMP-01), because of time.

## Primary modules and why

| Module | Why | Risks |
|---|---|---|
| Applications (APP) | Core workflow, many states, eligibility and ranking depend on the Engine | R2, R3, R7 |
| Offers and allowance (OFF) | Money, deadlines and limited seats | R4, R5 |
| Interviews (INT) | Time and date boundaries, overlap rules, Engine validation | R6, R7 |

USR was considered as a primary module. It gets targeted checks instead, because the three above form the main business flow.

## Test levels, techniques and tools

| Level | Technique | Tool | Why |
|---|---|---|---|
| Unit (Portal) | White-box: statement and branch coverage | JUnit 5 | The repository already uses them |
| Integration (Portal) | White-box: state changes and Engine failure paths | Spring Boot Test | Checks services, database and Engine client together |
| API (Engine) | Black-box: equivalence partitioning, boundary values, decision tables | Postman | No source code; requests are repeatable. |
| System (screens) | State transition and exploratory testing | Manual, in a browser | Faster than automating screens in the time available |
| Non-functional | Access control checks, response time with generated data | Browser, Postman | Covers the main non-functional risks at low cost |

**Test case IDs:** TC-APP-001, TC-OFF-001, TC-INT-001. Each links to a requirement ID.

**Entry:** both parts run and the demo data is reset.
**Exit:** at least 10 test cases per primary module executed, automated tests run at two or more levels, and every defect reproduced after a reset.

**Defects:** one GitHub issue each, using the issue template, with category, severity and priority labels, an assignee and evidence.

## Team organisation and Git workflow

I am working alone, so I hold every role: planning, design, execution and reporting.

- One branch per task, for example `test/app-cases` or `test/engine-api`.
- One pull request per branch, merged after I review the diff against a checklist: traced to a requirement, runs from a fresh clone, no keys or `portal/data` committed.
- GitHub Actions runs the Portal tests on every push. A failing test that exposes a defect is linked to its issue.
- Limitation: there is no independent reviewer.

**AI tools:** used to understand the system and to draft and check work. Every use I keep is recorded in `docs/ai-usage-log.md`, and I reproduce every defect myself.

## Changes along the way

| Date | What changed | Why |
|---|---|---|
| | | |
