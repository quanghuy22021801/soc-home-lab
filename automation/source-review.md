# Source snapshot provenance

Compared supplied source.zip Python files with the V3 source-evidence snapshot, byte for byte. This is a source consistency check, not a runtime test.

| File | Comparison |
|---|---|
| `ai_triage.py` | Identical SHA-256 |
| `collect.py` | Identical SHA-256 |
| `collector.py` | Identical SHA-256 |
| `investigate.py` | Identical SHA-256 |
| `investigation.py` | Identical SHA-256 |
| `m4_ai.py` | Identical SHA-256 |
| `m4_engine.py` | Identical SHA-256 |
| `m4_orchestrator.py` | Identical SHA-256 |
| `pages/1_M4_Multi_Source.py` | Identical SHA-256 |
| `workbench.py` | Identical SHA-256 |

The supplied offline test transcript reports 40 passed and 1 skipped. No new execution against the live lab was performed for this portfolio. Source, configs and patches are intentionally retained outside this repository for the separate automation project.
