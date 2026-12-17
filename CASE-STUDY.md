# IAM Case Study: AJET Labs Ltd

A fictional company with two departments (Finance and IT), used to demonstrate role-based access control, joiner-mover-leaver and access reviews in a Microsoft Entra ID tenant. It follows my Active Directory lab, which covered the same lifecycle on Windows Server.

## Company model
| Department | Example role | Group | Access (design) |
|---|---|---|---|
| Finance | Accountant | GRP-Finance | Finance resources and applications |
| IT | Support Analyst | GRP-IT | Admin tools and user support |

## Principles
- Access is granted through groups, never to individuals (least privilege and role-based access control).
- Every change is requested and recorded as a ticket.
- Access is removed when a role changes, to prevent privilege creep.

## Joiner
New hires are created, added to their department group, and forced to change their password and register MFA at first sign-in. (TKT-003, TKT-004)

## Helpdesk
A user who forgot her password gets an admin reset, and must set a new password at next sign-in. (TKT-005)

## Mover
When a user changes department, the old group is removed, the new one is added, and his department is updated. (TKT-006)

## Leaver
Sign-in is blocked, active sessions are revoked, and group access is removed. The account is kept, not deleted, so there is an audit trail. (TKT-007)

## Access review
Group memberships and disabled accounts were reviewed manually. (TKT-008)

## Lessons from the case study
- Granting access through groups made every change simple: a joiner, a mover and a leaver were each a group change, not a rebuild of someone's permissions.
- A role change is two actions, adding the new access and removing the old one. Skipping the second leaves the user with extra access (privilege creep).
- A leaver needs more than a disabled account: sign-in must be blocked, active sessions revoked, and group access removed, with the account kept for the audit trail.
- Reviews only work if you check what you expect to be true, such as blocked accounts holding no group memberships.

## Limitations and next steps
- This lab runs on the Entra ID Free license, so formal access reviews, Conditional Access and approval workflows were not available.
- Next: a PowerShell and Microsoft Graph reporting project, and an identity governance simulation with 50 employees.
