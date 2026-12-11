# DET-003 — Potential Network Service Discovery

## Detection Metadata

| Attribute | Value |
|---|---|
| Detection ID | DET-003 |
| Version | 1.2 |
| Severity | Medium |
| MITRE ATT&CK | T1046 — Network Service Discovery |
| Query language | KQL |
| Validation environment | Azure Data Explorer |
| Deployment status | Not deployed |
| Validation date | December 9, 2026 |

## Objective

Identify potential vertical network scanning through denied connection attempts against multiple destination ports on a single host.

## Detection Hypothesis

Three or more distinct denied destination ports involving the same source and destination IP addresses within five minutes may indicate network service discovery.

## Required Telemetry

- EventTime
- EventType
- SourceIP
- DestinationIP
- DestinationPort
- Result

## Detection Logic

1. Filter for network events.
2. Retain denied connections.
3. Group events by source IP, destination IP and fixed five-minute intervals.
4. Count distinct destination ports.
5. Generate an alert when the distinct port count reaches three or more.
6. Rolling five-minute window using a self-join

## Severity Rationale

Medium severity is assigned because the behavior indicates potential reconnaissance. Denied connections do not independently establish malicious intent or successful access.

## Baseline Findings

Source 10.10.10.99 attempted connections to destination 10.10.30.10 on TCP ports 3389, 445 and 1433 within two minutes.

The detection successfully identified this pattern in the nine denied baseline events.

## Validation Results

| Metric | Result |
|---|---:|
| Functional tests passed | 8/9 |
| Functional pass rate | 88.89% |
| True positives | 1 |
| True negatives | 6 |
| False positives | 1 |
| False negatives | 1 |
| Accuracy | 77.78% |
| Precision | 50.00% |
| Recall | 50.00% |
| F1 score | 50.00% |

## Potential False Positives

- Authorized vulnerability scanning.
- Network troubleshooting.
- Misconfigured applications.
- Infrastructure monitoring.

## Potential False Negatives

- Scanning across fixed time-window boundaries.
- Distributed scanning.
- Slow scanning.
- Scanning involving fewer than three distinct ports.
- Allowed scanning activity.

## Investigation Recommendations

- Identify the source device and its owner.
- Review destination ports and targeted assets.
- Verify authorized scanning schedules.
- Examine subsequent allowed connections.
- Correlate with endpoint and authentication telemetry.

## Known Limitations

- Authorized scanning cannot be distinguished without contextual enrichment and may add overlapping alets.
- Horizontal scanning is outside the intended detection scope.
- Traffic direction and data exfiltration cannot be established.
- Missing-field handling requires validation.
- Full baseline dataset validation remains pending.
- Regression harness duplicates detection logic.
- Synthetic performance metrics do not establish production effectiveness.

## Proposed Sentinel Configuration

- Query frequency: 5 minutes.
- Initial lookback: 5 minutes.
- Alert threshold: Greater than zero query results.
- Entity mapping: Source and destination IP addresses.

Scheduling, ingestion delays, overlapping windows and duplicate alert prevention require validation before deployment.

## Supporting Files

- `detections/DET-003-network-service-discovery.kql`
- `test-data/DET-003-test-fixtures.kql`
- `tests/DET-003-validation.kql`
- `tests/DET-003-test-results.md`