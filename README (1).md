# Basic Employee Onboarding (AD)(RBAC)

Active Directory infrastructure rebuild for a fictional company, **Northstar Medical Group**. This project covers domain setup, organizational structure, user provisioning, Role-Based Access Control (RBAC) implementation, and a real incident resolution — documented end to end.

---

## Problem Statement

Northstar Medical Group had been relying on an external Managed Service Provider (MSP) that left its Active Directory environment mismanaged and undocumented. There was no organizational structure — users, groups, and permissions were handled manually and inconsistently, with access granted on a per-user basis and no repeatable onboarding process. As a healthcare organization subject to HIPAA, this was a serious risk: without role-based access boundaries, there was no reliable way to ensure sensitive employee and departmental records were restricted to the right people. With no documentation to audit against, the environment needed to be rebuilt from the ground up with structure, least-privilege access, and clear records.

## Solution Overview

I built a new Active Directory domain (**NMG.com**) and promoted a domain controller from scratch. I designed a department-based Organizational Unit (OU) structure — Finance, HR, IT, and Operations — to separate policy and administration by function. Inside each OU I created a global security group and implemented a flat RBAC model where access is granted to **groups, not individuals**, making provisioning as simple as placing a user in the correct OU and group. I then provisioned 15 user accounts using a consistent naming convention (first initial + last name) and standardized attributes (UPN, department, job title). When an access issue surfaced (ticket NMG-0047), I diagnosed and resolved a dual root cause — wrong OU placement *and* wrong group membership — and documented it with full root cause analysis. The result is a structured, auditable, least-privilege environment that supports fast, repeatable onboarding.

## Video Walkthrough

*Coming soon* — a 5–7 minute walkthrough of the environment, the AD structure, and the NMG-0047 resolution. Link will be added here once recorded.

`[VIDEO LINK PLACEHOLDER]`

## Tools Used

* Windows Server (Active Directory Domain Services)
* Active Directory Users and Computers (ADUC)
* Group Policy
* Virtualization: Proxmox / VirtualBox / UTM *(update to match your setup)*
* RBAC (Role-Based Access Control)
* GitHub

## Project Timeline

| Day | Focus |
| :--- | :--- |
| Day 1 | Domain creation and domain controller promotion |
| Day 2 | Organizational unit and security group design |
| Day 3 | User provisioning and RBAC implementation |
| Day 4 | Incident response and resolution (NMG-0047) |
| Day 5 | Documentation and case study packaging |

## Key Accomplishments

* Built the **NMG.com** domain from scratch and promoted the domain controller
* Designed a department-based OU structure (Finance, HR, IT, Operations)
* Implemented RBAC with a global security group mapped to each department
* Provisioned **15 user accounts** with consistent naming conventions and standardized attributes
* Diagnosed and resolved a **multi-cause access issue** (wrong OU + wrong group membership)
* Documented the full incident resolution with root cause analysis (NMG-0047)

## Repository Structure

```
Basic-Employee-Onboarding-AD-RBAC/
├── README.md                    # Full project story (start here)
├── /Documentation
│   ├── Domain Config File        # Day 1 — domain name, DC name, static IP, date
│   ├── Security Group Doc         # Day 2 — OUs, security groups, purpose of each
│   ├── User List Documentation    # Day 3 — 15 users: usernames, UPNs, dept, titles, groups
│   └── RBAC-Structure.md          # Department → OU → Group → Users → Access mapping
├── /Screenshots
│   ├── Day1-*.png                 # Domain, Server Manager, dcdiag results
│   ├── Day2-*.png                 # OUs and security groups
│   ├── Day3-*.png                 # Users and group memberships, expanded tree
│   └── Day4-*.png                 # Jane's wrong OU, corrected OU, corrected group
└── /Incident-Reports
    └── NMG-0047-Resolution.txt    # Day 4 — full ticket resolution write-up
```

---

*This case study documents a fictional environment built for training and portfolio purposes.*
