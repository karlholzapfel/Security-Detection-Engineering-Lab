# Security Detection Engineering Lab

## Overview

A hands-on detection engineering project for the fictional Northstar Financial Services enterprise, focused on developing, validating, tuning, and documenting security detections using Kusto Query Language (KQL).

## Objectives

- Develop three behavioral security detections.
- Map detection logic to MITRE ATT&CK.
- Validate detections against controlled synthetic telemetry.
- Measure detection accuracy and identify limitations.
- Document proposed Microsoft Sentinel analytics rules.

## Environment

- Azure Data Explorer
- Kusto Query Language (KQL)
- Visual Studio Code
- Git and GitHub
- Synthetic security telemetry

## Detection Catalog

| ID | Detection | Status |
|---|---|---|
| DET-001 | Password Spraying | Initial validation complete — tuning pending |
| DET-002 | Successful Authentication Following Repeated Failures | Initial validation complete — tuning pending |
| DET-003 | Suspicious Network Activity | Initial validation complete - tuning pending |

## Scope and Limitations

All telemetry is synthetic. Detection logic is tested using Azure Data Explorer. Microsoft Sentinel deployment configurations are proposed, not deployed or validated in production.