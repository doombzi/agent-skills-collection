<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Terraform — full examples

Full Terraform examples and detection patterns for the audit rules in `iac-security.md`. Treat line regexes as leads — multiline HCL and absence/cross-resource checks (bucket companions, VPC flow logs) need whole-configuration reading or a policy tool. Check effective encryption defaults (account-level EBS encryption, S3 default SSE-S3) before reporting an omitted argument as unencrypted.

### Public S3 Buckets

S3 buckets with public ACLs or policies expose data to the internet. This is one of the most common causes of large-scale data breaches in cloud environments.

```hcl
# VULNERABLE: Public ACL on S3 bucket
resource "aws_s3_bucket" "data" {
  bucket = "my-company-data"
}

resource "aws_s3_bucket_acl" "data" {
  bucket = aws_s3_bucket.data.id
  acl    = "public-read"    # Anyone on the internet can read bucket contents
}
```

```hcl
# VULNERABLE: Bucket policy allowing public access
resource "aws_s3_bucket_policy" "public" {
  bucket = aws_s3_bucket.data.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "PublicRead"
        Effect    = "Allow"
        Principal = "*"          # Any AWS principal, including anonymous
        Action    = "s3:GetObject"
        Resource  = "${aws_s3_bucket.data.arn}/*"
      }
    ]
  })
}
```

```hcl
# SECURE: Private bucket with public access block
resource "aws_s3_bucket" "data" {
  bucket = "my-company-data"
}

resource "aws_s3_bucket_public_access_block" "data" {
  bucket = aws_s3_bucket.data.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

### Detection Patterns

```
# Public S3 ACLs
acl\s*=\s*"public-read"
acl\s*=\s*"public-read-write"

# Wildcard principal in bucket policies
Principal\s*=\s*"\*"
"Principal":\s*"\*"

# Missing public access block (absence of aws_s3_bucket_public_access_block for each bucket)
```

### Security Groups with Open Ingress

Security groups with `0.0.0.0/0` (all IPv4) or `::/0` (all IPv6) ingress rules expose services to the entire internet. This is especially dangerous for management ports like SSH (22), RDP (3389), and databases.

```hcl
# VULNERABLE: SSH open to the world
resource "aws_security_group" "app" {
  name        = "app-sg"
  description = "Application security group"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]    # Any IP can SSH in
  }

  ingress {
    description = "All traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]    # All ports open to all IPs
  }
}
```

```hcl
# SECURE: Restrict ingress to known CIDR ranges and specific ports
resource "aws_security_group" "app" {
  name        = "app-sg"
  description = "Application security group"
  vpc_id      = aws_vpc.main.id

  # No inline rules — use separate aws_security_group_rule resources
  # for better modularity and audit trail
}

resource "aws_security_group_rule" "app_https" {
  type              = "ingress"
  from_port         = 443
  to_port           = 443
  protocol          = "tcp"
  security_group_id = aws_security_group.app.id
  source_security_group_id = aws_security_group.alb.id  # Only from the load balancer
}

resource "aws_security_group_rule" "ssh_bastion" {
  type              = "ingress"
  from_port         = 22
  to_port           = 22
  protocol          = "tcp"
  security_group_id = aws_security_group.app.id
  cidr_blocks       = ["10.0.0.0/24"]   # Only from bastion subnet
}
```

### Detection Patterns

```
# Open ingress to all IPs
cidr_blocks\s*=\s*\[?"0\.0\.0\.0/0"
ipv6_cidr_blocks\s*=\s*\[?"::/0"

# All ports open
from_port\s*=\s*0[\s\S]*?to_port\s*=\s*0[\s\S]*?protocol\s*=\s*"-1"

# Sensitive ports open (SSH, RDP, databases)
(from_port\s*=\s*(22|3389|3306|5432|27017|6379))[\s\S]*?cidr_blocks\s*=\s*\[?"0\.0\.0\.0/0"
```

### Unencrypted Storage and Databases

Data at rest should always be encrypted. Unencrypted EBS volumes, RDS instances, and S3 buckets leave data exposed if storage media is compromised or improperly decommissioned.

```hcl
# VULNERABLE: Unencrypted RDS instance
resource "aws_db_instance" "main" {
  identifier     = "production-db"
  engine         = "postgres"
  engine_version = "16.1"
  instance_class = "db.r6g.large"
  allocated_storage = 100
  # storage_encrypted not set — defaults to false
  # no kms_key_id specified

  username = "admin"
  password = "hardcoded-password-123"   # Also a hardcoded credential
}
```

```hcl
# VULNERABLE: Unencrypted EBS volume
resource "aws_ebs_volume" "data" {
  availability_zone = "us-east-1a"
  size              = 100
  # encrypted not set — defaults to false
}
```

```hcl
# SECURE: Encrypted RDS with KMS
resource "aws_db_instance" "main" {
  identifier     = "production-db"
  engine         = "postgres"
  engine_version = "16.1"
  instance_class = "db.r6g.large"
  allocated_storage = 100

  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn

  # Password from Secrets Manager, not hardcoded
  username                    = "admin"
  manage_master_user_password = true   # AWS manages the password in Secrets Manager

  # Additional hardening
  deletion_protection   = true
  skip_final_snapshot   = false
  multi_az              = true
  backup_retention_period = 30
  iam_database_authentication_enabled = true
}

# SECURE: Encrypted EBS with KMS
resource "aws_ebs_volume" "data" {
  availability_zone = "us-east-1a"
  size              = 100
  encrypted         = true
  kms_key_id        = aws_kms_key.ebs.arn

  tags = {
    Name = "encrypted-data-volume"
  }
}
```

### Detection Patterns

```
# Unencrypted RDS
resource\s+"aws_db_instance"(?![\s\S]*?storage_encrypted\s*=\s*true)

# Unencrypted EBS
resource\s+"aws_ebs_volume"(?![\s\S]*?encrypted\s*=\s*true)

# Unencrypted S3
# (Absence of aws_s3_bucket_server_side_encryption_configuration for each bucket)

# Hardcoded passwords in Terraform
password\s*=\s*"[^"]*"
secret\s*=\s*"[^"]*"
```

### Missing Logging and Monitoring

Without CloudTrail, VPC Flow Logs, and other monitoring, you have no visibility into who is accessing your infrastructure, making breach detection and forensic analysis impossible.

```hcl
# VULNERABLE: No CloudTrail configured
# (Absence of aws_cloudtrail resource means no API audit logging)

# VULNERABLE: VPC without flow logs
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  # No flow logs — no visibility into network traffic
}
```

```hcl
# SECURE: CloudTrail with S3 logging and log file validation
resource "aws_cloudtrail" "main" {
  name                          = "main-trail"
  s3_bucket_name                = aws_s3_bucket.cloudtrail.id
  include_global_service_events = true
  is_multi_region_trail         = true
  enable_log_file_validation    = true    # Detect tampering with log files
  kms_key_id                    = aws_kms_key.cloudtrail.arn

  cloud_watch_logs_group_arn = "${aws_cloudwatch_log_group.cloudtrail.arn}:*"
  cloud_watch_logs_role_arn  = aws_iam_role.cloudtrail_cw.arn

  event_selector {
    read_write_type           = "All"
    include_management_events = true

    data_resource {
      type   = "AWS::S3::Object"
      values = ["arn:aws:s3"]    # Log all S3 data events
    }
  }
}

# SECURE: VPC Flow Logs
resource "aws_flow_log" "main" {
  iam_role_arn    = aws_iam_role.flow_log.arn
  log_destination = aws_cloudwatch_log_group.vpc_flow.arn
  traffic_type    = "ALL"      # Log accepted AND rejected traffic
  vpc_id          = aws_vpc.main.id

  tags = {
    Name = "vpc-flow-log"
  }
}

resource "aws_cloudwatch_log_group" "vpc_flow" {
  name              = "/aws/vpc/flow-logs"
  retention_in_days = 365    # Retain for compliance
  kms_key_id        = aws_kms_key.logs.arn
}
```

### Detection Patterns

```bash
# VPC without flow logs — inventory aws_vpc and aws_flow_log, flag any VPC without
# a matching aws_flow_log pointing at it. A simple resource-name regex cannot
# decide this on its own, because flow logs live in a separate resource.
# Use a policy tool (Checkov CKV_AWS_11, tfsec aws-vpc-no-public-egress-sgr,
# Terrascan AC_AWS_0059) or a module inventory instead.

# CloudTrail missing log file validation
grep -rnE 'enable_log_file_validation[[:space:]]*=[[:space:]]*false' --include='*.tf' .

# CloudTrail not multi-region
grep -rnE 'is_multi_region_trail[[:space:]]*=[[:space:]]*false' --include='*.tf' .
```

### Hardcoded Credentials in .tf Files

Credentials hardcoded in Terraform files end up in state files, version control, and CI/CD logs. Terraform state often contains the plaintext values of all resources, including secrets.

```hcl
# VULNERABLE: Hardcoded AWS credentials
provider "aws" {
  region     = "us-east-1"
  access_key = "AKIAIOSFODNN7EXAMPLE"
  secret_key = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}

# VULNERABLE: Hardcoded database password
resource "aws_db_instance" "main" {
  username = "admin"
  password = "ProductionP@ssw0rd!"
}

# VULNERABLE: Hardcoded API token in user_data
resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
  user_data = <<-EOF
    #!/bin/bash
    export API_TOKEN="ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
    export DD_API_KEY="abcdef1234567890abcdef1234567890" # nosemgrep: generic.secrets.security.detected-generic-api-key.detected-generic-api-key -- fake value in a deliberately vulnerable example
  EOF
}
```

```hcl
# SECURE: Use environment variables or IAM roles for provider auth
provider "aws" {
  region = "us-east-1"
  # Credentials from environment variables, instance profile, or SSO
  # AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY set in CI/CD environment
  # Or use assume_role for cross-account access
  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/TerraformDeployRole"
  }
}

# SECURE: Use variables with sensitive flag (never in .tf files directly)
variable "db_password" {
  type      = string
  sensitive = true   # Prevents display in plan/apply output
  # Value provided via TF_VAR_db_password env var or .tfvars (not in VCS)
}

resource "aws_db_instance" "main" {
  username = "admin"
  password = var.db_password
}

# SECURE: Use AWS Secrets Manager data source
data "aws_secretsmanager_secret_version" "api_token" {
  secret_id = "myapp/api-token"
}

resource "aws_instance" "web" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t3.micro"
  user_data = templatefile("${path.module}/user_data.sh.tpl", {
    api_token = data.aws_secretsmanager_secret_version.api_token.secret_string
  })
}
```

### Detection Patterns

```
# AWS access keys hardcoded
access_key\s*=\s*"AKIA[A-Z0-9]{16}"
secret_key\s*=\s*"[A-Za-z0-9/+=]{40}"

# Generic hardcoded credentials
password\s*=\s*"[^"]{4,}"
secret\s*=\s*"[^"]{4,}"
api_key\s*=\s*"[^"]{4,}"
token\s*=\s*"[^"]{4,}"

# GitHub tokens
ghp_[A-Za-z0-9]{36}
github_pat_[A-Za-z0-9]{22}_[A-Za-z0-9]{59}

# Sensitive data in user_data
user_data\s*=.*<<[\s\S]*?(PASSWORD|SECRET|TOKEN|API_KEY)
```
