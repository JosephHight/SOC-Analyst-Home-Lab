# Home Lab Architecture

## Overview
This home lab provides a hands-on environment for developing security operations, log analysis, and incident investigation skills.

## Host and virtualization
| Component | Configuration |
| --- | --- |
| Host | Dell OptiPlex 7060 SFF |
| Host operating system | Windows 11 Pro |
| Host memory | 32 GB RAM |
| Hypervisor | Microsoft Hyper-V |
| Virtual machine | Splunk Lab |
| Guest operating system | Ubuntu 24.04 LTS |
| Guest memory | 12 GB RAM |
| Virtual disk | 100 GB |
| SIEM | Splunk Enterprise |

## Logical architecture
```mermaid
flowchart TD
    A[Windows 11 Pro host] --> B[Hyper-V]
    B --> C[Ubuntu Splunk Lab VM]
    C --> E[Splunk Enterprise]
    A --> W[Windows Event Logs and Sysmon]
    W --> U[Splunk Universal Forwarder]
    U --> E
    D[Linux authentication logs] --> E
    F[Web access logs] --> E
    E --> G[Search, correlation, alerts and dashboards]
    G --> H[Incident investigation and reporting]
```

## Security monitoring
The lab uses Linux authentication logs (`linux_secure`) and web access logs (`access_combined`) to practice event searching, authentication analysis, source IP aggregation, and investigation of suspicious activity. Findings distinguish observed evidence from unconfirmed attack hypotheses.

### Monitoring expansion — December 18, 2026
- Deployed the Splunk Universal Forwarder for Windows telemetry.
- Ingested Windows Application, Security, and System event logs.
- Added Sysmon process and network monitoring.
- Established live Windows and Ubuntu security-log ingestion.
- Practiced cross-platform authentication correlation in Splunk.
- Developed detection searches, alerts, and dashboards for security monitoring.
- Conducted and documented the SOC-001 incident investigation and reporting exercise.

### Validation status
Alert-throttling validation remains outstanding. Lab exercises are not represented as production security operations.

## Planned expansion
Future exercises may include a separate monitored workload VM, additional log sources, outage and recovery testing, and automation. These are planned capabilities, not claims of completed implementation.

## Public documentation scope
Private network addresses, credentials, and other sensitive configuration details are intentionally omitted.
