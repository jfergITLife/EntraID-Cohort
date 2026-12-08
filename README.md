# Watchspear Academy | SC-300 Identity and Access Administration

Welcome to Watchspear Academy. I’m Jacob Ferguson, your instructor for this five-week program starting January 5, 2027 in Microsoft Entra ID. Whether you’re studying for the SC-300 exam or moving from IT support into identity and access management, you’ll build access policies, test them with different accounts, and use the results to explain who can sign in and why.

You’ll be the identity administrator for a fictional Houston engineering firm opening a new office. An engineer needs the project portal on day one. A contractor needs the same portal for 30 days. A support analyst needs one hour to investigate a sign-in. You’ll work in your own practice tenant and follow these requests from the first approval to the day access ends.

## How to take part

**At your own pace.** The curriculum is open to everyone. You can work through the labs and watch the instructor recordings as they’re released. For announcements or help with a lab, join the [Watchspear Discord](https://discord.gg/PTQyeXrWK).

**In the live cohort.** The first cohort has 20 seats. The planned schedule is Tuesday evenings from **7:30 to 8:45 p.m. Central** for walkthroughs and SC-300 practice questions, and Thursday evenings from **7:30 to 9:00 p.m. Central** for hands-on labs and troubleshooting.

## The five-week curriculum

The live cohort starts **Tuesday, January 5, 2027**. Complete the first lab on **Microsoft Entra ID Free**. On **Tuesday, January 12**, we’ll activate the eligible **Microsoft 365 E5 (no Teams) free trial** together and use its Entra ID P2 features through the **Thursday, February 4** capstone.

| Week | Lab access | Tuesday walkthrough | Thursday hands-on lab |
| --- | --- | --- | --- |
| 1 · Jan 5 and 7 | **Entra ID Free** | Set up your practice tenant and meet the Houston project team. | [Users, guests, and groups](weeks/week-01/README.md). Onboard an employee, invite a contractor, verify group membership, and choose a narrowly scoped help desk role in a written exercise. |
| 2 · Jan 12 and 14 | **E5 free trial** | Activate the trial, assign licenses to your lab users, and register a test user for MFA. | Complete self-service password reset with a second test user and find the audit event. |
| 3 · Jan 19 and 21 | **E5 free trial** | Build a report-only Conditional Access policy. Compare What If predictions with sign-in logs. | Assign the project group to the portal and test sign-in with an assigned and an unassigned user. |
| 4 · Jan 26 and 28 | **E5 free trial + Azure resources for Tuesday’s lab** | Give a managed identity scoped access to Azure storage and test both allowed and denied access. | Request a one-hour Reports Reader activation in PIM, approve it from a separate test account, and verify the activation in role history. |
| 5 · Feb 2 and 4 | **E5 free trial** | Create a 30-day access package and approve the incoming contractor’s request. | Complete the departing contractor’s access review, verify portal access, and submit your final handoff. |

## Your final handoff

The project owner asks, “Our new contractor starts today and the last one left yesterday. Who can open the portal now?”

You’ll answer in a one-page handoff using labeled screenshots or log entries from your lab. Show who approved the incoming contractor and when their access expires, then show what happened to the departing contractor’s group membership. Save your Week 3 sign-in result and Week 4 role history along the way. They show which Conditional Access policy evaluated the sign-in, who approved temporary support access, and when that access ended.

## Before your first lab

1. **Set up your practice directory.** Use a dedicated Microsoft Entra workforce test tenant where you control the administrator account. Register an MFA method and check that you can find **Users** and **Groups** in the Entra admin center. The default `onmicrosoft.com` domain is enough. [Microsoft’s tenant setup guide](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant)
2. **Save your trial for Week 2.** Complete Week 1 in your practice tenant on Entra ID Free. If you’re following along on your own, start your eligible Microsoft 365 E5 (no Teams) trial when you reach Week 2. Confirm the offer is available to you, check the expiry date and renewal terms, and assign licenses to the lab accounts that need them. The live cohort finishes its premium labs 23 days after the planned activation.
3. **Prepare for the Azure lab.** The Week 4 managed identity exercise also uses an Azure subscription and lab resources. Make sure you can create and clean up those resources in your practice environment.

If you’re preparing for the exam, use Microsoft’s skills outline alongside the weekly labs. [Official SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
