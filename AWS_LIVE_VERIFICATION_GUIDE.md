# AWS Live Verification Guide

Use this checklist in the Vocareum lab. Local execution in this workspace is **not** live AWS evidence.

`setup_aws.py` is provisioner-side. Do not run it unless the lab instructions authorize you to seed the account. Do not run Terraform. Do not print credentials or session tokens.

## 1. Lab prerequisites

Confirm the platform team has already provisioned:

- AWS credentials for the notebook role
- Region, default `us-east-1` unless `CARDINAL_AWS_REGION` is set
- Glue database `cardinal`, or `CARDINAL_GLUE_DATABASE`
- S3 data prefixes for the eight catalog tables
- Lake Formation registration of the data location
- Lake Formation administrator rights for the notebook role
- IAM roles `co_marketing_analyst`, `co_cs_rep`, `co_data_steward`, `co_auditor`
- Permission for the notebook role to assume those four roles
- Athena workgroup, defaulting to the database name
- Athena results bucket, default `s3://{account_id}-{database}-athena-results/`
- `IAMAllowedPrincipals` default grants turned off on the governed database

Optional overrides:

```bash
export CARDINAL_AWS_REGION=us-east-1
export CARDINAL_GLUE_DATABASE=cardinal
export CARDINAL_ATHENA_WORKGROUP=cardinal
export CARDINAL_S3_RESULTS=s3://<account>-cardinal-athena-results/
export CARDINAL_ROLE_CO_MARKETING_ANALYST=arn:aws:iam::<account>:role/co_marketing_analyst
export CARDINAL_ROLE_CO_CS_REP=arn:aws:iam::<account>:role/co_cs_rep
export CARDINAL_ROLE_CO_DATA_STEWARD=arn:aws:iam::<account>:role/co_data_steward
export CARDINAL_ROLE_CO_AUDITOR=arn:aws:iam::<account>:role/co_auditor
```

## 2. Start live mode

From `solution/`:

```bash
pip install -r requirements.txt
export CARDINAL_LF_LIVE=1
jupyter lab project.ipynb
```

Run the notebook top-to-bottom. Do not skip assertion cells.

## 3. Step 0 — backend

Required output:

```text
Backend: live -> AwsGovernedCatalog
```

If the cell prints `local`, stop. Live verification has not started. Check `CARDINAL_LF_LIVE=1`, credentials, and `awswrangler`.

Record, without secrets:

- Active backend
- AWS region
- Whether Glue database `cardinal` is reachable
- Credential status as present/absent only

## 4. Step 2 — Glue catalog

1. Run the initial `gc.catalog_audit()` against live Glue.
2. Confirm gaps are real Glue `Parameters`, not only the local mirror.
3. Run the remediation cell. Live mode must call `glue.update_table`.
4. Re-audit. Required: `Gaps before: … -> after remediation: 0` and `assert len(re_audit) == 0`.
5. Copy the live gap list into the reconciliation memo if it differs from the local 14-gap seed.

If remediation does not clear Glue gaps, inspect Glue table `Parameters` and column `Parameters.classification`. Do not hardcode a zero-gap result.

## 5. Step 7 — Lake Formation and Athena

1. Keep the policy spec cell above the grant cell.
2. Apply the four grants. Live mode must create Lake Formation grants, the EU row filter, and the `governed=true` tag.
3. Run `verify_step7(gc)`. Required: all four personas `PASS`.
4. Confirm the verifier assumed each persona role and queried Athena.

If a persona FAILs, read the AWS error and check:

- STS assume-role permission
- Lake Formation data-lake administrator rights
- Data-location permission
- Glue table permission
- Row filter `region = 'EU'`
- Excluded columns `email` and `phone`
- LF-Tag grant for `co_data_steward`
- Athena workgroup
- Query-result bucket

Do not edit `verify_step7()` to force a pass.

## 6. Step 9 — live governance audit

1. Run `gc.governance_audit(contracts_valid=True)`.
2. Confirm every high-severity finding has an owner, including `access_control_gap`.
3. Remediate `campaign_membership`: `governed=true` and deny `cust_ref` to `co_marketing_analyst`.
4. Re-run the audit. Required: `access_control_gap: 1 -> 0` and `assert after == 0`.

Do not delete findings by hand. Do not report a local-mirror clear as live AWS remediation.

## 7. Rubric 11 close-out

Live completion requires all of the following:

- Step 0 prints `Backend: live -> AwsGovernedCatalog`
- Notebook runs top-to-bottom with no unhandled exceptions
- Step 2 re-audit = 0 gaps
- Step 3 `validate_contract()` returns True
- Step 7 all four personas PASS
- Step 9 access-control gaps = 0

After a successful live run, update the Architect's Brief verification status from pending to AWS live verified, and update `RUBRIC_COMPLIANCE_MATRIX.md`.

## 8. Current workspace status

This workspace executed the notebook locally with `CARDINAL_LF_LIVE` unset. Step 0 printed `Backend: local -> GovernedCatalog`. Live AWS verification remains pending.
