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
- Two code paths wait for the same event ("this PE creates the group") with different bookkeeping. Before making the irregular caller meet the invariant, ask why it is irregular at all: if it duplicates a mechanism that already exists for the same situation, route it into that mechanism and the special case disappears. charm#4399: the early insert moved from a `CkInsertIdxMsg` in the group table into `deferredArraySends`, deleting the message type, its handler, an exported wrapper and the `QdCreate`/`QdProcess` pair the first simplification had added (ckarray.C net -13 lines instead of +5), and leaving one destroyed-array check where sends and inserts had behaved differently.

- Stating the invariant once, on the shared function, gives a checklist: every caller, and every path into the function (including through wrappers such as `isGroupDepUnsatisfied`). With the action spread over call sites there is nothing to check the other callers against. When proposing (c), list every path into the function and check each against the invariant.

## Past cases
- **2026-12-05, destroyed array's late messages wait in the group table forever (persistentFamily session, charm recharm 68053e0ca, PR not yet open).** After `CkArray::ckDestroy`, a late message for the array is buffered by `_lookupGroupAndBufferIfNotThere` (ck.C:1357) against a NULL, ready entry and never processed, so quiescence never completes. First version: the function reports "destroyed" through a new out-parameter; four callers (`_processForBocMsg`, `_processArrayEltMsg`, `isGroupDepUnsatisfied`, and an abort in `ckInsertIdx`; node groups a fifth) each drop the message and call `ck->process()`, plus a comment saying not to drop inside the function, because `ckInsertIdx` (ckarray.C:780) passes a raw `CkInsertIdxMsg` that quiescence never counted. Kale's simplification: `ckInsertIdx` calls `_qd->create()` before buffering and `ckinsertIdxFunc` (ckarray.C:758) calls `_qd->process()`; then every message reaching the function is counted, and the function drops and counts once; callers unchanged; the comment states the invariant ("every message passed in must have been counted with _qd->create()"). About 25 lines at 5 sites became about 10 in 1 function, no interface change. Pattern: make the irregular caller meet the shared function's invariant, then fix once in the function. Write-up: ~/software/commperf/simplify-one-site-qd-drop.md (laptop). Draft PR charm #4399. Addendum: checking every caller against the stated invariant found two more that broke it, `_createGroup` and `_createNodeGroup` (ck.C), which reach the function through `isGroupDepUnsatisfied`, counted their copy only after the call and set its handler after it (with the drop inside, they would have written into freed memory). The per-site version would have missed them.

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- After making an irregular caller meet the shared function's invariant, compare the reworked caller with the regular handler for the same message kind: `_createGroup`'s tail became a line-for-line copy of `_processBocInitMsg` and can call it.
- For a hold or buffer case, read the subsystem's doc/internals chapter first. array-send-order.md names both hold mechanisms (the receive-side group table and the send-side `deferredArraySends`), which showed `ckInsertIdx` as the one send-side operation using the receive-side hold. `git log -S<symbol>` dates each mechanism (`deferArraySend` #4089, 2026-10-24; the insert hold ea6f30da1).
- Misuse or reachable race: trace where the dependency's reference is taken (`addManager` in the dependent's constructor) against where it is released (`deleteManager` in the destroy). A reference taken only in a constructor cannot protect a creation in flight. A rule that forbids the case by timing ("do not destroy A until arrays bound to it exist on every PE") does not qualify under (b).
- Past case, the PR itself (head 0bde6562b): F1, hold an early insert in `deferredArraySends` instead of a `CkInsertIdxMsg` in the group table (about 35 lines fewer; removes the PR's `QdCreate`/`QdProcess` pair and the one exception to the stated invariant); F2, end `_createGroup`/`_createNodeGroup` with a call to `_processBocInitMsg`/`_processNodeBocInitMsg` (about 12 lines fewer). The verifier confirmed both.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- When a function treats a broadcast's remote copies and its local copy separately (a handler set, a quiescence count), check whether one action before the broadcast covers both. Verify two facts: the handler survives pack and unpack (`CkAllocBuffer` copies `sizeof(envelope)`, msgalloc.C:59), and the broadcast leaves the sender's message unchanged (reconverse collectives.cpp restores `handlerId` after the spanning-tree forward; the non-tree path copies).
- On a second run, check each adopted simplification against the alternatives the first report offered (#4399: a separate `onPe` field versus reusing `opts`), then look for the next step the adoption left undone (the duplicated handler set and the split count left once the call to `_processBocInitMsg` was in place).
- A send-side drop of a misuse whose receive-side twin must stay silent does not qualify for (b) as a CkAbort: an abort on one side only would fire depending on which PE ran the destroy first, so it is not a deterministic check of the rule. Prefer the same action on both sides.
- In a test, when a PE sends a fact to the main chare only so it can be counted and checked, a CkAbort at the producer gives the same proof with no entry method. Also check whether a count the test already makes implies it (#4399: elements created with `idx == pe`).

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- Check whether a reservation is ever active before analysing it: find where its size comes from and whether any in-tree program sets it. The whole floor mechanism was 0 in every test.
- Compare a cheap pre-check with the allocator it guards (`hapiDevPoolReachBytes` against `hapiDevPoolNewArenaLocked`): where the pre-check is stricter it both duplicates the take and holds requests the take would grant (here a 120 s stall).
- For a no-grow-then-grow pair, read whether the growing path already prefers existing free blocks; if so the first pass is dead.
- Before proposing `CkCallstackPush` in place of a scope stack, check sites where the element is still under construction (`ckInitialized` false) and what the push and pop do besides tracking (LB timing, device-channel flush).
- A proposal that widens an existing path (drop for every balancer move) inherits every open defect on that path; list them as its preconditions (verifier note).
- 2026-12-06 #4402: for each element put on a waiting list, ask which existing loop already visits elements in that state when the list is replayed (here `forwardZCMsgToOtherElems`); but check inline completion modes (MEMCPY, CMA), where the others may still be behind (verifier rejected the claim that this removes the split).
- A value set at one site and overwritten at another before any reader runs marks the second site as the real registration point; make every participant register there (first PE like a peer: confirmed).
- 2026-12-06 (reconverse #360 r3): `getPUListForAutoAffinity` pushes a child into the queue at its parent's depth, so when the container is the cores' parent, cores and PUs mix in one queue. Check a "one PU per core first" claim by hand on the smallest tree: Machine -> Core -> PU, no package, no caches.
- 2026-12-06 (reconverse #360 r3): when a guarantee rests on traversal order ("first X of every Y before a second"), see whether restricting the input set (one X per Y, here `start_cores`) makes it hold by construction; then the fit test's count and the placement come from the same set.

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- When a fix calls an existing function from a new caller (the drop calling the arrival's `lbCheckWaitRelease`), read the function's own comment for what it assumes about how the object got there ("commonInit placed the element") and check the new caller against it.
- For a formula with branches over powers of two, try `rounddown(x - k*u, u) = rounddown(x, u) - k*u`: it often removes the "too small" branch, and a unit of 1 can absorb a "no growth" branch. Check the rewrite on the commit message's own worked examples (the reach formula became one expression, equal for every input).
- For a diagnostic text that differs by mode, check that the branch is reachable in that mode by tracing whether the producer always supplies the resource then (under +gpupool every grant carries an arena, so the `+gpupool` text in the `immigrateGPU` abort never prints).
- An equivalence claim for a fallback path can fail by over-reserving: the admission take reserves every block the source listed, including blocks a rebinding element's unpack never uses, so "take everything for an expired arrival too" is stricter than the arena-only path.
- 2026-12-06 (reconverse #340): for a segment or node pool, test whether the allocating thread can reach every free object. A private overflow list that only the depositing thread sees leaks under repeated bursts: the allocator calls `new` while free objects sit behind it. One burst and one drain does not show it; ask for a test that repeats a blocked burst and counts allocations.
- 2026-12-06 (reconverse #340): in a ticket queue with recycling, first establish how many threads can be in the claim path at once. If the answer is one (the holder of the boundary ticket on the one open segment), a single-popper free stack with no ABA problem becomes available, and atomics guarding allocation bookkeeping can become plain stores.
- 2026-12-06 (reconverse #340): when a wait loop's exit condition took several tries to get right, check whether an unconditional "pause, then redo the operation from the shared pointer" is correct. Often only the operation's own preconditions are needed and the condition is an optimisation.
- 2026-12-06 (reconverse #340): LCT's queues are at `<build>/_deps/lci-src/lct/data_structure/queue/`, with third-party queues under `third_party/ConcurrencyFreaks`. Check there before asking whether reconverse could reuse an LCI queue.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- When a commit adds a case to a protocol handler (`onCloseAck` leaving a resolution standing), find the caller that made the state reachable and check whether it can wait for the condition its sibling path already waits for. The put-back in `resumeDeferredMigration` could wait for `outstandingChannelWork == 0`, as `emigrate` does; then the handler case is not needed, and a credit-slot defect the case introduced goes with it (verifier: CONFIRMED).
- For a test that sleeps until the messages it caused are delivered, check that quiescence detection counts those messages and replace the sleep with `CkStartQD`. Also check that the mutant stops sending; otherwise the mutant run never quiesces and hangs instead of aborting.
- For an early return for oversize or vendor-allocator input, substitute the threshold relations into the general expression; it often returns the same value. Check the equality for each backend (buddy and vmm) separately, and check whether a pending fix needs the branch: #4350's vendor rounding (`roundup(block, unit)`) does.
- When one function does the same action before an early return and again after a later check, check whether the two guards can ever both apply. If they cannot, reorder the returns and do the action once (`clearMetaLBData` in `ResumeFromSyncHelper`); the reorder also covered a third early return that skipped it.
- An unassigned readonly group proxy aborts with "This group proxy has not been initialized" (charm++.h:897) on a `CMK_ERROR_CHECKING` build. Run a new test once on such a build before a production run: the -chan test's hang in Delta run 12 would have been an immediate abort.

## 2026-12-07, #4404 fix (local, base 6d11c5bae)
- When a fix adds a counter "like X but offset by one in case Y", list every reader of X and check whether X can take the new meaning. Here the only reader that could see a difference was the period-agreement max (`getMaxIter`), and it is safe because the offset PE has no elements.
- To test whether a request or notice protocol is needed, remove it and follow the first index that would be contributed with no real sample, through to the join rule that depends on that index (#4404: an index-1 reduction with no objects leads to join 1, and elements start two ahead).

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- For a vendor-specific fix that adds a host wait at one end, check whether a vendor-neutral local completion callback can carry the same flag. Here it would delete the receiver sync, the duplicated `#else` half, and the whole destination event pool (about 25 lines, two of three `CMK_HIP` blocks). State what must hold (local events order correctly; the op stays alive until the last callback; flag readers are opportunistic) and what changes on the other vendor (CUDA frees one poll later).
- Grep writes and reads of each field of the op struct: an unused field (`DeviceRdmaOp::dst_cb`, set to nullptr and read nowhere) can carry the new state without changing the layout.
- For an API declared per vendor with nested `#if CMK_CUDA`, check whether a portable typedef exists (`hapiStream_t`, hapi_portable.h) and whether a CI `nm` check asserts the symbols' absence and would need to flip.
- Keying an ordered set by (load, pe) gives a deterministic order and removes separate position maps (`peToGrpPos`). Then look for bounds checks, empty-set breaks and reset loops that the new invariants make dead.
- A macro recomputed in each test Makefile (`$(filter 1 ON,$(BUILD_CUDA) $(BUILD_HIP))`) can come from the generated conv-mach-opt.mak list.
