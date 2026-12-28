# AWS Setup Guide for VISIO

## Short answer: where does the project run?

The files in this repository are **instructions and application source**, not a local AWS emulator. Terraform reads the configuration on your computer, builds the Lambda ZIP locally, and then uses your AWS credentials to call AWS APIs. The actual Lambda, API Gateway, IAM, S3 website bucket, Rekognition calls, and Bedrock calls run in AWS.

| Work | Where it happens |
|---|---|
| Edit HTML, Python, and Terraform files | Your computer |
| `terraform init`, `validate`, `plan`, and `apply` commands | Your computer; Terraform communicates with AWS |
| Create IAM role/policies, Lambda, API Gateway, S3 bucket and website configuration | AWS, provisioned by Terraform |
| Build the Lambda deployment ZIP | Your computer, by Terraform's `archive_file` data source |
| Analyze images | AWS Lambda calls Rekognition and Bedrock |
| Host the user interface | AWS S3 static website endpoint |
| Upload the frontend HTML to the bucket | Manual AWS CLI upload in the current project; it is not done by Terraform |

You need an AWS account, credentials with sufficient permissions, and the required Bedrock model access. You do **not** need to manually create each Lambda/API/S3 resource in the AWS Console if you deploy with Terraform. In fact, manually pre-creating the same resources can cause naming conflicts or Terraform ownership problems.

This guide describes the repository as it currently exists. See [What this repository does not automate](#what-this-repository-does-not-automate) before deployment.

## What Terraform will create

Running `terraform apply` from `CODE/terraform` is intended to provision:

1. **IAM role for Lambda** with Lambda as its trusted service.
2. **IAM policies and attachments** for CloudWatch logging, Rekognition `DetectLabels`, and Bedrock `InvokeModel`.
3. **Lambda function**, packaged from `CODE/lambda/`, using handler `image_analyzer.lambda_handler`, runtime `python3.9`, and a 30-second timeout.
4. **API Gateway REST API**, with an unauthenticated `POST /analyze`, Lambda proxy integration, an `OPTIONS` CORS response, deployment, and stage `v1`.
5. **Permission for API Gateway to invoke Lambda**.
6. **S3 bucket for the static website**, with website settings, a generated unique suffix, public-access-block settings, and a public object-read bucket policy.
7. Terraform outputs for the API stage URL, Lambda function name, bucket name, and S3 website endpoint.

Terraform also downloads the providers needed by the configuration. The AWS provider is explicitly pinned to the `5.x` major line (`~> 5.0`); the configuration references the `archive` and `random` providers for the ZIP and bucket suffix.

The configured AWS region defaults to `us-east-1`. The Terraform variable `environment` exists but is currently unused.

## Before starting

### 1. Have an AWS account and establish ownership

- Use the AWS account where you intend to deploy and pay for usage.
- Sign in as an account administrator for initial account setup, but do not use root credentials for routine CLI or Terraform work.
- Enable MFA for privileged accounts and follow your organization's account and access policies.
- Confirm that billing is enabled and set a budget or cost alert before testing paid services.
- Decide which region to deploy into. The repository defaults to `us-east-1`; changing the Terraform region does not guarantee Bedrock model availability there.

### 2. Confirm Bedrock model availability

The Lambda source requests model ID `mistral.mistral-small-2402-v1:0`. Before deployment/testing:

1. In the AWS Console, select the same region you will use for Terraform.
2. Open Amazon Bedrock and verify that this model is available for that region and account, and complete any model-access, agreement, or account enablement steps the console currently requires.
3. Verify that account policies, organization guardrails, and service quotas permit invoking the model.

AWS model availability and access workflows can change. If the model is unavailable, update the model ID and request/response payload handling in `CODE/lambda/image_analyzer.py` to match a model that is available to the account. The IAM policy in Terraform must also permit that model invocation.

### 3. Install local tools

Install these on the computer where you will run Terraform:

- Terraform CLI.
- AWS CLI.
- A text editor (VS Code is suitable).

Check they are on `PATH` in PowerShell:

```powershell
terraform version
aws --version
```

Terraform's `archive_file` data source creates the deployment archive from the local Lambda source; no local Python package install is specified by this repository. The function imports `boto3`, which is available in the AWS-managed Python runtime, but this project does not vendor or pin a boto3 dependency.

### 4. Set up AWS credentials for local deployment

Terraform's AWS provider uses the AWS credential chain, which can use an AWS CLI profile, AWS IAM Identity Center/SSO, environment credentials, or other supported methods. Prefer an organization-approved role or SSO profile over long-lived access keys. Never put access keys in the project files, Terraform variables, or source control.

For an existing AWS CLI profile:

```powershell
aws configure --profile visio-deploy
$env:AWS_PROFILE = "visio-deploy"
aws sts get-caller-identity
```

`aws configure` may prompt for access key material if you choose that credential method. Use only credentials issued and approved for your account, and do not paste them into chat or commit them. If your organization uses AWS IAM Identity Center, use its approved `aws configure sso` flow and sign in before running Terraform.

Check that the identity returned by `aws sts get-caller-identity` is the intended account and role. Credentials are only local authentication: Terraform still needs AWS permissions to create and manage all configured resources.

### 5. Ensure the deployment identity can provision the resources

The identity used for `terraform apply` must have permission to manage the resource types in `main.tf`. At a high level, that includes:

- IAM role, policy, trust policy, and policy attachment management.
- `iam:PassRole` for passing the Lambda execution role to Lambda.
- Lambda function create/update/delete and permission management.
- API Gateway REST API, resource, method, integration, response, deployment, and stage management.
- S3 bucket creation, website configuration, public-access-block configuration, bucket-policy management, and deletion.
- Reading state/metadata for those resources and using STS as required by the AWS provider.
- S3 object upload permission for the separate frontend publishing step.

Use your organization's deployment role and least-privilege process. Terraform policy operations often need broad permissions during initial creation; avoid blindly attaching permanent administrator access. An account-level or organization-level S3 Block Public Access policy may prevent the public website bucket configuration in this project, even though Terraform disables the bucket-level block settings.

The Lambda execution role is separate from the deployment identity. Terraform creates that role and attaches the application permissions. The Lambda role needs permission to write logs and invoke Rekognition/Bedrock; the code currently uses a wildcard resource for the Rekognition and Bedrock actions.

## Deployment procedure

### Step 1: Inspect the configuration

From the project directory, review:

- `CODE/terraform/variables.tf` for `aws_region`, `project_name`, and the unused `environment`.
- `CODE/terraform/main.tf` for resources, public S3 settings, IAM permissions, Lambda runtime, and API route.
- `CODE/lambda/image_analyzer.py` for the fixed Bedrock model ID.
- `CODE/frontend/index.html` for the hardcoded API endpoint.

The API is unauthenticated and the website objects are public. Use a test/development account unless you have deliberately reviewed these access settings for the intended use.

### Step 2: Initialize Terraform

In PowerShell:

```powershell
Set-Location 'C:\Users\<your-user>\Downloads\Infrastructure_as_Code_for_Generative_AI_Image_App\CODE\terraform'
terraform init
```

Initialization downloads the providers and prepares Terraform's working directory. It does not create the AWS application resources.

### Step 3: Validate and plan

```powershell
terraform validate
terraform plan
```

Read the plan before applying. Confirm the AWS account, region, resource names, and public S3 policy are expected. If changing inputs, you can pass them explicitly, for example:

```powershell
terraform plan -var="aws_region=us-east-1" -var="project_name=visio-demo"
```

Choose a project name compatible with AWS resource naming rules. A random suffix is added to the S3 bucket name, but the project name is used in other resource names too.

### Step 4: Apply the infrastructure

```powershell
terraform apply
```

Review the proposed changes and confirm when prompted. Terraform makes AWS API calls using the configured credentials. On success, the resources are in AWS, not merely in your local files.

Terraform maintains local state by default because this repository does not configure a remote backend. Keep the `.tfstate` file private: it records infrastructure details and can contain sensitive values. Do not commit state, `.terraform/`, generated ZIP files, credentials, or plan files to source control. For team/production use, configure an access-controlled remote backend and state locking according to your organization's standards.

### Step 5: Read the deployment outputs

Still in the Terraform directory:

```powershell
$apiStageUrl = terraform output -raw api_gateway_url
$functionName = terraform output -raw lambda_function_name
$bucketName = terraform output -raw frontend_bucket_name
$websiteUrl = terraform output -raw frontend_website_endpoint

$apiStageUrl
$functionName
$bucketName
$websiteUrl
```

The API stage URL ends in `/v1`. The browser request must target that URL plus `/analyze`.

### Step 6: Point the frontend to this deployment

Open `CODE/frontend/index.html` and set `API_ENDPOINT` to the current Terraform stage URL followed by `/analyze`.

Example:

```javascript
const API_ENDPOINT = 'https://example.execute-api.us-east-1.amazonaws.com/v1/analyze';
```

The existing value in the repository is a literal endpoint and may be from an earlier deployment. Do not assume it matches the infrastructure you just created. Terraform currently does not inject its output into the frontend.

### Step 7: Upload the frontend page

Terraform creates and configures the S3 website bucket but does **not** upload `index.html`. From the project root, after setting `$bucketName` and updating the API endpoint:

```powershell
aws s3 cp .\CODE\frontend\index.html "s3://$bucketName/index.html" --content-type "text/html"
```

Confirm the object exists:

```powershell
aws s3 ls "s3://$bucketName/"
```

Then open `$websiteUrl` in a browser. This S3 website endpoint serves the static page over HTTP. For HTTPS/custom-domain production hosting, add an appropriate HTTPS front end such as CloudFront; that is not configured in this repository.

### Step 8: Test the actual flow

1. Open the website URL and check that the page loads.
2. Select a small PNG or JPEG and confirm the local preview appears.
3. Click **Analyze Image**.
4. Confirm the request succeeds and labels plus a description appear.
5. If it fails, check:
   - The HTML's `API_ENDPOINT` equals the current stage URL plus `/analyze`.
   - The browser console and Network panel for the response and CORS errors.
   - The selected region and Bedrock model availability/access.
   - Lambda's CloudWatch log group for service errors and permissions.
   - The AWS account/role used by Terraform and the Lambda execution role policies.
   - API Gateway deployment/stage status and Lambda invoke permission.

The frontend has no image-size validation; base64 encoding also increases payload size. Start with a small image. API Gateway and downstream AWS service limits still apply.

## Which actions are in the Console, and which are in files?

| Action | Console or local? | Required for this project? |
|---|---|---|
| Create/secure AWS account, set billing alerts | AWS Console/account administration | Yes, one-time account setup |
| Confirm/enable Bedrock model access in selected region | AWS Console/account configuration, if required for the account/model | Yes, before successful model invocation |
| Configure AWS CLI/SSO authentication | Local CLI plus organization identity provider | Yes, so Terraform can authenticate |
| Create Lambda role/function, API Gateway, S3 bucket and website policy | Terraform running locally; resources are created in AWS | Yes; no separate manual Console creation is needed |
| Upload the frontend object | Local AWS CLI upload to the provisioned S3 bucket | Yes with current repository; Terraform does not do it |
| Set API URL in HTML | Edit local `index.html` | Yes for a new/different deployment |
| Review Lambda/API logs | AWS Console or AWS CLI | Useful for diagnosis |
| Run image analysis | AWS services at runtime | Yes; this is not executed locally |

## What this repository does not automate

- Creating or securing an AWS account, configuring billing, setting budgets, or enabling an account's access to Bedrock models.
- Creating AWS credentials, selecting an AWS CLI profile, or granting the human/deployment identity its permissions.
- Publishing `CODE/frontend/index.html` to S3.
- Injecting the Terraform API output into the frontend.
- Authentication or throttling for the public API.
- Custom domain, HTTPS website hosting, monitoring alarms, cost controls, or a remote Terraform state backend.
- Provisioning an S3 upload/event-trigger pipeline for uploaded images. The current browser sends base64 image data directly to API Gateway; the S3 bucket is only the frontend host.

## Updating or redeploying

- Changes under `CODE/lambda/` are included in the archive by Terraform. Run `terraform plan` and `terraform apply` to update the Lambda deployment.
- Changes to the Terraform configuration require a new plan/apply.
- Changes to `CODE/frontend/index.html` require another S3 upload. Terraform will not publish that file.
- If an apply recreates the API or you deploy to a new account/region, update `API_ENDPOINT` and upload the page again.
- `environment` currently has no effect because no resource references it.

## Cleanup

To delete the provisioned AWS resources, run from `CODE/terraform`:

```powershell
terraform destroy
```

Review the destroy plan before confirming. The S3 bucket has `force_destroy = true`, so Terraform can remove its contents during destruction. This setting can remove the uploaded frontend object as well. Keep the Terraform state and use the same state/credentials that created the resources; do not delete resources manually in the Console while expecting Terraform state to update automatically.

Destroying these resources does not necessarily remove account-level Bedrock enablement, billing configuration, local Terraform files/state, or any separate resources not managed by this Terraform configuration.

## Troubleshooting quick reference

| Symptom | Likely checks |
|---|---|
| `terraform init` fails | Internet/provider registry access, Terraform installation, provider constraints, and current working directory. |
| `terraform plan/apply` says access denied | Confirm `aws sts get-caller-identity`; check deployment-role IAM permissions and `iam:PassRole`. |
| S3 website returns 403 or does not show the page | Confirm `index.html` was uploaded, object key/content type, bucket policy, and account/organization public-access restrictions. |
| Browser reports CORS failure | Verify frontend endpoint, API stage deployment, `OPTIONS` method, and response headers. Check browser Network details; CORS can mask an underlying API error. |
| API returns 500 | Inspect Lambda CloudWatch logs; verify role policies, image input, region, model ID, Bedrock account access, and service quotas. |
| API URL responds but function is not invoked | Check API Gateway `POST /analyze` integration, deployed `v1` stage, and Lambda permission. |
| Bedrock reports model/access errors | Confirm selected region, model ID, model availability/access, account guardrails, and `bedrock:InvokeModel` permission. |

For the detailed source-level flow, see [PROJECT_DOCUMENTATION.md](./PROJECT_DOCUMENTATION.md).

