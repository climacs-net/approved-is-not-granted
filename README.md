# Approved Is Not Granted: build notes

*A lab for temporary GitHub Write access: what was recorded, what is simulated, and what is live.*

These are the build notes behind **PIMScope** (<https://pimscope.climacs.net>), a small lab about just-in-time (JIT) Write access on GitHub Enterprise Cloud. The short essay is on my blog and is the canonical version:
**<https://climacs.net/blog/approved-is-not-granted/>**

These notes are the longer story: how it was built, what went wrong, and what is still unproven. The talk slides are a [PDF (15 slides, 1.1 MB)](https://climacs.net/blog/approved-is-not-granted/approved-is-not-granted-slides-2026-12.pdf).

![Approval, access and removal are three different steps](images/three-steps.png)

## The one-paragraph version

I asked for 10 minutes of Write on a repository, approved the request in GitHub, and the run ended at `RECEIPT READY`. That proves an approval happened. It does not prove that Write was granted, that it expired, or that it was removed. I also approved my own request with a second account. So I built a site that keeps three things apart:
- **what happened**: one recorded run;
- **what would happen**: a simulation of the worker's own rules;
- **what is happening**: a read-only view of the sandbox now.

## Chapters

1. [The gap: approved, granted and removed](chapters/01-the-gap.md)
2. [The lab](chapters/02-the-lab.md)
3. [One lab, three views](chapters/03-three-views.md)
4. [The simulation and its surprises](chapters/04-simulation.md)
5. [Going live without a write key](chapters/05-live-view.md)
6. [Shipping it, and what production taught me](chapters/06-shipping.md)
7. [The AI review board, honestly](chapters/07-ai-review-board.md)
8. [What a real company would add, and what is still unproven](chapters/08-whats-next.md)

## Claims at a glance

The recorded run lives in a private repository, so you can't inspect it yourself. The Recorded rows below are my account of it, kept to what the run's log shows.

| Claim | Evidence | Status |
|---|---|---|
| A developer requested 10 minutes of Write on one repository | GitHub issue and Actions run 48734068359 (private repository) | Recorded |
| The request was validated and approved in a protected environment | The same run | Recorded |
| The run ended at `RECEIPT READY` | The same run | Recorded |
| Write was granted, expired and was removed | None | **Unproven** |
| A push was refused after removal, by the same developer, on a branch where it had succeeded during Write | None | **Unproven** |
| An independent person approved | No: I held both accounts | **Not true** |
| A late start shortens Write; an outage delays removal | The worker's code rules, simulated | Simulated |
| The sandbox's members and access right now | The read-only live view, deployed. After the redesign, owner sign-in and its data reads were checked in the server log against GitHub's own data | Live |

## About these notes

- Written with AI assistance. Claude drafted, and Codex and Cursor reviewed; I edited and approved. See chapter 7.
- Diagrams come from the talk deck. The live-view table is sample data.
- No private screenshots, internal addresses, account IDs or credentials are published here.

© Gary Climacosa · [climacs.net](https://climacs.net)
