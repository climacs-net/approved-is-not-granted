# 8. What a real company would add, and what is still unproven

## Still unproven

A later run would have to show all five of these. Today every box is empty:

- [ ] Write appearing during the 10 minutes
- [ ] The time it was removed
- [ ] A fresh check showing Read again
- [ ] A refused push by the same developer, on a test branch where a push succeeded during verified Write
- [ ] An approver who is a different person

## What a real company would add

This part is a proposal; the lab did not test it.

- **Company login decides who may ask.** An HR-backed group in the company's identity provider governs eligibility. Measure how long eligibility and existing Write take to disappear for a leaver, then choose the access window based on those results.
- **A different person approves**, checked by person rather than by account, with fresh MFA.
- **A second, independent remover.** GitHub teams never expire on their own, so something other than the granting worker has to enforce the end, and the real removal time has to be measured, not assumed.
- **Everything stays internal.** Private repositories, an internal dashboard behind company sign-in, and logs that go to the security team.

At company scale I would keep a custom worker with org-wide write permission as a narrow exception, if I used one at all, and I would not assume identity-provider sync can enforce a 10-minute lease. This lab did not test that.

## What I'd do differently

- Start with the claims table, not the code.
- Use a second human approver from day one, even in a sandbox.
- Decide early which permission the automation really needs. The answer changed my whole design.
- Prefix every CSS class in a page that more than one feature touches.

## Links

- PIMScope: <https://pimscope.climacs.net>
- The essay (canonical): <https://climacs.net/blog/approved-is-not-granted/>
- The slides (PDF): <https://climacs.net/blog/approved-is-not-granted/approved-is-not-granted-slides-2026-12.pdf>
- The review-board pattern: <https://climacs.net/blog/multiple-AI-agents/>
