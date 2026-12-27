## Storage Credential Configuration

### Credential Details

| Item | Value |
|---|---|
| Credential Type | IAM Role |
| Purpose | STORAGE |
| Read-only | Disabled |
| IAM Role Name | `databricks-uc-7474653010551792-visidea_s3_tokyo` |
| External ID | Configured (do not publish the actual value) |

### Current Status

- [x] IAM Role created by Databricks automated setup
- [x] Storage Credential configured
- [x] Read-only restriction disabled
- [ ] External Location connection validation
- [ ] S3 read/write test

**Note:** The IAM Role above is dedicated to Unity Catalog S3 storage access. It is separate from `databricks-cross-account-role`, which was created for customer-managed VPC configuration.

The Storage Credential configuration appears correct based on the Databricks UI. Actual S3 access has not yet been verified.
