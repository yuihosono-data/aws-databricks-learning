# 05. IAM Configuration for Databricks S3 Access

## 1. Objective

Configure secure access from Databricks to the Amazon S3 bucket using AWS IAM and Unity Catalog.

Target environment:

- AWS Region: ap-northeast-1 (Tokyo)
- Databricks Workspace: visidea-databricks-tokyo
- S3 bucket: visidea-databricks-lab (bucket name prefix)
- Access: Read and write

## 2. Architecture Overview

Databricks will access Amazon S3 through Unity Catalog.

Planned components:

1. AWS IAM Role
2. IAM Trust Policy
3. IAM Permission Policy
4. Databricks Storage Credential
5. Databricks External Location

The IAM Role for S3 data access will be separate from the existing customer-managed VPC role.

## 3. Existing IAM Role

An IAM Role named `databricks-cross-account-role` has already been created.

Purpose:
- Customer-managed VPC infrastructure for Databricks Classic compute.

Important:
- This role is not intended for S3 data access.
- Its permissions must not be reused automatically for this integration.
- A separate least-privilege IAM Role will be configured for S3 access.

## 4. Security Principles

- Follow the principle of least privilege.
- Block all public access to the S3 bucket.
- Grant access only to the required bucket and prefixes.
- Do not store AWS credentials or sensitive account information in GitHub.
- Prefer temporary credentials through IAM roles.
- Keep infrastructure permissions separate from data access permissions.

## 5. Authentication Approach

Preferred approach:

Use the Unity Catalog IAM Role integration for the Tokyo Serverless Workspace.

The exact trust relationship and permission policy will be determined based on the Databricks setup flow and the authentication method supported by the workspace.

Automated setup will be evaluated before manually creating IAM resources.

## 6. Implementation Status

| Task | Status |
|---|---|
| S3 bucket creation | Completed |
| IAM access design | Completed |
| Authentication method verification | Pending |
| IAM Role creation | Pending |
| IAM Trust Policy | Pending |
| IAM Permission Policy | Pending |
| Storage Credential | Pending |
| External Location | Pending |
| S3 read/write validation | Pending |

## 7. Next Steps

1. Open the External Locations setup in Databricks.
2. Check whether automated setup is available.
3. Review the required AWS IAM permissions.
4. Configure the IAM Role.
5. Create the Storage Credential.
6. Create the External Location.
7. Validate read and write access to S3.
