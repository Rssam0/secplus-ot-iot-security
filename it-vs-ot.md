# IT and OT, side by side

| Area | IT default | OT default | Why it differs |
| --- | --- | --- | --- |
| Priority order | Confidentiality, integrity, availability | Availability, integrity, confidentiality | Physical consequences |
| Patching | Monthly cadence with a pilot ring | Vendor-approved windows, sometimes never | Certification and safety cases |
| Scanning | Credentialed active scans | Passive monitoring | Old controllers crash under scan traffic |
| Asset life | 3 to 5 years | 15 to 25 years | Capital cost, physical install |
| Authentication | SSO and MFA | Often none on the wire | Protocols designed before the threat existed |
| Change control | Ticket and review | Ticket, review and an operations window | Production downtime costs money per minute |
| Remote access | VPN and MFA | Jump host, time-boxed, recorded | Vendor support contracts predate modern access |
| Worst case | Breach and regulatory fine | Injury, release, safety event | People are downstream of the system |

## Purdue levels, and what crosses each boundary

| Level | What lives there | What should cross the boundary |
| --- | --- | --- |
| 0 | Sensors and actuators | Nothing except field signals |
| 1 | PLCs and RTUs | Control traffic from level 2 only |
| 2 | SCADA and HMI | Read and control from level 2, none from level 4 |
| 3 | Historians, engineering workstations | Replicated data upward, no direct control downward |
| 3.5 | DMZ and firewall | Brokered data only, no pass-through sessions |
| 4 | Enterprise IT | Reporting and monitoring data |
| 5 | Internet and vendor cloud | Nothing, except through a designed remote access path |

## The two sentences to remember

1. In IT, confidentiality leads. In OT, availability and safety lead.
2. When a device cannot be patched, you move the boundary instead: segment it, monitor it passively, and control who can reach it.
