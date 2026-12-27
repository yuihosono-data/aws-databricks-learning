# 04. S3 Setup

## 1. Objective

Create an Amazon S3 bucket in the Tokyo region as the storage layer for the AWS Databricks learning environment.

## 2. Bucket Configuration

| Item | Configuration |
|---|---|
| AWS Region | `ap-northeast-1` (Tokyo) |
| Bucket type | General purpose |
| Bucket namespace | Account Regional namespace |
| Bucket name prefix | `visidea-databricks-lab` |
| Object Ownership | ACLs disabled |
| Block Public Access | Block all public access enabled |
| Bucket Versioning | Disabled |
| Default Encryption | SSE-S3 |
| Default Storage Class | Standard |

Note: AWS automatically appends an account- and region-specific suffix to the bucket name.

The complete bucket name is intentionally not recorded in this document.

## 3. Folder Structure

The following prefixes were created:

```text
visidea-databricks-lab/
├── raw/
├── processed/
└── curated/
```

| Prefix | Purpose |
|---|---|
| `raw/` | Store source data in its original form |
| `processed/` | Store cleaned and transformed data |
| `curated/` | Store data prepared for analytics and business use |

Note: S3 uses object key prefixes to represent folder-like structures. These are not physical directories.

## 4. Security Configuration

- Block all public access is enabled.
- ACLs are disabled.
- Default encryption uses SSE-S3.
- No custom encryption key is specified for individual folders.

## 5. Region Considerations

- The S3 bucket is located in Tokyo (`ap-northeast-1`).
- The existing Databricks trial workspace is located in Sydney (`ap-southeast-2`).
- S3 access across AWS regions is possible, provided that authentication and permissions are configured correctly.
- Cross-region data transfer may incur additional costs.
- A Tokyo Databricks workspace may be used for future same-region integration testing.

## 6. Cost Considerations

- S3 storage and requests are charged based on usage.
- An empty bucket has no meaningful storage cost.
- Standard storage class is used for this learning environment.
- No NAT Gateway is required merely to create this S3 bucket.

## 7. Progress

| Item | Status |
|---|---|
| S3 bucket created in Tokyo | Completed |
| Public access blocked | Completed |
| Default encryption configured | Completed |
| `raw/` created | Completed |
| `processed/` created | Completed |
| `curated/` created | Completed |
| IAM permissions for Databricks | Pending |
| Databricks S3 access test | Pending |
