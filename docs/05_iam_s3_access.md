# 05. IAM Role for S3 Access

## 1. Objective

Design IAM permissions that allow Databricks to access an Amazon S3 bucket securely.

The goal is to understand AWS IAM roles and policies for cross-service access.

## 2. Target Resources

| Resource | Configuration |
|---|---|
| AWS Region | `ap-northeast-1` (Tokyo) |
| S3 Bucket | `visidea-databricks-lab` (prefix only) |
| Required Access | Read and write |
| Public Access | Disabled |

## 3. IAM Design

The following components will be considered:

- IAM Role
- Trust Policy
- Permission Policy
- S3 Bucket Policy (if required)

### Trust Policy

Defines which principal is allowed to assume the IAM Role.

### Permission Policy

Defines which AWS actions are allowed after the role is assumed.

## 4. Security Principles

- Grant only the minimum permissions required.
- Avoid public access.
- Restrict access to the intended S3 bucket.
- Do not store credentials or secret values in GitHub.
- Prefer temporary credentials over long-term access keys.

## 5. Implementation Status

| Item | Status |
|---|---|
| IAM architecture review | Pending |
| IAM Role design | Pending |
| Trust Policy design | Pending |
| S3 Permission Policy | Pending |
| Databricks integration | Pending |
| S3 read/write test | Pending |

## 6. Notes

The existing `databricks-cross-account-role` was created for the Databricks customer-managed VPC integration.

It should not automatically be treated as the IAM role for S3 data access.

The appropriate authentication method must be confirmed based on the target Databricks Workspace type and storage configuration.
