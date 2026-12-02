# SVV-Continuous-Validation-Oral-History

**Lab:** Continuous Validation Evidence in CI Pipelines
**Scenario:** Digital Oral History Archive
**Role:** Software Quality Validation Engineer

## Purpose
The Digital Oral History Archive stores interview recordings, manages publication permissions and publishes approved interviews to the public. The organization reported five problems:

| # | Reported problem | Addressed by |
|---|------------------|--------------|
| 1 | Interviews published without interviewee permission | QC-01 |
| 2 | Private interviews appear in public search | QC-03, QC-04 |
| 3 | Incomplete interview information accepted | QC-02 |
| 4 | Searching many interviews is too slow | QC-06 |
| 5 | Code changes cause unexpected failures | QC-05, QC-07, QC-08 |

This repository defines how quality is validated automatically on every code change and what evidence the CI pipeline preserves.

## Repository contents
| File | Content |
|------|---------|
| `Task1_Validation_Criteria.md` | Measurable quality criteria (8 criteria across 6 quality attributes) |
| `Task2_Automated_Validation_Checks.md` | Automated checks, expected/actual results, Pass/Fail, plus sample test code and CI workflow |
| `Task3_Continuous_Validation_Evidence.md` | Evidence generated and preserved on every pipeline run, with a sample validation report |

## Approach
1. **Define** measurable criteria with numeric thresholds (Task 1).
2. **Automate** each criterion as a test or quality gate that runs in CI on every push and pull request (Task 2).
3. **Preserve** machine-readable and human-readable evidence tied to the Git commit ID (Task 3).

## Pipeline flow
```
Developer push / PR
      |
      v
[Lint + static analysis] -> [Unit tests] -> [Integration/API tests]
      -> [Security tests + dependency scan] -> [Performance test]
      -> [Usability/accessibility check] -> [Quality gate]
      -> [Validation report + artifacts uploaded]
      -> PASS: merge allowed   /   FAIL: merge blocked
```

## Note on "Actual result" values
Task 2 contains a **sample pipeline run** (commit `a1b2c3d`) so the table shows how results are recorded. In a real run these values are produced by the pipeline from test output. One check (QC-06) is deliberately shown as failed to demonstrate how failures are captured as evidence.
