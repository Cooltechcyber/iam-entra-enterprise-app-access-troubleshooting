# Project 9 — Screenshot Evidence Index

**Lab:** Microsoft Entra ID Enterprise Application Access & SSO Troubleshooting  
**Simulated ticket:** INC-009  
**Test user:** SWilliams  
**Enterprise application:** Northstar Finance Portal - LAB

This directory is intended for **13 redacted screenshots** documenting an educational IAM Analyst lab. The filenames below are the expected evidence files; listing them does **not** mean the images have already been uploaded or independently reviewed.

## Phase 1 — Baseline Investigation

| # | Screenshot | Evidence purpose |
|---|---|---|
| 01 | `01-employee-account-status-verification.png` | Confirm the test identity is enabled |
| 02 | `02-employee-missing-finance-group-membership.png` | Show the initial Finance group membership gap |
| 03 | `03-enterprise-application-signin-log-investigation.png` | Document initial sign-in log review and lack of matching events |
| 04 | `04-enterprise-application-assignment-required.png` | Confirm the application requires assignment |
| 05 | `05-enterprise-application-finance-group-assignment.png` | Show the existing Finance group assignment |
| 06 | `06-employee-missing-application-assignment.png` | Show the initial lack of an application assignment for the test user |

## Phase 2 — Simulated Role Change and Access Provisioning

| # | Screenshot | Evidence purpose |
|---|---|---|
| 07 | `07-employee-finance-department-update.png` | Document simulated transfer to Finance / Financial Analyst |
| 08 | `08-finance-security-group-access-provisioned.png` | Verify SWilliams appears in the Finance security group |
| 09 | `09-enterprise-application-group-assignment-verified.png` | Reconfirm the Finance group is assigned to the application |

## Phase 3 — Audit and Post-Change Verification

| # | Screenshot | Evidence purpose |
|---|---|---|
| 10 | `10-finance-group-membership-audit-log.png` | Document successful Add member to group audit event |
| 11 | `11-employee-enterprise-application-access-verified.png` | Show the application listed under the test user's Applications |
| 12 | `12-post-remediation-signin-log-review.png` | Document no matching sign-in events in the checked 24-hour window |
| 13 | `13-enterprise-application-sso-configuration-review.png` | Show the Single sign-on method as Disabled |

## Evidence Interpretation
- **Verified:** Group membership change, successful audit event, and application assignment visibility.
- **Not verified:** End-to-end application authentication, a specific login failure, or functioning SAML SSO.
- **Scope:** Test identity and simulated ticket/approval, not a production incident.

## Before Uploading
Review each screenshot and redact full user principal names, tenant identifiers, email addresses, authentication tokens/codes, and any other sensitive details. Keep enough context visible to demonstrate the stated control. Do not publish screenshots that contain secrets.

See the [project README](../README.md) and [IAM Security Case Study](../IAM-Security-Case-Study.md) for the full narrative.
