# Microsoft Entra ID Lab

Hands-on identity and access management lab using a Microsoft Entra ID Free tenant, as the cloud follow-on to my Active Directory lab.

**Status:** In progress

## Lab environment
| Component | Configuration |
|---|---|
| Identity provider | Microsoft Entra ID (Free license) |
| Admin portal | entra.microsoft.com |
| Tenant | Default Directory (lab tenant) |
| Users | Lab users with made-up names only |

## Plan and progress
- [x] Created the Azure free account and the Entra ID tenant
- [x] Secured the admin account with MFA
- [ ] Created security groups (Finance, IT)
- [ ] Created users and added them to groups
- [ ] Assigned an enterprise app to a (group needs Conditional Access)
- [ ] Tested sign-in as a lab user
- [ ] Practised helpdesk tasks: password reset, new hire, role change, leaver
- [ ] Reviewed the sign-in logs

## Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| Couldn't register MFA at the security info page ("user does not exist in tenant") | I had signed up with a personal account, which owns the subscription but isn't a user inside the lab tenant | Created a cloud-only admin user, assigned the Global Administrator role, and registered Microsoft Authenticator on that account |
| Second sign-in didn't ask for MFA | Security defaults only prompt when needed, and the browser session was remembered | Verified MFA registration and the sign-in logs; noted that per-sign-in MFA needs Conditional Access |

## What I learned


## Screenshots
See the `screenshots/` folder.
