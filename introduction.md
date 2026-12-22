# Data Engineering on AWS - Course Notes

## Introduction

Welcome to the **Data Engineering on AWS** course.

Data Engineering on AWS involves designing, building, and managing scalable data pipelines and storage solutions using AWS services. It focuses on transforming raw data into actionable insights, enabling organizations to make efficient, data-driven decisions.

By the end of this course, you will have the knowledge and practical skills required to build, automate, secure, monitor, and optimize modern data engineering solutions on AWS.

---

# Learning Objectives

After completing this course, you will be able to:

- Perform data ingestion using AWS services.
- Transform and process data at scale.
- Build and orchestrate data pipelines.
- Apply programming and infrastructure automation concepts.
- Select the appropriate data storage solutions.
- Manage metadata and data catalogs.
- Design data models and schema evolution strategies.
- Automate data processing workflows.
- Analyze and visualize data.
- Monitor and maintain data pipelines.
- Ensure data quality.
- Implement authentication and authorization mechanisms.
- Secure data using encryption and masking techniques.
- Implement logging, auditing, privacy, and governance controls.
- Use additional AWS tools that support data engineering workloads.

---

# 1. Perform Data Ingestion

## Services Covered

### Amazon Kinesis
- Real-time data streaming service.
- Collects and processes streaming data.

### Event Triggers
- Trigger workflows based on system events.
- Commonly used with:
  - AWS Lambda
  - EventBridge
  - S3 Events

### Schedulers
- Automate recurring tasks.
- Services:
  - Amazon EventBridge Scheduler
  - CloudWatch Events

### Key Learning Outcomes
- Real-time ingestion patterns.
- Batch ingestion patterns.
- Event-driven architectures.
- Scheduling automated workflows.

---

# 2. Transform and Process Data

## Amazon EKS (Elastic Kubernetes Service)
- Managed Kubernetes service.
- Run containerized data workloads.

## Amazon ECS (Elastic Container Service)
- Fully managed container orchestration service.
- Simpler alternative to Kubernetes.

## Apache Flink
- Stream processing framework.
- Real-time analytics and event processing.

## Amazon MSK (Managed Streaming for Apache Kafka)
- Fully managed Kafka service.
- Build high-throughput streaming pipelines.

### Key Learning Outcomes
- Data transformation strategies.
- Stream processing.
- Containerized processing architectures.
- Distributed data processing.

---

# 3. Orchestrate Data Pipelines

## AWS Step Functions
- Workflow orchestration service.
- Coordinate AWS services through state machines.

### Other Orchestration Tools
- EventBridge
- Lambda
- Glue Workflows

### Key Learning Outcomes
- Workflow automation.
- Error handling.
- Retry mechanisms.
- Pipeline monitoring.

---

# 4. Programming Concepts

## AWS Access Keys
- Programmatic authentication.

## AWS CLI
- Command-line management of AWS resources.

## AWS SDKs
- Build applications that interact with AWS services.

## Amazon EC2
- Virtual servers in AWS.

## SQL Queries and Optimization
- Query performance tuning.
- Data retrieval best practices.

## Infrastructure as Code (IaC)
- Provision infrastructure through code.
- Common tools:
  - AWS CloudFormation
  - AWS CDK
  - Terraform

### Key Learning Outcomes
- Automation fundamentals.
- Infrastructure management.
- Programmatic AWS interaction.

---

# 5. Choose the Right Data Store

## Amazon S3
- Object storage.
- Foundation of many data lakes.

## Amazon DynamoDB
- NoSQL key-value database.
- High-performance applications.

## Amazon DocumentDB
- Document database compatible with MongoDB.

## Amazon Neptune
- Graph database service.

### Additional AWS Data Stores
- Amazon RDS
- Amazon Aurora
- Amazon Redshift
- Amazon ElastiCache

### Key Learning Outcomes
- Selecting storage based on workload requirements.
- Understanding relational, NoSQL, document, graph, and analytical databases.

---

# 6. Understand Data Cataloging Systems

## AWS Glue Data Catalog
- Central metadata repository.
- Stores table definitions and schemas.

## AWS Glue Crawlers
- Automatically discover data.
- Populate metadata catalogs.

### Key Learning Outcomes
- Metadata management.
- Data discovery.
- Schema management.

---

# 7. Manage the Data Lifecycle

## Lifecycle Management
- Automate aging and movement of data.

## Amazon S3 Storage Classes

### Frequently Accessed
- S3 Standard

### Infrequently Accessed
- S3 Standard-IA

### Archival Storage
- S3 Glacier Instant Retrieval
- S3 Glacier Flexible Retrieval
- S3 Glacier Deep Archive

## Data Lake Formation
- Build secure and governed data lakes.

### Key Learning Outcomes
- Cost optimization.
- Data retention policies.
- Data lifecycle automation.

---

# 8. Design Data Models and Schema Evolution

## Amazon Redshift
- Data warehouse modeling.
- Star schemas.
- Snowflake schemas.

## DynamoDB Data Modeling
- Partition keys.
- Sort keys.
- Access-pattern based design.

## Schema Evolution
- Handle changing data structures over time.

### Key Learning Outcomes
- Warehouse design.
- NoSQL modeling.
- Schema management strategies.

---

# 9. Automate Data Processing

## AWS Lambda
- Serverless execution environment.
- Event-driven processing.

## AWS Batch
- Run batch computing workloads at scale.

### Key Learning Outcomes
- Serverless automation.
- Batch processing architectures.
- Workflow integration.

---

# 10. Analyze Data

## Amazon EMR (Elastic MapReduce)
- Big data processing platform.

## Kinesis Analytics
- Real-time stream analytics.

## Amazon Athena
- Serverless SQL querying of S3 data.

## Amazon Redshift
- Enterprise data warehouse.

## Amazon QuickSight
- Business intelligence and dashboards.

### Key Learning Outcomes
- Data analytics.
- Business intelligence.
- Visualization techniques.
- Big data processing.

---

# 11. Maintain and Monitor Data Pipelines

## Amazon CloudWatch
- Monitoring and alerting platform.

## AWS CloudTrail
- Records API activity and account actions.

## AWS Systems Manager
- Operational management service.

### Key Learning Outcomes
- Monitoring pipeline health.
- Observability.
- Operational troubleshooting.

---

# 12. Ensure Data Quality

## AWS Glue DataBrew
- Visual data preparation.
- Data cleansing and validation.

### Key Learning Outcomes
- Data profiling.
- Data validation.
- Data quality monitoring.

---

# 13. Apply Authentication Mechanisms

## VPC Security Groups
- Control inbound and outbound traffic.

## AWS IAM
- Identity and access management.

## AWS Secrets Manager
- Secure storage of secrets and credentials.

### Key Learning Outcomes
- Authentication best practices.
- Secure access management.

---

# 14. Apply Authorization Mechanisms

## IAM Policies
- Define permissions.

## IAM Roles
- Temporary credential access.

## Amazon API Gateway
- API management and authorization.

### Key Learning Outcomes
- Role-based access control (RBAC).
- Least privilege principles.
- API security.

---

# 15. Ensure Data Encryption and Masking

## AWS Key Management Service (KMS)
- Encryption key management.

## Amazon Macie
- Discover and protect sensitive data.

### Key Learning Outcomes
- Data encryption.
- Sensitive data detection.
- Compliance support.

---

# 16. Prepare Logs for Auditing

## AWS CloudTrail
- Audit AWS API activity.

## CloudWatch Logs
- Store and analyze application logs.

### Key Learning Outcomes
- Audit readiness.
- Regulatory compliance.
- Operational visibility.

---

# 17. Understand Data Privacy and Governance

## Core Concepts
- Data privacy principles.
- Data governance frameworks.

## AWS Services

### Amazon VPC
- Network isolation.

### Subnets
- Network segmentation.

### Amazon Route 53
- DNS management.

### Amazon CloudFront
- Secure content delivery.

### Key Learning Outcomes
- Secure architecture.
- Governance controls.
- Privacy compliance.

---

# 18. Additional AWS Tools for Data Engineers

## Amazon Managed Grafana
- Monitoring dashboards and visualization.

## AWS Systems Manager
- Operations and management.

## AWS Well-Architected Tool
- Architecture reviews and recommendations.

## AWS Developer Tools
- CI/CD and development automation.
  - CodeCommit
  - CodeBuild
  - CodeDeploy
  - CodePipeline

### Key Learning Outcomes
- Operational excellence.
- CI/CD implementation.
- Architecture optimization.

---

# Course Summary

This course covers the complete lifecycle of data engineering on AWS:

1. Data Ingestion
2. Data Transformation & Processing
3. Pipeline Orchestration
4. Programming & Automation
5. Data Storage
6. Metadata & Cataloging
7. Lifecycle Management
8. Data Modeling
9. Automated Processing
10. Analytics & Visualization
11. Monitoring & Operations
12. Data Quality
13. Authentication
14. Authorization
15. Encryption & Masking
16. Auditing & Logging
17. Privacy & Governance
18. AWS Ecosystem Tools

---

# Quick AWS Data Engineering Architecture Flow

```text
Data Sources
     │
     ▼
Kinesis / EventBridge / MSK
     │
     ▼
Lambda / Flink / ECS / EKS
     │
     ▼
S3 Data Lake / DynamoDB / DocumentDB
     │
     ▼
Glue Catalog + Crawlers
     │
     ▼
Athena / EMR / Redshift
     │
     ▼
QuickSight Dashboards
     │
     ▼
Monitoring & Security
(CloudWatch, CloudTrail, IAM, KMS, Macie)
```

---

## Final Goal

By the end of this course, you will be equipped with the knowledge and hands-on skills to design, build, secure, automate, monitor, and optimize end-to-end data engineering solutions on AWS.