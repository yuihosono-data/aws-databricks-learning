# 05. IAM and S3 Access Configuration

## 1. Objective

Configure secure access from Azure/AWS Databricks Unity Catalog to an Amazon S3 bucket.

The objective is to allow Databricks to access S3 through Unity Catalog External Locations using an AWS IAM Role.

### Target Configuration

| Item | Value |
|---|---|
| Cloud Provider | AWS |
| AWS Region | ap-northeast-1 (Tokyo) |
| Storage Service | Amazon S3 |
| Storage Type | General Purpose Bucket |
| Access Method | Unity Catalog External Location |
| Authentication | AWS IAM Role |
| Access Level | Read / Write |

---

## 2. S3 Bucket

An S3 bucket was created in the Tokyo region.

### Bucket Configuration

| Item | Value |
|---|---|
| Bucket Name Prefix | `visidea-databricks-lab` |
| Region | ap-northeast-1 |
| Bucket Type | General purpose |
| Namespace | Account Regional namespace |
| Object Ownership | Bucket owner enforced |
| Block Public Access | Enabled |
| Versioning | Disabled |
| Default Encryption | SSE-S3 |
| Storage Class | Standard |

The actual bucket name contains an AWS-generated suffix. The full bucket name and AWS account ID are omitted from this public documentation.

### Folder Structure

The following prefixes were created:

```text
s3://<actual-bucket-name>/
├── raw/
├── processed/
└── curated/
```

These are S3 object key prefixes used to organize data.

---

## 3. IAM Access Design

Databricks requires an IAM Role to access S3 through Unity Catalog.

The IAM Role used for S3 storage access is separate from the IAM Role created for customer-managed VPC configuration.

### Important: Separate IAM Roles

| IAM Role | Purpose |
|---|---|
| `databricks-cross-account-role` | Customer-managed VPC configuration |
| `databricks-uc-<databricks-id>-visidea_s3_tokyo` | Unity Catalog S3 storage access |

The customer-managed VPC role does not provide S3 data access permissions.

### Security Principles

- Follow the principle of least privilege.
- Keep S3 Block Public Access enabled.
- Do not store AWS credentials or External IDs in GitHub.
- Use IAM Role-based authentication rather than long-lived access keys.
- Keep sensitive account-specific identifiers out of public documentation.

---

## 4. Databricks Automated Setup

The Unity Catalog External Location setup wizard was used to configure S3 access.

The following setup option was selected:

**Set Up Automatically**

Databricks requested temporary AWS permissions to create and configure the IAM Role.

### Temporary AWS Permission Delegation

- The temporary access request was reviewed.
- The requested IAM permissions were checked.
- The AWS access approval was completed using `Allow access`.
- Databricks created the IAM Role for S3 storage access.

The requested permissions included operations such as:

- `iam:CreateRole`
- `iam:PutRolePolicy`
- `iam:AttachRolePolicy`
- `iam:ListRoleTags`
- `iam:UpdateAssumeRolePolicy`
- `iam:TagRole`

The role creation request was restricted by the Databricks permissions boundary and role-specific conditions.

### Created IAM Role

Role name:

```text
databricks-uc-<databricks-id>-visidea_s3_tokyo
```

The actual AWS account ID and full ARN are intentionally omitted.

---

## 5. Storage Credential

A Unity Catalog Storage Credential was configured using the IAM Role created by Databricks.

### Credential Configuration

| Item | Value |
|---|---|
| Credential Type | IAM Role |
| Purpose | STORAGE |
| Read-only | Disabled |
| IAM Role | `databricks-uc-<databricks-id>-visidea_s3_tokyo` |
| External ID | Configured (value omitted) |

Read-only is disabled, so the credential is configured for read and write access.

### External ID

The External ID is used as part of the cross-account trust relationship.

The actual External ID must not be published in GitHub or other public documentation.

---

## 6. External Location

The External Location was created in Databricks Unity Catalog.

### External Location Configuration

| Item | Value |
|---|---|
| Name | `visidea_s3_tokyo` |
| URL | `s3://<actual-bucket-name>/` |
| Storage Credential | `databricks-uc-<databricks-id>-visidea_s3_tokyo` |
| Read-only | Disabled |
| AWS Region | ap-northeast-1 |

The actual S3 bucket name is omitted from this documentation.

### Status

The External Location appeared in the External Locations list with the status:

`Existing location`

Only one entry for `visidea_s3_tokyo` was present in the list.

The connection was subsequently validated using the Test connection function.

---

## 7. Connection Validation

The External Location's Test connection function was executed.

### Test Results

| Test | Result |
|---|---|
| Read | Success |
| List | Success |
| Write | Success |
| Delete | Success |
| Path Exists | Success |
| File Events Read | Success |
| Assume Role | Success |
| Self Assume Role | Success |
| External ID Condition | Success |

**Result: All Permissions Confirmed**

Databricks confirmed that the associated Storage Credential grants permission to perform all necessary operations.

### What This Confirms

- Databricks can assume the configured AWS IAM Role.
- The External ID condition is satisfied.
- The Storage Credential has the required S3 permissions.
- Read, list, write, and delete permissions passed the connection validation.

Note: This validation confirms the connection and permissions. An actual file upload and read-back test using a Databricks workload has not yet been performed.

---

## 8. Current Status

| Task | Status |
|---|---|
| Create S3 bucket in Tokyo | Completed |
| Create S3 folder prefixes | Completed |
| Configure Databricks automated setup | Completed |
| Create S3 access IAM Role | Completed |
| Configure Storage Credential | Completed |
| Create External Location | Completed |
| Validate External Location permissions | Completed |
| Confirm Assume Role | Completed |
| Confirm External ID condition | Completed |
| Upload a test file from Databricks | Pending |
| Read the test file from Databricks | Pending |
| Verify write/read round trip | Pending |

---

## 9. Next Steps

The next step is to perform an actual S3 read/write test from Databricks.

Planned validation:

1. Prepare a small test dataset.
2. Write a test file to the S3 `raw/` prefix from Databricks.
3. Confirm that the object exists in the S3 bucket.
4. Read the file back from Databricks.
5. Verify the contents.

Notebook or Serverless compute execution may incur Databricks DBU charges. Check the expected cost before running the test.

---

## 10. Notes and Lessons Learned

- An S3 bucket and a Databricks workspace do not strictly need to be in the same AWS region.
- Using the same region (Tokyo) is preferable for this project to reduce cross-region data transfer and latency.
- Unity Catalog External Locations provide a governed way to access external cloud storage.
- Storage Credentials separate authentication configuration from the External Location's storage path.
- The IAM Role for customer-managed VPC configuration and the IAM Role for S3 storage access serve different purposes.
- Databricks automated setup can create the IAM resources required for Unity Catalog storage access.
- Test connection is useful for validating IAM trust relationships, External ID conditions, and S3 permissions before running data workloads.
