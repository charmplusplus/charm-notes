# charm-finding-verifier: techniques

- Most false findings come from missing a guard elsewhere (a flag checked by the caller, an ordering guaranteed by a barrier, a path disabled by a build macro). Trace the caller chain and the build macros (#if CMK_...) before accepting.
- Trial 2026-12-03: rejected 4 of about 22 candidates. Reasons worth reusing: (1) a sender-side function rewrote the field before pup (deviceMintAck replaced the callback with ignore) - read the preparing function before trusting what the receiver sees; (2) an angle "traced" a broadcast to every PE but stopped at the name of the Converse call - read the reconverse function (CmiWithinNodeBroadcast keeps CMK_ZC_BCAST_RECV_MSG on the calling PE); (3) a scaling claim failed on a guard far away (usesAutoMeasure -> enable_measure -> no StartTimer); (4) an ordering claim failed on registration order (init.C: _registerLBManager before CkRegisterMainModule).
- "Still present?" check: `git diff <head> <current> -- <file>` on the cited file first; squash merges make merge-base useless.
- For "new overhead" claims, grep the base for existing registrations of the same kind (CcdPERIODIC callbacks already armed by ckarray spring cleaning).

## 2026-12-04, reconverse region-r (pre-PR)
- To check that a reproduction is not self-inflicted, compare the test program line by line with the header's protocol text and confirm the control run differs by one call (region-r ordtest: one CmiCounterContribute).
- No findings were rejected on region-r. Perf F1/F2 (in-flight atomic cost) were cleared by the perf angle's own timing job, not by the verifier.

## 2026-12-04, charm persistent-m1 and Q11 (pre-PR)
- For "message to a destroyed array", read both ends: the receiver stores it without a QD process (ck.C:1357-1366), but a sender with no local manager defers without a QD create (ckarray.C:1371-1373); which PE has processed the ckDestroy broadcast decides the outcome, and a probe that delays the wrong side passes.
- "Never registered" claims on a type with a `mutable` cache pointer: check PUP, copy constructor and byte copy separately.
- Two-layer state: compare where each layer marks "started" or "destroyed" (Converse deleted the counter before posting the done that changes the Charm++ state).
- For a "check in retire()/the destructor" proposal, list every way the guarded field becomes nonzero and every way an object changes PE; a per-process exit flag set before ConverseExit guards a destructor check if the guard wraps the `CkMyPe()` call. An id that embeds its minting PE is not the current owner PE once the object can be reopened elsewhere.
- No findings rejected on persistent-m1 (20) or Q11 (5).

## 2026-12-05, reconverse #360 round 2 (4e833fe)
- For a fit threshold that replaces unconditional behaviour, compare against the PR base and main separately: "introduced by the delta" and "left in place by the delta" are different answers (finding A was a regression against main already present at the base).
- Read the launcher before judging signal pass-through: lcrun is a bash poll-and-kill loop that returns a status and ends peers.
