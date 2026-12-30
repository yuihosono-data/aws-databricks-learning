# AWS × Databricks: Architecture and Implementation Notes

Technical documentation for configuring and validating secure access to Amazon S3 from Databricks using Unity Catalog.

## Project Scope

This repository documents the hands-on implementation of an AWS-based Databricks environment and the validation of S3 data access.

The technical focus includes:

- AWS IAM Role configuration
- Trust Policy and Permission Policy
- Amazon S3 setup
- Databricks Unity Catalog Storage Credential
- Unity Catalog External Location
- S3 read/write validation

An AWS and Azure architecture comparison is also included, based on the AWS implementation and previous experience with Azure Databricks.

## Implementation

The following configuration and validation steps are documented:

1. Prepare the required AWS and Databricks environments.
2. Configure an IAM Role for Databricks access.
3. Set up an Amazon S3 bucket.
4. Configure the IAM permissions required for S3 access.
5. Set up the Databricks workspace.
6. Create Unity Catalog Storage Credentials and External Locations.
7. Validate read and write access to Amazon S3.

## Repository Structure

| File | Description |
|---|---|
| `01_prerequisites.md` | Prerequisites and environment preparation |
| `02_iam_role.md` | AWS IAM Role configuration |
| `03_network_design.md` | Proposed AWS network architecture |
| `04_s3_setup.md` | Amazon S3 setup |
| `05_iam_s3_access.md` | IAM permissions and S3 access configuration |
| `06_databricks_workspace.md` | Databricks workspace setup |
| `07_s3_read_write_test.md` | S3 read/write validation |
| `08_aws_vs_azure_architecture.md` | AWS and Azure architecture comparison |

## Implementation Status

| Area | Status |
|---|---|
| AWS IAM Role configuration | Implemented |
| Amazon S3 setup | Implemented |
| Databricks workspace setup | Implemented |
| Unity Catalog storage access | Implemented |
| S3 read/write validation | Completed |
| AWS and Azure architecture comparison | Documented |
| Customer-managed VPC network design | Proposed design only |

## Notes

- The hands-on implementation in this repository focuses on AWS.
- Azure is covered through architectural comparison based on previous Azure Databricks experience; a new Azure environment is not implemented here.
- The network design is documented as a proposed architecture and is not part of the implemented environment.
- Cloud resources may incur charges. Review the applicable pricing and configure a budget before deploying resources.

## Related Project

For the project background, architecture diagrams, and key architectural insights, see the [visAIdea portfolio website](https://www.visaidea.com/projects/aws-databricks-data-access-architecture).
