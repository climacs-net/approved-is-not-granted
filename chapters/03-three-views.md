# 3. One lab, three views

After the honest gap in chapter 1, I needed a way to talk about the lab without blurring evidence and ideas. PIMScope shows everything in one of three views, and each has its own symbol and border so you can't confuse them, even in black and white:

| | ① Recorded | ② Simulation | ③ Live |
|---|---|---|---|
| Tense | **Happened** | **Would happen** | **Is happening** |
| Marker | ● solid border | ◇ dashed border | ◎ double border |
| Source | One real GitHub run | The worker's code rules, with invented examples | The sandbox right now, read-only, owner only |
| Shows | Request, checks, approval, RECEIPT READY | Grant, expiry, removal, timing, failures | Members, access per repository, invitations |
| Never shows | A grant, expiry, removal or refused push | Anything real | Anything about the recorded run |

![Three views of the lab](../images/three-views.png)

The recorded view shows the run as a ladder that stops with a dashed line: **evidence ends here**. Everything the recording doesn't contain sits in a dashed "not recorded" box beside it.

![What the recording shows, and where it stops](../images/evidence-ends-here.png)

## Why bother

Because the most common failure in security writing is the slide that says "access is removed after 10 minutes" when what was actually observed is an approval. Keeping the tense visible on every screen, slide and paragraph turned out to be the simplest guard against that. It also made the talk easier: "this happened", "this would happen", "this is happening now".
