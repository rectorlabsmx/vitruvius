# Cloud Infrastructure Inventory Guide (Hybrid: Live Read-Only or Document/IaC)

Use this guide when the `cloud-inventory` or `all` module is active for workloads running on AWS, GCP, Azure, OCI, DigitalOcean, or Kubernetes.

---

## 1. Collection Mode Selection

Select the appropriate collection mode based on environment access and explicit user authorization:

### Mode A: Live Connection (Strictly Read-Only)
**Mandatory prerequisites before running any cloud CLI command**:
1. Confirm with the user which cloud provider(s), account(s)/project(s)/subscription(s), and region(s) are in scope.
2. Verify active identity without exposing credentials (`aws sts get-caller-identity`, `gcloud config list`, `az account show`, `kubectl config current-context`).
3. **Strict read-only rule**: Execute only `list`, `describe`, `get`, `show`, or inventory query commands (`asset search-all-resources`, `graph query`, `resourcegroupstaggingapi`).
4. **Strictly prohibited**:
   - Running `create`, `update`, `delete`, `apply`, `patch`, `put`, or `set`.
   - Reading or dumping **secret values** (`secretsmanager get-secret-value`, `secrets versions access`, `keyvault secret show`, `kubectl get secret -o yaml` with decoded data). Collect **metadata only** (name, rotation status, KMS key/policy).

#### Reference Read-Only Discovery Commands

- **AWS (`aws`)**:
  - Identity & regions: `aws sts get-caller-identity`, `aws ec2 describe-regions --query 'Regions[].RegionName'`
  - Tagged resource inventory: `aws resourcegroupstaggingapi get-resources --region <region>`
  - Compute & containers: `aws ec2 describe-instances`, `aws ecs list-clusters`, `aws eks list-clusters`, `aws lambda list-functions`
  - Networking & edge: `aws ec2 describe-vpcs`, `aws ec2 describe-subnets`, `aws ec2 describe-security-groups`, `aws elbv2 describe-load-balancers`, `aws apigateway get-rest-apis`, `aws apigatewayv2 get-apis`, `aws cloudfront list-distributions`, `aws route53 list-hosted-zones`, `aws wafv2 list-web-acls --scope REGIONAL`
  - Data & messaging: `aws rds describe-db-instances`, `aws rds describe-db-clusters`, `aws dynamodb list-tables`, `aws elasticache describe-cache-clusters`, `aws s3api list-buckets`, `aws sqs list-queues`, `aws sns list-topics`, `aws kafka list-clusters-v2`
  - Security (metadata only): `aws iam list-roles`, `aws kms list-keys`, `aws secretsmanager list-secrets`

- **GCP (`gcloud`)**:
  - Context: `gcloud config get-value project`, `gcloud projects list`
  - Unified inventory (preferred): `gcloud asset search-all-resources --scope=projects/<PROJECT_ID> --format=json`
  - Compute & serverless: `gcloud compute instances list`, `gcloud container clusters list`, `gcloud run services list`, `gcloud functions list`
  - Networking & edge: `gcloud compute networks list`, `gcloud compute subnets list`, `gcloud compute firewall-rules list`, `gcloud compute forwarding-rules list`, `gcloud dns managed-zones list`
  - Data & messaging: `gcloud sql instances list`, `gcloud redis instances list`, `gcloud storage buckets list`, `gcloud pubsub topics list`, `gcloud firestore databases list`
  - Security (metadata only): `gcloud iam service-accounts list`, `gcloud secrets list`, `gcloud kms keyrings list --location=global`

- **Azure (`az`)**:
  - Context: `az account show`, `az group list`
  - Unified inventory (preferred): `az resource list --output json` or Azure Resource Graph `az graph query -q "Resources | project name, type, resourceGroup, location, sku, tags"`
  - Compute & containers: `az vm list`, `az aks list`, `az webapp list`, `az functionapp list`, `az containerapp list`
  - Networking & edge: `az network vnet list`, `az network nsg list`, `az network lb list`, `az network application-gateway list`, `az network front-door list`
  - Data & messaging: `az sql server list`, `az postgres flexible-server list`, `az cosmosdb list`, `az storage account list`, `az servicebus namespace list`, `az redis list`
  - Security (metadata only): `az keyvault list`, `az identity list`

- **Kubernetes (`kubectl`)**:
  - Workload & network metadata: `kubectl get namespaces`, `kubectl get deployments,statefulsets,daemonsets,cronjobs,services,ingress,networkpolicies,hpa -A -o wide`
  - Secrets (**names and types only**): `kubectl get secrets -A --no-headers -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,TYPE:.type`

---

### Mode B: Inventory Document or Infrastructure as Code (Offline)

When live cloud access is unavailable or not authorized:
1. **Ingest repository IaC** (when present):
   - Terraform / Terragrunt (`*.tf`, `*.tfvars`, `terragrunt.hcl`, or explicitly provided `terraform.tfstate`—never expose state secrets).
   - AWS CloudFormation / SAM / CDK, Azure Bicep / ARM, Pulumi, Serverless Framework, Helm charts, and Kubernetes manifests.
2. **Ingest user-provided inventory documents**:
   - Accept CSV, XLSX, JSON, YAML, Markdown, or native exports (AWS Config / Tag Editor CSV, GCP Cloud Asset Inventory JSON, Azure Resource Graph CSV/JSON, CMDB exports).
3. **If the user has no inventory document yet**:
   - Provide the standardized template [cloud-inventory-template.md](../assets/cloud-inventory-template.md) and highlight the minimum required fields.

---

## 2. Normalized Inventory Schema

Regardless of cloud provider or data source (Mode A or Mode B), consolidate all resources into a uniform structure in `05-cloud-infrastructure-inv.md` (and optionally `05-cloud-infrastructure-inv.csv`):

### Required Sections
1. **Infrastructure Executive Summary**: Providers, accounts/projects/subscriptions, regions, environments (`prod`/`stg`/`dev`), resource counts by category, and data source (`Live RO`, `IaC`, `External Document`).
2. **Compute & Serverless** (VMs, EKS/GKE/AKS, ECS/Cloud Run/App Service, Lambda/Functions).
3. **Networking, Edge & DNS** (VPC/VNet, public/private subnets, NAT, Load Balancers, API Gateways, WAF, CDN, DNS, Security Groups/Firewalls/NSGs, VPN/Peering).
4. **Data, Storage & Messaging** (RDS/Cloud SQL/Cosmos/DynamoDB, Redis/Memcached, S3/GCS/Blob, Kafka/SQS/PubSub/Service Bus).
5. **Identity, Secrets & Encryption** (IAM Roles/Service Accounts, KMS/Key Vault, Secret Manager—metadata only).
6. **Observability & CI/CD** (Monitoring, Logging, Tracing, Container Registries, Runners).

### Standard Catalog Columns
| ID | Provider | Account / Project | Environment | Region / AZ | Category | Service | Name / Identifier | Associated Project | Exposure (Public/Private) | Encryption (Transit/Rest) | Backup / HA | Status / Source | Risk Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

## 3. Value-Added Architectural Interpretation

A senior architect does not merely list resources—**interpret** the inventory and report:
1. **Security Posture & Exposure Risks** (cross-reference with `owasp` when active):
   - Datastores or admin interfaces exposed to `0.0.0.0/0` or publicly reachable.
   - Storage/databases missing encryption at rest or enforced TLS.
   - Missing WAF/CDN on public entry points or flat networks without tier segmentation.
2. **Resilience & High Availability**:
   - Single-AZ production workloads, missing automated backups or replicas, network SPOFs (single NAT Gateway or load balancer).
3. **Governance & FinOps**:
   - Untagged resources (`env`, `owner`, `project`, `cost-center`), orphaned/unattached assets (volumes, elastic IPs, stale snapshots), missing storage/log lifecycle policies.
4. **Architecture Correlation (Drift)**:
   - Cloud resources missing from code/IaC (shadow infrastructure) or application dependencies missing from cloud infrastructure records.
