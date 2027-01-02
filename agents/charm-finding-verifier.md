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

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn, later #4627; round 1 at 0fa22a56a, round 2 at 0133ea648, 2026-12-23/24):
- For a check built from round variables, write each term with its round index and list which handler last wrote it before the reader runs (`toSendLoad` is written by both the plan and the `PseudoLoad` handler). This confirmed the `recvLoad` defect, and the decision was to split the between-process check out of the PR.
- A 150-line Python model of the rounds, quota concentration and a selection without communication reproduced both hand-derived scenarios and ranked three formula variants on 4,000 random graphs in under a minute. Count "worse after N steps" as well as "worse at step 0": that separates a one-step loss from a stall (12/6/12 stayed at 1.2 for ever).
- For a tie claim, record in the model every decision where the two sides differ by less than 1e-9 and print the computed values (room 1.0000000000000018 against 1.0).
- A standard-library header can be timed against its base version with a 40-line driver (`git show <base>:<path>` into a scratch include directory).
- Rejected: similar-sites F4 ("inflow credited but refused upstream"). Before accepting a scenario "X sends one to Y", check that X has a positive quota at the default floor.
- Round 2: three versions of a header-only function fit in one driver: `#define diffusionWithinAllocate allocX`, include, then `#undef` the name and the include guard, with the standard headers included first. Running the test's own inputs through the base, round-1 and round-2 headers settles "fails on base, passes on head" with no charm build. 200,000 inputs with NaN, +inf, -inf and negative loads under AddressSanitizer and UBSan cleared the version-counter fix; 400,000 finite inputs showed placements identical to round 1.
- A model of an lbsweep row needs `initialPe`, `profileLoad` and the noise rule. The ramp row matched the author's run exactly; the noise rows matched only in pattern, so treat modelled noise counts as qualitative.

From charm#4609 round 2 (c5706be03) and round 3 (4deeedb1f), synchronized resume by default (2026-12-24):
- For "the default hangs shape X", read the join function before the scenario: a blocking `AtSync()` reopens the migration window (`cklocation.C:2439, 2488`), so the shape needs `ReadyMigrate(false)` after the call.
- For "no diagnostic", grep the generic hold warning as well as the feature's own stall scan; the device-channel put is a migration hold and gets the 5 s hold warning.
- For "still reachable under the new default", check whether CI at the head actually reached it. A printed fallback line ("the check did not run") compared between base and head logs settles it.
- For a library use of a hazardous shape (`TCharm::async_migrate`), check whether the release needs a resume or comes from a thread that keeps running.
- When two proposals each delete one of two mechanisms (the move ledger against arrival counts), state that they exclude each other.
- For a cost table in a PR body, check the protocol before the numbers: which class each row ran (legacy names are TreeLB PE_Root), the number of independent runs per cell (19 steps x 3 runs is a sample of 3), and whether the sign is possible at all (an added wait cannot make TreeLB 36.7% faster at 1 node).
- Round 3, for a new timer-gated diagnostic (the arrival stall line), one table settled it: it decides nothing (writes only its own flag); it is polled even when the feature it reports on is off; it is armed on every decision path (CentralLB `ProcessReceiveMigration`, `ProcessMigrationDecision` for peer decision, scatter and each batch, TreeLB level-0 `receiveDecision`); it is cleared on every resume path; batches re-arm it; chains advance the balancer index before the resume; its behaviour under the opt-out; its cost when not armed.

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2, later draft #4643; round 1 at 68109b28f, round 2 at c049eec17, 2026-12-24):
- Port the selection with a `mode` switch (head, no check, one-site mutant, proposed simplification). One random loop then answers the mutant table, the simplification's equivalence (40,000 inputs, same moves) and the change in the debug count.
- Rule (general): for a proposed row that must tell two binaries apart, perturb the model's inputs by 1e-6 relative. A row whose difference disappears sits on an exact tie; search the same sweep for one that survives. T1' sat on two exact ties and was replaced by 0.125/0.875/1.125.
- Rule (general): check each proposed test against each mutant separately. A symmetric row cannot see an index mix-up: T1' did not kill the arrival-order store (`nborFinalLoad[tempItr]` for `[pos]`).
- Round 2: for "is this grep stable", compute the gap at each comparison (room against object, remaining quota against object, level against the stop threshold) from the port, not only the run count. Row 21's object sizes follow from the load, the shed and the kept count.
- Tabulate the author's logs by binary and by the `Randomized message` banner before accepting a run count. The 30-of-30 claim held, but the same logs contradicted the PR table's later-step values, and the new valley row had only 4 runs on the unmutated head.
- Rule (general): a mutant that differs only when message arrival order differs cannot be caught deterministically. Look for a row whose debug output samples many root-steps with distinct values that are already fixed across runs: the six step-0 planned-load lines of row 21 took the arrival-order mutant from 3 of 10 runs to 10 of 10.
- (message mode round 2) For "is this hang new in the delta", find the state the hold tests and ask what kept that state at the base. For "does simplification S remove defect D", name the variable D's condition reads and check whether S changes when it changes.
- (message mode round 3) For "the lower-layer object is Destroying at a later call", check whether the lower layer's destroy can complete inline (no pair, no balance); if so the pointer is freed and a guard on lower-layer state is itself a freed read: guard on the upper layer. For "is the program legal", compare the rule sentence, the key word's definition in the mode's own section, and the code comment on the branch that handles the breach.
- (region-repair, 2026-12-24) Before accepting "a legitimate operation would be refused" from an earlier verification, trace how the operation's input can be in that state: here the handle is null at an arriving element's unpack (the release returns at its first line), and a migration constructor cannot make objects (ckInitialized false), so the warning did not hold.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, slots claimed on demand, dump format 5; round 1 at bb963b6c4 with five angles, round 2 at 9ac731811 with ordering and test-shapes, 2026-12-24):
- Rule (general): when angles disagree on "copied at send", write the storing handler and the packing handler side by side and list what runs between them. Rejected: test-shapes' clearance "records are copied when the message is sent, so no dangling pointer". CentralLB stores the record pointers at collection (`BuildStatsMsg`) and copies them in `SendStats` after the counts reduction; an `AtSync(0)` or non-AtSync element can be destroyed or migrate in that window (legal per `LBDatabase::Migrate`'s comment and rules M62/M87).
- Rule (general): for an invariant on a pointer member, grep every assignment into the container's vector across the directory (`objData *=`, `.insert`, `.push_back`, `.assign`), not only the filling function's callers. That found the `+LBPredictor` copies (`CentralPredictor.C:216, 272`) that outlive `statsData->clear()`.
- Rule (general): "not selectable in tree" (the 2026-12-23 rule) does not mean unused. HybridBaseLB's module is registered nowhere, but ChaNGa's `HierarchOrbLB` derives from it; grep the local ChaNGa clones for every base class a change touches. A test subclass declared after `extern module HybridBaseLB;` then ran it on recharm.
- Rule (general): a "claim once" guard must have the storage class of the state it guards (Ckpv, not a process static); the manual's `static int` guard let one PE per SMP process claim.
- Rule (general): a version gate shared by writer and reader passes any same-build round trip under an off-by-one mutant; only a file written by the base build shows that old formats are still read.
- Rule (general): "no cost when unused" can be settled without a timing run by disassembling the head object already in the worktree build (charm-perf.md, message mode S1 note); perf found the nothing-claimed costs (a redundant store loop, one PUP call per object) that way.
- For "would CI hit it", read the job's build line, plan.py `JOB_DIRS` and the Makefile guards: the syncft job runs lbsweep in 1 and 2 processes, and its MetisLB `+LBDump 1` and `+LBSim 1` rows are unguarded and take CentralLB's `USE_REDUCTION 0` path.
- For a regression on a build option, read the removed `#if` lines in the diff, the option's default per target in the CMakeLists diff, and the version global's default at both commits (the ChaNGa target had `CMK_LB_USER_DATA` 1; `_lb_version` 4 at base, 5 at head).
- For a claim an outside program makes, check how it claims (ChaNGa calls `init()` from both constructors) and whether a repeated claim is idempotent.
- Check each proposed simplification against each fix: one buffer-filling `GetObjData` removed the freed-record read; dropping the format 3/4 inline records removed the syncft false abort and the dropped setter writes; deleting the dump size-0 case conflicted with two of perf's options.
- When a format version is bumped, grep every outside reader's version gate: lbsim rejects format 5 (`lbsim_dump.C:50`), so the "simulator gets positions" purpose waits for an lbsim change.
- For "does the restart row fail without the claim", follow the unclaimed value to its first use (a null write at `hello.C:293`, not a named abort).
- A new accessor that reads a Cpv: check the off-thread strategy path. On reconverse a Cpv is a thread-local pointer (converse.h:136, 182), null on the strategy helper thread (`CentralLB.C:797-815`); a balancer with `strategyOffThreadOk` (MetisLB only) reading a slot in `strategyCompute` would dereference null.

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- Check each proposed simplification against each proposed test as a pair, with a mutant table. When a perturbation changes from alternating to a constant offset, check which reads are baselines: a baseline taken inside the perturbed window shifts with it and the comparison can never fire.
- A claim from memory about which OS clock a C++ library's steady_clock reads must be checked before it enters a commit message. Settled for Apple libc++: `lldb -b -o "disassemble -n std::__1::chrono::steady_clock::now" /Library/Developer/CommandLineTools/usr/bin/c++filt` shows `mov w0, #0x4` (CLOCK_MONOTONIC_RAW; 6 is MONOTONIC, 8 UPTIME_RAW). Two angles named different clocks with opposite sleep behaviour.
- "LB instrumentation is on by default": read both `_lb_args.statsOn()` (the option) and `LBDatabase::statsAreOn` (what ObjectStart/Stop test).
- A doc finding against the consuming repository: check the submodule pin; the sentence stays true until the pin moves, so the fix belongs to the pin-bump PR.
- Do not run `find /` on the Mac (ran past 180 s).

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
(The report had no technique-notes section; these come from its verdicts.)
- For "the old mode does only X" (the premise of a proposal to remove a feature), follow the single-caller chain to the event (`requestCounts` <- `CkPersistentBeforeMigrate` <- `CkLocMgr::emigrate` after its `toPe == CkMyPe()` return: migrating owners only). Then list where the old mode gives the property anyway, by construction: in one process a direct put has landed when CkPut returns; a balancer that ends at quiescence (DistributedLB) waits for every counted transfer; a migrating peer's own transfers hold its migration. Report those with the CONFIRMED verdict, since they are what the removal costs.
- The charm#4609 M-rules rule, applied first, settled a finding with one grep: similar-sites F6 (an origin calls `AtSyncStart(1)` then `migrateMe` with an unacknowledged report) breaks M13 ("no insertion and no migrateMe between AtSync and ResumeFromSync", rule-unchecked), so REJECTED as a defect. Its mechanics were right, and the document's stated reason ("it is stopped by its AtSync") is false for the split form. When the rule is unchecked, the outcome is a doc sentence citing the rule (optionally a one-line refusal), not nothing.
- For "an early return keeps the count out of Y for messages that D will drop", read D's call sites before accepting it: `dataLate` is called only for a missing or destroying region or counter, so for a live region a gone origin's messages are applied and the balance returns to 0. That corrected the last paragraph of test-shapes' item 4.

### 2026-12-25, reconverse#185 (neighborhood seed balancer, 8fc4941..8a48b6f)
- For "replay stalls", first check that the message type gets a nonzero event (`envelope::alloc` under `CMK_REPLAYSYSTEM`); messages with event 0 pass the replay watcher unordered.
- For "ran on base" in a node-first scheduler step, separate the Converse node queue from the node priority queue: the first starved the second on base too.
- When two angles disagree on a rate from a slot table, print the table as one letter per slot for base and head: the two that said 'unchanged' had counted only the progress slots (reconverse#433).
- A counter that indexes a table but also advances on iterations that do not use the table falls into step with periodic traffic: model periods 2, 3 and 4.
- For 'did workflow W run on this PR', compare the run's createdAt with `base_ref_changed` in the PR's timeline: a branch filter read from the present base can contradict a run made under the earlier one (charm#4657).
- For 'move a flag set from an initnode function to a constructor', check what prints or reads the flag in between, and the migration constructors, since a restart restores mainchares by pup.

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- For "the trees are identical at the CI shapes", read `withinPhyNodeTree` first: the one-process case ignores the factor.
- For "sets a flag on the obsolete entry", check the guard's value on that entry after the inline call; that corrected O-F2's mechanism.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- Rejected SS-2 (similar-sites: in-memory recovery reuses singleton serials through the non-disk unpack branch of `CkPupChareData`). General reason: the only unpacking caller on that path, `recoverProcDataHandler` in ckmemcheckpoint.C, is inside `#if __FAULT__`, which no build defines. The disk restart, the other unpacking caller, always has `_inrestart` set. For a claim about a pup branch, list the callers by size, pack or unpack, check the `#if` around each unpacking one, then check the lines that set and clear the flag against the barriers.
- For a range or "first constructor takes it" fix, write the constructor order of a two-parent class. Parent1's body runs before Parent2's base constructor, so the state must outlive the first take, and the destructor hook then runs twice.
- For a "test `obj == nullptr` instead" fix, check whether the class is copyable: a by-value copy's destructor reaches the same hook.
- For a simplification's "runs only when X", check whether X is the common remote-send case. The table miss in `CkSingletonDest` is every send to another PE.
- When an in-flight-message finding depends on a "synchronization point" rule, look for an in-tree test with the shape (send, then delete, then the receiver checkpoints), and count the hops the notice must lose to.
- Check the proposals against each other as well as against the code: here the address-range fix excluded one proposed assert, and the "sender asked" bit excluded deleting the envelope flag.

- 2026-12-25, charm#4666 (miss): I called the proposed `-rebuild -bf 1` test "looks right" without checking its observable. `CkGetSrcPe(msg)` in an array-section member gives the member's own PE (local delivery re-sends), so the test passed with and without the fix (rescale ran it). When a proposed test rests on an observable, trace that the observable reaches the entry method unchanged before endorsing it.

- 2026-12-25, charm#4656 round 5:
  - `git grep -E` on macOS does not support `\b`, so an id search returned nothing without any error. Use `M12[01]([^0-9]|$)`, and test the pattern on a commit known to contain the id first.
  - For "a destroy that reached X waited for Y", read the wait predicate's early returns. `stagedDone` returns true once the owner's record is gone, so a destroy started by a deletion does not wait. The claim holds only for a destroy the program started and waited for.
  - For "the hook cannot fire after the signal", trace the hook's only sender back to its event (`requestCounts` from `CkPersistentBeforeMigrate` at a step). Then check that a step without a synchronized resume is stopped by the P4 check rather than passing (the balancer's gather of the sync bit).
  - A counter that a test only prints (`putsCrossed`) gives coverage only when the event happens to occur. Compare it with the author's mutant table to see which configurations never trigger it.

- 2026-12-25, reconverse efa-put-delivery:
  - **"Can this abort ever fire" in LCI.** Read three places at the pin: `set_internal_ctx`, where the completion is handed to the network; the `exit_handler` assert that ties "done" to it; and whether `LCT_Assert` is compiled into release builds (it has no NDEBUG guard).
  - **One proposal removes a diagnostic, another adds tests built on it.** Run each wrong-fix variant against the existing tests with the proposed abort. Here, existing small-message tests (persistent's 48 B, put_signal-2proc's 64 B raw put) already killed both narrower-fix variants.
  - **"Scope X is now redundant".** List every caller of the function that opens the scope, and every provider path to a same-host target. efa hands local peers to shm, and shm completes gdrcopy writes at post.
  - **Rejected:** "delete the +ipc network-only scope". General reason: a scope that orders an ack behind a write is still needed while any caller of the shared handler, or any provider branch, completes before delivery.

### 2026-12-25, reconverse#185 later round (seed balancer)
- For "a streak bound now lets local work run", read every caller of the bounded function: pollProgress calls it right after the reset, so a stream from the network is not bounded.
- To get slot positions, model add_list_of_handlers in Python and print the table.

### 2026-12-26, charm#4674 round 2
- For "X is counted as started and finished", list every send site with its destination test and every receive site with its test, and check that both tests are the same function of the same inputs.
- For a "never returns the sentinel" claim, list every return expression with its range, then look for a self-loop: a destination of this PE where the receive path sends again.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- For "the held message is lost on the base too", follow the base's release paths for the held buffer: `CkLocMgr::updateLocation(idx, e)` ends with an unconditional `notifyListeners`, so a home releases what it holds even when the table write is rejected. A change from hold to forward loses that release.
- For "send it to the home" remedies, do three cases separately: the sender in another process; a non-home PE of the home's process (same table, so the home reads the same stale entry); the home itself (a self-send). Then ask which message clears the stale entry and whether it can already have been handled.
- For a test that asserts a location invariant, work the balancer by hand as a table: index, home, each move, "reported?" from the changed condition, and the senders of the next step by process. It settled S1 in about ten lines.
- A Makefile guard (`ifeq ($(CMK_MEM_CHECKPOINT),1)` in `tests/charm++/Makefile`) can be the reason a test "only runs under a build option" when the test source has no `#if`. Check both before quoting the reason.
- For "the spins make the order certain", write each PE's queue after the spin ends and find the next message on the spinning PE; if it changes the state the other PE must read, the order is not fixed.
- When one angle clears "not reachable in the default build" and another reaches it, list every sender of the message type to every PE class (here by-index `updateLocation` to non-home PEs through `requestLocation(idx)`, `requestLocationAtHome` and `bufferedLocationRequests`).
- The ordering angle read the live worktree (`wt-procmoves`), not the frozen one. Its line numbers matched ff1740b53e, but check `git rev-parse HEAD` of whatever tree an angle cites.

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- When two angles disagree on "the flag stays set across the deferral", read the predicate's last conjunct (orderedMoveWaiting() ends with && !lbOrderedAsync, so the guard at cklocation.C:2581 protects blocking joins only); then ask which join kinds reach the check at all.
- For a refusal evaluated inside emigrate, list every re-entry (hold release, checkBufferedMigration, the +LBAsync post) and find a trigger that needs no timing: AtSync(0) with ReadyMigrate(false) reaches the bug with no copy in flight.
- For "data read after the origin is deleted", split deletion into single element (already aborts while targets are live) and whole array; grep the manual for the whole-array rule before calling it a defect.
- After settling a rule from one manual paragraph, read the neighbouring bullets of the same section for a sentence the change made false (Completions still promised a copy inside CkPut).
- For "no test fails without hold X", run the mutant by hand through stepHoldCause in order: another cause (Contributions via .local's localIssued) can hold the element, so the test fails only at a counter check and its comment's stated failure never occurs.
- For "the call returns < 0 and aborts", read the n = 0 branch of the native function (it reached currentDevice() with its own abort); check whether the direct path makes the same call, to separate new from inherited.
- For a perf claim on batching, read the lower layer's header for the same behaviour described for the older path; then the finding is "now also delays the message".
- For a mock-based read-after-free test, read the mock's free/alloc pair (mockFreeDevice keeps the last freed block, mockAllocDevice reuses it).
- A simplification that aborts earlier (in recvMigrate) can exclude a design option raised by another finding (the safe-point route): check each simplification against each open design question.
- Rejected 2026-12-26 (S1b C4): "a host source is read after the origin's deletion" is a breach of the manual's whole-array destroy rule (destroy only after .local/.done), not a defect in a legal program; kept as a hardening abort and a doc fix, because a neighbouring manual bullet still promised a copy inside CkPut.
- Rejected 2026-12-26 (S1b C5): "arrivals can defer a migration indefinitely" when the internals chapter already states it as a limit ("until they pause"). Check the chapter's Holds bullets before keeping such a finding.
- Settled 2026-12-26 (S1b C1): similar-sites cleared "AtSync(0) joins stay AtSyncStepInFlight across hold deferral"; wrong, because orderedMoveWaiting() excludes lbOrderedAsync. A clearance is a claim too: verify it when another angle reports the opposite.

### 2026-12-26, charm#4609 round 5
- When a fix corrects a statement at one site (S-F1: "+LBNoSyncResume gives per-PE resume" is false at a rescale step), grep for the same statement in other messages. The device-channel hold warning in cklocation.C printed the same remedy, and only the verifier found it (N1).
- For a test that checks state at quiescence, ask what the test's own driver does after a step completes. Under the opt-out flag, every element can resume, so Main may start step K+1, whose AtSync reopens the held windows and releases the moves before the check runs. That gives a spurious failure, not a false pass, and it is fixed by gating step K+1 on the check (N2).

### 2026-12-26, S1b round 2 (device regions under +region_messages; delta 9162d4bde..b9518096e)
- For a "record at the order, read at the departure" fix, ask what the record hangs on; if created lazily (first region/target/counter), build the case where it does not exist at the order; the fallback path is the old bug.
- To check "is a stale record ever read", list the guards of the one reader and every statement that clears the guard's fields; the record need not be reset if the guard is.
- For a test whose mutant must fail, read the lower layer's poll condition: reconverse polls the device table only while t_outstanding > 0, so a mock copy issued directly by the test never runs unless the code under test opens a batch; the mutant then fails by absence, not by order.
- For "test fails without the hold", walk stepHoldCause for the mutant and check stagedDone's short-circuits (po->rec == nullptr for a deleted owner).
- For a remedy text keyed on a flag computed elsewhere (absent from migratesAtSyncStep), read that function's early returns and what "absent" means there (includes AtSync(0) joiners; empty under +LBAsync).
- For a constant announced as the single switch of an open design question, list every site that turns a move into the kind the constant is about, not only the reader.
- The mock device defers every copy to the second poll after issue and keeps issue order per PE (mockPoll swaps due and issued).

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- Vendor documentation can be read without a job: `ssh anvil 'grep -n -A30 "brief Records an event" /apps/cuda/12.6/include/cuda_runtime_api.h'`. The driver header cuda.h states the error where the runtime header states only the requirement.
- "Is variable X set in shell Y" under Slurm: check which man page lists it under OUTPUT ENVIRONMENT VARIABLES, then `scontrol show config | grep -i LaunchParameters` for `use_interactive_step`.
- For "record fails across devices", look for a fallback that is right whether or not it fails, and check the other side's query against "never recorded" and "last record already complete".
- For a refusal on uneven hosts, find the exact condition that produces the out-of-range index (local rank >= ratio). It refuses only what already fails.
- In zsh, `git show $P:path` fails with "bad substitution"; write `"${P}:path"`.
- A proposed Makefile line kills a mutant only if the PE the test uses is the one the mutant moves. Work out the sender's rank and slot per line.

### 2026-12-26, charm#4656 round 6 (merge of next with #4648, and a72e7a1f1; head db934082e)
- For an abort text that offers remedies, sort the callers by the input that made the user reach it; a remedy can work for one group and end in a second abort for the other: report it as narrowed.
- Before accepting "the manual says only X", read the whole bullet at the head commit: the same delta may have added the qualifying sentence.
- For "state S is more common after PR N", find where S is first created and what PR N changed about it; if it existed before, the finding is pre-existing.
- When a finding cites a test's setup as its scenario, read the test's entry methods.
- For a fix on another branch that touches the same abort string, diff that branch against its merge-base for the string and list the copies on the branch under review: a merge that split one text into two leaves the second copy stale without a conflict marker.
- For a proposed mode added to a test with enum-range predicates, check where the new enumerator sits against every range and early return.
- A zero-copy pup window exists only for a migration from another process (pup_util.C:390): say "multi-process only".

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- When a simplification says a new test hook "copies" an existing one, compare which state each parks (before issue vs after landing), and list the follow-up tests that need the earlier state.
- For a "flag derived, not observed" claim, run the failure forward: a misleading message is not a false pass.
- For a proposed test mode, name what the mutant produces (abort, hang, silence); a mode that detects only by never starting its final QD wait needs a watchdog or an explicit abort.
- For "reentrancy frees the manager", count what else the trigger frees and check whether the runtime tolerates that (InvokeFrame::recDeleted).
- For "make direct routes see the element as not local", read every internal caller of the lookup: null in sendToPe's local branch means "bound sibling" and demand-creates.
- A sentence allowing an action "while X is in flight" needs "can the program tell X from the state before it?"; if not, the earlier state's behaviour belongs in the same paragraph.

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a fix "release at deletion, act at zero", write the count and the per-holder flag on one PE as a table, one row per event (create, doneInserting, fire, destroy, kick, resume).
- For "mutant passes", decide which PEs are inside a step when the test's destroy arrives (TreeLB resume is a reduction: every PE still in the step).
- For "fires inline in a destructor", read what the destructor already removed and what it frees after the call; look for an existing deferred form of the same check in the class.
- Check each proposed local fix against the storage of the state it releases (one boolean per manager shared by bound arrays).
- When one angle proposes a one-line re-check and another a removal, check whether the line is a subset of the removal; order the two PRs.
- For "no next step can start before X", ask whether the step starts at quiescence.
- zsh: write ${H} not $H:src/... inside git grep pipelines.

### 2026-12-26, fix for charm#4687, round 2 (held arrival report for zero-copy pup arrivals; direct-call aborts)
- For "the report is held, so no step orders it", list the arrival kinds for which the held report is a no-op (ignoreArrival: kind -1, no ledger entry) and ask whether the balancer still sees the object (RegisterObj in the record ctor).
- For a source-set flag that predicts a destination action, compare the two predicates term by term, then check the message has no custom pack and every re-send passes the same message.
- For a new abort at a function's entry, grep every caller chain; sort each caller as a message (waits), needing an earlier pass of the same check, or a runtime-ordered direct call (the finding).
- For an abort added to a virtual ckDestroy, also list bulk callers (flushLocalRecs, CkLocation::destroyAll, CkDyn) and what excludes each during the window.
- For a narrow counter type, work out the exact wrap value (256 wraps correctly, 257 fails): a test must use 257.
- For a new QD count a test relies on, name which test wait it protects; its mutant fails only by a race.
- A test that sets a wall-clock LB period is acceptable when the period only starts steps and the checked state is held by the code under test; confirm QD is reachable while the timer is armed.

### 2026-12-26, charm#4684, independent first round by the recharm session (held messages and insertions; head 9d5fc12c7c)
- A proposed reorder fix for "released in the wrong order at a landing" must also consider messages already queued behind the migrate message, not just the held ones: they run before a queued retry regardless. Prefer running the held work inside the landing, or making the retry tolerate the state it races with.
- A loop found "new with the PR" may predate it via another entry path (here: any message reaching t with >= 2 hops for an uncreated bound element). State both, so the fix covers the old path too.
- A simplification that removes a supported case (turns a working case into an abort) is a behaviour change, not "equivalent"; route it as a design question, and say the rule's checkability by users (under +LBAsync/migrateMe a program cannot know a sibling is in flight).

### 2026-12-26, charm#4684 round 2, independent later round by the recharm session (head 1a63d3917f)
- For a Makefile gate that depends on CI setting a variable to empty, check whether CI passes it as a make argument (overrides the Makefile) or in the environment (the Makefile overrides it).
- For "held until message X runs", list X's early returns that skip the release.
- For "nothing runs inside handler H" (a proposal to do queued work inline), list the user code H calls and its inline send routes; the claim may hold for queued delivery only.
- A proposed test-tier filter can silently remove a line from the PR tier (here filter 2 of TESTRUN_PROCS on a directory the PR tier runs only in 1p); check the tier before accepting a "runs twice" fix.

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- For a finding whose scenario has an insertion and an AtSync in the same window, read the manual's rule and M13 first; whether a rule-abiding program reaches it in causal order or only by an overtake sets the severity.
- For "this deletion is pure", compare the span of the deleted state with the span of the guard that makes it redundant, statement by statement at both ends; then list steps ending through the same resume but not started by the guarded path (CkStartLB, manual mode).
- For "a program that never calls X would now hang", check whether it already hangs when the object is created outside the special window.
- For restart/rollback/rescale effects, first find whether the path is compiled and whether objects are rebuilt at all.
- After a deletion that removes a test's premise, check whether the test still fails without the fix for its stated reason.
- git grep -n <name> -- . ':!<defining files>' settles "no callers" in one command.

### 2026-12-26, charm#4684 round 3, independent later round by the recharm session (head fe0402b681)
- When a finding was filed "only if X stays" and X is partly removed, re-verify it against what remains rather than marking it moot.
- A "predates the PR" verdict should say what the PR changes about it (here: same path at base, but the PR makes the timing certain for the held message).

### 2026-12-26, #4687 fix (zero-copy pup destroy waits), round 4
- When a fix moves a condition from "window not begun" to "id in the map", list which state can exist on a record while the id is in the map; a keep branch above the holds check settles the deferred-move route and the accounting without tracing the balancer.
- For "the kept thing is made at the tail", list what else can make it after the erase (a buffered message's entry return) and whether the test has such a message: none means the tail mutant hangs; one means it is hidden.
- A mutant "caught only by a watchdog" usually means a stalled step that sends no messages: extend an existing quiescence check in the same test to that mode, and the check becomes immediate.
- For a negative check ("abort if packed during X"), look for the matching positive check that the triggering event happened inside X; check the delivery default and the store guard.
- For a poll on a record flag, read where the flag is set and cleared and whether its action happens in the same call as the set.
- Extract the committed file to a scratch copy named for the round (git show sha:path > r4-file) and grep that, instead of a worktree checked out on a stacked branch.

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- For "is an old defect more reachable after the stacked fix", diff the two functions between the merge base and the head first; if neither changed, look at what changed about when their caller runs.
- When a fix holds a report until late in a function, check whether the report's consumer acts inline in that call while the table entry still exists (each balancer's Migrated -> ResumeClients goes through a message or a reduction).
- For a table of one pointer per id, the manual's Bound Arrays paragraph on usesAtSync settles whether several users per record are allowed; the main bound-array user (AMPI: only TCharm sets usesAtSync) explains why an old hang was never reported.
- For a "store a vector of elements" sketch, find from which statement a direct deletion or migration is allowed and which user hooks run after it; that fixes where the alive test must run, and shows whether an existing iterator (callMethod) does the job without stored pointers.
- For a boundary test row, try at least three mutants (narrow type, cap at max, count set late) on each row; a row no mutant separates from its neighbour is removable.
- For a proposed unparked test line, state separately what it detects against the base (deterministic) and against the ordering mutant (timing), and check whether its "gets happened" flag is measured or derived.
- zsh: sed -n "${L},$((L+25))p" fails if L holds two lines; take head -1 first.

### 2026-12-26, charm#4684 round 4, independent later round by the recharm session (head 5a5cbe1689)
- When a fix replaces a direct call with a queued self-message, re-check every finding the earlier rounds marked "base had this too": the delay can make a once-impossible order possible.

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For "count X where the object dies" fixes, list every caller of the counting function before choosing the site; reclaim has one caller (~CkMigratable), so a count at its top means every bound-element death, including AMPI MPI_Comm_free (ampi.C:10051). Check AMPI's use of bound arrays before widening any refusal in cklocation.C.
- For "erase from a table instead of testing for NULL", grep whether the loops cache the size and call user virtuals (ckJustMigrated, virtual_pup, destructors); a deletion inside the walk is the case to try.
- For an "unused variable left behind" pointer, read to the end of the function, then grep every macro call site's argument for the old names.
- For a "needs a migration constructor" claim, confirm in the .ci that the class lacks [migratable]; a destroyed group's table entry keeps its class index.
- git grep -n -E "_destroyingNodeGroup *= *true" returning nothing settles "no nodegroup is ever destroyed".
- Group ids: PE 0 uses _numGroups++, other PEs -((pe<<n)+_numGroups++) (ck.C:1087-1124); check restart and rescale for how each PE's counter is restored.

### 2026-12-26, #4687 round 5 and zc-pup-count round 2
- For a "flag plus walk" replacement of a pointer table, list every statement between the walk and the erase of the condition that sets the flag; if user code runs in the walk, ask whether it can set the flag on an element the walk already passed.
- For "no duplicate with the neighbouring walk", read which fields the parking path has already cleared (lbStepPending, metaLBAheadStopped via clearMetaLBData) and match them against each resume branch of the neighbour.
- For "not pupped, is it reset on arrival", check both constructors reach the common initializer, and whether the member and its users sit on the same side of the build guard.
- For a raw CmiAlloc block pushed with CmiPushPE, read which header fields the push reads at the reconverse pin (urgent, messageSize) and where CmiAlloc initializes them.
- For "the assert's argument must still run in production", check the side effect is in a declaration's initializer, not inside the assert macro.
- A test that asserts its own precondition at quiescence lets a static check confirm "reaches the case" without tracing the barrier.

- 2026-12-27, charm#4675 round 2: for "a message arrives before the count is set", check in order who sends first (the send loop), whether the receiver has a decision-received flag at that level, and what stops a second strategy run; the third tells which of two descriptions of one site is the harmful one (the "runs twice" wording was rejected: `awaitingLB` returns early; the "count completes early, later tokens stranded" wording was confirmed). To test an order-dependent case, look for an input symmetric under the uncontrolled order (lbsweep `-map process -profile uniform -nonmig 0 -blockweights 1.23/1.17/0.8/0.8 -scale 18` with 4 groups put the 0-move on PE 0's group in every arrival order; the run hung before the fix and passed after).

### 2026-12-27, #4687 r7 (rule version, branch zc-pup-destroy at 3f96347ffe; own fix before its PR)
- For an abort text that lists remedies, run each remedy through the abort's own predicate twice: one-element record, and bound record with every element in the flagged state. Four angles found V2 this way; it is the cheapest check on a new refusal.
- For a simplification that narrows the meaning of a map membership ("erase at the top"), list every test nested inside a gate on that membership: the gate going false silently disables the inner test (V16: the parked test inside `if (bufferedActiveRgetMsgs.count(id))`).
- For a proposed one-line extension of an existing abort, read the condition it is added to: `!homeApproved` excluded the demand-creation caller (`demandCreateElement` passes true), so the line covered one of the two routes (V6).
- When an angle reports "no inline route found" for a case the PR body lists as not covered, read the PR's own scenario first; the route was written there (V8).
- For a rule justified by "the only library that sends this data meets none of the refusals", also grep that library for direct calls into its own elements (`ckLocal()`) and for per-PE tables filled by the migration constructor; both are outside the refusals and outside the diff (V4, V5).
- A rule whose protection is the element's own parked resume does not cover elements with no resume (usesAtSync false); check the manual for whether steps migrate them (manual.rst:3762-3767).
- Rejected V18 (CMK_GPU: `callMethod` keeps `CkDeviceChargeScope(rec)` across a call that frees `rec`): the scope's destructor is `hapiFootprintEnd()` and does not read `rec` (cklocation.C:101-105), and the base has the same shape. General reason: for "a scope object outlives the record it was given", read the destructor before tracing callers; it settles the claim in one line.

- 2026-12-27 (charm#4710): an unqualified CkAbort inside a CkMigratable or ArrayElement member is the class's own, which formats into a 256-byte buffer; count the text. A test that greps only the cell id does not catch a cut-off remedy; grep the remedy too. The owner's scratch logs can settle printed text without a run.

### charm#4656 independent round 1 (2026-12-28)
- For "no application uses X" about a C++ call, also grep the language bindings for the CkDyn wrapper name (CkDynGet) and the binding's own verb (`get!`).
- For "field A duplicates field B", three greps settle it: every reader of each, the pup function for both, and where the object is allocated at unpack.
- For "a report is never needed", list every way the waiting side stops waiting for the sender, and check that each one sets the flag that turns a late message into a drop.
- For a claim about CI tiers, pair `gh run list --json event` with the workflow step's `if:` line.
- The Claude shell's grep rejects long alternations with bounded repeats ("exceeds complexity limits"); use /usr/bin/grep.
- Check two test findings against each other: asserting a printed counter (T7) would add the timing dependence another finding (T5) objects to.
- O1 (charm#4656): rejected as a defect because the scenario uses a target after its region is destroyed, which the manual forbids. For an ordering finding, check the scenario against the manual's rules first; a breach the runtime tolerates is a doc or abort question, not a defect.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- For a one-line replacement of a fallback, show it is never lower than the current form: grep every writer of the fields involved (`busy =`, `landed_seq =`, `taken_seq =`, `have_last =`), include the copy constructor, assignment and pup, and check that the two forms agree in every case the current code gets right.
- For a proposed assert, check that each write that makes the guard true also makes the asserted relation true at that moment, and that the writers of either side keep it (taken_seq changes only in event(), which sets have_last). Then look for a legitimate state that breaks it: ack while an event is held, ack during a read, destroy closing, copies, a second sender.
- For a test that ends at quiescence, list what QD counts on the path (control handlers via QdCreate/QdProcess, shm credits, hapiAddCallback copies, an open batch flushed on CcdSCHEDLOOP) and what it does not (a put waiting for a credit). An uncounted wait lets QD fire, so the test reports the hang instead of hanging.
- For expected failures on base and head, work out the failing step per layout: credits arrive through onCredit in one process and through pollShmCredit in two processes on one host, so the failing put differs.
- Before accepting a narrowing rule as the fix ("CkPut of zero bytes is refused"), check that every confirmed case is in the refused set: one confirmed hang (V2) had a non-zero put.
- Rejected (charm#4726): "chantest -a -d N with the receiver staying reaches the untaken-put case in plain order", for 2 PEs. The next put comes from sent(), which the old PE forwards to the new PE after the note, already queued there at the same priority, so the receiver takes the note first. Only an [expedited] message (the RESOLVE) or a receiver that keeps the note (an SDAG `when` on a later tag, as chantest -H does) overtakes it. General reason: for "reaches X in plain order", find the message that starts the next step and check whether it is queued behind the message it must overtake at the same priority.

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- For "this #include is dead" in static mode: compute the .C file's include closure with and without the header (basenames resolved over src/ plus reconverse include/ from the main clone), take the difference, and intersect its identifiers (comments and strings stripped, all #if ignored, so every build variant is covered at once) with the file's, minus identifiers found anywhere in the remaining closure. Check lost system headers against the libc/STL names the file uses separately, and show that each header included after the removed one compiles in another translation unit without it. Without reconverse headers, CmiLock/CmiUnlock show as false hits (tpm_standalone.h defines empty ones).

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- Check a finding's commit list with `git merge-base --is-ancestor <c> <head>`: six of nine cited commits were from another branch.
- For "remove feature Y" proposals, grep the base for Y: supersede was already merged.
- A count that hangs when too low and overwrites when too high: after a guard change, ask which miscounts the old path hid.

## 2026-12-28 charm#4717 round 3 and charm#4734 round 2
- "Flag cleared before the user callback": write which message clears it and which sends the callback; if both leave one handler toward different targets there is no causal order; then count scheduler iterations the reader needs and read the scheduler's node-queue rule to rate likelihood.
- A test meant to isolate a second check site: ask whether another PE's first-site read can still see the event; one abort text from two sites hides which fired.
- `git cat-file -t <pin>` over sibling worktrees finds a submodule commit the main clone lacks.
- Id-numbering "fails without the fix" claims: recompute the author's reported repeat counts from the old code per PE and per process; a match confirms both the test reading and the report.
- An abort in a base-class constructor covers only classes derived from it: list sibling bases (IrrGroup, CkReductionMgr, NodeGroup) before accepting "already aborts" (Group::Group vs CkArray::ckNew in the restore).
- A flag such as `_inrestart` is a window: quote where it is set and cleared and which restore steps lie inside.

## 2026-12-28 reconverse#185 round 3
- For a "layer above does not check X at the rescale point" claim, read the layer's whole pointCheck vote and map v[] through the kinds array (a PAIR takes two longs); the QD created/processed pair covered every pending CK_PE_ANY creation and removed the Charm++ half of the finding (the angle had cited finishOrder by line range).
- A merged view without touching a shared clone: `git clone --no-checkout <clone> m`, fetch the two refs, detach, merge.
- Default path of a binding: read the user-facing class's __new__/factory, not the first function that calls the runtime (charm4py Chare() is an array insert; an older seed path is still defined).
- Rate-limit claims for a diffusion balancer: check whether the recipient's recorded load after one export is still below the level; then the bound is batchMax x neighbors per check.

## 2026-12-29 reconverse#185 round 4
- For a "send the whole deficit" change in a diffusion balancer, count how many senders can see the same deficit in one check: a per-message cap may have been the only damping.
- A self-send lands in CsdSchedQueue and counts as load; a test handshake whose last message is a self-send leaves a load report behind it.

### 2026-12-29, rescale in GPU builds

- Before accepting a fix that reads a command-line option earlier than its owner, check whether the read removes it from argv (`CmiGetArg*` do).
- For a finding "data is dropped at a join", compare with the disk-checkpoint rule in the manual: a join restores with `IS_CHECKPOINT`, so the rule may cover it.
- For a proposed CI compile step, compare the test's link line with the build target of the job.

## 2026-12-29, charm#4726 round 3 (CkChannel attach() hold)
- For "the hold is taken when the element is the running object", check each hook the manual names as the place to make the call, and when the manual sentence was added (`git diff <base>..<head> -- doc/charm++/manual.rst`): the same delta added the hold and the sentence naming ckJustMigrated.
- For an invariant "A implies B == 0" behind a dead-code removal, besides listing the writers, try the boundary values of the guards that set the related field (a closing with epoch 0).
- Check findings against each other: one finding's scenario can be disabled at the head by another (attach in ckJustMigrated took no hold at all, so the never-answered case pinned nothing there until that is fixed).
- The worktree's `contrib/reconverse` may not hold the pinned commit; `git -C <main clone>/contrib/reconverse show "${PIN}:path"` reads it.

### 2026-12-30, charm#4745 and reconverse#185
- For a proposed rule on a virtual hook, grep the tests for overrides first (shrink.C LoadsMap starts a reduction in rescaleReset, so "sends no messages" was rejected).
- Read a finding's example class before crediting a proposed remedy (kNeighbor MyMap's member comes from a constructor argument).
- For "placed in a queue that keeps priorities", follow each destination to its receiving handler: CldHandler keeps the priority, CldNodeHandler drops it.
- Which clone holds a pin: `git -C <dir> cat-file -t <pin>` on contrib/reconverse and the sibling reconverse checkout.

### 2026-12-30, charm#4653 later round
- An "abort in checkOwner" claim: list every checkOwner call site and follow each caller path separately (CmiPut's local uses contributeLocal, unchecked; only CmiCounterContribute checks). That split the finding by mode and removed the 9.0 case.
- "Also on recharm" claims: grep the recharm file for the calling function, not for the data structure. Check a proposed fix against the same guard (CmiCounterDestroy also checks the owner).

### 2026-12-30, reconverse#446
- For "new relative to release X", read the tag's submodule pin (`git ls-tree v9.0.0-beta2 contrib/reconverse`) and grep that commit: the stale-argc hazard already existed at beta2 for ConverseInit's own options.
- For "merge two write-backs", list every way rank 0 leaves the function and every return of the wrapper (ConverseInitRescalable returns to main when the process left the job).

## 2026-12-30: correcting a +counter_table value (msg-rescale-donepool)
- A "+counter_table N" test proposal is right only if N counts every creator of Converse counters on the PE at the peak, including a region's own counter when it has an action and pooled or withheld indices. Recount before confirming the value; here the proposal's 2 would have aborted with the fix too (peak 3).

### 2026-12-30, R50 abort-all
- For "move the call later" proposals, list what the moved code's thread can touch in the new window (a reader thread against `delete gCommBackend`).
- Before proposing to restore a test kill, check which rows grep text that only the other side prints after the mechanism under test; a bounded wait then kill-and-fail keeps the test's proof.

## 2026-12-31 (charm#4674 post-merge; R53)
- Rejected, general reason: a "clamped on the first pass only" claim (R53 T2, +ringexit stride 0 after a shrink) was rejected because a survivor-pass clamp existed (ckrescale.C:414). Grep the variable across src at head and base before reading use sites.
- For "truncated on receive" claims about LCI, read the backend's completion-error path; an oversize arrival is an error completion, not a short delivery.

## 2026-12-31, charm#4726 round 4 (CkChannel)
- For a proposed loosening of a decided rule, list every way the discarded copy's channel can reach the same element again, including the sequential form (clear, then receive again).
- For an abort keyed on an id, check what else draws from the same counter and when (sender tokens are taken lazily; an unpack takes none, so the first construction after a restart repeats).

- 2027-01-01 (charm#4777): "nothing orders X before Y" in a test: read the test's SDAG loop. A `when` that waits for the peer's next message gives a send-order chain on one PE pair (multiHop's expedited repair is sent before the entry runs, ck.C:1334), which narrows the window even though delivery order is not guaranteed.
- 2027-01-01 (reconverse#454): check local _deps/lci-src trees against the pin (`git -C <dir> cat-file -t <pin>` over worktrees) before citing LCI code. For "atexit is broader than fixing one destructor", grep file-scope std::vector/map/unique_ptr statics read by running PE threads; the two fixes were complementary (the handler covers only CmiAbort, the destructor fix covers a user exit()).

- 2027-01-01 (charm#4777 round 2): a "removed completely" check is settled by three cheap tests: `git diff --name-only base head` (files outside the expected set show a leftover helper), the touched file's `#include` lines against base, and whether the key call line appears as an unchanged context line in the base..head diff.
- 2027-01-01 (reconverse#454 round 2): for a test added under a directory-wide SKIP_REGULAR_EXPRESSION, check that every variable in the printed SKIP line is set before the start function; an empty word misses the expression. A skip that hides a regression counts as green in ctest: ask what still goes red.

- 2027-01-01 (charm#4778): for "does inline delivery skip X", first find where X lives. The zero-copy send-API transfer is in _processHandler (skipped by inline); the post-API transfer is in the generated _call_ wrapper (not skipped). Treating all zero-copy kinds alike misses cases. Read submodules at the pin with `git -C contrib/reconverse show <pin>:<path>`; the working tree may be elsewhere.

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- When a fix pups a per-step flag to a joined PE, re-check every "flag implies X" argument made before the fix (here startedAtSync), and check each new test row's call route against the check it is meant to reach (`[inline]` to a local element never reaches `invokeEntry`).
- When a delta adds a function under `#if CMK_LBDB_ON`, list the preprocessor lines of the calling file with `awk '/^#(if|ifdef|ifndef|else|elif|endif)/ {print NR": "$0}'` to see whether the caller and any .ci entry sit under the same guard (found: the nolb build lacked the quietStart/rescaleReset definitions).
- Rejected, general reason: simplify X-F2 (replace a post-arrival hook with an all-builds check inside `regionStartDestroy`/`counterStartDestroy`) was rejected because the `OpDestroy` handler calls those functions for a destroy forwarded across ranks. A check placed in a function that both the program's call and a forwarded handler reach fires on the handler path; put such checks at the program-call sites.

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- Rejected, general reason: a per-element flag (`windowManaged`, set by the element's own ReadyMigrate(false)) proposed to replace M122's safe-point exception. It removes the dependence on when the order arrives, but the migration window belongs to the location record that bound elements share, so a partner's ReadyMigrate(true) or AtSyncWait still opens it. Before accepting per-element state in place of per-record state, list every writer of the record's state.
- Rejected, general reason: "HAPI streams are non-blocking" cited hapi_impl.cpp:736, which creates a probe stream; GPUManager's work streams come from hapiStreamCreate = cudaStreamCreate (blocking). Check what a cited creation line makes and whether program work runs on it.
- Rejected, general reason: "lbOrderJoined -1 is never read". `unjoinedDeviceMove` tests `lbOrderJoined == 0`, so -1 (no order recorded for this element) reads as "not refused". A sentinel is read by every comparison that excludes it; check each comparison before calling a value unused.

## 2027-01-02, charm#4784 round 3 (quiet steps)
- Corrected, general reason: a simplify finding (drop the two in-flight aborts) presented the asymmetry between direct and message mode as a new fact, but the decision it would reverse (Q292 item 2) already stated it. For a finding that cites a recorded decision, read the record's own words before accepting "new fact"; only the test's mode branch and the transport dependence were new.
- For "message kind X is the runtime's own traffic", two reports can both be right from different sides: every sender starts from a program call (similar-sites), and a program that kept the promise can still have one in flight (simplify: a staged put sends a lookup beside its announce). Check the proposed wording against both.
- For a hang that needs "the step never resumes", confirm three links separately: what holds the element (noteMigrationHold and its only release), what defers the migration (emigrate's `migrationHolds > 0`), and what makes every PE wait (per-PE resume refused, the destination's arrival count).
- For "place the abort in the handler", compare the order of conditions at the current site: a `migratable` test that comes before the classifier is behavior the handler loses unless it repeats it.
- Before proposing a changed abort text, grep the Makefiles for the substring each row matches (QUIET_DATA_MSG, ABORT_A, "delivered to migratable array element") and keep it.
