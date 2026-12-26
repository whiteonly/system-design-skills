# Cloud services: AWS, Azure, GCP

Names and features change every quarter. Use this to translate and shortlist, then confirm limits, regions and prices in current docs.

## Service mapping

| Need | AWS | Azure | GCP |
|---|---|---|---|
| VMs | EC2 | Virtual Machines | Compute Engine |
| VM autoscaling | Auto Scaling groups | VM Scale Sets | Managed instance groups |
| Managed Kubernetes | EKS | AKS | GKE |
| Containers without a cluster | ECS on Fargate | Container Apps | Cloud Run |
| Functions | Lambda | Functions | Cloud Run functions |
| Web app PaaS | Elastic Beanstalk | App Service | App Engine / Cloud Run |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Block disk | EBS | Managed Disks | Persistent Disk, Hyperdisk |
| Shared files | EFS, FSx | Azure Files, NetApp Files | Filestore |
| Relational | RDS, Aurora | Azure SQL, Database for PostgreSQL | Cloud SQL, AlloyDB |
| Distributed SQL | Aurora DSQL | Cosmos DB for PostgreSQL (Citus), HorizonDB (check status) | Spanner |
| Key-value / document | DynamoDB, DocumentDB | Cosmos DB | Firestore, Bigtable |
| Cache | ElastiCache, MemoryDB | Azure Managed Redis | Memorystore |
| Queue | SQS | Service Bus, Storage Queues | Cloud Tasks, Pub/Sub |
| Pub/sub, event bus | SNS, EventBridge | Event Grid, Service Bus topics | Pub/Sub, Eventarc |
| Streaming log | Kinesis, MSK | Event Hubs | Pub/Sub, Managed Kafka |
| Workflow | Step Functions, MWAA | Logic Apps, Durable Functions | Workflows, Managed Airflow (Composer) |
| Warehouse | Redshift, Athena | Synapse, Fabric | BigQuery |
| Spark / ETL | EMR, Glue | Databricks, Data Factory | Dataproc, Dataflow |
| L7 load balancer | ALB | Application Gateway | Application Load Balancer |
| L4 load balancer | NLB | Load Balancer | Network Load Balancer |
| CDN and global entry | CloudFront, Global Accelerator | Front Door | Cloud CDN, global LB |
| DNS | Route 53 | Azure DNS, Traffic Manager | Cloud DNS |
| API gateway | API Gateway | API Management | API Gateway, Apigee |
| Private network | VPC | VNet | VPC |
| Dedicated line | Direct Connect | ExpressRoute | Cloud Interconnect |
| Identity for workloads | IAM roles | Entra ID managed identities | IAM service accounts |
| Keys / secrets | KMS / Secrets Manager | Key Vault | Cloud KMS / Secret Manager |
| Metrics, logs | CloudWatch | Azure Monitor | Cloud Monitoring, Logging |
| Audit | CloudTrail | Activity Log | Cloud Audit Logs |
| Native IaC | CloudFormation, CDK | Bicep | Infrastructure Manager (Terraform) |
| ML / GenAI platform | SageMaker AI, Bedrock | Azure Machine Learning, Microsoft Foundry | Vertex AI |

### Same row, different semantics
A mapping table is a starting point. Differences that change designs:

| Topic | AWS | Azure | GCP |
|---|---|---|---|
| Isolation unit | Account | Subscription + resource group | Project |
| VPC scope | Regional | Regional | **Global**; subnets are regional |
| Subnet scope | One AZ | Region, all zones | Region, all zones |
| Global L7 entry | CloudFront or Global Accelerator in front of regional LBs | Front Door | One anycast IP on the global LB |
| FIFO queue | SQS FIFO: per message group | Service Bus sessions | Pub/Sub ordering keys |
| Consistency of the KV store | DynamoDB: eventual by default, strong on request in region | Cosmos: five levels | Firestore strong; Bigtable single-row strong |
| Function concurrency | One request per environment (classic) | Several per instance | Many per instance |

## Learning order for AWS

Most systems use about fifteen services. Learn them in layers, and the reasons before the consoles.

1. **Identity and accounts**: IAM policy evaluation (explicit deny wins), roles, STS, Organizations. Most painful errors begin here.
2. **Network**: VPC, subnets, route tables, security groups, ALB/NLB, Route 53. See [cloud-networking.md](cloud-networking.md).
3. **Compute**: EC2 and Auto Scaling, then containers (ECS/Fargate or EKS), then Lambda.
4. **Data**: S3, EBS, RDS/Aurora, DynamoDB, ElastiCache.
5. **Integration**: SQS, SNS, EventBridge, Step Functions, Kinesis.
6. **Operate**: CloudWatch, CloudTrail, KMS, Secrets Manager, CloudFormation/CDK or Terraform, Budgets.
7. **By specialism**: analytics (Athena, Glue, Redshift), ML (SageMaker, Bedrock), edge.

### Picking within a category
| Choice | Rule |
|---|---|
| SQS / SNS / EventBridge / Kinesis | Work queue / fan-out push / rule-based routing at moderate volume / ordered replayable stream |
| ALB / NLB | HTTP routing, auth, WAF / L4, static IP, extreme connection rates, TLS pass-through |
| Fargate / ECS on EC2 / EKS | Least ops / cheaper at steady scale, GPUs / need the Kubernetes ecosystem |
| RDS / Aurora / DynamoDB | Plain relational / more read replicas, fast failover, storage autoscale / known access patterns at any scale |
| Parameter Store / Secrets Manager / AppConfig | Cheap static values / rotation / validated gradual rollout |

The usual beginner error is to rebuild a data centre on EC2, running your own database, cache and load balancer on instances ([8th Light, 2017](https://8thlight.com/blog/sarah-sunday/2017/09/15/aws-dos-and-donts.html)). Use the managed version unless you can name what it lacks, and keep servers disposable: bake your own image, since a marketplace image can be withdrawn. One tip there has aged: do not give servers Elastic IPs to get a stable address (public IPv4 is now billed by the hour); use a load balancer or DNS name.

The recurring principle list: no root user day to day, no long-lived keys, everything in code, tag everything, private by default, multi-AZ by default, budget alerts on day one.

## AWS evolution

Useful for reading why services overlap: newer ones often replace the shape of older ones that remain on offer.

| Period | Notable arrivals | Theme |
|---|---|---|
| 2006-2008 | S3, EC2, SQS, EBS, CloudFront | Primitives |
| 2009-2011 | VPC, ELB, Auto Scaling, RDS, EMR, CloudWatch, SNS, Route 53, IAM, CloudFormation, ElastiCache | Managed building blocks |
| 2012-2014 | DynamoDB, Redshift, Kinesis; ECS and Lambda announced | Purpose-built data, containers |
| 2015-2018 | Aurora, API Gateway, Step Functions, Athena, SageMaker, Fargate, EKS, Transit Gateway, Firecracker | Serverless, orchestration |
| 2019-2022 | Outposts, Graviton generations, Braket, EventBridge growth | Custom silicon, hybrid, quantum |
| 2023 on | Bedrock, S3 Express One Zone, Aurora DSQL, newer Lambda compute types | GenAI, distributed serverless |

(Years are recalled; preview and general availability often differ by a year.)

Azure became generally available in 2010, and its advantage is enterprise identity (Entra ID), Windows/SQL licensing and hybrid tools. GCP's strengths are its global network, BigQuery, Spanner and GKE. Choose a cloud by team skills, data gravity, regions and contract terms; feature gaps rarely decide it.

## Account and landing zone design
- Separate accounts/subscriptions/projects for prod, non-prod, security/logs, shared network, sandboxes. The account is the strongest blast-radius and quota boundary, and it gives cost separation for free.
- Organisation-level guardrails (SCPs, Azure Policy, Org Policy): deny disabling audit logs, restrict regions, block public buckets.
- Central identity with SSO; workload roles through OIDC federation.
- **Quotas are architecture constraints.** Request increases before launch. A failover region with default quotas cannot take over.

## Lock-in and multi-cloud
Cost of lock-in = P(moving) x cost of moving. Compare it with the certain, daily cost of a lowest common denominator. Sensible hedges: open formats (Parquet, PostgreSQL protocol, OCI images, OpenTelemetry), thin interfaces around proprietary queues, IaC. Active-active over two clouds for availability is rarely justified: multi-region in one cloud covers nearly all the same failures with far less complexity. Valid reasons for multi-cloud: acquisition, regulation, one best-in-class service, customer demand.

## Going deeper
- Well-Architected frameworks (all three publish one) as review checklists.
- The Amazon Builders' Library for how AWS runs services; DynamoDB (USENIX ATC 2022), Aurora (SIGMOD 2017) and Spanner (OSDI 2012) papers for what is behind the API.
- Storage and database selection in depth: `sd-storage`, `sd-databases`.
