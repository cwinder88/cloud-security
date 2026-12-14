# Cloud Security & Architecture: AWS Serverless Solution Design

**Author:** Jamal Winder
**Context:** UMGC Unit 5 — Comprehensive Cloud Solution Design Project
**Services:** AWS API Gateway · AWS Lambda · Amazon DynamoDB · Amazon CloudWatch · AWS CloudFormation · AWS DMS

## Overview

Cloud migration design for an internal Employee Timesheet System (hour logging, supervisor approvals, HR payroll reporting), built on a serverless AWS architecture chosen for automatic scaling, pay-per-use cost efficiency, and multi-AZ resilience.

## Design highlights

- **Architecture:** Users → API Gateway (secure endpoints) → Lambda (application logic) → DynamoDB (timesheet data), with CloudWatch monitoring across the stack.
- **Deployment:** Infrastructure as Code with CloudFormation/Terraform for consistent environments, staging validation before launch, monitoring dashboards and alerts at go-live.
- **Migration:** CSV/JSON export, import via AWS Database Migration Service, validation queries, off-peak cutover, legacy backups, and a documented rollback plan.
- **Operations:** CloudWatch tracking of API latency, Lambda errors, and DynamoDB capacity; cost controls via serverless pricing, DynamoDB on-demand mode, right-sizing, and log retention policies.

## Skills demonstrated

AWS cloud architecture · Serverless design · Infrastructure as Code concepts · Database migration planning · Cloud monitoring and alerting · Cost optimization

## Also in this package

**Cloud Lifecycle Management Implementation Capstone (CLCS 625, June 2026)** — a 24-month hybrid-cloud (AWS + Azure) lifecycle plan for the fictional GlobalTech Industries: six phases (Plan, Build, Migrate, Validate, Operate, Optimize) with governance checkpoints, Zero Trust security woven through every phase, centralized SIEM across AWS/Azure/on-prem, GDPR and SOC 2 compliance, identity federation, quarterly penetration testing, disaster-recovery drills, change management, risk management (NIST SP 800-37 / ISO 27005), FinOps cost optimization, and KPI targets (80% of workloads migrated in two years, >90% compliance, 15–20% cost savings).

## Deliverables

- [Cloud Integration Solution Design — NovaBridge (PDF)](Cloud-Integration-Solution-Design-NovaBridge.pdf) — 16 pages, team consulting deliverable: API-led hybrid integration for a regional bank (IBM mainframe core + Oracle EBS to Salesforce/Azure) via MuleSoft Anypoint, Azure API Management, Kafka on AKS, 10 Gbps ExpressRoute, Azure AD B2C/PIM identity, SOC 2/PCI-DSS 4.0/FFIEC compliance, 18-month $3.9M phased roadmap.
- [Comprehensive Cloud Solution Design Project (PDF)](AWS-Serverless-Cloud-Solution-Design.pdf) — 4 pages with architecture diagram and references.
- [Cloud Lifecycle Management Implementation Capstone (PDF)](CLCS625-Cloud-Lifecycle-Management-Capstone.pdf) — 16 pages with four lifecycle diagrams.
- [Cloud Resilience Architecture Design (PDF)](CLCS625-Cloud-Resilience-Architecture.pdf) — 8 pages with architecture diagram (CLCS 625): multi-region three-tier financial application at 99.99% availability, RTO ≤15 min / RPO ≤5 min, bulkhead isolation, circuit breakers, queue-based load leveling, WAF, warm standby failover, automated DR testing.
- [Cloud Backup and Monitoring Plan (PDF)](Cloud-Backup-Monitoring-Plan.pdf) — 9 pages: e-commerce backup strategy (daily incremental + weekly full, 30-day/12-month retention), 4-hour RTO / 1-hour RPO, warm standby DR with quarterly failover simulations, and a business-metric monitoring framework (transaction success rate, 5xx errors, query latency).
- [MedTech Cloud Migration Strategy (PDF)](CLCS625-MedTech-Cloud-Migration-Strategy.pdf) — 10 pages with four diagrams (CLCS 625): Azure migration for a healthcare company (50+ apps, 200 TB) using the 6 Rs framework per application, HIPAA controls (Always Encrypted, Conditional Access, Defender for Cloud, Azure Policy), seven-phase implementation, and success metrics.
- [Cloud SLAs for Financial Applications (PDF)](CLCS615-Cloud-SLA-Financial-Applications.pdf) — 9 pages (CLCS 615): SLA requirements for a financial institution — 99.99% availability, sub-200ms latency, PCI DSS/SOX compliance, RTO ≤15 min / RPO ≤1 min, incident escalation — plus provider evaluation framework and business-to-technical SLA translation.
- [Cloud Cost Optimization Plan (PDF)](CLCS605-Cloud-Cost-Optimization-Plan.pdf) — 10 pages with pricing screenshots (CLCS 605): AWS Pricing Calculator modeling of EC2/RDS/S3/CloudFront, cutting $21,731.41 to $18,771.21/month ($35,522.40/year) via Savings Plans, Reserved Instances, S3 Intelligent Tiering, and CDN efficiency.
- [Balancing Cost and Performance in Cloud Design (PDF)](CLCS615-Cost-Performance-Streaming-Analysis.pdf) — 23 pages (CLCS 615): expanded scenario analysis of a global video streaming platform, weighing latency/buffering/availability against bandwidth, compute, storage, and CDN cost through architecture, automation, and monitoring decisions.
- [TechMart Cloud Monitoring & Optimization Strategy (PDF)](CLCS615-TechMart-Cloud-Monitoring-Optimization.pdf) — 14 pages (CLCS 615): AWS e-commerce architecture for seasonal surges (ALB, EC2 Auto Scaling, RDS MySQL Multi-AZ, ElastiCache Redis, CloudFront, API Gateway), $1,959.59/month cost estimate, CloudWatch observability strategy, troubleshooting playbook, and performance testing summary, aligned to the AWS Well-Architected Framework.
- [Cloud Vendor Presentation (PDF)](Cloud-Vendor-Presentation.pdf) — 10 slides: small-business cloud/security risk presentation covering unsecured Wi-Fi, factory-default surveillance credentials, unsafe USB practices, single-admin website control, and an action plan. Note: slides reference more than one business name (Donyelle's Design Co. / Work 'N Suds) — worth a consistency pass before showcasing.
- [AWS Auto Scaling & Load Balancer Lab (PDF)](AWS-AutoScaling-LoadBalancer-Lab.pdf) — 4 pages of lab evidence: AMI creation, load balancer, launch template and Auto Scaling group, load-balancing and scaling verification.
- [AWS EBS Lab (PDF)](AWS-EBS-Lab.pdf) — 3 pages of lab evidence: EBS volume creation and attachment, filesystem configuration on EC2, snapshot creation and restore.
- [CMIT 495 AWS EFS Lab (PDF)](CMIT495-AWS-EFS-Lab.pdf) — 7 pages of hands-on lab evidence: creating an Amazon EFS file system, mounting it on an Ubuntu EC2 instance via NFSv4, and verifying with `df -h` and a 1 GiB `dd` test file.
- [Bastion Host Secure Access Architecture (PDF)](CLCS635-Bastion-Host-Architecture.pdf) — 9 pages, 7 screenshots (CLCS 635): public/private subnet segmentation with NAT Gateway, bastion jump-box SSH workflow, security-group chaining (private instance accepts SSH only from the bastion's group), NAT validation via package updates.
- [IaC VPC Provisioning Lab (PDF)](CLCS635-IaC-VPC-Provisioning-Lab.pdf) — 8 pages, 5 screenshots (CLCS 635): modeling a VPC with public/private subnets across availability zones in AWS Infrastructure Composer and deploying via CloudFormation.
- [AWS VPC Public/Private Networking Lab (PDF)](AWS-VPC-Public-Private-Networking-Lab.pdf) — 22 pages, 6 screenshots: deploying EC2 instances in public and private subnets, SSH key-pair access to the public instance, running a custom Python 3 script, ICMP verification of internet and inter-subnet connectivity, route table/security group analysis.
- [AWS VPC Proof of Concept (PDF)](AWS-VPC-Proof-of-Concept.pdf) — 9 pages: building a VPC and web server in us-east-1 to validate AWS adoption, least-privilege security groups (SSH restricted to admin IPs, HTTP/HTTPS), Free Tier cost modeling, current-state infrastructure analysis, and screenshot appendix.
- [CMIT 495 EC2 Virtualization Lab (PDF)](CMIT495-EC2-Virtualization-Lab.pdf) — 8 pages: provisioning an Ubuntu Server 22.04 EC2 instance in AWS Academy Learner Lab, security group scoped to SSH from a single IP, key-pair SSH access via PuTTY, and virtualization benefits analysis.
- [Cloud IAM and Data Security Design (PDF)](CLCS605-Cloud-IAM-Data-Security-Design.pdf) — 5 pages (CLCS 605): IAM and data protection for a healthcare patient system handling PHI — MFA, least privilege, RBAC, KMS-backed encryption at rest/in transit, CloudTrail/SIEM audit monitoring, HIPAA technical safeguards under shared responsibility.
- [Cloud Provider Comparison Narration (PDF)](Cloud-Provider-Comparison-Narration.pdf) — 3-page presentation script comparing AWS, Azure, and GCP for a 15-person consulting firm across security, usability, pricing, architecture, and scalability, recommending Azure for Microsoft 365 integration.
- [Azure Comprehensive Cloud Plan (PDF)](Azure-Comprehensive-Cloud-Plan.pdf) — 6 pages: federal agency Azure pilot plan ($100K one-year budget, 1,000 employees), FedRAMP High compliance, cloud/deployment models, and a governance framework covering IAM, security controls, and network services.
- [Azure Cloud Cost Analysis (Excel)](Azure-Cloud-Cost-Analysis.xlsx) — Azure Pricing Calculator comparison of Pay-As-You-Go vs. One-Year Reserved for a pilot deployment (VMs, networking, DDoS Protection, storage, SQL/MySQL, HDInsight, Databricks, Defender for Cloud, DevOps), with a memo recommending reserved pricing for stable, predictable workloads. Note: the reserved estimate's storage line was configured at a much larger capacity than the pay-as-you-go estimate, so the sheet totals are not directly comparable; the VM line itself drops from $1,372.40 to $1,089.10/month under the one-year reservation.
