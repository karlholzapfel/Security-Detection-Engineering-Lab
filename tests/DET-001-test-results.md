# DET-001 — Initial Validation Results

**Test date:** December 7, 2026

**Detection version:** 1.0

**Environment:** Azure Data Explorer

**Methodology:** Controlled synthetic telemetry with independent modification of detection conditions.

## Test Matrix

| ID | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| TC-001 | Five distinct accounts, same source IP | Alert | Alert | PASS |
| TC-002 | Five failures against one account | No alert | No alert | PASS |
| TC-003 | Four distinct accounts | No alert | No alert | PASS |
| TC-004 | Five accounts from different source IPs | No alert | No alert | PASS |
| TC-005 | Five successful authentications | No alert | No alert | PASS |
| TC-006 | Five failures spread across 20 minutes | No alert | No alert | PASS |
| TC-007 | Five distinct failures crossing an interval boundary | Alert | No alert | FAIL |

## Classification Results

| Classification | Count |
|---|---:|
| True Positive | 1 |
| True Negative | 5 |
| False Positive | 0 |
| False Negative | 1 |

## Performance Metrics

| Metric | Result |
|---|---:|
| Accuracy | 85.71% |
| Precision | 100% |
| Recall | 50% |
| F1 Score | 66.67% |

## Findings

The detection successfully identifies five distinct failed authentication attempts from a single source IP within a fixed five-minute interval.

Initial negative tests required repetition because multiple independent variables had been modified simultaneously. Corrected tests isolated the intended detection conditions.

TC-007 demonstrated a reproducible false negative caused by fixed temporal aggregation boundaries.

## Remediation

Evaluate rolling-window correlation during the tuning phase and repeat all existing test cases to identify regressions.

## Limitations

These metrics represent seven controlled synthetic test cases. They do not establish production detection effectiveness or real-world false-positive rates.

## Automated Regression Testing

All seven manual test outcomes were reproduced using
a reusable KQL validation harness.

- Test fixtures: test-data/DET-001-test-fixtures.kql
- Validation harness: tests/DET-001-validation.kql
- Evidence: evidence/DET-001-v1-validation.png

Automated results: 6 PASS, 1 FAIL.

TC-007 remains a known false negative pending rolling-window implementation.

## Version 1.1 — Regression Results (December 10, 2026)

Replaced fixed five-minute intervals with rolling five-minute windows using a self-join.

| Metric | v1.0 | v1.1 |
|---|---:|---:|
| Functional tests passed | 6/7 | 7/7 |
| Accuracy | 85.71% | 100% |
| Precision | 100% | 100% |
| Recall | 50% | 100% |
| F1 score | 66.67% | 100% |

TC-007 now passes. No regressions were observed in the existing test suite.

Remaining limitations include overlapping alerts, self-join computational cost and untested missing fields.

Evidence: `evidence/DET-001-v1.1-validation.png`

## Version 1.2 — Final Validation (December 11, 2026)

Added required-field validation to prevent incomplete telemetry from generating misleading correlations.

- Functional tests passed: 10/10
- Tests passed without field validation: 8/10
- Baseline dataset: 100 events
- Expected baseline detection results: 0
- Actual baseline detection results: 0
- Baseline validation: PASS

Evidence:
- `evidence/DET-001-v1.2-validation.png`
- `evidence/DET-001-baseline-validation.png`