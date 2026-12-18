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
    D[Linux authentication logs] --> E[Splunk Enterprise]
    F[Web access logs] --> E
    C --> E
    E --> G[Search and security investigation]
```

## Security monitoring
The lab uses Linux authentication logs (`linux_secure`) and web access logs (`access_combined`) to practice event searching, authentication analysis, source IP aggregation, and investigation of suspicious activity. Findings distinguish observed evidence from unconfirmed attack hypotheses.

## Planned expansion
Future exercises may include a separate monitored workload VM, additional log sources, outage and recovery testing, and automation. These are planned capabilities, not claims of completed implementation.

## Public documentation scope
Private network addresses, credentials, and other sensitive configuration details are intentionally omitted.
