# 2. The lab

The sandbox is a GitHub Enterprise Cloud trial organization with three private repositories:

- `pim-control`, where requests are made and approved;
- `terraform-platform`, the repository you can ask for temporary Write on;
- `application-backend`, which stays Read-only as a baseline for comparison. (Lab-003 didn't capture a grant, so it didn't verify that scoping.)

![Approval, access and removal are three different steps](../images/three-steps.png)

## The flow

1. **Request.** A developer opens an issue from a form that only allows one repository and exactly 10 minutes. The workflow uses the issue's author as the requester.
2. **Checks.** A GitHub Actions job validates the request and writes a fingerprint (a digest) of exactly what was asked.
3. **Approval.** A second job waits on a protected environment. An approver reviews it in GitHub. "Prevent self-review" is on and admin bypass is off.
4. **Worker** (designed, not captured in the recording). A private program, an organization-owned GitHub App with a small SQLite ledger, would:
   1. pick up the approved request;
   2. check the approval history and the digest;
   3. write down its *intent* and the lease end before doing anything;
   4. add the developer to a dedicated Write team;
   5. read back the developer's effective access.
5. **Removal** (also designed, not captured). At the end of the lease, the worker removes the membership and reads back Read again.

## Design choices that matter

- **Intent before action.** The worker records what it's about to do before calling GitHub, so a crash in the middle can be reconciled from the ledger and from GitHub's actual state.
- **Read-back before "active".** A grant only counts once a fresh check shows Write. Until then, the state is *Unknown*, not "granted".
- **The lease is anchored to approval.** Ten minutes counts from the approval (when the protected receipt job starts), not from when the worker happens to pick it up, and it is never extended.
- **Ambiguity blocks.** If a grant or removal can't be confirmed, the worker blocks new grants and keeps retrying, instead of guessing.
- **One small Write team.** It is bound to a single repository and has no members by default.

## What it cost me to learn

The worker's GitHub App needs organization **Members: write** to add someone to a team. That permission is not limited to one team or repository: it can change any membership in the organization, including making someone an owner. That finding came up again when I built the live view (chapter 5).
