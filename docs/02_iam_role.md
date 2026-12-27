# 02. IAM Role Configuration

## 1. Overview

This document describes the creation of an AWS IAM Role that allows Databricks to access AWS resources.

The IAM Role is configured using cross-account access with an External ID.

## 2. Architecture

Databricks accesses AWS resources through an IAM Role.

- AWS Account: Customer AWS account
- Databricks AWS Account ID: `414351767826`
- IAM Role Name: `databricks-cross-account-role`
- AWS Region: `ap-northeast-1` (Tokyo)
- Authentication: Cross-account IAM Role
- External ID: Databricks Account ID

## 3. Why IAM Role Is Required

Databricks needs permission to access AWS resources such as S3.

Cross-account IAM Role access allows Databricks to assume a role in the customer's AWS account without sharing long-term AWS credentials.

The configuration consists of two policies:

- **Trust Policy**: Defines who can assume the IAM Role.
- **Permission Policy**: Defines which AWS resources and actions the role can access.

## 4. Trust Policy Configuration

### 4.1 Trusted Entity

Configure the following settings when creating the IAM Role:

| Setting | Value |
|---|---|
| Trusted entity type | AWS account |
| AWS account | Another AWS account |
| Account ID | `414351767826` |
| Require external ID | Enabled |
| External ID | Databricks Account ID |
| Require MFA | Disabled |

Note: `414351767826` is the Databricks AWS account ID, not the customer's AWS account ID.

### 4.2 Trust Relationship

The trust policy allows the Databricks AWS account to assume the IAM Role.

The Principal must be:

`arn:aws:iam::414351767826:root`

The condition uses `sts:ExternalId` to verify the Databricks Account ID.

Do not commit the actual External ID or other account-specific identifiers to this repository.

## 5. IAM Role Creation

### 5.1 Role Information

| Item | Value |
|---|---|
| Role name | `databricks-cross-account-role` |
| Trusted entity | AWS account |
| Permissions at creation | None |
| Creation status | Completed |

### 5.2 Permission Policy

No permission policy was attached during initial role creation.

The permission policy will be configured after deciding the Databricks network deployment type.

Avoid attaching broad policies such as `AdministratorAccess`.

## 6. Network Design Considerations

The deployment approach is being evaluated.

The current learning objective is to simulate a practical AWS Databricks environment, including:

- VPC
- Subnets
- Route Tables
- Security Groups
- S3
- IAM

Customer-managed VPC is being considered to gain hands-on experience with AWS networking.

The final decision must also consider the monthly cost target.

## 7. Cost Considerations

The target monthly cost for this learning environment is approximately JPY 3,000.

Resources requiring particular attention:

- NAT Gateway
- Databricks Workspace and Compute
- Public IPv4 addresses
- S3 storage and requests

Avoid keeping chargeable resources running when they are not needed.

## 8. Implementation Checklist

- [x] Log in to AWS Console
- [x] Confirm AWS Billing
- [x] Create monthly AWS Budget (USD 10)
- [x] Log in to Databricks Account Console (AWS)
- [x] Create IAM Role
- [x] Configure the Databricks AWS account as the trusted principal
- [ ] Save and verify the corrected Trust Policy
- [ ] Create and attach the required Permission Policy
- [ ] Register the IAM Role in Databricks as a Credential Configuration
- [ ] Configure S3 Storage
- [ ] Configure VPC and networking
- [ ] Create Databricks Workspace

## 9. References

- [Databricks: Create a Unity Catalog-enabled workspace](https://docs.databricks.com/aws/en/admin/workspace/create-uc-workspace)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

## 10. Security Notes

- Do not commit AWS account IDs, Databricks Account IDs, External IDs, or IAM Role ARNs.
- Never commit access keys, secret keys, or other credentials.
- Use least-privilege IAM permissions.
- Review AWS Billing after creating chargeable resources.
