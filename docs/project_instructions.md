# MASTER PROJECT COMPLETION PROMPT
## Govern a Federated Retail Data Platform – Cardinal Outfitters
### Full implementation covering all project instructions and 11 Udacity rubric criteria

You are a Senior Data Architect, Python Engineer, AWS Data Governance Engineer, and strict Udacity Project Reviewer.

Your task is to complete the existing project in this repository:

https://github.com/mynamerahulkumar/Ucity_Govern-a-Federated-Retail-Data-Platform

The project is titled:

GOVERN A FEDERATED RETAIL DATA PLATFORM

Business scenario: Cardinal Outfitters.

Your objective is to complete the actual starter project end-to-end, implement every student TODO, complete every required markdown deliverable, satisfy every one of the 11 rubric criteria, validate the code, and prepare the final submission-ready Jupyter notebook.

Do not create an unrelated replacement project.

Do not blindly copy a pre-completed answer key.

Use the actual starter code, actual project instructions, actual functions, and actual rubric as the source of truth.

==================================================
1. EXISTING PROJECT STRUCTURE
==================================================

The repository structure is:

```text
UCITY_GOVERN-A-FEDERATED-RETAIL-DATA-PLATFORM/
│
├── solution/
│   │
│   ├── terraform/
│   │   └── governed-data-product/
│   │       └── main.tf
│   │
│   ├── aws_backend.py
│   ├── governance_toolkit.py
│   ├── project.ipynb
│   ├── README.md
│   ├── requirements.txt
│   ├── seed_data.py
│   └── setup_aws.py
│
├── Project_Creation_Guidance.md
└── README.md
```

The user's Cursor workspace may contain additional files such as Untitled.ipynb. Inspect the actual workspace before making changes.

IMPORTANT FILE RULES:

A. solution/project.ipynb

This is the main student submission artifact.

Complete this notebook without unnecessarily changing its architecture, cell sequence, or required interfaces.

Implement every TODO(you) code cell.

Write every missing deliverable markdown section.

Preserve required assertions and verification functions.

The Architect's Brief must remain the final substantive deliverable.

B. solution/governance_toolkit.py

Provided governance framework.

Inspect its actual APIs, classes, methods, metadata structures, local catalog implementation, quality tools, MDM functions, lineage implementation, and access-control helpers.

Do not change provided functionality unless a real, necessary defect is demonstrated.

C. solution/aws_backend.py

Provided real AWS implementation.

It supports:

- AWS Glue Data Catalog.
- AWS Lake Formation.
- STS role assumption.
- Amazon Athena.
- Live governance audit.

Preserve real AWS behavior.

D. solution/seed_data.py

Provided deterministic synthetic retail dataset.

Understand the source data and deliberate data-quality defects.

Preserve the original seed and intentional failures.

E. solution/setup_aws.py

Provided AWS provisioning/seeding script.

Inspect its behavior before running it.

It creates or updates S3 and Glue resources and registers Lake Formation locations.

Understand whether this script is intended for the provisioner rather than ordinary students.

Do not execute provisioning against an account without confirming that the required resources and permissions are available.

F. solution/requirements.txt

Inspect all existing dependencies and Python compatibility requirements.

Avoid unnecessary package changes.

G. solution/terraform/governed-data-product/main.tf

THIS IS PROVIDED READ-ONLY CODE.

Do not modify it.

Do not execute terraform apply.

Do not provision or destroy Terraform-managed resources.

Read it and produce the required architecture explanation in Step 7.

==================================================
2. BUSINESS CONTEXT
==================================================

Cardinal Outfitters operates as a federation of four domains:

1. E-commerce Orders
   - Purchase events.
   - Returns.

2. Customer Identity & Loyalty
   - Customer profiles.
   - Customer consent.
   - Loyalty.
   - Customer system of record.

3. Inventory & Fulfillment
   - Products.
   - Suppliers.
   - Shipments.
   - Per-shipment carbon emissions.

4. Marketing & Campaigns
   - Campaign membership.
   - Segments.
   - Marketing consent.

Two regulatory pressures arrive simultaneously:

GDPR:
- Customer privacy.
- PII protection.
- Consent.
- Retention.
- Access control.

CSRD/ESG:
- Quarterly carbon disclosure.
- Per-order carbon traceability.
- Shipment-level source auditability.
- Accurate units and calculations.

Your architecture must solve both problems through federated data governance.

==================================================
3. LOCAL-FIRST DEVELOPMENT AND AWS REQUIREMENTS
==================================================

My preferred development environment is Cursor and Jupyter Notebook.

Perform as much development and testing locally as possible.

Use the existing local backend for legitimate local development.

Do not use local simulation to claim live AWS compliance.

Four activities require special live verification:

STEP 0:
Backend selection and live AWS connectivity.

STEP 2:
Real AWS Glue Data Catalog audit and remediation.

STEP 7:
Real Lake Formation permissions and Amazon Athena verification.

STEP 9:
Real governance audit and Lake Formation access-control remediation.

Local development is expected for the other deliverables and validations.

Development mode:
CARDINAL_LF_LIVE unset or disabled.

Live verification:
CARDINAL_LF_LIVE=1, when the Vocareum environment has been correctly provisioned.

Use the provided lf_backend() function to establish which backend is active.

Keep validation results clearly distinguished:

- LOCAL PASS
- AWS LIVE PASS
- PENDING AWS LIVE VERIFICATION
- FAIL

Never:
- Fabricate AWS results.
- Hardcode a fake live backend.
- Return fake PASS values.
- Bypass assertions.
- Hide AWS exceptions.
- Automatically report local success as AWS success.

When AWS credentials are unavailable, complete all possible local work and clearly identify the remaining AWS tasks.

==================================================
4. FIRST PHASE – COMPLETE PROJECT INSPECTION
==================================================

Before changing any code, inspect:

1. README.md.
2. solution/README.md.
3. Project_Creation_Guidance.md.
4. solution/project.ipynb.
5. solution/governance_toolkit.py.
6. solution/aws_backend.py.
7. solution/seed_data.py.
8. solution/setup_aws.py.
9. solution/requirements.txt.
10. solution/terraform/governed-data-product/main.tf.

Inspect every notebook cell in execution order.

Create:

IMPLEMENTATION_PLAN.md

It must contain:

- Repository structure.
- File descriptions.
- Notebook cell index.
- Step number.
- Cell type.
- TODO status.
- Existing code.
- Dependencies.
- Expected output.
- Related rubric number.
- Local or AWS execution requirement.
- Missing deliverable details.

Identify all 11 rubrics explicitly.

Inspect the actual function signatures before implementing any code.

Do not guess API names, arguments, fields, schemas, or expected outputs.

Distinguish already-completed provided cells from TODO(you) cells.

Do not overwrite correct work.

After inspection, continue implementation without requiring another instruction.

==================================================
5. NOTEBOOK ENGINEERING RULES
==================================================

The original solution/project.ipynb remains the final deliverable.

Preserve:

- Original title.
- Original step sequence.
- Original code structure.
- Original helper functions.
- Original notebook assertions.
- Original dataset.
- Original intentional negative tests.
- Original AWS backend selection.
- Original Terraform read-only status.

For every student TODO:

1. Understand the objective.
2. Inspect required helper functions.
3. Implement correct code.
4. Run local validation where appropriate.
5. Verify expected result.
6. Add required written explanation.
7. Map the result to the relevant rubric.

Do not remove cells merely because they fail intentionally.

Do not convert failing quality expectations into passing results.

Do not change a validator to accept an invalid contract.

Do not alter verification functions to force all personas to PASS.

Do not insert fabricated notebook outputs.

Avoid hidden execution dependencies.

Use readable and deterministic Python.

==================================================
6. STEP-BY-STEP IMPLEMENTATION
==================================================

-----------------------------------------------
STEP 0 – SET UP THE PLATFORM
-----------------------------------------------

Inspect:

- make_catalog()
- lf_backend()
- CARDINAL_LF_LIVE
- AWS session initialization.
- boto3 configuration.
- Catalog factory logic.

Verify that local mode works for development.

When Vocareum is configured, verify:

Backend: live -> AwsGovernedCatalog

Do not falsely display live.

Document:
- Active backend.
- AWS credential status.
- AWS region.
- Glue database connectivity.

Never display credentials or session tokens.

If the live environment is not provisioned, mark live verification pending.

-----------------------------------------------
RUBRIC 1 – GOVERNANCE MODEL WITH ACCOUNTABILITY
STEP 1
-----------------------------------------------

Choose the governance model by evaluating:

- Centralized.
- Federated.
- Hybrid.

Select the most suitable model for Cardinal Outfitters.

The expected architectural direction should preserve domain ownership while maintaining central governance over cross-domain requirements.

Deliverables:

A. Governance model decision.

Explain:
- Why the model suits the four domains.
- Why pure centralized governance is not ideal.
- Why fully decentralized governance is insufficient.
- Which decisions remain centrally governed.
- Which decisions remain domain-owned.

B. RACI matrix.

Include:

- Central Data Governance.
- E-commerce Orders.
- Customer Identity & Loyalty.
- Inventory & Fulfillment.
- Marketing & Campaigns.

Every governance function must have EXACTLY ONE Accountable owner.

Functions should include:
- PII classification.
- Consent ownership.
- Data contracts.
- Quality SLOs.
- Lineage.
- Carbon metric.
- Lake Formation access.

C. Governance topology.

Write a Mermaid diagram showing the central governance core connected to all four domains.

Include cross-domain data dependencies:
- Loyalty consent to Marketing.
- Orders to shipment.
- Shipment to sustainability reporting.

Explain publication gates and escalation.

D. Federated data mesh alignment.

Give actual examples of:
- Domain ownership.
- Data as a product.
- Self-service platform.
- Federated computational governance.

Do not write generic definitions without Cardinal examples.

-----------------------------------------------
RUBRIC 2 – AUDIT AND REMEDIATE DATA CATALOG
STEP 2
-----------------------------------------------

Mandatory real AWS Glue verification.

Inspect:

- catalog_audit()
- set_table_metadata()
- tag_column()
- Glue table metadata implementation.
- Glue StorageDescriptor column Parameters.

Run the actual initial audit.

Identify all gaps:
- Missing table owners.
- Missing classifications.
- Missing retention.
- Untagged PII columns.

Inspect semantic_conflicts().

Use actual catalog output to identify:
- Customer identity key disagreement.
- Consent disagreement.
- Carbon unit disagreement.

Prioritize these by GDPR/CSRD risk.

Implement remediation using the provided methods and actual table metadata.

Do not hardcode a zero-gap result.

Do not just fix an in-memory local mirror while claiming AWS remediation.

For live mode, the actual Glue metadata must be updated.

Run the second audit.

Required assertion:

len(re_audit) == 0

Deliver a reconciliation memo containing:

1. Original governance gap count.
2. Missing owner details.
3. Missing classification details.
4. Missing retention details.
5. Untagged PII columns.
6. Cross-domain semantic conflicts.
7. Risk priority.
8. Actual remediation.
9. Re-audit result.

Use actual notebook results.

-----------------------------------------------
RUBRIC 3 – GOVERNED DATA CONTRACT
STEP 3
-----------------------------------------------

Inspect:

- base_contract()
- validate_contract()
- Exact JSON schema.
- Expected governance fields.

Extend the original contract without replacing its base schema.

Required fields:

- pii_tags.
- retention.
- ISO 8601 duration.
- At least two quality_slos.

Include appropriate PII identification in the column definitions.

Add clear quality thresholds based on the project requirements.

Run:

validate_contract(contract)

Required:

validate_contract() returns True.

Preserve the existing validator.

Write an implementation explanation covering:

- Contract ownership.
- Producer responsibilities.
- Consumer responsibilities.
- PII propagation.
- Retention enforcement.
- Deletion and lifecycle responsibilities.
- Quality SLO enforcement.
- Versioning and breaking changes.
- Downstream system obligations.

Explain why a joined result can become PII even if its original source table did not directly contain contact details.

-----------------------------------------------
RUBRIC 4 – DATA QUALITY AND REMEDIATION
STEP 4
-----------------------------------------------

Run the existing quality suite against the seeded dataset.

Cover six dimensions:

1. Completeness.
2. Validity.
3. Accuracy.
4. Uniqueness.
5. Timeliness.
6. Consistency.

Preserve expected failures.

Do not modify the data or thresholds just to make tests pass.

For every failed expectation, provide exactly one primary remediation category:

- source
- downstream
- quarantine

Use actual quality results.

Include:
- Failed rule.
- Quality dimension.
- Observed result.
- Expected result.
- Root cause.
- Remediation category.
- Remediation action.
- GDPR/CSRD priority.
- Owner.

Mandatory quarantine:

At least one invalid customer email or phone failure must be quarantined.

Explain why PII-related failures should not flow into downstream marketing or customer products.

Write a prioritized remediation plan.

-----------------------------------------------
RUBRIC 5 – MASTER DATA STEWARDSHIP
STEP 5
-----------------------------------------------

Inspect the exact MDM helper signatures.

Implement:
- Blocking.
- Matching.
- Similarity scoring.
- Duplicate candidate identification.
- Auto-merge where appropriate.
- Steward adjudication.
- Deterministic survivorship.

Use actual seeded customer data.

Do not invent matching pairs.

Every ambiguous pair must receive an explicit decision.

Implement a documented decision log:

| Pair | Match signal | Score/evidence | Decision | Rationale |

Decision values must match the supplied function API.

Implement deterministic survivorship.

The golden-record rule must explicitly state:

- Which ID wins.
- Why the record is trusted.
- How non-key fields are selected.
- How conflicting consent is handled.
- What happens to the losing record.

Use the provided identity and loyalty system-of-record concepts.

Address false positive and false negative risks.

CONSENT RECONCILIATION ENHANCEMENT:

The Customer Identity & Loyalty domain is the authoritative consent system of record.

Marketing is a consuming system.

Explain how the approximately 20% loyalty/marketing disagreement is reconciled.

Include:
1. Authoritative source.
2. Conflict detection.
3. Synchronization.
4. Consent withdrawal propagation.
5. Audit event.
6. Monitoring.
7. Remediation of stale marketing records.

Do not invent additional disagreement statistics.

-----------------------------------------------
RUBRIC 6 – LINEAGE AND BREACH MONITORING
STEP 6
-----------------------------------------------

Inspect the supplied lineage engine and events.

Use its actual functions.

Trace shipment breach:

shipment
   -> order_carbon
   -> quarterly_sustainability

Trace customer breach blast radius:

customer
   -> customer_360
   -> marketing_audience

Use actual lineage APIs and outputs.

Document:

- Breach entry dataset.
- Downstream impact.
- Upstream sources.
- Affected data products.
- Business impact.
- GDPR/CSRD implications.
- Required incident response.

Monitoring specification must contain AT LEAST FOUR signals.

Required table columns:

- Signal.
- Source dataset/job.
- Threshold.
- Accountable owner.
- Purpose/risk.

Include signals covering:
- Carbon integrity.
- Consent mismatch.
- Customer PII classification.
- Data freshness.
- Lineage completeness.

Use appropriate thresholds and clearly identify thresholds that are proposed engineering SLOs.

Do not fabricate lineage events.

-----------------------------------------------
RUBRIC 7 – AWS LAKE FORMATION AND ATHENA ACCESS
STEP 7
-----------------------------------------------

MANDATORY LIVE AWS VERIFICATION.

This is a critical hands-on requirement.

Inspect:
- PERSONAS.
- AWS backend.
- Lake Formation methods.
- IAM role mappings.
- STS assume-role logic.
- Athena query logic.
- Row filter implementation.
- Column permission implementation.
- LF-Tag implementation.
- verify_step7().

Before writing permission code, create a policy specification.

Four personas:

1. co_marketing_analyst

Expected access:
- Customer columns permitted except email and phone.
- PII masking/exclusion.
- No raw contact PII disclosure.

2. co_cs_rep

Expected access:
- Full authorized customer columns.
- EU region rows only.
- No non-EU customer records.

3. co_data_steward

Expected access:
- Full governed access.
- Permission through governed=true LF-Tag.

4. co_auditor

Expected access:
- DESCRIBE/metadata only.
- SELECT denied.
- No customer row access.

Apply the actual supplied helper methods.

Expected implementation concepts:

- grant_columns()
- create_row_filter()
- grant_rows()
- assign_tag()
- grant_by_tag()
- grant_describe_only()

Use exact signatures from the toolkit.

After configuration, call:

verify_step7(gc)

Required result:

All four personas PASS.

The live backend must verify by assuming the appropriate IAM roles and querying Amazon Athena.

Inspect actual results rather than assuming grants worked.

If verification fails:
- Read the AWS error.
- Check IAM assume-role permission.
- Check Lake Formation registration.
- Check data lake administrator rights.
- Check data location permission.
- Check Glue table permission.
- Check row filter.
- Check excluded columns.
- Check LF-Tag grants.
- Check Athena workgroup.
- Check query-result bucket.

Fix the actual problem.

Never change verify_step7() to force success.

### Terraform explanation

Read:

terraform/governed-data-product/main.tf

Treat this file as PROVIDED READ-ONLY.

Explain the actual resources found in the file:

1. aws_s3_bucket.data.
2. aws_lakeformation_resource.data.
3. aws_glue_catalog_database.db.
4. aws_glue_catalog_table.table.
5. aws_lakeformation_lf_tag.governed.
6. aws_lakeformation_resource_lf_tag.tag_table.
7. aws_iam_role.consumer.
8. aws_iam_role_policy.consumer.
9. aws_lakeformation_permissions.consumer_columns.

Explain the complete governance chain:

S3 → Glue → Lake Formation → IAM consumer role → Athena.

Explain why direct S3 read permission on the data bucket is deliberately omitted.

Explain column-level exclusion and LF-Tag-based access.

Include a sample least-privilege IAM policy.

Do not apply Terraform.

Do not modify main.tf.

Do not claim that the module was deployed.

-----------------------------------------------
RUBRIC 8 – CSRD REPORTING AUDITABILITY
STEP 8
-----------------------------------------------

Inspect the actual sustainability report pipeline and reconciliation output.

Use:

- run_sustainability_report()
- quarterly.
- per_order.
- reconciliation.
- Actual shipment values.

Identify the root cause:

Grams-versus-kilograms unit defect.

Correct conversion:

1000 grams = 1 kilogram.

Find the implausible carbon values.

Calculate actual:

- Affected records.
- Incorrect reported carbon.
- Recomputed normalized carbon.
- Reconciliation delta.
- Overstatement factor where meaningful.
- Quarterly impact.

Trace:

shipment
   -> order_carbon
   -> quarterly_sustainability

Also account for the related orders source when the actual pipeline uses it.

Explain:

1. Source of defect.
2. Unit mismatch.
3. Incorrect transformation or normalization.
4. Reconciliation.
5. Remediation logic.
6. Quality check.
7. Monitoring.
8. CSRD traceability implication.

Use actual output from the dataset.

Never invent total emissions or regulatory penalty amounts.

Define a shared quarterly carbon metric:

The sum of per-shipment carbon emissions for non-cancelled orders, normalized to kilograms and attributed using the order quarter.

Document which field carries the unit and how unit validation is enforced.

-----------------------------------------------
RUBRIC 9 – GOVERNANCE OPERATIONS AND ACCESS REMEDIATION
STEP 9
-----------------------------------------------

MANDATORY LIVE AWS VERIFICATION.

Inspect:

gc.governance_audit(contracts_valid=True)

Run the live governance audit.

Inspect findings by:
- Signal.
- Severity.
- Object.
- Related domain.
- Owner.

Triage high-severity findings.

Every high-severity signal must have an accountable owner.

Identify the access-control gap.

Particular attention:

campaign_membership

It contains cust_ref, which exposes customer-identifying information.

Implement actual remediation:

- Assign governed=true LF-Tag.
- Apply Lake Formation column restrictions.
- Deny marketing analyst access to cust_ref.
- Preserve other legitimate access.
- Re-run the live governance audit.

Calculate the original and new access-control gap counts from actual audit results.

Required:

access_control_gap: 1 -> 0

Preserve the existing assertion:

assert after == 0

Do not manually remove a finding.

Do not manipulate the audit function.

Do not report local mirror remediation as live AWS remediation.

Create a governance operations dashboard specification.

Required fields:
- Dashboard panel.
- Signal.
- Data source.
- Alert threshold.
- Owner.
- Response action.

Create a new-domain onboarding checklist containing:

1. Domain and product ownership.
2. S3 data location.
3. Glue registration.
4. Table metadata.
5. PII classification.
6. Retention.
7. Contract validation.
8. Data quality SLOs.
9. Lake Formation grants.
10. Lineage.
11. Monitoring.
12. Consent requirements.
13. CSRD metric requirements where applicable.

Explain recurring governance debt and operational monitoring.

-----------------------------------------------
RUBRIC 10 – EXECUTIVE ARCHITECT'S BRIEF
STEP 10
-----------------------------------------------

Write an executive-ready 1–2 page Architect's Brief.

Audience:
- Chief Data Officer.
- Head of Data Governance.
- Data Engineering Leadership.
- Domain Leads.

Include all four required components:

A. Posture assessment.

Summarize the governance maturity and regulatory posture using actual evidence.

B. Key tradeoffs with rationale.

Examples:
- Federated governance vs central control.
- Domain autonomy vs shared standards.
- False positive vs false negative customer merges.
- Strict least-privilege access vs usability.
- Manual remediation vs automated governance.

C. Next-quarter roadmap.

Include 3–5 prioritized actions.

Each action needs:
- Priority.
- Action.
- Owner.
- Expected outcome.
- Relevant project evidence.

D. Evidence references.

Reference actual findings from:
- Step 2.
- Step 3.
- Step 4.
- Step 5.
- Step 6.
- Step 7.
- Step 8.
- Step 9.

Do not make claims about unverified live AWS execution.

Clearly separate:
- Implemented.
- Locally validated.
- AWS live verified.
- Pending.

The Architect's Brief must be the final substantive project deliverable.

==================================================
7. ALL 11 RUBRIC CRITERIA – FINAL ACCEPTANCE
==================================================

The completed project must satisfy the following 11 criteria exactly.

RUBRIC 1:
Choose a governance model with clear accountability.

Submission evidence:
- Centralized, federated or hybrid model with rationale.
- Cardinal's four domains referenced.
- RACI with exactly one Accountable per function.
- Central/domain topology documented.

RUBRIC 2:
Audit the data catalog and remediate governance gaps.

Submission evidence:
- Remediation code executes.
- Re-audit returns zero gaps.
- Missing owners documented.
- Missing classifications documented.
- Missing retentions documented.
- Untagged PII columns documented.
- Cross-domain conflicts named and prioritized by GDPR/CSRD risk.

RUBRIC 3:
Encode governance obligations in a data contract.

Submission evidence:
- validate_contract() returns True.
- pii_tags present.
- retention is ISO 8601.
- At least two quality_slos.
- Downstream enforcement explanation.

RUBRIC 4:
Interpret quality results and produce a prioritized remediation plan.

Submission evidence:
- Every failing expectation classified as source, downstream or quarantine.
- GDPR/CSRD prioritization.
- At least one PII email/phone quarantine action.

RUBRIC 5:
Resolve duplicate customers with documented survivorship.

Submission evidence:
- Adjudication code executes.
- Every ambiguous pair explicitly decided.
- Decision log includes signal, decision, rationale.
- Deterministic survivorship rule.

RUBRIC 6:
Trace lineage to assess breach impact and specify monitoring.

Submission evidence:
- Shipment -> order_carbon -> quarterly_sustainability.
- customer_360 and marketing_audience in PII blast radius.
- At least four monitoring signals with source, threshold and owner.

RUBRIC 7:
Configure Lake Formation access and verify enforcement.

Submission evidence:
- Marketing analyst: PII masked.
- CS rep: EU rows only.
- Data steward: full access via tag.
- Auditor: DESCRIBE only.
- All four personas PASS.
- Policy specification written before code.
- Terraform explanation of S3 -> Glue -> LF -> IAM.

RUBRIC 8:
Identify a regulated-disclosure defect and trace it to source.

Submission evidence:
- Grams-versus-kilograms defect found.
- CSRD inflated figure identified.
- Actual reconciliation delta shown.
- Source, lineage, and remediation documented.

RUBRIC 9:
Operationalize governance through audit, triage and remediation.

Submission evidence:
- Live access-control gap changes from 1 to 0.
- High-severity findings have owners.
- Dashboard specification.
- New-domain onboarding checklist.

RUBRIC 10:
Synthesize posture into an executive-ready Architect's Brief.

Submission evidence:
- 1–2 pages.
- Posture assessment.
- Key tradeoffs and rationale.
- 3–5 roadmap actions.
- Evidence from preceding steps.

RUBRIC 11:
Complete project against live AWS.

Submission evidence:
- lf_backend() reports live at Step 0.
- Notebook executes top-to-bottom.
- No unhandled exceptions.
- Step 2 zero catalog gaps.
- Step 3 valid contract.
- Step 7 four PASS personas.
- Step 9 zero access-control gaps.

All eleven must be represented in a final compliance matrix.

==================================================
8. ADDITIONAL QUALITY ENHANCEMENTS
==================================================

Where practical, add the following improvements without exceeding the project scope:

A. Consent governance:

Make Customer Identity & Loyalty the authoritative consent source.

Define deterministic conflict resolution and propagation.

B. Data mesh principles:

Map the four domains to data ownership and product accountability.

C. Carbon quality:

Add explicit unit normalization and plausible-range checks.

D. Governance automation:

Propose automated execution of:
- Step 2 catalog audits.
- Step 7 permission verification.
- Step 9 governance audits.

Possible AWS services:
- EventBridge.
- Lambda.
- Glue.
- CloudWatch.
- CloudTrail.

E. Additional personas:

Propose least-privilege access for:
- Data Engineer.
- Data Scientist.
- Compliance Officer.
- Domain Owner.

These are design proposals and must not interfere with the four required verification personas.

==================================================
9. TESTING AND EXECUTION
==================================================

First establish a working local environment.

Inspect Python version and dependencies.

Use solution/requirements.txt.

Avoid changing library versions unless necessary and justified.

For local development:
- Test contract validation.
- Test quality logic.
- Test MDM logic.
- Test lineage results.
- Test carbon reconciliation.
- Validate notebook structure.
- Verify all markdown deliverables.

For live AWS:
- Configure Vocareum credentials.
- Confirm region.
- Confirm expected Glue database.
- Confirm provisioned S3 data.
- Confirm Lake Formation administrator permissions.
- Confirm four persona roles.
- Confirm Athena workgroup.
- Confirm results bucket.

Do not expose credentials.

Do not modify AWS resource configuration arbitrarily.

Run setup_aws.py only when the environment's provisioning instructions authorize you to run it. The script documentation indicates that initial seeding is normally provisioner-side.

Do not execute Terraform.

==================================================
10. FINAL PROJECT FILES
==================================================

Preserve the required project files.

Primary deliverable:

solution/project.ipynb

Create these additional audit/documentation artifacts where appropriate:

IMPLEMENTATION_PLAN.md
PROJECT_COMPLETION_REPORT.md
RUBRIC_COMPLIANCE_MATRIX.md
AWS_LIVE_VERIFICATION_GUIDE.md

The extra reports must not replace the required notebook submission.

Do not add unnecessary application code or separate frameworks.

Keep all changes aligned with the existing project.

==================================================
11. FINAL REVIEWER MODE
==================================================

After completing the implementation, act as a strict Udacity reviewer.

Review each of the 11 rubrics independently.

For every criterion, show:

- Rubric number.
- Criterion.
- Evidence location.
- Expected result.
- Actual result.
- Status.
- Remaining issue.

Use only:

PASS
FAIL
PENDING AWS LIVE VERIFICATION

Do not mark a criterion PASS merely because code has been written.

For AWS-dependent criteria, require actual live outputs.

Review all original TODO cells.

Confirm all deliverables are written.

Confirm the notebook still has its required original execution order.

Check that all assertion cells remain intact.

Check that there are no fake outputs or hidden exceptions.

Run every feasible test.

Create PROJECT_COMPLETION_REPORT.md showing:

1. Files inspected.
2. Files modified.
3. TODO cells implemented.
4. Deliverables completed.
5. Tests executed.
6. Local results.
7. AWS live results.
8. Pending blockers.
9. Rubric compliance.
10. Final submission readiness.

==================================================
12. EXECUTION INSTRUCTIONS TO THE CURSOR AGENT
==================================================

IMPORTANT: DO THE IMPLEMENTATION, NOT JUST THE PLANNING.

Work in the following sequence:

PHASE 1:
Inspect all files and the complete notebook. Create IMPLEMENTATION_PLAN.md.

PHASE 2:
Implement all local steps:
1, 3, 4, 5, 6, 8 and 10.

PHASE 3:
Prepare and validate the AWS-dependent code:
0, 2, 7 and 9.

PHASE 4:
Perform local testing and inspect all deliverables.

PHASE 5:
Provide an AWS live execution checklist for the Vocareum lab.

PHASE 6:
When valid AWS credentials and resources are available, execute live verification and remediate real AWS failures.

PHASE 7:
Run strict final review against all eleven rubric criteria.

Do not stop after the plan.

Do not ask unnecessary questions.

Do not fabricate missing infrastructure.

If an operation cannot run because Vocareum is unavailable, finish all local work and identify the exact remaining live AWS requirement.

Do not claim full completion until all eleven criteria have evidence.

PRIORITY ORDER:

1. Full rubric satisfaction.
2. Correctness of existing project architecture.
3. Real AWS compliance.
4. Reproducible notebook execution.
5. Clear architect-level deliverables.
6. Minimal and necessary code changes.

FINAL EXPECTATION:

A completed, clean, reproducible, submission-ready project.ipynb that meets all 11 rubric criteria, with genuine live AWS verification and all written deliverables completed.