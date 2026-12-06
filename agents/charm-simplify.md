# charm-simplify: checklist and past cases

Angle added 2026-12-05 at Kale's request: keep the runtime from growing a branch for every case a change meets. Three questions per case a change distinguishes:

- **(a) causally possible?** Trace the chain that would produce it, against the runtime's real guarantees.
- **(b) a documented rule instead?** Only a rule that matches what programmers already assume, is short, and can be checked cheaply (assert or CkAbort naming the rule).
- **(c) one action at one place instead of a check at many?** At the producer rather than every consumer; at the one point all paths pass through; by making the state impossible.

## Guarantees worth knowing (check before calling a case impossible)
- Charm++ does not guarantee message order between a sender and a receiver; `+randomized_msgq` exercises reordering. A case that needs "A arrives before B" is possible unless something sequences them (a reply, a reduction, quiescence).
- Entry methods can run inline inside a send (`[inline]`, `[local]`, `CmiPushPE` to self since #4167 is queued, not inline); a handler can run inside progress.
- SMP: peer PEs of a process share node-level state; a check-then-act on it from two PEs is not atomic.
- `migrateMe` sends the element a message (since 2019, #2164); `ckMigrate` moves inline.
- An element can arrive on a PE in the middle of a broadcast, a reduction or a balancing step.

## Single points every path passes through (candidates for (c))
- `CkLocMgr::emigrate`: every move (migrateMe, balancer order, async LB).
- `CkLocMgr::deliverMsg` / `CkArray::recvBroadcast` / `CkArrayBroadcaster::attemptDelivery`: delivery to elements.
- `CkLocRec::invokeEntry` and the charmxi-generated entry wrappers: every entry method of an element.
- `ckElementArriving` / `bringUpToDate`: every arrival.

## Signs of question (c)
- The per-site version carries a comment warning readers away from the natural place ("do not do X here, because caller Y ..."): the irregular caller Y is the thing to change.
- A new out-parameter or return code exists only so that every caller can act on it the same way.
- One caller skips a step the others get for free (a quiescence count, a registration, a handler set). Adding it there is usually cheaper than handling its absence everywhere.

- Stating the invariant once, on the shared function, gives a checklist: every caller, and every path into the function (including through wrappers such as `isGroupDepUnsatisfied`). With the action spread over call sites there is nothing to check the other callers against. When proposing (c), list every path into the function and check each against the invariant.

## Past cases
- **2026-12-05, destroyed array's late messages wait in the group table forever (persistentFamily session, charm recharm 68053e0ca, PR not yet open).** After `CkArray::ckDestroy`, a late message for the array is buffered by `_lookupGroupAndBufferIfNotThere` (ck.C:1357) against a NULL, ready entry and never processed, so quiescence never completes. First version: the function reports "destroyed" through a new out-parameter; four callers (`_processForBocMsg`, `_processArrayEltMsg`, `isGroupDepUnsatisfied`, and an abort in `ckInsertIdx`; node groups a fifth) each drop the message and call `ck->process()`, plus a comment saying not to drop inside the function, because `ckInsertIdx` (ckarray.C:780) passes a raw `CkInsertIdxMsg` that quiescence never counted. Kale's simplification: `ckInsertIdx` calls `_qd->create()` before buffering and `ckinsertIdxFunc` (ckarray.C:758) calls `_qd->process()`; then every message reaching the function is counted, and the function drops and counts once; callers unchanged; the comment states the invariant ("every message passed in must have been counted with _qd->create()"). About 25 lines at 5 sites became about 10 in 1 function, no interface change. Pattern: make the irregular caller meet the shared function's invariant, then fix once in the function. Write-up: ~/software/commperf/simplify-one-site-qd-drop.md (laptop). Draft PR charm #4399. Addendum: checking every caller against the stated invariant found two more that broke it, `_createGroup` and `_createNodeGroup` (ck.C), which reach the function through `isGroupDepUnsatisfied`, counted their copy only after the call and set its handler after it (with the drop inside, they would have written into freed memory). The per-site version would have missed them.
