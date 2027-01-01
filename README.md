# Payment Service On AWS Serverless Architecture

AWS-based payment service: Stripe payment links, scheduled payments and webhooks on Go Lambdas, orchestrated with Step Functions and stored in DynamoDB. All infrastructure is Terraform.

## Overview

This service provides payment processing functionality using AWS serverless architecture.

## Architecture

```mermaid
flowchart LR
    client["Client<br/>(API key)"] -->|POST /payments| apigw["API Gateway<br/>REST API"]
    stripe["Stripe"] -->|POST /webhook/stripe| apigw
    apigw --> create["create_payment<br/>Lambda (Go)"]
    apigw --> hook["stripe_webhook<br/>Lambda (Go)"]
    create -->|"transactional write<br/>(idempotent)"| ddb[("DynamoDB<br/>payments")]
    create -->|"immediate: create link"| stripe
    create -->|"scheduledAt set"| sfn["Step Functions<br/>wait until scheduledAt"]
    sfn --> step["step_handler<br/>Lambda (Go)"]
    step -->|create link| stripe
    step --> ddb
    hook -->|"verify signature,<br/>update status"| ddb
    ssm[("SSM Parameter Store<br/>per-company Stripe keys")] -.-> create
    ssm -.-> step
    ssm -.-> hook
```

- **API Gateway**: REST API; `POST /payments` requires an API key (usage plan), `POST /webhook/stripe` is verified by Stripe signature instead
- **Lambda Functions (Go)**: `create_payment`, `step_handler` (scheduled payments) and `stripe_webhook`
- **Step Functions**: waits until a payment's `scheduledAt`, then invokes `step_handler` to create the payment link, with retries and an error path
- **DynamoDB**: payment records, written with conditional transactions so retries never create duplicates
- **SSM Parameter Store**: per-company Stripe keys and webhook secrets
- **S3**: Lambda build artifacts
- **Terraform**: Infrastructure as Code for AWS resources
- **Terraform Cloud**: Remote execution and state management with AWS OIDC
- **GitHub Actions**: CI/CD trigger for Terraform Cloud runs

## Features

- Create payment links
- Process payments
- Webhook handling for payment events
- Secure payment data storage
- API key authentication
- Automated deployments via GitHub Actions

## Prerequisites

- AWS Account with appropriate permissions
- Terraform Cloud account and workspace configured with:
  - AWS OIDC provider for authentication
  - Remote execution mode enabled
  - AWS credentials configured in workspace
- GitHub repository
- Terraform >= 1.5.0 (for local development)
- Go 1.21+

## GitHub Secrets Required

Configure these secrets in your GitHub repository (Settings → Secrets and variables → Actions):

- `TF_API_TOKEN` - Terraform Cloud API token
- `TFC_WORKSPACE_ID` - Terraform Cloud workspace ID

## Setup

### 1. Configure Terraform Cloud

1. Create a Terraform Cloud workspace
2. Set execution mode to **Remote**
3. Configure AWS OIDC authentication in workspace
4. Set workspace variables:
   - `environment` = `dev`
   - `region` = `ap-southeast-1`

### 2. Configure GitHub Secrets

Add the following secrets to your GitHub repository:
- `TF_API_TOKEN` - Your Terraform Cloud API token
- `TFC_WORKSPACE_ID` - Your workspace ID (found in workspace settings)

### 3. Deploy Infrastructure

Push to the `dev` branch to trigger automatic deployment via Terraform Cloud:

```bash
git push origin dev
```

### 4. Local Development (Optional)

```bash
# Install pre-commit hooks
pip install pre-commit
pre-commit install

# Install Go (if not already installed)
wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

# Install Terraform tools
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash

# Initialize Terraform
terraform init

# Plan changes (executed remotely in Terraform Cloud)
terraform plan
```

## Project Structure

```
.
├── api_gateway/          # API Gateway configuration
├── dynamodb/             # DynamoDB table definitions
├── lambda/               # Lambda functions (Go) and shared packages
├── s3/                   # Lambda artifacts bucket
├── scripts/              # Build and upload Lambda binaries
├── ssm/                  # SSM parameters and read policy
├── step_functions/       # Scheduled payment state machine
├── .pre-commit-config.yaml  # Pre-commit hooks configuration
├── .tflint.hcl          # TFLint configuration
├── main.tf              # Main Terraform configuration
├── variables.tf         # Terraform variables
├── outputs.tf           # Terraform outputs
└── README.md            # This file
```

## Development

### Pre-commit Hooks

This project uses Git pre-commit hooks to ensure code quality and consistent commit messages.

#### Automated Checks

**Go:**
- gofmt (code formatting)
- go vet (static analysis)
- go-mod-tidy (dependency management)
- golangci-lint (comprehensive linting)

**Terraform:**
- terraform fmt (formatting)
- terraform validate (validation)
- terraform-docs (documentation)
- tflint (linting with AWS rules)

**General:**
- Trailing whitespace removal
- End-of-file fixer
- YAML validation
- Large file detection
- Merge conflict detection
- Private key detection

#### Commit Message Format

Follows Conventional Commits specification:

```
<type>(<scope>): <subject>

Examples:
feat(api): add payment endpoint
fix(lambda): resolve timeout issue
docs: update README
```

**Valid types**: feat, fix, docs, style, refactor, test, chore, perf, ci, build, revert

#### Setup Pre-commit Hooks

```bash
# Install pre-commit
pip install pre-commit
pre-commit install

# Install Go (if not already installed)
wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

# Install golangci-lint
curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b $(go env GOPATH)/bin v1.55.2

# Install Terraform tools
# TFLint
curl -s https://raw.githubusercontent.com/terraform-linters/tflint/master/install_linux.sh | bash

# Terraform-docs
curl -Lo ./terraform-docs.tar.gz https://github.com/terraform-docs/terraform-docs/releases/download/v0.17.0/terraform-docs-v0.17.0-$(uname)-amd64.tar.gz
tar -xzf terraform-docs.tar.gz
chmod +x terraform-docs
sudo mv terraform-docs /usr/local/bin/
rm terraform-docs.tar.gz

# Verify
pre-commit --version
go version
golangci-lint --version
terraform-docs --version
tflint --version
```

#### Usage

```bash
# Automatic on commit
git commit -m "feat(api): add new endpoint"

# Manual run
pre-commit run --all-files

# Skip hooks (not recommended)
git commit --no-verify -m "your message"
```

#### Configuration Files

- `.pre-commit-config.yaml` - Pre-commit hooks configuration
- `.tflint.hcl` - Terraform linting rules
- `.git/hooks/commit-msg` - Commit message validator

## API Endpoints

- `POST /payments` - Create one or more payments (API key required); with `scheduledAt`, the payment link is created at that time
- `POST /webhook/stripe` - Stripe webhook events (Stripe signature verified)

## Environment Variables

- `ENVIRONMENT` - Deployment environment (dev/staging/prod)
- `PAYMENTS_TABLE_NAME` - DynamoDB table name for payments
- `LOG_LEVEL` - Logging level (INFO/DEBUG/ERROR)

## License

[Add your license here]
