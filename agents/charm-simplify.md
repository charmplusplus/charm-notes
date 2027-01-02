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
- When a new mode writes its own placement loop, check whether the existing loop gives the same result with "stay unconditionally" plus a stable_partition, in every dimension the existing loop handles (here GPU groups); in a concurrent CentralLB strategy, existing -1 entries already make the decision PE win when all PEs take the same branch (C1b, 2026-12-07).
- (charm#4423, 2026-12-07) When a Charm++ change bypasses a Converse send call, list everything that call does besides queuing (persistent-handle walk, header->destPE stamp, urgent routing) and check each is repeated or never read. Guards copied from an adjacent site are often constant on recharm: CmiIsImmediate/CmiImmIsRunning are (0), CMK_PERSISTENT_COMM is 1. `git log -S"<line>"` in contrib/reconverse dates a deliberate queue choice: reconverse #267 is why Converse self-sends go to CsdSchedQueue (starvation), which made the thread-queue design for #4423 wrong.

- 2026-12-11 (C2a-1): grep the PR's own internals doc for "normally", "after a membership change", "later" and "deferred"; they mark code that is provision for a later stacked PR (here the hold and the topology split). Check whether that code has any reachable case in this PR.
- 2026-12-11 (C2a-1): before accepting `#if FEATURE` blocks in the layer above, read the lower layer's no-option stubs (reconverse rescale.cpp `#else`). If every call has a stub, the blocks can go.
- 2026-12-11 (C2a-1): compare the upper layer's refusal list ("can this run X?") with the lower layer's. A shorter list above means the query says yes where the lower layer aborts.
- 2026-12-11 (C2a-1): for a hold that covers several message types, find where each type is allocated (`git grep "_allocEnv(ExitMsg"`) and check it against the state that gates the hold; a type allocated only after the gate closes is a dead clause.

- 2026-12-11 (PR B v2): when a change has two mechanisms for one window, assume one and ask what inputs still reach the other; check any "kept unstarted" state against the manual's user-visible rule (a dropped matched post contradicted "re-post only unmatched posts"). When a simplification removes a guard, list each state the guard covered and what now handles it (the verifier found S1 needed S2 to ship with it).
- 2026-12-12 (#4465): for a receiver-side check on a zero-copy message type, find where charmxi produces that type (xi-Parameter.C isP2P in ParamList::marshall); a sender-side abort at the single producer is deterministic and has precedent (device broadcast abort in ParamList::size).
- 2026-12-12 (reduction-obligation-free, Y-F1 rejected): before claiming "the predicate cannot become true without a check", check on which PE each mutator's input was computed. contributorStamped runs on the inserting PE (prepareCtorMsg, ckarray.C:837), so "inProgress was true at stamping" says nothing about the creating PE. The simpler form dropped a guard whose removal left that case uncovered.
- 2026-12-13 (#4487 fix): when a fix closes a window, `git log -S"<comment phrase>"` finds guards an earlier PR added for that window ("before the listeners exist" -> #4454's null-broadcaster guard); after the fix the guard is dead and hides a regression silently, so replace it with one abort at the single registration point. To prove a member non-null on every path into a callback, list the writers of the registration map (`managers[`), not the callers.
- 2026-12-13 (#4489): when a fix adds "count at send, count at receive" at several sites, group the sites by message type: one send helper per counted type gives one place for the invariant. A single helper for all types carries exceptions (uncounted freeup; packets counted only at seqno 0).
- 2026-12-13 (#4489): when an "exactly once" flag is proposed instead of a count, look for paths that send the event twice. Here retire on a partly built tree tears down the children present, then childrenReady tears down all of them.
- 2026-12-13 (#4489): grep the .ci file for entry methods whose only caller is a direct C++ call (retire).
- 2026-12-13 (mcast-proxy-copy): for a change that splits one handle into a "user handle" and an "internal handle", list every function that takes the user handle, including public API that tests call (`git grep -n "rebuild(" -- tests examples doc`), and check that each handles "handle superseded" the same way. Here 2 of 4 followed the forward; 2 aborted or returned.
- 2026-12-13 (mcast-proxy-copy): section callbacks (`CkCallback(ep, sectionProxy)`, ckcallback.C:188, 203) copy the proxy cookie. Cite them when a rule would forbid copies of a section proxy.

- **2026-12-14, MISS: the section root need not move (charm, local branch mcast-proxy-copy 9807d8a2a, stacked on #4489).** The change added per-PE root records with forwarding (`fwd`), so that copies of a section proxy stay valid when the root moves by `resetSection`. The simplify run looked for simpler forms inside that design. Its answer to "could a rule remove the forward chain" considered only rules for programmers, found none, and confirmed the design. Kale proposed removing the capability instead: the root never moves. A multicast from a migrated owner or from a copy goes to the home PE, one hop, never a chain, and `resetSection` becomes a no-op. That deletes the whole root-move protocol (retrieveCookie, recvCookieInfo, retire, redNoPending, pendingRetrieve, oldtree). It is the source of most CkMulticast fixes in 2026-10..12 (#4032, #4131, #4181, #4185, #4188, the `-double` case of #4489). The step that would have found it: question (d), added to the definition the same day. Ask whether the feature is worth its mechanism, with the bug history (`git log -- src/ck-core/ckmulticast.C`) in hand. The orchestrator's brief also anchored the run: it described the forwarding design and asked only about simplifications within it.

- 2026-12-14 (mcast-home-root): To test whether a "replaced before built" flag is needed: list every writer of the obsolete flag and every sender of freeup, and check each acts only on an entry past childrenReady.
- 2026-12-14 (mcast-home-root): A public API kept "because it is public": grep for callers (here all inside #if 0) and the manual; offer to make it schedule the automatic path.
- 2026-12-14 (mcast-home-root): When an error-checking tag sits beside a sentinel value, check whether the sentinel already separates the kinds in every build — and (verifier) grep every function that rewrites the other fields while keeping the sentinel (CkGetSectionInfo keeps redNo), which is why SIMP-F3 was rejected.
- 2026-12-14 (C2, post-one-transfer-path): for fields written back into a message after a transfer, list the readers by consumer:
  - the generated regular branch (extractPostedPtrs);
  - CkPackMessage's zero-copy type condition (ck.C);
  - every deregister* caller.
  Then date the writes with git log -S. Here they came from the post-broadcast era (#3387), whose readers #4483 removed.
- 2026-12-14 (C2, post-one-transfer-path): to show a feature is compiled out on recharm, check three places:
  - the cmake override (detect-features.cmake:38 and its REMOVE_ITEM);
  - a grep of the built include/;
  - the reconverse function that would produce the mode (findTransferMode under #if CMK_USE_CMA).
- 2026-12-14 (C2, post-one-transfer-path): when a change routes several callers into one function, look for a per-caller preamble (postTransferStarts) and find which callers skip it. The skippers (the node-level calls) were the irregular mechanism, and that led to question (d).
- 2026-12-14 (C2, post-one-transfer-path): read commperf/.claude/open-questions.md and its Revisit section before raising (d): the node-level post calls were already N3 and #4414.
- 2026-12-14 (#4502 misc2 round 1): For a check charmxi emits per entry method, follow the generated send to the runtime call (CkSendMsgBranch) and check whether the envelope already carries what the check needs (CMI_ZC_MSGTYPE is set during marshalling); one runtime site can replace generated code in every entry. Exception: device parameters, whose marshalling (CkRdmaDeviceOnSender) runs before the runtime function.
- 2026-12-14 (#4502 misc2 round 1): For a send form the runtime "supports" by accident, compare the quiescence create() count at the sender with the process() calls on the receive path; a mismatch shows the form was never supported (question d).
- 2026-12-14 (#4502 misc2 round 1): For a private "held until X exists" list, check whether the envelope's group-dependency fields (GroupDepNum, setGroupDep, isGroupDepUnsatisfied) already express X, and where CkReadyEntry runs relative to the constructor.
- 2026-12-14 (#4506 round 1): For a pack/unpack fix, list existing reads of msgBuf that run without a preceding unpack (getRootNode at ckrdma.C 473, ~1305, 1400); they show the block's state on that path and which helper's repack is irregular.
- 2026-12-14 (#4506 round 1): For (d) on a zero-copy collective, compare with the plain path's copies per hop: reconverse CmiSyncNodeSend memcpys per child (convcore.cpp:1880), so the ZC tree saves CST_W copies per relay node, not just the root copy.
- 2026-12-14 (#4506 round 1): On recharm CMK_USE_CMA is 0 (cmake/detect-features.cmake:38); CMA cases in ckrdma.C are dead. Check before counting a CMA caller as covered.
- 2026-12-14 (post-docs-hints round 1): For registration modes, follow the mode down to the backend call: CmiSetRdmaBufferInfo (reconverse conv-rdma.cpp:969-994) ignores it, so REG, PREREG and UNREG are identical on the RDMA path, and on the memcpy path REG registers and deregisters for nothing. Look for a sibling path that already uses a fixed mode (the Send API's receive side always builds CK_BUFFER_UNREG, ckrdma.C:864); if so, propose ignoring the field and list the users that still compile.
- 2026-12-14 (C5 device-post-hold round 1): When one message kind gets a different policy from its sibling for the same event (host post messages kept back during a pending migration, device post messages delivered and held), ask whether one policy plus a documented rule covers both, and price the deletion: lines, counters, tests to rewrite, and the cost to a program that breaks the rule.
- 2026-12-14 (reconverse G2 round 1): Before keeping a failure cache, check whether a per-item flag already limits retries (rec->ipcTried: one open per registration) and whether an earlier check now catches the cause (deviceVisible). For a table of function pointers, abort at install on a partial set of members that are used together, so consumers do not each test one member.
- 2026-12-15 (#4508 independent review): For tracking keyed by an envelope pointer and released at delivery, list (a) every caller of the arrival helper and (b) every path that delivers a copy in place of the tracked envelope; a per-wrapper release obligation that two paths already miss argues for one release at CkDeliverMessageFree (before CkInvokeEP; measure the per-delivery cost first).
- 2026-12-15 (#4508 independent review): On recharm, NOREG vs UNREG is NOT only isDeregReady: registerMem/deregisterMem (reconverse conv-rdma.h), registerForTransfer (conv-rdma.cpp), ckrdma.C srcRegMode/dest.regMode == UNREG tests also differ. Grep both constants in charm and the pinned reconverse before claiming two modes are equivalent.

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-4) To decide whether a "before startup" case can happen for a Converse-level handler (CCS, Ccd), check where the trigger is polled (CCS only through `CsdPeriodic` in the scheduler) and whether PE 0 calls `_initDone` before its first scheduler pass (yes: `_initCharm` via `_sendReadonlies`, `CkRestartMain`, `CharmFinishInit`). On PE 0 the case cannot happen, except from a scheduler nested in startup code; on PE k != 0 it can, because startup groups are built at PE k's own `_initDone` (`_processBufferedBocInits`). #4510 removed the before-startup branch.
- (C2a-4) For "register in every run, or on every PE, so the client is not left waiting", read reconverse `CcsHandleRequest`'s unknown-handler path: it replies at once with 0 bytes. Ask what the registration adds beyond that; here only the reason text, so the handler moved to PE 0 only and the off-PE-0 refusal went.
- (C2a-4) For a handler that takes a short form of another handler's payload, write both as the call they end in (`CkRescaleRequest(target, keep, cb)`). If the calls are identical, the short form is a convenience, and its own validity checks often exist only to build its argument (`realloc` and `set_bitmap` became one handler).
- (C2a-5) To answer "what does this mechanism prevent at this stage", find the internals sentence that says what the check it works around is for (doc/internals/rescale.md:50 at ee2bd0564: in a no-op rescale the vote entries decide nothing about elements in flight). A mechanism whose only effect is to avoid tripping such a check has no correctness role until the check's purpose arrives, which makes it a (d) candidate: wait for the stage that needs it (C2a-5 was shelved until C2b).
- (#4512) When a PR keeps two pieces of staleness state ("the flag covers order X, the number covers order Y"), ask whether the message carries data the receiver could read from the record. If the message only wakes the receiver, one flag is enough, and the second order becomes "the first message does the work, the second does nothing" (form ii, adopted). Before preferring the smaller diff ("bump the number at the superseding site"), check what a skipped message leaves set and whether a reader goes wrong when no later post follows (`orderedMoveWaiting`).
- (C2a-5) When a PR says "a later request replaces a pending one" for one mechanism, check every other place where two requests for the same element meet (a hold deferral overwritten at `emigrate`'s `deferMigration`, a rescale deferral carried across a move by pup). An exception that keeps the older request usually costs extra code: a pup field, a re-listing, a documented limit.
- (C2a-5) For a deferral with a window, try the deadlock shape "the program waits for the deferred move's arrival before the event that closes the window" with each kind of element the window applies to, not only the one the design considered (VB1).
- (C2a-5) For "is the second site needed", ask which test reaches it. If every test call goes through the first site, the second has no failing test, and its case is often already described elsewhere in the docs as accepted behaviour (VB10a: delete the `ckEmigrateCounted` site).
- (C2b-1) For state that outlives one request (`rescale_kept`), ask whether the next stacked PR keeps it. If the PEs exit and are renumbered there, it is interim state and a (d) candidate; also check whether an existing user call (`set_avail_vector`) already gives the capability. Dropping `rescale_kept` removed V2, V3, V9 and V15.
- (C2b-1) For "refuse at the request or catch at the count", read each accepted strategy's handling of the case before the count runs: GreedyCentralLB and GreedyRefineCentralGPULB `CmiAbort` on a non-migratable object on an unavailable PE, so the count never runs.
- (C2b-1) For a check whose set is "too wide", prove the safe direction with a chain of implications (`keep[p] == 0` => unavailable in the step's vector => `decided_avail` false => counted), then confine the inexact direction to a pair of features and the one element kind the strategy cannot move.
- (C2b-1) To decide "reducer or second message", ask what orders the second message relative to the reduction result. If nothing does, PE 0 needs a waiting state, and a stateless reducer is smaller.
- (C2b-1) For "carry X in the decision message", grep the per-step fields that already make the same trip (`avail_vector`, `rescale_seq` in CentralLB.C and BaseLB.h/.ci) and ask whether the proposal deletes anything.

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r2) When a call makes a new helper object each time (a reducer per `setReductionClient`), ask whether one long-lived object with a settable field removes the hang, the leak and the timing rule together.
- (home-root r2) A flag that equals a predicate on another field (`freeRequested == (expected >= 0)`): list the writers of both, then fold the flag into the predicate. A function kept only to abort becomes `= delete`.
- (home-root r2) When a pointer parameter's ownership changes (caller keeps it, callee copies), offer a by-value overload and deprecate the pointer form; documented `new T(...)` call forms then leak silently otherwise.
- (lazydel) For a virtual hook, grep overrides and callers that pass non-default data, and `git log -S` its origin; a hook whose only override is the base (DelegatePointerPup, from removed comlib) can be deleted with its pack/unpack machinery, and defects living in that machinery go with it.
- (lazydel) Put a restart property in the type's own pup (CkSectionInfo) instead of in one holder's pup (CkSectionID); that covers holders in user code too.
- (lazydel) When several user-facing entries each dereference the same cookie, one accessor with the NULL test replaces the per-entry checks and gives one abort message.
- (4517) Before accepting a saved counter that keeps ids unique across a restart, list everything in the checkpoint that stores an id; if nothing does, assigning new ids at restore removes the counter.

- 2026-12-16 (G5): price the blocking version of an asynchronous copy protocol at a load-balancing step before accepting holds and deferrals; count the states the split creates (here a new abort existed only because copy and pack were separated). Check a recorded decision's premise against the code (Q116's "(b) needs (a) for the mock" was false: mock device memory is host memory).

- 2026-12-16 (4531): for a fix inside a vendor-branched utility, first check which branches can compile on recharm (`converse.cmake` writes `topomanager_config.h` empty; `src/arch` holds only `reconverse-*`), then ask what information the generic branch really carries (a 3-D Hilbert walk over a 1-D host list carries only "processes grouped by host"). Read reconverse's `create_partition_map` before counting a partitioning path as a consumer: it aborts for every topology-aware scheme. When a consumer's comment restates a producer property, look for it at the producer's declaration and in the manual; if absent, propose it there.

- 2026-12-16 (4530): to argue away a "just in case" request in a "hold until X" fix, list every route by which the message can reach the holding PE and the event that already releases the buffer on each; if every route has one, the request can go. On classic `homePe(id)` (creating PE) and `homePe(idx)` (the map) differ and `informHome` updates only the latter, so any request by id may get an old answer (recvMsg's own TODO, ckarray.C:1907). When a fix adds a branch just before an existing CkAssert, check whether the assert states the branch's premise (`CkAssert(!isRemote(id))` -> hold when `isRemote(id)`). Follow each local variable past the new branch to its use: `elem` reached `deliverToElement` null, a defect present since #3313.

- 2026-12-16 (4528, own fix cc3d9854d): for "register X only at first use", list the first-use hook's callers against every writer of the state the watchdog inspects; if any writer bypasses the hook, reading the state at one point (or marking at every writer) is the single point. When folding a new condition into an existing sentinel field, rerun the defect scenarios of the code it replaces (the verifier rejected one such fold because it widened a stale-sample defect).

## 2026-12-17, reconverse #399
- For "wait for X before teardown" over LCI, grep LCI for pending_ops / test_drained / wait_drained before accepting a backend-side count: LCI counts every user-posted op per endpoint (including buffer-copied puts it reports done at post), and free_device already drains; the fix was moving LCI's drain earlier. Adopted; it removed 8 count sites and two hot-path atomics.

## 2026-12-17, reconverse IPC handle bytes
- Before accepting "the vendor returns different bytes per call", read the probe's source and the runtime wrapper for uninitialized output buffers. Here both declared hipIpcMemHandle_t without zeroing; HIP fills ~52 of 64 bytes; a 55-line owner-side cache became a memset.

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- Find write-only header state by listing the accessor macros and grepping each for callers, then grepping reads of the field that carries the same fact (MRFIELD).
- An added assert pinning a parameter: count the callers; if free already assumes the value, drop the parameter.
- Grep `posix_memalign|_aligned_malloc` before accepting new `#ifdef _WIN32` aligned-allocation blocks.
- A cross-repo dependency can be made a compile error through a constant only the new lower layer defines.

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- For "should X update cached state when Y is called": first check whether Y is a function or a macro over the vendor call, and whether applications call the vendor function directly (ChaNGa calls cudaSetDevice). If either holds, a per-call query is the only rule that covers every path.
- When a change adds an abort on a resource operation, trace where the resource comes from; a pool fed by earlier calls can hand over a resource made under different state, and the abort then names the wrong cause.
- When a note branch exists only for a mismatch that a later check turns into an abort, see whether changing the comparison makes the mismatch impossible in every mode, so the note can go.
- Grep CpvExtern(int, <name>) across src/ck-core to find readers of a HAPI Cpv outside hapi_impl.cpp (ckdyn.C here).

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- (predict) In a multi-commit branch, check whether a later commit's mechanism covers an earlier commit's case: commit 2's replacement point in `GetObjData` (after `+LBAsync` scaling) made commit 1's second timer unnecessary (one timer, about 45 lines fewer; adopted).
- (predict) Before accepting a hand-written loop over an element's bound arrays, grep for `CkLocMgr::callMethod`: it applies `CkPersistentScope` and `CkDeviceChargeScope`, which the copy dropped.
- (predict, difflb) Check that new guarded code is live in some build: `CMK_LB_CPUTIMER` is defined nowhere, so blocks under it compile in no build; a guard on `lbObjDeviceLoad` (0 without `CMK_GPU`) does nothing on CPU builds.
- (difflb) Options a module parses belong in its own initnode (`DistributedLB::initnodeFn`, MetisLB): registered in LBManager, they are accepted silently when the module is not linked.
- (difflb) When a simulator (lbsim) keeps a sequential copy of a distributed protocol that already differs from it, propose one pure function that both call, run centrally on data the step already gathers.

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- When a platform port fakes a type or macro so that an `#if defined(MACRO)` guard turns on, list what each guarded site actually uses. The guard may stand in for a capability the library reports at run time (`hwloc_topology_get_support()->cpubind`).
- `git log -S"<guard>"` counts how many per-platform branches the stand-in has caused (#244 for macOS, #406 for Windows).
- For a configuration path that never worked, grep the scripts for its users before accepting a repair; deleting it may beat turning it on (the ENV{HWLOC} fallback here).

- 2026-12-19 (#4568): for 'a flag honoured at each framework', list GetTime callers separately from BackgroundLoad callers (MetaBalancer and DistBaseLB use the latter). CmiGetArgFlagDesc removes only the first occurrence: a test that adds a flag by default must avoid duplicates or set it in its initproc (_loadbalancerInit runs before enumerateInitCalls).

- 2026-12-19 (reconverse #408): when a fix adds a "gather at the leader, then broadcast start" gate in front of an existing setup exchange with the same shape, list what the old exchange's messages carry that the gate's do not (here only the leader's pid); the old rounds can ride on the gate (shm: ~90 lines and 3(n-1) messages removed). To test whether a keyed registry is real generality, check whether the resources it names include the key and whether an early return already makes later calls no-ops. For a defensive check on a handler, trace every sender back to the gate: if the gate implies it, the misuse shows up elsewhere (a hang) and the doc should say so.

- 2026-12-19 (#4574): when consumers look up data by key (obj_start[pe]), fixing the order at the producer (fill / depositData) covers every consumer; before accepting new range checks, look for an unchecked later use of the same index.

- 2026-12-22 (reconverse#418): before judging a new cache, grep for existing caches of the same resource (`git grep -n "allocationId\|reg_cache\|registerMemory"` in reconverse and charm); #418 was the third device-registration cache (regions #391, charm's pool map). For a (ptr, size) key, ask what happens when the size changes for the same buffer. For "rely on the library's fix", check which networks the library's cache is even on (LCI's is off for OFI).

- 2026-12-22 (reconverse regcache follow-up): before accepting a mitigation, read the review that asked for it for its precondition ("once V2's premise is measured") and trace whether it closes the motivating scenario (a drop run on uses cannot be ordered between a free and the next cudaMalloc). When deleting a cleanup, compare retention against main too, not only the branch head.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- Question (d) on a per-step "do X together" bit: list every reason a step is already synchronized (here `+LBSyncResume`, `+LBAsync` at `LBManager.C:479`, rescale steps, the persistent bit). The steps left over are all the per-step machinery buys. `git grep -c -E "<identifiers>" -- src` sizes the plumbing in each file (118 lines in 19 files here).
- In-tree reliance on per-PE resume: grep tests for `ReadyMigrate(false)`. A hold released by an element on a PE that has already resumed (`period_selection -ahead`, 4 rows in meta_lb_test/Makefile, `period_selection.C:72-76`) hangs under a global resume barrier. Do this before proposing one.
- Read the decision file the PR answers (`REVIEW-charm-patch.md` in the inbox) to see which design was asked for. Here the scan was the reviewed design and the counter was optional, so "scan instead of counter" reverses a review item rather than adding a new idea.

## 2026-12-23, charm#4435
- Before accepting "declare the members in every build", check the gated feature can be built at all (grep each identifier for a declaration; count callers; find who defines the macro). An unbuildable feature is deleted, not preserved.
- List a library's PRIVATE compile definitions: each is a possible layout split; deleting dead ones narrows the hazard more than a runtime check.

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
- For a "restart sets what the constructor sets" fix, list first what `CBaseT1` already sets and restores: its constructor runs `thisProxy = this` for every constructor, and `parent_pup` does `p|thisProxy` after the parent's pup (charm++.h:486-491), so a `thisProxy` assignment in a pup is redundant. Then grep the class header for its own `thisProxy` member, which hides the CBase one and is set only where the class assigns it. 443cbeb6d (2017) deleted these members from eleven LB headers; DiffusionLB's came back with the port in cb4f6530e (#4566), found with `git log -S`.
- For an on/off flag in LBManager, list which dispatches use `currentLBIndex` (`InvokeLB`, `Migrated`, `nextLoadbalancer`) and which read the flag (`StartLB` only, LBManager.C:845). A flag with one reader that mirrors the index is a second record of the same fact, and here it was the record the restart had to rebuild.
- For cached "constants" that an init sets, grep their writers. A member written only from `_lb_args` or a literal need not be state, and then needs no restart code (DistributedLB `kUseAck`, `kPartialInfoCount`, `kMaxPhases`, `kTargetRatio`).
- `git log -S"<member>"` on the original balancer commit dates a "mode with no caller" (`kUseAck` always true since f4b22af92).
- Rejected by the verifier: "every new ckpt_async row checkpoints before any step". Before saying when a test checkpoints relative to a step, check whether `mystep` is pupped and read the restart's own `+LBDebug 1` output; the restart printed "Load balancing step 1 starting", so step 0 ran first.

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- When an option requests a capability a library may refuse, ask whether a safe fallback exists. If not, stop at startup. Then check whether the new test has a skip for the same condition.
- Inside `LrtsInit` on classic MPI-SMP do not use `CmiAbort`: before threads start, `LrtsAbort` waits 10 s for the comm thread. Rank 0 prints and calls `MPI_Abort`.

From reconverse#428 + charm#4626 (a poll source in the scheduler, 2026-12-23):
- For a new "poll this in the scheduler" hook, first consider `CcdSCHEDLOOP` (all three schedulers raise it every iteration). Here it was measured and rejected: 100-170 ns more per message while armed, on 365 ns.
- A new "is this mode active?" query, a "too late" flag and a "before ConverseInit" rule together suggested a different call: set per PE, while running, with the answer as return value. All three went away.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- When a wrapper branches to choose a C++ overload, read the overloads' common private function and the sentinel's value; but check that the merged form is one the C++ API documents (an uncounted whole-region target is not, so the branch stayed).
- Grep the bindings that exist for each new C function, to find modes nobody calls.

From message mode S1 (+region_messages, 2026-12-24):
- For a reply addressed to an object that is held in place until the reply arrives, a Converse message to the issuing PE looked up by a job-unique key replaces location-manager routing and removes token collisions between incarnations (verified).
- For a new "policy X, but drop instead of abort" enum value, list the hooks the policy already calls; if every hook already decides, "the hook returns, so drop" replaces the value (verified).
- Before proposing "one counter, receiver splits by mode", check what the receiver's predicate answers for keys whose record is erased and which unsolicited messages arrive after the erase (rejected here).

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn 0fa22a56a, later #4627, 2026-12-23):
- For a new filter added to several candidate scans of one pass, check whether it folds into a per-pass bound every scan already tests (`capacity`). Keep a strict inequality exact with `nextafter(x, -inf)`, and pin the equality case with a test. The v2 branch adopted the fold (next entry).
- For a "stay on ties" rule in a greedy placement: with measured loads exact ties happen only at load 0. Test any simpler phase-1 form against LPT order with a hand example in which an arrival heavier than a non-fitting local object is the only object that can take that local's PE.
- Before calling a library mode unused, check out-of-tree simulator branches: `git grep -n MetricComm origin/lbsim-sim`, and `git merge-base --is-ancestor <port> origin/lbsim-sim` to see whether the branch has the code at all.
- When a debug counter sits inside a multi-pass scan, work out how many times one object can be counted per step before reading it as a count of objects.

From charm#4609 round 2 (synchronized resume by default, c5706be03, 2026-12-24):
- When a PR turns a per-step decision into a run constant, check each cached copy of the old value: `barrier_after_lb` became equal to the call it was ORed with. Also find the comments that justify reading the value late ("can be turned on after construction"); they go stale at the same time.
- When a PR deletes the reader of a flag, `git log -S` the setter's side effect. `setStepRescale` set the sync bit only for the persistent aborts; the term outlived its reason and was kept only by a test branch that no Makefile row runs.
- For an opt-out flag with a documented user guarantee, check whether any program could meet the guarantee as written. A guarantee that restates what the runtime does under the flag cannot be met. The proposal to drop `+LBNoSyncResume` went to Kale, who chose the middle form: keep the flag, call it unsupported for single-trigger programs and non-AtSync migratable objects, and state a rule a program can meet.
- For duplicated refusals in creation functions, look for the private helper every public constructor calls (`runningRecord`), and count its callers with `git grep` across src.

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2 68109b28f, later draft #4643, 2026-12-24):
- For a new filter at several scans, check whether a margin already makes strict and non-strict comparison equivalent. If it does, `capacity = min(quota, room)` folds the filter with no `nextafter` (adopted in 8f32c977d). Then look for a scan site no test reaches: a fixed-input harness with an empty communication graph never exercises a boundary-only prescan.
- A debug count that needs a per-object flag set inside the scans can be computed once from the end state, inside the debug-only accessor, which removes the side effect from the scans. The verifier found that the end-state count differed from the scan count on 9,592 of 40,000 random inputs: state the count's new definition before a test pins it.
- For a new "one more exchange after the loop" message, compare its payload and send point with the loop's own first exchange. If it equals the exchange for iteration R, run the loop's exchange once more and skip the body. Then list the readers of the overwritten vectors after the loop (`stepTarget`).
- Read the rounds' stopping rule before proposing a stand-in for a neighbour's value. A stop at "the heaviest is within 1.1 x the mean" leaves light processes unequal, so "assume converged" is wrong there.
- `grep -rhoE "[0-9]+ round\(s\)" <logs> | sort | uniq -c` on the author's `+LBDebug` logs gives rounds per step, which prices a per-step addition against the per-round cost.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, slots claimed on demand, dump format 5; round 1 at bb963b6c4, all four proposals adopted in round 2, 2026-12-24):
- Records in a side buffer pointed to by a copied struct: list every producer caller and classify where its copies point (into a message's buffer after the pack, into the database's per-object record, or nowhere). A mixed answer suggests "the producer fills the caller's buffer": `GetObjData(dp, records)` replaced three ways records reached a container and, as a side effect, removed the freed-record read and a stale hook value.
- `git grep "RegisterOM("` before merging `LDCallbacks` members: one caller (`CkLocMgr`) made one per-object step callback safe in place of `stepLoad` plus `stepSlots`.
- Check `PUP::as_bytes` (default 0, pup.h:1177) before assuming a trivially copyable struct in a vector is pupped raw: without it each element is one PUP call.
- For a "read old dumps" path, check whether the consuming simulator has its own reader (lbsim's `lbsim_dump.C` reads formats 2-4 itself) and which in-tree runs reach the path. For "a case only for dumps without X", trace which options write a dump and whether they also claim X: every format 5 dump comes from `+LBDump`, which claims both slots, so the size-0 case was unreachable.
- For "claimed last so offsets do not move", find what needs the order and what the late claim couples to. The dump slots were claimed last at the freeze only to keep old inline-record dumps aligned, which tied the setter drops and the `+LBSim` read to the freeze; dropping the old format let the claim move to startup.
- When hooks already fill a slot every step, a setter is a second way in with its own drop rules (a no-op while unclaimed). Check its users (here only the PR's test and manual) before keeping it.

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- An exported helper with no caller whose meaning the change alters (getCurrentTime): grep the lower repository, the whole consuming tree (not only src), classic src and the sibling clients; delete it, so an out-of-tree caller gets a link error instead of a silent change.
- A value kept both as a time_point and as a double: list the double's readers; here one sat behind a constant-0 predicate in the upper layer.
- A test that perturbs a libc call: alternating perturbations are needed only when the baseline read is itself perturbed. But a "no loss in power" claim for a simpler test holds only against the test it was compared with: with a read counter, one armed call misses a timer that reads the bad source on some calls only (the verifier's mutant table).

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
- Check a "keep today's guarantee" premise in three places: the old mode's manual section and the API's own rule for the operation (the `CkGet` rule: origins tell the owner when their gets are done); the test's own option refusals (`region_holds` refuses `-nocounter` with `-anylb`); and the only caller of the old wait (`git grep -n "requestCounts("`: called only inside `CkPersistentBeforeMigrate`, so only for migrating owners).
- When a change implements a decision of Kale's, read the decision text and the cost it quoted (`.claude/open-questions-history.md` in the session folder) and compare it with what was built. Q205 said "today's guarantee" and "a count request"; the implementation became a barrier hold, a reply hold and acknowledgements that travel with the owner.
- Before accepting a new hold on a shared runtime object, grep that object's existing gates (`turnOn|turnOff|RegisteringObjects`). LBDatabase's anonymous handle (`idx == 0`) has been a counted barrier hold since 2004; CentralLB and DistBaseLB use it.
- For a deferral that exists because a delta count can be overtaken, try monotone totals with max at the receiver. Then check whether two counters that start from zero can share one receiver key (`sameObj` ignores the incarnation), and the deletion rules for origins holding live entries.
- When a new refusal removes a state (M94), re-check every predicate that distinguishes that state, and any earlier rejection whose reason depended on it.
- For an "acknowledge at once if X" shortcut, find what else ends the wait (here message arrival, `dropBalances` at the Converse destroy's completion, `flushStepAcks`). If something else always ends the wait, the shortcut only shortens it. If X becomes a coarser test (a per-PE boolean in place of a per-array list), the shortcut must be deleted in the same change, or live peers are answered at once (verifier condition).
- For a weighted table with a fallback list, recompute the shares with each weight set to 1: weights that change nothing can go. Count how many later PRs placed work outside the mechanism; that is evidence for question (d) (reconverse#433).
- For a sentinel that guards a scale factor, substitute the clamps: with a reset value of 1 and a factor in 0.5..2 the guard changes the result by at most 1.
- When a library is newly linked whole, list its sources that no registration reaches.

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- For a copy-constructor omission, sort the fields into "section parameter" and "state of this tree". If every reader of the parameters is on the root and a per-section record that is never freed lives on the same PE, the parameters belong on that record and the copy can go.
- For question (d) on a locality feature, read its trigger first: `needRebuild` is set only by a completed reduction or by the public call.
- To find users outside the charm tree, grep local application clones (~/software/changaAlltoall/changa) for `ckSectionDelegate` and `CkGetSectionInfo`: ChaNGa's -fPush relies on rebuilding.

### 2026-12-25, charm#4653, section commits (rescale)
- For "has this state changed since I sent it", compare the packed bytes with those sent. It replaces a flag that every writer must clear.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- For a checkpoint pup function with a branch on "which kind of restore", list every caller and whether it sizes, packs or unpacks, then check the `#if` around each unpacking caller. Here the only non-disk unpack was under `__FAULT__`, which no build defines, so the branch could go.
- When a change replaces a table, check that the bulk-delete function it ports still has a caller (`CkDeleteChares` had none). The port had added a parameter and a silent return only for it.
- For a "send at most one notice per message" flag, ask when a message can pass the notifying point twice. If only for a target that no longer exists, the flag serves a program that aborts anyway.
- After a protocol change, grep the readers of each envelope accessor: `getByPe` lost its last caller while `setByPe` stayed.
- When a sender function and a receiver function both switch on the same table state, try letting the sender return its own PE for the cases the receiver already handles, and price the extra scheduler pass.

- 2026-12-25, reconverse efa-put-delivery: when a fix changes a backend contract, `git log -S` the old premise's words to list earlier workarounds (#246, #342 here) and propose deleting each. Verify every remaining caller and provider branch first: the verifier rejected deleting the +ipc network-only scope (still needed for CmiIssueRputSignal and shm gdrcopy writes). A counter that a library assert already forces to 0 reduces to "was the line removed": an abort says it in every test (kept).

### 2026-12-26, charm#4675
- A template split on a feature flag (Proc<N, rateAware>) can collapse to one type when "off" equals "on" at the identity value (speed 1: x*1 and x/1 are exact) and the producer already returns that value when off; here about 100 lines. Left for after 9.0.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- For "stop telling X about Y", split the cases by whether X already shares the state. The subset where it does often needs none of the compensating rules (here, home in the same process).
- Compare the messages a change saves with the messages its repair rule adds, per kind of sender. A lazy repair can send the same message the change removed.
- For an exception justified as "costs nothing", check whether the sibling case without it is already accepted as correct; if so, the exception can go.
- Before proposing "ignore this update", list the readers for which "no location" means "does not exist" (`requestDemandCreation`, `homeKnowsDeleted`).
- For a null or equality guard in a function called only on delivery, list the callers and check it against the model's invariants; it may be an assert.

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- When a refusal reads per-step element state (lbStepPending / AtSyncStepInFlight) inside a function emigrate re-enters (hold deferrals, nextPe safe point), list the writers that clear that state between the order and the departure (ResumeFromSyncHelper clears it for async joins since orderedMoveWaiting excludes lbOrderedAsync). Decide such refusals in recvMigrate.
- A guard copied from migratesAtSyncStep (`_lb_args.lbAsync() ||`) reverses its meaning when the function's early return means "accept". git log -S"<guard text>" dates the original.
- Before accepting a runtime test gate, check whether the mock keeps copies and completions as separate entries (mockPoll); if so a test-side table wrapped through CkPersistentUseDeviceOpsForTest can hold onComplete with the same meaning and no runtime API.
- Compare a design document's summary with its decisions section (S1B-DESIGN summary line 16 "or with a stream" was the simpler rule section 4 dropped).
- When an internal function's signature changes only to pass a value up to a new exported call, grep both trees for readers of that value.

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- For a header of pure mapping rules, check whether derived quantities (representative, slot) are generic functions of the base rule (each rank's device). "Index among the ranks with the same value" replaces per-mapping closed forms, and representative = index 0.
- For a host-only test of a helper that receives already converted values, check that the bug lived inside the helper. peerDevices received global indices built by its caller, so its test pins nothing.
- Compare every "count of processes on this host" with every "rank on this host". A ratio CmiNumNodes()/CmiNumPhysicalNodes() beside an enumerated rank means a crash on hosts with different process counts. A guard such as `i < host_procs` shows that an earlier author met the mismatch.
- For a shared name derived from the environment, check what the opener does on a mismatch: shm_open with O_CREAT plus a size busy-wait turns it into a hang. The barrier before the open makes both unnecessary.
- `git grep shm_open -- src` finds sibling segments with their own naming rules (ckdevicechannel.C).
- For "one PE per device does X" roles, check whether rank 0 looping over device_managers with hapiSetDevice (the hapiGpuTraceFinish idiom) removes the role.
- The only +gpushm-versus-RDMA measurements are in charm_best_practices.md (search "+gpushm"). Cite them in any question (d) on that path.

### 2026-12-26, seed-local-first (process-first seed balancer, own change before its PR)

- For a change that adds a second level (PE, process) beside a flat one, write the general form for one process and for one PE per process. If both reduce to the old behavior, the mode condition can go.
- For a merge of two neighbor lists with duplicate tests, ask whether the lists can be disjoint by construction.
- For a "did anything" flag, check whether the entry condition already implies it.

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- When a fix adds a test hook that parks an operation, git grep "TestPark\|ForTest" -- src/ck-core/*.h first; check where each hook parks (at issue: issuing PE; at completion: any PE thread of the process -> release on every PE).
- For a "wait while X" predicate beside a new lifetime assert, choose the predicate at the granularity of the object that must outlive the operation (the manager, not each array); list every caller of the deleting function and every eraser of the pending set.
- A flag reset at the top of a re-entered function is dead if every path sets it again or deletes the object.
- For question (d) on zero-copy pup_buffer: the same function's device path already lands first (bufferedHostMigrateMsgs), and isomalloc's use_rdma defaults to 1 (AMPI heap on the copy).
- git log --oneline <base> --grep="zero-copy pup\|pup_buffer" -i dates this period's fixes; git log -S"bufferedActiveRgetMsgs" misses most.

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a hold count with a per-holder flag and several reasons to hold, list each reason's begin and end sites and every reader of the resulting state (on); if another flag (startedAtSync) already gates every reader during one reason's window, that reason's only effect is what its release does, and one call can do that.
- A per-holder boolean shared by two reasons: look for a release meant for one reason arriving while the flag is held for the other.
- git log -S"|| startedAtSync" -- src/ck-core/cksyncbarrier.C dated the guard and the receivers to the same commit.
- Grep the internals doc for "turnOn"/"last release" to find what a registration is actually used for.
- Grep local application clones (ChaNGa, charm4py) before calling a public barrier function unused.

### 2026-12-26, charm#4684 round 2, independent later round by the recharm session (head 1a63d3917f)
- For state set at a release and cleared when a queued follow-up runs, check whether the follow-up can run inside the releasing handler: if everything the release sends goes through CkDeliver_queue / _skipCldEnqueue to this PE, the window disappears instead of being tracked. List the arrival tails and the GPU scopes around them. (Verifier caveat: user code called inside the handler, such as ckJustMigrated, can still send inline; and running a constructor nested in another element's landing is a behaviour change.)
- When a fix makes the death notice do the work of an update the home drops, check the local death path: at the home the life is recorded synchronously, so the repair belongs only in reclaimRemote.
- CkLocRec fields are not migrated (createLocal at the landing): check every new per-record flag against a death after a move.

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- When a fix adds one call at the single point every path passes through, re-ask any deferred simplification: the new call may already be the code the deletion needed, making it pure; check whether the deferral's stated cost still applies.
- For a per-holder flag, compare take sites with release sites per caller kind (git grep startInserting vs remoteDoneInserting: bound arrays release without taking; fixed-size ctor calls remoteDoneInserting).
- For a loop of release callbacks where one release can fire the next step, check what later callbacks in the loop do to holds the fire just took.
- Grep every public writer of a counted state: uncalled writers bypassing a count can be deleted outright.
- Read the commit messages first for the author's answer to the previous run's simplification.

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- When a per-key count moves into the record a completion already shares (destRef), check: set before the first issue (inline completion, parking hooks); after the last decrement only info is read; git grep <map> <base> shows no other readers; old record fields written but never read.
- To decide whether a boundary test row pins anything, work out what the base does at that row and what a width mutant of the new code does in a production build (CkAssert compiled out); a row that passes in both pins nothing.
- Before raising question (d) on zero-copy pup, read Q148 and Q233 in commperf/.claude/open-questions-history.md; cite the planned measurement and add the new defect count.
- For a completion that sends to a PE of its own process, compare the file's helper (enqueueNcpyMessage -> CmiPushPE) with CmiSyncSendAndFree (persistent-handle walk, CsdEnqueue self-send).

### 2026-12-26, charm#4698, independent first round by the recharm session (head 9d584324da)
- For a hold count, git grep who adds each receiver kind; a kind with a single user goes with that user (begin/end receivers with CkLocMgr).
- List the holds that outlast the one in question per balancer (the anonymous idx-0 hold); where a longer hold always covers it, the shorter one has no effect at its release either.
- For "release at deletion", compare a per-holder flag shared by several arrays with the per-array state that already exists (CkArray::isInserting).

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For a fix that adds NULL tests to loops over a table, list the table's writers (git grep "setObj("); making the id list follow both writers makes the state impossible and needs no test in any loop.
- git log -S"<null test text>" on each existing NULL test dates the bug class (one fix per new loop): evidence for acting at the producer.
- Before proposing "erase in the destructor", look for a loop that deletes while it iterates; git log -G"Name\(\);" finds when a function lost its last caller.
- An erase is safe only in a per-PE (Ckpv) table; a per-process (Cksv) table read unlocked by peer ranks keeps its NULL tests.
- CkIO destroys whole arrays internally (ckio.C:179, :281): rules out a rule against destroying arrays and shows real programs hit the case.
- For a debug iterator that numbers objects, check that skipping and removing give the same numbering.

### 2026-12-27, reconverse seed balancer, statuses on a timer (own change, for #185)
- When a rate limit is added, list each guard whose comment says "would cause each other" or "at every change" and recompute its bound under the limit.
- For a "did work" return value, check whether a state test at the caller implies the same decision.
- Compare experiment variants per benchmark, with ranges: "no difference" can hold for the long runs only.

### 2026-12-27, charm#4657, independent first round by the recharm session (head 392187cd49)
- For "only the users of X turn it on", grep the readers of the flag, not only its setters: MetaBalancer read communication counts that nothing turned on after the change. Prefer "the reader turns it on" over a manual rule that fails silently.
- For a "register in a shared library" special case, read charmc:1750 (no moduleinit added to a shared link); the target's own source can carry one generated from the link list.

### 2026-12-27, #4687 r7 (rule version, branch zc-pup-destroy at 3f96347ffe; own fix before its PR)
- When a fix adds a per-element flag "not pupped, so a migration while it is set aborts", look for a pupped flag already handed back on arrival (metaLBAheadStopped at the top of lbCheckWaitRelease). Pupping the new flag and handing it back there removes the abort, the extra walk and a manual narrowing; check every caller of the hand-back function against the window in which the flag can be set.
- When a "begun" set marks the stretch from a function's start to the erase of a key at its end, try moving the erase to the top (take the value out first), so membership means the window alone; compare with the sibling path that has no window (immigrateWithDevice's non-gets arrival) to list what the move changes. Verifier caveat: a test nested inside a gate on that membership is silently disabled by the move (V16), so propose it only together with the flag that travels.
- For an array-level check in CkArray::ckDestroy, check whether the per-element ckDestroy that its own loop calls already checks the same thing; isDestroying, set before the loop, lets the element check pick the array-level text.
- For a guard against a scheduler nested in a hook, check whether the base guards the same nesting on the sibling path (callMethodWhileHere reads `managers` after user code); if not, the guard is the only one of its kind.
- To find whether a resume can reach an element that did not join: CkSyncBarrier::resumeClients calls every client's callback, and addClient's epoch rule decides which arrivals hold the barrier.
- Read an abort's text against the walk order: an abort that named "migrate from ResumeFromSync" as the remedy fired on exactly that call for a bound record, because a later element's flag was still set.

### 2026-12-27, charm#4688, independent first round by the recharm session (head 36bdb7f1b8)
- Before refusing an arithmetic case (V < P), check whether a common launch reaches it (per-task binding gives V=1).
- When a refusal's abort message computes the correct value, propose using that value instead of refusing.
- For a fix that makes D>1 work, substitute D=1 into each new rule; if all reduce to the base code, one refusal deletes them all; then check whether the shape ever worked at base (D4). (Verifier caveat: check whether the same mechanism also serves a still-supported shape, e.g. block D>=2 without +gpushm keeps device_rep for peer access.)

### charm#4656 independent round 1 (2026-12-28)
- Before merging two per-mode counts, look for a reset of one of them on a path the other mode reaches (here takeAccess with epoch increments).
- For a report that "may arrive after the destroy", list who already stops waiting for that sender, and whether the receiver's epoch or PE check already drops it; the tests' own comments may say so.
- For a count kept apart "so that X stays exact", check whether adding the same amount to the other side of the comparison gives the same inequality and resets at the same time.
- For question (d) on an operation, grep the bindings (ckdyn_py.cpp, and Charm.jl's CkDyn wrappers such as CkDynGet / `get!`) and the application clones, and count the PR's own fixes in that path.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- When a reply field has a primary value with fallbacks keyed on a byte count, list the writers of each candidate field together with the flag that guards the reply (busy && !have_last). If one field is set at every site that sets the flag and cleared where the flag is cleared, the fallbacks go (here one line: `if (busy && !have_last && landed_seq > m->taken_seq) m->taken_seq = landed_seq;`). Then test the zero-byte case, where the byte count is 0 but the occupant exists.
- For a credit-reconciliation fix, trace every order of the reply, the DONE and the closing: DONE before the first reply, between it and the closing, and after the closing or the second reply. Here only the last order hangs.
- For (d) on a channel or region feature, read the matrix rows (doc/internals/feature-combinations.md:84-90): a blank cell in the migrateMe row next to a supported +LBAsync cell shows that a migrateMe-only rule removes nothing.
- Before raising (d), read the decisions it would reverse: commperf's .claude/open-questions-history.md (Q75, Q257) and its memory note on device channels.

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- Includes left behind by a deletion: `git log --oneline -S"#include <x.h>" -- <file>` and `-S"<helper>"`. If the include came in the same commit as the deleted code, list the names the header (and the headers only it brings in) declares and grep the file for each. Kept finding here: LBManager.C's ck.h include, added by #3426 for CkActiveLocRec alone (removed in the PR).
- For (d) on a removed capability, list the places that already provide it in specialized form (tcharm and AMPI call CkLocRec::stopTiming/startTiming directly).

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- When a reviewer proposes refusing X, grep the settled decisions first (SEQUENCE.md-style records); on 12-28 Q236 item 2 reversed Kale's R28a because the brief did not cite it.

## 2026-12-29 reconverse#443
- When a fix strips options from the caller's argv with a new parser, look for the one irregular line that made the leak (reconverse copied argv for rank 0, classic did not); a write-back at that line covered every option.
- Grep CmiArgInit before accepting "+help listing" as a reason for a second parse: it has no caller.

### 2026-12-29, rescale in GPU builds

- When a test needs an elaborate setup, split the claim into links and see which link already has a test. Here hapitest covers GPU callback to quiescence count, so a host `QdCreate`/`QdProcess` pair covers count to vote, and the test runs in CI.
- When a block is added to a Makefile, read the comment line directly above it: the block can separate a comment from its target.

## 2026-12-29, charm#4726 round 3 (CkChannel attach() hold)
- For a hold added at one caller of a request function, list every caller; for each, find the hold already covering its request and where that hold ends, and compare that with when the answer arrives. Code that already handles the other order (here `dones_seen`) shows where a covering hold ends first. Here this turned an attach-only hold into one take in the request function, with fewer lines.
- When a commit removes the only producer of a state, grep the consumers of the combined condition and prove the invariant from each field's writers; three tests for a put queued behind staged ones were left dead this way.

### 2026-12-30, charm#4745
- For a check at a join, list the paths that build each object (staying PEs: reset hook; joiner: migration constructor and pup) and which hook each calls; test each remedy in an abort text against every cause that makes the check fire, using in-tree classes.

## 2026-12-30: a lifecycle hook that empties a runtime pool (msg-rescale-donepool)
- Before accepting a hook that empties a pool at a protocol point, ask whether the pooled object can live for one use only. For Converse counters: the destroy contract allows a destroy inside the counter's own action (conv-region.h "after the action of the last round has started"), and for an N=1 non-AUTO_REARM counter it completes inline (roundsStarted == roundsArmed, landedOf >= expected, no balance) and returns the index. Then the pool and the hook go together. Look for the pool's measured rationale first (plan docs, the PR that added it); here none was measured.

## 2026-12-31: charm#4674 round 3
- For a function that computes a property from an id, list its calls and ask whether the message, the handle or the table entry at each already holds the property. Here all seven did, and a list saved in checkpoints went with the function.
- In a staged design, compare interim state with the design of the next stage: state that the next stage computes differently is not preparation for it.
- For a tombstone that exists for one message order, check whether the late message can take "no entry" as its answer.

## 2026-12-31 (charm#4674 post-merge; R53)
- For "could this stage skip the home protocol", find who picks the chare's PE after the handle is returned (the seed balancer default fixed the minimum protocol).
- For a wait added to both the checkpoint and the rescale point, check whether the rescale's quiescence entry already covers it.
- Before reopening a mechanism, grep the owner's design note for "added after Kale's question" and cite it.

## 2026-12-31, charm#4726 round 4 (CkChannel)
- For an "idle" rule enforced by an abort, check each term against a signal the program can see; compare when the user-visible completion fires with when the hidden state ends.
- For a count of outstanding requests, list the guard every caller tests and every writer that clears the guard without an answer; with exactly one such writer the count can become a flag.
- Before proposing to reverse a decided rule, read its decision brief, and grep real programs (here origin/rate-aware-gpu-lb) for the pattern the rule forbids.
- 2027-01-01 (reconverse#454): for a fix registered inside one callee, ask whether the caller's first step is the single place that covers every path (here CmiAbort before its hook). Before accepting an argv scan for a runtime flag, look for the runtime's query (CmiIpcEnabled). For a new CMake skip rule, grep .github/workflows for an existing filter with the same purpose.

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- For a per-PE "in a step of kind X" flag, list its writers together with the writers of the existing in-step state (`startedAtSync`). If the new flag is set with it and cleared after it, any `A || flag` test is dead and the flag belongs in the class that owns A. After a later fix pups the flag to a joined PE, check again: the tests became live.
- Before proposing one check inside a shared function in place of checks at the call sites, list every caller, message handlers included. X-F2 (an all-builds check inside `regionStartDestroy`/`counterStartDestroy` in place of a resume hook) was rejected: the `OpDestroy` handler calls them for a destroy forwarded across ranks, so the check would fire for a destroy the program issued before the step.
- For per-step state, the rescale joiner's state message (`RescaleStateMsg`, `_ckRescaleStateHandler`) carries each field explicitly; state missing from it breaks a rescale that adds PEs at that step. lbrescale rows are no-op rescales and never show it.
- For question (d) on a feature built for one application, grep that application's clone for the API the feature would enable (`grep -rn -E "CkRegion|CkCounter|CkTarget|CkPut\b" src` in the SpECTRE clone) and read its own comment on why it avoids the existing path.

## 2027-01-01, charm#4783 (MPI interop numbering check)
- For a check written twice for two modes (CharmLibInit's numbering check and CharmMpiMain's twin), look for a runtime function both modes already pass through: `_interopCheckStart` runs on rank 0 of every process in library mode too (it returned early there). One check there also fires before user code runs. Applied at e7f2faf8b4.

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- For an exception keyed on where a deferred departure starts (departsAtSafePoint, set only when the order was parked while the window was closed), ask whether a program that keeps the rule can meet the order with its window open. A test that replaces a runtime handler to stay out of that interval (region_safepoint -posted replaces _lbDeferredMoveHandler) marks a timing dependence.
- A branch behind an earlier abort on the same condition (runCopy's gone-origin branch for a get, behind M123's abort before msgGets.clear) is unreachable: propose a CkAssert and fix the design text that describes it.

## 2027-01-02, charm#4784 round 3 (quiet steps)
- When a delivery check classifies a runtime entry's messages by content, compare it with the entry's own handler: a duplicate decode, or a branch commented "the handler aborts on it", marks the handler as the place where the kind is known. Put the misuse abort there and exempt the entry by index, after listing the handler's callers (`git grep`) to show it sees the same deliveries.
- For a misuse check that exists in one mode only, grep the PR's own tests for a mode branch added to keep a passing row running (`callsAfterLanding`), and diff the row at the previous round: a row that changed from pass to abort shows the runtime already handled the case.
- For a check that depends on the transport (an announce between hosts or for a staged put, a direct copy on one host), ask whether the same program passes on one node and aborts on two.
- `rescalePe()` returns -1 both for callbacks with no PE field (array element, broadcasts) and for `invalid`: `!= 0` refuses all of them, while `> 0` plus an invalid test refuses only those that name another PE.
- When `expect_abort` gains a first branch for "skipped", grep the programs' skip messages for copies of the expected text and for tables kept only to build them (`refuseCalls`).
