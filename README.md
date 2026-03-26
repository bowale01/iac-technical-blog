# Infrastructure as Code: A Practical Guide to Terraform on AWS

**Author:** Adeleke Adebowale  
**Published:** March 2026  
**Tags:** IaC, Terraform, AWS, DevOps, Cloud Infrastructure

---

## Introduction

If you've ever manually clicked through the AWS console to spin up a VPC, configure subnets, attach an internet gateway, and then had to do it all over again for a staging environment — you already understand the problem Infrastructure as Code solves.

Manual infrastructure is slow, error-prone, and impossible to reproduce consistently. One engineer clicks a slightly different option, a security group rule gets missed, and suddenly your staging environment behaves nothing like production. IaC fixes this by treating your infrastructure the same way you treat application code: version-controlled, peer-reviewed, and repeatable.

This guide walks through what IaC is, why Terraform has become the industry standard, and how to use it in practice — with real examples from a production-grade AWS Active Directory deployment.

---

## What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of defining and managing your infrastructure through machine-readable configuration files rather than manual processes or interactive tools.

Instead of logging into a console and clicking "Create VPC", you write a file that describes the VPC you want, and a tool reads that file and makes it happen. The file lives in Git. It gets reviewed. It gets tested. It gets deployed the same way every time.

There are two main approaches:

**Declarative** — You describe *what* you want, and the tool figures out *how* to get there. Terraform, CloudFormation, and Kubernetes manifests are declarative. You say "I want a VPC with CIDR 10.0.0.0/16" and Terraform works out the API calls needed.

**Imperative** — You describe *how* to do it, step by step. Ansible playbooks and shell scripts are imperative. You say "run this command, then run this command, then check this condition."

For cloud infrastructure provisioning, declarative wins. You don't want to manage the order of operations — you want to describe the end state and let the tool handle the rest.

---

## Why Terraform?

There are several IaC tools available. Here's how they compare:

| Tool             | Approach    | Cloud Support     | Best For                          |
|------------------|-------------|-------------------|-----------------------------------|
| Terraform        | Declarative | Multi-cloud       | Any cloud, consistent workflow    |
| CloudFormation   | Declarative | AWS only          | Deep AWS integration, no tooling  |
| Pulumi           | Imperative  | Multi-cloud       | Developers who prefer real code   |
| Ansible          | Imperative  | Any               | Config management, not provisioning |
| CDK              | Imperative  | AWS only          | AWS-native, TypeScript/Python     |

Terraform wins for most teams because:

- It works across AWS, Azure, GCP, and hundreds of other providers with the same syntax and workflow
- The HCL (HashiCorp Configuration Language) is readable and easy to learn
- The ecosystem is massive — modules, providers, and community support are all mature
- The `plan` command shows you exactly what will change before anything touches your infrastructure
- State management gives you a source of truth for what's actually deployed

---

## Core Terraform Concepts

Before writing any code, you need to understand five concepts that everything else builds on.

### Providers

A provider is a plugin that lets Terraform talk to a specific platform. The AWS provider translates your HCL into AWS API calls. You declare which providers you need and pin their versions:

```hcl
terraform {
  required_version = ">= 1.3.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # Allow any 5.x but not 6.x (breaking changes)
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

Always pin provider versions. `~> 5.0` means "5.x only" — it won't auto-upgrade to 6.x which might have breaking changes. This is the difference between a stable pipeline and a 2am incident.

### Resources

Resources are the actual infrastructure objects you're creating. Every resource has a type and a name:

```hcl
resource "aws_vpc" "ad_vpc" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = { Name = "ad-managed-vpc" }
}
```

The format is `resource "<provider>_<type>" "<local_name>"`. The local name is how you reference this resource elsewhere in your code — `aws_vpc.ad_vpc.id` gives you the VPC ID once it's created.

### Variables

Variables make your code reusable. Instead of hardcoding values, you define inputs:

```hcl
variable "aws_region" {
  description = "AWS region where all resources will be deployed"
  default     = "us-east-1"
}

variable "ad_admin_password" {
  description = "Password for the directory's built-in Administrator account"
  sensitive   = true  # Terraform masks this in all output and logs
}

variable "ad_edition" {
  description = "AWS Managed AD edition: Standard or Enterprise"
  default     = "Standard"

  validation {
    condition     = contains(["Standard", "Enterprise"], var.ad_edition)
    error_message = "Edition must be either 'Standard' or 'Enterprise'."
  }
}
```

Mark sensitive variables with `sensitive = true` — Terraform will never print them in plan output or logs. Use `validation` blocks to catch bad inputs early, before any API calls are made.

### Outputs

Outputs expose values from your Terraform run — useful for passing data between modules or just knowing what got created:

```hcl
output "vpc_id" {
  description = "The ID of the VPC"
  value       = aws_vpc.ad_vpc.id
}

output "management_instance_public_ip" {
  description = "Public IP of the management instance"
  value       = aws_instance.management.public_ip
}
```

### State

Terraform keeps a state file (`terraform.tfstate`) that maps your configuration to real-world resources. This is how Terraform knows what already exists and what needs to change. Never commit state to Git — it contains sensitive data and causes conflicts. More on remote state below.

---

## Project Structure

A well-organised Terraform project is easy to navigate and maintain. Here's the structure used in a real AWS Active Directory deployment:

```
ad-managed-terraform/
├── main.tf              # Provider config, terraform block, data sources
├── variables.tf         # All input variable definitions
├── vpc.tf               # VPC, subnets, routing, gateways
├── security_groups.tf   # Security group rules
├── ec2.tf               # EC2 instances, IAM roles
├── directory.tf         # The actual AD directory resource
├── outputs.tf           # Values to expose after apply
└── terraform.tfvars     # Actual values (gitignored)
```

Split resources into logical files by concern. Don't put everything in `main.tf` — it becomes unmanageable fast. The file names are just convention; Terraform reads all `.tf` files in a directory together.

---

## Building a Real Network: VPC and Subnets

Let's walk through a production network setup. This is the actual VPC configuration from an AWS Managed Active Directory deployment.

The network topology looks like this:

```
VPC (10.1.0.0/16)
├── Public Subnet (10.1.10.0/24)   → Management instance (RDP access)
├── Private Subnet AZ1 (10.1.1.0/24) → Managed DC endpoint (AWS-controlled)
├── Private Subnet AZ2 (10.1.2.0/24) → Managed DC endpoint (AWS-controlled)
├── Internet Gateway                → Public subnet internet access
└── NAT Gateway                    → Private subnet outbound-only internet
```

Domain Controllers should never be internet-facing. They hold all user credentials and are the highest-value attack target in any Windows environment. Private subnets with no inbound internet route is non-negotiable.

```hcl
resource "aws_vpc" "ad_vpc" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true   # Required for AWS service endpoint resolution
  enable_dns_hostnames = true   # Required for domain-join operations

  tags = { Name = "ad-managed-vpc" }
}

# Public subnet - management instance only
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.ad_vpc.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = true

  tags = { Name = "ad-managed-public-subnet" }
}

# Private subnet AZ1 - first DC endpoint
resource "aws_subnet" "private_az1" {
  vpc_id            = aws_vpc.ad_vpc.id
  cidr_block        = var.private_subnet_az1_cidr
  availability_zone = data.aws_availability_zones.available.names[0]

  tags = { Name = "ad-managed-private-subnet-az1" }
}

# Private subnet AZ2 - second DC endpoint (different AZ = high availability)
resource "aws_subnet" "private_az2" {
  vpc_id            = aws_vpc.ad_vpc.id
  cidr_block        = var.private_subnet_az2_cidr
  availability_zone = data.aws_availability_zones.available.names[1]

  tags = { Name = "ad-managed-private-subnet-az2" }
}
```

Notice `data.aws_availability_zones.available.names[0]` — this is a data source that dynamically fetches available AZs in the current region. Never hardcode AZ names like `us-east-1a`. If you deploy to a different region, hardcoded AZ names break. Data sources keep your code portable.

### Routing

Every subnet needs a route table. Public subnets route to the Internet Gateway. Private subnets route through the NAT Gateway — outbound internet works, but nothing can initiate a connection inbound.

```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.ad_vpc.id
  tags   = { Name = "ad-managed-igw" }
}

resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id  # NAT GW must live in a public subnet
  tags          = { Name = "ad-managed-nat-gw" }
}

# Public route table: internet traffic via IGW
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.ad_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = { Name = "ad-managed-public-rt" }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Private route table: internet traffic via NAT (outbound only)
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.ad_vpc.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat.id
  }

  tags = { Name = "ad-managed-private-rt" }
}

resource "aws_route_table_association" "private_az1" {
  subnet_id      = aws_subnet.private_az1.id
  route_table_id = aws_route_table.private.id
}

resource "aws_route_table_association" "private_az2" {
  subnet_id      = aws_subnet.private_az2.id
  route_table_id = aws_route_table.private.id
}
```

---

## Security Groups

Security groups are stateful firewalls attached to resources. The principle here is least privilege — open only what's needed, nothing more.

```hcl
resource "aws_security_group" "management" {
  name        = "ad-managed-management-sg"
  description = "RDP access to management instance from a restricted CIDR"
  vpc_id      = aws_vpc.ad_vpc.id

  # RDP - restricted to your IP only
  ingress {
    description = "RDP - Admin access from restricted CIDR"
    from_port   = 3389
    to_port     = 3389
    protocol    = "tcp"
    cidr_blocks = [var.management_allowed_cidr]
  }

  # Allow all outbound - instance needs to reach AWS services and DCs
  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = { Name = "ad-managed-management-sg" }
}
```

One thing worth calling out: `management_allowed_cidr` defaults to `0.0.0.0/0` in the variables file as a placeholder, but the description explicitly says to change it to your IP before deploying. This is a pattern worth following — make the insecure default obvious so it gets changed, rather than silently leaving a hole.

---

## EC2 Instances with IAM and User Data

Here's a real EC2 instance definition — a Windows management server for administering Active Directory:

```hcl
# IAM Role for SSM - manage the instance without opening extra ports
resource "aws_iam_role" "management_ssm" {
  name = "ad-managed-mgmt-ssm-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "management_ssm" {
  role       = aws_iam_role.management_ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "management_ssm" {
  name = "ad-managed-mgmt-ssm-profile"
  role = aws_iam_role.management_ssm.name
}

resource "aws_instance" "management" {
  ami           = var.windows_ami
  instance_type = "t3.small"

  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.management.id]
  key_name                    = var.key_pair_name
  iam_instance_profile        = aws_iam_instance_profile.management_ssm.name
  associate_public_ip_address = true

  # User data: install RSAT tools on first boot
  user_data = <<-EOF
    <powershell>
    Install-WindowsFeature -Name RSAT-AD-Tools, RSAT-DNS-Server -IncludeManagementTools
    </powershell>
  EOF

  root_block_device {
    volume_size           = 50
    volume_type           = "gp3"
    encrypted             = true
    delete_on_termination = true
  }

  tags = { Name = "ad-managed-management" }
}
```

A few things to note here:

- The SSM role lets you connect to the instance via AWS Systems Manager without needing to open port 22 or 443 in the security group. Fewer open ports = smaller attack surface.
- `user_data` runs PowerShell on first boot to install the RSAT admin tools. This is idempotent — the tools are either installed or they're not.
- `encrypted = true` on the root volume. Always. There's no reason not to.

---

## Managed vs Self-Managed: A Real-World Comparison

One of the most instructive ways to understand IaC is to compare two approaches to the same problem. This project includes both a self-managed and AWS-managed Active Directory deployment.

**Self-managed AD** means you provision EC2 instances, run PowerShell scripts via user data to install the AD role, promote them to Domain Controllers, and manage everything yourself. You control the OS, the patching, the replication, the DNS — all of it.

**AWS Managed AD** means you declare an `aws_directory_service_directory` resource and AWS provisions the Domain Controllers in their own managed infrastructure, placing ENIs (Elastic Network Interfaces) into your private subnets as endpoints.

The Terraform difference is significant:

Self-managed requires you to know and open every AD port in your security groups:
- TCP/UDP 53 (DNS)
- TCP/UDP 88 (Kerberos)
- TCP 135 (RPC)
- TCP/UDP 389 (LDAP)
- TCP 445 (SMB)
- TCP 636 (LDAPS)
- TCP 3268-3269 (Global Catalog)
- TCP 49152-65535 (RPC dynamic ports)

With Managed AD, AWS handles all of that on their side. Your security group only needs RDP for the management instance. The operational complexity drops dramatically.

The self-managed approach also requires custom DHCP options to point VPC DNS at your DCs:

```hcl
resource "aws_vpc_dhcp_options" "ad_dns" {
  domain_name         = var.ad_domain_name
  domain_name_servers = [
    aws_instance.dc_primary.private_ip,
    aws_instance.dc_backup.private_ip
  ]

  tags = { Name = "ad-self-managed-dhcp-options" }
}

resource "aws_vpc_dhcp_options_association" "ad_dns" {
  vpc_id          = aws_vpc.ad_vpc.id
  dhcp_options_id = aws_vpc_dhcp_options.ad_dns.id
}
```

This is a great example of Terraform's dependency resolution. `aws_instance.dc_primary.private_ip` references the private IP of the DC instance — Terraform automatically knows to create the EC2 instance before the DHCP options, because the DHCP options depend on the instance's IP. You don't manage the order; Terraform builds a dependency graph and handles it.

---

## The Terraform Workflow

Once your code is written, the workflow is always the same four commands:

```bash
# 1. Initialise - download providers and modules
terraform init

# 2. Plan - show what will change, nothing is created yet
terraform plan

# 3. Apply - create/update/delete resources to match config
terraform apply

# 4. Destroy - tear everything down (use with care)
terraform destroy
```

`terraform plan` is your best friend. It shows you exactly what will be created, modified, or destroyed before anything happens. Get into the habit of always reviewing the plan output before applying — especially for changes that show resources being destroyed and recreated.

---

## Remote State

By default, Terraform writes state to a local `terraform.tfstate` file. This works for solo projects but breaks down immediately in a team:

- Two engineers run `apply` at the same time and corrupt the state
- The state file contains secrets and gets committed to Git
- There's no locking, so concurrent runs cause conflicts

The solution is remote state with locking. On AWS, the standard pattern is S3 for storage and DynamoDB for locking:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "ad-managed/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

With this config:
- State is stored in S3, encrypted at rest
- DynamoDB provides a lock so only one `apply` can run at a time
- The state file never touches a developer's machine

Set this up before you have a team. Migrating state later is painful.

---

## IaC Best Practices

These are the habits that separate maintainable infrastructure from a mess:

**Version everything.** Every `.tf` file goes in Git. Infrastructure changes go through pull requests, get reviewed, and have a history. If something breaks, you can see exactly what changed and when.

**Pin your versions.** Both the Terraform CLI version and provider versions should be pinned. Use `required_version` and `~>` constraints. Unpinned versions mean a `terraform init` six months from now might pull a breaking change.

**Never commit secrets.** Use `sensitive = true` for passwords and keys. Store actual secret values in AWS Secrets Manager or Parameter Store and reference them with data sources. Your `terraform.tfvars` file with real passwords should always be in `.gitignore`.

**Tag everything.** Every resource should have at minimum a `Name` tag and an `Environment` tag. Cost allocation, security audits, and incident response all depend on being able to identify what a resource is and who owns it.

**Use `terraform fmt` and `tflint`.** Format your code consistently and lint for common mistakes before committing. Add these to your CI pipeline.

**Scan for security issues.** Tools like `checkov` and `tfsec` analyse your Terraform code for security misconfigurations before you deploy. Catching an open security group or unencrypted volume in a PR is much better than finding it in a security audit.

```bash
# Format all .tf files
terraform fmt -recursive

# Lint
tflint

# Security scan
checkov -d .
tfsec .
```

---

## CI/CD for Infrastructure

Infrastructure changes should go through the same review process as application code. A typical GitHub Actions pipeline looks like this:

```yaml
name: Terraform

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.6.0

      - name: Terraform Init
        run: terraform init

      - name: Terraform Format Check
        run: terraform fmt -check

      - name: Terraform Plan
        run: terraform plan -out=tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

  apply:
    runs-on: ubuntu-latest
    needs: plan
    if: github.ref == 'refs/heads/main'
    environment: production  # Requires manual approval
    steps:
      - name: Terraform Apply
        run: terraform apply tfplan
```

The key pattern: `plan` runs on every PR so reviewers can see what will change. `apply` only runs on merge to main, and the `environment: production` gate requires a human to approve before anything touches real infrastructure.

For teams that want more control, [Atlantis](https://www.runatlantis.io/) is worth looking at — it runs Terraform operations directly from PR comments and posts the plan output back to the PR for review.

---

## Common Pitfalls

**State file conflicts.** If two people run `apply` without remote state locking, you'll end up with a corrupted state file. Set up remote state with DynamoDB locking from day one.

**Hardcoded secrets.** Putting passwords or API keys directly in `.tf` files is a security incident waiting to happen. Use `sensitive` variables, Secrets Manager, or environment variables.

**Not using `.gitignore`.** At minimum, your `.gitignore` should include:

```
*.tfstate
*.tfstate.backup
*.tfvars
.terraform/
```

**Destroying and recreating resources unexpectedly.** Some changes to a resource (like changing an AMI ID or renaming a resource) cause Terraform to destroy and recreate it. Always read the plan output carefully. Look for lines with `# will be destroyed` or `# must be replaced`.

**Over-engineering modules too early.** Modules are great for reusability, but don't abstract everything into modules before you understand the patterns. Write flat code first, then extract modules when you see genuine repetition.

---

## Terragrunt: Terraform at Scale

Terraform is powerful, but as your infrastructure grows across multiple environments and AWS accounts, you start hitting repetition problems. Every environment (dev, staging, prod) needs the same backend config, the same provider block, the same module calls — just with different variable values. That's where Terragrunt comes in.

Terragrunt is a thin wrapper around Terraform that adds DRY (Don't Repeat Yourself) patterns, making it practical to manage large multi-environment, multi-account infrastructure.

### The Problem Terragrunt Solves

Without Terragrunt, a typical multi-environment setup looks like this:

```
environments/
├── dev/
│   ├── main.tf        # Duplicate
│   ├── backend.tf     # Duplicate (different bucket key)
│   ├── variables.tf   # Duplicate
│   └── terraform.tfvars
├── staging/
│   ├── main.tf        # Duplicate
│   ├── backend.tf     # Duplicate
│   ├── variables.tf   # Duplicate
│   └── terraform.tfvars
└── prod/
    ├── main.tf        # Duplicate
    ├── backend.tf     # Duplicate
    ├── variables.tf   # Duplicate
    └── terraform.tfvars
```

You're copying the same files everywhere and manually keeping them in sync. One missed update and dev drifts from prod.

### Terragrunt Project Structure

With Terragrunt, you define your module once and configure each environment separately:

```
infrastructure/
├── terragrunt.hcl          # Root config — shared backend, provider settings
├── modules/
│   └── vpc/                # Reusable Terraform module
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   └── vpc/
    │       └── terragrunt.hcl   # Just the env-specific values
    ├── staging/
    │   └── vpc/
    │       └── terragrunt.hcl
    └── prod/
        └── vpc/
            └── terragrunt.hcl
```

### Root terragrunt.hcl

The root config defines the remote state backend once — all environments inherit it:

```hcl
# infrastructure/terragrunt.hcl

remote_state {
  backend = "s3"
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
  config = {
    bucket         = "my-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}

# Generate provider config for every environment automatically
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents  = <<EOF
provider "aws" {
  region = var.aws_region
}
EOF
}
```

`path_relative_to_include()` is the key — it automatically sets the S3 key to the environment path, so dev state goes to `environments/dev/vpc/terraform.tfstate` and prod goes to `environments/prod/vpc/terraform.tfstate`. No manual configuration per environment.

### Environment terragrunt.hcl

Each environment just points to the module and sets its own values:

```hcl
# environments/prod/vpc/terragrunt.hcl

include "root" {
  path = find_in_parent_folders()  # Picks up the root terragrunt.hcl
}

terraform {
  source = "../../../modules/vpc"
}

inputs = {
  aws_region       = "us-east-1"
  vpc_cidr         = "10.0.0.0/16"
  environment      = "prod"
  cluster_name     = "prod-eks"
}
```

That's it. No backend config, no provider block — all inherited from the root. The module code is defined once and reused across every environment.

### Running Terragrunt

The commands mirror Terraform exactly:

```bash
# Plan a single environment
terragrunt plan

# Apply a single environment
terragrunt apply

# Run across ALL environments at once (from the root)
terragrunt run-all plan
terragrunt run-all apply

# Destroy all environments (use with extreme care)
terragrunt run-all destroy
```

`run-all` is what makes Terragrunt genuinely powerful for large setups — it detects dependencies between modules and applies them in the correct order automatically.

### Terragrunt vs Terraform Workspaces

Terraform has a built-in feature called workspaces for managing multiple environments. Here's why most teams prefer Terragrunt instead:

| Feature | Terraform Workspaces | Terragrunt |
|---|---|---|
| State isolation | Shared backend, different keys | Fully separate backends |
| Code reuse | Same code, different vars | Modules + DRY config |
| Multi-account | Awkward | First-class support |
| Dependency management | Manual | Automatic with `run-all` |
| Blast radius | High (one mistake affects all) | Low (isolated per env) |

Workspaces work fine for simple projects. Once you're managing multiple AWS accounts or more than two environments, Terragrunt is the better choice.

### When to Reach for Terragrunt

You probably don't need Terragrunt if you have one environment and one AWS account. Reach for it when:

- You're managing dev, staging, and prod with the same infrastructure code
- You're working across multiple AWS accounts (common in enterprise setups)
- You find yourself copying and pasting backend configs between directories
- You want `run-all` to deploy your entire infrastructure stack in one command

---

## Conclusion

Infrastructure as Code is not just a DevOps trend — it's the baseline expectation for any team running cloud infrastructure at scale. The ability to version, review, test, and reproduce your infrastructure is what separates reliable systems from fragile ones.

Terraform gives you a consistent, readable, multi-cloud way to do this. The concepts covered here — providers, resources, variables, state, and the plan/apply workflow — are the foundation everything else builds on.

The best way to get comfortable with Terraform is to use it on something real. Take an existing piece of infrastructure you manage manually and write the Terraform for it. Run `terraform plan` against your existing environment and see what it would change. That feedback loop is where the learning happens.

---

## Resources

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terragrunt Documentation](https://terragrunt.gruntwork.io/docs/)
- [AWS Provider Registry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [tfsec — Terraform Security Scanner](https://github.com/aquasecurity/tfsec)
- [checkov — Policy-as-Code](https://www.checkov.io/)
- [Atlantis — Terraform Pull Request Automation](https://www.runatlantis.io/)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
