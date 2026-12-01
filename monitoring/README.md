# Security monitoring and telemetry

V1.3 | October 2026

**Result:** Established source-side HTTP, SSH and Windows telemetry; verified selected Wazuh records, tagged offline Suricata ingestion and a 26-record alert export.

Wazuh 4.14.6 with Ubuntu agent 001 and rebuilt Windows agent 005. Native Windows Security/Sysmon/PowerShell records, Linux journal, HTTP logs and the offline Suricata exercise are independently validated. Auditd service-context execution is shown in CASE04, not claimed from the initial V1 audit status.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../evidence/evidence-index.csv)

## 01. Linux service and audit readiness

![M19](evidence/M19-http-source-logs.png)

**M19.** HTTP access JSON records status, method and URI matching the benign health/fixture requests.

![M20](evidence/M20-linux-audit-readiness.png)

**M20.** Auditd is enabled, but no rules are loaded; this establishes readiness rather than execution coverage.

## 02. Linux authentication and correlation

![M05](evidence/M05-ssh-journal.png)

**M05.** The journal shows an earlier successful .40 login and later .20 failures followed by a .20 success; these are distinct sources.

![M06](evidence/M06-ssh-correlation.png)

**M06.** Rules 111020 and 111021 match failures from .20; the threshold alert verifies same-source correlation.

![M08](evidence/M08-ssh-dashboard-detail.png)

**M08.** The expanded Wazuh alert preserves SSH source, username and agent fields for analyst triage.

## 03. HTTP state validation

![M04](evidence/M04-http-restoration.png)

**M04.** HTTP 503 changes to 200 after service restoration; this verifies the controlled service-state change.

## 04. Windows sensor and native event sources

![M01](evidence/M01-sysmon-running.png)

**M01.** Sysmon64 is Running with Automatic startup, establishing endpoint sensor readiness.

![M16](evidence/M16-process-audit-4688.png)

**M16.** Event 4688 includes a process command line after audit policy configuration.

![M02](evidence/M02-powershell-4104.png)

**M02.** Event 4104 contains the benign recovery marker, validating local PowerShell script-block visibility.

![M22](evidence/M22-scriptblock-original-c04.png)

**M22.** Event 4104 record 6530 captures the original benign HTTP script; later query blocks are analyst activity.

## 05. RDP policy and authentication

![M21](evidence/M21-rdp-listener-policy.png)

**M21.** TCP/3389 is listening and the displayed inbound allow rule restricts the intended test source.

![M14](evidence/M14-rdp-success-event.png)

**M14.** Windows 4624 Type 10 records successful remote interactive authentication from .40.

![M15](evidence/M15-rdp-failure-event.png)

**M15.** Windows 4625 Type 3 records a failed authentication from .40, with status and substatus.

![M03](evidence/M03-rdp-siem.png)

**M03.** Three Wazuh 60122 rows from agent 005 show failed Type 3 authentication from .40.

## 06. Packet capture and tagged offline replay

![M07](evidence/M07-capture-metadata.png)

**M07.** capinfos records 20 packets and capture checksums; the metadata identifies the retained capture reference.

![M09](evidence/M09-suricata-offline.png)

**M09.** Suricata SID 9000001 appears in a tagged offline replay record, identifying the tested signature.

![M10](evidence/M10-suricata-ingestion.png)

**M10.** Wazuh 86601 receives that offline replay with the same run identifier, verifying ingestion.

## 07. Historical retrieval and selected evidence export

![M18](evidence/M18-log-rotation.png)

**M18.** Current alerts.json and rotated archives demonstrate where historical records can be retrieved.

![M17](evidence/M17-verified-jsonl-export.png)

**M17.** The selected JSONL export contains 26 alert rows, including SSH and Windows authentication records.

![M13](evidence/M13-alert-export.png)

**M13.** The selected alert export includes successful RDP, failed logon and process/file-related records.

## Limitations

This is a capability-by-capability walkthrough, not a single incident timeline. Zeek is reported in the original documentation but the supplied purported Zeek screenshots show SSH; no independent Zeek result is claimed.
