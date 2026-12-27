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
| Block Public Access | Enabled |
| Bucket Versioning | Disabled |
| Default Encryption | SSE-S3 |
| Default Storage Class | Standard |

Note: AWS automatically appends an account- and region-specific suffix to the bucket name.

## 3. Folder Structure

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

Note: S3 uses object key prefixes to represent folder-like structures.

## 4. Security

- Block all public access is enabled.
- ACLs are disabled.
- Default encryption uses SSE-S3.
- No custom encryption key is specified for individual folders.

## 5. Cost Considerations

- S3 storage and requests are charged based on usage.
- An empty bucket does not incur meaningful storage charges.
- Standard storage class is used for this learning environment.

## 6. Progress

| Item | Status |
|---|---|
| S3 bucket created in Tokyo | Completed |
| Public access blocked | Completed |
| Default encryption configured | Completed |
| `raw/` created | Completed |
| `processed/` created | Completed |
| `curated/` created | Completed |
