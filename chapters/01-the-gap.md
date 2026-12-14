# 1. The gap: approved, granted and removed

Standing admin access is a quiet risk in many GitHub organizations. Someone gets Write "just for this release" and keeps it for two years. The usual answer is just-in-time access: ask, get approved, hold Write briefly, then lose it. That only helps if each of those steps is real.

When I tried to build that for GitHub Enterprise Cloud, I kept mixing up three different things:

1. **Approved.** A person said yes.
2. **Granted.** GitHub actually gives Write, and a check confirms it.
3. **Removed and verified.** Write is gone, and a check shows Read again.

Most tooling shows you the first and implies the other two. An approval screen, a green workflow run or a ticket marked "done" all feel like access control. None of them prove that access changed, or that it changed back.

## My own run proves exactly this

My recorded run (I call it Lab-003) asked for 10 minutes of Write on a repository called `terraform-platform`. GitHub Actions validated the request, I approved it in a protected environment, and the run finished with a log line: **`RECEIPT READY`**. That line means the approval step finished, not that Write was granted. The whole run took 3 minutes 21 seconds.

That is all it proves. The recording contains no grant, no check of actual access, no expiry, no removal and no refused push afterwards. The run summary even includes a sentence about the worker recording a grant. That sentence describes the intended design, not something that happened.

And there is a second problem. The requester and the approver were two GitHub accounts, but both of them are me. An account-based rule that says "the requester can't approve their own request" passed, because it compares accounts, not people.

So the honest summary of my own evidence is: **approved, yes. Granted, unknown. Removed, unknown.**

That became the title, and the design rule for everything that follows: never let a claim travel further than its evidence.
