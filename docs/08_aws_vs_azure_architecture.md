# AWS vs Azure: A Comparative Study of Databricks Lakehouse Architecture

## 1. Objective

This document compares the architecture of Databricks Lakehouse environments deployed on AWS and Azure.

The purpose is not simply to compare cloud services, but to understand how cloud-specific identity management, storage access, networking, and governance influence the overall data platform architecture.

By examining both environments, this project aims to develop transferable multi-cloud architecture skills.

## 2. Architecture Overview

| Architecture Area | Azure × Databricks | AWS × Databricks |
|---|---|---|
| Cloud Platform | Microsoft Azure | Amazon Web Services |
| Data Storage | Azure Data Lake Storage Gen2 (ADLS Gen2) | Amazon S3 |
| Identity Management | Microsoft Entra ID | AWS IAM |
| Workload Identity | Managed Identity / Access Connector | IAM Role |
| Cross-Account Access | Azure identity and role assignments | IAM Role Assumption |
| Trust Configuration | Azure RBAC and identity configuration | Trust Policy / External ID |
| Storage Permissions | Azure RBAC / ACL | IAM Policy / Bucket Policy |
| Data Governance | Databricks Unity Catalog | Databricks Unity Catalog |
| Network | Virtual Network (VNet) | Virtual Private Cloud (VPC) |
| Network Segmentation | Subnet / Network Security Group | Subnet / Security Group |
| Private Connectivity | Private Endpoint | VPC Endpoint |
| Infrastructure as Code | ARM / Bicep / Terraform | CloudFormation / Terraform |

*Note: The exact implementation depends on the Databricks deployment model and cloud-specific configuration.*

## 3. Key Architectural Differences

### 3.1 Identity and Access Management

Identity management is one of the key areas where the cloud platforms have different implementation models.

**Azure**
- Uses Microsoft Entra ID as its identity foundation.
- Supports Managed Identity for workload authentication.
- Uses Azure RBAC and ACLs to manage access to resources.

**AWS**
- Uses AWS IAM to manage identities, roles, and permissions.
- Uses IAM Roles to grant temporary credentials to workloads.
- Uses Trust Policies to define which principals can assume a role.
- Can use External IDs to help secure cross-account role assumption.

In the AWS × Databricks environment, IAM Role-based access is used to connect Databricks with Amazon S3.

### 3.2 Storage Access Architecture

Both platforms provide cloud object storage for the Databricks Lakehouse.

| Aspect | Azure | AWS |
|---|---|---|
| Storage Service | ADLS Gen2 | Amazon S3 |
| Access Configuration | Identity and storage permissions | IAM Role and S3 permissions |
| Databricks Integration | Unity Catalog Storage Credential | Unity Catalog Storage Credential |
| Data Organization | Containers and directories | Buckets and prefixes |

Unity Catalog provides a common governance layer across both environments, while the underlying cloud authentication and storage permission models differ.

### 3.3 Network Architecture

Both platforms support network isolation and private connectivity, but use different infrastructure components.

| Aspect | Azure | AWS |
|---|---|---|
| Virtual Network | VNet | VPC |
| Network Segmentation | Subnet | Subnet |
| Traffic Control | Network Security Group | Security Group / Network ACL |
| Private Service Access | Private Endpoint | VPC Endpoint |
| Internet Connectivity | NAT Gateway | NAT Gateway |

Network architecture should be designed according to security requirements, connectivity needs, and operational costs.

## 4. AWS Implementation: Identity and Storage Access

The AWS environment in this project uses separate IAM roles for different purposes.

### 4.1 Databricks Infrastructure Role

The cross-account IAM role is used for Databricks infrastructure-related access.

Its trust relationship is configured to allow the Databricks AWS account to assume the role under the configured trust conditions.

### 4.2 Unity Catalog Storage Access Role

A separate IAM role is used by Unity Catalog to access Amazon S3.

The configuration includes:
- IAM Role
- Trust Policy
- External ID
- Unity Catalog Storage Credential
- Unity Catalog External Location

This separation helps distinguish infrastructure-level permissions from data storage access permissions.

### 4.3 S3 Security Configuration

The S3 bucket is configured with the following security settings:

- Block Public Access enabled
- ACLs disabled
- Bucket owner enforced
- Server-side encryption enabled (SSE-S3)
- Data organized into `raw/`, `processed/`, and `curated/` prefixes

The Databricks-to-S3 connection passed all Unity Catalog permission checks.

An end-to-end file write/read test was also successfully completed:

- Wrote `databricks_s3_test.txt` from Databricks Serverless to the S3 `raw/` prefix.
- Confirmed the file exists in the AWS S3 Console.
- Read the file back from Databricks.
- Verified the file contents in both Databricks and the S3 Console.

## 5. Architecture and Cost Considerations

Cloud architecture decisions should consider not only functionality and security, but also operational cost.

| Consideration | Azure | AWS |
|---|---|---|
| Object Storage Cost | ADLS Gen2 storage and operations | S3 storage and requests |
| Network Cost | Data transfer and networking resources | Data transfer, NAT Gateway, and networking resources |
| Compute Cost | Databricks compute usage | Databricks compute usage |
| Identity Management | Managed identity and RBAC configuration | IAM roles and policy configuration |

For this AWS lab, Databricks Serverless is used to avoid building a customer-managed VPC infrastructure during the initial learning phase.

A customer-managed VPC design is documented separately as a potential future enhancement.

## 6. Current Implementation Status

| Area | Status |
|---|---|
| AWS Account and Budget Setup | Completed |
| S3 Bucket Configuration | Completed |
| IAM Cross-Account Role | Completed |
| Unity Catalog Storage Credential | Completed |
| Unity Catalog External Location | Completed |
| Permission Validation | Passed |
| Databricks Serverless Workspace (Tokyo) | Completed |
| Actual S3 File Write/Read Test | Completed |
| S3 File Verification in AWS Console | Completed |
| Customer-Managed VPC | Design documented; not implemented |

## 7. Key Takeaways

The comparison highlights three important architectural principles:

1. **Cloud-specific identity design matters.**  
   The same Databricks platform can require different identity and permission configurations depending on the underlying cloud.

2. **Governance and cloud permissions have different responsibilities.**  
   Unity Catalog provides a consistent data governance layer, while cloud IAM and storage permissions control access to the underlying infrastructure and storage.

3. **Architecture requires balancing security, operability, and cost.**  
   Network isolation, identity configuration, and compute choices should be evaluated together rather than independently.

## 8. Future Improvements

Potential areas for further investigation include:

- Comparing Azure and AWS network architectures in more detail.
- Reviewing IAM policies and identifying opportunities to improve least-privilege access.
- Evaluating private connectivity options.
- Comparing operational costs under equivalent workloads.
- Exploring customer-managed VPC deployment and its operational trade-offs.

---

*This document is based on hands-on Azure and AWS Databricks projects. Implemented configurations and proposed designs are distinguished to make the architecture and its current maturity transparent.*
