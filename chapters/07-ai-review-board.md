# 7. Engineering review and validation methodology

I built this with three AI tools in fixed roles. This is the same pattern I described in [How I Run AI Agents Like an Engineering Review Board](https://climacs.net/blog/multiple-AI-agents/).

- **Claude** (Anthropic, Claude Opus 5.5) led the design and wrote the code, the pull requests, the deck and these notes.
- **Codex** (OpenAI, GPT-6.2 Sol) reviewed correctness and security, read-only.
- **Cursor**, running two different models (Claude Sonnet 5.5 and Grok 4.7), reviewed design, accessibility and edge cases, read-only. It also recorded pull-request approvals through a bot account.
- **I** set the goals, made the calls and approved every release. Claude carried out the merges on my instruction.

Every reviewer got the same full-context bundle: my words, the constraints, the code and the earlier reviews. Each had its own angle.

## What the reviews caught

- **The org-wide Members: write problem.** This blocked my first live-view design (chapter 5).
- **Short hypothetical leases granting after expiry** in the simulation (chapter 4).
- **The OAuth client not bound to the read-only App**, and the **repository list read from one page only** (chapter 5).
- **Sticky section headings that hid the "jump to" targets**, the double-click that skipped the "Unknown" step in the drill, and noisy screen-reader announcements.
- **Overclaims in my own slides**: time labels that contradicted their own durations, and failure paths described as stopping safely when a stopped worker actually leaves Write on.

Reviewers disagreed often, and that was useful. One wanted the simulation's controls first; another wanted the result first. Both made sense, so I tested the layout on a projector-sized screen and picked the version that showed the result after one click.

## The honest caveat

All of these "reviewers" are tools run from accounts I control, just as both lab accounts are mine. The review board is no more independent than the lab's approval was. It caught real bugs, but the findings came from review, not from assurance. A human second reviewer would still be the right step before anyone relied on this.

Some actions were also stopped by the tools' own guardrails, and that was correct. For example, a local preview that created a session without signing in was blocked. Separately, the redesign was checked in a throwaway cluster namespace, which was then deleted.
