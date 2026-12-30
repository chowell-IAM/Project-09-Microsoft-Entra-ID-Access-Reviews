# Project 09 – Microsoft Entra ID Access Reviews

## 1. Project Overview

This hands-on Identity and Access Management (IAM) and Identity Governance and Administration (IGA) project demonstrates how organizations can validate existing access permissions, prevent privilege creep, and automatically remediate unnecessary group memberships.

The project simulates a real-world employee department transfer in which an employee moves from Finance to Human Resources but retains access associated with their previous department.

Through access certification, business-driven reviewer decisions, automated remediation, and audit log verification, this project demonstrates the complete access review lifecycle.

## 2. Project Objectives

- Configure Microsoft Entra ID Access Reviews.
- Simulate an employee department transfer (Mover scenario).
- Identify unnecessary access and privilege creep.
- Perform access certification using the My Access portal.
- Evaluate system-generated access recommendations.
- Document business justification for access decisions.
- Configure automated access remediation.
- Verify successful group membership removal.
- Preserve legitimate access.
- Collect audit evidence for governance and compliance.
- Understand separation of duties between IAM administrators and business reviewers.

## 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Identity and access management |
| Microsoft Entra ID P2 | Access review licensing |
| Microsoft Entra Identity Governance | Access review configuration |
| Microsoft My Access | Access certification and reviewer decisions |
| Microsoft Entra Security Groups | Role-based group membership |
| Microsoft Entra Audit Logs | Audit evidence and accountability |
| GitHub | Technical documentation and project portfolio |
| Mermaid | Access governance workflow visualization |

## 4. Business Scenario

Taylor Brooks is an employee who recently transferred from the Finance department to Human Resources.

As part of the department transfer, Taylor was assigned membership in the Human Resources security group.

However, Taylor's existing Finance security group membership was intentionally retained to simulate a common enterprise identity governance issue known as privilege creep.

### Initial Group Membership

| Employee | Security Group | Business Requirement |
|---|---|---|
| Taylor Brooks | SG-Finance-Employees | No longer required |
| Taylor Brooks | SG-HR-Employees | Required |

The objective was to identify and remove unnecessary Finance group membership through an access review without affecting legitimate Human Resources group membership.

## 5. Lab Environment

### Security Groups

| Group Name | Purpose |
|---|---|
| SG-Finance-Employees | Finance department membership |
| SG-HR-Employees | Human Resources department membership |

### Finance Group Members

| User | Simulated Business Requirement |
|---|---|
| Marcus Johnson | Continued Finance access required |
| Taylor Brooks | Finance access no longer required |
| Taylor Reed | Continued Finance access required |

### Administrative and Reviewer Account

| Account | Responsibility |
|---|---|
| IAM Lab Administrator | Access review configuration and certification |

Microsoft Entra ID P2 trial licensing was verified before configuring the access review.

This project was performed in a controlled lab environment using simulated employee identities and business requirements.

## 6. Access Review Configuration

The access review was created through Microsoft Entra Identity Governance.

### Navigation

Microsoft Entra Admin Center > Identity Governance > Access Reviews > New Access Review

### Review Configuration

| Setting | Configuration |
|---|---|
| Review Name | AR-01-Finance-Mover-Access-Review |
| Review Template | Resource Review |
| Resource Type | Teams + Groups |
| Review Scope | Select Teams + Groups |
| Selected Group | SG-Finance-Employees |
| User Scope | All Users |
| Multi-Stage Review | Disabled |
| Reviewer Type | Selected Users or Groups |
| Assigned Reviewer | IAM Lab Administrator |
| Duration | 3 Days |
| Recurrence | One Time |
| Start Date | December 30, 2026 |
| Scheduled End Date | January 2, 2027 |

### Completion and Advanced Settings

| Setting | Configuration |
|---|---|
| Auto Apply Results to Resource | Enabled |
| If Reviewers Do Not Respond | No Change |
| No Sign-In Within 30 Days | Enabled |
| Justification Required | Enabled |
| Email Notifications | Enabled |
| Reminders | Enabled |

The access review was successfully created and verified as Active before certification began.

## 7. Access Certification Using My Access

The designated reviewer signed into the Microsoft My Access portal to perform the access certification.

Portal: https://myaccess.microsoft.com

The IAM Lab Administrator was assigned as the reviewer for the Finance security group.

The reviewer evaluated each user's continued business need for Finance group membership.

| User | System Recommendation | Reviewer Decision |
|---|---|---|
| Marcus Johnson | Deny | Approved |
| Taylor Brooks | Approve | Denied |
| Taylor Reed | Deny | Approved |

The reviewer made decisions based on simulated business requirements rather than automatically accepting system-generated recommendations.

## 8. Business Justification and Reviewer Decisions

Taylor Brooks recently transferred from Finance to Human Resources.

Although Microsoft Entra ID recommended approving continued access based on recent sign-in activity, the reviewer determined that Finance access was no longer required.

### Denial Justification

> Employee transferred from Finance to Human Resources. Finance group membership is no longer required based on current job responsibilities and the principle of least privilege.

Marcus Johnson and Taylor Reed retained their Finance group memberships based on the simulated business requirements.

Microsoft Entra ID recommended denying continued access for these two users based on inactivity. However, their simulated job responsibilities required continued Finance group membership.

This demonstrates that authentication activity alone does not establish or eliminate a legitimate business need for continued access.

System-generated recommendations support the certification process but do not replace informed business decisions.

## 9. Automated Access Remediation

The access review was configured with the following setting enabled:

**Auto apply results to resource**

After all reviewer decisions were recorded, the IAM Lab Administrator stopped the access review to initiate early completion.

Microsoft Entra ID automatically processed the review decisions and removed Taylor Brooks from the Finance security group.

### Remediation Results

| Setting | Result |
|---|---|
| User | Taylor Brooks |
| Review Outcome | Denied |
| Apply Result | Success |
| Remediation Status | Successfully removed from membership |
| Affected Group | SG-Finance-Employees |

No manual group membership removal was required.

Stopping the review initiated completion. The enabled automatic application setting allowed Microsoft Entra ID to apply the recorded access decisions.

## 10. Post-Remediation Validation

Following automated remediation, Taylor Brooks' group memberships were reviewed in Microsoft Entra ID.

### Before Access Review

| Security Group | Membership |
|---|---|
| SG-Finance-Employees | Active |
| SG-HR-Employees | Active |

### After Access Review

| Security Group | Membership |
|---|---|
| SG-Finance-Employees | Removed |
| SG-HR-Employees | Retained |

The results confirmed that unnecessary Finance group membership was successfully removed while legitimate Human Resources group membership remained intact.

This demonstrates targeted access remediation and enforcement of least privilege at the security group membership level.

## 11. Audit Logs and Compliance Evidence

Microsoft Entra ID audit logs were reviewed to validate the access certification and automated remediation process.

### Reviewer Decision Audit Event

| Field | Result |
|---|---|
| Activity Type | Deny Decision |
| Category | Policy |
| Status | Success |
| Actor Type | User |
| Reviewer | IAM Lab Administrator |
| Date | December 30, 2026 |
| Time | Approximately 12:49 PM CST |

### Automated Remediation Audit Event

| Field | Result |
|---|---|
| Activity Type | Remove Member from Group |
| Category | GroupManagement |
| Service | Core Directory |
| Status | Success |
| Actor Type | Application |
| Application | Request Approvals Read Platform |
| Date | December 30, 2026 |
| Time | Approximately 1:10 PM CST |

The audit logs demonstrated that the reviewer recorded the denial decision and that an application subsequently performed the group membership removal.

### Audit Evidence Collected

- Reviewer identity
- Date and time of the decision
- Business justification
- Access review outcome
- Automated group membership removal
- Successful remediation status
- Target user and group identifiers
- Application actor responsible for remediation

This provides traceability and accountability for access governance activities.

## 12. Separation of Duties

In a production enterprise environment, IAM administrators and business reviewers typically perform different responsibilities.

| Role | Responsibility |
|---|---|
| IAM Administrator | Configure and manage access reviews |
| Business Manager | Validate continued business need |
| Application or Group Owner | Certify resource access |
| Microsoft Entra ID | Apply configured remediation decisions |
| Security and Compliance | Review audit evidence and governance controls |

### IAM Administrator Responsibilities

- Identify resources requiring access certification.
- Configure access review scope and frequency.
- Assign appropriate business reviewers.
- Configure remediation settings.
- Monitor access review completion.
- Validate remediation results.
- Maintain audit evidence.

### Business Reviewer Responsibilities

- Sign into the Microsoft My Access portal.
- Review assigned users and their existing access.
- Determine whether continued access is required.
- Approve or deny continued access.
- Document business justification.
- Complete assigned access certifications.

A designated business manager can sign into the My Access portal using their standard organizational account to perform access certification.

The manager does not need administrative privileges solely to perform an assigned access review.

Once the review is completed, Microsoft Entra ID can automatically remove denied group memberships when automatic application of results is enabled.

For this lab, the IAM Lab Administrator performed both administrative and reviewer responsibilities to demonstrate the complete workflow.

In production, these responsibilities can be assigned to separate individuals to support separation of duties and independent access certification.

## 13. Access Review Workflow

```mermaid
flowchart TD
    A[Employee transfers from Finance to HR] --> B[HR group membership assigned]
    B --> C[Existing Finance membership retained]
    C --> D[Potential privilege creep identified]
    D --> E[IAM administrator creates access review]
    E --> F[Designated reviewer signs into My Access]
    F --> G{Continued business need?}
    G -->|Yes| H[Approve continued access]
    G -->|No| I[Deny continued access]
    H --> J[Complete access review]
    I --> K[Document business justification]
    K --> J
    J --> L[Entra ID automatically applies results]
    L --> M[Finance membership removed for Taylor Brooks]
    M --> N[Verify HR membership retained]
    N --> O[Validate audit logs]
    O --> P[Access governance lifecycle completed]
```

## 14. Security and Governance Concepts Demonstrated

- Identity and Access Management (IAM)
- Identity Governance and Administration (IGA)
- Access Reviews and Access Certification
- Joiner, Mover, and Leaver Lifecycle Management
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Privilege Creep Prevention
- Automated Access Remediation
- Separation of Duties
- Business-Driven Access Decisions
- Audit Logging and Accountability
- Continuous Access Governance
- Access Recertification
- Compliance Evidence Collection

## 15. Enterprise Business Value

Organizations frequently encounter situations where employees transfer between departments but retain access associated with their previous responsibilities.

Over time, this can result in privilege creep, unnecessary permissions, increased security exposure, and compliance concerns.

Microsoft Entra ID Access Reviews help organizations:

- Identify unnecessary group memberships.
- Validate access against current business requirements.
- Assign access certification responsibilities to business owners.
- Reduce manual administrative effort.
- Automate the removal of unnecessary access.
- Maintain evidence for security and compliance audits.
- Support periodic access certification campaigns.
- Reduce the risk of excessive permissions.
- Improve identity lifecycle governance.
- Strengthen accountability for access decisions.

### Real-World Application

An organization could configure recurring quarterly access reviews for departmental security groups.

Department managers or designated resource owners would review existing memberships and determine whether employees still require access based on their current job responsibilities.

Once the reviews are completed, Microsoft Entra ID could automatically remediate denied memberships according to the configured completion settings.

This approach reduces dependence on manual access removal requests and provides a structured governance process for identifying unnecessary permissions.

Access reviews complement timely Joiner, Mover, and Leaver processes rather than replacing them.

## 16. Project Evidence

Screenshots documenting the configuration, certification, remediation, and validation processes are maintained in the screenshots directory.

[View Project Screenshots](./screenshots/)

### Evidence Collected

- Microsoft Entra Identity Governance Access Reviews portal
- Employee group memberships before remediation
- Access review resource selection
- Finance security group selection
- Reviewer assignment and recurrence settings
- Automated remediation settings
- Access review creation
- Active access review
- Microsoft My Access pending access review
- Finance group members awaiting certification
- Reviewer denial justification
- Individual reviewer decision
- Completed reviewer decisions
- Access review results
- Reviewer decision audit logs
- Business justification details
- Access review completion
- Successful automated group membership removal
- Employee group memberships after remediation
- Automated remediation audit logs
- Application actor responsible for remediation
- Audit log target information

Sensitive identifiers have been redacted from published evidence where appropriate.

## 17. Lessons Learned

- Granting access is only one part of identity lifecycle management.
- Access must be periodically evaluated against current business requirements.
- Employee department transfers can introduce privilege creep.
- Recent sign-in activity does not necessarily justify continued access.
- Inactivity does not automatically establish that access is unnecessary.
- System-generated recommendations assist reviewers but do not replace business judgment.
- Business reviewers can perform assigned access certifications without administrative privileges.
- Automated remediation reduces manual administrative effort.
- Stopping an access review early initiates completion rather than independently removing group memberships.
- Automatic application of results enables Microsoft Entra ID to enforce recorded access decisions.
- Audit logs provide accountability and evidence of successful access removal.
- Access reviews help address privilege creep during employee department transfers.
- Separation of administrative and business responsibilities strengthens identity governance.

## 18. Project Conclusion

This project successfully demonstrated an end-to-end Microsoft Entra ID access review within a controlled IAM lab environment.

An employee department transfer was simulated, unnecessary Finance group membership was identified, reviewer decisions were documented, and automated access remediation was successfully performed.

Post-remediation validation confirmed that Taylor Brooks retained Human Resources group membership while Finance group membership was removed.

Microsoft Entra ID audit logs provided additional evidence of the reviewer decision and successful automated remediation.

### Final Project Results

| Validation | Result |
|---|---|
| Employee Mover Scenario | Successful |
| Access Review Configuration | Successful |
| Reviewer Assignment | Successful |
| Access Certification | Successful |
| Business Justification | Documented |
| Automated Remediation | Successful |
| Finance Group Membership Removal | Verified |
| HR Group Membership Retention | Verified |
| Reviewer Decision Audit Evidence | Verified |
| Automated Remediation Audit Evidence | Verified |

This project strengthened my practical understanding of Identity Governance and Administration, access certification, identity lifecycle management, least privilege, automated remediation, and enterprise access governance.

It also reinforced the importance of validating access throughout the employee lifecycle rather than focusing exclusively on initial provisioning and termination.


## 19. Screenshot Evidence

The following screenshot evidence documents the complete access review lifecycle, including configuration, reviewer decisions, business justification, automated remediation, and audit validation.

[View All 22 Project Screenshots](./screenshots/)

| Screenshots | Evidence |
|---|---|
| 9-01 | Mover scenario before access review |
| 9-02 to 9-08 | Access review configuration and activation |
| 9-09 to 9-13 | My Access certification and reviewer decisions |
| 9-14 to 9-16 | Review results, audit activity and business justification |
| 9-17 to 9-18 | Review completion and automated remediation |
| 9-19 | Mover scenario after access review |
| 9-20 to 9-22 | Automated group removal audit evidence |

---
## Author

**Corey Howell**

- CompTIA Security+ Certified
- 28 Years of Enterprise IT Experience
- Enterprise IAM Operations Experience
- Microsoft Entra ID Hands-On Projects
- Identity Governance and Administration
- Continuous Cybersecurity and IAM Professional Development

[GitHub Portfolio](https://github.com/chowell-IAM)

[LinkedIn Profile](https://www.linkedin.com/in/corey-howell-373925181)

---

**Never stop learning. Never stop growing.**
