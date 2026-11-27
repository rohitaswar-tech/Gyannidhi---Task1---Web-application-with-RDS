# AWS Web Application Deployment with Amazon RDS

A hands-on AWS project to deploy a web application on an EC2 instance and use Amazon RDS for a MySQL database, with network resources organized inside a custom VPC.

> **Project status:** The supplied evidence confirms the VPC, three subnets, route tables, Internet Gateway, a running EC2 instance, and an available RDS MySQL instance. The architecture diagram describes the intended three-tier design. Add the remaining screenshots and verify application-to-database connectivity before marking every tier as fully completed.

## Architecture

![AWS architecture diagram](Architecture/architecture-diagram.png)

### Intended traffic flow

1. Internet users access the public web tier over HTTP (TCP port 80).
2. The web tier communicates with the private application tier.
3. The application tier connects to the private RDS MySQL database over TCP port 3306.

## AWS resources

| Resource | Configuration / evidence |
|---|---|
| VPC | `competitionvpc` |
| VPC CIDR | `10.0.0.0/16` |
| Subnets | 3 subnets shown in the VPC resource map |
| Availability Zones | `ap-northeast-2a` and `ap-northeast-2b` shown in the architecture/resource map |
| Route tables | 2 route tables shown in the resource map |
| Internet Gateway | `competitionigw` shown in the resource map |
| EC2 | Ubuntu instance; console screenshot shows Running and 3/3 status checks passed |
| RDS | `competition-mysql`; console screenshot shows Available; MySQL engine |
| Web server | Apache on Ubuntu (as used in the deployment exercise) |

## Screenshots

### VPC resource map
![VPC resource map](Screenshots/vpc-resource-map.png)

### VPC details
![VPC details](Screenshots/vpc-details.png)

### EC2 instance status
![EC2 instance running](Screenshots/ec2-instance-running.png)

### RDS database status
![RDS database available](Screenshots/rds-database-status.png)

## Security design

The intended security boundaries are:

- The web tier accepts HTTP traffic on TCP port 80 from the intended public source.
- The application tier is placed in a private subnet and should not be directly exposed to the internet.
- The RDS database should have **Public access disabled**.
- The RDS security group should allow MySQL TCP port 3306 only from the application-tier security group, not from `0.0.0.0/0`.
- Do not publish private keys, passwords, database credentials, access keys, or unredacted connection strings.

Confirm these rules in the AWS console and add screenshots of the security-group inbound rules as evidence.

## Implementation checklist

- [x] Create custom VPC with CIDR `10.0.0.0/16`
- [x] Create three subnets (shown in the resource map)
- [x] Configure route tables (two shown in the resource map)
- [x] Attach Internet Gateway (shown in the resource map)
- [x] Launch EC2 instance (Running; 3/3 checks passed in screenshot)
- [x] Create RDS MySQL instance (Available in screenshot)
- [ ] Verify web application is reachable from a browser and add its screenshot
- [ ] Verify application-to-RDS MySQL connectivity and add successful output
- [ ] Add security-group inbound-rule screenshots showing least-privilege access
- [ ] Confirm RDS is not publicly accessible

## Technologies used

- Amazon VPC
- Amazon EC2
- Amazon RDS for MySQL
- Security Groups
- Route Tables
- Internet Gateway
- Ubuntu Linux
- Apache HTTP Server
- Git and GitHub

## Notes

This repository contains project documentation and screenshots. It intentionally does not contain `.pem` private keys, passwords, database credentials, or AWS access keys.
