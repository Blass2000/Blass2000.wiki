# Sample Statement of Work

> A concise Statement of Work excerpt for transitioning from on-premises Active Directory and file services to a Microsoft 365 cloud-native environment.A great SOW would typically have; Scope, Assumptions, dependecies, Deliverables, Acceptance Criteria, Timeline , Risk and Change Control. I typlically also include a section for signatures and where possible- dual sig sign=off. 

---

## Overview

The Client currently operates in a hybrid environment in which on-premises Active Directory is synchronized with Microsoft 365, endpoints are domain-joined, and users access shared data through mapped drives hosted on an on-premises file server.

This engagement will modernize the environment by:
- eliminating dependency on on-premises identity and file infrastructure,
- joining in-scope endpoints to **Microsoft Entra ID**,
- migrating designated file shares to **SharePoint Online**,
- and preparing the environment for decommissioning the legacy on-premises servers.

The objective of this work is to improve mobility, simplify management, reduce infrastructure overhead, and position the Client for a cloud-first operating model.

---

## Scope Services

- Assessment of current hybrid identity and file share environment  
- Planning and execution of endpoint transition from Active Directory join to Entra ID join  
- Migration of agreed-upon file shares and mapped drive content to SharePoint Online  
- Validation of access, permissions, and core user functionality after migration  
- Support for decommissioning readiness of legacy on-premises servers  

---

## Assumptions

- The Client will provide appropriate Microsoft 365 and Entra licensing required for the target-state solution.
- The Client will identify and confirm all in-scope users, devices, data locations, and business owners before migration execution.
- Existing file share permissions, folder ownership, and access expectations will be reviewed and approved by the Client prior to migration.
- Line-of-business applications that depend on on-premises Active Directory, legacy authentication methods, or mapped drives are either out of scope or will be identified in advance for separate review.
- Client stakeholders and designated power users will be available during migration, testing, and sign-off windows.
- Endpoint hardware and operating systems are supported for Entra ID join and Microsoft 365 access.
- Internet connectivity and network performance are sufficient to support cloud authentication, SharePoint access, and file migration activity.
- Data cleanup, archival decisions, and removal of obsolete content are the responsibility of the Client unless explicitly included elsewhere in the agreement.

---

## Acceptance Criteria

The services described in this excerpt will be considered accepted when all of the following conditions have been met:

1. **Identity Transition**  
   In-scope users can successfully authenticate to Microsoft 365 using the agreed target identity model without requiring routine dependence on on-premises Active Directory for normal business operations.

2. **Endpoint Transition**  
   In-scope devices included in the project have been successfully joined to Microsoft Entra ID and validated for user login and Microsoft 365 resource access.

3. **File Migration Completion**  
   Agreed-upon file content has been migrated to SharePoint Online, and designated users can access the migrated content from the approved target locations.

4. **Permissions Validation**  
   Access to migrated content reflects the approved security and access design, with no unresolved critical access failures for in-scope users.

5. **Functional Validation**  
   The Client has completed user acceptance validation for agreed core workflows, including authentication, document access, and collaboration access.

6. **Sign-Off**  
   The Client provides written confirmation that the in-scope migration deliverables have been completed in accordance with this excerpt.

---

## Change Control

Any change to the agreed scope, schedule, assumptions, deliverables, migration sequence, or technical requirements will be managed through formal change control.

A change request may be initiated by either party when:
- additional users, devices, file shares, or departments are introduced,
- new application dependencies or remediation requirements are discovered,
- legacy permissions require substantial redesign,
- data volume or complexity materially exceeds the original estimate,
- or the Client requests work not expressly described in this excerpt.

Each change request will include:
- a description of the requested change,
- business justification,
- impact to timeline,
- impact to cost,
- impact to resources,
- and any associated risks or dependencies.

No out-of-scope work will begin until the change request has been reviewed and approved by authorized representatives of both parties.

---

## Exclusions

Unless specifically stated elsewhere, the following are excluded from this excerpt:
- remediation of legacy applications,
- redesign of business processes,
- advanced records management or SharePoint information architecture beyond agreed migration structure,
- custom development,
- and post-project managed support beyond the defined stabilization period.

---

## Success Statement

Upon completion, the Client will have a modernized Microsoft 365-aligned environment with cloud-based identity, Entra-joined endpoints, and file access delivered through SharePoint Online rather than legacy mapped drives and on-premises server infrastructure.