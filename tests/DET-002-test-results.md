# DET-002 — Validation Results

## Test Environment

- Date: December 8, 2026
- Detection version: 1.0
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