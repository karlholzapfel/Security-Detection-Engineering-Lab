# DET-002 — Validation Results

## Test Environment

- Date: December 8, 2026
- Detection version: 1.2
- Platform: Azure Data Explorer
- Method: Manual and automated regression testing
- Dataset: 52 synthetic authentication events
- Failed authentications: 44
- Successful authentications: 8

## Test Matrix

| Test ID | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| TC-001 | Five failures followed by success | Alert | Alert | PASS |
| TC-002 | Four failures followed by success | None | None | PASS |
| TC-003 | No successful authentication | None | None | PASS |
| TC-004 | Success before failures | None | None | PASS |
| TC-005 | Different source IP | None | None | PASS |
| TC-006 | Different username | None | None | PASS |
| TC-007 | Insufficient failures within time window | None | None | PASS |
| TC-008 | Exact ten-minute boundary | Alert | Alert | PASS |
| TC-009 | Legitimate authentication errors | Alert | Alert | PASS |

## Functional Validation

- Total tests: 9
- Passed: 9
- Failed: 0
- Pass rate: 100%

## Security Classification

| Classification | Count |
|---|---:|
| True positives | 2 |
| True negatives | 6 |
| False positives | 1 |
| False negatives | 0 |

## Performance Metrics

| Metric | Result |
|---|---:|
| Accuracy | 88.89% |
| Precision | 66.67% |
| Recall | 100.00% |
| F1 score | 80.00% |

## Findings

TC-009 demonstrated that legitimate authentication errors can satisfy the detection hypothesis and generate a false positive without constituting a functional failure.

TC-007 and TC-008 confirmed correct handling of the inclusive ten-minute correlation boundary.

## Regression Testing

The automated validation harness generates authentication telemetry, executes the detection logic, and compares actual alerts against expected outcomes.

All nine automated regression tests passed.

## Limitations

- Synthetic ground-truth classifications.
- Limited scenario coverage.
- Duplicate detection logic within the regression harness.
- Full baseline dataset validation remains pending.
- Production effectiveness has not been established.

## Planned Improvements

- Validate missing and duplicate fields.
- Incorporate unique event identifiers.
- Investigate contextual enrichment to reduce false positives.
- Execute regression tests following detection tuning.

## Version 1.1 — Regression Results (December 10, 2026)

Added unique event identifiers and replaced record counting with distinct event counting.

Added TC-010 to validate repeated event identifier handling.

| Metric | v1.0 | v1.1 |
|---|---:|---:|
| Functional tests passed | 9/10 | 10/10 |
| Accuracy | 80% | 90% |
| Precision | 50% | 66.67% |
| Recall | 100% | 100% |
| F1 score | 66.67% | 80% |

Both versions were evaluated against the expanded ten-case test suite.

TC-010 confirmed that repeated event identifiers no longer inflate failure counts. TC-009 remains a security false positive.

Exact duplicate records, missing event identifiers and duplicate alert handling require further validation.

Evidence: `evidence/DET-002-v1.1-validation.png`

## Version 1.2 — Final Validation (December 11, 2026)

Added required-field validation for failed and successful authentication records, including unique failure event identifiers.

- Functional tests passed: 13/13
- Tests passed without field validation: 10/13
- Baseline dataset: 100 events
- Expected baseline detection results: 1
- Actual baseline detection results: 1
- Baseline validation: PASS

The detection identified five unique authentication failures followed by a successful authentication for compromised.test from 198.51.100.25.

Evidence:
- `evidence/DET-002-v1.2-validation.png`
- `evidence/DET-002-baseline-validation.png`