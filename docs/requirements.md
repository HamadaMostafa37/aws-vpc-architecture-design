# Project Requirements

Design a solution for a web application that will be hosted in AWS to satisfy the following requirements.

## Requirement 1

The application will be launched in a VPC with CIDR block:

```text
10.0.0.0/16
```

The VPC must include:

- 2 public subnets in two different Availability Zones.
- 2 private subnets in the same Availability Zones as above.

---

## Public Subnets

Two public subnets in two different Availability Zones:

| Subnet | CIDR Block | Availability Zone |
|---|---|---|
| Public Subnet 1 | 10.0.10.0/24 | Availability Zone A |
| Public Subnet 2 | 10.0.20.0/24 | Availability Zone B |

---

## Private Subnets

Two private subnets in the same Availability Zones:

| Subnet | CIDR Block | Availability Zone |
|---|---|---|
| Private Subnet 1 | 10.0.100.0/24 | Availability Zone A |
| Private Subnet 2 | 10.0.200.0/24 | Availability Zone B |

---

## Summary

| Component | Value |
|---|---|
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet 1 | 10.0.10.0/24 |
| Public Subnet 2 | 10.0.20.0/24 |
| Private Subnet 1 | 10.0.100.0/24 |
| Private Subnet 2 | 10.0.200.0/24 |
| Availability Zones | 2 |
