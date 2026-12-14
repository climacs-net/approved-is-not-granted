# 5. Going live without a write key

The third view reads the sandbox as it is right now: members, each person's effective access to the three repositories, pending invitations, and the small Read teams. It does not change any of them. It is owner-only.

![The live view, shown here with sample rows](../images/live-mock-up.png)

*The table above is a mock-up with sample rows; the real view needs owner sign-in. After the redesign, the real view's sign-in and data reads were checked in the server log against GitHub's own data.*

## The plan that got blocked

My first plan also let the page **add people**: invite a developer and give them Read on chosen repositories. That needs a GitHub App with organization **Members: write**.

The first reviewer blocked it, and was right to. That permission is org-wide. A stolen token could:
- make someone an organization owner;
- add anyone to the temporary Write team;
- invite anyone.

"Our code never does that" doesn't constrain a stolen token. Selecting specific repositories for the App doesn't narrow an organization permission either.

## The design that shipped

- **Read-only App.** The page's GitHub App has exactly two permissions, Members: Read and Metadata: Read. The server checks the following before sign-in starts, and again before it exchanges the sign-in code, and refuses if anything is off:
  - the App's identity;
  - that the client ID belongs to that same App;
  - who owns it;
  - its permissions;
  - its installation;
  - the exact list of repositories it can see.
- **Owner-only sign-in.** GitHub sign-in with PKCE, so the callback is bound to the browser that started it. Only the allowlisted owner, who must still be an active organization owner, gets a session. The server tries to revoke the sign-in token before redirecting (retrying once) and logs the result.
- **Sessions:** at most 30 minutes, and they also end after 10 minutes idle. Owner status is re-checked against GitHub periodically, and data is withheld whenever that check can't confirm it.
- **Network:** egress is cluster DNS plus HTTPS to GitHub's API and sign-in host. From inside the running service, GitHub answered and other websites were blocked.
- **No write credential in this view.** Adding people is designed but not built. The design asks for a fresh owner confirmation on GitHub for every change, with a short-lived token revoked straight after.
- **"Unknown" means the dashboard couldn't verify the effective role.** It never means "no access".

## Bugs the reviews caught before users did

- The OAuth client ID wasn't bound to the read-only App, so a mixed-up configuration could have signed someone in with a more powerful App.
- The repository allowlist only read the first page of results. A second page could have added a repository nobody had approved.
- A logout during a slow GitHub request could still have returned data.

Each is fixed and tested.
