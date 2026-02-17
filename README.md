# iam-lifecycle-architecture
Enterprise IAM Joiner-Mover-Leaver architecture demonstrating lifecycle provisioning, governance, and access control workflows using SailPoint, AD, and ServiceNow concepts.

## Overview
This project demonstrates a high-level architecture for Identity Lifecycle Management in an enterprise environment.  

The lifecycle process ensures that users receive the right access at the right time and that access is modified or removed as roles and employment status change.

---

## Lifecycle Phases

### Joiner
When a new employee or contractor joins:
- Identity is created from authoritative source (HR or ServiceNow)
- Account provisioning is triggered
- Default access is assigned based on role or department

---

### Mover
When a user changes role or department:
- Access is re-evaluated
- New entitlements are provisioned
- Unnecessary access is removed

---

### Leaver
When a user leaves:
- Accounts are disabled or removed
- Access is revoked
- Audit logs and compliance checks are updated

---

## High-Level Architecture

Authoritative Source (HR / ServiceNow)  
→ Identity Governance Platform  
→ Provisioning to Target Systems (AD, SaaS, Databases)  
→ Access Reviews & Certifications  
→ Logging and Audit Reporting  

---

## Tools & Technologies
- SailPoint IdentityNow / IIQ  
- Active Directory  
- ServiceNow  
- REST APIs  
- PowerShell automation  

---

## Security & Governance Value
- Enforces least privilege
- Reduces orphan and stale accounts
- Improves audit readiness
- Standardizes access provisioning workflows

---

## Future Enhancements
- Risk-based access provisioning
- Automated role mining
- Identity threat detection integration

## Architecture Diagram
See the lifecycle architecture diagram in:
IAM_Lifecycle_Architecture_Diagram.pptx

