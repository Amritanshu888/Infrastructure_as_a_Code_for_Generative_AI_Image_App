# Terraform Folder: Line-by-Line Explanation

This document explains every Terraform file in `CODE/terraform/`:

- `main.tf`
- `variables.tf`
- `outputs.tf`

The explanations use the code as it exists in the repository. Blank lines are formatting and do not produce infrastructure behavior.

## 1. `variables.tf`

File purpose: declares values that control the Terraform deployment.

```hcl
variable "aws_region" {
  description = "The AWS region to deploy resources in."
  type        = string
  default     = "us-east-1"
}
```

| Line | Explanation |
|---|---|
| `variable "aws_region"` | Declares an input variable named `aws_region`. It can be referenced in configuration as `var.aws_region`. |
| `{` | Starts the variable block. |
| `description = ...` | Documents the variable's purpose. Terraform does not use this text as runtime logic. |
| `type = string` | Restricts the supplied value to a string. Terraform rejects incompatible values. |
| `default = "us-east-1"` | Uses `us-east-1` when no override is provided. |
| `}` | Ends the `aws_region` variable block. |

```hcl
variable "project_name" {
  description = "A unique name for the project to prefix resources."
  type        = string
  default     = "ai-image-analyzer"
}
```

| Line | Explanation |
|---|---|
| `variable "project_name"` | Declares the input variable used to build AWS resource names. |
| `description = ...` | Explains that this value prefixes project resources. |
| `type = string` | Requires a text value. |
| `default = "ai-image-analyzer"` | Uses this project name unless an override is supplied. |
| `}` | Ends the `project_name` block. |

```hcl
variable "environment" {
  description = "Deployment environment (e.g., dev, staging, prod)"
  type        = string
  default     = "dev"
}
```

| Line | Explanation |
|---|---|
| `variable "environment"` | Declares an environment variable. |
| `description = ...` | Documents common values: `dev`, `staging`, or `prod`. |
| `type = string` | Requires a text value. |
| `default = "dev"` | Uses `dev` unless overridden. |
| `}` | Ends the variable block. |

### Important note

`environment` is declared but is not referenced anywhere in `main.tf` or `outputs.tf`. Changing it will not change AWS resource names or behavior in the current configuration.

## 2. `main.tf`

### Terraform and AWS provider setup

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

| Line | Explanation |
|---|---|
| `terraform {` | Starts Terraform-specific configuration. |
| `required_providers {` | Defines provider requirements for this configuration. |
| `aws = {` | Starts requirements for the provider identified locally as `aws`. |
| `source = "hashicorp/aws"` | Downloads the official AWS provider from the HashiCorp namespace. |
| `version = "~> 5.0"` | Requires a compatible AWS provider version in the 5.x release line. |
| `}` | Ends the AWS provider requirement. |
| `}` | Ends `required_providers`. |
| `}` | Ends the Terraform configuration block. |

```hcl
provider "aws" {
  region = var.aws_region
}
```

| Line | Explanation |
|---|---|
| `provider "aws" {` | Starts configuration for the AWS provider. |
| `region = var.aws_region` | Uses the `aws_region` variable for AWS API operations. |
| `}` | Ends the provider block. |

---

## IAM execution role

```hcl
resource "aws_iam_role" "lambda_exec_role" {
  name = "${var.project_name}-lambda-exec-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Action = "sts:AssumeRole",
      Effect = "Allow",
      Principal = {
        Service = "lambda.amazonaws.com"
      }
    }]
  })
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_iam_role"` | Declares an AWS IAM role resource. |
| `"lambda_exec_role"` | Is the local Terraform name for the role. Other Terraform blocks reference `aws_iam_role.lambda_exec_role`. |
| `name = "${var.project_name}-lambda-exec-role"` | Builds the AWS role name. The default becomes `ai-image-analyzer-lambda-exec-role`. |
| `assume_role_policy = jsonencode({...})` | Defines the trust policy in JSON. `jsonencode` converts HCL objects into JSON. |
| `Version = "2012-10-17"` | Uses the standard IAM policy language version. |
| `Statement = [{ ... }]` | Starts a list containing one IAM statement. |
| `Action = "sts:AssumeRole"` | Allows the designated service to assume this role. |
| `Effect = "Allow"` | Grants the specified action instead of denying it. |
| `Principal = { Service = "lambda.amazonaws.com" }` | Permits the AWS Lambda service, not a Lambda function by itself, to assume the role. |
| Final `})` | Ends `jsonencode`. |
| Final `}` | Ends the IAM role resource. |

---

## CloudWatch Logs IAM policy

```hcl
resource "aws_iam_policy" "lambda_logging_policy" {
  name        = "${var.project_name}-lambda-logging-policy"
  description = "IAM policy for Lambda logs"

  policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Action = [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      Effect   = "Allow",
      Resource = "arn:aws:logs:*:*:*"
    }]
  })
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_iam_policy"` | Declares a reusable customer-managed IAM policy. |
| `"lambda_logging_policy"` | Is the local Terraform name. |
| `name = ...` | Creates a policy name using the project name. |
| `description = ...` | Documents that this policy grants Lambda logging permissions. |
| `policy = jsonencode({...})` | Builds the policy JSON accepted by IAM. |
| `Version = "2012-10-17"` | Sets the IAM policy language version. |
| `Statement = [{ ... }]` | Creates one permission statement. |
| `Action = [ ... ]` | Grants three CloudWatch Logs actions. |
| `logs:CreateLogGroup` | Allows Lambda to create a log group if needed. |
| `logs:CreateLogStream` | Allows it to create a stream inside the log group. |
| `logs:PutLogEvents` | Allows it to write log messages. |
| `Effect = "Allow"` | Grants these actions. |
| `Resource = "arn:aws:logs:*:*:*"` | Applies to CloudWatch Logs resources in all supported region/account combinations represented by the wildcard ARN. |

---

## Rekognition and Bedrock IAM policy

```hcl
resource "aws_iam_policy" "lambda_ai_services_policy" {
  name        = "${var.project_name}-ai-services-policy"
  description = "IAM policy for Rekognition + Bedrock"

  policy = jsonencode({
    Version = "2012-10-17",
    Statement = [
      {
        Action   = "rekognition:DetectLabels",
        Effect   = "Allow",
        Resource = "*"
      },
      {
        Action   = "bedrock:InvokeModel",
        Effect   = "Allow",
        Resource = "*"
      }
    ]
  })
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_iam_policy"` | Declares the IAM policy for application AI service access. |
| `"lambda_ai_services_policy"` | Is the local Terraform name. |
| `name = ...` | Creates the AWS policy name from the project name. |
| `description = ...` | Documents that Rekognition and Bedrock are included. |
| `Statement = [ ... ]` | Contains two independent permission statements. |
| `rekognition:DetectLabels` | Allows the Lambda role to analyze images and return visual labels. |
| Rekognition `Resource = "*"` | Grants this action broadly because the project does not specify a narrower Rekognition resource ARN. |
| `bedrock:InvokeModel` | Allows Lambda to send prompts to an enabled Bedrock model. |
| Bedrock `Resource = "*"` | Grants model invocation broadly. A stronger implementation may scope this to a specific model ARN. |

---

## IAM policy attachments

```hcl
resource "aws_iam_role_policy_attachment" "lambda_logs_attach" {
  role       = aws_iam_role.lambda_exec_role.name
  policy_arn = aws_iam_policy.lambda_logging_policy.arn
}
```

| Line | Explanation |
|---|---|
| `resource "aws_iam_role_policy_attachment"` | Declares an attachment between an IAM role and policy. |
| `"lambda_logs_attach"` | Local name for the attachment. |
| `role = aws_iam_role.lambda_exec_role.name` | Uses the role's AWS name created earlier in the configuration. |
| `policy_arn = aws_iam_policy.lambda_logging_policy.arn` | Uses the ARN Terraform receives after AWS creates the logging policy. |
| `}` | Ends the attachment. |

```hcl
resource "aws_iam_role_policy_attachment" "lambda_ai_services_attach" {
  role       = aws_iam_role.lambda_exec_role.name
  policy_arn = aws_iam_policy.lambda_ai_services_policy.arn
}
```

| Line | Explanation |
|---|---|
| The resource declaration | Creates a second policy attachment. |
| `role = ...` | Attaches the policy to the same Lambda execution role. |
| `policy_arn = ...arn` | Adds Rekognition and Bedrock permissions to that role. |

---

## Lambda deployment archive

```hcl
data "archive_file" "lambda_zip" {
  type        = "zip"
  source_dir  = "../lambda/"
  output_path = "${path.module}/image_analyzer.zip"
}
```

| Line | Explanation |
|---|---|
| `data "archive_file"` | References Terraform's archive provider data source. It creates a local archive and exposes archive metadata. |
| `"lambda_zip"` | Is the local name used as `data.archive_file.lambda_zip`. |
| `type = "zip"` | Requests a ZIP archive. |
| `source_dir = "../lambda/"` | Packages the directory containing `image_analyzer.py`. It is relative to `CODE/terraform/`, so it resolves to `CODE/lambda/`. |
| `output_path = "${path.module}/image_analyzer.zip"` | Writes the archive beside the Terraform module files, in `CODE/terraform/image_analyzer.zip`. |
| `path.module` | Means the filesystem directory containing this Terraform module. |

This data source is calculated locally during Terraform planning/applying. The repository does not explicitly declare the `archive` provider, but Terraform resolves the provider required by `archive_file`.

---

## Lambda function

```hcl
resource "aws_lambda_function" "image_analyzer_lambda" {
  filename         = data.archive_file.lambda_zip.output_path
  function_name    = "${var.project_name}-function"
  role             = aws_iam_role.lambda_exec_role.arn
  handler          = "image_analyzer.lambda_handler"
  runtime          = "python3.9"
  timeout          = 30
  source_code_hash = data.archive_file.lambda_zip.output_base64sha256
}
```

| Line | Explanation |
|---|---|
| `resource "aws_lambda_function"` | Declares an AWS Lambda function resource. |
| `"image_analyzer_lambda"` | Is the local Terraform name used by API Gateway and outputs. |
| `filename = data.archive_file.lambda_zip.output_path` | Uses the locally generated ZIP as the Lambda deployment package. |
| `function_name = "${var.project_name}-function"` | Names the function using the project name. The default is `ai-image-analyzer-function`. |
| `role = aws_iam_role.lambda_exec_role.arn` | Gives Lambda the created IAM role that allows logging and AI service calls. |
| `handler = "image_analyzer.lambda_handler"` | Finds function `lambda_handler` inside `image_analyzer.py`. |
| `runtime = "python3.9"` | Runs the function on the AWS Python 3.9 managed runtime. |
| `timeout = 30` | Allows up to 30 seconds for Rekognition and Bedrock calls. |
| `source_code_hash = data.archive_file.lambda_zip.output_base64sha256` | Supplies a hash of the deployment archive so Terraform detects code changes. |

---

## API Gateway REST API

```hcl
resource "aws_api_gateway_rest_api" "api" {
  name        = "${var.project_name}-api"
  description = "API for Image Analyzer"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_rest_api"` | Declares an API Gateway REST API. |
| `"api"` | Is the local Terraform name, referenced elsewhere as `aws_api_gateway_rest_api.api`. |
| `name = "${var.project_name}-api"` | Sets the AWS API name. The default becomes `ai-image-analyzer-api`. |
| `description = "API for Image Analyzer"` | Adds a human-readable API description. |

```hcl
resource "aws_api_gateway_resource" "resource" {
  rest_api_id = aws_api_gateway_rest_api.api.id
  parent_id   = aws_api_gateway_rest_api.api.root_resource_id
  path_part   = "analyze"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_resource"` | Declares a URL path segment under the REST API. |
| `"resource"` | Is the local resource name. |
| `rest_api_id = ...api.id` | Places this path inside the REST API created above. |
| `parent_id = ...root_resource_id` | Makes `/analyze` a child of the API root path `/`. |
| `path_part = "analyze"` | Creates the `/analyze` path segment. |

---

## POST method

```hcl
resource "aws_api_gateway_method" "method" {
  rest_api_id   = aws_api_gateway_rest_api.api.id
  resource_id   = aws_api_gateway_resource.resource.id
  http_method   = "POST"
  authorization = "NONE"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_method"` | Declares an HTTP method for an API Gateway resource. |
| `rest_api_id = ...` | Associates the method with the project REST API. |
| `resource_id = ...` | Applies the method to `/analyze`. |
| `http_method = "POST"` | Configures POST as the accepted method. |
| `authorization = "NONE"` | Does not require Cognito, IAM authorization, or another authorizer. |

This means the endpoint is publicly reachable by anyone allowed to call it. It should not be considered authenticated.

```hcl
resource "aws_api_gateway_integration" "integration" {
  rest_api_id             = aws_api_gateway_rest_api.api.id
  resource_id             = aws_api_gateway_resource.resource.id
  http_method             = aws_api_gateway_method.method.http_method
  integration_http_method = "POST"
  type                    = "AWS_PROXY"
  uri                     = aws_lambda_function.image_analyzer_lambda.invoke_arn
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_integration"` | Declares API Gateway's connection to a backend. |
| `rest_api_id = ...` | Uses the project REST API. |
| `resource_id = ...` | Applies the integration to `/analyze`. |
| `http_method = aws_api_gateway_method.method.http_method` | Reuses the POST method from the method resource. |
| `integration_http_method = "POST"` | API Gateway calls the Lambda integration endpoint with POST. |
| `type = "AWS_PROXY"` | Sends the original HTTP request event to Lambda and lets Lambda return status, headers, and body. |
| `uri = aws_lambda_function.image_analyzer_lambda.invoke_arn` | Uses the Lambda function's generated invoke ARN. |

`AWS_PROXY` integration does not require separate API Gateway response mappings for the normal POST request.

---

## CORS OPTIONS method

```hcl
resource "aws_api_gateway_method" "options_method" {
  rest_api_id   = aws_api_gateway_rest_api.api.id
  resource_id   = aws_api_gateway_resource.resource.id
  http_method   = "OPTIONS"
  authorization = "NONE"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_method"` | Declares another HTTP method on `/analyze`. |
| `"options_method"` | Local name for the browser preflight method. |
| `rest_api_id = ...` | Applies it to the project REST API. |
| `resource_id = ...` | Applies it to `/analyze`. |
| `http_method = "OPTIONS"` | Enables browser CORS preflight requests. |
| `authorization = "NONE"` | Allows unauthenticated preflight calls. |

```hcl
resource "aws_api_gateway_integration" "options_integration" {
  rest_api_id = aws_api_gateway_rest_api.api.id
  resource_id = aws_api_gateway_resource.resource.id
  http_method = aws_api_gateway_method.options_method.http_method
  type        = "MOCK"

  request_templates = {
    "application/json" = "{\"statusCode\": 200}"
  }
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_integration"` | Declares the OPTIONS integration. |
| `"options_integration"` | Local name for this mock integration. |
| `rest_api_id = ...` | Uses the project REST API. |
| `resource_id = ...` | Uses `/analyze`. |
| `http_method = ...options_method.http_method` | Integrates with the OPTIONS method above. |
| `type = "MOCK"` | Returns a mocked response and does not invoke Lambda. |
| `request_templates = {...}` | Sends a fixed mock response template that represents HTTP status 200. |

---

## CORS method response

```hcl
resource "aws_api_gateway_method_response" "options_response" {
  rest_api_id = aws_api_gateway_rest_api.api.id
  resource_id = aws_api_gateway_resource.resource.id
  http_method = aws_api_gateway_method.options_method.http_method
  status_code = "200"

  response_parameters = {
    "method.response.header.Access-Control-Allow-Headers" = true,
    "method.response.header.Access-Control-Allow-Methods" = true,
    "method.response.header.Access-Control-Allow-Origin"  = true
  }
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_api_gateway_method_response"` | Declares the response shape exposed by the OPTIONS method. |
| `rest_api_id = ...` | Associates it with the REST API. |
| `resource_id = ...` | Associates it with `/analyze`. |
| `http_method = ...` | Applies it to OPTIONS. |
| `status_code = "200"` | Defines a successful OPTIONS response status. |
| `response_parameters = {...}` | Declares three CORS response headers that API Gateway will expose. |
| `true` for each header | Means that each named header is present and can be mapped by the integration response. |

---

## CORS integration response

```hcl
resource "aws_api_gateway_integration_response" "options_integration_response" {
  rest_api_id = aws_api_gateway_rest_api.api.id
  resource_id = aws_api_gateway_resource.resource.id
  http_method = aws_api_gateway_method.options_method.http_method
  status_code = aws_api_gateway_method_response.options_response.status_code

  response_parameters = {
    "method.response.header.Access-Control-Allow-Headers" = "'Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token'"
    "method.response.header.Access-Control-Allow-Methods" = "'OPTIONS,POST'"
    "method.response.header.Access-Control-Allow-Origin"  = "'*'"
  }

  depends_on = [aws_api_gateway_integration.options_integration]
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_api_gateway_integration_response"` | Maps the mock integration output to the HTTP response. |
| `"options_integration_response"` | Local name for the CORS integration response. |
| `rest_api_id = ...` | Uses the project API. |
| `resource_id = ...` | Uses `/analyze`. |
| `http_method = ...` | Applies it to OPTIONS. |
| `status_code = ...options_response.status_code` | Reuses the method response status code. |
| `Access-Control-Allow-Headers` | Lists headers browsers may send in CORS requests. |
| `Access-Control-Allow-Methods` | Allows OPTIONS and POST. |
| `Access-Control-Allow-Origin = '*'` | Allows browser code from any origin. |
| `depends_on = [...]` | Ensures the mock integration exists before this response mapping is created. |

---

## API Gateway Lambda permission

```hcl
resource "aws_lambda_permission" "api_gateway_permission" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.image_analyzer_lambda.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_api_gateway_rest_api.api.execution_arn}/*/*"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_lambda_permission"` | Adds a resource-based permission to the Lambda function. |
| `"api_gateway_permission"` | Local Terraform name. |
| `statement_id = "AllowAPIGatewayInvoke"` | Sets the Lambda permission statement identifier. |
| `action = "lambda:InvokeFunction"` | Allows API Gateway to invoke the function. |
| `function_name = ...function_name` | Grants permission to the named Lambda function. |
| `principal = "apigateway.amazonaws.com"` | Allows the API Gateway service principal to make the invocation. |
| `source_arn = "${...execution_arn}/*/*"` | Restricts the permission to the current API Gateway API and any stage/resource method. |

---

## API Gateway deployment

```hcl
resource "aws_api_gateway_deployment" "deployment" {
  rest_api_id = aws_api_gateway_rest_api.api.id

  depends_on = [
    aws_api_gateway_method.method,
    aws_api_gateway_integration.integration,
    aws_api_gateway_method.options_method,
    aws_api_gateway_integration.options_integration,
    aws_api_gateway_method_response.options_response,
    aws_api_gateway_integration_response.options_integration_response
  ]

  triggers = {
    redeployment = sha1(jsonencode([
      aws_api_gateway_method.method.id,
      aws_api_gateway_integration.integration.id,
      aws_api_gateway_method.options_method.id,
      aws_api_gateway_integration.options_integration.id
    ]))
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_api_gateway_deployment"` | Creates a deployable snapshot of the API configuration. |
| `"deployment"` | Local name for the deployment. |
| `rest_api_id = ...` | Deploys the project REST API. |
| `depends_on = [...]` | Explicitly waits for the POST and OPTIONS methods/responses/integrations. |
| `triggers = { ... }` | Stores a hash that changes when listed API components change. |
| `redeployment = sha1(...)` | Generates a hash trigger for API redeployment. |
| `jsonencode([...])` | Turns the component IDs into deterministic JSON before hashing. |
| POST and OPTIONS IDs | Include the method and integration IDs in the redeployment hash. |
| `lifecycle {` | Starts deployment replacement behavior. |
| `create_before_destroy = true` | Attempts to create a replacement deployment before deleting the old one. |

This trigger helps Terraform publish a new deployment when API configuration components change.

---

## API Gateway stage

```hcl
resource "aws_api_gateway_stage" "stage" {
  deployment_id = aws_api_gateway_deployment.deployment.id
  rest_api_id   = aws_api_gateway_rest_api.api.id
  stage_name    = "v1"
}
```

| Line | Explanation |
|---|---|
| `resource "aws_api_gateway_stage"` | Declares a named environment path for the deployed API. |
| `"stage"` | Local Terraform name. |
| `deployment_id = ...deployment.id` | Uses the API deployment created above. |
| `rest_api_id = ...` | Associates the stage with the project REST API. |
| `stage_name = "v1"` | Publishes the API under `/v1`. |

The browser endpoint is therefore the stage invoke URL plus `/analyze`.

---

## Random S3 suffix

```hcl
resource "random_id" "bucket_suffix" {
  byte_length = 8
}
```

| Line | Explanation |
|---|---|
| `resource "random_id"` | Declares a Terraform random value resource. |
| `"bucket_suffix"` | Local name for the generated random suffix. |
| `byte_length = 8` | Generates 8 random bytes, represented in hexadecimal as 16 characters. |

The random provider is used without an explicit provider block or `required_providers` entry. Terraform resolves it according to the resource provider reference.

---

## S3 frontend bucket

```hcl
resource "aws_s3_bucket" "frontend_bucket" {
  bucket        = "${var.project_name}-frontend-${random_id.bucket_suffix.hex}"
  force_destroy = true
}
```

| Line | Explanation |
|---|---|
| `resource "aws_s3_bucket"` | Declares an AWS S3 bucket. |
| `"frontend_bucket"` | Local Terraform name used by later bucket resources and outputs. |
| `bucket = "${var.project_name}-frontend-${random_id.bucket_suffix.hex}"` | Creates a globally unique bucket name using the project name and random suffix. |
| `random_id.bucket_suffix.hex` | Uses the random provider's hexadecimal output. |
| `force_destroy = true` | Allows Terraform destroy to remove all objects in the bucket. |

S3 bucket names must be globally unique. The random suffix reduces naming collisions.

---

## S3 website configuration

```hcl
resource "aws_s3_bucket_website_configuration" "frontend_website" {
  bucket = aws_s3_bucket.frontend_bucket.id

  index_document { suffix = "index.html" }
  error_document { key = "index.html" }
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_s3_bucket_website_configuration"` | Enables static website behavior for the bucket. |
| `"frontend_website"` | Local name used by outputs and Terraform references. |
| `bucket = aws_s3_bucket.frontend_bucket.id` | Applies the website configuration to the created bucket. |
| `index_document { ... }` | Defines the default page returned for the website root. |
| `suffix = "index.html"` | Makes `index.html` the index document. |
| `error_document { ... }` | Defines the page used for website errors. |
| `key = "index.html"` | Returns `index.html` for configured website errors. |

This resource configures hosting but does not upload the HTML file.

---

## S3 public-access block

```hcl
resource "aws_s3_bucket_public_access_block" "frontend_public_access" {
  bucket                  = aws_s3_bucket.frontend_bucket.id
  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}
```

| Line | Explanation |
|---|---|
| `resource "aws_s3_bucket_public_access_block"` | Configures bucket public-access protection settings. |
| `"frontend_public_access"` | Local name for this public-access configuration. |
| `bucket = ...id` | Applies settings to the frontend bucket. |
| `block_public_acls = false` | Allows public ACLs rather than blocking them. |
| `block_public_policy = false` | Allows a public bucket policy. |
| `ignore_public_acls = false` | Does not ignore existing public ACLs. |
| `restrict_public_buckets = false` | Does not restrict public bucket access. |

These settings are permissive and support public website hosting. Account-level S3 Block Public Access settings can still prevent public access.

---

## S3 bucket policy

```hcl
resource "aws_s3_bucket_policy" "frontend_policy" {
  bucket = aws_s3_bucket.frontend_bucket.id

  policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Effect    = "Allow",
      Principal = "*",
      Action    = "s3:GetObject",
      Resource  = "${aws_s3_bucket.frontend_bucket.arn}/*"
    }]
  })
}
```

| Line or section | Explanation |
|---|---|
| `resource "aws_s3_bucket_policy"` | Declares an AWS bucket policy. |
| `"frontend_policy"` | Local name for the policy. |
| `bucket = aws_s3_bucket.frontend_bucket.id` | Attaches this policy to the frontend bucket. |
| `policy = jsonencode({...})` | Converts the policy HCL object to JSON. |
| `Version = "2012-10-17"` | Uses the IAM policy language version. |
| `Statement = [{ ... }]` | Defines one bucket-policy statement. |
| `Effect = "Allow"` | Grants the action. |
| `Principal = "*"` | Applies the permission to every principal. |
| `Action = "s3:GetObject"` | Allows object reads. |
| `Resource = "${bucket.arn}/*"` | Applies the read permission to every object inside the bucket. |

This makes uploaded website objects public.

---

## S3 website output in `main.tf`

```hcl
output "frontend_website_url" {
  value = aws_s3_bucket_website_configuration.frontend_website.website_endpoint
}
```

| Line | Explanation |
|---|---|
| `output "frontend_website_url"` | Declares a Terraform output name. |
| `value = aws_s3_bucket_website_configuration.frontend_website.website_endpoint` | Reads the generated S3 website endpoint. |
| `}` | Ends the output block. |

The same information is also declared as `frontend_website_endpoint` in `outputs.tf`. Terraform would treat these as two separate output names.

## 3. `outputs.tf`

```hcl
output "api_gateway_url" {
  description = "The invoke URL of the deployed API"
  value       = aws_api_gateway_stage.stage.invoke_url
}
```

| Line | Explanation |
|---|---|
| `output "api_gateway_url"` | Creates the Terraform output name used in `terraform output api_gateway_url`. |
| `description = ...` | Documents the output's purpose. |
| `value = aws_api_gateway_stage.stage.invoke_url` | Returns the deployed stage invoke URL, which normally ends in `/v1`. |

```hcl
output "lambda_function_name" {
  description = "The name of the Lambda function"
  value       = aws_lambda_function.image_analyzer_lambda.function_name
}
```

| Line | Explanation |
|---|---|
| `output "lambda_function_name"` | Creates the function-name output. |
| `description = ...` | Documents it as the Lambda function name. |
| `value = ...function_name` | Returns the actual name generated by AWS/Terraform. |

```hcl
output "frontend_bucket_name" {
  description = "The name of the S3 bucket hosting the frontend"
  value       = aws_s3_bucket.frontend_bucket.bucket
}
```

| Line | Explanation |
|---|---|
| `output "frontend_bucket_name"` | Creates the bucket-name output. |
| `description = ...` | Documents the bucket purpose. |
| `value = aws_s3_bucket.frontend_bucket.bucket` | Returns the bucket name, including the random suffix. |

```hcl
output "frontend_website_endpoint" {
  description = "The website endpoint of the frontend S3 bucket"
  value       = aws_s3_bucket_website_configuration.frontend_website.website_endpoint
}
```

| Line | Explanation |
|---|---|
| `output "frontend_website_endpoint"` | Creates the website endpoint output name. |
| `description = ...` | Documents that this is the public S3 website endpoint. |
| `value = ...website_endpoint` | Returns the endpoint for opening the static frontend in a browser. |

## Resource dependency summary

```text
variables.tf
  |
  | aws_region, project_name
  v
AWS provider
  |
  v
IAM role + logging policy + AI policy
  |
  v
Lambda ZIP + Lambda function
  |
  v
Lambda invoke permission
  |
  v
API Gateway REST API -> /analyze POST -> AWS_PROXY -> Lambda
  |
  v
API deployment -> v1 stage
  |
  v
outputs and S3 frontend bucket
```

### Current implementation gaps visible in the code

- No `aws_s3_object` uploads `CODE/frontend/index.html`.
- No Terraform input injects the API URL into the frontend.
- `environment` is unused.
- The API is unauthenticated.
- Rekognition and Bedrock permissions use broad `"Resource": "*"`.
- The S3 bucket is public.
- Python 3.9 and Bedrock model availability must remain compatible with AWS.
