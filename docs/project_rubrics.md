# **Complete Project Rubric – Govern a Federated Retail Data Platform**

**Total: 11 Rubrics**

## ** Governance Model, Catalog & Contracts**

| **Criteria**                                                 | **Submission Requirements**                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Choose a governance model with clear accountability.**  | A governance model (centralized, federated, or hybrid) is stated with rationale referencing Cardinal's four-domain structure. A RACI matrix maps governance functions to domains with exactly one Accountable per function. A topology description shows how the central core relates to domain teams. |
| **2. Audit the data catalog and remediate governance gaps.** | The remediation code executes and the re-audit returns **0 gaps** (assert passes). The reconciliation memo identifies missing owners, classifications, retentions, and untagged PII columns. Cross-domain semantic conflicts are named and prioritized by GDPR/CSRD risk.                              |
| **3. Encode governance obligations in a data contract.**     | The contract passes schema validation (`validate_contract()` returns True). The governance block includes `pii_tags`, `retention` (ISO 8601), and at least 2 `quality_slos`. A write-up explains what downstream systems must enforce when retention and PII tags are declared.                        |

## **Data Quality & Master Data Stewardship**

| **Criteria**                                                                 | **Submission Requirements**                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **4. Interpret quality results and produce a prioritized remediation plan.** | Each failing expectation is classified as source, downstream, or quarantine. The plan prioritizes by GDPR/CSRD severity. At least one quarantine action targets PII-related failures (email/phone validity).                   |
| **5. Resolve duplicate customers with documented survivorship.**             | The adjudication code executes with explicit decisions for each ambiguous pair. A decision log documents each pair's signal, decision, and rationale. A deterministic survivorship rule is stated (which record wins and why). |

## ** Lineage, Access Control & Reporting**

| **Criteria**                                                          | **Submission Requirements**                                                                                                                                                                                                                                                                    |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **6. Trace lineage to assess breach impact and specify monitoring.**  | Shipment breach traces to `order_carbon` → `quarterly_sustainability`. Customer PII blast radius names `customer_360` and `marketing_audience`. A monitoring table lists at least 4 signals with source, threshold, and owner.                                                                 |
| **7. Configure Lake Formation access and verify enforcement.**        | `verify_step7()` shows all four personas PASS: marketing analyst (PII masked), CS rep (EU rows only), data steward (full via tag), auditor (DESCRIBE only). A policy spec documents intended access before the code. The Terraform explanation identifies the S3→Glue→LF→IAM governance chain. |
| **8. Identify a regulated-disclosure defect and trace it to source.** | The grams-vs-kg unit defect is identified as the root cause of inflated CSRD disclosures. The reconciliation delta is shown. A traceability assessment documents the defect source, lineage path, and remediation.                                                                             |

## **. Governance Operations & Architect's Brief**

| **Criteria**                                                             | **Submission Requirements**                                                                                                                                                                      |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **9. Operationalize governance through audit, triage, and remediation.** | The access-control gap assert passes (`access_control_gap: 1 → 0`). High-severity findings are triaged with an owner per signal. A dashboard spec and onboarding checklist are written.          |
| **10. Synthesize posture into an executive-ready architect's brief.**    | A 1–2 page brief includes: (1) posture assessment, (2) key tradeoffs with rationale, (3) next-quarter roadmap with 3–5 actions, and (4) references to evidence from prior steps.                 |
| **11. Complete the project against live AWS.**                           | `lf_backend()` reports live at Step 0. Notebook runs top-to-bottom without unhandled exceptions. All assertion cells pass (Step 2 = 0 gaps, Step 3 = valid, Step 7 = all PASS, Step 9 = 0 gaps). |



11 total rubric criteria

**Important:** All 11 criteria must be addressed for complete project compliance.
