# Implementation Plan — Govern a Federated Retail Data Platform

Inspection date: 2026-12-20. Source of truth: `docs/project_instructions.md`, `docs/project_rubrics.md`, and the files under `solution/`.

This workspace is the reviewer solution repository. `solution/project.ipynb` already contains filled student code and write-ups. Every code cell currently has `execution_count: null` and no outputs. The chosen path is: keep the existing notebook, close remaining gaps, execute locally, and leave live AWS verification pending for the Vocareum lab.

## 1. Repository structure

```text
Ucity_Govern-a-Federated-Retail-Data-Platform/
├── docs/
│   ├── project_instructions.md
│   └── project_rubrics.md
├── solution/
│   ├── terraform/governed-data-product/main.tf
│   ├── aws_backend.py
│   ├── governance_toolkit.py
│   ├── project.ipynb
│   ├── README.md
│   ├── requirements.txt
│   ├── seed_data.py
│   ├── setup_aws.py
│   └── Untitled.ipynb
├── Project_Creation_Guidance.md
└── README.md
```

`solution/Untitled.ipynb` is an empty scratch notebook and is not part of the submission.

## 2. File descriptions

| Path | Role | Edit policy |
|---|---|---|
| `solution/project.ipynb` | Primary submission artifact. 56 cells (30 markdown, 26 code). | Complete student cells and deliverables. Preserve architecture, assertions, and provided helpers. |
| `solution/governance_toolkit.py` | Provided governance engine and `make_catalog()` / `lf_backend()`. | Do not change unless a real defect is proven. |
| `solution/aws_backend.py` | Provided live Glue / Lake Formation / Athena backend. | Preserve real AWS behavior. |
| `solution/seed_data.py` | Deterministic seed (`SEED=42`) with intentional quality, consent, duplicate, and carbon-unit defects. | Preserve original seed and failures. |
| `solution/setup_aws.py` | Provisioner-side seeder. Not a learner script. | Do not run without authorized provisioning. |
| `solution/requirements.txt` | Python >= 3.11; tested on 3.12.3. | Avoid unnecessary version changes. |
| `solution/terraform/governed-data-product/main.tf` | Provided read-only IaC for Step 7. | Read and explain only. Do not apply. |
| `solution/README.md` | Reviewer notes for the answer key. | Reference only. |

## 3. Backend and execution requirements

`lf_backend()` returns `"live"` only when `CARDINAL_LF_LIVE=1`, `awswrangler` imports, and STS identity succeeds. Otherwise it returns `"local"`. `make_catalog()` then returns `AwsGovernedCatalog` or `GovernedCatalog`.

| Mode | Requirement | What it can prove |
|---|---|---|
| Local | `CARDINAL_LF_LIVE` unset | Contract, quality, MDM, lineage, carbon reconciliation, local grant enforcement |
| Live AWS | Vocareum lab, `CARDINAL_LF_LIVE=1`, credentials, Glue DB, persona roles, Athena | Step 0 live backend, Step 2 Glue audit/remediation, Step 7 Athena persona checks, Step 9 live governance audit |

Local success is labeled **LOCAL PASS**. Live AWS success is labeled **AWS LIVE PASS**. Missing live evidence is **PENDING AWS LIVE VERIFICATION**.

Current machine state at inspection: Python 3.14.6 is the default interpreter; Python 3.12 is available. No AWS CLI, no credentials, `CARDINAL_LF_LIVE` unset. Live verification is pending the Vocareum lab.

## 4. Inspected APIs students must use

Do not guess signatures. The notebook already calls these provided methods:

- Catalog: `catalog_audit()`, `semantic_conflicts()`, `set_table_metadata(table, owner=..., classification=..., retention=...)`, `tag_column(table, column, classification)`
- Contract: `base_contract()`, `validate_contract(contract) -> (ok, errors)`
- Quality: `run_quality_suite()`
- MDM: `resolve_customers()`, `apply_adjudications(match, decisions)` with `'accept'` / `'reject'`
- Lineage: `lineage.events()`, `simulate_breach()`, `trace_downstream()`, `trace_upstream()`
- Access: `grant_columns()`, `create_row_filter()`, `grant_rows()`, `assign_tag()`, `grant_by_tag()`, `grant_describe_only()`, `verify_step7(gc)`
- Reporting: `run_sustainability_report()`
- Operations: `governance_audit(contracts_valid=True)`

## 5. Notebook cell index

All 26 code cells are currently unexecuted. Literal unfilled `TODO(you)` cells are gone; student work is tagged `solution`.

| Cell | Type | Step | Status | Existing content | Dependencies | Expected output | Rubric | Execution |
|---|---|---|---|---|---|---|---|---|
| 0 | md | Intro | Provided | Capstone brief | — | — | — | Local |
| 1 | md | Intro | Provided | Backend note | — | — | 11 | Local / AWS |
| 2 | md | 0 | Provided | Setup prompt | — | — | 11 | Local / AWS |
| 3 | code | 0 | Provided | `make_catalog()`, `lf_backend()` | toolkit | `Backend: local -> GovernedCatalog` or live equivalent | 11 | Local now; AWS later |
| 4 | md | 1 | Provided | Governance-model prompt | — | — | 1 | Local |
| 5 | code | 1 | Provided | Domain/table/owner overview | Step 0 | Domain inventory | 1 | Local |
| 6 | md | 1 | Filled; gap-fill | Federated model decision | Cell 5 | Written decision | 1 | Local |
| 7 | md | 1 | Filled; gap-fill | RACI | Cell 6 | One Accountable per function | 1 | Local |
| 8 | md | 1 | Filled; gap-fill | Mermaid topology | Cell 6 | Central core + four domains | 1 | Local |
| 9 | md | 2 | Provided | Catalog audit prompt | — | — | 2, 11 | AWS required for grade |
| 10 | code | 2 | Provided | `catalog_audit()` | Step 0 | Initial gap table (14 locally) | 2 | Local / AWS |
| 11 | code | 2 | Provided | `semantic_conflicts()` | Step 0 | 3 conflicts | 2 | Local / AWS |
| 12 | code | 2 | Filled | Gap summary groupby | Cell 10 | Counts by domain/gap type | 2 | Local / AWS |
| 13 | md | 2 | Provided | Remediation helper instructions | — | — | 2 | Local / AWS |
| 14 | code | 2 | Filled | Metadata and PII-tag remediation | Cells 10–13 | Writes catalog metadata | 2 | Local now; Glue later |
| 15 | code | 2 | Provided | Re-audit + `assert len(re_audit)==0` | Cell 14 | 0 gaps | 2, 11 | Local / AWS |
| 16 | md | 2 | Filled; gap-fill after run | Reconciliation memo | Cells 10–15 | Gap memo from actual output | 2 | Local / AWS |
| 17 | md | 3 | Provided | Contract prompt | — | — | 3 | Local |
| 18 | code | 3 | Provided | Base contract fails validator | toolkit | `ok=False` | 3 | Local |
| 19 | code | 3 | Filled | Governance block + assert | Cell 18 | `validate_contract()` True | 3, 11 | Local |
| 20 | md | 3 | Filled; gap-fill | Policy-propagation write-up | Cell 19 | Downstream enforcement | 3 | Local |
| 21 | md | 4 | Provided | Quality prompt | — | — | 4 | Local |
| 22 | code | 4 | Provided | `run_quality_suite()` | Step 0 | 8 of 9 fail | 4 | Local |
| 23 | code | 4 | Provided | Dimension rollup | Cell 22 | Six-dimension summary | 4 | Local |
| 24 | code | 4 | Filled | source/downstream/quarantine map | Cell 22 | Strategy per failure | 4 | Local |
| 25 | md | 4 | Filled; gap-fill after run | Remediation plan | Cells 22–24 | Per-failure plan + PII quarantine | 4 | Local |
| 26 | md | 5 | Provided | MDM prompt | — | — | 5 | Local |
| 27 | code | 5 | Provided | `resolve_customers()` | Step 0 | 2 auto-merge, 6 ambiguous | 5 | Local |
| 28 | code | 5 | Filled | Adjudicate 6 pairs as accept | Cell 27 | Merge outcome | 5 | Local |
| 29 | md | 5 | Filled; gap-fill | Decision log + survivorship | Cells 27–28 | Per-pair log | 5 | Local |
| 30 | md | 6 | Provided | Lineage prompt | — | — | 6 | Local |
| 31 | code | 6 | Provided | Lineage events and Mermaid | Step 0 | Jobs and datasets | 6 | Local |
| 32 | code | 6 | Provided | `simulate_breach("shipment")` | Cell 31 | Downstream carbon products | 6 | Local |
| 33 | code | 6 | Filled | Customer blast radius + report sources | Cell 31 | `customer_360`, `marketing_audience` | 6 | Local |
| 34 | md | 6 | Filled; gap-fill | Monitoring specification | Cells 31–33 | >=4 signals | 6 | Local |
| 35 | md | 7 | Provided | Access-control prompt | — | — | 7, 11 | AWS required for grade |
| 36 | md | 7 | Filled | Policy spec before grants | — | Four-persona spec | 7 | Local |
| 37 | code | 7 | Provided | Empty grant state | Step 0 | Backend + empty grants | 7 | Local / AWS |
| 38 | code | 7 | Filled | Four persona grants | Cell 36 | Grants applied | 7 | Local now; LF later |
| 39 | code | 7 | Provided | `verify_step7(gc)` | Cell 38 | Four PASS rows | 7, 11 | Local / AWS |
| 40 | md | 7 | Provided | Terraform read prompt | — | — | 7 | Local |
| 41 | md | 7 | Filled; gap-fill | Terraform explanation | `main.tf` | S3→Glue→LF→IAM chain | 7 | Local |
| 42 | md | 8 | Provided | CSRD prompt | — | — | 8 | Local |
| 43 | code | 8 | Provided | Sustainability report | Step 0 | Quarterly + reconciliation | 8 | Local |
| 44 | code | 8 | Filled | Grams-vs-kg trace | Cell 43 | Suspect rows and deltas | 8 | Local |
| 45 | md | 8 | Filled; gap-fill after run | Metric + traceability | Cells 43–44 | Defect, delta, lineage | 8 | Local |
| 46 | md | 9 | Provided | Governance operations prompt | — | — | 9, 11 | AWS required for grade |
| 47 | code | 9 | Provided | `governance_audit(contracts_valid=True)` | Steps 2–8 | Findings table | 9 | Local / AWS |
| 48 | code | 9 | Filled; gap-fill | High-severity triage | Cell 47 | Owner per high signal | 9 | Local / AWS |
| 49 | md | 9 | Provided | Access-gap remediation prompt | — | — | 9 | Local / AWS |
| 50 | code | 9 | Filled | Tag `campaign_membership`, deny `cust_ref`, assert 0 | Cells 47–49 | `1 -> 0` | 9, 11 | Local now; LF later |
| 51 | md | 9 | Filled; gap-fill | Dashboard + onboarding | Cells 47–50 | Dashboard and checklist | 9 | Local |
| 52 | md | 10 | Provided | Architect's Brief prompt | — | — | 10 | Local |
| 53 | md | 10 | Filled; gap-fill | Architect's Brief | Steps 1–9 | 1–2 page brief | 10 | Local |
| 54 | md | Appendix | Provided | Reset note | — | — | — | Local |
| 55 | code | Appendix | Provided | `gc.reset()` | Step 7/9 | Grants cleared | — | Local / AWS |

## 6. Eleven rubric criteria

1. Choose a governance model with clear accountability.
2. Audit the data catalog and remediate governance gaps.
3. Encode governance obligations in a data contract.
4. Interpret quality results and produce a prioritized remediation plan.
5. Resolve duplicate customers with documented survivorship.
6. Trace lineage to assess breach impact and specify monitoring.
7. Configure Lake Formation access and verify enforcement.
8. Identify a regulated-disclosure defect and trace it to source.
9. Operationalize governance through audit, triage, and remediation.
10. Synthesize posture into an executive-ready Architect's Brief.
11. Complete the project against live AWS.

## 7. Gaps to close before local execution

- Step 1 write-up is missing explicit data-mesh examples. RACI does not list Central Data Governance as a party. Topology does not explain publication gates and escalation.
- Step 2 memo needs actual audit counts after execution, plus GDPR/CSRD ranking of the three conflicts.
- Step 3 write-up needs ownership, deletion/lifecycle, SLO enforcement, and breaking-change detail.
- Step 4 plan groups failures; it needs a per-failure table from actual suite output.
- Step 5 log groups pairs by pattern. It needs one row per ambiguous pair with score/evidence, plus the seven-step consent reconciliation.
- Step 6 needs breach-entry, incident-response, proposed-SLO labeling, and a PII-classification signal.
- Step 7 Terraform note must match the file: `governed=true` is attached to the Glue database, and every listed resource should be named.
- Step 8 write-up needs actual disclosed/recomputed deltas after execution.
- Step 9 `owner_map` omits high-severity `access_control_gap`. Dashboard needs a Response action column. Onboarding checklist needs the 13 required items.
- Step 10 brief must separate implemented, locally validated, AWS live verified, and pending.

## 8. Implementation sequence

1. Gap-fill notebook write-ups and the Step 9 owner map. Keep working code.
2. Create a Python 3.12 virtual environment and install `solution/requirements.txt`.
3. Execute the notebook locally with `CARDINAL_LF_LIVE` unset.
4. Update memos and the Architect's Brief from actual local outputs.
5. Write `PROJECT_COMPLETION_REPORT.md`, `RUBRIC_COMPLIANCE_MATRIX.md`, and `AWS_LIVE_VERIFICATION_GUIDE.md`.
6. Review all 11 rubrics as PASS, FAIL, or PENDING AWS LIVE VERIFICATION.

## 9. Non-goals

- Do not rewrite the notebook from scratch.
- Do not modify provided toolkit, seed, AWS backend, setup, or Terraform files.
- Do not run `setup_aws.py` or Terraform.
- Do not claim live AWS compliance from a local run.
- Do not fabricate notebook outputs.
