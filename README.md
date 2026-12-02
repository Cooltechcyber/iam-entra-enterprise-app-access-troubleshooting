# Microsoft Entra ID — Enterprise Application Access & SSO Troubleshooting

## Project Overview
Hands-on IAM Analyst lab investigating a simulated enterprise application access request in Microsoft Entra ID. The exercise demonstrates identity verification, least-privilege group-based access provisioning, enterprise application assignment review, audit log validation, and sign-in/SSO troubleshooting.

> **Lab scope:** All identities, approvals, and incident references are simulated. This project does not represent a production incident or confirmed authentication failure.

## Scenario — Simulated Ticket INC-009
A test identity, **SWilliams**, initially had a Management department profile and was not assigned to the **Northstar Finance Portal - LAB** enterprise application. The application required assignment and had the **SG-FIN-Financial-Analysts** group assigned to the **User** application role.

No matching sign-in records were found during the initial investigation, so an actual failed sign-in or specific Microsoft Entra error code was **not** established.

For the controlled lab, SWilliams was updated to a Finance / Financial Analyst profile to simulate an authorized departmental transfer, then added to the existing Finance security group. Approval was an explicit **simulation**, not a real-world authorization record.

## Environment
- Microsoft Entra ID admin center
- Enterprise application: `Northstar Finance Portal - LAB`
- Security group: `SG-FIN-Financial-Analysts`
- Test identity: `SWilliams`
- Application setting: **Assignment required = Yes**
- Existing group assignment: **User** role
- Single sign-on method: **Disabled** (SAML SSO not configured)

## Investigation and Remediation
1. Verified the test account was enabled and not initially a member of the Finance group.
2. Reviewed enterprise application sign-in logs; no matching events were returned.
3. Confirmed application assignment was required and the Finance group already had an application assignment.
4. Confirmed SWilliams was not directly assigned to the application.
5. Reviewed the test identity's initial department and job title.
6. Simulated a department transfer by changing the test account to **Finance / Financial Analyst**.
7. Added SWilliams to `SG-FIN-Financial-Analysts` rather than making an unnecessary direct application assignment.
8. Verified membership and the enterprise application's group assignment.
9. Reviewed the **Add member to group** audit event and confirmed **Success**.
10. Confirmed **Northstar Finance Portal - LAB** appeared under SWilliams' Applications.
11. Rechecked sign-in logs for the last 24 hours; **No results**.
12. Reviewed the SSO configuration; **Disabled** remained selected.

## Findings and Outcomes

| Check | Observed result |
| --- | --- |
| Account enabled | Verified |
| Initial Finance group membership | Absent |
| Application requires assignment | Yes |
| Finance group assigned to app | Verified, User role |
| Post-change Finance membership | Verified |
| Group membership audit event | Success |
| App visible under SWilliams' Applications | Verified |
| Post-change application sign-in logs | No results in the checked 24-hour window |
| SAML SSO configured | No; SSO method shown as Disabled |
| Successful application authentication | **Not verified** |

### Security Interpretation
The lab demonstrates **successful provisioning and verification of group-based enterprise application assignment**. It does **not** demonstrate a successful login, a resolved real-world sign-in error, or functioning SAML SSO. An application appearing in a user's application list does not by itself prove that end-to-end authentication succeeds.

## IAM Analyst Skills Demonstrated
- Microsoft Entra ID user and group administration
- Role-based and least-privilege access assignment
- Enterprise application assignment troubleshooting
- Audit trail verification
- Sign-in log investigation and evidence-based conclusions
- Distinguishing authorization/assignment from authentication and SSO configuration
- Structured incident documentation

## Evidence
The lab captured **13 screenshots**, to be organized under `screenshots/`. Screenshots should be reviewed and redacted before public upload to remove full UPNs, tenant identifiers, authentication details, and other sensitive information.

## Next Validation Steps
To demonstrate end-to-end sign-in in a future exercise, configure a working test application and its supported authentication/SSO integration, perform an authorized test login, and correlate the result with the relevant sign-in logs. Do not treat the current absence of sign-in records as a failed login.

---
**Portfolio context:** Educational lab performed using test identities and a simulated service ticket.
