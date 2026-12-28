# VISIO — AI Image Analyzer

## What this document covers

This guide explains the project as it exists in this repository: its components, the likely implementation sequence, the runtime request flow, and how to provision and operate it. The repository contains source and infrastructure definitions, but no commit history, setup log, tests, or deployment record. Therefore, the “step-by-step creation” section reconstructs the order implied by the implementation; it cannot establish the exact historical order in which the original author wrote each file.

The project is a small serverless image-analysis application. A browser page sends an image directly to an API Gateway endpoint. A Lambda function asks Amazon Rekognition for image labels, then asks an Amazon Bedrock Mistral model to turn those labels into one sentence. The page displays both results.

## Repository contents

| Path | Purpose |
|---|---|
| `CODE/frontend/index.html` | Self-contained static web page: markup, styling, image preview, API request, and results display. |
| `CODE/lambda/image_analyzer.py` | Python Lambda handler that decodes the uploaded image, calls Rekognition and Bedrock, and returns JSON. |
| `CODE/terraform/main.tf` | AWS provider configuration and infrastructure resources: IAM, Lambda packaging/function, API Gateway, and the public S3 website bucket. |
| `CODE/terraform/variables.tf` | Region and project-name inputs, plus an `environment` variable. |
| `CODE/terraform/outputs.tf` | Terraform outputs for the API, function, bucket, and website endpoint. |
| `ARCHITECTURE/Architecture.png` | A conceptual architecture diagram. Some paths shown in it differ from the implementation; see [Diagram versus deployed code](#diagram-versus-deployed-code). |

There is no application build system or frontend package manifest: the frontend is plain HTML/CSS/JavaScript. There is also no requirements file, automated test suite, Terraform backend configuration, or Terraform state committed in the repository.

## Architecture at a glance

```text
Browser
  ├─ loads the static page from an S3 website endpoint
  └─ POSTs JSON containing a base64-encoded image
       ↓
API Gateway REST API: POST /analyze (stage: v1)
       ↓ AWS proxy integration
Lambda: image_analyzer.lambda_handler (Python 3.9)
  ├─ Amazon Rekognition DetectLabels
  └─ Amazon Bedrock InvokeModel (Mistral Small 2402)
       ↓
JSON response: labels + generated description
       ↓
Browser renders the description and label chips
```

Terraform creates and configures the AWS resources. The S3 bucket in the current Terraform is for serving the static frontend; image bytes are not stored in that bucket by the application.

## Components and responsibilities

### Frontend

`CODE/frontend/index.html` contains the complete user interface:

1. The page presents the VISIO upload interface and accepts PNG and JPEG files through a browser file input.
2. On selection, JavaScript reads the file twice with `FileReader`: once to show a local preview and once to extract the base64 data after the data-URL comma. The Analyze button is enabled once the preview reader finishes.
3. On Analyze, the page sends a `POST` request with `Content-Type: application/json` and a JSON body shaped as `{"image":"<base64>"}`.
4. While waiting, it shows a loading indicator. On success it uses `textContent` to display the generated description and creates label elements for each returned label.
5. On failure it writes an error message into the description area and logs the error in the browser console.

The page uses inline CSS and JavaScript. Google Fonts are loaded from Google Fonts, so the typography depends on an external network connection. The API endpoint is hardcoded in the JavaScript; see [Configuration that must be kept in sync](#configuration-that-must-be-kept-in-sync).

### API Gateway

Terraform creates an API Gateway **REST API** with:

- A resource path `/analyze`.
- An unauthenticated `POST` method.
- An `AWS_PROXY` integration that forwards the request to Lambda.
- An unauthenticated `OPTIONS` method with a mock integration and CORS response headers for browser preflight.
- A `v1` stage.
- A Lambda permission allowing API Gateway to invoke the function.

The stage invoke URL is exported as `api_gateway_url`. The full request path is that stage URL plus `/analyze`.

### Lambda processing

`CODE/lambda/image_analyzer.py` creates Rekognition and Bedrock Runtime clients at module load time, then handles each API event as follows:

1. Reads `event["body"]` (using `{}` if absent) and parses the JSON.
2. Looks up the `image` property. If absent or empty, returns HTTP 400 with `{"error":"No image provided"}`.
3. Base64-decodes the image string into bytes.
4. Calls `rekognition.detect_labels` with the image bytes, `MaxLabels=10`, and `MinConfidence=80`.
5. Extracts each label's `Name`.
6. If Rekognition returns no labels, returns HTTP 200 with an empty `labels` list and `"No labels detected."`; it skips Bedrock in this case.
7. Otherwise constructs a prompt asking for one clear, natural English sentence based on the labels.
8. Calls Bedrock `invoke_model` using model ID `mistral.mistral-small-2402-v1:0`, `max_tokens=100`, `temperature=0.5`, and `top_p=0.9`.
9. Reads `outputs[0].text` from the Bedrock response and returns it alongside the labels.

Success and error responses include CORS headers. Any exception in the handler is logged to CloudWatch and returned as HTTP 500 with the exception text in the response body.

### Terraform and AWS resources

`CODE/terraform/main.tf` declares:

- An AWS provider, with region supplied by `aws_region`.
- An IAM execution role trusted by Lambda.
- One policy for CloudWatch Logs and one policy for Rekognition `DetectLabels` and Bedrock `InvokeModel`, attached to the role.
- An `archive_file` data source that zips `../lambda/` into `CODE/terraform/image_analyzer.zip`.
- A Lambda function configured with handler `image_analyzer.lambda_handler`, runtime `python3.9`, and a 30-second timeout. The archive hash is used as the deployment source hash.
- API Gateway methods, integrations, CORS responses, deployment, stage, and invocation permission.
- A random suffix and an S3 bucket for the static website. The website is configured to serve `index.html`; an error document also points to `index.html`.
- An S3 public-access-block configuration that disables the relevant public-access blocks, and a bucket policy granting public `s3:GetObject`.
- A `frontend_website_url` output.

The archive and random resources rely on Terraform's `archive` and `random` providers as well as `aws`; only `aws` is explicitly listed in the `required_providers` block. `terraform init` resolves the providers referenced by the configuration.

`variables.tf` defaults to region `us-east-1` and project name `ai-image-analyzer`. The `environment` variable defaults to `dev`, but it is not referenced by any current resource, so changing it does not currently change resource names or behavior.

`outputs.tf` exports the API stage invoke URL, Lambda function name, S3 bucket name, and S3 website endpoint. The website endpoint is also exported in `main.tf` under a second output name (`frontend_website_url`).

## Reconstructed implementation sequence: what, how, and why

The following is a logical build sequence inferred from the current files, not a verified historical record.

1. **Define the user outcome.** The interface and Lambda establish the intended behavior: accept an image, identify recognizable objects/scenes, and present both machine-detected labels and a natural-language summary. This separates objective visual labels from a more readable generated description.
2. **Build the browser experience.** The frontend was implemented as a single static HTML file, with the upload control, preview, loading state, and result sections in one place. This avoids a frontend build pipeline and lets S3 website hosting serve the page directly.
3. **Choose managed analysis services.** Rekognition performs image-label detection, while Bedrock generates a sentence from those labels. The Lambda function coordinates both calls so the browser does not need AWS credentials or call those services directly.
4. **Implement the Lambda request contract.** The browser sends the image as base64 in JSON. Lambda decodes it and passes raw bytes to Rekognition. The labels are then used to form a Bedrock prompt. A stable JSON response (`labels` and `description`) keeps the browser UI independent of the AWS SDK response formats.
5. **Add API Gateway as the browser-facing entry point.** The REST API exposes `POST /analyze` and forwards the request using Lambda proxy integration. An `OPTIONS` response and CORS headers support cross-origin browser requests from the S3 website origin.
6. **Create least-complex deployment infrastructure with Terraform.** Terraform packages the Lambda source and declares its IAM role, permissions, API, and static website bucket. This makes the infrastructure repeatable and records the resource configuration as code rather than requiring each resource to be created manually.
7. **Connect build outputs to deployment operations.** Terraform outputs the generated API URL, function name, bucket name, and website endpoint. These values identify where the API and website are deployed; the frontend's API URL still needs to be configured manually as described below.
8. **Document deployment gaps and operational cautions.** The committed Terraform provisions a website bucket but not its HTML object. Likewise, the frontend talks directly to API Gateway rather than uploading image files to S3. These distinctions matter when turning the infrastructure into a working deployment.

## End-to-end request flow

1. A user opens the S3 static website endpoint and selects a PNG or JPEG.
2. The browser displays a local preview. The image data is converted to base64; it is not uploaded to S3.
3. The user clicks **Analyze Image**. The browser sends `POST <API stage URL>/analyze` with `{"image":"<base64>"}`.
4. API Gateway forwards the event to Lambda. The Lambda execution role authorizes calls to Rekognition, Bedrock, and CloudWatch Logs.
5. Rekognition returns up to ten labels at or above 80% confidence.
6. If labels exist, Lambda asks the configured Bedrock model for one sentence using those labels. Otherwise it returns the no-label result without invoking Bedrock.
7. Lambda returns a JSON response; API Gateway relays it to the browser.
8. The browser renders the description and label chips, or displays an error message.

### API contract

**Request**

```http
POST /v1/analyze
Content-Type: application/json
```

```json
{
  "image": "BASE64_ENCODED_IMAGE_BYTES"
}
```

The `/v1` portion is the deployed stage; `/analyze` is the resource path.

**Successful response**

```json
{
  "labels": ["Dog", "Grass"],
  "description": "A dog is standing in a grassy area."
}
```

The example is illustrative; actual labels and generated text depend on the input image and model output. When no labels are detected, the description is `"No labels detected."` and `labels` is an empty array.

**Error responses**

- Missing image: HTTP 400, JSON `{"error":"No image provided"}`.
- Processing exception: HTTP 500, JSON containing an `error` string.

## Deploying the current implementation

### Prerequisites

- Terraform installed.
- AWS CLI installed and configured with credentials for the target account, or another supported AWS credentials configuration.
- Permissions to create IAM roles/policies, Lambda functions, API Gateway resources, S3 buckets and policies, and the other resources Terraform declares.
- Access to the selected Amazon Bedrock model in the chosen region. The configured region defaults to `us-east-1`; verify that the model is available and enabled for the account there.
- An AWS Lambda runtime supported by AWS. The configuration currently requests Python 3.9; verify current Lambda runtime availability before deployment and update the configuration if needed.

### Provision infrastructure

In PowerShell:

```powershell
Set-Location .\CODE\terraform
terraform init
terraform validate
terraform plan
terraform apply
```

Review the plan before applying. The S3 bucket policy makes website objects publicly readable, and the Lambda AI-service policy uses `"Resource": "*"`. These are consequential access choices, not private-by-default settings.

After apply, capture the values:

```powershell
$apiStageUrl = terraform output -raw api_gateway_url
$bucketName = terraform output -raw frontend_bucket_name
$websiteUrl = terraform output -raw frontend_website_endpoint
```

### Configure and publish the frontend

1. Open `CODE/frontend/index.html`.
2. Replace the hardcoded `API_ENDPOINT` value with the stage URL followed by `/analyze`. For example, if `terraform output -raw api_gateway_url` returns `https://example.execute-api.us-east-1.amazonaws.com/v1`, the endpoint should be `https://example.execute-api.us-east-1.amazonaws.com/v1/analyze`.
3. Upload the HTML file to the bucket created by Terraform. The repository currently has no `aws_s3_object` resource or frontend upload step in Terraform, so creating the bucket alone does **not** publish the page.

   From the project root, using AWS CLI:

   ```powershell
   aws s3 cp .\CODE\frontend\index.html "s3://$bucketName/index.html" --content-type "text/html"
   ```

4. Open `$websiteUrl` in a browser and test with a small PNG or JPEG. The S3 website endpoint is the URL intended for this static website.

For repeatable deployments, consider adding an explicit Terraform-managed `aws_s3_object` (with a content hash/etag strategy) or a documented upload script. Keep the frontend endpoint synchronized with the API output whenever the API is recreated or deployed in a different account or region.

### Tear down

From `CODE/terraform`, run:

```powershell
terraform destroy
```

Review the destroy plan before confirming. The bucket has `force_destroy = true`, meaning Terraform may remove objects in that bucket when destroying it. This is useful for cleanup but makes the bucket unsuitable for retaining data that must survive a destroy.

## Diagram versus deployed code

`ARCHITECTURE/Architecture.png` is useful as a conceptual picture, but it does not exactly describe the implementation in this repository:

- It depicts image uploads being stored in S3 and an S3-triggered processing flow. No Lambda S3 event notification, image-upload endpoint, or application S3 write is present in `main.tf`, `image_analyzer.py`, or the frontend.
- The current browser sends base64 image data directly to API Gateway, and API Gateway invokes Lambda.
- The S3 bucket defined by Terraform hosts the static frontend. Terraform does not upload `index.html` into it.
- The implemented Lambda calls Rekognition and then Bedrock sequentially. There is no separate S3-based image-processing path.

Treat the code and Terraform configuration as the source of truth for current behavior; update either the diagram or implementation if the S3 image-storage flow is intended.

## Configuration that must be kept in sync

- **AWS region:** `aws_region` controls the AWS provider region, and the Lambda's AWS SDK clients use the Lambda execution environment's region by default. Bedrock model availability must match that region.
- **Project name:** `project_name` prefixes named resources and the S3 bucket name. The random bucket suffix avoids collisions, but the project name still needs to comply with AWS naming rules for each named resource.
- **Frontend API URL:** `API_ENDPOINT` is hardcoded in the HTML rather than injected from Terraform. It must match the deployed API stage URL plus `/analyze`.
- **Frontend object deployment:** the current Terraform creates the bucket but does not publish `index.html`; upload it separately or add an object resource.
- **Environment variable:** `environment` is declared but unused; it currently has no effect.
- **Lambda runtime/model:** runtime is `python3.9`, and model ID is `mistral.mistral-small-2402-v1:0`. Both are fixed in the Terraform or Lambda source and may need changes as AWS support and account model access change.

## Security, reliability, and cost notes

- The API method has `authorization = "NONE"`; anyone who can reach the endpoint can attempt requests. There is no authentication, throttling configuration, or application-level rate limiting in this project.
- The S3 website is deliberately public: public-access blocks are disabled and `s3:GetObject` is allowed for `Principal = "*"`. Do not put secrets or private files in that bucket.
- The Lambda AI policy grants Rekognition and Bedrock actions on `"Resource": "*"`. Review whether narrower resource scoping is supported and appropriate for the target account.
- The frontend sends the image to a public API endpoint over HTTPS. Do not treat the page's client-side checks as security validation. The file input's `accept` attribute is only a browser hint; the backend does not verify the actual media type or image dimensions.
- Images are base64 encoded in a JSON body, increasing payload size. API Gateway request-size constraints and service throttling apply; this implementation has no resizing, size validation, or S3-based large-file upload workflow.
- The Lambda catches all exceptions and returns the exception text to the caller. This is convenient during development but can disclose implementation/service details; production deployments should return a generic client error and retain diagnostic details in logs.
- The application incurs charges based on AWS usage (including Lambda, API Gateway, Rekognition, Bedrock, S3, and CloudWatch Logs). Set budgets/alerts and verify service pricing for the intended traffic and model.
- The S3 static website endpoint is not itself an HTTPS website endpoint. For production HTTPS and a custom domain, use an appropriate fronting service such as CloudFront and configure the origin and TLS certificate.

## Current limitations and notable omissions

1. Frontend deployment is manual; Terraform does not upload the page.
2. The API URL is hardcoded in the frontend.
3. There is no authentication, request throttling, input-size validation, or backend media-type validation.
4. No image is persisted by the implemented analysis flow.
5. No automated tests or CI workflow are included.
6. `environment` is unused.
7. The Lambda returns raw exception text to API callers.
8. The Terraform IAM policies and public website configuration are broad and should be reviewed before production use.
9. The architecture diagram includes behavior that is not implemented.

## File-by-file reading guide

- Start with `CODE/terraform/variables.tf` to see the deployment inputs.
- Read `CODE/terraform/main.tf` for the actual AWS resource graph and Lambda packaging behavior.
- Read `CODE/terraform/outputs.tf` for values needed after deployment.
- Read `CODE/lambda/image_analyzer.py` for the API event shape and AWS service calls.
- Read `CODE/frontend/index.html` for the page, browser-side data flow, and hardcoded endpoint.
- Compare `ARCHITECTURE/Architecture.png` with the code using the discrepancy notes above.

