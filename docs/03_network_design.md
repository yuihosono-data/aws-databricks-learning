# 03. Network Design

## 1. Objective

Design a customer-managed VPC for an AWS Databricks Classic Workspace.

The purpose of this document is to understand the network architecture and its requirements before implementing it in AWS.

**Current status: Design proposed / Implementation on hold**

## 2. Target Region

- AWS Region: `ap-northeast-1` (Tokyo)
- Target platform: Databricks on AWS
- Workspace type: Classic Workspace

Note: The existing Databricks trial workspace is located in Sydney (`ap-southeast-2`). This network design targets a separate Tokyo workspace and cannot be directly associated with the Sydney workspace.

## 3. Proposed Network Architecture

### VPC

- VPC CIDR: `10.20.0.0/24`

### Subnets

| Subnet | CIDR | Purpose |
|---|---|---|
| Private Subnet A | `10.20.0.0/26` | Databricks resources |
| Private Subnet B | `10.20.0.64/26` | Databricks resources |
| Public Subnet | `10.20.0.128/27` | NAT Gateway |

The subnet layout is a preliminary learning proposal. Final CIDR ranges and subnet sizes must be validated against the current Databricks network requirements.

## 4. Proposed Components

- VPC
- Private Subnets (multiple Availability Zones)
- Public Subnet
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Security Groups
- Network ACLs (NACLs)

## 5. Proposed Routing

### Public Route Table

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | Internet Gateway |

### Private Route Table

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| `0.0.0.0/0` | NAT Gateway |

## 6. Cost Considerations

Network components have different pricing characteristics.

| Component | Cost consideration |
|---|---|
| VPC | No additional charge |
| Subnets | No additional charge |
| Route Tables | No additional charge |
| Security Groups | No additional charge |
| Network ACLs | No additional charge |
| Internet Gateway | No additional charge |
| NAT Gateway | Hourly charge and data processing charge |
| Public IPv4 | Hourly charge |

A NAT Gateway can generate ongoing costs even when there is little or no traffic.

For this reason, continuous deployment is not planned under the current learning budget.

## 7. Implementation Decision

Network implementation is currently on hold.

Reasons:

- The monthly learning budget is limited.
- NAT Gateway and public IPv4 can generate fixed hourly costs.
- Creating and deleting the network repeatedly would limit the value of continuous hands-on testing.
- Network requirements should be validated against the actual target Databricks Workspace and its region.

The network architecture will be studied through design documents and Terraform configuration before provisioning resources.

Actual deployment will be reconsidered when a suitable environment and budget are available.

## 8. Progress

| Item | Status |
|---|---|
| Target region proposed | Completed |
| VPC CIDR proposed | Completed |
| Subnet layout proposed | Completed |
| Network components identified | Completed |
| Routing design drafted | Completed |
| Databricks network requirements validation | Pending |
| CIDR overlap validation | Pending |
| Security Group / NACL design | Pending |
| NAT Gateway cost review | Completed |
| AWS resource provisioning | On hold |

## 9. Next Steps

1. Continue with S3 configuration.
2. Configure IAM permissions for Databricks to access S3.
3. Study VPC and subnet requirements.
4. Prepare Terraform configuration for the proposed network.
5. Revisit actual network provisioning when the budget and environment allow it.
