# GitHub Enterprise PIM — PIMScope

**Just-in-Time Developer Access with Automated Revocation**

*PIMScope is an independent engineering proof of concept for temporary repository access, approval workflows, permission verification and automated access removal. It implements Privileged Identity Management (PIM) concepts; it is not an official GitHub or Microsoft product.*

- Interactive site: <https://pimscope.climacs.net>
- Article (canonical): **[GitHub Enterprise PIM — From Approval to Verified Revocation](https://climacs.net/blog/approved-is-not-granted/)**
- Slides: [PDF, 15 slides](https://climacs.net/blog/approved-is-not-granted/approved-is-not-granted-slides-2026-12.pdf)

![Approval, access and removal are three different steps](images/three-steps.png)

## Approved is not granted

An approval is not the same as access, and access is not the same as verified removal. The first recorded run (Lab-003) stopped at the approval receipt. The second (Lab-004a, 14 December 2026) ran the whole lifecycle in a sandbox GitHub Enterprise organisation: the requester's push was refused, an approval led to verified Write on one repository, a push succeeded, the other repositories stayed Read, the worker automatically removed Write after the 10-minute lease expired, and the next push was refused. It was one run, with one operator holding both accounts; an AI agent submitted the request and the approval through the GitHub API on the operator's authorization.

## Implementation and Validation Status

| Capability | Evidence | Status |
|---|---|---|
| Lab-003: request, validation, environment approval and receipt | Run 48734068359, private repository | Recorded |
| Lab-004a: request and approval mechanism | Issue #9, run 49275352232; submitted via the API by an AI agent on the operator's authorization | Verified (one run) |
| Temporary Write granted through a dedicated team and confirmed | Lab-004a: worker ledger, GitHub audit log `team.add_member` by the worker App, independent read-back | **Verified** |
| Push accepted during the lease; other repositories stay Read | Lab-004a: accepted push to the target; refused push to a second repository; independent permission samples | **Verified** |
| Automatic removal after lease expiry | Lab-004a: GitHub audit log `team.remove_member` 4.5 s after expiry; Read seen by an observer 7.6 s after expiry; removal verified by the worker 8.4 s after expiry; no intervention | **Verified** (one run) |
| Push refused after removal, same developer, same branch | Lab-004a: refused push; branch head unchanged | **Verified** |
| Independent human approval | One operator with two GitHub accounts; in Lab-004a an AI agent submitted the request and the approval through the API on the operator's authorization | **Out of scope** for Lab-004a · **Pending validation** in Lab-004b |
| Late pickup shortens Write; a worker outage delays removal; lost acknowledgements | The worker's code rules in the interactive simulation | Simulated |
| Enterprise identity integration, scale, SIEM | Architecture proposal (chapter 8) | Designed (proposal) |

PIMScope also provides a read-only view of the sandbox behind owner sign-in. The run records live in a private repository; the public evidence summary is [chapter 9](chapters/09-lab-004a.md).

**Status vocabulary.** *Verified*: observed live and independently re-checked (GitHub API read-back, push result or GitHub audit log). *Recorded*: captured from a real run without an independent re-check. *Simulated*: produced by the worker's rules in the browser simulation, no GitHub change. *Designed*: specified as a design or proposal, not exercised live. *Pending validation*: planned live check not yet run. *Failed*: run and did not meet its criterion. *Out of scope*: deliberately not covered.

## Chapters

1. [The gap: approved, granted and removed](chapters/01-the-gap.md)
2. [The lab](chapters/02-the-lab.md)
3. [One lab, three views](chapters/03-three-views.md)
4. [The simulation and its surprises](chapters/04-simulation.md)
5. [Going live without a write key](chapters/05-live-view.md)
6. [Shipping it, and what production taught me](chapters/06-shipping.md)
7. [Engineering review and validation methodology](chapters/07-ai-review-board.md)
8. [Enterprise architecture considerations and remaining validation scope](chapters/08-whats-next.md)
9. [Lab-004a: the live lifecycle](chapters/09-lab-004a.md)

## About these notes

- Written with AI assistance (chapter 7). No private screenshots, internal addresses, account IDs or credentials are published here.
- Diagrams come from the talk deck. The live-view table is sample data.

© Gary Climacosa · [climacs.net](https://climacs.net)
