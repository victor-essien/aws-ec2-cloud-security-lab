# Deployment and Security Hardening of an AWS EC2 Linux Server

## Project Overview

This project demonstrates the provisioning, deployment, security hardening, monitoring, and assessment of a Linux-based web server hosted on Amazon Web Services (AWS).

The infrastructure uses an Ubuntu Server 24.04 LTS EC2 instance to host a website through Nginx.

The project explores practical cloud security concepts, including network security, SSH authentication, Linux access controls, IAM permissions, storage encryption, firewall configuration, centralized logging, and infrastructure monitoring.

## Objectives

- Provision and configure an AWS EC2 Linux instance.
- Understand AWS VPC networking and Security Groups.
- Establish secure remote administration using RSA SSH authentication.
- Deploy a website using Nginx.
- Apply Linux and EC2 security-hardening practices.
- Configure monitoring and logging using Amazon CloudWatch.
- Explore AWS account auditing through CloudTrail.
- Conduct a security configuration assessment and document findings.

## Technology Stack

- **Cloud Provider:** Amazon Web Services
- **Compute:** Amazon EC2
- **Operating System:** Ubuntu Server 24.04 LTS
- **Web Server:** Nginx
- **Networking:** VPC, Subnets, Internet Gateway, Route Tables, Security Groups
- **Identity and Access:** AWS IAM
- **Storage:** Amazon EBS
- **Monitoring:** Amazon CloudWatch
- **Auditing:** AWS CloudTrail
- **Linux Firewall:** UFW
- **Remote Administration:** SSH with RSA key authentication

## Project Scope

The project covers infrastructure provisioning, network configuration, Linux administration, application deployment, security hardening, monitoring, auditing, and a final security assessment.

The final assessment distinguishes implemented and verified controls from planned improvements and controls that remain unverified.

## Security Considerations

Security decisions are based on least privilege, defense in depth, reduced attack surface, secure remote administration, encrypted storage, and centralized visibility.

This is an educational lab and not a certification of production security.
