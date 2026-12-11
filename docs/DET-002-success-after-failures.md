# DET-002 — Successful Authentication Following Repeated Failures

## Detection Metadata

| Attribute | Value |
|---|---|
| Detection ID | DET-002 |
| Version | 1.2 |
| Severity | High |
| MITRE ATT&CK | T1110 — Brute Force |
| Query language | KQL |
| Validation environment | Azure Data Explorer |
| Deployment status | Not deployed |
| Validation date | December 8, 2026 |

## Objective

Detect potential successful credential attacks by identifying repeated authentication failures followed by successful authentication.

## Detection Hypothesis

Five or more failed authentication attempts against the same username from the same source IP address within ten minutes preceding a successful authentication may indicate successful password guessing.

## Required Telemetry

- EventTime
- EventType
- Username
- SourceIP
- Result
- EventID (for failed authentication records)

## Detection Logic

1. Separate failed and successful authentication events.
2. Correlate events by username and source IP.
3. Ensure failures occurred strictly before successful authentication.
4. Retain failures within the preceding ten minutes, inclusive of the ten-minute boundary.
5. Generate an alert when at least five failures precede a success.
6. Count distinct failure event identifiers

## Severity Rationale

High severity is assigned because the successful authentication indicates potential unauthorized access following repeated credential attempts. The alert does not independently establish account compromise.

T1078 — Valid Accounts is a potential secondary mapping if investigation confirms unauthorized use of valid credentials.

## Validation Results

| Metric | Result |
|---|---:|
| Functional tests passed | 13/13 |
| Functional pass rate | 100% |
| True positives | 2 |
| True negatives | 6 |
| False positives | 1 |
| False negatives | 0 |
| Accuracy | 88.89% |
| Precision | 66.67% |
| Recall | 100.00% |
| F1 score | 80.00% |

## Potential False Positives

- Legitimate users repeatedly entering incorrect passwords.
- Shared source IP addresses.
- Misconfigured applications or authentication clients.
- Recently changed credentials.

## Potential False Negatives

- Attacks involving fewer than five failed attempts.
- Distributed attacks using multiple source IP addresses.
- Attacks exceeding the ten-minute correlation window.
- Missing authentication telemetry.

## Investigation Recommendations

- Review authentication history.
- Investigate source IP reputation and location.
- Examine device identity and MFA activity.
- Review subsequent account activity.
- Determine whether successful authentication was authorized.

## Known Limitations

- Authentication correlation does not prove compromise.
- Simultaneous successful events can affect aggregation.
- Missing-field handling requires additional validation.
- Regression harness duplicates detection logic.
- Performance metrics represent controlled synthetic scenarios, not production effectiveness.
- Reliance on reliable event identifiers.

## Proposed Sentinel Configuration

- Query frequency: 5 minutes.
- Minimum lookback: 15 minutes.
- Alert threshold: Greater than zero query results.
- Entity mapping: Account and IP address.

Success-event scheduling, duplicate alert prevention, and ingestion-delay handling require validation before deployment.

## Supporting Files

- `detections/DET-002-success-after-failures.kql`
- `test-data/DET-002-test-fixtures.kql`
- `tests/DET-002-validation.kql`
- `tests/DET-002-test-results.md`