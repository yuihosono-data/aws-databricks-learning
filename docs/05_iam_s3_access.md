# 05. IAM Configuration for Databricks S3 Access

## 1. Objective

Configure secure access from Databricks to the Amazon S3 bucket using AWS IAM and Unity Catalog.

Target environment:

- AWS Region: ap-northeast-1 (Tokyo)
- Databricks Workspace: visidea-databricks-tokyo
- S3 bucket: visidea-databricks-lab (bucket name prefix)
- Access: Read and write

## 2. Architecture Overview

Databricks accesses Amazon S3 through Unity Catalog.

Components:

1. AWS IAM Role
2. IAM Trust Policy
3. IAM Permission Policy
4. Databricks Storage Credential
5. Databricks External Location

The IAM Role for S3 data access is separate from the existing customer-managed VPC role.

## 3. Existing IAM Role

An IAM Role named `databricks-cross-account-role` was previously created.

Purpose:
- Customer-managed VPC infrastructure for Databricks Classic compute.

Important:
- This role is not intended for S3 data access.
- Its permissions are not reused for this integration.
- A separate least-privilege IAM Role is used for S3 access.

## 4. Authentication Approach

Databricks Unity Catalog automated setup was selected.

The automated setup creates the required AWS IAM resources and configures the Databricks integration.

The target External Location:

| Item | Value |
|---|---|
| External Location name | `visidea_s3_tokyo` |
| S3 path | `s3://<actual-bucket-name>/` |
| AWS Region | ap-northeast-1 |

## 5. AWS IAM Setup

### 5.1 Temporary AWS Access

Databricks requested temporary access to the AWS account.

| Item | Value |
|---|---|
| Requestor | Databricks AWS account |
| Requested access duration | 60 minutes |
| Purpose | Create and configure the S3 access IAM Role |
| Approval | Granted |

The requested permissions were restricted to the specified IAM Role and included a required permissions boundary.

The temporary access authorization is separate from the persistent IAM Role used for subsequent S3 access.

### 5.2 IAM Storage Role

The automated setup created an IAM Storage Role.

Role name:

`databricks-uc-7474653010551792-visidea_s3_tokyo`

Purpose:
- Allow Databricks to access the target S3 bucket through Unity Catalog.

The role is separate from `databricks-cross-account-role`.

### 5.3 Security Considerations

- Follow the principle of least privilege.
- Block all public access to the S3 bucket.
- Grant access only to the required bucket and prefixes.
- Do not store AWS credentials or sensitive account information in GitHub.
- Prefer temporary credentials through IAM roles.
- Keep infrastructure permissions separate from data access permissions.

## 6. Implementation Status

| Task | Status |
|---|---|
| S3 bucket creation | Completed |
| IAM access design | Completed |
| Automated setup selected | Completed |
| Temporary AWS access approval | Completed |
| IAM Storage Role creation | Completed |
| External Location creation | Pending |
| Storage Credential verification | Pending |
| S3 read/write validation | Pending |

## 7. Current Status

The AWS IAM Storage Role has been created.

During the IAM console refresh, the role briefly appeared twice in the list. After refreshing, only one entry remained.

The Databricks External Location currently displays:

`Pending location`

The integration has not yet been validated.

No S3 read/write tests have been performed.

## 8. Next Steps

1. Resume the External Location setup.
2. Check the IAM Role configuration and permissions.
3. Verify the Storage Credential.
4. Confirm that the External Location becomes active.
5. Test reading and writing data in S3.
6. Update the implementation status after validation.

## 9. Cost Considerations

- IAM Role creation and maintenance do not normally incur direct AWS charges.
- S3 storage and requests may incur charges.
- Databricks Serverless compute is charged based on usage.
- Avoid unnecessary Notebook sessions and Job executions.

