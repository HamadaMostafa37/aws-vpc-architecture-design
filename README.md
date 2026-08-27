# AWS VPC Architecture Design

## Project Overview

This project presents a simple AWS network architecture for hosting a web application inside a Virtual Private Cloud, also known as VPC.

The solution is designed to satisfy the following requirement:

- Create a VPC with CIDR block `10.0.0.0/16`
- Create two public subnets in two different Availability Zones
- Create two private subnets in the same Availability Zones
- Attach an Internet Gateway to the VPC
- Configure route tables for public and private subnets

---

## Architecture Diagram

![AWS VPC Architecture](diagrams/vpc-architecture.PNG)

---

## VPC Design

| Component | CIDR Block | Description |
|---|---|---|
| VPC | 10.0.0.0/16 | Main network for the application |
| Public Subnet 1 | 10.0.10.0/24 | Public subnet in Availability Zone A |
| Public Subnet 2 | 10.0.20.0/24 | Public subnet in Availability Zone B |
| Private Subnet 1 | 10.0.100.0/24 | Private subnet in Availability Zone A |
| Private Subnet 2 | 10.0.200.0/24 | Private subnet in Availability Zone B |

---

## Architecture Components

### 1. VPC

The VPC uses the CIDR block:

```text
10.0.0.0/16
```

This provides a large private IP address range for the application network.

### 2. Public Subnets

The design includes two public subnets:

```text
10.0.10.0/24
10.0.20.0/24
```

These subnets are placed in two different Availability Zones to improve availability.

Public subnets are connected to the Internet Gateway through a route table.

### 3. Private Subnets

The design includes two private subnets:

```text
10.0.100.0/24
10.0.200.0/24
```

These subnets are also placed in two different Availability Zones.

Private subnets do not have a direct route to the internet.

### 4. Internet Gateway

An Internet Gateway is attached to the VPC.

It allows resources in the public subnets to communicate with the internet.

### 5. Route Tables

The public route table includes the following routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

The private route table includes the following route:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |

---

## Mermaid Architecture Diagram

```mermaid
flowchart TB

    Internet((Internet))
    IGW[Internet Gateway]

    subgraph AWS[AWS Cloud]
        subgraph VPC[VPC 10.0.0.0/16]

            subgraph AZA[Availability Zone A]
                PublicA[Public Subnet 1<br/>10.0.10.0/24]
                PrivateA[Private Subnet 1<br/>10.0.100.0/24]
            end

            subgraph AZB[Availability Zone B]
                PublicB[Public Subnet 2<br/>10.0.20.0/24]
                PrivateB[Private Subnet 2<br/>10.0.200.0/24]
            end

            PublicRT[Public Route Table<br/>10.0.0.0/16 Local<br/>0.0.0.0/0 to IGW]
            PrivateRT[Private Route Table<br/>10.0.0.0/16 Local]

        end
    end

    Internet --> IGW
    IGW --> PublicRT

    PublicRT --> PublicA
    PublicRT --> PublicB

    PrivateRT --> PrivateA
    PrivateRT --> PrivateB
```

---

## Traffic Flow

### Public Subnet Traffic

Resources in the public subnets can access the internet through the Internet Gateway.

```text
Public Subnet → Internet Gateway → Internet
```

### Private Subnet Traffic

Resources in the private subnets can communicate inside the VPC, but they do not have direct internet access.

```text
Private Subnet → Local VPC Communication Only
```

---

## Requirement Satisfaction

| Requirement | Status |
|---|---|
| VPC with CIDR block 10.0.0.0/16 | Completed |
| Two public subnets in two different AZs | Completed |
| Public subnet CIDRs 10.0.10.0/24 and 10.0.20.0/24 | Completed |
| Two private subnets in the same AZs | Completed |
| Private subnet CIDRs 10.0.100.0/24 and 10.0.200.0/24 | Completed |
| Internet Gateway attached to VPC | Completed |
| Public route table configured with internet route | Completed |
| Private route table configured with local route only | Completed |

---
## Future Improvements

Today is the final deadline for submitting this project in order to qualify for the AWS exam voucher. I was prepared to improve the project further by adding additional AWS components, including:

- EC2 instances in public and private subnets
- NAT Gateway for outbound internet access from private subnets
- Application Load Balancer
- Auto Scaling Group
- RDS database in private subnets
- Security Groups
- Network ACLs
- CloudWatch monitoring

However, because of the submission deadline, I focused on completing the required VPC architecture for Requirement 1 first.

The current project satisfies Requirement 1 by including a VPC, two public subnets, two private subnets, an Internet Gateway, and route table configuration.
## Conclusion

This architecture provides a basic AWS VPC network design for a web application. It separates public and private resources across two Availability Zones, which improves security and availability.
