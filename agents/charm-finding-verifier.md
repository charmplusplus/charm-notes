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

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- No items rejected: 19 report items merged into 14 findings (13 CONFIRMED, 1 PLAUSIBLE); four details corrected or narrowed.
- When a report says a change "turns hang X into wrong state Y", check whether Y already held on base. Base held the bound array's creation message forever, so its branch was missing on base too; the PR removed the quiescence hang that exposed it.
- When a change adds a quiescence count to a buffered path, look for a message that now stays buffered counted where base left it uncounted: that is a new hang where base completed (an insert into the partly created bound array, `ckarray.C` `QdCreate` in `ckInsertIdx`).
- For a zero-copy "not freed" claim, read where the type field is rewritten before the second enqueue (ckrdma.C:489-490 retypes it to `CMK_REG_NO_ZC_MSG`) to bound which delivery leaks.
- For a proposed test with a wall-clock spin, check whether its assertion fails when the spin is too short on a loaded runner.
- Find quoted wording before attributing it: the inaccurate "if sections were used" was in the PR body, not in the code comment the report named.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- When two reports disagree on "ran inline" against "ran from the scheduler", write out the handler chain on base: an `[inline]` call made inside a handler that the scheduler dispatched is both. What matters is which handler encloses it and whether that handler can run at startup.
- For a hazard an angle calls "new at startup", list what already runs user constructors inside `_processBufferedBocInits` (group constructors; `ckNew(n)` elements through `populateInitial`, ckarray.C:946). That separates "new in kind" from "one more case of an existing limit" and sets the severity.
- For a claim that a doc chapter "now documents X", run `git show <base>:<doc> | grep` for the sentence before crediting the PR (#4399: the sentence was base text in a paragraph the PR rewrote).
- For "set the handler once before the broadcast", three checks settle it: the broadcast restores `handlerId` (collectives.cpp); `CkAllocBuffer` copies `sizeof(envelope)` and the envelope begins with the Converse header (envelope.h:191); and code after the round trip already reads other envelope fields set before it, so the reliance is not new.
- For a proposed test that measures memory, read the reporter (reconverse memory_usage.cpp) for what it counts on each platform, check that blocks above the mmap threshold are included, and check what else in the process can allocate during the measurement.
- A dependency id carries no group/nodegroup kind; judge whether a read of the wrong table is reachable by which indices each table hands out early (system groups take the small group indices and are never destroyed).
- MISS (2026-12-06): on C2 of the #4167 trial the candidate had two outcomes (use after free on a migration arrival; final entry method delivered to a different element when `localElemVec[0]` changes). The verdict covered the first only, and one more case was written as "Related, not verified further" (an arrival earlier in the same transfer gets the stored message as RECV_MSG or RECV_DONE with `tagArray`/`numElems` sized for the old element count). Neither reached issue #4383; both were fixed three days later by #4402, whose tests b and c fail on base through the unverified case. Step: give a verdict for every outcome in a candidate, one line each; return any "related, not verified" case as its own PLAUSIBLE item with the lines read so far, so the orchestrator files or schedules it instead of losing it in prose.

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- When two angles report the same stall with different arithmetic, redo the allocator's steps block by block (arena doubling in `hapiDevPoolNewArenaLocked`): one blamed an over-stated need, but the take succeeds even at that need; the cause was the granule term.
- For a misuse finding, find the manual sentence that forbids the call and the one that recommends it; if both exist, the finding is the contradiction, not the crash (`hapiFreeAsync` vs `hapiFreeMigratable`).
- For a perf "skip when X" suggestion, list every way the skipped quantity is nonzero while X holds.
- For "state left behind", read the setter's first lines before trusting the reported precondition.
- 2026-12-06 #4402: grep the macro (`CMI_MSG_NOKEEP`) as well as the setter function; a function-only grep gave a false "never set". When reports disagree on base behaviour, read the base function's count argument. A fix that counts a behind element must be checked against the held-slot stop in `bringUpToDate`.
- 2026-12-06 (reconverse #360 r3): before trusting an angle's model script (Python sim of `getPUListForAutoAffinity`), compare it line by line with the C++ function (queue per depth, child pushed into the parent's depth queue, PU test before the push, the `nextChild` skip); then reuse it for your own runs.
- 2026-12-06 (reconverse #360 r3): for a "same result wherever the old property holds" simplification, run the old and new forms on random masks over several topologies (51,429 comparisons, 0 differences here), then look separately for corners where they differ (core-less PUs) and for branches that still depend on the old condition, so a comment is reworded rather than deleted.

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- No finding rejected whole: 28 report items merged into 17 (15 CONFIRMED, 2 PLAUSIBLE); three sub-claims corrected, for the reasons in the next three notes.
- Before accepting "the old formula never fails" from one worked example, vary the inputs the example fixed (pool free bytes, the arrival's size) on the OLD formula: a 4 MB arrival aborted on the old formula too, which turned "caused" into "widened".
- For a claimed test gap ("a lost move also passes"), split the mutant by what the other party was told: a lost move the balancer was not told of leaves the destination waiting and the watchdog aborts (the case the watchdog was added for); one it was told of is a drop, not a defect.
- For "the headers recommend X for buffers of kind Y", read whether the header sentence is about Y or about the general class: here it was about pool blocks in general, so the finding is a missing exception, smaller than a wrong recommendation.
- `git grep -n <flag> <sha> -- src` for a flag that gates a path (`_lb_psizer_on`): one definition and no assignment means the path is reachable only through the other operand (+MetaLB). This settled when the floor is nonzero. Grep macros that could set it too (the #4402 note above).
- For "caused by these commits?" on a local range on top of a PR, grep the function at the PR's merge-base with the target branch as well as at the range base: `resumeDeferredMigration`'s park branch was already on recharm (68053e0ca5), so two findings reported as left open by the fixes predate the PR.
- 2026-12-06 (reconverse #340): when several documents repeat one bound (header comment, PR body, a review comment, another angle), trace the allocate-or-reuse path once yourself; they can share one wrong source. Here "bounded by the largest backlog" was false for repeated bursts.
- 2026-12-06 (reconverse #340): for "X never waited" about a vendored queue, read its producer-registration path as well as the steady-state enqueue (moodycamel loops while another thread resizes the producer hash).
- 2026-12-06 (reconverse #340): for a "push then one poll" caller, check which queue the push lands in; node broadcasts go to the node queue, which may be outside the change.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- 26 report items merged into 17 claims: 10 CONFIRMED, 5 PLAUSIBLE or mixed, one rejected whole (P2) and one sub-claim rejected (B).
- When reports disagree on a consequence, split it by time, before and after the state change: a credit released after the close ack falls back to credit messages (slower, correct); one released between the second resolve's reply and the ack is lost (a stalled put).
- For reachability, write down the queue each message lands in (urgent; thread queue through `CmiPushPE`; `CsdSchedQueue`).
- A timer can be unnecessary in the configuration a test runs and insufficient in others; judge both.
- Check a put's first branch (`staged_outstanding`) before accepting "issues a direct put".
- Test a threshold simplification on each backend with a block just above half a unit.
- Device-memory test arithmetic must account for the source and destination sharing one pool on one device.
- Check each simplification against the defect list: M (the put-back waits for channel work) removes defect A.
- General rejection: "a correct runtime can fail the test" needs the configuration the test line actually runs in (the -chan line is one process on the default scheduler, where PE 1 -> PE 0 is FIFO and the reply is urgent).
- General rejection: "same result for every input" must be checked per backend.
- Rejected P2 (`g = Growth(size); return g > unit ? g : block;` in `hapiDevPoolReserveBytes`): under vmm a 200 MB departure, an arrival of 130 + 130 MB and 512 MB free is admitted, and the staging copy aborts.

## 2026-12-07, #4404 fix (local, base 6d11c5bae)
- General rejection: a timer cannot reorder one broadcast's delivery among the elements of one PE. `CkArray::recvBroadcast` delivers to every local element inline in one handler (ckarray.C:1795-1818; `broadcastViaScheduler` is false by default, ckarrayoptions.C:107), so a timer callback on that PE runs after all of them. Rejected similar F3's PE 1 scenario (async_arrival's 2 ms timer); the same scenario on a different PE (shapes 2) stayed PLAUSIBLE.
- A fix whose join rule reads host-PE state cannot distinguish two application timings that reach the same state but need different indices (an element created on an empty PE during iteration k is right at k-1 if its first AtSync is in k, at k if in k+1). Confirm such a finding by listing the timings per state, then check whether the proposed direction covers a creator that is not an array element on a PE without objects (Main inserting on PE 0, the committed test).
- Before taking "base is right in this order" as a comparison, check that base can serve as a control in the reproduction; state when the claim rests on a trace only.
- Check that a reproduction cell differs from its control in one action (who inserts and when; spin length 200 ms against 0 ms), and that the inferred first entry of a new element is right: `ckElementStamp` (ckarray.h:894) stamps it with the next broadcast epoch after the highest its PE has received.
- A simplification that removes a duplicate check can be correct and still not recommended: removing the caller's stale-index check in `sampleMetaLBLoad` drops the index-0 case and the element's name from the abort. While desynchronized-index defects are open, keep checks that turn them into named aborts.

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- Read the completion mechanism down to the query: which `recordEvent` form records the event, and where `hapiPollEvents` tests it. That separates local events (which order correctly) from IPC-opened ones.
- When a claim moves a flag store, grep every caller that reads the flag. That produced the added condition for V3: set `dst_flag` before calling `CkRdmaDeviceRecvHandler`, because a batch reclaim can run right after arrivals (CentralLB.C:1329,1381).
- Follow a stale count into the next three kinds of call that read it (a later Waitall, Waitany, a blocking receive).
- An unconditional `resume()` is a second claim: ask what else the thread may be blocked on (V2, a blocking MPI_Recv).
- On a rebased branch, answer "fixed at head?" with `git log -3 <first-commit> -- <file>`, since earlier findings can be fixed by the rebase rather than by the PR (S3/T3 here).
- Narrowing reasons: (1) "any X fails" needs a stated completion order (Waitany fails only when the GPU request is the one that wakes the rank); (2) a vendor-neutral simplification that changes another vendor's free timing is not correct "as stated"; (3) costs without runs stay PLAUSIBLE.
- A finding that depends on code an open PR deletes: grep the cited symbols at that PR's head before ranking. If they are gone and the branch will be rebased onto the merge, the finding needs no action on this branch; carry forward only its rule (C1b V9, 2026-12-07, against #4419).
- For a simplification argued by "every PE takes the same branch", list the writers of each input and where each PE reads it; a process-static value rewritten by a message during the step breaks agreement for one step (C1b V5/V8).
- For "no test fails when line X is removed" on a sort-then-reorder step, check the order the input already has and whether the sort key separates the two classes; equal keys plus PE-grouped input made the reorder a no-op in C1b's tests (#4422 round 2). A short Python model of the placement loop with randomised object order separates "passes by construction" from "passes for this input order"; compare it with the C++ line by line first.

- 2026-12-08 (M2a): rejected "epoch comparison unnecessary under a synchronized resume". Grep every writer of the versioned field in each holder: a holder never refreshed (a CkTarget copy in the element's members) and re-registered later (the origin's own pup at its next migration) needs the comparison without any message reordering. Also: for "A and B can swap", if both are sent from one handler, one process keeps them ordered (FIFO urgent queue); across processes reconverse keeps no per-pair order, so say "multi-process only".

- 2026-12-09 (readonly ZC): "can an LCI operation complete in the post call": check where comp_passed_to_network is set (direction IN always true), the exit_handler assert tying done to it being false, and each backend's post_*_impl return codes. "Runs on different PEs" is not "runs concurrently": RMA completions go to the device of the remote owner's RMR, so operations sourced from one PE share one progress lock.

- 2026-12-10 (#4448 r3) Rejected "skip origins in the owner's process" (perf): a count that travels with the object (pupped `issued`) means a now-local origin can still have a transfer in flight from the process it left. Before accepting "skip local X", check whether X's in-flight state is tied to where X is now or where it was when it issued.

- 2026-12-11 (C2a-1): when a proposed simplification removes a defect's mechanism, say whether it removes the defect or only changes its form, and whether a later stacked PR brings it back (here dropping the hold removes the before-`_initDone` defect, which returns with the hold in C2b unless the hold tests `_initdone`). Keep a refusal for the misuse the defect needed, since it stays silent otherwise.
- 2026-12-11 (C2a-1) Rejected R1 "a rescale point is handled inside `CkLocalNodeBranch`'s `CsdScheduler(0)` loop during `_processBufferedBocInits`": `_initDone` creates every epoch-0 nodegroup before any group constructor, so the loop is never entered there. Before accepting "X runs inside a wait loop during startup", check the creation order that would make the loop wait.
- 2026-12-11 (C2a-1) Rejected R2 "an early message meets a PE still polling in the topology gather": the gather ends with `CmiBarrier` and nothing later in `_initCharm` polls the scheduler, so no handler runs inside the gather. To decide whether a handler can run inside a startup step, find the last cross-process barrier of that step and look for any poll after it.

- 2026-12-11 (PR B v2): rejected "one aborting ~Chare hook replaces the ckDestroy hooks" because direct deletes (CkDeleteChares, flushLocalRecs in in-memory rollback) reach ~Chare too; grep every direct `delete` of chares/elements, not only ckDestroy callers. For "reads freed object in loop", read the condition's short-circuit order and how a key enters both tables.

- 2026-12-11 (PR B r3): a flag guarding a use-after-free must be checked for "can it ever be true": ckGetChareType() is overridden only by Chare, IrrGroup (per-PE group table) and CkMigratable, so it never reports TypeNodeGroup for a nodegroup branch (ckdyn.C:1175).

- 2026-12-11 (postfix): when two angles disagree on "re-enqueues the same message", read the assignment of the enqueued field (rdma_info->msg = new_env, a CkCopyMsg copy), not the enqueue line.
- 2026-12-12 (#4465 O-F2 rejected): before accepting a claim about what a generated wrapper does at run time for a parameter combination, check the wrapper compiles: list the identifiers the genCall arm emits against the declarations beginUnmarshall emits for that combination. When two angles disagree on "rejected at the send", read which if/else-if arm the abort sits in and the condition of the arm before it.
- 2026-12-12 (misc-fixes): for "callers never carry message type X", run charmxi on a scratch .ci that puts the parameter kind on a constructor and grep the generated .def.h for the type assignment; it found that array insert tags the creation message P2P_RECV (nocopypost constructor parameters are accepted and broken). When an open PR and the branch under review rewrite the same generator lines, read where the open PR emits its new call relative to the reference-taking line; the order decides whether the other branch's release balances.
- 2026-12-13 (#4487 fix): a proposed abort that depends on the PR's own reorder (would fire on base) must go before the state write it guards (`managers[id] = mgr`); check every path that creates a registration entry, including the migrate-constructor + pup path.
- 2026-12-13 (#4489): for "can X still be queued when the free arrives", find the handler that sends X and the one that starts the chain ending in the free. If X is sent in the same or an earlier handler, compare the chain length against one dequeue. Then check FIFO separately: a reply to X can still lose to an already-queued free.
- 2026-12-13 (#4489): a "ready" flag can be false for a retired object (COOKIE_OLD is set before the build ends). Check what the existing state flag reads in the retired-while-building state before reusing it as a guard.
- 2026-12-13 (mcast-proxy-copy): for a "forward instead of abort" proposal on a chain of records, count incoming and outgoing links per record and name the single message that creates each link. Then ask where the forwarded message can end. Here it can end on the sender's own PE, which broke an "always another PE" assumption elsewhere.
- 2026-12-13 (mcast-proxy-copy): for "worked on base off the owner's PE", separate one process (shared address space, so a cross-PE pointer write lands) from several processes (wild write).
- 2026-12-13 (mcast-proxy-copy): for "fails on base only with MallocScribble", list which fields of the freed object the failing read uses and which bytes the allocator overwrites on free.
- 2026-12-14 (mcast-home-root): "Ordinary entry overtaken by an expedited chain on reconverse": three reads settle it — ck.C _sendMsgBranch, _skipCldHandler (ordinary arrivals moved to CsdSchedQueue), the scheduler_registered.cpp header (thread queue before the table).
- 2026-12-14 (mcast-home-root): Rejected SIMP-F3 (redNo == -1 replaces the tag words): CkGetSectionInfo rewrites pe/val/aid but keeps redNo, so an entry-valued cookie can carry -1.
- 2026-12-14 (C2, post-one-transfer-path): a finding labelled "now always aborts" for >=2 GiB posts was corrected: the limit predates the change, and only the 4 GiB+x case changed (silent short transfer became an abort). When an equality check replaces an inequality, compare the old and new behaviour across the whole range of the narrowed value before calling it a regression.
- 2026-12-14 (C2, post-one-transfer-path): S4(i), the node-level check-then-act hang, was already filed as #4414. Check open issues for the function names before treating a pre-existing defect as new.
- 2026-12-14 (#4502 misc2 round 1): For a quiescence-count claim on a broadcast path, write one line per function: counts create / counts process / counts nothing; find which caller of a shared helper counts (_sendMsgBranchWithinNode counts nothing; CkBroadcastWithinNode counts for it). Do CLD_BROADCAST and CLD_BROADCAST_ALL separately: _nodeBroadcastAndFree(false) excludes the whole sender process.
- 2026-12-14 (#4502 misc2 round 1): For "pointer may be reassigned by CkPackMessage/CkUnpackMessage", read the type's generated pack/unpack in xi-Message.C: varsize messages without conditional fields convert in place and return the same block (myMsg pointer finding REJECTED).
- 2026-12-14 (#4502 misc2 round 1): When a traced path calls CmiForwardMsgToPeers, check the nokeep bit and whether the message is packed: nokeep means one shared block, and a packed shared block is unpacked in place by every receiver (filed as charm#4503; the ordinary path never packs a shared nokeep block, cldb.none.cpp:51-56).
- 2026-12-14 (#4502 misc2 round 2): When a new abort replaces "anything negative", check each negative constant separately on base, for group and nodegroup: -1 on a nodegroup was a working any-node send through CldNodeEnqueue; -1 on a group failed in Converse.
- 2026-12-14 (#4499 C2 round 3): "X already aborts case Y" in charmxi: read which if/else-if arm holds the abort and the condition of the arm before it (the device/host mixing abort is in the non-P2P arm only).
- 2026-12-14 (#4502 misc2 round 1): COMMON.md said CI never runs 3 or more processes; tests whose Makefile sets RUN_PROCS = TESTRUN_PROCS=6 (immigrate_before_array, bcast_nonzero_root) run 6 processes in CI. COMMON.md corrected the same day.
- 2026-12-14 (#4506 round 1): For "does the changed branch run", write the envelope type at each hop (send typing, memcpy into copyenv, the type passed by each caller) and compare with the guard. A guard under #if CMK_NODE_QUEUE_AVAILABLE is always compiled on recharm (reconverse converse.h:330). Do this before reading findings that assume the branch runs; on #4506 it made four findings moot.
- 2026-12-14 (#4506 round 1): "Can a group message carry CK_MSG_IMMEDIATE": xi-Entry.C:61 ([immediate] nodegroup only), xi-Entry.C:943 (generated opts), ckcallback.C:245, ckdyn.C sendFlags plus zcRefuse.
- 2026-12-14 (#4506 round 1): Rejected-finding reason (general): a proposed detection assert must be checked against every producer of the asserted state on BOTH base and head; TS-F2 on #4506 fired on neither, so it did not distinguish them.
- 2026-12-14 (#4506 round 1): CkCopyMsg uses the message table's pack only; CkCopyPackedMsg and CkPackMessage also convert CkNcpyBuffer pointers of a send-done message.
- 2026-12-14 (reconverse G2 round 1): A cluster pass on two devices cannot clear a case in which the opener's device, the user's device and the owner's device are all different (a mapping opened on device A, used by a PE whose current device is B, for memory owned on device C). That needs three devices; leave the case PLAUSIBLE with the missing shape named, not REJECTED.
- 2026-12-14 (post-docs-hints round 1): Before judging the consequence of a call, check the signature of the function the finding names: an angle wrote that CkPostBuffer takes a registration mode; the modes are the regMode/deregMode fields of CkNcpyBufferPost, set by the post entry method (ckrdma.h:512-526).
- 2026-12-14 (post-docs-hints round 1): A regression test for a crash caused by reading an unwritten field (NOREG leaves layerInfo unwritten; the destination is a stack local in postTransferOp) passes or crashes depending on stack contents, so a pass on base proves nothing. Ask for a check that does not depend on the crash, such as an end-of-run registration count equal to 0 in each process.
- 2026-12-14 (miss, charm #4503 and PR #4506): a static review, this verifier and a stress-run agent all accepted that a zero-copy group broadcast's message is typed ForBocMsg. It is BocBcastMsg (_sendMsgBranch, ck.C ~2189-2193), and forwardMessageToPeerNodes forwards only ForBocMsg (CMK_NODE_QUEUE_AVAILABLE is 1 on reconverse), so the branch the race was in never runs. #4503 was closed as not occurring; an independent review in the recharm session found it. Step that would have found it: for any "this path runs" claim, check each guard's condition against the type or value the caller actually passes (grep the callers' arguments); before confirming a race, confirm the code is reached (a CkAbort probe in the branch, one run). 1,200 clean stress runs are what unreachable code predicts.
- 2026-12-15 (#4508 independent review): for "tracked and never released", git grep every caller of the release function at head and at base; that settles the finding and "regression or pre-existing" in one command.
- 2026-12-15 (#4508 independent review): For a stale-key consequence, follow the next lookup to its end: the victim's CkRdmaPostDelivered consumes the stale entry, so the count heals at reuse and the lost hold is the cost; state both.
- 2026-12-15 (#4508 independent review): Rejected-finding reason (general): "A and B differ only in X" must be checked by grepping both constants in charm and the pinned reconverse, including `== UNREG` comparisons where the other mode silently falls on the other side (#4508 K4).
- 2026-12-15 (#4508 independent review): For "move the release to the common delivery function", check what the entry method can do to its object before the function returns (Chare::~Chare -> CkPostObjectGone aborts while started > 0); that decides before or after CkInvokeEP.

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-5) Rejected-finding reason (general): a test-ordering claim that cites `+randomized_msgq` does not apply to a feature that refuses that option at startup. A rescalable run (`+rescalable`) refuses `+randomized_msgq` (doc/internals/rescale.md, expected aborts), so VB2b and VB8b (ordering B1's second form, B4's last bullet) were rejected. Check the feature's startup refusals before accepting a reordering that only the randomized queue produces.
- (C2a-5) For "skip the stale message" proposals, list everything the non-skipped path does besides the main action (`CkPostMigrationResumed`, `lbCheckWaitRelease`) and ask who does it when no later message follows (VA5 rejected as stated).
- (C2a-5) For "line reached by no test", separate "not executed" from "executed, but no test fails without it" (VB7).
- (C2a-5) For a window opened by a balancer entry method, read the sync barrier's kick path: a PE with no AtSync client runs `ProcessAtSync` when any other PE's barrier fires (VB1).
- (#4512 round 2) For a change that adds a new way for a pending request to end (a stay ends one without `emigrate`), list what the old ending did on the way out: `emigrate` reports a replaced balancer move (cklocation.C ~5294), so a path that never reaches `emigrate` must report it itself (R2-1).
- (#4512 round 2) For a new branch beside an older sibling branch (stay beside park), compare them line by line; a guard present in one only (the hold check) is a candidate (R2-2).
- (#4512 round 2) For "does the test fail without X", delete the whole new branch in your head and follow the fall-through; here it reached the new early-return helper and ended in the same state, so the branch had no failing test (R2-3).
- (#4512 round 2) A table of the record's fields (`pendingMigrateTo`, `resumePosted`, `resumeTo`, `nextPe`, `lbOrderedTo`, holds, `readyMigrate`) with one row per event made the order enumeration quick; the invariant "`pendingMigrateTo != -1` implies holds > 0" removed several cases.
- (C2b-1) For "the count does not see X arriving later", read the vote's entries before accepting the window: an arrival still in flight at the vote is caught by entry 4 (`CkMigrationStarted`) or by reconverse's in-flight check, so the unseen window ends at the rescale point's handler (V6 narrowed).
- (C2b-1) For "a mutant at one of two read sites passes", check what the test asserts about the PEs the mutant changes (the census asserted only the total and the dropped PE) instead of recomputing the mutant's placement (V7).
- (C2b-1) For "state X is empty whenever flag Y is 0", list every assignment to the struct and check that each move is followed, in the same function, by an assignment of a default-constructed value (V18).

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r2) For "the method runs on another PE's branch", trace four things: where the pointer is stored (raw member), which copies keep it (copy constructor, assignment), which re-resolve it (pup only), and where the holder is unpacked (readonlies on rank 0 only). A sibling module that does it right (CkDyn) supports the fix.
- (home-root r2) Rejected-finding reason: an abort proposed for a misuse that is base behaviour, documented, and relied on by an in-tree test.
- (home-root r3) Rejected-as-new reason: before crediting a hazard to the delta, check whether the same loop is reachable on base by another route (the nodegroup scheduler loop was already reachable at unpack).
- (home-root r3) For a restart guard, separate disk restart (`_inrestart`) from in-memory checkpoint (`IS_CHECKPOINT`); a guard keyed to the wrong one breaks the other.
- (lazydel) Read base member-initializer lists, not only constructor bodies (similar-sites F2 rejected: base already delegated element proxies there).
- (lazydel) When a cached pointer becomes a lookup, list every base site that refreshed the cache (pup pack and sizing, CK_DELCTOR_CALL); "base delivered" held only until the next pup.
- (lazydel) Split "branch not created yet" by who creates the manager: the array's own multicast manager is a group dependency created first.
- (lazydel) Split readonly regressions by 1 process x several PEs vs several processes.
- (lazydel) When a sibling branch closes a finding, grep the sibling for the guard this branch adds.
- (4517) When a design moves who assigns an id from the creator to the restorer, recompute the capacity limit per restorer (2^16 elements per PE here). An abort at the new limit can refuse runs that worked before: compare with the base before choosing it.
- (4531) Rejected for general reasons: a race behind a gating flag that is never set (grep every assignment of the flag and what precedes it); a buffer overrun that needs a shape the runtime cannot represent (unequal PEs per process on reconverse: one `Cmi_mynodesize` for all).
- (4530) For "a message is sent here only when X", list the states in which a sender knows the id but not the location; in classic `CkLocMgr` only `cache->erase` produces one, so every exception involves a destroyed element. Then ask whether the index can get a second id: `getNewObjectID` makes one on any PE whose `idx2id` lacks the index, and `informHome` overwrites the home's entry (N1).
- (4530) When a fix removes a "just in case" request, redo each exception with the request present: here it was either dropped or caused an endless forward, so removing it lost nothing.
- (4530) For a hold keyed on "cache says here, no record", list the local writers of the cache entry and of the record separately; if every local writer changes both in one handler, the state can only come from a received update. A bound array's buffered messages are released by `sendBufferedMsgs(id, CkMyPe())` at the end of `CkArray::insertElement` (ckarray.C:1100), not by the cache listeners.
- (4528, own fix cc3d9854d) Run `git status --short` in a "read only" worktree before and during reading, and read the commit with `git show <sha>:<path>`; the author may edit mid-run and line numbers shift.
- (4528) For "can a per-PE counter be nonzero where no object ever lived": split increments into (a) methods of objects found in the PE's table and (b) handlers of messages addressed to a PE; for (b) grep every assignment of the destination field and check it is `CkMyPe()` where the table insert happens, and that the send has no forwarding.
- (4528) Two angles disagreed on "does X stay in the table" because each read one path (explicit destroy vs self-deleting heap copy); grep every erase and every caller of the function containing it, and check `delete this` paths separately.
- (4528) Rejected for a general reason: a simplification that folds a flag into an existing sentinel inherited and widened the defect of the code it replaced (I).

## 2026-12-17, reconverse #397
- A Charm++-side finding stated "on recharm today" was traced through a work branch that pinned a newer reconverse than recharm. Check `git ls-tree origin/recharm contrib/reconverse` and `git merge-base --is-ancestor <fix> <pin>` before accepting such a claim; here recharm's pin (5b01f5d) predated #393 and the path failed differently.

## 2026-12-17, charm #4530 round 2 (head 4994108bf, CkLocCache destroyedHere)
- (4530, miss) Round 1 cleared the `sendToPe` hold with "the state cache-says-here-without-a-record comes only from a received update that copies a `recordEmigration` to this PE, so the element is on its way" (the third 4530 bullet above). That list of writers left out a late answer about an element that had been here and was destroyed: destruction erases the entry AND its epoch, so the next update is accepted whatever its age. When clearing a hold with "X is on its way", also enumerate "X was here and is gone", and check what erasing an entry does to the version test that protects it. My own N2 had the same state through a rarer route (the id's home) and I rated it low; the common route was `[createhere]` + `ckDestroy` inside the entry method, found by a human reviewer who ran a 40-line program. A static "low, needs a destroyed element" should be tried in a run before it is ranked.
- For a "reject stale X by remembered version" fix, ask whether the version restarts when the key is reused. Here the epoch restarts at 0 with each creation while the id is reused, so "highest epoch seen here" is not monotonic across lives; that gave both the false rejection (A1) and the false acceptance (D2).
- For a rejection inside a lower layer, read what the caller does after the call regardless of the result (`CkLocMgr::updateLocation` still notifies index listeners), then follow each released message once round: it ends only if the answering PE's state changes between rounds (C2).
- A true "it is on you" has exactly two states behind it (here, or in transit with the arrival already sent); checking those two settles "can a needed update be lost" (A0).
- For a test of a late-answer race, check which PEs share a process on each Makefile line; a round trip inside one process can beat a self-queued message (F1: `recreate`'s smptest `+p4 ++ppn 2` put home and sender together).

## 2026-12-17, charm #4540
- "QD can be declared before X that a completion handler does after QdProcess": on reconverse there is no comm thread; the PE thread running the completion sends its next QD report only after the handler returns, so X is covered. Rejected ORD-F2 on this basis.
- "A 0-byte isomalloc context": only contexts with isMigratable are pupped, and isMigratable is set only with the stack allocation (threads.cpp CthAllocateStack), so a pupped context is never empty. Rejected SIM-P1.
- Measured rows in a site report (here ACK-UNKNOWN.md's "bounced" column) settle path-reach questions without a run.

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- For "allocation failure returns NULL to the caller", read the last lines of the allocating function: CommBackendLCI::malloc ends with CmiAbort. Rejected the ordering pointer on this basis.
- When two angles disagree on keep/drop, look for a third form that satisfies both and the cheapest measurement that decides.
- For "is the backend null in one process", read the end of comm_backend::init (constructed, then deleted when gNumNodes == 1).

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- Kept: A (pooled event abort, misleading text; pre-existing defect, symptom changed), C comment, D, E, F, G, H, I, J. Rejected B for CUDA: cudaEventQuery accepts an event of a non-current device (Programming Guide; hapiDevPoolReapLocked already relies on it); HIP unsettled.

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- Check whether a claimed "defect in this commit" cites lines that are in the diff (`git diff <base>..<head> -- <file>`); cited lines outside it make the defect pre-existing or adjacent.
- In zsh, `$H:s` inside a grep pattern is a history modifier (as `$SHA:path` in COMMON.md); write `${H}`.
- (difflb) For a port, grep the source branch for a workaround the port dropped (`CHARM_DIFFUSION_GROW_ANY` in lb-strategies) before calling a defect new or inherited.
- (difflb) Look for exact-zero cutoffs (a value below a threshold set to 0) before accepting "always runs to the round limit".

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- Run a CMake save/restore check under `cmake -P` with `cmake_minimum_required(VERSION <project minimum>)` as the first line; otherwise CMP0007 is OLD and list commands drop empty elements on their own. Try each platform's initial value (Platform/Windows.cmake, CYGWIN.cmake).
- For "hwloc call X does Y on platform Z", read both the dispatcher in hwloc/bind.c and the hook installation at the end of topology-<os>.c.
- For a "false abort" claim based on a mask the platform reports, ask whether the OS really confines the threads that way; on Windows 10 the one-group mask is the truth.
- Rejected-finding reason, general: an abort path is not a finding unless some concrete input makes the call fail (rejected here: a new get_affinity abort on Windows; the hwloc reader is always installed on Windows 7 and later).

- 2026-12-19 (#4568): check each proposed test against each proposed simplification (T1's -spin rows would abort under the GetTime simplification unless spin() reads BackgroundLoad). For 'row X does not fail without the fix', read the row's own options (-localfreq) before reusing another row's bound (rejected the 4level half of T4).

- 2026-12-19 (reconverse #408): for "can two messages from one PE to one PE cross", check the sender's retry queue, the receiver's completion path (handler inside or after the receive lock: LCI holds the device lock across handlers; LCW/MPI signals after the unlock, so a cross is constructible with 2+ PEs per process), and the destination queue (a hidden ThreadQueue entry hides everything behind it, so it cannot expose a later message first). For a simplification that moves a Csv write, list every read on other ranks between the same node barriers. Local LCI trees are at different commits; compare with RECONVERSE_AUTOFETCH_LCI2_TAG before citing lines.

- 2026-12-19 (#4574): partially rejected a 'base did X' claim about std::sort tie order: libstdc++ keeps input order only at n<=16 (insertion sort); above it base is arbitrary. For 'sort once before a helper that also sorts', confirm the helper's choices depend only on key values, including rate-aware instantiations.

## 2026-12-21, charm#4592 (+gputrace)
- Rejected clause: "a later CCS completion may take the unconsumed section creation" — the match loop skips creations before the completion's seen time. Read the consumer's matching loop before accepting "steals" claims.
- For a vendor flush flag, separate the code comment's wording from the vendor's documented condition (CUPTI plain flush keeps only buffers with an incomplete record).
- Before rating "consumer gains records", read the consumer's arithmetic: HAPI's normalization credits only overlap, so gap kernels had almost no effect.

- 2026-12-22 (reconverse#418): split "a registration keeps freed memory in use" by mechanism (DMA-BUF, peermem ibv_reg_mr, fi_mr_regattr) and read the fallback (LCI turns DMA-BUF off for the context after one failed export). For page-rounded registrations ask which bytes a transfer can address, not which the registration covers. Rejected a slot-count claim through a startup refusal elsewhere (VMM pool refuses >1 process): grep a feature's startup aborts before accepting a count. Check `git rev-parse HEAD` of each local _deps/lci-src before using it as the pin.

- 2026-12-22 (reconverse regcache follow-up): for "failure X is fatal", follow the flag's literal value at the call, the assert macro's implementation, then `git grep "catch *("` in the caller tree. For "lock L stalls progress" in LCI ofi, compare reconverse's lock-mode bits with the bit the guard tests. For "new risk: registers a large range", grep for existing callers that already do it (charm arenas, regions table) to find what is actually new and a principled cap.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- For a gathered bit, one `git grep -c -E` of all its identifiers both sizes the plumbing (simplify's claim) and lists the balancers that never mention it (HybridBaseLB showed 1 line, its `takeSyncResume`).
- For a "test has no handshake" finding, check whether another balancer's probe already showed the lag (VERIFY-charm.md had `lbstep min=3 max=4` for DiffusionLB on the base); it tells which row to add to make the weakness show.
- Extends the #4568 "each test against each simplification" note: check each simplification against each proposed fix too. Dropping `SetObjUsesAtSync`'s `bool` parameter conflicts with clearing the flag for bound records (3b).
- Struct size by hand needs the nested POD's padded size, not its last member's end: `LDObjData` is 36 bytes of members padded to 40, and its tail padding is not reused.
- Downgraded 3a (ordering F3a: an AtSync element inserted after the barrier fired and before the statistics is counted as running with `usesAtSync` set) to "not a finding against this PR". It needs an insertion between AtSync and ResumeFromSync, which the manual already forbids (rule M13 in `doc/internals/feature-combinations.md`: no insertion and no migrateMe between AtSync and ResumeFromSync; `doneInserting()` before AtSync), and the base behaves the same.
- Rule (general): before counting a finding against the PR, check the finding's program shape against the documented programmer rules (the M rules in `doc/internals/feature-combinations.md`, the manual). A shape that breaks one is at most a request for an assert or a doc sentence; then compare with the base, and if the base behaves the same, it is not introduced by the PR.

## 2026-12-23, charm#4435
- "Two declarations with different parameter types do not compile" is wrong in C++ when the definition is outside extern "C": it becomes a separate C++-linkage overload. The real effect is a link-time gap (the C symbol is never defined). Settle linkage claims with a 3-line compile.
- Check proposed test patches for macros that break compilation on their own (HAPI_DEBUG calls an undeclared cutGetTimerValue in gpumanager.h).

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
- Rejected (a): similar-sites F1/F4's "HybridBaseLB can be chosen in every program". `LBRegisterBalancer<HybridBaseLB>` (HybridBaseLB.C:12-15) is in an initnode of module HybridBaseLB, and nothing registers that module: no `_registerHybridBaseLB` call (init.C:1725-1743 registers TreeLB only), no `extern module HybridBaseLB` in any .ci, not listed in CommonLBs.ci or EveryLB.ci, no libmoduleHybridBaseLB. The class is compiled into the core library, but `+balancer HybridBaseLB` is an unknown name in every in-tree program. The 2026-12-22 #4609 run kept "HybridBaseLB selectable" on the same `LBRegisterBalancer<` grep; that part was wrong.
- Rejected (b): simplify's "every new ckpt_async row checkpoints before any step". `mystep` is pupped (LBManager.C:1209) and every restart in the author's runs printed "Load balancing step 1 starting", so step 0 ran before the checkpoint (iteration 4 calls `AtSyncStart()` and then contributes toward the checkpoint, whose write waits for the step).
- Rule (general): before accepting "balancer X is selectable", check that its module is registered (a `_register<Module>` call, an `extern module <Module>` in a linked .ci, or a listing in CommonLBs.ci or EveryLB.ci), not only that `LBRegisterBalancer<` is called.
- Rule (general): settle "did a step run before the checkpoint" from the restart's own debug output (`+LBDebug 1` step numbers, with `mystep` restored), not from the test's iteration schedule.
- For "this row can pass on base", work out what the unfixed object does with every unpupped member zero (DistributedLB: `kTargetRatio` 0 and `kMaxPhases` 0, so no underloaded PE, no move, PASS) and compare with the author's base-run counts (7 of 10 at +pe 2, 3 of 10 at +pe 4).
- For "a forced load must make the balancer move", check whether the strategy is randomized before confirming (DistributedLB seeds `rand` from the wall clock and picks two random gossip neighbours). Mark it PLAUSIBLE and ask for 30 or more runs per row.
- When a report gives a count from a grep, recount with a stated grep and give both numbers (class-name assignments in src/ck-ldb besides BaseLB.C:17: 21 in the report, 22 here, 19 in .C files and 3 in headers).

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- "A blocked PE holds up a broadcast" on classic SMP: check `CMK_OFFLOAD_BCAST_PROCESS` (0 by default: the comm thread forwards, so a blocked rank delays only its own copy).
- "A worker calls MPI in the timer" claims: look up `CMK_TIMER_USE_SPECIAL` per arch directory and in `conv-mach-smp.h`, which overrides `conv-mach.h`; only the Cray MPI archs compile that code in SMP.
- Loops made of MPI collectives: every loop condition must come from a value all ranks hold identically.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- "QD hangs on dropped messages": check where `create()` and `process()` stand relative to the buffering point (ck.C `VidBlock` paths: the counts balance, the messages are lost without notice).
- For "X equals Y in the layer below" read the Converse predicate itself (`stream != nullptr` in conv-region.cpp), not the Ck wrapper.

From message mode S1 (+region_messages, 2026-12-24), general rejection reasons:
- A scenario that breaks a documented rule (manual or Converse header: grep "either order", "shared counter") is not a defect of the change; one grep settles it. Conversely a documented "either order" makes a mode-only abort a real regression.
- "State X is not restored after migration": read the Move/CreateFrom pair for a flags word that travels (kStateInTarget) before accepting.
