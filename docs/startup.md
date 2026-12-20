# Startup Guide — Govern a Federated Retail Data Platform

This guide explains how to run the Cardinal Outfitters capstone locally and in the Udacity / Vocareum project environment, which credentials are required, and how to obtain those credentials from the classroom lab or directly from AWS.

The notebook entry point is [`solution/project.ipynb`](../solution/project.ipynb). Step 0 calls `make_catalog()` and `lf_backend()` from [`solution/governance_toolkit.py`](../solution/governance_toolkit.py):

- Local mode: `CARDINAL_LF_LIVE` unset. No AWS credentials required. Step 0 should print `Backend: local -> GovernedCatalog`.
- Live / project mode: `CARDINAL_LF_LIVE=1`, `awswrangler` installed, and working AWS credentials. Step 0 should print `Backend: live -> AwsGovernedCatalog`.

Local success is development evidence. The graded path is live AWS.

## 1. Prerequisites

| Item | Local environment | Project / lab environment |
|---|---|---|
| Python | `>= 3.11`; tested on 3.12.3 | Same, or the Python already provided in the lab |
| Repository | Clone of this repo | Same files uploaded or cloned into the lab workspace |
| Dependencies | [`solution/requirements.txt`](../solution/requirements.txt) | Same |
| Jupyter | Installed from requirements | JupyterLab or the lab notebook UI |
| AWS credentials | Not required | Required. Get them from Udacity / Vocareum, or from your own AWS account |
| Provisioned AWS resources | Not required | Glue, Lake Formation, Athena, persona roles, S3 |

This workspace already used a Python 3.12 virtual environment at `.venv`.

## 2. Run locally, step by step

Use this path to author and test the notebook without AWS.

1. Open a terminal in the repository root.

2. Create and activate a Python 3.12 virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python3.12 -m venv .venv
.venv\Scripts\activate
```

3. Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r solution/requirements.txt
```

If `pandas==3.0.1` fails to resolve with the other packages, pin pandas to `2.2.x` and reinstall. That fallback is documented in [`solution/requirements.txt`](../solution/requirements.txt).

4. Make sure live mode is off:

```bash
unset CARDINAL_LF_LIVE
```

5. Start Jupyter from the `solution/` directory so the notebook can import the local modules:

```bash
cd solution
jupyter lab project.ipynb
```

6. In Jupyter, choose **Run → Run All Cells**, or run the notebook top-to-bottom. Re-running rebuilds the local platform from the deterministic seed.

7. Confirm Step 0 prints:

```text
Backend: local -> GovernedCatalog
```

8. Treat local assertion passes as **LOCAL PASS** only. Do not submit local output as live AWS evidence.

## 3. Credentials required for live AWS

Live mode needs working AWS credentials. The notebook and [`solution/aws_backend.py`](../solution/aws_backend.py) read the standard AWS credential chain used by boto3.

There are two credential sources:

1. **Udacity / Vocareum lab credentials.** Use these for the graded project environment.
2. **Direct AWS account credentials.** You can create these yourself in the AWS console or CLI. They work for live testing only if that account also has the Glue, Lake Formation, Athena, and persona-role resources this project expects.

Required values:

| Variable | Purpose |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key from the lab or from your IAM user |
| `AWS_SECRET_ACCESS_KEY` | Matching secret key |
| `AWS_SESSION_TOKEN` | Required for Udacity / Vocareum and other temporary credentials. Usually omitted for long-term IAM user access keys |
| `AWS_DEFAULT_REGION` or `CARDINAL_AWS_REGION` | Region. Default in this project is `us-east-1` |
| `CARDINAL_LF_LIVE=1` | Switches `lf_backend()` from local to live |

Optional overrides, only if the lab used non-default names:

| Variable | Default |
|---|---|
| `CARDINAL_GLUE_DATABASE` | `cardinal` |
| `CARDINAL_ATHENA_WORKGROUP` | same as the Glue database |
| `CARDINAL_S3_RESULTS` | `s3://{account_id}-{database}-athena-results/` |
| `CARDINAL_ROLE_CO_MARKETING_ANALYST` | `arn:aws:iam::{account}:role/co_marketing_analyst` |
| `CARDINAL_ROLE_CO_CS_REP` | `arn:aws:iam::{account}:role/co_cs_rep` |
| `CARDINAL_ROLE_CO_DATA_STEWARD` | `arn:aws:iam::{account}:role/co_data_steward` |
| `CARDINAL_ROLE_CO_AUDITOR` | `arn:aws:iam::{account}:role/co_auditor` |

Credential rules:

- Never commit credentials to git.
- Never paste keys into [`solution/project.ipynb`](../solution/project.ipynb).
- Never print access keys or session tokens.
- Lab credentials expire. Copy a fresh set at the start of each session.
- Use the Udacity / Vocareum lab account for the graded AWS steps. A personal AWS account is not the project environment unless the course staff explicitly say so.
- Do not create access keys for the AWS root user. Use an IAM user or IAM Identity Center.

## 4. How to get the required credentials

You can get credentials from the Udacity / Vocareum lab, or directly from AWS. Classroom button labels can vary. The required values are always the access key and secret key. Lab credentials also include a session token.

### 4.1 Official links

- Udacity Classroom: [https://classroom.udacity.com/](https://classroom.udacity.com/)
- Data Architect Nanodegree (`nd038`): [https://www.udacity.com/course/data-architect-nanodegree--nd038](https://www.udacity.com/course/data-architect-nanodegree--nd038)
- Launch AWS from the classroom: [https://support.udacity.com/hc/en-us/articles/360055756971-Launching-AWS-from-the-classroom](https://support.udacity.com/hc/en-us/articles/360055756971-Launching-AWS-from-the-classroom)
- Udacity AWS region restriction: [https://support.udacity.com/hc/en-us/articles/6345148831501-AWS-Region-Restriction](https://support.udacity.com/hc/en-us/articles/6345148831501-AWS-Region-Restriction)
- Udacity Support: [https://support.udacity.com/](https://support.udacity.com/)
- Vocareum labs: [https://labs.vocareum.com/](https://labs.vocareum.com/)
- Vocareum FAQ: [https://help.vocareum.com/en/articles/3705765-faq](https://help.vocareum.com/en/articles/3705765-faq)
- AWS Management Console: [https://console.aws.amazon.com/](https://console.aws.amazon.com/)
- IAM console: [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/)
- Create IAM user access keys: [https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id-credentials-access-keys.html)
- IAM user self-managed access keys: [https://docs.aws.amazon.com/IAM/latest/UserGuide/access-key-self-managed.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-key-self-managed.html)
- AWS CLI IAM user authentication: [https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html)
- AWS CLI `aws configure`: [https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html)
- AWS CLI IAM Identity Center: [https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)
- Boto3 credentials: [https://docs.aws.amazon.com/boto3/latest/guide/credentials.html](https://docs.aws.amazon.com/boto3/latest/guide/credentials.html)
- AWS SDK environment variables: [https://docs.aws.amazon.com/sdkref/latest/guide/environment-variables.html](https://docs.aws.amazon.com/sdkref/latest/guide/environment-variables.html)

### 4.2 Steps to obtain Udacity / Vocareum credentials

1. Sign in at [Udacity Classroom](https://classroom.udacity.com/).
2. Open the Data Architect program card for `nd038`.
3. Open the Course 4 capstone lesson, or the lesson that provides AWS / Cloud Resources.
4. Allow pop-ups for Udacity if the console does not open.
5. Follow [Launching AWS from the classroom](https://support.udacity.com/hc/en-us/articles/360055756971-Launching-AWS-from-the-classroom):
   - Open the **Cloud Resources** tab on the lesson page, or use **Launch AWS Console** if that control is shown in the left navigation.
   - Select **Open Cloud Console**.
   - Wait until the federated AWS console loads.
6. Copy the temporary AWS CLI credentials:
   - From the classroom **Cloud Resources** panel, if it shows AWS CLI credentials, or
   - If the lab opens [Vocareum](https://labs.vocareum.com/), click **Account Details** or **AWS Details**, then **AWS CLI** → **Show**.
7. Confirm the copied block includes:
   - `aws_access_key_id`
   - `aws_secret_access_key`
   - `aws_session_token`
8. Put the credentials in the same terminal that will launch Jupyter.

Environment-variable method:

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
export AWS_DEFAULT_REGION=us-east-1
export CARDINAL_AWS_REGION=us-east-1
```

Shared-credentials-file method (`~/.aws/credentials`):

```ini
[default]
aws_access_key_id = ...
aws_secret_access_key = ...
aws_session_token = ...
```

Also set the region in `~/.aws/config` if needed:

```ini
[default]
region = us-east-1
```

9. Verify the credentials if the AWS CLI is installed:

```bash
aws sts get-caller-identity
```

This should return an account id and ARN. Do not paste that output into the notebook if it is not needed. If the AWS CLI is not installed, Step 0 of the notebook is the project check.

10. If credentials fail, restart the lab, copy a new token, and use [Vocareum FAQ](https://help.vocareum.com/en/articles/3705765-faq) or [Udacity Support](https://support.udacity.com/).

Udacity labs for Data Architect are limited to approved regions, typically `us-east-1`, `us-east-2`, `us-west-1`, and `us-west-2`. This project defaults to `us-east-1`. See [AWS Region Restriction](https://support.udacity.com/hc/en-us/articles/6345148831501-AWS-Region-Restriction).

### 4.3 Steps to obtain credentials directly from AWS

Use this path if you have your own AWS account and want live credentials without the Udacity lab. This does **not** replace the graded Vocareum environment. Credentials alone are not enough: the account must also contain the Glue database, S3 data, Lake Formation setup, Athena workgroup, results bucket, and the four persona roles.

#### Option A — IAM user access keys in the AWS console

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/).
2. Open the [IAM console](https://console.aws.amazon.com/iam/).
3. If you do not already have an IAM user for this work, create one. Do not use the root user.
4. Attach permissions that can call STS, Glue, Lake Formation, Athena, and S3 for this project. The notebook role also needs permission to assume:
   - `co_marketing_analyst`
   - `co_cs_rep`
   - `co_data_steward`
   - `co_auditor`
5. Open **Users**, select the IAM user, then open **Security credentials**.
6. In **Access keys**, choose **Create access key**.
7. On **Access key best practices & alternatives**, choose **Command Line Interface (CLI)** or **Other**, then **Next**.
8. Optionally add a description tag, then choose **Create access key**.
9. Copy the **Access key ID** and **Secret access key**, or download the `.csv` file. AWS shows the secret only once.
10. Store the keys outside the repository.

Official reference: [IAM user self-managed access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-key-self-managed.html) and [AWS CLI IAM user authentication](https://docs.aws.amazon.com/cli/latest/userguide/cli-authentication-user.html).

Long-term IAM user keys usually do **not** include `AWS_SESSION_TOKEN`. Leave that variable unset unless AWS issued temporary credentials.

Configure the CLI:

```bash
aws configure
```

Enter:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name: `us-east-1`
- Default output format: `json`

Or export the values in the Jupyter terminal:

```bash
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
unset AWS_SESSION_TOKEN
export AWS_DEFAULT_REGION=us-east-1
export CARDINAL_AWS_REGION=us-east-1
```

`~/.aws/credentials` for a long-term IAM user key:

```ini
[default]
aws_access_key_id = ...
aws_secret_access_key = ...
```

#### Option B — IAM Identity Center / AWS SSO

Use this if your AWS account is accessed through IAM Identity Center rather than a long-term IAM user key.

1. Install the AWS CLI.
2. Run:

```bash
aws configure sso
```

3. Enter the SSO session name, IAM Identity Center start URL, SSO region, account, role, default region `us-east-1`, and a profile name.
4. Sign in when the browser opens.
5. Log in again later with:

```bash
aws sso login --profile <profile-name>
export AWS_PROFILE=<profile-name>
```

6. Start Jupyter from that same terminal so boto3 can use the SSO profile.

Official reference: [Configuring IAM Identity Center authentication with the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html).

SSO credentials are temporary. If Step 0 later falls back to `local`, run `aws sso login` again.

#### Verify direct AWS credentials

```bash
aws sts get-caller-identity
```

Then continue with section 5. If the Glue database is missing, live Step 0 will fail even though the credentials themselves are valid.

If you are allowed to seed a personal account, [`solution/setup_aws.py`](../solution/setup_aws.py) can create the Glue database and S3 data, but it does **not** create the four persona IAM roles or assign the Lake Formation data-lake administrator. Those still have to exist before Steps 7 and 9 can pass. Do not run that script in the Udacity lab unless the lab instructions authorize it.

## 5. Run in the project / Vocareum environment, step by step

Use this path for the graded AWS work: Glue in Step 2, Lake Formation and Athena in Step 7, and the live governance audit in Step 9.

1. Start the Udacity / Vocareum lab and wait until AWS is ready.
2. Obtain credentials using section 4.2 for the graded lab, or section 4.3 if you are testing against your own AWS account.
3. Confirm the platform team already provisioned:
   - Glue database `cardinal`
   - S3 data prefixes for the catalog tables
   - Lake Formation registration of the data location
   - Lake Formation administrator rights for the notebook role
   - IAM roles `co_marketing_analyst`, `co_cs_rep`, `co_data_steward`, `co_auditor`
   - Permission to assume those four roles
   - Athena workgroup and results bucket
4. Do **not** run [`solution/setup_aws.py`](../solution/setup_aws.py) unless the lab instructions authorize it. That script is provisioner-side.
5. Do **not** run Terraform. [`solution/terraform/governed-data-product/main.tf`](../solution/terraform/governed-data-product/main.tf) is read-only for Step 7.
6. Install dependencies if the lab workspace does not already have them:

```bash
pip install -r solution/requirements.txt
```

7. Export live-mode settings in the Jupyter terminal:

```bash
export CARDINAL_LF_LIVE=1
export CARDINAL_AWS_REGION=us-east-1
```

8. Launch the notebook from `solution/`:

```bash
cd solution
jupyter lab project.ipynb
```

9. Run the notebook top-to-bottom. Do not skip assertion cells.
10. Confirm Step 0 prints:

```text
Backend: live -> AwsGovernedCatalog
```

11. If Step 0 prints `local` after live setup, stop. Fix `CARDINAL_LF_LIVE`, credentials, or `awswrangler` before continuing.
12. Use [`AWS_LIVE_VERIFICATION_GUIDE.md`](../AWS_LIVE_VERIFICATION_GUIDE.md) for the Step 2, Step 7, and Step 9 live checks.

## 6. Which environment to use

| Goal | Environment | Expected Step 0 output |
|---|---|---|
| Install, author, and debug locally | Local, `CARDINAL_LF_LIVE` unset | `Backend: local -> GovernedCatalog` |
| Graded Glue / Lake Formation / Athena work | Udacity / Vocareum lab, `CARDINAL_LF_LIVE=1` | `Backend: live -> AwsGovernedCatalog` |
| Optional live testing on a personal AWS account | Direct AWS credentials from section 4.3, plus provisioned project resources | `Backend: live -> AwsGovernedCatalog` only if credentials and resources both work |

This workspace currently has no live AWS credentials. A local run is possible. Live verification remains pending until lab or personal AWS credentials and the provisioned resources are available.

## 7. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `ModuleNotFoundError` | Requirements not installed in the active environment | Activate the venv and rerun `pip install -r solution/requirements.txt` |
| Step 0 prints `local` during a lab run | `CARDINAL_LF_LIVE` unset, expired credentials, or STS failure | Export `CARDINAL_LF_LIVE=1`, recopy credentials, restart Jupyter from that terminal |
| `ExpiredToken` or `InvalidClientTokenId` | Lab session or SSO session ended | Restart the lab or run `aws sso login`, then copy or refresh credentials |
| Direct AWS keys work in `aws sts get-caller-identity` but Step 0 still fails | Account is missing Glue / Lake Formation / Athena resources, or `CARDINAL_LF_LIVE` is unset | Provision the project resources, then set `CARDINAL_LF_LIVE=1` |
| Glue database `cardinal` not found | Lab or personal account not provisioned | Ask the platform team in the Udacity lab. On a personal account, provision the resources first. Do not run `setup_aws.py` in the lab unless authorized |
| Persona verification fails | Assume-role, Lake Formation, Athena, or results-bucket issue | Follow [`AWS_LIVE_VERIFICATION_GUIDE.md`](../AWS_LIVE_VERIFICATION_GUIDE.md) |
| Jupyter cannot import `governance_toolkit` | Notebook started outside `solution/` | `cd solution` before launching Jupyter |

## 8. Related files

- [`README.md`](../README.md)
- [`solution/README.md`](../solution/README.md)
- [`solution/project.ipynb`](../solution/project.ipynb)
- [`AWS_LIVE_VERIFICATION_GUIDE.md`](../AWS_LIVE_VERIFICATION_GUIDE.md)
- [`docs/project_instructions.md`](project_instructions.md)
- [`docs/project_rubrics.md`](project_rubrics.md)
