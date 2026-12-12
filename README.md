# Terraform AWS VPC

Infrastructure-as-code for a production-style AWS VPC, deployable locally or through GitHub Actions.

## What it creates

- 1 VPC (DNS support and hostnames enabled)
- Internet Gateway
- Public subnets (one per AZ) routed to the Internet Gateway
- Private subnets (one per AZ) routed through a NAT Gateway
- Optional single or per-AZ NAT Gateway with Elastic IP(s)
- Locked-down default security group
- Subnet tags ready for EKS / load balancers

## Architecture

```
                    Internet
                        |
                 [Internet Gateway]
                        |
        +---------------+----------------+
        |               VPC              |
        |   10.0.0.0/16                  |
        |                                |
        |  Public subnets (AZ-a, AZ-b)   |
        |     [NAT Gateway]              |
        |            |                   |
        |  Private subnets (AZ-a, AZ-b)  |
        +--------------------------------+
```

## Project structure

```
.
├── main.tf                    # VPC, subnets, gateways, route tables
├── variables.tf               # Inputs
├── outputs.tf                 # VPC / subnet IDs etc.
├── versions.tf                # Terraform + provider versions, optional S3 backend
├── terraform.tfvars.example   # Sample variable values
└── .github/workflows/
    └── terraform.yml          # CI/CD pipeline
```

## Usage (local)

Prerequisites: Terraform >= 1.5 and AWS credentials configured (`aws configure`).

```bash
cp terraform.tfvars.example terraform.tfvars   # edit values
terraform init
terraform plan
terraform apply
```

Tear down when finished (NAT gateways are billed hourly):

```bash
terraform destroy
```

## Usage (GitHub Actions)

1. In AWS, create an IAM OIDC identity provider for `token.actions.githubusercontent.com`
   and an IAM role that GitHub can assume (trust policy restricted to your repo).
2. In your GitHub repo, go to **Settings > Secrets and variables > Actions** and add a secret
   named `AWS_ROLE_ARN` with the role ARN.
3. (Optional) Create a GitHub **Environment** named `aws` and add required reviewers
   so apply and destroy need approval.
4. Open the **Actions** tab, choose **Terraform VPC**, click **Run workflow**, and pick
   `plan`, `apply` or `destroy`.

Every push and pull request automatically runs `terraform fmt`, `init` and `validate`.

## Inputs

| Name | Description | Default |
|------|-------------|---------|
| `aws_region` | AWS region | `ap-south-1` |
| `project_name` | Name prefix for resources | `demo` |
| `environment` | Environment name | `dev` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `az_count` | Number of AZs to use | `2` |
| `enable_nat_gateway` | Create NAT gateway(s) | `true` |
| `single_nat_gateway` | One shared NAT instead of one per AZ | `true` |
| `tags` | Extra tags for all resources | `{}` |

## Outputs

`vpc_id`, `vpc_cidr`, `public_subnet_ids`, `private_subnet_ids`, `internet_gateway_id`,
`nat_gateway_ids`, `availability_zones`

## Cost note

NAT Gateways are not free-tier. Set `enable_nat_gateway = false` for a cheap demo, or run
`terraform destroy` as soon as you are done.
