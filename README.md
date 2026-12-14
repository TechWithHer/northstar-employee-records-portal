# Northstar Employee Records Portal (NERP)

A sanitized portfolio representation of a real-world client implementation, demonstrating AWS cloud infrastructure, secure application deployment, CI/CD, database isolation, secrets management, infrastructure monitoring, and the evolution towards a scalable, production-ready architecture using Terraform.

> **Confidentiality & Data Privacy Notice**
>
> This project is based on a real-world client implementation and has been recreated and sanitized for portfolio and technical demonstration purposes.
>
> The actual client name, employee information, credentials, infrastructure identifiers, and other identifying information are not disclosed.
>
> **Northstar Logistics Pte. Ltd.** is a fictional alias used for this portfolio version. All employee records shown in the project are synthetic.
>
> The implementation is presented with client confidentiality, security, and applicable Singapore data-protection considerations in mind.

---

## 1. Project Overview

Northstar Employee Records Portal (NERP) is an internal employee-management application designed for authorized HR and Management personnel.

The project demonstrates the complete lifecycle of delivering a cloud-hosted business application, from initial application development and AWS deployment to infrastructure redevelopment, security hardening, automation, monitoring, and operational handover.

The application is designed to manage approximately 1,000 employee records initially, with an expected annual growth of 200–500 records.

The employee population represents records stored in the system, not concurrent application users.

**Portal access:** Three authorized HR and Management users currently. Employees do not require individual portal accounts.

### Project objectives

- Build a functional employee-management application.
- Design secure and isolated AWS infrastructure.
- Implement controlled access for authorized users.
- Automate infrastructure provisioning and application deployment.
- Protect employee information and application credentials.
- Establish monitoring, backups, and recovery procedures.
- Deliver a maintainable and cost-conscious cloud solution.

### Project lifecycle

| Stage | Description | Focus |
|---|---|---|
| V1 | Application foundation | Working employee portal and initial AWS deployment |
| V2 | Infrastructure redevelopment | Secure, scalable AWS architecture using Terraform |
| V3 | Client-ready release | Testing, recovery, monitoring, security validation and handover |

The project is progressing through these stages. The existing V1 implementation provides the foundation for the subsequent redevelopment.

---

## 2. V1 — Existing Application Implementation

V1 established the working employee-management application and its initial AWS deployment.

### Application functionality

The portal supports basic employee record management:

- Add employee records.
- Update employee records.
- Search employee records.
- View employee details.
- Delete employee records.

### Existing application architecture

The initial implementation uses a two-tier application and database architecture.

```text
                         INTERNET
                             |
                             v
                       Internet Gateway
                             |
                             v
                    +------------------+
                    |    Public VPC    |
                    |                  |
                    |    House EC2     |
                    |                  |
                    |    Nginx :80    |
                    |         |        |
                    |         v        |
                    |    Gunicorn      |
                    |         |        |
                    |    Flask/Jinja   |
                    +--------|---------+
                             |
                       Private VPC
                       Traffic :3306
                             |
                             v
                    +------------------+
                    | Private Subnet   |
                    |                  |
                    |  Warehouse EC2   |
                    |                  |
                    |   MySQL :3306    |
                    +------------------+
```

### Existing technology stack

| Layer | Technology |
|---|---|
| Cloud | AWS |
| Networking | VPC, Subnets, Route Tables, Internet Gateway |
| Compute | Amazon EC2 |
| Operating System | Ubuntu 24.04 LTS |
| Web Server | Nginx |
| Application Server | Gunicorn |
| Application | Python, Flask, Jinja |
| Database | MySQL |
| Database Client | PyMySQL |
| Secrets | AWS Secrets Manager |
| Identity | AWS IAM Role |
| CI/CD | GitHub Actions |
| Monitoring | Amazon CloudWatch |
| Alerting | Amazon SNS |
| Service Management | systemd |
| Version Control | Git / GitHub |

### V1 security and operational implementation

The existing implementation demonstrates:

- Public and private subnet separation.
- Database isolation from direct Internet access.
- Security Group-based traffic restrictions.
- Gunicorn bound to localhost rather than publicly exposed.
- Nginx reverse proxy configuration.
- systemd-based application process management.
- IAM role-based access to AWS Secrets Manager.
- Database credentials retrieved at runtime.
- Parameterized SQL queries.
- Automated application deployment through GitHub Actions.
- CloudWatch CPU monitoring and SNS email alerts.
- Infrastructure and Security Group cleanup.

### V1 CI/CD workflow

The existing GitHub Actions workflow validates and deploys application changes.

```text
Developer
    |
    v
Git Push
    |
    v
GitHub Actions
    |
    v
CI Validation
    |
    v
Python Dependency Installation
    |
    v
Python Syntax Validation
    |
    v
CI Success
    |
    v
SSH Deployment
    |
    v
Application Server
    |
    v
Restart northstar.service
    |
    v
Deployment Verification
```

The current deployment uses SSH from a GitHub-hosted runner. Replacing this with a more restricted deployment and administration mechanism is part of the V2 redevelopment.

---

## 3. V2 — Infrastructure Redevelopment

V2 focuses on rebuilding the infrastructure into a more secure, scalable, maintainable, and repeatable AWS environment.

**Infrastructure as Code using Terraform is a central part of this stage.**

### Target AWS architecture

| Component | Target implementation |
|---|---|
| AWS Region | Mumbai — ap-south-1 |
| VPC | Existing V2 VPC |
| Availability Zones | Two |
| Public Subnets | Application Load Balancer |
| Private Application Subnets | Application EC2 instances |
| Private Database Subnets | Amazon RDS |
| Application Access | Application Load Balancer |
| Database Access | Application tier only |
| Infrastructure Management | Terraform |
| Instance Administration | AWS Systems Manager |

The existing V2 networking foundation will be retained and extended rather than unnecessarily recreated.

### Target architecture diagram

```text
                         INTERNET
                             |
                             v
                  +----------------------+
                  |  Application Load    |
                  |     Balancer         |
                  |    Public Subnets    |
                  +----------+-----------+
                             |
                  +----------+-----------+
                  |                      |
                  v                      v
           +-------------+        +-------------+
           |  Private AZ |        |  Private AZ |
           |      A      |        |      B      |
           |             |        |             |
           | Application |        | Application |
           |   EC2       |        |   EC2       |
           +------+------+        +------+------+
                  |                      |
                  +----------+-----------+
                             |
                             v
                   +-------------------+
                   |  Private Database|
                   |      Subnets     |
                   |                   |
                   |   RDS MySQL       |
                   |    Multi-AZ       |
                   +-------------------+

                  AWS SERVICES
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      IAM Roles     Secrets Manager  CloudWatch
          |              |              |
          v              v              v
      SSM Access    Credentials       SNS Alerts

                  GitHub Actions
                         |
                         v
                     Terraform
                         |
                         v
                  AWS Infrastructure
```

*This diagram represents the intended V2/V3 architecture, not the currently deployed V1 environment.*

### 3.1 Network architecture

The target architecture uses the existing two-AZ VPC foundation.

Network design principles:

- Public subnets host the Application Load Balancer.
- Private application subnets host application instances.
- Private database subnets host the managed database.
- Application instances are not directly accessible from the public Internet.
- Database access is restricted to the application tier.
- Security Groups enforce communication between infrastructure layers.

Private instances will require a deliberate approach to outbound connectivity, software updates, and AWS service access.

VPC endpoints, controlled outbound connectivity, and artifact-based deployment will be evaluated.

A NAT Gateway will not be deployed automatically without establishing its requirement and cost implications.

### 3.2 Application architecture

The intended request flow is:

```text
Internet
    |
    v
Application Load Balancer
    |
    v
Private Application Instances
    |
    v
Flask Application
    |
    v
Private Database
```

The Application Load Balancer will distribute requests to healthy application targets.

Health checks must verify that the application is capable of serving requests, rather than relying solely on whether the EC2 instance is running.

### 3.3 Database architecture

**Recommended direction: Amazon RDS for MySQL with Multi-AZ deployment**, subject to compatibility and cost validation.

Database requirements:

- Private database subnets.
- No direct public database access.
- MySQL access restricted to the application Security Group.
- Encryption at rest.
- Encrypted database connections in transit.
- Automated backups.
- Point-in-time recovery.
- Documented and tested restoration procedures.

Multi-AZ deployment provides database availability through standby infrastructure and failover.

It does not replace database backups or a complete disaster recovery strategy.

### 3.4 Infrastructure as Code

Terraform will be used to provision and manage the target AWS infrastructure.

The objective is to move away from manually created infrastructure towards repeatable and maintainable deployments.

Key implementation areas:

- VPC and subnet management.
- Route tables and network connectivity.
- Security Groups.
- Application Load Balancer.
- EC2 instances.
- RDS infrastructure.
- IAM roles and policies.
- Secrets management.
- CloudWatch monitoring and alarms.
- Remote Terraform state management.
- Environment separation and reusable modules.

The existing V2 network will be incorporated into the Terraform-managed environment without unnecessary recreation.

### 3.5 Instance administration

AWS Systems Manager will be evaluated as the primary mechanism for private instance administration.

The objective is to eliminate routine dependence on publicly accessible SSH.

IAM permissions, SSM connectivity, required service endpoints, and instance management policies must be validated before implementation.

---

## 4. Application Requirements

### 4.1 User access and authentication

The application will be accessible only to authorized HR and Management personnel.

| Requirement | Agreed position |
|---|---|
| Portal users | HR and Management |
| Current authorized users | 3 |
| Employee login | Not required |
| Authentication identity | Individual email addresses |
| Access model | Invitation / email allowlist |
| Public registration | Not permitted |
| HR permissions | Same as Management |
| Management permissions | Same as HR |
| Shared credentials | Not permitted |

Each authorized person must have an individual account.

The authentication solution must support email verification and secure account recovery.

A suitable managed identity solution will be evaluated before implementation.

Although HR and Management have equal application permissions in the first release, individual user identities will be maintained for accountability.

### 4.2 Employee information

The application must support the following employee fields:

| Field | Purpose | Example |
|---|---|---|
| Name | Employee name | John Smith |
| Employee ID | Unique identifier | 100123 |
| Department | Department | IT |
| Designation | Job title | Engineer |
| Joining Date | Employment start date | 12/12/2000 |
| Contact Information | Employee contact details | +65 89183420 |
| LinkedIn Link | Professional profile | LinkedIn URL |

Employee ID must be unique and validated.

Contact information will be treated as personal information.

### 4.3 Application operations

The application must support:

- Adding employee records.
- Updating employee records.
- Searching employee records.
- Viewing employee details.
- Permanently deleting employee records.

Additional application requirements:

- Input validation.
- Clear error messages.
- Confirmation before destructive actions.
- Individual user authentication.
- Audit logging for important operations.

---

## 5. Capacity and Scalability

The initial employee population is approximately 1,000 records, with expected annual growth of 200–500 records.

| Measure | Requirement |
|---|---|
| Initial employee records | Approximately 1,000 |
| Annual growth | 200–500 |
| Initial design capacity | 2,500–3,000 records |
| Portal users | 3 currently |
| Employee accounts | Not required |

The infrastructure should be sized according to actual application usage and concurrent portal access, not simply the number of stored employee records.

MySQL can comfortably support this scale with an appropriately configured database.

Application and database sizing will be validated through testing.

---

## 6. Security Architecture

Security is a core requirement because the portal stores employee information.

The target implementation will follow a layered security approach.

### Network security

- Public access restricted to the Application Load Balancer.
- Application instances deployed in private subnets.
- Database deployed in private database subnets.
- Security Group references between infrastructure tiers.
- No direct public access to the database.
- No routine public SSH administration.

### Application security

- Individual authenticated accounts.
- Approved email allowlist.
- No public self-registration.
- HTTPS for client-facing traffic.
- Input validation.
- Parameterized database queries.
- Confirmation before destructive operations.
- Audit trail for important activities.

### AWS security

- IAM roles instead of long-lived AWS access keys.
- Least-privilege IAM policies.
- AWS Secrets Manager or an appropriate managed secret-storage solution.
- Encryption at rest and in transit.
- Restricted Security Group rules.
- Secure instance administration using SSM where practical.
- Operational and security-relevant logging.

### CI/CD security

- Repository secrets for sensitive deployment configuration.
- No committed credentials or private keys.
- CI validation before deployment.
- Restricted deployment permissions.
- Controlled infrastructure changes.
- Review of Terraform state security.

The temporary MFA-related Terraform role trust-policy workaround must be revisited before security sign-off.

---

## 7. Data Deletion, Backup and Recovery

One important requirement requires explicit client confirmation.

The client has requested permanent deletion of employee records while also requiring that employee data remains recoverable.

These requirements need to be handled carefully because deleting a record from the live application is not equivalent to erasing every historical backup copy.

### Proposed first-release behavior

1. HR and Management can permanently delete records through the application.
2. Explicit confirmation is required before deletion.
3. The authenticated user and deletion event are recorded in an audit log.
4. Database backups are retained according to an agreed retention policy.
5. Recovery is performed through a documented operational process.

A deleted record will not necessarily be individually recoverable through the application.

Recovery may require restoring the database to a separate environment and extracting the required record.

Historical backup copies may retain deleted information until their retention period expires.

**Release condition:** Confirm with the client that this interpretation of permanent deletion and backup retention is acceptable.

If immediate, irreversible deletion from every copy is required, the backup and retention architecture must be redesigned accordingly.

---

## 8. Availability and Disaster Recovery

The intended service availability is 24 hours a day, including weekends and public holidays.

### Proposed service objectives

| Metric | Proposed target | Status |
|---|---|---|
| Monthly availability | 99.9% | Proposed |
| Recovery Point Objective (RPO) | 15 minutes or better | To validate |
| Recovery Time Objective (RTO) | 4 hours or less | To validate |
| Backup retention | 14 days initially | To approve |
| Database recovery | Point-in-time recovery | Required |
| Restore testing | Before release and periodically | Required |

A 99.9% monthly availability target permits approximately 43 minutes of downtime in a 30-day month.

These are planning objectives, not established guarantees.

Actual availability and recovery performance depend on the selected AWS configuration, application architecture, backup settings, and operational response.

### Recovery controls

- Automated RDS backups.
- Point-in-time recovery.
- S3 versioning and state protection for Terraform.
- Monitoring of backup status and failures.
- Documented restoration procedures.
- Restoration testing before client handover.
- Recording measured recovery time and recovery point.

Multi-AZ availability, backups, and disaster recovery are separate controls and must be validated independently.

---

## 9. Monitoring and Observability

The target environment will use Amazon CloudWatch for infrastructure and application monitoring.

Monitoring requirements include:

- EC2 CPU utilization.
- Memory and disk utilization where configured.
- Application health.
- Load Balancer target health.
- HTTP error rates.
- Database availability and performance.
- Application and system logs.
- Backup status.
- Infrastructure alarms.

Amazon SNS will be used for relevant alert notifications.

The monitoring design should identify important failures and provide sufficient information for troubleshooting.

The existing V1 implementation already demonstrates EC2 CPU monitoring and SNS alerting. The broader observability design belongs to the redevelopment and release stages.

---

## 10. CI/CD and Deployment Strategy

The target delivery process will use GitHub Actions and Terraform.

### Infrastructure deployment

```text
Developer
    |
    v
GitHub Repository
    |
    v
Terraform Validation
    |
    v
Terraform Plan
    |
    v
Review / Approval
    |
    v
Terraform Apply
    |
    v
AWS Infrastructure
```

### Application deployment

```text
Developer
    |
    v
Git Push
    |
    v
GitHub Actions
    |
    v
CI Validation
    |
    v
Application Tests
    |
    v
Build / Deployment Artifact
    |
    v
Controlled Deployment
    |
    v
Private Application Instances
    |
    v
Health Verification
```

The deployment strategy must support repeatable releases and a documented rollback procedure.

CI validation and production deployment will remain separate stages.

---

## 11. Cost Planning

The solution will be evaluated against three infrastructure options before the final architecture and recurring AWS expenditure are approved.

All estimates must use the Mumbai region (ap-south-1).

### Option A — Cost-Optimized

Potential architecture:

- Existing two-AZ networking foundation.
- Application Load Balancer.
- One private application instance initially.
- RDS Single-AZ, subject to client acceptance.
- Automated backups and recovery controls.
- Essential CloudWatch monitoring.

**Trade-off:** Lower recurring expenditure, but reduced availability during certain application-instance and database failures. This option must not be represented as equivalent to a fully redundant Multi-AZ deployment.

### Option B — Balanced Multi-AZ

<badge color="success">Recommended starting preference</badge>

Potential architecture:

- Application Load Balancer across two public subnets.
- At least two private application instances distributed across Availability Zones.
- RDS MySQL Multi-AZ.
- Private database subnets.
- Automated backups and point-in-time recovery.
- CloudWatch monitoring and alerting.
- Restricted administration.
- Controlled application deployment and rollback.

**Trade-off:** Higher recurring cost than Option A, but a stronger foundation for availability and recovery.

### Option C — Higher Resilience

Potential architecture:

- Multi-AZ Application Load Balancer.
- Application Auto Scaling.
- Additional application capacity.
- Multi-AZ RDS with appropriate capacity planning.
- Enhanced monitoring and operational alerting.
- Additional backup protection.
- Disaster recovery controls where justified.

**Trade-off:** Higher cost and operational complexity.

### Cost estimation considerations

The monthly cost assessment must include:

| Component | Cost consideration |
|---|---|
| EC2 | Instance hours and EBS storage |
| ALB | Load Balancer hours and usage |
| RDS | Instance hours and database storage |
| Backups | Backup storage |
| CloudWatch | Logs, metrics and alarms |
| Networking | NAT Gateway or VPC endpoint charges, if used |
| Data Transfer | Applicable transfer charges |
| Security | Additional identity or security services |
| Domain | Domain and certificate-related costs, if applicable |

The final estimate must use actual selected configurations and AWS pricing information.

No cost scenario is approved until the architecture and monthly estimate have been reviewed.

---

## 12. V3 — Client-Ready Release

V3 focuses on validating the complete solution before client acceptance.

The objective is not simply to deploy a working application, but to deliver a secure and maintainable service that can be operated reliably.

### Definition of success

Northstar is ready for client use when:

1. Authorized HR and Management users can securely access the portal.
2. All agreed employee fields and operations work correctly.
3. Employee records are stored in a private, protected database.
4. The application supports the expected employee population and growth.
5. Infrastructure and application deployments are repeatable.
6. Backups and recovery procedures are configured and tested.
7. Monitoring and alerts identify important failures.
8. Availability and recovery objectives have been tested as far as practical.
9. The client has accepted the application and received the operational handover.

### Release validation

| Area | Acceptance requirement |
|---|---|
| Authentication | Only approved users can access the portal |
| User management | Individual accounts and secure recovery |
| Employee records | All agreed fields and operations work |
| Validation | Unique Employee ID and appropriate input validation |
| Network | Application and database remain privately isolated |
| HTTPS | Client-facing traffic uses HTTPS |
| Database | Encryption and restricted access |
| IAM | Least-privilege access |
| Secrets | No hardcoded credentials |
| CI/CD | Repeatable deployment and rollback |
| Monitoring | Important failures generate alerts |
| Backup | Automated backup and PITR configured |
| Recovery | Restoration successfully tested |
| Security | Configuration and access review completed |
| Handover | Operational documentation delivered |

---

## 13. Known Limitations and Engineering Considerations

The current V1 environment is a foundational implementation and should not be interpreted as the completed client-ready architecture.

Important areas for redevelopment include:

| Area | Existing V1 | Target |
|---|---|---|
| Infrastructure | Initially provisioned manually | Terraform-managed |
| Application access | Initial HTTP deployment | HTTPS through ALB |
| Application hosting | Single EC2 | Private application instances across two AZs |
| Database | MySQL on EC2 | RDS MySQL Multi-AZ, subject to approval |
| Authentication | Initial application implementation | Individual invite-only authentication |
| Administration | SSH-based deployment | Restricted SSM-based administration |
| CI/CD | GitHub Actions with SSH | Controlled artifact-based deployment |
| Monitoring | Basic CPU alarm and SNS | Expanded application and infrastructure monitoring |
| Backup | Not yet validated against recovery objectives | Automated backups and tested restoration |
| Availability | Single-instance foundation | Multi-AZ target architecture |
| IaC | Initial manual implementation | Terraform |

### Additional production considerations

- TLS certificate management.
- Application health checks.
- Load Balancer target health.
- Database connection management.
- Database backup retention.
- Terraform state security and recovery.
- Deployment rollback.
- IAM role trust-policy validation.
- Application logging and audit trails.
- Cost monitoring and budget alerts.

These areas will be addressed and validated as part of V2 and V3.

---

## 14. Technology Stack

| Area | Technology |
|---|---|
| Cloud Provider | Amazon Web Services |
| AWS Region | ap-south-1 (Mumbai) |
| Networking | VPC, Subnets, Route Tables, Security Groups |
| Compute | Amazon EC2 |
| Load Balancing | Application Load Balancer |
| Database | Amazon RDS for MySQL (target) |
| Application | Python, Flask, Jinja |
| Web Server | Nginx |
| Application Server | Gunicorn |
| Database Client | PyMySQL |
| Infrastructure as Code | Terraform |
| Identity and Access | AWS IAM |
| Authentication | Managed identity solution (under evaluation) |
| Secrets Management | AWS Secrets Manager |
| Instance Administration | AWS Systems Manager |
| Monitoring | Amazon CloudWatch |
| Alerting | Amazon SNS |
| CI/CD | GitHub Actions |
| Version Control | Git / GitHub |
| Operating System | Ubuntu 24.04 LTS |

*The technology stack includes both existing V1 technologies and planned V2/V3 technologies. It does not imply that every listed component is already deployed.*

---

## 15. Engineering Principles and Key Learnings

Northstar demonstrates practical Cloud and DevOps engineering principles through implementation, troubleshooting, and infrastructure evolution.

Key principles:

**Network routing and Security Groups serve different purposes.**

A route provides a network path, while Security Groups determine whether traffic is permitted.

**A private subnet does not automatically require a NAT Gateway.**

Communication between resources in the same VPC can use the local VPC route.

**Security should be implemented at every infrastructure layer.**

Public entry points, application instances, and databases require separate access boundaries.

**IAM roles are preferable to long-lived AWS credentials for workloads.**

EC2 applications should use controlled IAM permissions rather than static access keys.

**Secrets should not be embedded in application source code.**

Sensitive configuration should be retrieved through an appropriate managed secrets solution.

**CI and CD are separate engineering concerns.**

Application validation should succeed before deployment begins.

**Multi-AZ deployment, backups, and disaster recovery solve different problems.**

High availability does not eliminate the need for tested recovery procedures.

**Infrastructure cleanup is part of engineering.**

Unused resources, unnecessary Security Group rules, and stale routes should be reviewed and removed.

**Cost and reliability must be evaluated together.**

Architecture decisions should be based on actual workload requirements rather than adopting complex infrastructure without justification.

---

## 16. Project Structure

The current application repository follows this structure:

```text
northstar-employee-portal/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── static/
│   └── style.css
│
├── templates/
│   ├── add.html
│   ├── base.html
│   ├── delete.html
│   ├── edit.html
│   ├── employees.html
│   └── home.html
│
├── app.py
├── requirements.txt
└── README.md
```

The Terraform infrastructure repository structure will be introduced and documented as part of V2.

---

## 17. Project Disclaimer

This repository is a sanitized portfolio recreation based on a real-world client implementation.

`Northstar Logistics Pte. Ltd.` is a fictional alias. All employee records used in the portfolio version are synthetic.

Real client names, personal information, credentials, AWS account identifiers, production IP addresses, and other identifying information are intentionally excluded.

The repository demonstrates practical Cloud and DevOps engineering through application deployment, AWS infrastructure, security, automation, monitoring, troubleshooting, and infrastructure redevelopment.

It is intended for technical demonstration and portfolio purposes and should not be interpreted as a complete production deployment or a guarantee of service availability.
