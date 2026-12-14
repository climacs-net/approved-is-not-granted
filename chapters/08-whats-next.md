# 8. Enterprise architecture considerations and remaining validation scope

## Remaining validation scope

Lab-004a ([chapter 9](09-lab-004a.md)) verified the grant, the in-lease push, isolation, automatic removal and the refused push after removal, once. Still open:

- [x] Write appearing during the 10 minutes (Lab-004a)
- [x] The removal time (Lab-004a: membership removed in the audit log at +4.5 s, Read observed at +7.6 s, removal verified by the worker at +8.4 s)
- [x] A fresh check showing Read again (Lab-004a)
- [x] A refused push by the same developer, on a branch where a push succeeded during verified Write (Lab-004a)
- [ ] An approver who is a different person — Pending validation (Lab-004b)
- [ ] Repeated runs, and failure paths (worker outage, lost acknowledgement) exercised safely

## Enterprise architecture considerations

This part is a proposal; the lab did not test it.

- **Company login decides who may ask.** An HR-backed group in the company's identity provider governs eligibility. Measure how long eligibility and existing Write take to disappear for a leaver, then choose the access window based on those results.
- **A different person approves**, checked by person rather than by account, with fresh MFA.
- **A second, independent remover.** GitHub teams never expire on their own, so something other than the granting worker has to enforce the end, and the real removal time has to be measured, not assumed.
- **Everything stays internal.** Private repositories, an internal dashboard behind company sign-in, and logs that go to the security team.

### How it would map onto an enterprise (proposal)

| Area | Direction |
|---|---|
| Identity | Use the company identity provider as the source of eligibility, for example Microsoft Entra ID with PIM for Groups where it is already in use, mapped to GitHub teams. With GitHub Enterprise Managed Users, provision accounts through the identity provider and manage membership of linked teams through their mapped groups. |
| Sync timing | SCIM and team synchronisation run on their own schedule. Measure how long a group change takes to become effective repository access, and set the access window from that measurement, not from the requested minutes. |
| Eligibility | Developers only, from an HR-backed group. Remove eligibility when the group changes, and measure when that change takes effect on repository access. |
| Separation of duties | The requester never approves; approval is checked per person, not per account, with fresh MFA. |
| Least privilege | Grant Write on one repository through a dedicated team; never grant organisation roles. Keep any automation's credential narrow and short-lived. |
| Time-bound access and reconciliation | A worker or the identity provider removes access at the end; an independent reconciler compares desired and effective access and remediates lingering access through the system that controls membership. |
| Emergency removal | A separate, rehearsed path (owner or second automation) that works when the main worker is down. |
| Audit and SIEM | Stream GitHub's audit log and the worker's ledger to the security team's SIEM; alert on grants without approvals and on overdue removals. |
| Monitoring | Heartbeats for the worker, alerts for unresolved leases, dashboards of time-to-grant and time-to-remove. |
| Access reviews | Periodic review of standing Write and of PIM usage per repository. |
| Scale | Thousands of repositories means policy as data (which repositories, which teams, which durations), not per-repository configuration, and API rate limits planned for. |

**Build or buy.** A small custom worker like PIMScope shows the mechanics and is cheap to reason about, but it adds an operational burden and a privileged credential. Commercial just-in-time access and IAM platforms, or the identity provider's own PIM features, bring approvals, audit and support out of the box but may not verify effective GitHub access the way this lab does. Neither is universally better; the choice depends on existing licences, identity stack and who operates it.

At company scale I would keep a custom worker with org-wide write permission as a narrow exception, if I used one at all, and I would not assume identity-provider sync can enforce a 10-minute lease. This lab did not test that.

## What I'd do differently

- Start with the claims table, not the code.
- Use a second human approver from day one, even in a sandbox.
- Run the risky half earlier. The live lifecycle took one supervised session once the reviews were done.
- Decide early which permission the automation really needs. The answer changed my whole design.
- Prefix every CSS class in a page that more than one feature touches.

## Links

- PIMScope: <https://pimscope.climacs.net>
- The essay (canonical): <https://climacs.net/blog/approved-is-not-granted/>
- The slides (PDF): <https://climacs.net/blog/approved-is-not-granted/approved-is-not-granted-slides-2026-12.pdf>
- The review-board pattern: <https://climacs.net/blog/multiple-AI-agents/>
