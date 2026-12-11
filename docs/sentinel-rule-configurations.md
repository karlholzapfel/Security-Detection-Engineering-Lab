# Proposed Microsoft Sentinel Analytics Rules

## Deployment Status

- Detection version: 1.2
- Rule type: Scheduled analytics
- Validation environment: Azure Data Explorer
- Deployment status: Proposed — not deployed
- Telemetry: Normalized synthetic security events

## Rule Configurations

| Configuration | DET-001 | DET-002 | DET-003 |
|---|---|---|---|
| Name | Potential Password Spraying | Successful Authentication Following Repeated Failures | Potential Network Service Discovery |
| Severity | Medium | High | Medium |
| MITRE ATT&CK | T1110.003 | T1110 | T1046 |
| Tactic | Credential Access | Credential Access | Discovery |
| Query frequency | 5 minutes | 5 minutes | 5 minutes |
| Query lookback | 10 minutes | 15 minutes | 10 minutes |
| Correlation window | 5 minutes | 10 minutes | 5 minutes |
| Detection threshold | 5 distinct usernames | 5 unique failed events | 3 distinct destination ports |
| Alert threshold | More than 0 results | More than 0 results | More than 0 results |
| Incident creation | Enabled | Enabled | Enabled |

## Entity Mapping

| Detection | Entity | Query field |
|---|---|---|
| DET-001 | IP | SourceIP |
| DET-002 | IP | SourceIP |
| DET-002 | Account | Username |
| DET-003 | IP | SourceIP |
| DET-003 | IP | DestinationIP |

## Deployment Prerequisites

- Provision a Log Analytics workspace and enable Microsoft Sentinel.
- Configure appropriate telemetry ingestion.
- Map normalized fields to the deployed table schema.
- Preserve original event timestamps and unique event identifiers.
- Adapt standalone KQL queries to the deployed tables.
- Validate ingestion latency, query performance and entity mappings.
- Include TimeGenerated and implement scheduling-aware correlation.

## Operational Considerations

Query lookback periods include additional time beyond the correlation windows to accommodate scheduled execution.

Overlapping lookback periods can generate repeated alerts. Alert deduplication, incident grouping and late-arriving telemetry handling require deployment testing.

Authorized scanning and legitimate authentication failures remain potential sources of false positives.

## Validation Status

Detection logic has been validated against controlled synthetic test cases and a mixed 100-event baseline dataset.

Sentinel deployment, scheduling behavior, production scalability and operational effectiveness have not been validated.