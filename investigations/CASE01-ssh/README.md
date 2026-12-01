# CASE01 | SSH investigation

V2.1 | 2–3 November 2026

**Result:** Investigated six failed SSH authentications and one accepted lab login, validated SIEM correlation and observed a scoped TCP/22 connectivity change.

Analyst disposition: repeated password failures warrant triage (ATT&CK T1110 is consistent with the controlled exercise). Validate source identity, authorization and session activity before escalating. An accepted password in a lab does not establish theft.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../../evidence/evidence-index.csv)

## 01. Prior firewall telemetry

![S01](evidence/S01-firewall-ingestion.png)

**S01.** Wazuh 100210 records a blocked TEST-to-Manager flow; it verifies firewall ingestion, not the later SSH block.

## 02. Source authentication and SIEM triage

![S02](evidence/S02-ssh-authentication.png)

**S02.** Ubuntu records six failed passwords and one accepted login from the same controlled source.

![S03](evidence/S03-ssh-alerts.png)

**S03.** Wazuh 111020/111021 records the SSH failures and same-source correlation from .40.

## 03. Scoped containment retest

![S04](evidence/S04-ssh-containment.png)

**S04.** TCP/22 changes from successful connection to timeout, demonstrating scoped reachability change.

## Limitations

Firewall ingestion and SSH authentication are separate flows; the exact matched deny/recovery records are missing. Repeated failures and a lab login do not establish stolen credentials.
