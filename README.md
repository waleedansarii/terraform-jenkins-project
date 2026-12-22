# Terraform-Jenkins-Ansible AWS Automation Pipeline

> End-to-end Infrastructure as Code pipeline that provisions AWS infrastructure with **Terraform**, gated by a **manual approval** in **Jenkins**, and configures the server automatically with **Ansible** — zero manual clicks in the AWS console.

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.10-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-ap--south--2-FF9900?logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-Pipeline-D24939?logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Playbook-EE0000?logo=ansible&logoColor=white)

---

## Overview

This project demonstrates a complete **provision → approve → configure** workflow:

1. **Terraform** provisions a multi-AZ VPC, an Ubuntu 22.04 EC2 instance, security groups, an SSH key pair, and an S3 bucket on AWS.
2. **Jenkins** orchestrates the entire lifecycle — init, format check, validate, plan, **manual approval gate**, and apply — with all secrets injected from the Jenkins credential store.
3. **Ansible** takes over immediately after provisioning: Jenkins extracts the new EC2 public IP from Terraform outputs, builds a dynamic inventory on the fly, and runs a playbook that installs and enables **Docker** and **Nginx**.

### Key Highlights

- **No hardcoded secrets** — AWS keys and SSH keys are injected at runtime from Jenkins credentials
- **Remote state with native S3 locking** (`use_lockfile = true`) — no DynamoDB table required
- **Manual approval gate** — a human reviews the `terraform plan` before any infrastructure changes
- **Terraform → Ansible handoff** — dynamic inventory generated from `terraform output`, no static IPs
- **Terraform plugin caching** — persistent provider cache speeds up repeat builds
- **Reusable VPC module** — official `terraform-aws-modules/vpc/aws` across 3 Availability Zones

---

## Architecture

```mermaid
flowchart TD
    A[👨‍💻 Developer pushes code] --> B[Jenkins Pipeline]
    B --> C[Checkout → Init → Fmt → Validate → Plan]
    C --> D{🧑‍⚖️ Manual Approval}
    D -- Approved --> E[terraform apply]
    D -- Aborted --> X[❌ Pipeline stops]
    E --> F[AWS ap-south-2]
    F --> G[VPC: 3 AZs, public/private subnets, NAT GW]
    F --> H[EC2: Ubuntu 22.04 t3.micro]
    F --> I[S3 Bucket + SG + Key Pair]
    E --> J[terraform output → ec2_public_ip]
    J --> K[Dynamic Ansible inventory]
    K --> L[ansible-playbook configure-ec2.yml]
    L --> M[🐳 Docker + 🌐 Nginx installed & running]
```

---

## Repository Structure

```text
terraform-jenkins-project/
├── Jenkinsfile           # CI/CD pipeline: init → plan → approval → apply → Ansible
├── Providers.tf          # AWS provider (~> 6.0), region: ap-south-2
├── backend.tf            # S3 remote state backend with native lockfile
├── variables.tf          # VPC name, CIDR, AZs, subnet definitions
├── vpc.tf                # VPC module: 3 AZs, public/private subnets, NAT/VPN GW
├── instance.tf           # Ubuntu 22.04 AMI data source + t3.micro EC2 instance
├── sec_grp.tf            # Security group: SSH (22) + HTTP (80) inbound
├── key_pair.tf           # AWS key pair from Jenkins-injected public key
├── s3.tf                 # Application S3 bucket
├── outputs.tf            # Outputs: ec2_public_ip, ubuntu_ami_id
├── configure-ec2.yml     # Ansible playbook: install Docker + Nginx
├── .gitignore            # Excludes state files, keys, tfvars, .terraform/
└── .terraform.lock.hcl   # Provider dependency lock file
```

---

## Infrastructure Provisioned

| Resource | Details |
|---|---|
| **VPC** | `tf-vpc` — `10.0.0.0/16`, DNS support/hostnames enabled |
| **Subnets** | 3 public (`10.0.101-103.0/24`) + 3 private (`10.0.1-3.0/24`) across `ap-south-2a/b/c` |
| **Gateways** | Single NAT Gateway + VPN Gateway + Internet Gateway |
| **EC2 Instance** | `tf-instance` — `t3.micro`, latest Ubuntu 22.04 Jammy (Canonical AMI lookup) |
| **Security Group** | `demo-sg` — inbound SSH (22) & HTTP (80), all outbound |
| **Key Pair** | `student-key` — public key injected via Jenkins credential |
| **S3 Bucket** | `tf-bucket0000` (Dev environment) |
| **Remote State** | `s3://terraform-state-786/terraform/state.tfstate` with lockfile |

---

## Pipeline Stages

| # | Stage | What happens |
|---|---|---|
| 1 | **Checkout Code** | Pulls the repository from SCM |
| 2 | **Terraform Init** | Initializes backend & providers using `aws-creds` + `ssh-public-key` |
| 3 | **Terraform Format Check** | `terraform fmt -check -recursive` — fails on unformatted code |
| 4 | **Terraform Validate** | Syntax and internal consistency validation |
| 5 | **Terraform Plan** | Generates execution plan saved to `tfplan` |
| 6 | **🧑‍⚖️ Manual Approval** | Pipeline pauses — review the plan in logs, then approve/abort |
| 7 | **Terraform Apply** | Applies the exact reviewed plan (`-auto-approve tfplan`) |
| 8 | **Ansible Configuration** | Extracts EC2 IP → builds `temp_inventory.ini` → installs Docker & Nginx |

**Post actions:** workspace cleanup (`cleanWs()`) always runs; success/failure notifications are echoed to the console.

---

## Prerequisites

- **AWS account** with permissions for EC2, VPC, S3, and IAM key pairs
- **Jenkins** (controller or agent) with:
  - **Terraform ≥ 1.10** (required for S3-native `use_lockfile` state locking)
  - **Ansible** installed (`ansible-playbook` on PATH)
  - Plugins: *Pipeline*, *Credentials Binding*, *AWS Credentials*, *SSH Credentials*, *Git*
- **Pre-created S3 bucket** for remote state (the backend does **not** create it):

```bash
aws s3api create-bucket \
  --bucket terraform-state-786 \
  --region ap-south-2 \
  --create-bucket-configuration LocationConstraint=ap-south-2

# Recommended: enable versioning for state history/rollback
aws s3api put-bucket-versioning \
  --bucket terraform-state-786 \
  --versioning-configuration Status=Enabled
```

> S3 bucket names are globally unique. Change `terraform-state-786` (in `backend.tf`) and `tf-bucket0000` (in `s3.tf`) to your own names.

---

## Jenkins Credentials Setup

Create these credentials in **Manage Jenkins → Credentials** with the **exact IDs** below:

| Credential ID | Kind | Purpose |
|---|---|---|
| `aws-creds` | AWS Credentials (Access Key + Secret Key) | Terraform authenticates to AWS |
| `ssh-public-key` | Secret text | Injected as `TF_VAR_ssh_public_key` → creates AWS key pair |
| `ec2-ssh-private-key` | SSH Username with private key (username: `ubuntu`) | Ansible SSH access to the new EC2 instance |

Generate a matching key pair locally:

```bash
ssh-keygen -t rsa -b 4096 -f ec2-ansible-key -N ""
# ec2-ansible-key.pub → paste into 'ssh-public-key' (Secret text)
# ec2-ansible-key     → paste into 'ec2-ssh-private-key' (SSH private key)
```

---

## Getting Started

1. **Fork/clone** this repository and update bucket names, region, and key name as needed.
2. **Create the state bucket** (see Prerequisites).
3. **Add the three Jenkins credentials** (see table above).
4. **Create a Pipeline job** in Jenkins:
   - *New Item → Pipeline*
   - *Pipeline script from SCM → Git* → repo URL → branch `main` → script path `Jenkinsfile`
5. **Build Now** — watch the plan output in the console logs.
6. **Approve the deployment** at the Manual Approval stage.
7. Jenkins applies the plan and hands off to Ansible automatically. 

### Verify the Deployment

```bash
# Get the IP from Jenkins logs (or run locally: terraform output -raw ec2_public_ip)

# Nginx should respond on port 80
curl http://<EC2_PUBLIC_IP>

# SSH in and confirm Docker
ssh -i ec2-ansible-key ubuntu@<EC2_PUBLIC_IP> "docker --version && systemctl status nginx --no-pager"
```

---

## Remote State & Locking

State is stored in S3 (`ap-south-2`) at key `terraform/state.tfstate`. Locking uses **S3-native lockfiles** (`use_lockfile = true`, Terraform ≥ 1.10), which prevents concurrent runs from corrupting state — **no DynamoDB table needed**.

State files, `.tfvars`, private keys, and plan files are excluded via `.gitignore` and never committed.

---

## Cleanup / Destroy

The pipeline intentionally has **no destroy stage** (safety by design). To tear down the infrastructure, run locally with the same credentials:

```bash
export AWS_ACCESS_KEY_ID=xxxx
export AWS_SECRET_ACCESS_KEY=xxxx
export TF_VAR_ssh_public_key="$(cat ec2-ansible-key.pub)"

terraform init
terraform destroy
```

> The state bucket itself is not managed by this configuration — delete it manually if no longer needed.

---

## Security Practices Implemented

- ✔️ Secrets injected only at runtime via Jenkins credential bindings — nothing in Git
- ✔️ Human approval gate before any `apply`
- ✔️ Remote state locking to prevent race conditions
- ✔️ Sensitive files (`*.tfstate`, `*.pem`, `*.key`, `*.tfvars`) git-ignored
- ✔️ `TF_IN_AUTOMATION=true` for cleaner, non-interactive CI logs

---

## Future Improvements

- [ ] Add a **Security stage**: `tfsec` / `checkov` scan before the plan stage
- [ ] Place the EC2 instance explicitly in a **public subnet of the module VPC** (`subnet_id`) and attach the SG to that VPC (`vpc_id`) — currently both default to the account's default VPC
- [ ] Add an approval-gated **Destroy** stage for full lifecycle management
- [ ] Restrict SSH ingress from `0.0.0.0/0` to a trusted CIDR
- [ ] Parameterize region/bucket names as variables for multi-environment reuse
- [ ] Enable S3 versioning + encryption on the application bucket
