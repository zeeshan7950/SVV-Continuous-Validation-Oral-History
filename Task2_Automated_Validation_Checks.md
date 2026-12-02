# Task 2: Automated Validation Checks

> **Sample pipeline run:** commit `a1b2c3d`, branch `feature/search-update`. "Actual result" values illustrate what the pipeline records; QC-06 is shown as failed on purpose to demonstrate failure evidence.

| ID | Quality attribute | Automated validation check | Expected result | Actual result | Pass/Fail |
|----|-------------------|----------------------------|-----------------|---------------|-----------|
| QC-01 | Functional correctness | Integration tests `test_publish_without_consent_rejected`, `test_publish_pending_consent_rejected`, `test_bulk_publish_skips_unconsented`, `test_publish_with_consent_succeeds` (pytest, API level) | Publish without `GRANTED` consent rejected with 403 in 100% of cases; with consent -> `PUBLISHED` | 4/4 tests passed; 12/12 unauthorized attempts rejected | **Pass** |
| QC-02 | Functional correctness | Parameterized test `test_missing_mandatory_field_rejected` removing each of 5 mandatory fields; DB check that no row is created | HTTP 422 naming the field; 0 records stored | 5/5 cases returned 422 with field name; 0 rows stored | **Pass** |
| QC-03 | Security | `test_public_search_excludes_private` seeds 100 private + 100 public interviews, runs 20 anonymous searches | 0 private results; all matching public results returned | 0 private interviews returned; 20/20 searches correct | **Pass** |
| QC-04 | Security | `test_anonymous_cannot_access_private_recording` + `pip-audit` / `npm audit` dependency scan | 401/403/404 for anonymous; 0 high/critical vulnerabilities | Anonymous requests blocked (403); 0 high/critical vulnerabilities | **Pass** |
| QC-05 | Reliability | Full pytest suite (unit + integration), run twice to detect flakiness; 50-repetition upload-publish-search loop | 100% pass; 0 unhandled exceptions/5xx; identical results on re-run | 142 passed, 0 failed; 0 exceptions; results identical on re-run | **Pass** |
| QC-06 | Performance | Locust/k6 load test: search on 10,000 seeded interviews, 20 concurrent users, 60 s | p95 <= 2.0 s; max <= 5.0 s; errors < 1% | p95 = 2.8 s; max = 4.1 s; errors 0% | **Fail** |
| QC-07 | Maintainability | `flake8`/`eslint`, `radon cc`, `jscpd`, `pytest --cov` with `--cov-fail-under=80` | 0 lint errors; complexity <= 10; duplication <= 5%; coverage >= 80% | 0 lint errors; max complexity 8; duplication 2.1%; coverage 86% | **Pass** |
| QC-08 | Usability | `axe-core` (via Playwright) on upload form and search page; test that error text names the field | 0 critical/serious violations; field-specific messages | 0 critical/serious violations; 5/5 messages field-specific | **Pass** |

**Overall result of sample run:** 7 of 8 checks passed, 1 failed (QC-06). Pipeline status: **FAILED** and the merge is blocked until search performance is fixed (for example, by adding a database index on title/keywords or using pagination).

---

## Appendix A: Example test code (pytest)

```python
# tests/test_validation.py
import pytest, time, statistics

# ---- QC-01 Publication permission
@pytest.mark.parametrize("consent", ["NONE", "PENDING", "DENIED"])
def test_publish_without_consent_rejected(client, make_interview, consent):
    iv = make_interview(consent_status=consent)
    r = client.post(f"/api/interviews/{iv.id}/publish")
    assert r.status_code == 403
    assert client.get(f"/api/interviews/{iv.id}").json()["status"] != "PUBLISHED"

def test_publish_with_consent_succeeds(client, make_interview):
    iv = make_interview(consent_status="GRANTED")
    assert client.post(f"/api/interviews/{iv.id}/publish").status_code == 200

# ---- QC-02 Complete information
MANDATORY = ["title", "interviewee_name", "interview_date", "recording_file", "consent_status"]

@pytest.mark.parametrize("field", MANDATORY)
def test_missing_mandatory_field_rejected(client, valid_payload, db, field):
    payload = {k: v for k, v in valid_payload.items() if k != field}
    before = db.count_interviews()
    r = client.post("/api/interviews", json=payload)
    assert r.status_code == 422
    assert field in r.text
    assert db.count_interviews() == before

# ---- QC-03 Private interviews not in public search
def test_public_search_excludes_private(anon_client, seed_interviews, keywords):
    seed_interviews(private=100, public=100)
    for kw in keywords:                       # 20 keywords
        results = anon_client.get("/api/search", params={"q": kw}).json()
        assert all(r["visibility"] == "PUBLIC" for r in results)

# ---- QC-04 Access control
def test_anonymous_cannot_access_private_recording(anon_client, make_interview):
    iv = make_interview(visibility="PRIVATE")
    assert anon_client.get(f"/api/interviews/{iv.id}/recording").status_code in (401, 403, 404)

# ---- QC-06 Performance (lightweight CI version)
def test_search_p95_under_2s(client, seed_interviews):
    seed_interviews(public=10000)
    times = []
    for _ in range(100):
        t = time.perf_counter()
        client.get("/api/search", params={"q": "history"})
        times.append(time.perf_counter() - t)
    p95 = statistics.quantiles(times, n=20)[18]
    assert p95 <= 2.0, f"p95={p95:.2f}s exceeds 2.0s"
```

## Appendix B: Example CI workflow (GitHub Actions)

```yaml
# .github/workflows/validation.yml
name: Continuous Validation
on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt pytest pytest-cov pytest-json-report flake8 radon pip-audit

      - name: Maintainability gates (QC-07)
        run: |
          flake8 src --output-file=lint.txt
          radon cc src -n C > complexity.txt

      - name: Functional, security, reliability, performance tests (QC-01..06)
        run: |
          pytest tests --cov=src --cov-fail-under=80 \
                 --json-report --json-report-file=results.json \
                 --junitxml=junit.xml

      - name: Dependency scan (QC-04)
        run: pip-audit -r requirements.txt -f json -o audit.json

      - name: Generate validation report
        if: always()
        run: |
          python scripts/make_report.py \
            --commit "$GITHUB_SHA" --run-id "$GITHUB_RUN_ID" \
            --status "${{ job.status }}" > validation_report.md

      - name: Preserve evidence
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: validation-evidence-${{ github.sha }}
          path: |
            results.json
            junit.xml
            audit.json
            lint.txt
            complexity.txt
            validation_report.md
          retention-days: 90
```
