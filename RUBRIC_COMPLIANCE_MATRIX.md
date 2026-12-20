# Rubric Compliance Matrix

Review date: 2026-12-20. Status values are only `PASS`, `FAIL`, or `PENDING AWS LIVE VERIFICATION`.

Local notebook execution succeeded on `GovernedCatalog`. Live AWS was not available in this workspace.

| Rubric | Criterion | Evidence location | Expected result | Actual result | Status | Remaining issue |
|---|---|---|---|---|---|---|
| 1 | Choose a governance model with clear accountability | `solution/project.ipynb` cells 6–8 | Federated/hybrid/centralized choice with four-domain rationale, RACI with one Accountable per function, topology of central core and domains | Federated model with thin central core; RACI includes Central Data Governance and one Accountable per function; Mermaid topology plus gates and escalation | PASS | None for the written criterion |
| 2 | Audit the data catalog and remediate governance gaps | Cells 10–16 | Remediation executes, re-audit = 0, memo covers owners/classifications/retentions/untagged PII, conflicts ranked by GDPR/CSRD | Local audit 14 → 0 and assertion passed. Memo documents the gaps and conflicts. Live Glue was not executed | PENDING AWS LIVE VERIFICATION | Re-run Step 2 in Vocareum with `CARDINAL_LF_LIVE=1` and confirm Glue metadata, not only the local mirror |
| 3 | Encode governance obligations in a data contract | Cells 18–20 | `validate_contract()` True; `pii_tags`; ISO 8601 retention; ≥2 `quality_slos`; downstream enforcement write-up | Extended contract valid True; `pii_tags=['customer_id']`; `retention='P7Y'`; three SLOs; propagation write-up present | PASS | None |
| 4 | Interpret quality results and produce a prioritized remediation plan | Cells 22–25 | Each failure classified source/downstream/quarantine; GDPR/CSRD priority; PII email/phone quarantine | 8 failures classified; email and phone quarantined; plan uses executed percentages | PASS | None |
| 5 | Resolve duplicate customers with documented survivorship | Cells 27–29 | Adjudication executes; every ambiguous pair decided; decision log with signal, decision, rationale; deterministic survivorship | 6/6 ambiguous pairs accepted; per-pair log with score 0.80; lowest `customer_id` wins | PASS | None |
| 6 | Trace lineage to assess breach impact and specify monitoring | Cells 31–34 | Shipment → `order_carbon` → `quarterly_sustainability`; customer blast radius names `customer_360` and `marketing_audience`; ≥4 monitoring signals with source, threshold, owner | Executed traces match; monitoring table has 6 signals | PASS | None |
| 7 | Configure Lake Formation access and verify enforcement | Cells 36–41 | Policy spec before code; four personas PASS; Terraform S3→Glue→LF→IAM explanation | Policy spec present; local `verify_step7()` all PASS; Terraform note matches `main.tf`. Live Athena assume-role was not executed | PENDING AWS LIVE VERIFICATION | Re-run Step 7 live and confirm Athena persona queries |
| 8 | Identify a regulated-disclosure defect and trace it to source | Cells 43–45 | Grams-vs-kg root cause; inflated CSRD figure; reconciliation delta; source, lineage, remediation | 25/1104 shipments; disclosed 133357.3 vs recomputed 5477.2; delta 127880.1; lineage and remediation documented | PASS | None |
| 9 | Operationalize governance through audit, triage, and remediation | Cells 47–51 | Access-control gap 1 → 0; high-severity findings owned; dashboard; onboarding checklist | Local audit printed `access_control_gap: 1 -> 0`; high findings have owners; dashboard and 13-item checklist written. Live LF remediation not executed | PENDING AWS LIVE VERIFICATION | Re-run Step 9 live against Glue/Lake Formation state |
| 10 | Synthesize posture into an executive-ready Architect's Brief | Cell 53 | 1–2 pages; posture; tradeoffs; 3–5 roadmap actions; evidence from prior steps | Brief includes posture, five tradeoffs, five roadmap actions, evidence trail, and local vs pending AWS status | PASS | Update the brief after a successful live AWS run |
| 11 | Complete the project against live AWS | Cell 3 and assertion cells | `lf_backend()` reports live; notebook runs top-to-bottom; Step 2 = 0; Step 3 valid; Step 7 all PASS; Step 9 = 0 gaps | Local run completed with no exceptions and local assertions passed. Step 0 printed `Backend: local -> GovernedCatalog` | PENDING AWS LIVE VERIFICATION | Execute the Vocareum checklist in `AWS_LIVE_VERIFICATION_GUIDE.md` |

## Summary

- PASS: 1, 3, 4, 5, 6, 8, 10
- PENDING AWS LIVE VERIFICATION: 2, 7, 9, 11
- FAIL: none

The project is locally complete and not yet fully submission-ready for the live AWS criteria.
