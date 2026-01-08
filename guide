1. Core Foundations (Non-Negotiable)
1.1 Operating Systems (Linux is mandatory)
You must be fluent in Linux internals.
Must know
Filesystem hierarchy (/proc, /sys, /var, /etc)
Process management (ps, top, htop, nice, kill)
Permissions & ownership (chmod, chown, umask)
Package managers (apt, yum, dnf)
Systemd (systemctl, units, targets)
Logs (journalctl, /var/log)
Disk & memory management
Advanced
Kernel vs user space
cgroups & namespaces (critical for containers)
Performance tuning
SELinux / AppArmor

1.2 Networking 
You should understand networking better than most developers.
Core concepts
TCP/IP, UDP
DNS (A, CNAME, TTL, propagation)
HTTP/HTTPS lifecycle
TLS & certificates
Load balancing
Firewalls & NAT
CIDR & subnetting
Advanced
L4 vs L7 load balancers
Reverse proxies
VPNs (IPSec, WireGuard)
Zero Trust networking
Service Mesh (Istio/Linkerd)

1.3 Git & Version Control
You should be able to debug Git disasters.
Must know
Git flow strategies
Rebase vs merge
Cherry-pick
Submodules
Conflict resolution
Tags & releases
Advanced
Mono-repo vs multi-repo
Git hooks
Commit signing

2. Programming & Scripting
2.1 Scripting (Mandatory)
DevOps is automation.
Languages
Bash (mandatory)
Python (mandatory)
Optional: Go (very valuable)
You must be able to
Write idempotent scripts
Parse JSON/YAML
Automate OS tasks
Build CLI tools
Interact with APIs

2.2 Application Awareness
You don’t need to be a full dev, but you must understand:
App startup lifecycle
Environment variables
Config vs code separation
Build vs runtime dependencies
Common frameworks (Node, Java, Python)


3. Infrastructure as Code (IaC)
3.1 Core Principles
Declarative vs imperative
Idempotency
Drift detection
Immutable infrastructure

3.2 Tools
Must know
Terraform
CloudFormation (AWS)
ARM / Bicep (Azure)
Advanced
Terraform modules
Remote state & locking
Policy as Code (OPA / Sentinel)
Secrets management integration


4. Containers & Orchestration
4.1 Containers (Docker)
Must know
Images vs containers
Dockerfile best practices
Multi-stage builds
Networking & volumes
Image security

4.2 Kubernetes (Mandatory Today)
You are not a modern DevOps without Kubernetes.
Core
Pods, Deployments, Services
Ingress
ConfigMaps & Secrets
Liveness/Readiness probes
Resource requests & limits
Advanced
Helm
Operators
HPA / VPA
RBAC
Network policies
StatefulSets
Pod security standards
Expert
Cluster autoscaling
Multi-cluster strategies
GitOps (ArgoCD / Flux)
Custom controllers

5. CI/CD Pipelines
5.1 Core Concepts
Build → Test → Scan → Deploy
Artifacts & versioning
Rollbacks
Promotion strategies

5.2 Tools
GitHub Actions
GitLab CI
Jenkins
Argo Workflows

5.3 Deployment Strategies
Blue-Green
Canary
Rolling
Feature flags

6. Cloud Platforms 
You should master one cloud and understand others conceptually.
6.1 AWS for DevOps — Deep Dive Guide

1. AWS Foundations (Absolutely Critical)
1.1 Global Infrastructure
You must understand this before touching Terraform/EKS.
Regions → independent, isolated (compliance, latency)
Availability Zones (AZs) → fault isolation
Edge locations → CloudFront, Route53 latency routing
Key principles
Design for AZ failure
Avoid single-AZ databases unless justified
Latency & data transfer costs matter

2. Identity & Access Management (IAM) — #1 Failure Point
2.1 Core Concepts
Users (legacy, avoid)
Groups (permissions aggregation)
Roles (preferred)
Policies (JSON-based)
Golden rules
No root usage
No long-lived credentials
Least privilege
Use roles everywhere

2.2 Advanced IAM
Permission boundaries
Service Control Policies (SCPs)
Identity federation (SSO, OIDC)
IAM Roles for Service Accounts (IRSA) in EKS
DevOps reality
IAM problems cause more outages than EC2 failures.

3. Networking (VPC Mastery)
3.1 Core VPC Components
CIDR planning (do this once, regret forever)
Public vs private subnets
Route tables
Internet Gateway
NAT Gateway
Security Groups (stateful)
NACLs (stateless)

3.2 Advanced Networking
VPC Peering vs Transit Gateway
PrivateLink
VPC endpoints (Gateway & Interface)
Hybrid connectivity (VPN / Direct Connect)
Common mistakes
Too-small CIDR blocks
Overusing public subnets
Ignoring VPC endpoints → higher cost & security risk

4. Compute Layer
4.1 EC2 (Still Everywhere)
Must know
Instance families (compute/memory/storage optimized)
AMIs
User data
Auto Scaling Groups
Spot vs On-Demand vs Reserved
Advanced
Launch templates
Mixed instance policies
Graviton (ARM) for cost savings

4.2 Containers
ECS
Simpler than Kubernetes
Deep AWS integration
Fargate vs EC2 launch types
EKS (Mandatory Today)
Control plane is managed
Worker nodes = your responsibility
Managed Node Groups
IRSA for IAM
ALB Ingress Controller
Cluster autoscaler
DevOps rule
If you can’t explain how pods get IPs, you don’t understand EKS.

4.3 Serverless (Lambda)
Use cases
Event-driven workloads
Glue code
Async processing
DevOps concerns
Cold starts
IAM explosion
Observability challenges
Concurrency limits

5. Storage
5.1 S3 (Most Important AWS Service)
Buckets are regional
Strong consistency
Lifecycle policies
Versioning
Encryption
Advanced
S3 replication
Object Lock
Event notifications
Storage classes optimization

5.2 EBS / EFS / FSx
EBS → EC2 block storage
EFS → shared file system
FSx → specialized workloads
DevOps insight
Stateless apps scale; state causes pain.

6. Databases (You Don’t Manage Them, But You Own Them)
6.1 RDS / Aurora
Multi-AZ
Read replicas
Backups
Parameter groups

6.2 DynamoDB
Partition keys
Capacity modes
TTL
Streams

6.3 DevOps Responsibility
Backup verification
Performance tuning
Failover testing
Secrets rotation

7. Load Balancing & Traffic Management
7.1 ELB Types
ALB → HTTP/HTTPS (L7)
NLB → TCP/UDP (L4)
CLB → legacy

7.2 Route53
Health checks
Latency routing
Weighted routing
Failover routing

8. CI/CD on AWS
8.1 Native Tools
CodeCommit
CodeBuild
CodeDeploy
CodePipeline
8.2 Real-World Usage
Most teams use:
GitHub Actions / GitLab CI
Push artifacts to:
ECR
S3
Helm repos

9. Infrastructure as Code on AWS
9.1 Terraform (Preferred)
Remote state in S3
State locking with DynamoDB
Modular architecture
Workspaces or environments

9.2 CloudFormation
Still heavily used
Required for some AWS features

10. Observability & Operations
10.1 CloudWatch
Metrics
Logs
Alarms
Events (EventBridge)
10.2 Advanced Observability
Prometheus on EKS
Grafana
OpenTelemetry
X-Ray

11. Security & Compliance
11.1 Core Services
KMS
Secrets Manager
Parameter Store
Shield
WAF

11.2 Security Monitoring
GuardDuty
Security Hub
Inspector
Config
DevOps mindset
Assume breach. Design for containment.

12. Multi-Account Strategy (Enterprise-Grade)
12.1 AWS Organizations
SCPs
Account isolation
Shared services account
Prod / non-prod separation

12.2 Landing Zones
Control Tower
Centralized logging
Centralized security

13. Cost Optimization (FinOps on AWS)
Spot instances
Savings Plans
Graviton
Right-sizing
S3 lifecycle rules
NAT Gateway costs
Hidden killer
NAT Gateway data transfer charges.

14. Disaster Recovery & High Availability
DR Strategies
Backup & Restore
Pilot Light
Warm Standby
Active-Active

15. Real-World Architecture Patterns
Example: Modern SaaS
Route53 → CloudFront → ALB
EKS / ECS
RDS Aurora
S3 for assets
Terraform + GitHub Actions
Prometheus + Grafana

16. Common Production Mistakes
Over-permissioned IAM roles
No alarms on billing
No load testing
No restore testing
Single-AZ databases
Hardcoded secrets

17. AWS Interview Reality Check
You should be able to:
Design a highly available VPC
Secure EKS workloads
Explain IAM trust relationships
Debug networking issues
Optimize AWS bills

18. Final DevOps Rule
AWS is easy to start, expensive and dangerous to master poorly.


6.2 Azure / GCP (Optional but valuable)
IAM equivalents
Networking models
Managed Kubernetes

7. Observability (Critical in Production)
7.1 Monitoring
Metrics vs logs vs traces
SLIs / SLOs / SLAs
Tools
Prometheus
Grafana
Datadog
Cloud-native monitoring

7.2 Logging
Centralized logging
Structured logs
Log retention
Tools
ELK / OpenSearch
Loki

7.3 Tracing
OpenTelemetry
Jaeger

8. Security (DevSecOps)
8.1 Core Security
IAM & least privilege
Secrets management
Encryption at rest & in transit
Network isolation

8.2 DevSecOps
SAST / DAST
Dependency scanning
Container image scanning
Infrastructure scanning
Tools
Trivy
Snyk
SonarQube
Vault

9. Reliability & Operations
9.1 SRE Concepts
Error budgets
Incident response
Postmortems
Capacity planning
Chaos engineering

9.2 Backup & DR
RPO / RTO
Multi-region strategies
Automated backups
Restore testing

10. Cost Optimization (FinOps)
Many DevOps engineers ignore this — seniors don’t.
Must know
Resource right-sizing
Spot instances
Storage classes
Cost allocation tags
Budget alerts

11. Architecture & System Design
You should be able to:
Design scalable systems
Identify bottlenecks
Choose managed vs self-hosted
Evaluate trade-offs

12. Soft Skills (Critical at Senior Level)
DevOps is cross-team by nature.
Incident communication
Documentation
Teaching developers
Saying “no” with reasoning
Risk management

13. Real-World Expectations
A real DevOps engineer:
Debugs production at 3am
Automates boring tasks
Improves reliability continuously
Bridges dev + ops + security
Thinks in systems, not tools
Recommended Learning Path (Practical)
Linux + Networking
Git + Bash + Python
Cloud fundamentals
Docker → Kubernetes
Terraform
CI/CD pipelines
Monitoring & security
System design & optimization
