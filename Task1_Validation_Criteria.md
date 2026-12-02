# Task 1: Software Quality Validation Criteria

| ID | Quality attribute | Validation criterion (what is checked, with measurable threshold) | Expected result |
|----|-------------------|--------------------------------------------------------------------|-----------------|
| QC-01 | Functional correctness | **Publication permission:** an attempt to publish an interview whose `consent_status` is not `GRANTED` is tested across all publish paths (UI, API, bulk publish). | 100% of such attempts are rejected (HTTP 403 / validation error), interview stays in `DRAFT`/`PENDING_CONSENT`; only interviews with `GRANTED` consent change to `PUBLISHED`. |
| QC-02 | Functional correctness | **Complete interview information:** submissions missing any mandatory field (title, interviewee name, interview date, recording file, consent status) are tested, one field removed at a time. | 100% of incomplete submissions are rejected (HTTP 422) with a message naming the missing field; 0 incomplete records are stored in the database. |
| QC-03 | Security | **Private interview exclusion from public search:** a dataset of 100 `PRIVATE` and 100 `PUBLIC` interviews is searched anonymously with 20 keywords (including keywords matching private titles/transcripts). | 0 private interviews appear in any public search result; every public interview matching the keyword is returned. |
| QC-04 | Security | **Access control and dependencies:** anonymous requests to private interview detail/recording URLs; dependency vulnerability scan. | Anonymous access returns 401/403/404 (never 200); 0 high or critical known vulnerabilities in dependencies. |
| QC-05 | Reliability | **Regression stability:** full unit and integration suite runs on every change, including repeated upload/publish/search workflows (50 repetitions). | 100% of tests pass; 0 unhandled exceptions or HTTP 5xx; no flaky test (same result on re-run). |
| QC-06 | Performance | **Search response time:** keyword search over a seeded database of 10,000 interviews with 20 concurrent users. | 95th percentile response time <= 2.0 s; maximum <= 5.0 s; error rate < 1%. |
| QC-07 | Maintainability | **Code quality gates:** linting, cyclomatic complexity, duplication and automated test coverage measured by static analysis. | 0 lint errors; cyclomatic complexity <= 10 per function; duplicated code <= 5%; line coverage >= 80% (>= 90% for consent and search modules). |
| QC-08 | Usability | **Form feedback and accessibility:** admin upload form and public search page are checked with an automated accessibility scanner and form-error tests. | 0 critical/serious WCAG 2.1 AA violations; every validation error message identifies the field and the correction needed; all form fields have labels. |

## Coverage summary
| Quality attribute (from lab) | Criteria |
|------------------------------|----------|
| Functional correctness | QC-01, QC-02 |
| Reliability | QC-05 |
| Performance | QC-06 |
| Security | QC-03, QC-04 |
| Maintainability | QC-07 |
| Usability | QC-08 |
