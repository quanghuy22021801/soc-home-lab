# Wazuh rule artifacts

The files below preserve the visible or documented rule logic. They are **review excerpts**, not a complete or deployable Manager export. Original grouping, dependencies and installed revision must be verified against the Manager.

| Rule IDs | Artifact | Provenance |
|---|---|---|
| 111020, 111021 | [XML excerpt](111020-111021-review.xml) | [D03: Manager configuration screenshot](../evidence/D03-ssh-rule-config.png); neutral XML wrapper added for review |
| 100311 | [XML excerpt](100311-review.xml) | V2.1 Final report, section 6.2; [live validation W05](../../investigations/CASE02-windows/evidence/W05-rule-100311.png) |
| 100524 | [XML excerpt](100524-review.xml) | [P02: Manager configuration screenshot](../../investigations/CASE05-apache/evidence/P02-apache-rule-gap.png); historical candidate, not validated |
| 100313, 100410–100412, 100422–100425 | Full XML not supplied | [Detection coverage and observed alert evidence](../README.md) |

The validation record and source availability are independent: a live alert can establish a rule match even when the exact original XML is unavailable. No missing definitions have been reconstructed as if they were exports.
