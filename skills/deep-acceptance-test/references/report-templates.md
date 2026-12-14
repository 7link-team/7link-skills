# Report Templates

Use these templates for every round. Write headings and prose in the report language. Keep IDs, status codes, severity codes, and field keys exactly as they appear here, so reports can be compared and parsed across rounds. Replace each `<...>` placeholder. Do not delete a required field. If a field does not apply, write `N/A` and the reason.

## Identifiers

| Kind | Format | Rule |
| --- | --- | --- |
| Acceptance criterion | `AC-001` | Stable across rounds. Never renumber |
| Module code | `AUTH`, `NOTIFY`, `BOARD`, … | 2–8 uppercase letters, defined in the `04-test-cases.md` index |
| Test case | `TC-<MODULE>-001` | Stable across rounds. Retired cases keep their ID with status `N/A` and a reason |
| Defect | `DEF-001` | Stable across rounds and retests |
| Gate | `GATE-01` | One per project check or suite run |

## Case granularity

- **One case verifies one behavior and has one decisive expected outcome.** Cover a positive path, a rejection, and a boundary as separate cases.
- **A suite or gate run is not a case.** Record `cargo test`, `npm test`, builds, and linters as gates in `05-execution.md`. When an automated test proves a specific behavior, write that behavior as a case and cite the test identifier, such as `path::test_name` or `file › describe › it`.
- **An automated case still lists its steps.** Write the scenario the script performs and the assertions it checks. "Run `script.mjs`" alone is not a case.
- **A data-driven case gets one result line per data row.**
- **Minimum set for each mandatory `AC`:**
  - The main success path
  - Each documented rejection or failure
  - Input boundaries from [Test design](test-design.md)
  - A permission-negative case when there is more than one identity
  - Interruption or retry cases where `A1`, `A3`, or `A6` applies

  The case count follows from the inventory. Do not set a target count.
- **Status is one of `PASS`, `FAIL`, `BLOCKED`, `NOT_RUN`, `SKIPPED`, or `N/A`.** There is no `PARTIAL`. Split a partly verified case into cases that each have one status. Reused evidence is recorded in the `Provenance` field, not as a status.

## `04-test-cases.md`: case index

```markdown
# 04 Test cases

## Modules

| Code | Module | File | Cases | P0 | P1 | P2 | PASS | FAIL | BLOCKED | NOT_RUN | SKIPPED | N/A |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AUTH | <module name> | [cases/01-auth.md](cases/01-auth.md) | <n> | … |
| **Total** | | | <n> | … |

## AC → TC trace

| AC | Mandatory | Cases | Status rollup |
| --- | --- | --- | --- |
| AC-001 | Yes | TC-AUTH-001, TC-AUTH-002 | PASS |

Mandatory ACs without cases: <none, or a list with reasons>.
```

## `cases/<NN>-<module>.md`: full test cases

Use one file per module or feature area. Write each case as a block, not as a table row.

````markdown
# <NN> <Module name> (`<CODE>`)

Scope: <features covered>. Shared fixtures: <fixture names and versions>.

### TC-AUTH-003 <Behavior in one sentence>

| Field | Value |
| --- | --- |
| AC | AC-007 |
| Priority | P0 / P1 / P2 |
| Type | Functional / Negative / Boundary / Permission / State / Recovery / Compatibility / Performance / UI |
| Layer | Unit / Integration / API / UI / E2E / Static |
| Method | Automated: `<test identifier or script + scenario>` / Manual |
| Risk patterns | A4 |
| Tags | smoke, regression, blocking |

**Preconditions**
- <environment, build, role and account aliases, flags>

**Test data**
- <synthetic records, sizes, boundary values, fixture IDs>

**Steps and expected results**

| # | Step | Expected result |
| --- | --- | --- |
| 1 | <action through the real entry point> | <observable result derived from the requirement or contract> |
| 2 | … | … |

**End state and side effects:** <persisted state, events, notifications, counts>

**Cleanup:** <how fixtures are removed or reset>

**Results**

| Round | Build | Status | Actual result | Provenance | Evidence | Defect |
| --- | --- | --- | --- | --- | --- | --- |
| <YYYY-MM-DD> | <commit> | PASS | <what was observed> | New / Reused from <round> | [evidence/TC-AUTH-003/](../evidence/TC-AUTH-003/) | — |
````

## `05-execution.md`: gates and batches

```markdown
# 05 Execution

## Environment
| Item | Value |
| --- | --- |
| Build / commit | <sha or tag> |
| OS, runtime, and tool versions | … |
| Data and dependencies | isolated DB / stubs / sandbox |

## Gates
| Gate | Command | Exit | Totals (pass/fail/skip) | Duration | Log |
| --- | --- | --- | --- | --- | --- |
| GATE-01 | `<command>` | 0 | 1782/0/30 | 6m12s | [log](evidence/gates/GATE-01.log) |

## Batches
| Batch | Cases | Command or procedure | Start–end | Result | Notes |
| --- | --- | --- | --- | --- | --- |

## Script qualification
| Case | Positive run | Controlled-failure run | Restored run | Evidence |
| --- | --- | --- | --- | --- |

## Environment and harness failures
| Attempt | Symptom | Cause | Action | Affects result? |
| --- | --- | --- | --- | --- |
```

## `failed/S<n>-<level>.md`: defects

Write one section per defect. In a file with no defects, write one line saying no confirmed defects at this level were found in this round.

```markdown
## DEF-001 <Short title describing the wrong behavior>

| Field | Value |
| --- | --- |
| Severity | S1 |
| Status | OPEN / PENDING_VERIFICATION / VERIFIED_FIXED / REOPENED |
| Cause category | Logic / Data / Permission / Contract / Concurrency / Time / UI / Config / Performance |
| AC / TC | AC-003 / TC-IMPORT-002 |
| Build and environment | <commit>, <env> |
| Reachability | <who can trigger it, and how> |

**Expected** (source: <requirement, contract, or invariant>): <...>

**Actual:** <...>

**Reproduction**
1. <minimal ordered steps with synthetic data>

**Evidence:** <log, screenshot, response, or source link at the tested revision>

**Impact:** <data, users, reversibility, workaround>

**Root cause** (confirmed / suspected): <file:line and explanation>

**Related instances searched:** <scope and results>

**Fix guidance and retest conditions:** <invariant to restore, regression assertion, cases to rerun>

**History**
| Date | Build | Status | Note |
| --- | --- | --- | --- |
```

## `audits/<area>.md`: specialist audits

```markdown
# Audit: <area>

| Item | Value |
| --- | --- |
| Scope and baseline | <modules, contracts, commit> |
| Method | <static review, tests, tools, sample> |
| Inventory and denominator | <n operations / fields / cells, with the source> |

## Checks
| ID | Check | Status | Evidence | Case / Defect |
| --- | --- | --- | --- | --- |
| <AREA>-01 | <what was verified> | PASS | <link> | TC-… / DEF-… |

## Findings
<links to DEF entries. Leads that are not confirmed are listed separately as open leads>

## Limits
<what was not reviewed, and why>
```

## `00-summary.md`: summary

```markdown
# 00 Summary: <target> <version>

**Decision: <GO / NO-GO / INSUFFICIENT EVIDENCE>.** <one sentence with the main reason>

| Item | Value |
| --- | --- |
| Candidate | <commit / tag / artifact digest> |
| Baseline | <compared build or report> |
| System profiles | <profiles> |
| Environment | <OS, time zone, data, isolation> |
| Round type | Full / Incremental / Defect retest / Final acceptance |

## Counts
| | Total | PASS | FAIL | BLOCKED | NOT_RUN | SKIPPED | N/A |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cases (all) | | | | | | | |
| Cases (P0) | | | | | | | |
| Mandatory ACs | | | | | | | |

| Defects | S0 | S1 | S2 | S3 |
| --- | --- | --- | --- | --- |
| Open | | | | |

Coverage: <one line from 07-coverage-analysis.md>.

## Release blockers
1. <blocker → AC/DEF → what clears it>

## Results by area
| Area | Status | Key evidence |
| --- | --- | --- |

## Residual risk and next steps

## Index
<links to 01–07, cases/, audits/, failed/, passed/, evidence/>
```

## `passed/results.md`

List passed case IDs grouped by module. For each case, give a one-line observation and a link to the case block. Do not repeat the steps.

## Evidence layout

```text
evidence/
  gates/GATE-01.log
  TC-AUTH-003/            # screenshots, responses, logs for that case
  DEF-001/                # reproduction evidence
```

Keep evidence inside the report folder. If evidence is too large or too sensitive to archive there, record its external location, a digest, its retention period, and the conditions for accessing it. Do not leave the only copy in a temporary directory.
