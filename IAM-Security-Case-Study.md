# IAM Security Case Study — Enterprise Application Access & SSO Review

## Case Reference
- **Ticket:** INC-009 (simulated)
- **Environment:** Microsoft Entra ID lab tenant
- **Application:** Northstar Finance Portal - LAB
- **Identity:** SWilliams (test user)
- **Case type:** Enterprise application assignment investigation and group-based access provisioning
- **Authorization:** Simulated lab approval only; no production approval record

## 1. Scenario and Scope
The lab models an employee requiring access to an enterprise application. The test account initially had a Management / Office Manager profile, lacked Finance group membership, and was not directly assigned to the target enterprise application.

The application had **Assignment required = Yes**, and the Finance security group (`SG-FIN-Financial-Analysts`) was already assigned to the application with the **User** role. These conditions made missing group-based assignment a plausible explanation for missing application access, but **no actual denied sign-in was observed**. The investigation is therefore not evidence of a production outage, a reproduced error, or a confirmed root cause for a login failure.

## 2. Initial Investigation
| Control or evidence | Observation |
| --- | --- |
| User account status | Enabled |
| Initial job title and department | Office Manager / Management |
| Initial Finance group membership | Not present |
| Initial direct application assignment | Not present |
| Application assignment requirement | Yes |
| Existing application group assignment | SG-FIN-Financial-Analysts, User role |
| Initial sign-in logs | No matching records in the checked window |

**Analyst assessment:** The test identity did not meet the established group-based application assignment path. The absence of sign-in events prevented confirmation of a specific authentication or authorization error.

## 3. Least-Privilege Access Decision
A direct application assignment was considered, but the lab instead modeled a departmental transfer to Finance and reused the existing Finance security group. This avoids unnecessary parallel assignment paths and demonstrates the importance of checking organizational role alignment before granting departmental access.

Because SWilliams is a **test user**, the department and job title were deliberately changed to **Finance / Financial Analyst** for the simulation. In a production environment, both the HR-driven identity change and the access request would require appropriate authorization and verification; the lab did not obtain or document actual approvals.

## 4. Lab Remediation
1. Updated SWilliams' department to **Finance** and job title to **Financial Analyst**.
2. Added the test identity to `SG-FIN-Financial-Analysts`.
3. Confirmed the identity appeared in the group's Members list.
4. Reconfirmed the group was assigned to **Northstar Finance Portal - LAB**.
5. Reviewed the **Add member to group** audit event; its status was **Success**.
6. Opened SWilliams' Applications view and confirmed **Northstar Finance Portal - LAB** appeared.

These checks establish that the group membership change was recorded and that the application's assignment was visible to the test identity. They do not prove an end-to-end sign-in.

## 5. Post-Change Validation
| Validation | Result | Interpretation |
| --- | --- | --- |
| Finance group membership | Verified | Group-based access path established |
| Group membership audit event | Success | Directory change recorded |
| Enterprise application shown under user's Applications | Yes | Assignment visibility verified |
| Application sign-in logs, last 24 hours | No results | No matching authentication event observed |
| Single sign-on method | Disabled | SAML SSO was not configured |
| Successful application login | Not tested/verified | Authentication outcome remains unknown |

**Caution:** The **Disabled** selection on the application's Single sign-on configuration page is not, by itself, evidence that the Entra account is disabled. The user account was enabled. The lab did not validate a functional application sign-in endpoint or complete an SSO flow.

## 6. Security Findings
**Finding A — Missing initial group-based assignment.** The test identity was not initially in the group assigned to the application. The lab addressed this by aligning the test identity's simulated Finance role and adding the identity to the existing group.

**Finding B — Auditability of access changes.** The group membership change produced a successful Entra audit event, supporting change traceability.

**Finding C — Authentication evidence gap.** Sign-in logs returned no matching events after provisioning. The lab cannot claim a successful login or diagnose a specific sign-in failure.

**Finding D — SSO configuration boundary.** SAML SSO was not configured. Enterprise application assignment and authentication configuration are distinct controls and must be evaluated separately.

## 7. Outcome and Case Status
**Group-based application assignment: Provisioned and verified.**

**End-to-end authentication/SSO: Unverified.**

The simulated access provisioning portion of INC-009 is complete. The overall application sign-in experience cannot be marked as successfully restored because no sign-in attempt or success event was observed.

## 8. Recommended Follow-Up
- Use a working test application with a supported sign-in/SSO integration.
- Obtain and document simulated or real approval appropriate to the exercise.
- Execute an authorized sign-in test and record the exact result.
- Correlate the test with Microsoft Entra sign-in logs and any relevant error code.
- Confirm the intended assignment path remains least-privileged and remove unnecessary direct assignments.
- Preserve redacted screenshots and timestamps as evidence.

## 9. Evidence Index
The following screenshots were captured locally for this lab and should be redacted before public publication:

| # | Screenshot | Purpose |
| --- | --- | --- |
| 01 | `01-employee-account-status-verification.png` | Enabled test identity |
| 02 | `02-employee-missing-finance-group-membership.png` | Initial group membership gap |
| 03 | `03-enterprise-application-signin-log-investigation.png` | Initial sign-in log review |
| 04 | `04-enterprise-application-assignment-required.png` | Assignment required setting |
| 05 | `05-enterprise-application-finance-group-assignment.png` | Existing Finance group assignment |
| 06 | `06-employee-missing-application-assignment.png` | Initial application assignment gap |
| 07 | `07-employee-finance-department-update.png` | Simulated department/job change |
| 08 | `08-finance-security-group-access-provisioned.png` | Group membership after provisioning |
| 09 | `09-enterprise-application-group-assignment-verified.png` | Application group assignment review |
| 10 | `10-finance-group-membership-audit-log.png` | Successful audit event |
| 11 | `11-employee-enterprise-application-access-verified.png` | Application visible for test identity |
| 12 | `12-post-remediation-signin-log-review.png` | No post-change sign-in results |
| 13 | `13-enterprise-application-sso-configuration-review.png` | SSO method Disabled |

---
*Educational IAM portfolio case study. Test user, simulated ticket, and simulated approval; no production incident is asserted.*
