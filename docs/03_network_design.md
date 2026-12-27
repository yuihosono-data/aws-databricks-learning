# 03. Network Design

## 1. Objective

Design a customer-managed VPC for an AWS Databricks classic workspace.

The objective is to understand AWS networking components and their roles in a Databricks deployment.

**Target AWS Region:** `ap-northeast-1` (Tokyo)

## 2. Network Architecture

The planned architecture consists of:

- One VPC
- Two private subnets in separate Availability Zones
- One public subnet for the NAT Gateway
- One Internet Gateway
- Route Tables
- Security Group
- Network ACLs

Databricks compute resources will be deployed in the private subnets.

## 3. CIDR Allocation

| Resource | CIDR | Purpose |
|---|---|---|
| VPC | `10.20.0.0/24` | Databricks network |
| Private Subnet A | `10.20.0.0/26` | Databricks compute |
| Private Subnet B | `10.20.0.64/26` | Databricks compute |
| Public Subnet | `10.20.0.128/27` | NAT Gateway |

The two private subnets must be placed in different Availability Zones.

The proposed CIDR ranges are for learning purposes and must be checked for overlap with existing networks before deployment.

## 4. Network Components

| Component | Purpose |
|---|---|
| VPC | Isolated virtual network |
| Private Subnets | Host Databricks compute resources |
| Public Subnet | Host the NAT Gateway |
| Internet Gateway | Connect the VPC to the internet |
| NAT Gateway | Allow outbound internet access from private subnets |
| Route Tables | Control network traffic routing |
| Security Group | Control instance-level traffic |
| Network ACL | Control subnet-level traffic |

## 5. Routing Design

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

## 6. Availability and Cost Considerations

- Use two private subnets in separate Availability Zones.
- Use one NAT Gateway initially to limit learning costs.
- A single NAT Gateway introduces an Availability Zone dependency and is not a highly available production design.
- NAT Gateway incurs hourly and data processing charges.
- Do not create the NAT Gateway until the deployment and cost implications have been reviewed.

## 7. Progress

- [x] Define target AWS Region
- [x] Draft VPC CIDR allocation
- [x] Identify required network components
- [x] Draft routing design
- [ ] Confirm CIDR does not overlap with existing networks
- [ ] Select Availability Zones
- [ ] Validate Security Group and Network ACL rules
- [ ] Review NAT Gateway costs
- [ ] Provision network resources

## 8. References

- [Databricks: Configure a customer-managed VPC](https://docs.databricks.com/aws/en/security/network/classic/customer-managed-vpc)
- [Databricks: Subnet sizing](https://docs.databricks.com/aws/en/security/network/classic/network-sizing)
- [AWS: VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
