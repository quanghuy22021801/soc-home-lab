# SOC Home Lab | Detection & Incident Investigation

**SOC Analyst portfolio · Wazuh · pfSense · Windows/Linux · Suricata · Python**

Built an enterprise-style VMware lab to collect security telemetry, develop and validate behavioral rules, investigate controlled security scenarios and verify scoped response actions. Extended the workflow with evidence-linked AI triage and analyst review.

## Key results

| Capability | Demonstrated outcome |
|---|---|
| Monitoring | Windows, Linux and network telemetry; selected 26-alert export; offline Suricata ingestion |
| Detection engineering | Live SSH correlation, Windows behavioral detections, tiered Next.js alerts and ActiveMQ telemetry |
| Incident response | Verified RDP/HTTP blocks, registry cleanup and lab account disablement |
| Remediation | Next.js unauthorized 403 → controlled 200 → patched 403; authorized 200 |
| SOC automation | Seven alert references across four evidence roles; suspicious assessment accepted by analyst |

**Start here:** [Detection matrix & ATT&CK mapping](detections/README.md#detection-coverage) · [Rule artifacts](detections/wazuh/README.md) · [Featured Windows investigation](investigations/CASE02-windows/README.md)

## Investigations

| Case study | Outcome | Technical brief |
|---|---|---|
| [01 — SSH](investigations/CASE01-ssh/README.md) | Six failures, one accepted login; correlation validated; scoped connectivity change | [PDF](investigations/CASE01-ssh/technical-brief.pdf) |
| [02 — Windows](investigations/CASE02-windows/README.md) | Two live rule matches; synthetic archive receipt; scoped containment and cleanup | [PDF](investigations/CASE02-windows/technical-brief.pdf) |
| [03 — Next.js](investigations/CASE03-nextjs/README.md) | Three live rule matches; mitigation and patch retested | [PDF](investigations/CASE03-nextjs/technical-brief.pdf) |
| [04 — ActiveMQ](investigations/CASE04-activemq/README.md) | Multi-source correlation; reviewed suspicious assessment; closure pending | [PDF](investigations/CASE04-activemq/technical-brief.pdf) |
| [05 — Apache](investigations/CASE05-apache/README.md) | HTTP baseline 200; rule 100524 not live-validated | [PDF](investigations/CASE05-apache/technical-brief.pdf) |

## Architecture

![Logical V2/V3 architecture](architecture/data-flow.svg)

[Architecture](architecture/README.md) · [Monitoring](monitoring/README.md) · [Network controls](network-security/README.md) · [AI-SOC automation](automation/README.md)

## Network redesign (V4)

The investigations above were captured on the original SOC network (V1–V3). A later checkpoint redesigns the lab into six pfSense-routed zones; see [SOC Lab Network Segmentation](https://github.com/quanghuy22021801/soc-lab-network-segmentation). Case results were not re-run on the new network.

## Evidence & documentation

[All technical briefs](reports/README.md) · [Evidence register and checksums](evidence/README.md) · [Version history](CHANGELOG.md)

V1.3–V3, October–November 2026. Authorized, synthetic lab data only. Historical results are scoped to the recorded tests; alert matches and analyst review do not imply incident closure.
