# Terraform End-to-End Guide

## Table of contents

1. [What Terraform is](#what-terraform-is)
2. [Why Terraform is used](#why-terraform-is-used)
3. [Where Terraform is used](#where-terraform-is-used)
4. [How Terraform works](#how-terraform-works)
5. [Terraform configuration concepts](#terraform-configuration-concepts)
6. [The Terraform lifecycle](#the-terraform-lifecycle)
7. [How Terraform is used in this project](#how-terraform-is-used-in-this-project)
8. [End-to-end deployment workflow](#end-to-end-deployment-workflow)
9. [State, variables, and environments](#state-variables-and-environments)
10. [Security and operational considerations](#security-and-operational-considerations)
11. [Commands and troubleshooting](#commands-and-troubleshooting)

---

## What Terraform is

Terraform is an infrastructure-as-code (IaC) tool made by HashiCorp. It lets teams describe infrastructure in text files and then create, update, and remove that infrastructure through a consistent workflow.

A Terraform configuration uses the HashiCorp Configuration Language (HCL). Terraform reads the configuration, compares it with known infrastructure state, and asks a provider to perform the required API operations.

Example:

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "example-unique-name"
}
```

This is a declaration of a desired AWS S3 bucket. Terraform determines whether the bucket already exists and how to reconcile it.

Terraform is not the application itself. It does not run JavaScript or Python application logic. In this project, Terraform provisions AWS resources, packages the Lambda source, and passes values into AWS. Lambda and the application services perform the runtime image analysis.

## Why Terraform is used

Terraform provides several benefits:

| Benefit | Meaning |
|---|---|
| Repeatability | The same configuration can provision the same resource graph repeatedly. |
| Version control | Infrastructure changes can be reviewed in Git or another version-control system. |
| Documentation | Configuration shows the intended AWS resources and relationships. |
| Change preview | `terraform plan` shows what Terraform intends to change before applying it. |
| Dependency management | Terraform creates and deletes resources in an appropriate order. |
| Drift detection | Terraform can compare declared configuration with recorded and real infrastructure state. |
| Multi-cloud support | Providers allow Terraform to manage AWS, Azure, Google Cloud, Kubernetes, GitHub, and other platforms. |
| Automation | CI/CD systems can run validate, plan, and apply operations consistently. |

Without IaC, engineers may manually create resources in cloud consoles. Manual setup is harder to reproduce, review, audit, and tear down consistently.

## Where Terraform is used

Terraform is commonly used for:

- Cloud networks, subnets, routing, firewalls, DNS, and load balancers.
- Virtual machines, containers, Kubernetes clusters, and serverless functions.
- IAM identities, policies, roles, and permissions.
- Databases and managed storage.
- API gateways and event-driven integrations.
- Monitoring, logging, alerts, and dashboards.
- SaaS services such as source repositories, identity providers, and secret-management platforms.

In this project, Terraform is used only for the AWS infrastructure path under `CODE/terraform/`. It manages the Lambda execution role, IAM policies, Lambda function, API Gateway REST API, CORS configuration, S3 static website bucket, and public bucket configuration.

## How Terraform works

Terraform uses the following main concepts.

### Providers

A provider translates Terraform resources into calls to an external service API.

This project declares the AWS provider:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

The AWS provider authenticates through the AWS credential chain and creates AWS resources in the configured region.

### Resources

Resources are infrastructure objects Terraform should manage, for example:

```hcl
resource "aws_lambda_function" "image_analyzer_lambda" {
  # Configuration omitted
}
```

`aws_lambda_function` is the resource type. `image_analyzer_lambda` is the local Terraform name used to reference it elsewhere.

### Data sources

A data source reads existing or locally generated information. It does not usually create the object represented by the source.

This project uses:

```hcl
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "../lambda/"
  output_path = "${path.module}/image_analyzer.zip"
}
```

The `archive_file` data source creates a local ZIP containing the Lambda code and dependencies in `CODE/lambda/`.

### Variables

Variables make configurations reusable.

```hcl
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

provider "aws" {
  region = var.aws_region
}
```

Variables can have defaults, but users can override them through CLI flags, environment variables, `.tfvars` files, or automation settings.

### Outputs

Outputs expose useful values after an apply:

```hcl
output "api_gateway_url" {
  value = aws_api_gateway_stage.stage.invoke_url
}
```

In this project, outputs provide the API URL, Lambda function name, S3 bucket name, and website endpoint.

### References and dependencies

Terraform references resources using expressions such as:

```hcl
role = aws_iam_role.lambda_exec_role.arn
```

Terraform understands that the Lambda function depends on the IAM role, so it creates the role first.

Explicit `depends_on` is used when Terraform cannot infer a dependency automatically. The API Gateway deployment, for example, explicitly depends on the relevant methods and integrations.

### State

State records Terraform's mapping between configuration resources and real infrastructure objects. It also stores resource attributes needed for later planning and updates.

For this repository, Terraform uses local state by default because no remote backend is configured. Local state should be kept private and is normally not committed to source control.

## Terraform configuration concepts

### Expressions and interpolation

Terraform uses expressions to combine values:

```hcl
name = "${var.project_name}-lambda-exec-role"
```

Terraform creates names such as `ai-image-analyzer-lambda-exec-role` using the default project name.

### JSON encoding

The AWS provider often expects JSON for IAM policies and API Gateway request templates. This project uses `jsonencode(...)` to generate valid JSON from HCL objects.

### Data computed from resources

After AWS creates a resource, Terraform can use returned values such as an ARN or ID:

```hcl
uri = aws_lambda_function.image_analyzer_lambda.invoke_arn
```

This connects API Gateway to the Lambda function without hardcoding the generated function ARN.

### Lifecycle controls

A lifecycle block modifies resource-change behavior. The API Gateway deployment uses:

```hcl
lifecycle {
  create_before_destroy = true
}
```

This tells Terraform to create a replacement deployment before removing the old one when possible.

## The Terraform lifecycle

### 1. Initialize

```powershell
terraform init
```

Initialization downloads providers and modules, creates the local `.terraform` working directory, and prepares the backend.

Initialization does not create application infrastructure.

### 2. Format

```powershell
terraform fmt
```

Formatting rewrites HCL consistently. Run it after configuration changes.

### 3. Validate

```powershell
terraform validate
```

Validation checks HCL syntax and Terraform type/reference validity. It does not prove that AWS credentials or every cloud service is available.

### 4. Plan

```powershell
terraform plan
```

Planning compares the desired configuration with state and performs provider refreshes where configured. It reports additions, updates, replacements, and destructions.

Review a plan before applying it, especially resources marked as replacement or destruction.

### 5. Apply

```powershell
terraform apply
```

Apply executes the approved plan and updates state after successful operations.

For automation, this can be used with an explicitly saved plan:

```powershell
terraform plan -out=tfplan
terraform apply tfplan
```

Plan files can contain sensitive infrastructure values, so protect them like state files.

### 6. Inspect

```powershell
terraform show
terraform output
terraform state list
```

These commands inspect state and outputs.

### 7. Destroy

```powershell
terraform destroy
```

Destroy removes resources managed by the current configuration and state. It should be reviewed carefully because it can delete data or application endpoints.

## How Terraform is used in this project

### Configuration files

| File | Role |
|---|---|
| `CODE/terraform/main.tf` | Defines the AWS provider and application resources. |
| `CODE/terraform/variables.tf` | Defines region, project name, and environment inputs. |
| `CODE/terraform/outputs.tf` | Exposes deployed resource values. |
| `CODE/lambda/image_analyzer.py` | Application code packaged into the Lambda deployment archive. |
| `CODE/frontend/index.html` | Static browser application, uploaded separately in the current repository. |

### AWS provider

`main.tf` sets the AWS provider region from `var.aws_region`, which defaults to `us-east-1`. It also requires the AWS provider version in the `~> 5.0` major line.

### IAM

Terraform creates:

1. An IAM execution role for Lambda.
2. A trust policy allowing `lambda.amazonaws.com` to assume the role.
3. A CloudWatch Logs policy.
4. A Rekognition and Bedrock policy.
5. Policy attachments linking the role to those policies.

The application service permissions are separate from the identity running `terraform apply`. The deployment identity must be allowed to create and attach the Lambda role and pass it to Lambda.

### Lambda package and function

Terraform packages `CODE/lambda/` into `CODE/terraform/image_analyzer.zip` through the `archive_file` data source.

It then creates an AWS Lambda function with:

- Name based on `var.project_name`.
- Python 3.9 runtime.
- Handler `image_analyzer.lambda_handler`.
- 30-second timeout.
- The generated IAM role.
- A source-code hash to help detect Lambda package changes.

The Lambda code:

1. Reads a JSON request body.
2. Finds the `image` property containing base64 image bytes.
3. Calls Rekognition `DetectLabels`.
4. Builds a prompt from labels.
5. Calls Bedrock using `mistral.mistral-small-2402-v1:0`.
6. Returns labels and a generated description.

### API Gateway

Terraform creates a REST API, an `/analyze` resource, and a `POST` method.

The POST method uses `AWS_PROXY` integration, meaning API Gateway passes the HTTP request to Lambda and Lambda returns the HTTP status, headers, and body.

Terraform also creates:

- An unauthenticated `OPTIONS` mock integration.
- CORS method and integration responses.
- A Lambda invoke permission.
- A deployment and a stage named `v1`.

The final browser URL is the stage invoke URL plus `/analyze`, for example:

```text
https://example.execute-api.us-east-1.amazonaws.com/v1/analyze
```

### S3 frontend hosting

Terraform creates a randomly suffixed S3 bucket for the frontend. The random suffix is calculated using `random_id`.

It configures:

- `index.html` as the index document.
- `index.html` as the error document.
- Public `s3:GetObject` access through a bucket policy.
- Bucket-level public-access-block settings as values that allow a public website.

Terraform creates the bucket but **does not upload `CODE/frontend/index.html`**. The HTML must be uploaded separately with AWS CLI or an additional Terraform resource.

### Outputs

`CODE/terraform/outputs.tf` exports:

- `api_gateway_url`
- `lambda_function_name`
- `frontend_bucket_name`
- `frontend_website_endpoint`

`main.tf` also contains a duplicate output named `frontend_website_url`. A provider must be consistent about output names, and a production configuration would normally keep one definition per name.

### Resource dependencies in the runtime flow

The complete deployed flow is:

```text
Browser
  |
  | POST base64 JSON to stage URL + /analyze
  v
API Gateway
  |
  | AWS proxy event
  v
Lambda
  |-> Rekognition DetectLabels
  |
  |-> Bedrock InvokeModel
  v
JSON response
  |
  v
Browser labels and description
```

## End-to-end deployment workflow

Run the following from `CODE/terraform`.

### 1. Configure AWS authentication

Use an approved AWS CLI profile or identity-provider workflow:

```powershell
aws sts get-caller-identity
```

The returned account and identity must be the intended deployment target.

Do not place access keys in Terraform variables or source files.

### 2. Initialize providers

```powershell
terraform init
```

### 3. Format and validate

```powershell
terraform fmt
terraform validate
```

### 4. Review the plan

```powershell
terraform plan
```

Confirm:

- AWS account and region.
- Project name.
- Public S3 configuration.
- IAM wildcard permissions.
- Lambda runtime and deployment package.
- API Gateway route and stage.

### 5. Apply

```powershell
terraform apply
```

### 6. Read outputs

```powershell
$apiUrl = terraform output -raw api_gateway_url
$bucket = terraform output -raw frontend_bucket_name
$website = terraform output -raw frontend_website_endpoint

$apiUrl
$bucket
$website
```

### 7. Configure the frontend

Set `API_ENDPOINT` in `CODE/frontend/index.html` to:

```text
<api_gateway_url>/analyze
```

For example:

```javascript
const API_ENDPOINT = 'https://example.execute-api.us-east-1.amazonaws.com/v1/analyze';
```

The existing endpoint is deployment-specific and must be updated for a new deployment.

### 8. Publish the frontend

From the project root:

```powershell
aws s3 cp .\CODE\frontend\index.html "s3://$bucket/index.html" --content-type "text/html"
```

Then open the output website URL in a browser.

### 9. Test

Select a PNG or JPEG and confirm:

1. The page returns a local preview.
2. The POST reaches API Gateway.
3. Lambda receives the base64 image.
4. Rekognition returns labels.
5. Bedrock returns a description.
6. The browser renders both results.

Check CloudWatch Logs if the API returns an error.

### 10. Update

- Lambda code change: run `terraform apply` to package and update Lambda.
- Terraform change: run plan and apply.
- Frontend code change: upload `index.html` to S3 again.
- API recreation or region/account change: update the frontend endpoint and re-upload it.

### 11. Destroy

From `CODE/terraform`:

```powershell
terraform destroy
```

The S3 bucket uses `force_destroy = true`, so Terraform can delete uploaded bucket objects during destruction.

## State, variables, and environments

### Variables

The project defines:

| Variable | Default | Actual effect |
|---|---|---|
| `aws_region` | `us-east-1` | AWS provider region. |
| `project_name` | `ai-image-analyzer` | Prefix used in resource names. |
| `environment` | `dev` | Declared but not currently used by resources. |

Override variables when needed:

```powershell
terraform apply `
  -var="aws_region=us-west-2" `
  -var="project_name=visio-demo"
```

Changing region or project name may recreate resources. The Lambda Bedrock model must also be available and enabled in the selected region.

### Separate environments

The current configuration is intended for a small deployment and does not provide separate state/workspaces or environment-specific `.tfvars` files.

For development, staging, and production, a stronger design would use:

- Separate state per environment.
- A remote backend with encryption and locking.
- Environment-specific variables.
- CI approval for production applies.
- Unique project names and accounts or namespaced resource names.
- The environment value in tags and resource names.

## Security and operational considerations

### Public API

The API method uses `authorization = "NONE"`. It has no Cognito, IAM, API key, or application authentication in the current Terraform.

Production use should consider authentication, throttling, usage plans, rate limits, WAF rules, request validation, and abuse prevention.

### Public S3 website

The frontend bucket grants public object reads and disables the relevant bucket public-access blocks. Do not place secrets or private data in this bucket.

For production HTTPS and a custom domain, consider CloudFront with an S3 origin, TLS certificate, cache policy, and origin access control.

### IAM permissions

The AI policy grants:

- Rekognition `DetectLabels`
- Bedrock `InvokeModel`

on `"Resource": "*"` in the current configuration. A security review should check whether AWS supports narrower resources for the target services and model.

### Input validation

The frontend file input accepts PNG and JPEG, but this is only a browser hint. Lambda should validate:

- Maximum payload size.
- Base64 decoding.
- Image type and dimensions.
- Malformed or empty input.
- API Gateway and service limits.

The function currently catches exceptions and returns exception text to the client. Production implementations should return a generic client error while logging diagnostic details in CloudWatch.

### State protection

Local Terraform state can contain resource IDs and potentially sensitive values. Protect and back up the state file. For team use, use a remote backend with encryption and state locking.

### Cost

This application can generate charges for:

- Lambda invocations and duration.
- API Gateway requests.
- Rekognition calls.
- Bedrock model tokens/invocations.
- S3 storage and requests.
- CloudWatch Logs.

Set budgets and alerts before testing at scale.

### Runtime support

The Lambda runtime is Python 3.9. AWS runtime availability changes over time. Before deployment, verify that the runtime is still supported and update it if necessary.

## Commands and troubleshooting

| Goal | Command |
|---|---|
| Check Terraform | `terraform version` |
| Initialize | `terraform init` |
| Format code | `terraform fmt -check` or `terraform fmt` |
| Validate syntax | `terraform validate` |
| Preview changes | `terraform plan` |
| Save plan | `terraform plan -out=tfplan` |
| Apply | `terraform apply` |
| Apply saved plan | `terraform apply tfplan` |
| List outputs | `terraform output` |
| Read one output | `terraform output -raw api_gateway_url` |
| List managed resources | `terraform state list` |
| Show state details | `terraform show` |
| Remove resources | `terraform destroy` |
| Check AWS identity | `aws sts get-caller-identity` |

### Terraform cannot find providers

Check network access to the provider registry and run `terraform init -upgrade` only after reviewing provider changes.

### AWS permission denied

Check the deployment identity with `aws sts get-caller-identity`, then verify permissions for IAM, Lambda, API Gateway, S3, and `iam:PassRole`.

### S3 website is inaccessible

Verify:

- `index.html` was uploaded.
- The bucket policy allows `s3:GetObject`.
- Public access is allowed by both bucket and account settings.
- The browser is using the S3 website endpoint, not a private object URL.

### CORS errors

Verify the frontend endpoint, `/analyze` integration, `OPTIONS` method, CORS headers, and API deployment/stage. Browser CORS errors can conceal an underlying HTTP or service error.

### Lambda returns 500

Inspect the CloudWatch Logs group for the Lambda function. Check:

- Base64 image data.
- Rekognition permissions and region.
- Bedrock model availability and account access.
- Bedrock model ID and response format.
- Lambda timeout and service quotas.

## Related documentation

- [Project documentation](./PROJECT_DOCUMENTATION.md)
- [AWS setup guide](./AWS_SETUP_GUIDE.md)
- [Terraform variables](./CODE/terraform/variables.tf)
- [Terraform resources](./CODE/terraform/main.tf)
- [Terraform outputs](./CODE/terraform/outputs.tf)
