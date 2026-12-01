# AI-assisted SOC automation

V3 | M1–M4.7

**Result:** Built an evidence-linked collector, structured investigation, human-reviewed AI triage and an observed repeat-handling cycle.

M1 reads Indexer and stores deduplicated SQLite evidence with checksums; M2 forms candidates; M3 classifies with evidence references and human review; M3.2 displays the mapping; M4 links multiple roles; M4.7 repeats collection and correlation. The earlier and later data sets are kept separate.

**[Technical brief (PDF)](technical-brief.pdf)** · [Evidence index](../evidence/evidence-index.csv)

[Source snapshot comparison](source-review.md) · [Multi-source investigation](../investigations/CASE04-activemq/README.md)

## 01. M1–M2 | Initial collection and investigation

![T01](evidence/T01-collector-health.png)

**T01.** Indexer read and pagination checks pass; legacy CA compatibility and Scroll cleanup 403 remain warnings.

![T03](evidence/T03-m2-candidate.png)

**T03.** Six alert hashes verify with zero failures and M2 creates one live candidate at score 46 MEDIUM.

## 02. M3 | Initial assessment, enrichment and human review

![T04](evidence/T04-insufficient-evidence.png)

**T04.** The first single-source assessment returns insufficient_evidence, motivating enrichment.

![T05](evidence/T05-enriched-triage.png)

**T05.** Enriched process context changes assessment #2 to suspicious; this is triage, not proof of exploitation.

![T06](evidence/T06-m3-review.png)

**T06.** The analyst accepts assessment #2 and requests network correlation for full attribution.

## 03. M3.2 | Workbench

![T02](evidence/T02-workbench-source-map.png)

**T02.** The Workbench displays source_id and SHA-256 for analyst inspection.

## 04. M4 | Later multi-source collection

![A05](evidence/A05-collector-backfill.png)

**A05.** Later backfill reaches 16 unique alerts and verifies 16 hashes with zero failures.

## 05. M4.7 | Observed repeat handling

![A06](evidence/A06-automation-cycle.png)

**A06.** M4.7 records successful cycles and skips unchanged previously assessed evidence.

## Limitations

Model review is not incident closure. Fresh-incident, reboot/login and operational acceptance remain pending; full Python source is reserved for the separate automation repository.
