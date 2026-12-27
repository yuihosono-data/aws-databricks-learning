# 02. IAM Role Configuration

## 1. Objective

Create an IAM role that allows Databricks to access and manage AWS resources required for the workspace infrastructure.

## 2. Configuration

| Item | Value |
|---|---|
| IAM Role Name | `databricks-cross-account-role` |
| Databricks AWS Account ID | `414351767826` |
| Target AWS Region | `ap-northeast-1` (Tokyo) |
| VPC Configuration | Customer-managed VPC (planned) |

## 3. Trust Policy

The trust relationship allows Databricks to assume the IAM role.

- Principal: `arn:aws:iam::414351767826:root`
- External ID: Databricks Account ID
- MFA requirement: Disabled

The External ID must match the Databricks Account ID.

## 4. Permission Policy

### Policy Details

| Item | Value |
|---|---|
| Policy Name | `Databricks-CustomerManagedVPC` |
| Policy Type | Customer inline |
| Status | Created and attached to the IAM role |
| Configuration | Customer-managed VPC with default restrictions |

### Purpose

This policy grants the EC2 and related IAM permissions required by Databricks to manage compute infrastructure in a customer-managed VPC.

The policy was created based on the standard Databricks AWS permissions for customer-managed VPC deployments.

**Note:** The policy has been created and attached. Its suitability will be re-evaluated if the network architecture or deployment restrictions change.

## 5. Security Considerations

- Do not commit AWS Account IDs, Databricks Account IDs, IAM Role ARNs, or External IDs to the public repository.
- Never store access keys, secrets, or credentials in GitHub.
- Use the minimum permissions required for the selected deployment architecture.
- Review IAM permissions before production use.

## 6. Cost Considerations

- IAM Role and IAM Policy creation do not normally incur AWS charges.
- No chargeable network or compute resources have been created as part of this IAM setup.
- NAT Gateway, EC2, Databricks compute, and other billable resources will be evaluated before provisioning.

## 7. Progress

- [x] Create IAM Role
- [x] Configure Trust Policy
- [x] Create and attach Customer-managed VPC permission policy
- [ ] Validate network architecture
- [ ] Create VPC and networking resources
- [ ] Configure Databricks credential configuration

## 8. References

- [Databricks: Create a workspace using the AWS account console](https://docs.databricks.com/aws/en/admin/workspace/create-uc-workspace)
- [AWS IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
