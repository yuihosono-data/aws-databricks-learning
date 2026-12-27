# 06. Databricks Workspace Setup

## 1. Objective

Create an AWS Databricks workspace in the Tokyo region to build a practical AWS × Databricks learning environment.

The environment will be used for:

- AWS and Databricks integration
- Amazon S3 data access
- Unity Catalog
- Data pipeline development
- Infrastructure automation using Terraform

## 2. Existing Workspace

An existing workspace was found in the Databricks Account Console.

| Item | Value |
|---|---|
| Workspace name | workspace |
| Region | ap-southeast-2 (Sydney) |
| Pricing tier | Premium |
| Status | Running |
| Compute configuration | Serverless only |
| Storage configuration | Default |

The workspace appeared to have been created during the Databricks trial registration process. Its exact creation method has not been confirmed.

## 3. New Workspace

A new workspace was created in the Tokyo region.

| Item | Value |
|---|---|
| Workspace name | visidea-databricks-tokyo |
| Region | ap-northeast-1 (Tokyo) |
| Compute configuration | Serverless |
| Status | Running |

## 4. Why Tokyo?

The target environment uses Amazon S3 in the Tokyo region.

Using the same region for both Databricks and S3 provides the following benefits:

- Reduced cross-region data transfer
- Lower potential network latency
- Simplified architecture
- Consistency with the target AWS learning environment

## 5. Why Serverless?

Serverless compute was selected to reduce infrastructure management overhead and avoid unnecessary fixed infrastructure costs.

Benefits include:

- No customer-managed VPC required for the initial environment
- No NAT Gateway required for the initial environment
- No manual EC2 cluster management
- On-demand compute usage
- Faster environment setup

A customer-managed VPC and Classic compute architecture will be studied separately when network infrastructure learning is required.

## 6. Cost Considerations

The `Running` status of a workspace indicates that the workspace is available for use.

It does not necessarily mean that compute resources are continuously running.

Serverless compute usage is charged according to actual workload execution.

To control costs:

- Avoid unnecessary Notebook sessions
- Avoid unnecessary Job executions
- Monitor AWS and Databricks usage
- Keep test datasets small
- Use Serverless compute only when required

## 7. Current Status

| Task | Status |
|---|---|
| Tokyo Workspace creation | Completed |
| Serverless compute configuration | Completed |
| Unity Catalog Metastore verification | Pending |
| S3 integration | Pending |
| Notebook execution | Pending |
| Cost verification | Pending |

## 8. Next Steps

1. Verify the Tokyo Workspace Metastore.
2. Configure IAM permissions for S3 access.
3. Create a Storage Credential.
4. Create an External Location.
5. Validate S3 access from Databricks.
