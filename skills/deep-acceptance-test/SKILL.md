---
name: deep-acceptance-test
description: "Plan and execute evidence-based software acceptance and release readiness checks across requirements, design, code, SQL, API/OpenAPI, user workflows, and operational quality. Use for deep acceptance, end-to-end validation, multi-round release verification, or a cross-layer quality assessment. Produce dated reports with traceable results and severity-ranked findings."
---

# Deep Acceptance Testing

Evaluate a specific build against the project's acceptance criteria. Trace critical workflows from their actual entry points through handoffs to observable outcomes. Produce a dated, reproducible evidence package for each execution round. Write reports in the user's preferred language.

For a planning or evidence-only request, deliver the requested checklist, test selection, or assessment. Label planned work, existing evidence, and gaps. Follow the full workflow when the user requests execution.

## Establish scope and expectations

- Read project instructions, decision records, and release notes. Start from the requested version, pull request, module, workflow, or environment. For a release, map modules, entry points, dependencies, and core workflows. For a change, follow the diff into callers, storage, asynchronous consumers, and legacy data. Record the build or commit, environment, relevant flags, dependencies, and coverage boundaries.
- Use the same version of the requirements, designs, decision records, contracts, state machines, data dictionary, SLOs, and release gates. Trace requirements to pages, operations, or states, then to cases and evidence. Retain existing project identifiers. Record conflicts and missing expectations, and proceed with independently verifiable checks. Derive expected results from requirements, contracts, invariants, or independent calculations.
- Identify supported roles, platforms, test accounts, database dialects, and actual or simulated dependencies. Prefer existing test targets, resettable environments, and synthetic data. Verify where test commands connect and what they change. Run load tests, migration drills, and failure simulation in authorized, isolated environments. Treat live charges, notifications, customer data, and production configuration as scope boundaries.

## Sequence the work

1. **Write the core acceptance checklist.** Register requirements, roles, workflow entry points, handoffs, end states, and release gates as acceptance criteria (`AC`). Capture success, critical failures, side effects, evidence, and whether each criterion is mandatory. Check applicability of A1–A8 and select full coverage, incremental regression, defect retesting, or final acceptance for this round. Save the checklist before expanding test cases. [Risk patterns](references/risk-patterns.md) · [Release and regression scope](references/release-regression.md)
2. **Write detailed test cases.** Give each case (`TC`) independently executable prerequisites, data, steps, expected outcomes, evidence, cleanup, and priority. Select smoke, regression, and automated runs from one case library. Convert findings from parallel reviews into acceptance criteria or cases where relevant. [Test design](references/test-design.md)
3. **Build and debug test scripts.** Reuse the project framework and create fixtures, setup instructions, and a run manifest. Verify test discovery and case mapping, then run representative cases. Introduce a controlled business discrepancy in an isolated fixture to prove the intended assertion fails. Restore the fixture and rerun. Record manual cases and their procedure. [Automation and execution](references/automation.md)
4. **Execute the round.** Run smoke checks first, followed by the selected unit, integration, contract, device, browser, and operational checks and release gates. Give every selected case a result or a gap. Run core workflows through the actual user entry points and planned dependencies. If an environment or dependency is unavailable, record what it affects and continue other verified layers.
5. **Adjudicate and report.** Verify suspected defects against the expected behavior and evidence. Group confirmed findings by cause and record the search scope. Archive the checklist, cases, scripts, specialist reports, coverage, and outcomes. Summarize what remains to retest against the final release candidate. [Reporting](references/reporting.md)

After fixing the build and initial scope, code, SQL, API/OpenAPI, and design reviews may proceed in parallel with case design. Use the same baseline and separate work products. Isolate writes, accounts, objects, build outputs, and performance resources, or schedule conflicting work sequentially. The lead reviewer reconciles findings before the execution scope is finalized. Add targeted retests when new evidence changes that scope.

## Select review references

| Review area | Reference |
| --- | --- |
| Requirements, terminology, usability, and user workflows | [Design and end-to-end testing](references/design-e2e.md) |
| Code, architecture, reuse, dependencies, and data integrity | [Code and SQL](references/code-data.md) |
| API and OpenAPI contracts and defensive controls | [API and defensive security](references/api-security.md) |
| Performance, reliability, observability, and gates | [Operational quality](references/operational-quality.md) |
| Stable release, GA, or production readiness | [Production readiness](references/production-readiness.md) |

## Close the round

Reconcile `AC` → `TC` → run or manual result → evidence → defect. Verify counts, candidate build, and links. For release acceptance, confirm that mandatory gates and real core workflows pass on the final candidate, required defects are resolved, and remaining conclusions have current evidence. Halt affected tests when the environment is contaminated, an unexpected side effect occurs, or a stop threshold is reached. Make fixes or release changes within the scope the user authorizes.
