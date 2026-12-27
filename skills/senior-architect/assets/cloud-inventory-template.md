# Cloud Infrastructure Inventory Template (Offline / Document Mode)

Use this template when live read-only cloud CLI access is unavailable or not desired. Fill out the applicable sections (or provide a CSV matching the schema at the bottom) and share it with the `senior-architect` skill.

> **Important**: Never include passwords, API keys, tokens, private keys, or actual secret values in this document.

---

## 1. General Cloud Context

| Field | Value |
| :--- | :--- |
| **Project(s) / System(s)** | |
| **Cloud Provider(s)** | AWS / GCP / Azure / OCI / On-Prem / Multi-Cloud |
| **Account(s) / Project ID / Subscription** | |
| **Environments Covered** | prod / staging / dev |
| **Primary & DR Region(s)** | |
| **As-Of Date / Owner** | |
| **IaC Tool Used (if any)** | Terraform / Pulumi / CDK / Bicep / CloudFormation / Manual |

---

## 2. Resource Catalog

### 2.1 Compute, Containers & Serverless
| ID | Environment | Region/AZ | Service (EC2/EKS/Cloud Run/Lambda/AKS/etc.) | Name / Resource | Associated Project | Size / Replicas / Scaling | Exposure (Public/Private) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CMP-01 | prod | | | | | | | |

### 2.2 Networking, Edge, DNS & Perimeter Security
| ID | Environment | Region | Service (VPC/Subnet/ALB/API GW/WAF/CDN/DNS/SG) | Name / CIDR / Domain | Exposure (`0.0.0.0/0` / Private) | TLS / Policy | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| NET-01 | prod | | | | | | |

### 2.3 Databases, Caches, Storage & Messaging
| ID | Environment | Region | Service (RDS/Cloud SQL/S3/Redis/Kafka/SQS/etc.) | Name / Engine & Version | Multi-AZ / HA | Encryption (Rest / Transit) | Backups / Retention | Public Access (Yes/No) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DAT-01 | prod | | | | | | | |

### 2.4 Identity, Secrets & Encryption (Metadata Only)
| ID | Environment | Service (IAM Role / Service Account / KMS / Secret Manager) | Name | Scope / Privileges (e.g., least privilege / admin) | Auto-Rotation (Yes/No) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| IAM-01 | prod | | | | | |

### 2.5 Observability & CI/CD
| ID | Environment | Service (CloudWatch/Datadog/Grafana/GitHub Actions/Registry) | Name | Retention / Alerting | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OBS-01 | prod | | | | |

---

## 3. Alternative CSV Schema (for Bulk Exports)

If you prefer providing a `.csv` file, use these exact headers:

```csv
id,provider,account_or_project,environment,region_az,category,service,resource_name,app_project,exposure,encryption_in_transit,encryption_at_rest,ha_backup,iac_managed,tags_or_owner,notes
CMP-01,aws,123456789012,prod,us-east-1,compute,ecs-service,orders-api,orders-backend,private,tls-1.3,n/a,multi-az,terraform,team-core,Behind internal ALB
DAT-01,aws,123456789012,prod,us-east-1,data,rds-postgres,orders-db,orders-backend,private,tls-required,kms-cmk,multi-az-7d,terraform,team-core,PostgreSQL 16
```
