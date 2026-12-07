# DET-001 — Potential Password Spraying

## Detection Metadata

| Property | Value |
|---|---|
| Detection ID | DET-001 |
| Version | 1.0 |
| Severity | Medium |
| MITRE ATT&CK | T1110.003 |
| Status | Initial validation complete |
| Language | KQL |
| Environment | Azure Data Explorer |
| Threshold | 5 distinct usernames |
| Time window | 5-minute fixed interval |
| Proposed execution frequency | 5 minutes |

## Objective

Identify authentication activity consistent with password spraying against Northstar Financial Services accounts.

## Detection Hypothesis

A single source IP generating failed authentication attempts against at least five distinct usernames within five minutes represents suspicious behavior that warrants investigation.

## Required Telemetry

| Field | Data Type | Purpose |
|---|---|---|
| EventTime | datetime | Temporal aggregation |
| EventType | string | Authentication event filtering |
| Username | string | Distinct account identification |
| SourceIP | string | Source correlation |
| Result | string | Authentication outcome filtering |

## Detection Logic

1. Filter authentication events.
2. Retain failed authentication attempts.
3. Group events by source IP and five-minute intervals.
4. Count distinct usernames within each group.
5. Return groups containing at least five distinct usernames.

## Severity Rationale

Medium severity is assigned because the observed behavior indicates potential credential attacks but does not independently establish malicious intent or successful compromise.

## Potential False Positives

- Shared corporate NAT infrastructure.
- Organization-wide password resets.
- Misconfigured authentication applications.
- Shared proxy or VPN infrastructure.

## Potential False Negatives

- Distributed password spraying across multiple source IP addresses.
- Low-and-slow authentication attacks.
- Activity targeting fewer than five accounts.
- Authentication failures spanning fixed interval boundaries.

## Investigation Recommendations

1. Examine the source IP and its reputation.
2. Identify affected user accounts.
3. Review authentication activity preceding and following the detection.
4. Investigate successful authentication attempts from the same source.
5. Determine whether legitimate organizational activity explains the failures.
6. Escalate when additional evidence supports malicious activity.

## Known Limitations

The detection uses fixed five-minute intervals rather than rolling windows. Controlled testing demonstrated that five distinct authentication failures occurring across an interval boundary can evade detection.

The telemetry does not contain attempted passwords. Therefore, the detection identifies behavior consistent with password spraying rather than conclusively proving it.

Missing-field handling, account normalization, and production performance require further validation.

## Deployment Status

Validated against controlled synthetic telemetry in Azure Data Explorer. Microsoft Sentinel deployment remains proposed and has not been tested.

## Planned Improvements

- Implement rolling-window correlation.
- Validate missing-field handling.
- Conduct regression testing.
- Compare detection metrics before and after tuning.