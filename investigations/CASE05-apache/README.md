# CASE05 | Apache HTTP telemetry

V3 | 19 November 2026

**Result:** Apache HTTP baseline returned 200; the proposed Wazuh rule 100524 did not produce an observed live match.

The expected Docker JSON to agent to Manager path is not yet fully verified. Inspect the actual access-log record and decoder output before modifying the expression; then run positive and negative tests.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../../evidence/evidence-index.csv)

## 01. Service baseline

![P01](evidence/P01-apache-baseline.png)

**P01.** Apache 2.4.50 is running and the baseline HTTP HEAD request returns 200.

## 02. Detection gap

![P02](evidence/P02-apache-rule-gap.png)

**P02.** Rule 100524 is configured but no matching rows are visible; its expression may exclude the root request.

## Limitations

HTTP 200 only verifies baseline availability. Actual Docker JSON, decoder output and a live rule match are still required; no exploitation or root cause is established.
