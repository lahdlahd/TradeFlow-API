# TradeFlow Infrastructure (Terraform)

Provisions the AWS infrastructure for the TradeFlow API using ECS Fargate + RDS PostgreSQL behind an Application Load Balancer.

## Architecture

```
Internet
   │
   ▼
[ALB] ── public subnets (us-east-1a, us-east-1b)
   │
   ▼
[ECS Fargate Tasks] ── private subnets
   │
   ▼
[RDS PostgreSQL] ── private subnets (multi-AZ in production)
```

Credentials are never hardcoded — they are stored in **AWS Secrets Manager** and injected into the container at runtime via ECS `secrets` references.

## Prerequisites

- Terraform >= 1.5
- AWS CLI configured (`aws configure`)
- A Docker image pushed to ECR

## Usage

```bash
# 1. Clone and enter the directory
cd infra/

# 2. Create your vars file (never commit this)
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with real values

# 3. Initialise providers
terraform init

# 4. Preview the plan
terraform plan

# 5. Apply
terraform apply
```

## Environments

Pass `-var="environment=production"` to apply production-grade settings:
- Multi-AZ RDS
- Deletion protection enabled on ALB and RDS
- 7-day backup retention

## HTTPS

Uncomment the `aws_lb_listener.https` block in `main.tf` and provide your ACM certificate ARN via `var.acm_certificate_arn` once DNS is configured.

## Files

| File | Purpose |
|------|---------|
| `main.tf` | All resource definitions |
| `variables.tf` | Input variable declarations |
| `outputs.tf` | Exported values (ALB DNS, RDS endpoint, etc.) |
| `terraform.tfvars.example` | Template for local config |
| `.gitignore` | Prevents secrets from being committed |
