# AWS vs Azure: A Comparative Study of Databricks Lakehouse Architecture

## 1. Objective

This document compares the architecture of Databricks Lakehouse environments on AWS and Azure.

The purpose is not simply to compare cloud services, but to understand how cloud-specific characteristics influence data platform design.

The comparison focuses on three architectural areas:

- **Storage:** How data is organized and stored.
- **Identity:** How Databricks authenticates to cloud resources and how access is controlled.
- **Workspace and Network:** Where Databricks workloads run and how they connect to cloud resources.

By examining these differences, this project aims to develop transferable cloud architecture skills and the ability to make informed design decisions across cloud platforms.

The central idea is:

**Same platform, different cloud architectures.**

Databricks provides a common analytics experience, but its underlying cloud integration differs between AWS and Azure.

## 2. Architecture Overview

| Architecture Area | Azure × Databricks | AWS × Databricks |
|---|---|---|
| Cloud Platform | Microsoft Azure | Amazon Web Services |
| Data Storage | Azure Data Lake Storage Gen2 (ADLS Gen2) | Amazon S3 |
| Identity Platform | Microsoft Entra ID | AWS IAM |
| Workload Identity | Managed Identity | IAM Role |
| Identity Integration | Access Connector for Azure Databricks | Cross-account IAM Role Assumption |
| Trust Configuration | Azure identity and role assignments | Trust Policy / External ID |
| Storage Permissions | Azure RBAC / ACL | IAM Policy / Bucket Policy |
| Data Governance | Databricks Unity Catalog | Databricks Unity Catalog |
| Virtual Network (Classic Compute) | VNet | VPC |
| Network Segmentation | Subnet / Network Security Group | Subnet / Security Group |
| Private Connectivity | Private Endpoint | VPC Endpoint / AWS PrivateLink |
| Infrastructure as Code | ARM / Bicep / Terraform | CloudFormation / Terraform |

*Note: The exact architecture depends on the workspace deployment model, compute type, region, and cloud-specific configuration. The components shown are conceptual counterparts, not necessarily direct equivalents.*

## 3. Key Architectural Differences

### 3.1 Storage: Where Should Data Be Stored?

Both AWS and Azure provide scalable cloud storage for data lakehouse architectures.

| Aspect | Azure | AWS |
|---|---|---|
| Storage Service | ADLS Gen2 | Amazon S3 |
| Main Storage Unit | Storage Account / Container | Bucket |
| Data Organization | Hierarchical directories | Object keys and prefixes |
| Access Management | Azure RBAC / ACL | IAM Policy / Bucket Policy |
| Databricks Integration | Unity Catalog Storage Credential | Unity Catalog Storage Credential |

**Azure: ADLS Gen2**

- Uses a Storage Account containing containers and directories.
- Supports a Hierarchical Namespace (HNS).
- Provides file-system-like directory operations.
- Supports access control through Azure RBAC and ACLs.

**AWS: Amazon S3**

- Uses buckets to store objects.
- Organizes objects through object keys and prefixes.
- General purpose buckets use a flat object structure rather than a native directory hierarchy.
- Provides access control through IAM policies and bucket policies.

**Architectural Consideration**

Although both services support data lakehouse workloads, their storage models are not identical.

ADLS Gen2 provides hierarchical namespace capabilities, while S3 uses object keys and prefixes to represent logical organization.

The choice of storage should consider existing data infrastructure, application requirements, access patterns, and operational practices.

### 3.2 Identity: Who Can Access the Data?

Identity management is another major architectural difference.

**Azure**

- Microsoft Entra ID provides the identity foundation.
- Managed Identity enables workloads to authenticate without managing credentials directly.
- Access Connector for Azure Databricks connects managed identities to Unity Catalog.
- Azure RBAC and ACLs control access to storage resources.

**AWS**

- AWS IAM manages identities, roles, and permissions.
- IAM Roles provide temporary credentials to workloads.
- Trust Policies define which principals can assume a role.
- External IDs can be used to strengthen cross-account role assumption.

In this project, a separate IAM Role is used for Unity Catalog storage access.

The configuration includes:

- IAM Role
- Trust Policy
- External ID
- Unity Catalog Storage Credential
- Unity Catalog External Location

**Architectural Consideration**

The two platforms provide different approaches to workload identity.

Azure commonly uses Managed Identity through an Access Connector, while AWS uses IAM Role assumption.

Understanding these differences is important when designing secure data access without embedding long-term credentials in application code or notebooks.

### 3.3 Workspace and Network: Where Does Data Processing Happen?

A Databricks workspace provides the environment for notebooks, jobs, and other analytics assets.

However, the underlying compute and network architecture depends on the cloud platform and deployment model.

**Workspace Architecture**

Both AWS Databricks and Azure Databricks use a control plane and a compute plane.

| Aspect | Azure Databricks | Databricks on AWS |
|---|---|---|
| Control Plane | Managed by Databricks | Managed by Databricks |
| Classic Compute Plane | Runs in the customer's Azure subscription | Runs in the customer's AWS account |
| Classic Network | Azure VNet | AWS VPC |
| Serverless Compute Plane | Managed by Databricks | Managed by Databricks |
| Workspace Region | Azure region | AWS region |

**Classic Compute**

For classic compute, the customer cloud environment provides the network in which compute resources run.

- Azure uses VNet, Subnets, and Network Security Groups.
- AWS uses VPC, Subnets, and Security Groups.

This means that network architecture, routing, and private connectivity must be considered in the context of the selected cloud platform.

**Serverless Compute**

Serverless compute is managed by Databricks rather than requiring customers to provision and manage the underlying compute resources in their own cloud accounts.

However, serverless does not eliminate network design considerations.

Connectivity to customer-managed resources, firewall rules, private connectivity, and outbound traffic controls still need to be considered.

In this project, Databricks Serverless compute was used to execute the S3 read/write test.

**Architectural Consideration**

The choice between classic and serverless compute affects the degree of infrastructure management and network control.

The appropriate choice depends on security requirements, connectivity needs, operational responsibilities, and cost.

Importantly, using Serverless compute does not necessarily mean that the workspace itself was deployed as a serverless workspace. These are separate deployment and compute concepts.

### 3.4 Unity Catalog: What Is Common Across Both Platforms?

Unity Catalog provides a consistent governance framework across Databricks environments.

It manages access to data assets through objects such as:

- Storage Credentials
- External Locations
- Catalogs
- Schemas
- Tables
- Volumes

However, Unity Catalog does not replace the underlying cloud identity and storage permission systems.

For example:

| Responsibility | Azure | AWS |
|---|---|---|
| Cloud Authentication | Managed Identity | IAM Role |
| Cloud Storage Permission | Azure RBAC / ACL | IAM Policy / Bucket Policy |
| Databricks Storage Credential | Azure Managed Identity | AWS IAM Role |
| Storage Path Registration | External Location | External Location |
| Databricks Data Governance | Unity Catalog | Unity Catalog |

**Key Principle**

Unity Catalog provides a common governance layer, while cloud-native identity and access management remain specific to each cloud platform.

This separation allows Databricks governance to remain consistent without assuming that the underlying cloud security models are identical.

## 4. AWS Implementation: Identity and Storage Access

The AWS environment in this project was configured to validate Databricks access to Amazon S3.

### 4.1 Databricks Infrastructure Role

A cross-account IAM Role was configured for Databricks infrastructure-related access.

Its trust relationship allows the Databricks AWS account to assume the role under the configured trust conditions.

This role is separate from the role used for Unity Catalog storage access.

### 4.2 Unity Catalog Storage Access Role

A separate IAM Role was configured for Unity Catalog to access Amazon S3.

The configuration includes:

- IAM Role
- Trust Policy
- External ID
- Unity Catalog Storage Credential
- Unity Catalog External Location

This separation distinguishes workspace infrastructure permissions from data storage access permissions.

### 4.3 S3 Security Configuration

The S3 bucket was configured with the following security settings:

- Block Public Access enabled
- ACLs disabled
- Bucket owner enforced
- Server-side encryption enabled (SSE-S3)
- Data organized into `raw/`, `processed/`, and `curated/` prefixes

The Databricks-to-S3 connection passed the Unity Catalog permission checks.

An end-to-end file write/read test was also successfully completed:

- Wrote `databricks_s3_test.txt` from Databricks Serverless to the S3 `raw/` prefix.
- Confirmed the file exists in the AWS S3 Console.
- Read the file back from Databricks.
- Verified the file contents in both Databricks and the S3 Console.

This validated the integration between Databricks Serverless, Unity Catalog, AWS IAM, and Amazon S3.

## 5. Architecture and Design Considerations

Cloud architecture decisions should consider more than service availability.

The choice of storage, workspace location, identity model, and network configuration affects the overall data platform design.

### 5.1 Storage Location

When choosing where to store data, consider:

- Existing data assets and applications.
- Data access patterns and processing requirements.
- Data residency and compliance requirements.
- Storage and data transfer costs.
- Existing operational capabilities.

Moving data to another cloud should not be treated as the default solution.

If existing data assets already serve business requirements, retaining them may reduce unnecessary migration effort, cost, and operational risk.

### 5.2 Workspace Location

The choice of Databricks workspace location should consider:

- Proximity to existing data sources.
- Data transfer latency and costs.
- Regional availability and data residency.
- Network connectivity and security requirements.
- Operational and governance requirements.

Keeping compute and storage in the same cloud region is often a practical starting point for reducing network complexity and transfer costs.

However, the best placement depends on the actual workload and organizational requirements.

### 5.3 Identity and Governance

Cloud-native identity management and Databricks governance have different responsibilities.

A secure architecture needs both:

- Cloud permissions to control access to the underlying storage and infrastructure.
- Unity Catalog permissions to govern access to data assets within Databricks.

These controls should be designed together rather than treated as alternatives.

### 5.4 Network and Operational Cost

Network isolation and private connectivity can improve security, but may introduce additional infrastructure and operational costs.

For this AWS lab, Serverless compute was used to avoid building a customer-managed VPC infrastructure during the initial learning phase.

A customer-managed VPC design is documented separately as a potential future enhancement.

The appropriate network design should balance security requirements, connectivity, operational complexity, and cost.

## 6. Current Implementation Status

| Area | Status |
|---|---|
| AWS Account and Budget Setup | Completed |
| S3 Bucket Configuration | Completed |
| IAM Cross-Account Role | Completed |
| Unity Catalog Storage Credential | Completed |
| Unity Catalog External Location | Completed |
| Permission Validation | Passed |
| Databricks Workspace (Tokyo) | Completed |
| Databricks Serverless Compute Test | Completed |
| Actual S3 File Write/Read Test | Completed |
| S3 File Verification in AWS Console | Completed |
| Customer-Managed VPC | Design documented; not implemented |
| Azure Architecture Comparison | Documented based on previous project experience and official documentation |

## 7. Key Takeaways

This comparison highlights several important principles for cloud data platform architecture.

### 7.1 A Common Analytics Platform Does Not Mean Identical Cloud Architecture

Databricks provides a consistent analytics experience across AWS and Azure.

However, storage, identity management, and networking are implemented differently depending on the underlying cloud platform.

Understanding these differences is essential when designing and operating multi-cloud data platforms.

### 7.2 Cloud-Native Identity and Data Governance Must Work Together

Unity Catalog provides a common governance framework, but access to cloud storage still depends on cloud-specific authentication and authorization.

A robust architecture needs to account for both layers.

### 7.3 Data and Compute Placement Should Reflect Existing Infrastructure

The choice of cloud should not be based solely on platform preference.

Existing data assets, application dependencies, security requirements, regional considerations, and operational costs all influence where data should be stored and where analytics workloads should run.

### 7.4 Architecture Is About Making Informed Trade-offs

There is no universal configuration that fits every organization.

The role of a data architect is to understand the available technologies, evaluate their constraints, and select an architecture that aligns with business and operational requirements.

## 8. Future Improvements

Potential areas for further investigation include:

- Comparing AWS and Azure network architectures in greater detail.
- Reviewing IAM policies and identifying opportunities to improve least-privilege access.
- Evaluating private connectivity options for both platforms.
- Comparing operational costs under equivalent workloads.
- Exploring customer-managed VPC deployment and its operational trade-offs.
- Investigating cross-cloud data access patterns and their network and cost implications.

---

## References

### Databricks Architecture

- [Databricks on AWS: High-Level Architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture)
- [Azure Databricks: High-Level Architecture](https://learn.microsoft.com/en-us/azure/databricks/getting-started/overview)
- [Databricks on AWS: Network Reference Architecture](https://docs.databricks.com/aws/en/security/network/deployment-architecture)
- [Azure Databricks: Network Reference Architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture)

### Storage and Identity

- [Amazon S3: Naming Objects and Object Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html)
- [Azure Data Lake Storage: Hierarchical Namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-namespace)
- [Databricks on AWS: Connect to an S3 External Location](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/s3)
- [Azure Databricks: Connect to ADLS Gen2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/storage-credentials)

---

*This document is based on hands-on AWS implementation, previous Azure Databricks project experience, and official cloud platform documentation. Implemented configurations, comparative analysis, and proposed designs are distinguished to make the architecture and its current maturity transparent.*
