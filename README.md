# Watchspear Academy | SC-300 Identity and Access Administration

Welcome to Watchspear Academy. I’m Jacob Ferguson, your instructor for this six-week program in Microsoft Entra ID. Whether you’re studying for the SC-300 exam or moving from IT support into identity and access management, you’ll build access policies, test them with different accounts, and use the results to explain who can sign in and why.

You’ll be the identity administrator for a fictional Houston engineering firm opening a new office. An engineer needs the project portal on day one. A contractor needs the same portal for 30 days. A support analyst needs one hour to investigate a sign-in. You’ll work in your own practice tenant and follow these requests from the first approval to the day access ends.

## How to take part

**At your own pace.** The curriculum is open to everyone. You can work through the labs and watch the instructor recordings as they’re released. For announcements or help with a lab, join the [Watchspear Discord](https://discord.gg/PTQyeXrWK).

**In the live cohort.** The first cohort has 20 seats. The planned schedule is Tuesday evenings from **7:30 to 8:45 p.m. Central** for walkthroughs and SC-300 practice questions, and Thursday evenings from **7:30 to 9:00 p.m. Central** for hands-on labs and troubleshooting.

## The six-week curriculum

| Week | Topic | What you’ll do |
| --- | --- | --- |
| 1 | [Users, guests, and groups](weeks/week-01/README.md) | Onboard an employee and invite a contractor. Verify their group memberships and choose the narrowest role that lets the office help desk reset staff passwords. |
| 2 | Authentication and recovery | Register a new hire for multifactor authentication (MFA). Complete self-service password reset as a second test user and find the audit event that confirms the reset. |
| 3 | Conditional Access | Pilot an MFA policy in report-only mode. Use What If to predict the results for two users, then compare your predictions with their sign-in logs. |
| 4 | Applications and workload identities | Assign the project group to the portal and test who can sign in. Use sample storage results to explain what the nightly job’s managed identity can read. |
| 5 | Privileged Identity Management (PIM) | Request a one-hour Reports Reader activation as the support analyst. Approve it from a separate test account and trace the activation in the role history. |
| 6 | Contractor access and reviews | Approve an incoming contractor’s 30-day access package. Apply an access review decision and check that the departing contractor lost membership in the portal group. |

## Your final handoff

The project owner asks, “Our new contractor starts today and the last one left yesterday. Who can open the portal now?”

You’ll answer in a one-page handoff using labeled screenshots or log entries from your lab. Show who approved the incoming contractor and when their access expires, then show what happened to the departing contractor’s group membership. Save your Week 3 sign-in result and Week 5 role history along the way. They show which Conditional Access policy evaluated the sign-in, who approved temporary support access, and when that access ended.

## Before your first lab

1. **Set up your practice directory.** Use a dedicated Microsoft Entra workforce test tenant where you control the administrator account. Register an MFA method and check that you can find **Users** and **Groups** in the Entra admin center. The default `onmicrosoft.com` domain is enough. [Microsoft’s tenant setup guide](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant)
2. **Plan for the premium labs.** You can do the first week’s hands-on work with Entra ID Free. Later labs use Entra ID P2. If you’re using an eligible trial, start it when you reach the Week 2 recovery lab (Thursday for the live cohort). Check the renewal terms and make sure your test users are covered through the Week 6 capstone. You can also follow the demonstrations and practice interpreting the sample logs. [Microsoft Entra P2 trial options](https://learn.microsoft.com/en-us/entra/fundamentals/get-started-premium)

If you’re preparing for the exam, use Microsoft’s skills outline alongside the weekly labs. [Official SC-300 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
