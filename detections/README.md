# Detection engineering and validation

V1–V3 | Custom rules

**Result:** Validated SSH correlation, Windows behavioral rules, tiered Next.js signals and multi-source ActiveMQ telemetry; documented the Apache rule gap.

Detection workflow: source field inspection, decoder/rule logic, controlled validation and analyst interpretation. Individual/threshold SSH rules 111020/111021; Windows 100313/100311; Next.js 100410–100412; ActiveMQ 100422–100425; Apache 100524 remains unvalidated. The matrix separates detection matches from telemetry and configuration-only rules.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../evidence/evidence-index.csv)

[Rule artifacts and provenance](wazuh/README.md)

## Detection coverage

| Rule ID | Detection / telemetry | MITRE ATT&CK | Validation and evidence |
|---|---|---|---|
| 111020 | SSH failed authentication for the lab user | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) (signal) | Live match · [S03](../investigations/CASE01-ssh/evidence/S03-ssh-alerts.png) |
| 111021 | Repeated SSH failures from same source (5/120 s) | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Live correlation · [M06](../monitoring/evidence/M06-ssh-correlation.png) |
| 100311 | Discovery tools launched by user-writable command script | [T1033](https://attack.mitre.org/techniques/T1033/), [T1016](https://attack.mitre.org/techniques/T1016/), [T1082](https://attack.mitre.org/techniques/T1082/) (command-specific) | Live positive control · [W05](../investigations/CASE02-windows/evidence/W05-rule-100311.png) |
| 100313 | curl HTTP upload command | [T1048](https://attack.mitre.org/techniques/T1048/) (potential) | Live positive control · [W04](../investigations/CASE02-windows/evidence/W04-rule-100313.png) |
| 100410 | Next.js internal middleware header present | [T1190](https://attack.mitre.org/techniques/T1190/) (contextual) | Live positive control · [N03](../investigations/CASE03-nextjs/evidence/N03-application-alerts.png) |
| 100411 | Next.js exploitation-like header pattern | [T1190](https://attack.mitre.org/techniques/T1190/) (contextual) | Live positive control · [N03](../investigations/CASE03-nextjs/evidence/N03-application-alerts.png) |
| 100412 | Next.js pattern with HTTP 2xx; possible bypass | [T1190](https://attack.mitre.org/techniques/T1190/) (contextual) | Live positive control · [N03](../investigations/CASE03-nextjs/evidence/N03-application-alerts.png) |
| 100422 | Auditd execution in ActiveMQ service context | No standalone technique; supports investigation | Live match · [A01](../investigations/CASE04-activemq/evidence/A01-multi-source-alerts.png) |
| 100423 | Suricata ActiveMQ OpenWire signature SID 10046604 | [T1190](https://attack.mitre.org/techniques/T1190/) (contextual) | Logtest + live match · [A01](../investigations/CASE04-activemq/evidence/A01-multi-source-alerts.png) |
| 100424 | HTTP access telemetry in ActiveMQ case | [T1105](https://attack.mitre.org/techniques/T1105/) (possible transfer context) | Live telemetry match · [A03](../investigations/CASE04-activemq/evidence/A03-http-endpoint-preview.png) |
| 100425 | Docker inventory / asset context | None — inventory | Live context record · [A02](../investigations/CASE04-activemq/evidence/A02-asset-network-preview.png) |
| 100524 | Apache HTTP request telemetry | None — baseline telemetry | Configured; no live match · [P02](../investigations/CASE05-apache/evidence/P02-apache-rule-gap.png) |

ATT&CK mapping is an analyst interpretation of the behavior, not a claim that a technique or compromise was proven by a rule match. T1190 is an analogous service-exploitation scenario in the isolated lab, not evidence of Internet exposure. No end-to-end exfiltration follows from the loopback control. Inventory and generic telemetry do not imply malicious activity.

## 01. Parser and SSH correlation logic

![D01](evidence/D01-logtest-marker.png)

**D01.** wazuh-logtest extracts the JSON marker and matches 111001, validating the parser/rule unit test.

![D03](evidence/D03-ssh-rule-config.png)

**D03.** The displayed Manager XML links rule 111021 to 111020 with frequency 5, timeframe 120 and same_srcip.

![M06](../monitoring/evidence/M06-ssh-correlation.png)

**M06.** Rules 111020 and 111021 match failures from .20; the threshold alert verifies same-source correlation.

## 02. Windows behavioral detection

![W04](../investigations/CASE02-windows/evidence/W04-rule-100313.png)

**W04.** Rule 100313 level 8 matches the 5 November controlled upload command to loopback, not a successful transfer.

![W10](../investigations/CASE02-windows/evidence/W10-raw-parent-field.png)

**W10.** The archived Event 1 exposes parentCommandLine, the decoded field required for rule 100311.

![W05](../investigations/CASE02-windows/evidence/W05-rule-100311.png)

**W05.** Three live rule 100311 level 7 alerts match discovery processes with the AppData script parent.

## 03. Application-layer signals

![N09](../investigations/CASE03-nextjs/evidence/N09-control-matrix.png)

**N09.** The separate control matrix records 403 for normal/unknown/attempt and 200 for bypass.

![N03](../investigations/CASE03-nextjs/evidence/N03-application-alerts.png)

**N03.** Wazuh 100410, 100411 and 100412 match the three tiered controls with HTTP status 403, 403 and 200.

## 04. Network rule test and live observations

![D02](evidence/D02-suricata-logtest.png)

**D02.** EVE SID 10046604 maps to Wazuh 100423 level 10 in logtest; the Suricata action is allowed.

![A01](../investigations/CASE04-activemq/evidence/A01-multi-source-alerts.png)

**A01.** Manager rows show all four rule roles; the M4 preview identifies the seven selected alert references.

## 05. Unresolved rule match

![P02](../investigations/CASE05-apache/evidence/P02-apache-rule-gap.png)

**P02.** Rule 100524 is configured but no matching rows are visible; its expression may exclude the root request.

## Limitations

Unit tests, source events, live matches and inventory context are different evidence classes. No complete deployable rule set or detection accuracy is claimed.
