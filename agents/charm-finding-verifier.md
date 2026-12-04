# charm-finding-verifier: techniques

- Most false findings come from missing a guard elsewhere (a flag checked by the caller, an ordering guaranteed by a barrier, a path disabled by a build macro). Trace the caller chain and the build macros (#if CMK_...) before accepting.
- Trial 2026-12-03: rejected 4 of about 22 candidates. Reasons worth reusing: (1) a sender-side function rewrote the field before pup (deviceMintAck replaced the callback with ignore) - read the preparing function before trusting what the receiver sees; (2) an angle "traced" a broadcast to every PE but stopped at the name of the Converse call - read the reconverse function (CmiWithinNodeBroadcast keeps CMK_ZC_BCAST_RECV_MSG on the calling PE); (3) a scaling claim failed on a guard far away (usesAutoMeasure -> enable_measure -> no StartTimer); (4) an ordering claim failed on registration order (init.C: _registerLBManager before CkRegisterMainModule).
- "Still present?" check: `git diff <head> <current> -- <file>` on the cited file first; squash merges make merge-base useless.
- For "new overhead" claims, grep the base for existing registrations of the same kind (CcdPERIODIC callbacks already armed by ckarray spring cleaning).

## 2026-12-04, reconverse region-r (pre-PR)
- To check that a reproduction is not self-inflicted, compare the test program line by line with the header's protocol text and confirm the control run differs by one call (region-r ordtest: one CmiCounterContribute).
- No findings were rejected on region-r. Perf F1/F2 (in-flight atomic cost) were cleared by the perf angle's own timing job, not by the verifier.
