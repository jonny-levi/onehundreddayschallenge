# One Hundred Days Challenge - Terraform AWS Lab

## Overview

This repository is a Terraform learning project for building AWS infrastructure from reusable modules. The active root configuration provisions a VPC, ECR repository, and EKS cluster, while additional modules are kept for EC2, S3, CloudWatch, ECS, CodePipeline, and Docker image build/push experiments.

## What it demonstrates

- Modular Terraform project structure for AWS resources.
- VPC design with public and private subnets across multiple Availability Zones.
- ECR repository creation for container images.
- EKS cluster and managed node group provisioning.
- Optional patterns for EC2, S3, ECS/Fargate, CloudWatch, CodePipeline, and local Docker-to-ECR automation.
- S3 remote state with DynamoDB locking.

## Repository Structure

```text
.
├── main.tf              # Root module wiring for VPC, ECR, EKS, and optional modules
├── provider.tf          # AWS provider and S3 backend configuration
├── variables.tf         # Region, project naming, tags, and module toggles
├── outputs.tf           # VPC, subnet, ECR, and EKS outputs
└── modules/
    ├── vpc/             # VPC, subnets, routing, and networking outputs
    ├── ecr/             # ECR repository
    ├── eks/             # EKS cluster/node group resources
    ├── ec2/             # Optional EC2 instances
    ├── ecs/             # Optional ECS service/task resources
    ├── s3/              # Optional S3 bucket
    ├── cloudwatch/      # Optional CloudWatch dashboard resources
    ├── codepipeline/    # Optional CodePipeline resources
    └── null*/           # Optional Docker build/push automation examples
```

## Prerequisites

- Terraform installed locally.
- AWS credentials configured outside the repository, for example with environment variables, AWS SSO, or an AWS profile.
- Access to the S3 backend bucket and DynamoDB lock table configured in `provider.tf`, or a local/backend configuration override.
- AWS permissions for VPC, ECR, IAM, and EKS resources.

## Usage

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

To customize the deployment, override variables with a `.tfvars` file or CLI flags, for example:

```bash
terraform plan -var='region=us-east-1' -var='project-name=my-lab'
```

## Validation

Recommended checks before applying changes:

```bash
terraform fmt -recursive -check
terraform validate
terraform plan
```

After deployment, review outputs such as VPC IDs, subnet IDs, ECR URL, and the sensitive EKS kubeconfig output.

## Security notes

- Do not commit AWS credentials, kubeconfigs, tokens, or generated Terraform state.
- The backend bucket name is environment-specific; change it for your own account.
- Review any optional ECS environment variables before enabling the ECS module.
- Keep the sensitive EKS kubeconfig output private.
- Run `terraform destroy` when the lab is no longer needed to avoid AWS costs.

## Author

Jonny Levi
