# Microsoft Entra ID Lab

Hands-on identity and access management lab using a Microsoft Entra ID Free tenant, as the cloud follow-on to my Active Directory lab.

**Status:** Complete (Entra ID Free scope)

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
- [x] Created security groups (Finance, IT)
- [x] Created users and added them to groups
- [ ] Assign an enterprise app to a group (not done: group-based app assignment needs a paid Entra license; see Limitations)
- [x] Tested sign-in as a lab user
- [x] Practised helpdesk tasks: password reset, new hire, role change, leaver
- [x] Reviewed the sign-in logs

## Troubleshooting log
| Problem | Cause | Fix |
|---|---|---|
| Couldn't register MFA at the security info page ("user does not exist in tenant") | I had signed up with a personal account, which owns the subscription but isn't a user inside the lab tenant | Created a cloud-only admin user, assigned the Global Administrator role, and registered Microsoft Authenticator on that account |
| Second sign-in didn't ask for MFA | Security defaults only prompt when needed, and the browser session was remembered | Verified MFA registration and the sign-in logs; noted that per-sign-in MFA needs Conditional Access |

## What I learned
- **A personal sign-up account isn't a user in the tenant.** I couldn't register MFA because the account I signed up with only owned the subscription. I fixed it by creating a cloud-only admin user, assigning the Global Administrator role and registering Microsoft Authenticator on it.
- **Security defaults protect the tenant by default, but they don't prompt every time.** MFA was required while a user registered, but later sign-ins from the same browser showed single factor in the logs. Prompting on every sign-in needs Conditional Access, which is a paid feature.
- **Group-based access scales.** I created security groups (GRP-Finance, GRP-IT) and added users to groups instead of giving access to individuals, which made onboarding, role changes and offboarding simple and consistent.
- **Admin reset and self-service reset are different features.** Self-service password reset needs a paid license, so I used the admin reset on the user's profile page, which forces a new password at next sign-in.
- **A role change means removing old access as well as adding new access.** When a user moved from IT to Finance I removed him from the old group, which prevents privilege creep.
- **Offboarding is more than disabling an account.** I blocked sign-in, revoked active sessions, removed group access, and kept the account instead of deleting it to preserve the audit trail. Then I tested that the leaver's sign-in was refused.
- **The sign-in logs show what actually happened.** I used them to check MFA registration and to understand why two sign-ins looked different, instead of assuming something was broken.
- **License limits shape what you can build.** Group-based app assignment, formal access reviews and Conditional Access need paid licenses. I documented that honestly and covered the same ideas with tickets and manual reviews.

## Limitations
This lab runs on the Entra ID Free license. Group-based application assignment, Conditional Access, formal access reviews and Privileged Identity Management need paid licenses, so I did not build them here. I covered the same ideas with manual reviews and tickets, and plan to explore the licensed features in a separate governance project.

## Screenshots
See the `screenshots/` folder.
