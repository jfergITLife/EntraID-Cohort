# Week 1 | Onboard the Houston project team

**Watchspear Academy · SC-300 · Users, guests, and groups**

On Monday morning, Maya Torres starts as a Houston engineer. Jordan Lee, an outside surveyor, joins her project for 30 days. Both need a place on the project portal’s access list. Maya also belongs on the Houston staff list. Avery Brooks works in Austin and belongs on neither list.

Your job is to set up those identities and show the project owner who made each list. This week you’ll verify group membership. In Week 3 you’ll connect the portal to the project group and test sign-in.

## Before you start

- Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) with your own lab administrator account and multifactor authentication (MFA). Check that the directory name is your workforce test tenant. Your account needs permission to create users, invite guests, and manage security groups. [Workforce tenant setup](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant)
- Have a mailbox you control **outside** the test tenant for Jordan’s invitation. A separate browser profile lets you accept as Jordan while your admin session stays open.
- Entra ID Free covers the hands-on steps in an existing test tenant. The help desk role decision is a written exercise. Save your eligible Microsoft 365 E5 (no Teams) free trial for Week 2. The live cohort will activate it together on Tuesday, January 12, 2027.

## 1. Create the two employee accounts

1. Open **Entra ID → Users → All users**. Search for `Maya Torres` and `Avery Brooks`. If you already created either lab account during the walkthrough, reuse it.
2. Under **New user**, choose **Create new user**. Enter `maya.torres` as the username, keep your lab domain after the `@`, and enter `Maya Torres` as the display name.
3. Keep the account enabled. Save its generated temporary password in your password manager, then select **Review + create → Create**.
4. Repeat for `avery.brooks`, display name `Avery Brooks`. Open each user and confirm the **User type** is **Member**. Under **Assigned roles**, verify neither employee holds a directory role.

![Microsoft Entra New user menu showing Create new user and Invite external user][user-menu]

*The top choice creates Maya’s account in your directory. The choice below it starts Jordan’s external invitation. Screenshot from [Microsoft Learn](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users#create-a-new-user).*

## 2. Invite the contractor and check the invitation

1. Return to **All users → New user → Invite external user**. Enter your external test email address and the display name `Jordan Lee`. Select **Send invite message**, then **Review + invite → Invite**.
2. Open Jordan’s profile. Confirm **User type** is **Guest**. On **Overview**, find **My Feed → B2B collaboration** and read **Invitation state**. You can also find it under **Properties**.
3. In the separate browser profile, open the email and accept the invitation using the invited identity. Return to the admin session and refresh Jordan’s profile. Record the state you see. **Pending acceptance** means the invitation is outstanding. **Accepted** means Jordan completed redemption.

![Microsoft Entra guest profile for Veli Koivula showing a pending invitation][guest-state]

*Microsoft’s screenshot uses Veli Koivula as its example guest. In your lab, open Jordan Lee’s profile to check the same field.*

**Expected results for Jordan Lee**

| What to check | Before Jordan accepts | After Jordan accepts and you refresh |
| --- | --- | --- |
| Display name | Jordan Lee | Jordan Lee |
| User type | Guest | Guest |
| Invitation state | Pending acceptance | Accepted |

You can add Jordan to the project group while the invitation is pending. [Guest invitations in Microsoft Entra](https://learn.microsoft.com/en-us/entra/external-id/add-users-administrator#external-user-invitations).

## 3. Build the two access lists

1. Go to **Entra ID → Groups → All groups → New group**. Choose **Security** for group type and **Assigned** for membership type. If the option to assign Microsoft Entra roles appears, keep it at **No**. Name the group `WS-HOU-Staff` and select **Create**.
2. Create `WS-HOU-Portal` with the same settings. If either group already exists from Tuesday, open it and check its type and membership settings.
3. Open each group’s **Members → Add members**. Search for the people in the table, choose their lab accounts, and select **Select** to save. Use the **Members** list for both assignments. [Manage group membership](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups#add-members-or-owners-of-a-group)

| Group | Add as direct members | What the list represents |
| --- | --- | --- |
| `WS-HOU-Staff` | Maya Torres | Employees in the Houston office |
| `WS-HOU-Portal` | Maya Torres and Jordan Lee | People approved for the project portal |

Jordan’s 30-day contract is a business requirement. This direct group membership stays in place until someone removes it. You’ll configure expiring contractor access in Week 5.

## 4. Verify all three people

1. Reopen `WS-HOU-Staff` and read the **Members** list. You should find Maya alone. Open `WS-HOU-Portal` and look for exactly two direct members, Maya and Jordan.
2. Check from the other direction. Go to **Users → All users → Avery Brooks → Groups**. Confirm both `WS-HOU-` groups are absent. Avery’s account is your check that being an employee doesn’t automatically put someone on this project.
3. Copy the table into your lab notes and fill it from the directory. Use **Yes** or **No** for each group and the state shown on Jordan’s profile.

| Identity | Observed user type | In WS-HOU-Staff? | In WS-HOU-Portal? | Invitation state |
| --- | --- | --- | --- | --- |
| Maya Torres | | | | N/A |
| Jordan Lee | | | | |
| Avery Brooks | | | | N/A |

**If your result differs.** If Jordan is missing, open the portal group’s **Members → Add members** and search for the invited email address. If Jordan is listed but the email never arrived, check the mailbox’s junk folder, then use **Resend invitation** on the pending guest profile. If Avery appears on either list, remove Avery from that lab group and recheck the membership.

## 5. Make the help desk decision

The Houston help desk needs to reset passwords for ordinary employees in that office. Which Microsoft Entra role would you give the technician, at what scope, and which user objects belong in that scope? Write one sentence before opening the answer.

<details>
<summary>Check your role and scope</summary>

Give the technician **Password Administrator** scoped to a **Houston Staff administrative unit**, with Maya added directly as an ordinary Houston employee. That role covers the requested reset and the scope limits whose passwords the technician can reset. Adding the staff group to the administrative unit would put the group object in scope. Its members must be added separately for the technician to manage their passwords.

Microsoft requires Entra ID P1 or higher for the scoped administrator. In the live cohort, the instructor demonstrates the assignment in a licensed tenant. [Supported roles at administrative-unit scope](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal#roles-that-can-be-assigned-with-administrative-unit-scope) · [Administrative unit scope and licensing](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)

</details>

## Week 1 handoff

Save your **three-row membership record** and your **one-sentence help desk decision**. If you include one screenshot of your own, use the project group’s **Members** view. Keep the group name and both fictional display names visible. Crop out real email addresses, account IDs, and credentials before sharing. Keep the lab accounts and groups for Week 2.

<details>
<summary>Tuesday discussion and self-study | Two SC-300 practice questions</summary>

1. Maya receives a company-owned Windows 11 Pro laptop. The firm has cloud-only identities and wants her to sign in to Windows with her work account. Which device join fits?
2. After a merger, the firm has two disconnected Active Directory forests. It wants to synchronize staff users and groups using lightweight agents and manage the configuration in the cloud. Which would you evaluate first, Microsoft Entra Connect Sync or Microsoft Entra Cloud Sync?

**Answers.** Use **Microsoft Entra join** for Maya’s company laptop. For the merger, evaluate **Microsoft Entra Cloud Sync**. It supports disconnected forests and cloud-managed provisioning agents. [Microsoft Entra joined devices](https://learn.microsoft.com/en-us/entra/identity/devices/concept-directory-join) · [Microsoft Entra Cloud Sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync)

</details>

[user-menu]: https://learn.microsoft.com/en-us/entra/fundamentals/media/how-to-create-delete-users/create-new-user-menu.png
[guest-state]: https://learn.microsoft.com/en-us/entra/fundamentals/media/how-to-create-delete-users/external-user-invitation-state.png
