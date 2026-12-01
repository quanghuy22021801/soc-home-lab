# CASE04 | ActiveMQ multi-source triage

V3 | 15–18 November 2026

**Result:** Correlated seven alert references across four evidence roles; the later model assessment #2 was accepted as suspicious by an analyst. Investigation remains open.

Canonical 18 November UTC session: E01 07:38:08 inventory (100425); E02–E03 08:20:18.882 network (100423); E04–E05 08:20:19.240/.268 HTTP (100424); E06–E07 08:20:31.557/.583 endpoint (100422). Seven references cover four roles, not seven independent sensors. pfSense clock alignment remains unverified.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../../evidence/evidence-index.csv)

## 01. 15 November | Earlier endpoint observation

![A08](evidence/A08-auditd-exec-context.png)

**A08.** The 15 November Auditd record shows successful execve in the ActiveMQ service context with a Java parent.

## 02. 18 November | Source telemetry and SIEM observations

![A04](evidence/A04-source-and-capture.png)

**A04.** Source HTTP/Suricata records and capture hashes establish evidence references; the marker timestamp is from 15 November.

![A01](evidence/A01-multi-source-alerts.png)

**A01.** Manager rows show all four rule roles; the M4 preview identifies the seven selected alert references.

## 03. 18 November | Correlation and evidence identity

![A02](evidence/A02-asset-network-preview.png)

**A02.** M4 assigns inventory to E01 and identifies E02/E03 as the same network flow.

![A03](evidence/A03-http-endpoint-preview.png)

**A03.** E04/E05 record HTTP retrieval with status 200; E06 begins the linked endpoint context.

![A07](evidence/A07-endpoint-source-map.png)

**A07.** E06/E07 share PID 549402 and parent 42222; the evidence map links each reference to its source and checksum.

## 04. 18 November | Evidence-linked assessment

![A09](evidence/A09-m4-assessment.png)

**A09.** Assessment #1 is suspicious with evidence references and explicit limitations; the later #2 review is a separate excerpt.

### Later analyst decision

Later M4 assessment #2: the supplied orchestration excerpt records suspicious, and the analyst-review excerpt records accepted with PCAP/clock limitations. This is a reviewed classification, not closure. The three supplied excerpts are conversation/export excerpts, not original Indexer, database or PCAP bytes.

[L01](evidence/case04_preview_excerpt.json) · [L02](evidence/case04_orchestrator_assessment.txt) · [L03](evidence/case04_marker_analyst_review.txt)

## Limitations

Repeated flow/PID references are not independent sensors. The old marker cannot prove fresh creation; capture binaries are absent. Model review is not exploit attribution, remediation or closure.
