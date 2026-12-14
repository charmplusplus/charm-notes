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
