# DET-003 — Validation Results

## Test Environment

- Date: December 9, 2026
- Detection version: 1.0
- Platform: Azure Data Explorer
- Method: Manual and automated regression testing
- Dataset: 26 synthetic network events
- Denied connections: 23
- Allowed connections: 3

## Test Matrix

| Test ID | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| TC-001 | Three distinct denied ports | Alert | Alert | PASS |
| TC-002 | Two distinct denied ports | None | None | PASS |
| TC-003 | Repeated destination port | None | None | PASS |
| TC-004 | Different source IPs | None | None | PASS |
| TC-005 | Different destination IPs | None | None | PASS |
| TC-006 | Allowed connections | None | None | PASS |
| TC-007 | Connections outside time window | None | None | PASS |
| TC-008 | Fixed time-window boundary crossing | Alert | None | FAIL |
| TC-009 | Authorized vulnerability scanner | Alert | Alert | PASS |

## Functional Validation

- Total tests: 9
- Passed: 8
- Failed: 1
- Pass rate: 88.89%

## Security Classification

| Classification | Count |
|---|---:|
| True positives | 1 |
| True negatives | 6 |
| False positives | 1 |
| False negatives | 1 |

## Performance Metrics

| Metric | Result |
|---|---:|
| Accuracy | 77.78% |
| Precision | 50.00% |
| Recall | 50.00% |
| F1 score | 50.00% |

## Findings

### TC-008 — Functional Failure

Three distinct denied destination ports were observed within two minutes. However, the events crossed a fixed five-minute interval boundary, preventing the detection from generating an alert.

This represents a functional failure and a security false negative.

### TC-009 — Security False Positive

An authorized vulnerability scanner satisfied the detection conditions and generated an alert.

This represents a functional pass but a security false positive under the assigned synthetic ground truth.

## Regression Testing

The automated validation harness generates synthetic network telemetry, executes the detection logic and compares actual alerts against expected outcomes.

Automated regression results matched all nine manual test outcomes.

## Limitations

- Fixed time-window boundaries.
- Synthetic ground-truth classifications.
- Limited scenario coverage.
- Lack of asset and authorization context.
- Duplicate detection logic within the regression harness.
- Full baseline dataset validation remains pending.
- Production effectiveness has not been established.

## Planned Improvements

- Implement rolling five-minute correlation windows.
- Validate missing and invalid fields.
- Investigate authorized scanner enrichment.
- Execute regression testing following detection tuning.
- Compare version 1.0 and version 1.1 performance metrics.

## Supporting Evidence

- `evidence/DET-003-v1-validation.png`
- `test-data/DET-003-test-fixtures.kql`
- `tests/DET-003-validation.kql`

## Version 1.1 — Regression Results (December 10, 2026)

Replaced fixed five-minute intervals with rolling five-minute windows using a self-join.

| Metric | v1.0 | v1.1 |
|---|---:|---:|
| Functional tests passed | 8/9 | 9/9 |
| Accuracy | 77.78% | 88.89% |
| Precision | 50% | 66.67% |
| Recall | 50% | 100% |
| F1 score | 50% | 80% |

TC-008 now passes. No regressions were observed in the existing test suite.

TC-009 remains a security false positive involving authorized vulnerability scanning.

Remaining limitations include overlapping alerts, self-join computational cost, missing-field handling and lack of authorization context.

Evidence: `evidence/DET-003-v1.1-validation.png`

## Version 1.2 — Final Validation (December 11, 2026)

Added required-field validation and destination port range enforcement.

- Functional tests passed: 13/13
- Tests passed without field validation: 9/13
- Baseline dataset: 100 events
- Expected baseline detection results: 1
- Actual baseline detection results: 1
- Baseline validation: PASS

The detection identified three distinct denied destination ports from 10.10.10.99 targeting 10.10.30.10.

Evidence:
- `evidence/DET-003-v1.2-validation.png`
- `evidence/DET-003-baseline-validation.png`