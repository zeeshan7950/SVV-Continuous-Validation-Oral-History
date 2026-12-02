# Task 3: Continuous Validation Evidence

Evidence is generated automatically on **every** pipeline run (including failed runs: `if: always()`), stored as CI artifacts named `validation-evidence-<commit-id>`, and retained for 90 days (release builds are kept permanently).

| Evidence required | Information to be recorded | Source / storage |
|-------------------|----------------------------|------------------|
| Validation test results | Total tests run, number **passed**, number **failed**, number skipped; per-test name and duration; code coverage % | `results.json`, `junit.xml`, coverage report |
| Quality check outcomes | For each criterion QC-01 to QC-08: **satisfied / not satisfied**, measured value vs threshold (e.g. p95 = 2.8 s vs <= 2.0 s) | `validation_report.md` (quality gate table) |
| Failed validation conditions | Failed check ID and test name, expected vs actual value, error message/stack trace, affected file/module, related reported problem (e.g. "slow search") | `results.json`, `validation_report.md` (failures section) |
| Software version | Git commit identifier (full SHA), branch, author, commit time, pull request number | `$GITHUB_SHA`, `$GITHUB_REF_NAME` |
| Pipeline execution status | **Successful** or **Failed**, run ID, trigger (push/PR), start/end time, failed stage | CI run metadata, `validation_report.md` |
| Validation report | Overall validation summary: verdict, criteria satisfied (n of 8), test totals, link to detailed artifacts, merge decision | `validation_report.md` |

## Additional supporting evidence
| Evidence | Information recorded |
|----------|----------------------|
| Security scan output | Dependency vulnerabilities by severity (`audit.json`) |
| Performance measurements | p50/p95/max response time, error rate, dataset size, concurrent users |
| Lint and complexity output | Error counts, functions exceeding complexity limit |
| Environment details | Python/Node version, OS image, database version, seeded dataset size (for reproducibility) |

## Sample validation report (generated for commit `a1b2c3d`)

```
VALIDATION REPORT
=================
Project          : Digital Oral History Archive
Git commit       : a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0
Branch           : feature/search-update
Pipeline run ID  : 1042
Executed at      : 2026-12-02 10:15 UTC

TEST RESULTS
  Total: 150   Passed: 149   Failed: 1   Skipped: 0
  Coverage: 86%

QUALITY CRITERIA (7 of 8 satisfied)
  QC-01 Publication permission ........ SATISFIED
  QC-02 Complete information .......... SATISFIED
  QC-03 Private search exclusion ...... SATISFIED
  QC-04 Access control / dependencies . SATISFIED
  QC-05 Regression reliability ........ SATISFIED
  QC-06 Search performance ............ NOT SATISFIED
  QC-07 Maintainability gates ......... SATISFIED
  QC-08 Usability / accessibility ..... SATISFIED

FAILED VALIDATION CONDITIONS
  QC-06  test_search_p95_under_2s
         Expected: p95 <= 2.0 s     Actual: p95 = 2.8 s (10,000 interviews)
         Related problem: slow search over large archive

PIPELINE STATUS : FAILED
MERGE DECISION  : BLOCKED
```

## Rules for evidence handling
1. Evidence is linked to the **commit ID**, so any released version can be traced to its validation results.
2. Evidence is created even when the pipeline fails, so failures can be investigated and audited.
3. Evidence files are read-only artifacts and are not edited manually.
4. A merge is allowed only when pipeline status is **Successful** (all criteria satisfied).
