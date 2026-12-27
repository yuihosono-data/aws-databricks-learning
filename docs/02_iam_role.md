# 02. IAM Role Configuration

## 1. Overview
An IAM Role is an identity in AWS that provides temporary permissions to users, applications, or external services.
In this project, an IAM Role is used to establish a secure cross-account relationship between AWS and Databricks.
Databricks assumes this role to provision compute resources in the AWS account.

## 2. Why Does Databricks Need an IAM Role?
Databricks runs its control plane separately from the customer's AWS account.
However, Databricks needs permission to create and manage AWS resources required for the workspace.
The cross-account IAM Role allows Databricks to perform authorized operations in the AWS account without storing long-term AWS access keys.

## 3. Cross-Account Access
The relationship is as follows:
- AWS Account: Owns and manages AWS resources.
- Databricks Account: Manages the Databricks account and workspaces.
- IAM Role: Defines the permissions Databricks can assume.
- Trust Policy: Defines who is allowed to assume the role.
- Permission Policy: Defines what actions the role is allowed to perform.

### Authentication Flow
1. Databricks requests access to the IAM Role.
2. AWS validates the trust relationship.
3. AWS checks the External ID condition.
4. AWS grants temporary credentials.
5. Databricks performs permitted operations.

## 4. Trust Policy and External ID
The Trust Policy establishes the cross-account trust relationship.

Two important values are required:

| Item | Description |
|---|---|
| Trusted AWS Account ID | Databricks AWS account ID specified in the official documentation |
| External ID | Databricks Account ID |

**Important:** These are two different account IDs.

The External ID helps prevent the confused deputy problem by ensuring that the role is assumed in the expected context.
Do not confuse the Databricks Account ID with the AWS Account ID.

## 5. Permission Policy
The Permission Policy defines which AWS actions Databricks can perform.
For example, permissions may be required to:
- Create and manage EC2 resources.
- Configure networking resources.
- Manage resources required for Databricks compute.

The required permissions depend on the VPC deployment type.
The policy must follow the official Databricks documentation.

## 6. Azure Databricks Comparison

| Concept | Azure | AWS |
|---|---|---|
| Cloud identity / access mechanism | Managed Identity | IAM Role |
| Databricks integration | Access Connector for Azure Databricks | Cross-account IAM Role |
| Permission management | Azure RBAC | IAM Permission Policy |
| Trust relationship | Azure identity configuration | IAM Trust Policy |

These services are not exact equivalents, but they serve related purposes in establishing secure access to cloud resources.

## 7. Implementation Plan

The following steps will be performed:
1. Locate the Databricks Account ID.
2. Open the AWS IAM Console.
3. Create a cross-account IAM Role.
4. Configure the Trust Policy.
5. Attach the appropriate Permission Policy.
6. Copy the IAM Role ARN.
7. Register the role in the Databricks Account Console as a credential configuration.

## 8. Security Considerations
- Do not store AWS access keys or secret keys in GitHub.
- Do not publish account-specific identifiers or role ARNs in a public repository.
- Do not publish the External ID.
- Follow the principle of least privilege.
- Review the Trust Policy and Permission Policy before deployment.

## 9. References
- [Databricks: Create a workspace with manual AWS configurations](https://docs.databricks.com/aws/en/admin/workspace/create-uc-workspace)
- [Databricks: Create a workspace with automated AWS configurations](https://docs.databricks.com/aws/en/admin/workspace/create-workspace)

## 10. Notes
Implementation status: Not started.

The IAM Role will be created after reviewing the required Trust Policy and Permission Policy.
