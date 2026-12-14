# 4. The simulation and its surprises

Since the recording stops at the receipt, PIMScope has two simulations of what the worker would do next. Both are clearly labelled, and neither touches GitHub.

- **A step-by-step drill.** You play each actor: the reviewer approves, the worker verifies, applies the grant, reads it back, the lease ends, and the removal is checked. The drill shows Write or Read as verified only after a read-back, and **Unknown** in between.
- **A timing lab.** Sliders and presets change the request and the timing. A timeline shows the *actual* access next to what the worker has *verified*.

The timing lab follows the worker's own rules, taken from its source code:

- the request must say exactly 10 minutes;
- when the worker picks it up, the request's run may be at most 30 minutes old, and the protected receipt job (the approval) must have started at most 5 minutes ago;
- the lease ends 10 minutes after the receipt job starts and is never extended;
- removal happens on a later worker cycle, drawn here as about 15 seconds after the lease ends;
- an alert is drawn about 2 minutes after expiry if removal is still unconfirmed, and only while the worker is running.

The two timings in the last bullets illustrate the model; actual removal depends on the worker running and the cleanup succeeding.

## Three surprises

![A late start shortens Write; an outage delays removal](../images/timing-outage.png)

1. **A late start shortens Write.** In one simulated example, the worker picks up the request 4 minutes after approval and the developer gets about 6 minutes, not 10. The end doesn't move.
2. **A stopped worker leaves Write on.** If the worker is down when the lease ends, nothing in the design removes access until it comes back; an owner would have to do it by hand. In the example, Write lasts 18 minutes instead of 10. If it never comes back, Write stays on, and the stopped worker can't send an alert. **Expiry is not a cutoff** unless something independent enforces it.
3. **Unknown is not "no access".** When a grant's reply is lost, the worker cleans up but keeps new grants blocked, because a delayed grant could still land.

## The simulation had bugs too

An AI reviewer (Codex, chapter 7) swept millions of slider combinations against the worker's real rules. It found that very short *hypothetical* leases could "grant" after they had already expired. It also found the wrong refusal reason when two limits failed at once, and that some ambiguous faults were drawn as definite Write. All of these were fixed, and each now has a test. A simulation is a claim too, and it needs the same scrutiny.
