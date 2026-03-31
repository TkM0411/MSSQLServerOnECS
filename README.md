# MSSQLServerOnECS
Terraform IAC to Provision Microsoft SQL Server running on ECS Fargate Container.
The setup contains the following infra in AWS:
- VPC
- Subnet
- EFS as a mount point for container
- ECS Fargate Task Definition
- ECS Service that runs MS SQL Server