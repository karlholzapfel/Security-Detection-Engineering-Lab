# Security Detection Engineering Lab

## Project Overview

A hands-on detection engineering project focused on developing, validating and tuning security detections using Kusto Query Language (KQL).

Developed within the fictional Northstar Financial Services enterprise environment, this project builds upon previous security telemetry, log ingestion and analysis projects.

## Objectives

- Develop behavioral security detections.
- Map detection logic to MITRE ATT&CK.
- Construct repeatable synthetic test fixtures.
- Identify false positives and false negatives.
- Tune detection logic through regression testing.
- Validate detections against mixed security telemetry.
- Design proposed Microsoft Sentinel analytics rules.

## Technologies

- Kusto Query Language (KQL)
- Azure Data Explorer (ADX)
- PowerShell
- Microsoft Sentinel
- Git and GitHub
- JSON and NDJSON
- Visual Studio Code

## Detection Catalog

| ID | Detection | MITRE ATT&CK | Severity | Version |
|---|---|---|---|---|
| DET-001 | Potential Password Spraying | T1110.003 | Medium | 1.2 |
| DET-002 | Successful Authentication Following Repeated Failures | T1110 | High | 1.2 |
| DET-003 | Potential Network Service Discovery | T1046 | Medium | 1.2 |

## Detection Engineering Lifecycle

1. Analyze baseline telemetry.
2. Develop detection hypotheses.
3. Implement KQL detection logic.
4. Construct positive and negative test cases.
5. Execute automated regression testing.
6. Evaluate detection performance.
7. Identify and reproduce defects.
8. Tune detection logic.
9. Validate corrections.
10. Document deployment requirements.

## Detection Improvements

| Version | Improvements |
|---|---|
| 1.0 | Initial detection development and validation |
| 1.1 | Rolling correlation windows and unique event counting |
| 1.2 | Required-field validation and destination port range enforcement |

## Final Validation Results

| Detection | Functional Tests | Baseline Expected | Baseline Actual |
|---|---|---|---|
| DET-001 | 10/10 PASS | 0 | 0 |
| DET-002 | 13/13 PASS | 1 | 1 |
| DET-003 | 13/13 PASS | 1 | 1 |
| Total | 36/36 PASS | 2 | 2 |

All 36 functional test cases passed. All three standalone detections produced their expected results against a mixed dataset containing 100 synthetic security events.

A passing functional test does not necessarily indicate correct malicious activity classification. Known security false positives remain documented.

## Repository Structure

- `detections/` — Standalone KQL detection queries.
- `test-data/` — Baseline telemetry, event schema and synthetic test fixtures.
- `tests/` — Automated validation queries and documented test results.
- `docs/` — Detection specifications and proposed Sentinel configurations.
- `evidence/` — Screenshots demonstrating executed validation results.

## Reproducing the Results

1. Open Azure Data Explorer.
2. Execute the desired validation query from the `tests/` directory.
3. Review expected alerts, actual alerts and PASS/FAIL results.
4. For baseline validation, load `test-data/baseline-events.kql`.
5. Define the appropriate input alias, AuthEvents or NetworkEvents, referencing BaselineEvents.
6. Append and execute the corresponding standalone detection.

## Known Limitations

- Synthetic telemetry does not establish production effectiveness.
- Rolling self-joins require scalability and performance testing.
- Overlapping correlation windows can generate repeated alerts.
- Legitimate authentication activity and authorized scanning can generate false positives.
- Required-field validation does not cover every malformed value.
- Expanded time-boundary testing remains outstanding.
- Microsoft Sentinel deployment and operational scheduling have not been validated.

## Project Status

Completed — December 11, 2026.

Detection development, tuning, controlled regression testing and baseline validation are complete.

Microsoft Sentinel configurations are proposed and have not been deployed.

## Author

Karl Holzapfel

## License

MIT License.