# GCP UI-Only Architecture Reference Project

## Project Overview
This repository contains a **UI-only, design-first Google Cloud reference project** created using the Google Cloud Console without enabling billing or deploying paid resources.

The purpose of this project is to demonstrate **Cloud Architect–level thinking** around:
- Secure project onboarding
- Identity and Access Management (IAM)
- Service account strategy
- Organization policies and governance
- Infrastructure provisioning design (Terraform-ready)

This approach mirrors how consultants and partner engineers typically engage with clients during **early architecture, security, and governance phases**.

---

## Project Details
- **Project Name:** e2e-ui-demo
- **Project ID:** e2e-ui-demo
- **Organization:** rajesh-r718-org (Cloud Identity)
- **Billing:** Not enabled
- **Approach:** Google Cloud Console (UI only)

---

## Objectives
- Create a GCP project attached to an Organization
- Establish a minimal and secure IAM baseline
- Separate human and machine identities
- Model how Terraform would provision resources
- Review key organization-level security guardrails
- Avoid cost while maintaining production-aligned design

---

## Step 1: Project Creation & Organization Attachment
The project was created via the Google Cloud Console and attached to an existing Cloud Identity organization.

**Why this matters**
- Organization attachment enables:
  - Organization Policies
  - Centralized IAM
  - Policy inheritance
- This setup closely resembles real enterprise and partner environments.

---

## Step 2: IAM Baseline Configuration

### IAM Model
| Identity | Role | Purpose |
|--------|------|--------|
| Project owner (human) | Owner | Project bootstrap, IAM, governance |
| Demo user | Viewer | Read-only access |
| Application service account | Viewer (initial) | Non-human workload identity |

### Design Principles
- Least privilege by default
- No Editor access for human users
- Infrastructure changes are intended to be executed by service accounts

---

## Step 3: Service Account Strategy

### Application Service Account
- **Name:** app-service-account
- **Purpose:** Represents application workloads
- **Keys:** None (key-based authentication avoided)

**Rationale**
- Workloads should never use human identities
- Reduces risk of credential leakage
- Aligns with Google Cloud security best practices

---

## Step 4: Terraform Execution Model (Design)

Infrastructure provisioning is **designed** (not executed) using Terraform.

### Intended Model
- Terraform runs as a **dedicated service account**
- Humans only trigger executions (CI/CD or local)
- Terraform is **not granted Owner**

### Planned Terraform Identity
- **Service Account:** terraform-runner
- **Role (demo):** Editor
- **Reason:** Allows resource creation without IAM or billing control

> In production, Editor would be replaced by fine-grained or custom IAM roles.

---

## Step 5: API Enablement
The following APIs are explicitly enabled or planned:
- Cloud Resource Manager API
- Identity and Access Management (IAM) API

**Why**
- Required for project metadata and IAM operations
- APIs are enabled intentionally to reduce attack surface

---

## Step 6: Organization Policies & Governance

The following organization policies were reviewed at the project level:

### Disable Service Account Creation
- Constraint: iam.managed.disableServiceAccountCreation
- Status: Not enforced

**Purpose**
- Prevent uncontrolled service account sprawl in regulated environments

---

### Restrict External IPs for VM Instances
- Constraint: compute.managed.vmExternalIpAccess
- Status: Not enforced

**Purpose**
- Enforce private-by-default compute
- Reduce exposure to the public internet

---

### Restrict Non-CMEK Resource Creation
- Constraint: gcp.restrictNonCmekServices
- Status: Allowed (default)

**Purpose**
- Enforce customer-managed encryption keys for sensitive services in regulated workloads

---

## Security Posture Summary

### Implemented
- Organization-attached project
- Least-privilege IAM baseline
- Non-human identities via service accounts
- No service account keys
- Explicit API enablement

### Designed (Not Enforced)
- External IP restrictions
- CMEK enforcement
- Fine-grained IAM roles
- Terraform-based provisioning via CI/CD

---

## Why UI-Only?
This project intentionally avoids Terraform and deployments to:
- Focus on **architecture and governance decisions**
- Eliminate cost and billing risk
- Demonstrate Console proficiency
- Serve as a reference foundation for IaC adoption

---

## How This Maps to Real Consulting Work
This project reflects:
- Client environment onboarding
- IAM and identity modeling
- Security guardrail definition
- Pre-deployment architecture reviews
- Terraform execution planning

It is suitable for:
- Partner organization interviews
- Freelance consulting portfolios
- Architecture walkthroughs with clients

---

## Future Enhancements
- Convert design to Terraform modules
- Add CI/CD using Workload Identity Federation
- Enable billing with strict budgets
- Deploy minimal workloads (Cloud Run / GKE)

---

## Author
**Rajesh Rajamanickam**  
Google Cloud Professional Cloud Architect
