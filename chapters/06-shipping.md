# 6. Shipping it, and what production taught me

PIMScope runs in my homelab Kubernetes cluster and is deployed with GitOps:
1. A change is a pull request to a Git repository.
2. The repository requires a reviewer's approval before merging.
3. Argo CD rolls it out.

The public page is static files behind a strict Content Security Policy: no inline scripts or styles, and no third-party fonts. The live view is a separate small service with its own policy and its own network rules.

Before the redesign went live, I deployed it into a throwaway namespace and looked at it on a projector-sized screen and a phone-sized screen. Then I deleted the namespace. Cheap, and it let me check the layout at projector and phone widths before anything went public.

## Three bugs production taught me

**1. One CSS class blanked the header.** The timing lab added a style rule for its timeline bars called `.bar`. The site header also used `.bar`. From the timing-lab release until the fix, the header was a white box with invisible white links. The fix was to rename the timeline class, and to prefix every new class afterwards. The lesson: global names in CSS are shared state.

**2. A DNS rule that was too strict.** The live service's network policy only allowed lookups of GitHub's names. Kubernetes first tries each name with the cluster's DNS search suffixes appended, and the network policy answered those lookups with REFUSED. The service's base image (Alpine) gives up on REFUSED instead of trying the next name. So GitHub was "unreachable" while everything looked correct. The fix allows exactly those few search-domain names, for lookups only. My first fix used a wildcard that, it turned out, doesn't cross dots in this network layer, so a second check mattered.

**3. A test that never finished.** One failing test skipped its own cleanup, left a small test server running, and the whole test run hung. Now every test server is closed at the end, pass or fail.

## Small things that made it reliable

- Scripts and styles are served with `Cache-Control: no-cache`, so browsers revalidate cached copies and new HTML doesn't pair with an old script.
- An automated "contract" test checks three things: every element the scripts need exists in the page; the pages follow the no-inline rules; and the evidence sentences stay word for word.
- The live service ends a session exactly at its expiry, even if GitHub is down, and hides data whenever it can't confirm the viewer is still the owner.
