# charm-ordering: techniques

- Charm++ guarantees no order between two messages, even from one sender to one receiver. Any code that assumes A is handled before B (teardown before freeup, a setup before its first use, a resume before a late arrival) is a candidate. Known cases: #4032 (multicast retire vs redNo), #4380 (multicast teardown vs freeup), #4348 (AtSync(0) arrival after the destination resumed).
- `+randomized_msgq` (reconverse) ignores FIFO order, priorities and [expedited]; `+randomized_seed <N>` fixes the seed (pass it in multi-process runs so every process uses it). Run many seeds; record the failing seed.
- Record and replay on reconverse: build with `--enable-tracing --enable-replay -g` (separate build dir); record with `+record +recplay-logsize 129` (per-record flushing is required on reconverse), replay with `+replay`. Use it to turn a rare failing order into a deterministic one.
- Races among PEs of one process: look for two separate atomic operations used as one check (#4366, updatePeerCounter), state shared through CsvAccess/node groups, and entry methods run inline from inside progress() (#4167).
- Rates depend on output buffering and print volume (#4343: 35/100 default, 95/100 under stdbuf -oL). A race not reproduced is not a race excluded.
- Data from process A to B against a control message from C to B needs 3 processes to show over TCP (#4351).
- TLA+: for a small protocol (counts and acks across PEs, a state machine of 2-4 message types), write a spec and model-check it with TLC on an Anvil compute node: `module load openjdk/11.0.8_10; java -XX:+UseParallelGC -cp ~/tools/tla2tools.jar tlc2.TLC -workers <cores> Spec.tla` (jar v1.8.0 installed at ~/tools on Anvil). Model message delivery as an unordered bag (a set or a function msg -> count), not a queue, so TLC explores every order.
- Trial 2026-12-03 (blind): on #4167 found the four inline broadcast sites (#4363); on #4355 found #4361, #4362, #4363. MISSED: #4366 (it cleared `updatePeerCounter` because `decNumElems` is one atomic; the race is between that read and `getNumPeers()` while another PE runs `incNumElems` then `decNumPeers` in `updateTagArray`). Lesson: when a check reads two counters, list EVERY writer of both counters and interleave them; one atomic operation per counter is not one atomic check. The same listing found region-r V1 (2026-12-04): in a landed-versus-expected comparison, a writer of one side with no matching writer of the other is the defect (`countsOf` showed in-process contributions are in the notices too, so the owner-side `CmiCounterContribute` stood out).
- MISSED on #4348: an AtSync(0) element arriving after its destination resumed is never resumed WITHOUT +LBAsync (lbCheckWaitRelease returns early unless +LBAsync). Lesson: when a new mechanism handles a race "under mode X", check the same race with mode X off; the old mode may now reach the race too.
- For a change that turns an inline handler call into a queue push: (a) what state does the pushed message point into (posted buffers, store slots, ncpyEmInfo), and what can change it in one scheduler turn (migration, another post)? (b) which type field is written on a message that is also reachable through another container (storedBcasts)?
- For a runtime flag that can change after startup (CkLBSetAsync), grep every read of the derived field inside constructors or init() (TreeLB.C:105 read syncResume once).
- Barrier questions: write out LBClient::epoch, curEpoch, atCount per event; a client with epoch == curEpoch that never calls atBarrier blocks checkBarrier.
- A per-process ledger of QdCreate sites against `ck->process()` passes, as a function of P, per posting mode, exposes a wrong delivery model at once.

## From live runs 2026-12-03 (#4379, reconverse #360)
- Reconverse test binaries are named reconverse_<target> in the build tree; check names with ls before scripting runs (a whole job's runs returned 127 from this).
- Anvil queues can hold debug/wholenode jobs for 10+ hours: check `squeue --sort=-p` and `sinfo -N` before submitting; make jobs size themselves from SLURM_NTASKS so a pending job can be shrunk with scontrol; report and stop instead of polling for more than ~15 minutes.
- A probe build that prints when the PR's claimed invariant is false at its point of use (e.g. PROBE_BEHIND) tests the claim in every run, not only in runs that hang.
- meta_lb_test cannot show stale-message orders across iterations: MetaBalancer messages count toward its quiescence wait, which drains them.
- For "can this broadcast be stale?": find where the receiver's sequence counter is reset (ResumeClients resets lb_msg_recv_no); a per-step req_no check is useless across steps.

## From the probe job on #4379 (2026-12-04)
- period_selection contributes to `migrated` from `pup` on arrival, so it is valid only when every element migrates (RotateLB, as its header says). Cells with RecBipartLB aborted about half the time with "mis-matched client callbacks in reduction messages" on base and head alike: a test-program limit, not a runtime defect. Read a test's header for the strategies it supports before building cells on it.
- Count a probe's firings with their conditions (in flight, objects present, resumed count) rather than just "the branch was taken": 600 firings of the new early return, every one with the step already in flight, no objects and no extra resume, settled the premise for the shapes run.
- The job hit its 55-minute limit in round 12 of 12; a cell whose last seed shows "Unable to create step" is the time limit, not a failure.

## 2026-12-04, reconverse region-r (pre-PR)
- Holding an ordinary message behind an urgent one deterministically on reconverse's default scheduler: another PE of the owner's process sends several hundred 1 ms spin messages to the owner PE with `CmiSyncSendAndFree` (they go to its thread queue; a self-send goes to the priority queue, served after the thread queue), and stays idle so it polls the network (a PE with a non-empty thread queue never reaches `pollProgress`). 600 messages held a `PutDataMsg` about 0.6 s while urgent messages were served at once (job 22551804). Pair it with a control run that differs by one call.
- A `+randomized_msgq` seed loop (seeds 1-15) over the new test modes, local `+pe 4` and mixed 2 processes, is 240 runs in a few minutes of one shared-partition job; cheap to add to any ordering job.

- 2026-12-04 (#4389 port): for a guard-only commit, list the guards that remain vendor-specific in the changed files and check that nothing vendor-neutral waits on what the vendor half sends. For GPU paths, write down the stream of every copy in the chain (null stream for pup, per-thread stream for the transport) and what orders one after another; CUDA's legacy default stream gives that order implicitly, another vendor has to be confirmed by a run.

## 2026-12-04, charm persistent-m1 and Q11 (pre-PR)
- Over a Converse API with done callbacks, first establish whether done can run inside the call (reconverse's `postDone` always uses `CmiPushPE`); that one fact clears or confirms every "X(po); maybeFree(po)" pattern.
- A three-valued state (Live/Destroying/Destroyed) over a lower-layer object freed in the middle state: grep every accessor that tests `== Destroyed` instead of `!= Live` (found persistent-m1's `value()` read of a freed counter).
- "Mode off" check for inline delivery: list what the inline path guarantees implicitly (the drop at fire time, "round" meaning the action started) and re-read each guarantee for the queued path (found the queued priority action that survives destroy).
- When safety rests on "replies come only after X", look for a second responder that can answer for the same key without X (an element re-inserted at the same index, with an empty record).
- Urgent messages in reconverse: write down, per destination PE, which kinds are urgent and which ordinary. A cross-PE Converse message already runs ahead of CsdSchedQueue (the thread queue is drained first), so marking it urgent adds new orders only for self-sends (previously CsdEnqueue) and against other thread-queue messages. `+randomized_msgq` pools the urgent queue with everything (scheduler_randomized.cpp:93), so it cannot reproduce a defect that needs urgent-first.
- For a check keyed on a lazily assigned token, ask what happens when two PEs both see the unassigned value.

## Near miss on #4348 (recorded 2026-12-05, from issue #4392)
- #4392: an element that migrates in the middle of an iteration joins at the destination's index (cklocation.C:1975-2001, AdjustCountForNewContributor MetaBalancer.C:362), so its AtSync for the iteration it moved in counts one iteration ahead; the wall-time path can hang. Aditya found it in #4348 on 12-02. The blind trial on #4348 reported the creation form ("element created after barrier fired is one epoch ahead", F5) and a migrateMe window (F7), not the migration-arrival form. Step that would have found it: for every per-element counter or epoch, follow it through each way an element can appear on a PE (insertion, migration arrival, restart), not only insertion.

## From the #4382 fix review (2026-12-05)
- For "+1 at start, -1 at finish", list the PEs each side runs on, not only the code sites; a clamp `if (n > 0) n--` on a shared counter is the sign of an uncounted decrement that can cancel another transfer's count. Four reviewers found this one independently.
- For any keep-and-push-back buffer, check every caller's messages already carry the Charm handler (`_prepareOutgoingArrayMsg`); inline deliveries do not. The handler field is not zeroed outside CMK_REPLAYSYSTEM builds (verifier correction).
- Do not clear an item as "each starts once" without tracing callees that read the guard the loop just swapped out (missed D5 here).

## 2026-12-05, reconverse #360 round 2 (4e833fe)
- For "every member of a group decides alike", also ask what members of other groups sharing the resource (the host) do.
- "Exit on failure reaches every process": reconverse CmiExitHandler with status 1 goes runAbortFlush() -> abort() with no backend drain; a queued or just-accepted exit message may never leave.
- CsdSchedulePoll runs until all queues are empty, node queue included (scheduler_registered.cpp:189): settles whether a self-node broadcast is handled before a barrier.
- After a signature change, `git grep -n <symbol> <sha> -- .` clears stale callers in one command.

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- For a change that drops a message instead of buffering it, list the callers that pass a message which only depends on the group (the `isGroupDepUnsatisfied` loop, ck.C) apart from the callers that deliver to the group. Dependency callers carry creation messages (`BocInitMsg`, `NodeBocInitMsg`); dropping one leaves the new group on some PEs only.
- Check per-PE teardown conditions against a creation still in flight to that PE: `CkLocMgr::deleteManager` tests this PE's `managers.empty()`, and `addManager` runs only in the bound array's constructor, so different PEs can decide differently.
- A one-process order that defeats FIFO without `+randomized_msgq`: give the message a second dependency, a group created from a different PE. The message is buffered in that dependency's entry, and `CkReadyEntry` re-queues it at the back of the queue, behind whatever arrived in between.
- reconverse within-node group broadcasts share one nokeep message by pointer, one reference per receiving PE (collectives.cpp:206-229). A `CmiFree` added on a receive path is correct only if it runs exactly once per PE.
- `sbatch --test-only -p debug` is refused with `QOSMaxSubmitJobPerUserLimit` when the account already has 2 debug jobs pending. Check `squeue -u $USER` first; with no debug slot free, plan a static review.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- For a change that turns "re-issue on a later scheduler turn" into "re-issue inside the handler", check whether the re-issued call ends in an `[inline]` entry (`grep inline *.ci`) and whether the handler also runs at startup inside `_processBufferedBocInits`, before `_charmEpoch = 1` (init.C:1003). User code run there cannot see groups created later in the main chare, and a group it creates carries epoch 0 from a PE other than 0 (`_initHandler`, init.C:1177-1183).
- 2026-12-06: #4167 F2 (stored broadcast retyped ALL_DONE and queued; a migration arrival's `bringUpToDate` frees it first) was filed as #4383 and fixed by #4402. The inline-to-push checks (a) and (b) above found it. F2's second form (`localElemVec[0]` changes before the queued ALL_DONE runs, so the final entry method goes to another element) was not carried into the issue; #4402 fixed it as well. When one finding has two outcomes, give each its own title so each gets a verdict.

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- For a change that adds an early `return` to a multi-phase function (`emigrate`), list every side effect before the return and ask who undoes it: `CkDeviceChannelsBeforeMigrate` sat above the new drop and left the element's channels marked closing (V9). Read the setter's first lines: `closingForMigration` sets its fields before its own early return, so the case was wider than first stated.
- For a new "the move is abandoned and the element stays" path, grep every place that skipped work on the promise that the element will leave (`orderedMoveWaiting` in `ResumeFromSyncHelper`, `closing_rec`): a skipped resume with no later hand-back is a hang (V2).
- For any `CcdCallFnAfter(..., this, ...)` in a group, check `deleteManager`/`delete this` (`CkArray::ckDestroy` -> `CkLocMgr::deleteManager`) and whether the same file's other callbacks look the object up by group id (V1).
- "Two reads plus a later take": list the lock held at a check and at each take; separate acquisitions let two PEs of one process both pass against a third party's reservation (V4).
- 2026-12-06 #4402: check how the lower layer hands a message to peer PEs before reasoning about its type field: a nokeep message (`CMI_MSG_NOKEEP`, set at ck.C:2079 for marshalled entries) is shared by pointer with a reference per peer (`CmiForwardMsgToPeers`), so a type write on one PE is seen by all; order every read of the type in the peer handler against that handler's counter updates.
- 2026-12-06 #4402: when a PR replaces "count all local elements" with "count elements matching a predicate", check both directions: an element outside the predicate that later takes the counted message (store catch-up via `bringUpToDate`), and an element inside it that later takes an uncounted copy. Found the stable-array regression (three angles agreed).
- 2026-12-06 #4402: two back-to-back broadcasts are a cheap way to make a resident element that is behind the epoch (the PE that takes the second from the node queue is behind by construction). Use it as a test shape for any per-epoch store logic.
- `git merge-tree <merge-base> <ours> <theirs>` (three-argument form) lists textual conflicts with an unmerged local branch without writing anything; count only `<<<<<<<` regions.
- 2026-12-06 (reconverse #360 r3): for "does every member compute the same value from its own per-process hwloc topology", write the value as a function of the mask and the objects that intersect it; the mask was already intersected with that topology's root cpuset, so those objects exist in every member's topology whatever its cgroup.
- 2026-12-06 (reconverse #360 r3): `getPUListForAutoAffinity` queue rule for hand traces: `depthqueues[d]` holds the container (depth d) and objects of depth d+1, and each queue is drained before the next. One PU per core first holds if and only if the container is not the cores' parent.
- 2026-12-06 (reconverse #360 r3): when a test's skip condition and the runtime's "unbound" condition must agree, compare the two expressions directly (`CPU_COUNT(narrowed) == hostCpus` against `hwloc_bitmap_isequal(binding, root)`).

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- For a fix that makes one end of a deferred operation undo its side effects or release the step, list every end of the operation, not only the one the finding named. `emigrate`'s deferral has four: move made, dropped, parked again at `nextPe` by `resumeDeferredMigration` (`!readyMigrate`), element destroyed. The fix covered the drop; the park end still keeps the step and the closing mark.
- When a helper written for arrivals (`lbCheckWaitRelease`) gets a caller where the element did not move, re-read each comment of the form "the migration constructor already did this" (here the MetaBalancer reset that `commonInit` does).
- Ask whether a pending field is cleared when its follow-up is posted or when it runs: `pendingMigrateTo` is cleared in `noteChannelWorkDone` when the kick is posted, which settled the nested-resume and double-resume cases.
- For "no X is in flight when we clear the mark", find the counter that gates the clearing code (`outstandingChannelWork == 0`) and check that every send of X increments it (`sendClosing(rec)` against `sendClosing(NULL)`).
- `GroupIdxArray::find` never aborts for a nonzero id, and group ids are never reused (`_numGroups++` only), so looking a group up by id inside a timer callback is safe on all builds.
- 2026-12-06 (reconverse #340): a TLA+ model of a lock-free queue with the counter abstracted to {0..K, Full, Closed}, 1-slot segments and 2-3 producers of 2-3 messages finishes in seconds to minutes on 48 TLC workers; 4 producers, or 3 x 3, does not finish in 5 minutes. Add the author's known-bad variants as boolean constants and require TLC to fail them, so a clean result means something.
- 2026-12-06 (reconverse #340): express "hang" as an invariant (every process is finished or waits on a condition that holds now, and no other action is enabled) as well as a liveness property. It checks on all workers and gave counterexamples in under a second.
- 2026-12-06 (reconverse #340): a recursive reachability operator over a `next` function must intersect with the segment set, because the null value is not in the function's domain.
- 2026-12-06 (reconverse #340): in a Slurm job on a shared node, `taskset -c 0-3` fails with "Invalid argument"; take the allowed core list from `taskset -cp $$` and choose cores from it.
- 2026-12-06 (reconverse #340): a "must be visible now" check in a stress harness has to read the producers' completion count BEFORE the pop it judges, or it reports false failures.
- 2026-12-06 (reconverse #340): run one job as a step runner: the batch script executes `steps/NN.sh` files as they appear, and `srun --jobid <id> --overlap` adds an extra step. Two mistakes were fixed this way without a second job.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- When a fix replaces "close it again" with "leave it standing" on an ack path, list every statement that runs before the changed branch on the assumption that the object is about to be closed. Here `retireCreditSlot()` runs three lines above the new condition in `onCloseAck`, so the resolution left standing lost its shared-memory credit slot. This is the "who undoes the side effects before a new early return" check, applied to a branch that now does nothing.
- For a credit or token that travels by two routes (a shared-memory word and a message), write down for each route when the receiver reads it. A word read only at the sender's next put means "retired before it was read" needs no tight timing.
- To get "B before A" without assuming reordering, look for a hold on A at its sender: the closing ack waits for `in_flight == 0`, while a second put after the closing sends a RESOLVE at once.
- For a new exit that hands a step back while an order is still open, find an existing path that ends in the same state (`recvMigrate` with `!readyMigrate`). If one exists, the downstream cases are not new.
- For a test that counts a state at a chosen instant, check that the round's completion handshake is causally after every message that produces that state. The -chan test ended a round on `got` and `putDone`, neither of which waits for the Resolved reply, and covered the gap with a 50 ms delay.

## 2026-12-07, #4404 fix (local, base 6d11c5bae)
- For a per-PE index that a new element copies, write the PE's value at each instant of one application iteration (before the request, after it, after each trigger) and ask at which instants a creation can be handled. A rule that is exact after quiescence can be wrong at every other instant; check which instants the test reaches (here only the one after `CkStartQD`).
- Expedited against ordinary on reconverse: an `[expedited]` entry runs from the Converse thread queue; an ordinary Charm message is first moved to `CsdSchedQueue` by `_skipCldHandler`, and scheduler_registered.cpp takes the thread queue first on every turn. So an expedited message overtakes every ordinary message not yet taken from `CsdSchedQueue`; a stall or a long entry on the receiver is enough, and no transport reordering is needed.
- "Which triggers does nothing wait for?" Messages sent to a PE that ignores them (here triggers to listed PEs that have objects) have no causal bound and are the ones that can be stale. Check where the recipient list is cleared: `lb_in_progress` is set only from CentralLB.C:721, so under TreeLB `lbdb_no_obj_callback` is never cleared.
- The reducer's `ITER_NO` equality check (MetaBalancer.C:140) turns any extra or missing contribution into "Intermingling iterations"; group reductions pair the n-th contribution of each PE, so count contributions per PE per epoch.
- A local `insert(onPe)` to the inserting PE is `[inline]` (ckarray.ci:13): a test that inserts from the destination PE has no creation message to race.
- Job scripts: test a source-patching script on `git show <sha>:<file>` copies of every commit it will touch before submitting. My assertion (`'commonInit' in c[i-3000:i]`) failed on a 49-line function and cost the session's only job.
- A new element's contribution from its constructor does not join the array reduction in flight on its PE; it lands one reduction later and every later reduction of that element is shifted (seen as "mis-matched client callbacks" at the first reduction with a different callback). Do not use it as a handshake.
- On the base, meta_lb_test without the old 100 ms hold finishes three iterations before the 10 ms no-object timer: check the probe's `fin` before using the base as a control.

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- When a fix replaces the mechanism that gave an ordering (here, on HIP, waits on events opened through IPC were replaced by host stream syncs), list each ordering the old mechanism gave and name the statement that gives it now, at the sender, the receiver and the reclaim path. On #4395 every ordering had a replacement, and no finding was kept.
- Grep every store of a flag that carries a guarantee (`dst_flag`): check each writer runs after the work the flag announces, and under the same lock as the others.
- For a predicate that picks the path from the direction of a transfer (`ipcPath()`), check that both ends read the same matrix entry, not entries for opposite directions.
- For a vendor fix spread over several libraries (ck, hapi), check that the gating macro is visible at each site (included header, compile flags), or one site silently takes the other branch.
- If a compile-time gate (`CMK_HIP`) may later become a runtime version test (`hipRuntimeGetVersion`), every site that must agree (sender, receiver, reclaim) has to decide the same way. Publish one value per host in the shared segment instead of testing in each process, or a mixed decision gives wrong bytes.
- For a per-PE flag that selects a path in a protocol whose deciding PE can change (`cur_ld_balancer = m->next_lb`), ask where the flag lives after the role moves and after restart (grep pup and the migration constructor); and for "PE X applies its own answer", run the other PEs' path to its end, not only to their send (C1b, 2026-12-07).
- (charm#4423, 2026-12-07) For a change that moves a message class from one scheduler source to another, first write the scheduler's source order with the exact condition under which each later source is reached (scheduler_registered.cpp ~169: everything after the thread queue runs only if `!workDone`). That shows at once what the moved class can hold back (CsdSchedQueue, node queues, network progress) and whether a bound exists; scheduler_old.cpp's comments about the registered loop's bounds were out of date.
- Within one process an [expedited] message from another PE already overtakes ordinary ones, so only pairs that are always on one PE are new orders; enumerate them with `grep -n "\[CkMyPe()\]\."` over files whose .ci has [expedited] entries.

- 2026-12-08 (M2a): for a drop-if-gone handler keyed by a record, list every reason the key can be absent (destroyed, and also packed by a migration): the second turned a late delivery into a silent loss. For counts that restart at migration, ask whether a message that reads the count (detach reply) can be handled before the one that resets it (access update); a count with no epoch beside it is the sign.

- **Miss, charm #4446 (2026-12-10, found by Kale):** the test-only switch `+roZcSizesLast` delayed the readonly sizes message by re-sending it to its own PE (`CmiSyncSendAndFree(CmiMyPe(), ...)`) until the descriptors had arrived. The queue does not promise the other message comes first, so the loop can spin indefinitely. Check to add: grep the diff for a send to `CmiMyPe()`/`CkMyPe()`/`thisProxy[CkMyPe()]` inside a handler that returns early on a "not ready" condition; the fix is to keep the message in local state and handle it where the awaited input arrives (best-practices entry 2026-12-10).

- 2026-12-11 (C2a-1): for a change that points handler indices at a buffer and later "back", tabulate what each index points at in every startup phase, not only in steady state (`grep -n "CmiAssignOnce(&_<idx>"` and every `CkNumberHandler(_<idx>` in init.C). On PEs other than 0, `_bocHandlerIdx` is `_initHandler` until `_initDone`, so "back to `_processHandler`" changed the startup protocol.
- 2026-12-11 (C2a-1): for a `longjmp` out of a handler, walk the frames from the handler up and list every statement after the call in each frame (`CkLocRec::invokeEntry`: `deletedMarker`, `stopTiming`, trace end, `checkBufferedMigration`; `CkCallstackPop`), then ask which is read later by code that still runs. An entry method that polls the scheduler (`CsdSchedulePoll`) is enough to put the jump inside it.
- 2026-12-11 (C2a-1): before accepting "done at quiescence, so startup is excluded", check what QD counts during startup (`_qd->create(CkNumPes()-1)` covers the init broadcasts).
- 2026-12-11 (C2a-1): reconverse `CmiSyncBroadcastAll` queues the caller's own copy with a self `CmiSyncSend` (CsdSchedQueue, priority 0); `CmiBcastHandler` forwards before delivering.

- 2026-12-11 (PR B v2): for a rule "while X is pending nothing new starts", ask what an operation that already started still needs to finish. A per-message hold released at the regular entry method, plus a rule blocking the message's remaining ops, deadlocks against its own hold (multi-op post messages). Check the predicate for a "has this one already started" exemption, and check whether the warning poll skips that state.
- 2026-12-12 (#4469 round 5): for a "units plus elements" single counter, make one table per PE: every read of the shared message type or bookkeeping, and the statement that releases that PE's unit or that element's count; correct iff every read is above its release. Then walk outward from the zero-reaching decrement through every frame (generated wrapper tail, delivery, bringUpToDate, loop tail, releaseDelivered); locals captured before the loop are what make the tail safe.
- 2026-12-12 (#4469 round 5): for a count taken from localElemVec.size(), list every route by which the counted message reaches an element (the loop, bringUpToDate from the store, forwardZCMsgToSpecificElem) and every loop branch that skips the counting call (deliverAndUpdateDyn): a route outside the count is an extra decrement, a skipped count is a hang.
- 2026-12-12 (miss, #4469 rounds 1-4): five angles over four rounds did not report the two-atomic completion check in updatePeerCounter (decNumElems()-1==0 && getNumPeers()==0 read at different times), which CI then hit. Step that finds it: for any completion decided by more than one atomic, ask whether another PE can change the second between the two reads.
- 2026-12-12 (reduction-obligation-free): for a "run the check at one more site" fix, list every writer of each term of the predicate and whether it ends in the check; a writer without it (contributorCreated with an ahead stamp) is the remaining hang candidate. Then list who would rescue the stuck PE (own contribution, a kid's RecvMsg, the parent's ReductionStarting, which needs the PE on the parent's inactive list).
- 2026-12-13 (#4487 fix): for a fix that moves a registration call inside a constructor, write the constructor as steps and trace one replayed callback through every flag the earlier steps set (`creating` from ckBeginInserting decided whether a replayed contribution sets inProgress before populateInitial stamps local elements). Check the silent half too: a loop over an empty listener vector skips count updates (contributorArriving). CkCreateLocalGroup puts the object in the group table before the constructor and calls CkReadyEntry after it: local calls from code the constructor runs can reach the half-built group, queued messages cannot.
- 2026-12-13 (#4489): for a "free when count complete" protocol, list the triggers that make an entry send to its children, and mark which are counted arrivals. Uncounted ones (recvCookie -> childrenReady, the root's recvRedMsg) are the only places a send can follow the free.
- 2026-12-13 (#4489): probe copy without touching a shared build: compile the one file with `charmc -c -I<src>/ck-core` and put the object on the test's link line ahead of the libraries (libmoduleCkMulticast.a is a dummy; ckmulticast.C is in libck.a). About 20 s per file.
- 2026-12-13 (#4489): denominator probes (frees, retired-while-building) show which option lines reach a path. 975 four-PE ASan runs at xargs -P 4 took 2.5 min, so seed sweeps over every option line are cheap.
- 2026-12-13 (mcast-proxy-copy): for a forwarding-pointer design, three facts settle "no cycle, no dead end" without enumerating orders:
  - every writer of the null state also writes the forward in the same handler;
  - the forward is written at most once;
  - its target was created by the call that sent the message.
- 2026-12-13 (mcast-proxy-copy): for "the count is final when freeup reads it", write one causal chain per replacement kind, from the statement that stops injections to the send of freeup.
- 2026-12-13 (mcast-proxy-copy): when a field's assignment moves from the requester to the reply handler, list its readers and the state that gates them.
- 2026-12-14 (mcast-home-root): For a change that replaces a local call by a message, write down the message's scheduling class next to that of the chain it must precede. An ordinary set-state message followed by an expedited chain that returns to the same PE is inverted by a CsdSchedQueue backlog, without any transport reordering.
- 2026-12-14 (mcast-home-root): Local deliveries on the receiver (ordinary ckSend) queue behind the ordinary message, so the inversion needs a (sub-)section with no member on that PE; with several sub-sections a mis-delivered result becomes a split between two reducers, i.e. a hang.
- 2026-12-14 (mcast-home-root): When a doubt is filed as "user must not do X mid-protocol", check whether the runtime can produce X from a legal user order.
- 2026-12-14 (C2, post-one-transfer-path): for "a loop now completes the message inside itself": find the statement that issues the last counted operation, and check that it is the last statement touching shared state. Then check only that the caller caches the loop bound.
- 2026-12-14 (C2, post-one-transfer-path): on reconverse the thread that runs a get's ack depends on the path:
  - true RDMA: the polling thread, inline, under that device's progress lock (CommBackendLCI::issueRget takes the device from the remote registration's device_idx);
  - unregistered source: an EM_ACK message to the destination PE;
  - copy-based: putDataHandler, a message.
  With +lci_ndevices > 1, re-derive the serialization.
- 2026-12-14 (C2, post-one-transfer-path): when a message-type change moves from "before the gets" to "at the last ack", grep CMI_ZC_MSGTYPE and _isZcRecvMsg, and sort the readers into before or after the entry call.
- 2026-12-14 (C2, post-one-transfer-path): for a function with a destPe argument that reads Ckpv state (ppe()), check whether a completion on another PE's thread can call it.
- 2026-12-14 (#4499 C2 round 3): For "the free moved ahead of the enqueue", three listings settle it: how the block is allocated and what else lives in it (the per-operation NcpyOperationInfo handed to the transport); every frame above the freeing function up to the transport's completion handler with the statements after each call; every container that keeps the pointer and the state that gates its readers. `grep -n "ncpyEmInfo->\|\.info\|->info"` gives the third.
- 2026-12-14 (#4499 C2 round 3): For a count-gated free, check per completion site that every read of the block is above that site's own increment; pre-increment reads are safe for any number of threads.
- 2026-12-14 (#4499 C2 round 3): When a helper replaces a hand-written size expression used in pointer arithmetic, compare it with the expression that sized the allocation, not only with the copy it replaced.
- 2026-12-14 (#4502 misc2 round 1): For a test that replaces a missing runtime guarantee with a CkStartQD wait, name the one message whose handling the wait must cover (updateLocation at the home from informHome), then follow the sender's path for an index it has no record of (bufferForCreation -> requestDemandCreation -> location reply).
- 2026-12-14 (#4502 misc2 round 1): For a generated guard `x < 0` on a PE argument, list the negative constants (CLD_ANYWHERE -1, CLD_BROADCAST -2, CLD_BROADCAST_ALL -3) and check the abort text for each.
- 2026-12-14 (#4502 misc2 B'): For "several receivers reply to the sender", check where the envelope's source PE is rewritten: _prepareMsgBranch sets it on every re-prepare, so a BocBcastMsg fan-out replaces the sender with the PE that claimed the node message. FutureState::fulfill stores values[f] with no liveness check and ids are reused from freeList, so a late reply becomes a wrong value for a later future, not a crash.
- 2026-12-14 (#4506 round 1): Before reasoning about a race inside a guarded block, evaluate the guard for the real message (envelope type at each caller vs _sendMsgBranch's type table). About 15 tool calls were spent on consequences before checking that the block runs.
- 2026-12-14 (#4506 round 1): A contradiction between "the trace says this fails often" and "1,200 runs passed" means a guard is false upstream; go back to the caller's condition.
- 2026-12-14 (#4506 round 1): An author's control build that passes with the fix removed is evidence the code is not reached, not only that the test is weak.
- 2026-12-14 (#4506 round 1): CmiForwardMsgToPeers excludes CmiMyRank() of the calling thread. For a caller with a destPe argument that can run from an LCI completion (localCallback runs on whichever PE wins the device try-lock; +lci_ndevices default 1), compare the two ranks.
- 2026-12-14 (#4506 round 1): Reconverse: findTransferMode chooses by node (same process MEMCPY, else RDMA); LCI is always RMA-capable; backends are LCI and LCW only.
- 2026-12-14 (reconverse G2 round 1): For a failure cache, compare its key with every input the failing call depends on (here: the opener's current device, the owner's device, and the target's generation; the key was the owner's device only, and devKey 0 grouped all unknown devices). Then list separately what a failure of one target does to later targets with the same key (a stale target, whose owner freed the region before the peer's registration arrived, opens freed memory, fails, and disables IPC to that GPU for the rest of the run) and which failures come from the launch shape.
- 2026-12-14 (reconverse G2 round 1): For a mapping opened by the first user among a process's threads and closed by whichever thread builds the notice, the opener and the closer (and their current devices) are decided by message order. To test it, add a handshake option that fixes which rank opens, and make close errors visible: in the test's forwarding table, replace the native wrapper that discards the error (nativeIpcClose) with a direct call that fails the test on error.
- 2026-12-14 (C5 device-post-hold round 1): For a hold that delays a migration while transfers are in flight, ask whether new arrivals can keep the hold count above zero indefinitely (device messages are not kept back while a migration is pending, so a steady stream of them delays it without bound under +LBAsync). Compare with the sibling message kind's policy for the same event (host post messages are kept back) and state which is correct for each kind.
- 2026-12-14 (miss, charm #4503 and PR #4506): a static review, its verifier and a stress-run agent all reasoned about a race in forwardMessageToPeerNodes for a zero-copy group broadcast assumed to be typed ForBocMsg. _sendMsgBranch types it BocBcastMsg (ck.C ~2189-2193), forwardMessageToPeerNodes forwards only ForBocMsg, and its #if CMK_NODE_QUEUE_AVAILABLE block is always compiled on reconverse (the macro is 1), so the code was unreachable. #4503 was closed as not occurring; an independent review in the recharm session found it. Step that would have found it: before claiming a race, evaluate each guard's condition for the type or value the callers actually pass (grep the callers' arguments), and confirm the code is reached with a CkAbort probe in the branch and one run. 1,200 clean stress runs are what unreachable code predicts; they are not evidence that the race is rare.
- 2026-12-15 (#4508 independent review): For a tracking map keyed by a message pointer, with a take at issue and a release at delivery, list every path between the completion's enqueue and the wrapper's release that frees or replaces the envelope (an [exclusive] lock-taken copy, a re-send, a forward), then ask what try_emplace does when a later message reuses the freed address: a stale entry with started = true silently cancels the next message's hold, which is worse than a leak.
- 2026-12-15 (#4508 independent review): When a fix is applied in one delivery engine (NodeGroupDyn::callEntry), grep the generator for the same protocol (CmiTryLock(impl_obj->__nodelock) in xi-Entry.C preMarshall).
- 2026-12-15 (#4508 independent review): hapi stream callbacks run from a per-PE Cpv queue at CcdSCHEDLOOP (hapi_impl.cpp), so they run on the adding PE and never inside an entry method or a send.

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-4) Three facts settle "can a CCS handler run inside X": requests are read only in `CcsServerCheck`, a `CcdPERIODIC` callback on PE 0 that exists only under `++server`, `++server-port` or `++server-auth`; a request for another PE is forwarded as a Converse message (`_ccsHandlerIdx`, `req_fw_handler`), and replies from other PEs return as `rep_fw_handler` messages; `ConverseCleanup` runs neither the scheduler nor Ccd callbacks.
- (C2a-4) For a handler registered in a group's constructor, write, per PE, the first scheduler turn against the constructor. On PE 0 the start function builds the startup groups and calls `_initDone` before the scheduler runs (`_initCharm` via `_sendReadonlies`, `CkRestartMain`, `CharmFinishInit` for interop). On other PEs the scheduler runs first and the group is built inside `_initDone` (`_processBufferedBocInits`). Charm++ startup does not buffer a CCS request (a Converse message), so it can reach a PE whose handler is not registered yet; reconverse then sends a 0-byte reply.
- (C2a-4) When a refusal function tests two conditions in sequence, check whether the first makes the second unreachable on every PE (`CkMyPe() != 0` before `!_ckInitDone()`: on PE 0 the second is never true, on other PEs it is never tested).
- (C2a-4) For a delayed-reply token held by a callback, list every end of the request, the state cleared before each reply, whether `CkCallback::send` runs inline (`callCFn` with `onPE == CkMyPe()`), and whether the holder is pupped. "Exactly one reply" is also "exactly one close": the client's socket descriptor in the token is safe from reuse only while the server has not closed it.
- (C2a-4) For a test that waits for a ready line in an output file and later parses the same line, check which call flushes (`CmiPrintf` on reconverse does not) and whether the parse is inside the wait loop.
- (C2a-5) For a "later request replaces" rule, list every place a destination is stored (`pendingMigrateTo`, the queued resume message, `nextPe`, `rescaleDeferredTo`, a queued `ckEmigrateCounted`) and, for each pair, ask which store is written last when the two requests are made in the other order. Three findings (VA1, VB2, VB3) were pairs the rule did not cover.
- (C2a-5) For a field packed with the element, grep every statement that clears it; a field cleared only by the end-of-step loop outlives every path that misses that loop (VB4).
- (#4512) For a sequence number kept in a per-PE record beside a tag that travels with the element (`life`), compare where each restarts: the record's number restarts at 0 when the element returns. Settle it by queue order on the source PE (`CmiPushPE` is FIFO ahead of the arrival), or remove the number (form ii did).
- (C2a-5) For a window opened at a local event and closed at a global one, ask what the global event waits for and whether something the window defers can be one of those things. C2a-5 opened at each PE's own `ProcessAtSync` and closed at `ResumeClients`, which needs every PE's statistics, so a deferred `migrateMe` that another PE's `AtSync` waited for stalled the step (VB1, confirmed; C2a-5 shelved). Read the sync barrier's kick path as well: a PE with no AtSync client runs `ProcessAtSync` as soon as any other PE's barrier fires.
- (C2a-5) For a test whose order "comes from the step", write the chain on each PE separately. A chain through PE 0's own Charm++ queue is causal there and orders nothing on the destination PE, where a Converse message (the rescale point, from the thread queue) overtakes a queued Charm++ message (VB8).
- (C2a-5) doc/internals/rescale.md:30 at ee2bd0564 ("one PE per process") and :212 ("the receiver handles nothing between the order and the vote") settle most rescale vote questions without reading reconverse.
- (C2b-1) For "a count is taken after X has landed", find the statement that takes the count on the source PE and what that PE waits for. `MigrationDone` waits for a PE's arrivals only; a PE with no arrivals contributes in the last statement of `ProcessReceiveMigration`, before any deferred departure. Then list every reason `lbmgr->Migrate` returns with the element still present (`recvMigrate` with `!readyMigrate` -> `nextPe`; the `+LBAsync` post; `emigrate` with holds; the GPU safe-point drop) and name the value that reports each. A reason with no value on that PE is a finding (V5).
- (C2b-1) When a refusal depends on two values from different PEs of one reduction (left on the source, arrivals on the destination), write the instant each is read; an element that moves between the two instants is in neither (V6).
- (C2b-1) For state that outlives the step that set it (`rescale_kept`), list the per-step flags that are true only at the request's step (`statsRescaleSeq != 0`) and re-run each abort or check in the strategy with the flag off (V2).
- (C2b-1) User migrations are created with `ignoreArrival`: no balancer count waits for them, and an element in flight at a step is in no PE's statistics and no PE's count.

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r2) A proxy copied or unpacked as a readonly carries a raw pointer to one PE's manager branch; readonlies are unpacked on rank 0 only, so all PEs of a process share that copy. Any per-branch state the manager mutates through it (a per-sender sequence counter) is then written from several PEs. Check that per-sender numbers come from the executing PE's branch (`ckLocalBranch()`) and are stamped with that same PE.
- (home-root r2) For per-sender in-order delivery, ask whether two counters can stamp the same source PE; add an assert in the receiver that an arriving number is not below the expected one, so a duplicate aborts instead of waiting forever.
- (home-root r3) When a lookup on the send path starts resolving something that used to read as NULL, replay a disk restart in its restore order (readonlies, mainchares, chares, then groups): state restored with the proxy (a section cookie holding a pointer) now reaches the manager and may point into the dead process.
- (home-root r3) A `mutable` cache written on first use inside a const accessor of a readonly object is a data race between the PEs of a process; when the accessor re-reads the member after the write, every PE uses whichever PE won.
- (lazydel) For a restart rule "re-delegate after a restart", check proxies the runtime delegated without a user call (section auto-delegation is the default) and whether the generated re-delegation call returns early once the proxy reads as delegated.
- (lazydel) For a doc sentence "no send writes X", grep the send paths for assignments through a reference into the proxy (`s.get_val() = entry`); on a readonly that write races with the other PEs' reads.
- (4517) Mark each barrier before a restart callback as per process or global, then look for protocols that read "the home does not know it" as "it does not exist" (demand creation).

- 2026-12-16 (G5): for a snapshot taken before the pack, list every writer between snapshot and pack, separating runtime guards from manual promises; check the promise's wording against work started after AtSync. When an inline call becomes deferred, list what user code ran after it on the old path.

- 2026-12-16 (4531): for a change that swaps scalar topology queries for a pointer into a runtime table, list every writer of the table (`sort`, `cpuTopoReset`, the lazy fill in `LrtsPeOnNode`), the barrier around each writer, and whether the caller keeps the pointer past the statement that reads it. Before reporting a race behind a flag (`_replaySystem`), grep every assignment of the flag and what precedes it: here the only assignment follows an unconditional CkAbort (finding rejected).

- 2026-12-16 (4530): for a "hold and ask X" fix, name the PE X and list every writer of X's copy of the answer. On classic the id's home (the creating PE; after a disk restart the restoring PE, ckcheckpoint.C:672) gets `recordEmigration` and `multiHop` answers, while each migration's `informHome` goes to the index home; a requester with no entry (epoch -1) accepts any answer, so an old one gives a forwarding cycle. Then ask whether the event that makes the hold necessary also releases it (arrival -> `cache->insert` -> listeners); if it does, the request adds only the old-answer case. `_processArrayEltMsg` delivers with `CkDeliver_inline` and `sendBufferedMsgs` re-queues with `CkDeliver_queue`: these settle every "does a re-queued message spin on its own PE" question in ckarray.C.

- 2026-12-16 (4528, own fix cc3d9854d): for a gate built from per-PE samples taken by a periodic callback, the PE the gate is meant to detect (blocked) is the one whose sample is frozen. List every table change between its last tick and the block; each one is a wrong gate value (the main defect of cc3d9854d). For "count of table entries" used as "in use", read the erase-site comments for entries kept after logical destruction. For per-PE counts summed over a process, ask where an object is while it is inside a migration message: in no PE's table.

- 2026-12-17 (4530, miss): round 1 cleared the `sendToPe` hold with "the state cache-says-here-without-a-record comes only from a received update that copies a `recordEmigration` to this PE, so the element is on its way". That list of writers left out a late answer about an element that had been here and was destroyed: destruction erases the cache entry AND its epoch, so the next update is accepted whatever its age. A human reviewer found it, not the set, with a 40-line program (`[createhere]` + `ckDestroy` inside the entry method; 80/80 on netlrts), message held forever where base crashed. When clearing a hold with "X is on its way", also enumerate "X was here and is gone", and check what erasing an entry does to the version test that protects it. The verifier's N2 had the same state through a rarer route (the id's home) and was rated low; a static "low, needs a destroyed element" should be tried in a run before it is ranked.

## 2026-12-17, G5 later round
- A new blocking poll placed between a "nothing in flight" check and a later "abort if in flight" check can complete the very thing the later check should catch: move the check above the wait. List every `onComplete(` registrant across both repositories to know what a poll can run.
- A flush done as a side effect of a guarded "landed?" query (`countsAsked`) is a missing flush on the unguarded path.

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- For an allocator layout change, list every address handed to another thread, the fields read before and after the handoff, and their byte ranges in the slot; disjoint ranges plus an unchanged handed address clears it.
- `git grep -n -E "ALIGNBUF|sizeof\(mempool_header\)|out_of_pool_header|GetMemHndl" <sha> -- src` lists every pool-layout reader in reconverse.
- Check `mempool_large_malloc` separately for slot-alignment claims.

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- For a change that makes a per-PE notion follow "the current X" per call, list every per-PE cache of objects created under the old X (pools, cached handles, per-stream cached fields) and ask what each holds after X changes. The HAPI event pool had no device key while fence[dev] in the same file did.
- Apply "mode off" to a device rule: comments that describe the rule as "the current context" may be true in one mapping only.
- A newly checked return value: enumerate every way the call can fail, not only the one the author tested (a pooled event of another device fails the same record with a correct stream).

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- (predict) For a user callback placed between a "size, then fill" pair (`GetObjDataSz`/`GetObjData`, `GetCommDataSz`/`GetCommData`), list which actions inside the callback change each count: a send adds a comm record through `recordSend(force=1)` under `+LBCommOn`; a local insert adds an object; a destroy frees the `LBObj` being read.
- (predict) For a callback run from a group entry, write down `CkActiveLocRec()` at the call: null in a balancer entry (a send is recorded as from the PE), the calling element under an inline `CkStartLB`.
- (predict) For "a second timer for kind K", grep every `StartTimer(` and `ObjectStart(` site, not only `startTiming`: `CollectStatsOn` and `SystemLoad` start the measured timer whatever the kind.
- (difflb) With no cluster job possible, a short Python model of the handshake handlers run over 20,000 random delivery orders confirmed the mutual-ask edge loss, and showed that the existing 4-process test row (FIFO order) never reaches it.
- (difflb) For a ported protocol, diff each changed bound against the source branch: the port's `(needed + 1) / 2` made reachable a mutual ask that the source's `needed / 2` never produced.

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- When a PR's change is a platform guard (`#if defined(X)` becoming true on a new platform), the ordering work is the shared code the guard newly enables, not the diff lines.
- For process-wide binding calls, check every caller for the "rank 0 only, then barrier" pattern. cpuaffinity.cpp has it in `set_auto_affinity` and lacks it in the `bind_process_*` functions reached through `set_default_affinity`.

- 2026-12-19 (#4568): for property tests over a protocol with broadcast phase changes (QD or reduction callbacks), list per receiver-side test which phase value a late receiver still holds; if it is always the stricter one, the assertion is order-independent; check the test's liveness condition uses the strictest value. Find the count that gates the contribute call (acks) to exclude late decision messages.

- 2026-12-19 (reconverse #408 host start): when a change turns an inline send into "send when a go-ahead message is handled", list where the process can stop running handlers afterwards (CmiBarrier, comm_backend::barrier, a poll loop that exits on a flag set by another message) and ask whether the flag can be set before the go-ahead is handled. On reconverse, CmiNodeBarrier and comm_backend::barrier call only progress(); queued messages never run. For a "ready when count == N" handler, check whether the process's own contribution is pre-counted (xpmem shared[mine] set in the constructor).

- 2026-12-19 (#4574): for an 'independent of arrival order' claim, list every container filled by iterating the received-message vector and every reader that runs before the new sort (NodeSetLevel removeObj objs.back(), group-root pairing). For a two-pass shared threshold, check tied elements are interchangeable (per-proc speed breaks it).

- 2026-12-21 (restart-singleton-order): for a reorder of restore steps, list every per-PE variable the earlier step leaves behind (currentChareIdx after _processNewChareMsg) and grep its readers in the step that now follows; the site without the save/-1/restore pattern used elsewhere is the finding.

- 2026-12-22 (reconverse#418): for a cache that cleans up "at the next miss", ask which sequence has no next miss (steady hits, or no calls) and what resource the stale entries hold meanwhile. For a use-counted registration cache, list every deregister call with the count/listed state it needs, every path that unlists without deregistering, and the caller pairs (`git grep -n "CmiSetRdmaBufferInfo\|CmiDeregisterMem"`). Check whether the backend's register is lazy (LazyMR) before reasoning about "check, then register".

- 2026-12-22 (reconverse regcache follow-up): a ~250-line Python breadth-first explorer (one step per locked section, driver query, deregistration; mr values as smallest free integer) checked 0.2-0.8 M states per configuration in under a minute; faster than TLA+ when state is maps plus an ordered list. Give it mutants so a clean result means something. First ask whether the action on a stale verdict is safe on a live object.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- For a bit that a balancer gathers, grep every place the gathered value is replaced by a constant (`TreeLB.C:325`, `stepSync[level] = (level == numLevels - 1) ? levelSync[level] : 0`), then find which default configurations reach that line (`TreeLB.C:79-86`: plain `+balancer TreeLB` on 2 or more processes of 2 or more PEs builds `PE_Process_Root` with root `step_freq` 3, so 2 steps in 3 stop below the root). An existing document may already list the exception for the bit's first user (`doc/internals/persistent-family.md:1105`); check that the new user's documents repeat it and whether the new user has the first user's abort (`ckpersistent.C:2993-3000`).
- For a test check `expect > 0 && <per-PE value is final>`, list the modes with `expect > 0` and ask for each whether its LAST step is synchronized. The per-PE value has a causal bound only on PEs the completion chain passes through (PEs holding an element that contributes); sync_resume_check mode 6 ends on an unsynchronized step, so a PE with no `Work` element can handle `report` before its own decision.
- For a per-record flag set at "first member registers", list who clears it and what else lives on the record (bound arrays), and compare the flag's meaning with the state it stands for (stopped at the barrier) for every way an element appears on a PE after the barrier fired. Check each such way against the programmer rules first: an insertion between AtSync and ResumeFromSync is forbidden by rule M13 (`doc/internals/feature-combinations.md`), so the verifier downgraded that case (3a).
- Three facts settled "is a transient count visible": the increment and the correction are in one handler; every balancer reads the bit from a handler reached by a message or reduction; the database is per PE.

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
(Taken from the verifier's report; the ordering hand-back had no notes.)
- For "a checkpoint can be written during a balancer step", list each hold the write waits on and the entry that sets it: `CkSyncBarrier::stepInFlight()` (`startedAtSync`, set only in `checkBarrier`, cksyncbarrier.C:220), `CkLocMgr::lbStepHolds()` (counts `lbStepPending`, set at the AtSync join on the element's PE before `AtLocalBarrier`, in manual mode too; cklocation.C:2456, :2460, :4999-5008), and the migration counters (ckcheckpoint.C:262-284, :368-379). This settled one of F3's two untraced links (`lbStepPending` does hold the write in manual mode). The open case is the shape that sets none of them: a `CkStartLB` step that no element joined.
- For a `+balancer A +balancer B` list across a restart, write the balancer of each step for the uninterrupted run and for the restarted run side by side. `currentLBIndex` is not pupped and `LBManager::init` sets it to 0, while `mystep` is pupped. The restart's `+LBDebug 1` line `[<name>] Load balancing step N starting` shows both the step number and the balancer; it settled the dispute with simplify over whether a step ran before the checkpoint (F1 was right).

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- `grep -n "_thread_provided\|Cmi_smp_mode_setting"` over `src/arch/mpi/*.C` and `machine-common-core.C` separates paths that depend on the provided MPI level (only `LrtsAbort`) from paths that depend on the SMP mode (all send, receive, one-sided and drain paths).
- The MPI layer's communicator is a dup (`charmComm`), so application traffic on `MPI_COMM_WORLD` cannot match the runtime's receives.

From reconverse#428 + charm#4626 (a poll source in the scheduler, 2026-12-23):
- "Replaces a timer by a polled source": compare what the timer was guaranteed (`CsdPeriodic` on every iteration) with the condition under which the new slot is reached (`!workDone` after the urgent, thread and node queues). Each exemption written for `CsdSchedQueue` (the `node_queue_max` streak) is a place the new source may lack.
- For a new hook of a binding, list the state it reads and the first hook that writes that state, then ask whether the new hook can run earlier.

From reconverse#428 + charm#4626, second round (2026-12-23):
- For a new depth counter or "active" flag in a scheduler loop, grep `longjmp` (rescale) and `CthStandinCode` first: each leaves a loop, or parks one for good, without passing the decrement. State that every iteration sets again needs no cleanup.
- For a claim "never entered while X is on the stack", list every `CsdScheduler(-1)` caller and the place each can be reached from; the start function runs before any loop.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- For an API that names its object by a lookup key, tabulate per object kind when the lookup succeeds: constructor, entry, pack, unpack at arrival and at restart, destructor on each deletion path. `CkArray::deleteElt` erases the map entry before `delete`; `~Chare` clears its table last.
- For a C wrapper over a class whose rules say "check X before Y", compare the wrapper's function list with the class's public methods: a missing accessor (`ready`, `whenReady`) is a race the binding cannot avoid.
- Word a "delete object" rule in terms of messages handled, not sent.

From message mode S1 (+region_messages, 2026-12-24):
- When a new transport replaces a lower layer that had its own wait (Converse's destroy waits for notices), list each wait the lower layer gave and name the statement that gives it now; the Charm-side count was a backup in direct mode and is the only wait in message mode.
- For a check added on one side of a request/reply pair (owner incarnation), look for the same check on the other side; a per-record token that restarts at 1 is the sign.
- For a "drop if the home knows it deleted" policy, read the predicate's own comment for its stated exception and ask what the new policy does there: an abort can become a silent loss.
- For two destroys in one handler, order them both ways and follow a message in flight through each guard between the calls.

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn 0fa22a56a, later #4627, 2026-12-23):
- For a check built from per-edge flow accumulators, write each accumulator as (net before the last round) + (own last-round send) - (peer's last-round send) and substitute it into the new formula. That showed the extra last-round term in `recvLoad` in a few lines; the verifier made it the reason to split the between-process check out of the PR.
- For "is the sender's view equal to the receiver's", establish three facts first: both ends stop at the same round (the verdict comes down one tree); the per-edge accumulator is exactly antisymmetric (one of the two per-round terms is always 0.0, so even floating point is exact); and which side's planned outflow each view assumes will happen.
- For a new threshold `x >= a - b` in a balancer, ask whether `a` and `b` are the same real quantity summed in different orders on different processes, and whether any sum runs in arrival order (`+=` inside a counted `when` loop). Exact ties come from synthetic test loads, not measured ones.
- A lazy-deletion heap is settled by one check: every statement that changes an element's key is followed, in the same iteration, by a push of that element's current key. The check misses keys that compare unequal to themselves: with a NaN load `least.top() != slot(c)` is always true, the skip loop pops the heap empty, and `top()` on an empty `priority_queue` is undefined. The fix compares a per-entry version number instead of the key.

From charm#4609 round 2 (synchronized resume by default, c5706be03, 2026-12-24):
- For a change of default, the review is the old opt-in flag's path applied to every program. List each way an ordered move is deferred (`nextPe`, holds, the `+LBAsync` post, the GPU safe point), who releases it, and whether the release needs a ResumeFromSync. `orderedMoveWaiting` (`cklocrec.h:197`) shows which deferrals keep the step from the element.
- `grep -n "contribute" src/ck-ldb/*.C`, then each PE's contribution sequence for one step, settles reduction pairing for a balancer family in a few minutes.
- The DistBaseLB move ledger records asynchronous (`AtSync(0)`) moves too; CentralLB does not count them. The same program shape therefore behaves differently per family under a synchronized resume.
- Verifier correction: a blocking `AtSync()` reopens the migration window itself (`cklocation.C:2439, 2488`), so the CentralLB/TreeLB hang needs `ReadyMigrate(false)` called after AtSync returns. Read the join function before writing the scenario.

From charm#4609 round 3 (4deeedb1f, 2026-12-24):
- Per-PE arm/clear flags: ask "can this PE begin step s+1 before its own resume of s?". `CkSyncBarrier::startedAtSync`, reset only in `resumeClients`, settles it for PEs with and without elements.
- Process-wide atomics in a one-process test ("started == landed at resume"): besides the reduction's happens-before, list which arrival kinds the end-of-step count covers (`waitBarrier` against `future_migrates`), and whether the next step waits for every resume.
- "Element X joins last" tests: check that X's insert is ordered against the chain that reaches the other elements' AtSync. Separate `insert(idx, pe)` calls are separate group messages (`ckarray.C:866`). This was the late_target handshake finding.
- On reconverse `CsdPeriodic()` is called only in the scheduler loops (`git grep CsdPeriodic` at the pin), so no `CcdPERIODIC_*` callback runs inside progress.

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2 68109b28f, later draft #4643, 2026-12-24):
- For "the result varies from run to run", first count the neighbours per root in the varying row. With 2 processes every per-neighbour arrival order is fixed, so the source is elsewhere: LBDatabase reuses freed slots last in, first out (`objsEmptyHead`), and that `objData` order feeds index-order tie-breaks. This corrected the author's "token arrival order" explanation.
- To explain a shift in a distribution caused by an added exchange, write a per-process timeline in units of one-way latency for base and head. It showed which process sends `ReceiveOrders` first reversing.
- A worktree's `contrib/reconverse` may be empty: read the pin with `git ls-tree <sha> contrib/reconverse`, then `git -C ~/software/recharm/charm/contrib/reconverse show <pin>:<file>`.

Round 2 (c049eec17, the final loads carried on the rounds' `ReceiveLoadInfo`):
- For an exchange folded into an existing reference space, write per root the set of references sent and taken per neighbour per step (here 0..R both ways). Then name the one message of step s+1 that must come before reference 0 is reused (`stepDown[stepNo]`) and what it waits on (every root's `stepUp`).
- For "send the next round's data before the verdict", check that nothing between the new and old send points changes the value, and that the unconditional send in the last round has a matching receive on both exits (converged and round cap).
- Buffering depth: find the neighbour's first `when` that needs a message this root has not sent yet; it bounds how far ahead the neighbour can run.
- (message mode round 2) For a per-key balance that a teardown erases, list every sender of a report for that key and mark which ones the teardown waits for; an unsolicited report nobody waits for can arrive after the erase and recreate the key with only its negative half. When a fix replaces cumulative totals with per-key balances, replay the previous round's accepted late-message cases against the new arithmetic.
- (message mode round 3) For a fix limited by a mode test, read the fix's own comment for reasons that do not mention the mode and replay the defect with the mode off; here it was a base defect half-fixed.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, position and SFC-key slots claimed on demand, dump format 5; round 1 at bb963b6c4, round 2 at 9ac731811, 2026-12-24):
- When a struct member changes from a value to a non-owning pointer (`LDObjData::userData`), list each holder, the handler that fills it and the handler that reads or packs it. If they differ, list what can free the target in between (`UnregisterObj` on destroy or migrate-out). In CentralLB the counts reduction (`grep -n USE_REDUCTION CentralLB.C`) sits between `BuildStatsMsg`, which stored the pointers, and `SendStats`, which packs them; an `AtSync(0)` or non-AtSync element destroyed or moved in that window is legal (`LBDatabase.C:388-396`, rules M62/M87). The `CMK_MEM_CHECKPOINT` (syncft) build has no reduction there: check it as a separate mode.
- For the same invariant, grep whole-vector assignments (`objData = `, `.assign`, `.insert`) as well as element copies and the filling function's callers. The `+LBPredictor` copies (`CentralPredictor.C:216, 272`) kept the pointers after `statsData->clear()` freed the targets.
- A "claim once" guard must have the storage class of the state it guards. The manual's sample `static int myIdx = -1; // one per PE` is one per SMP process, while the layout is per PE (Ckpv), so only the first PE of each process would claim. Diff the manual's code samples between rounds: a sample rewritten in answer to a finding is new code.
- Per-PE state set in a group constructor: at a disk restart groups are rebuilt through their migration constructors (`CkPupGroupData`) and Ckpv values are not saved, so a claim made only in the normal constructor is lost.
- For a one-way state change (a freeze) added to an unpack routine, list every caller that unpacks the type (`grep -n "\.pup(p"` on it), including the group's own pup at restart, and replay the restore loop (`ckcheckpoint.C:697-722`: per group in id order, migration constructor, then pup, then the next group). A pending stats message restored in `CentralLB::pup` froze the layout before later groups' migration constructors claimed.
- For "can a statistics message arrive before a startup claim", place the claim against `_initDone` on PE 0 and on the other PEs: ordinary group messages are buffered until `_initDone`, and `CkRestartMain` runs on every PE before its scheduler. For lazily claimed state, also list the API calls that do nothing while nothing is claimed and which of them can legally run earlier.
- Check whether a message is marshalled before reasoning about pointers that cross PEs: `CkMarshalledCLBStatsMessage` is packed even from PE 0 to PE 0.
- A vector of holders whose inner buffers are pointed into needs a noexcept move constructor: otherwise vector growth copies the holders and the pointers into the old buffers dangle. `static_assert(std::is_nothrow_move_constructible<T>::value)` keeps it so.
- `git grep "public CBase_<Base>"` shows whether a base balancer has an in-tree subclass (grep the out-of-tree clones too). `grep -n -i survivor src/ck-core/init.C` shows what a rescale pass repeats (the survivor pass skips `_loadbalancerInit`, init.C:1437).

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- For a process-wide value written once at startup: find the write, then `git grep "std::thread|pthread_create|_beginthreadex"` to place every thread creation against it. Reconverse has only `CmiStartThreads` and no comm thread.
- "Is a cross-process comparison of timer values now invalid": write each value as (now on host i) minus (start on host i) for base and head. If both subtract a start taken on the same host clock at the same program point, comparability cannot change; only accessors returning the unsubtracted value change meaning.
- `ConverseInitSurvivor` returns at the top of `ConverseInit`, so nothing below runs again in a rescale pass; `converseResumePe` lists what is reset.
- 2026-12-25 (reconverse #437): for a change agreed with an outside process, find the last collective before the change and check that the outside commit comes before it; otherwise a refusal is known to one process while the others have already changed.

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
- For a hold released by an acknowledgement, list every site that can free the request message, in every layer: the feature's own drops, the array layer's `ifDeleted` hook, and ck.C's `_lookupGroupAndBufferIfNotThere`, which frees a message for a destroyed group or array with no hook. A hook registered with `CkRegisterIfDeleted` covers a deleted element only while its array manager exists on the PE the message reaches.
- For "the barrier is held, so the step waits", list the ways a step starts without `checkBarrier`: `AtLocalBarrier`'s manual branch (`useBarrier` false) with `CkStartLB` and the `AddStartLBFn` functions, `+LBPeriod`'s timer, and `InvokeLB` with no balancer. `grep -n "AddStartLBFn\|useBarrier\|periodicLB" src/ck-ldb/*.C` finds them.
- Addition to the charm#4609 default-tree note, for "the decision needs every PE": besides TreeLB's within-process steps, `CentralLB::InvokeLB` resumes each PE alone when `QueryBalanceNow` is false.
- When a mode's early `continue` skips a block of refusals (`msgOwner(po)` in `CkPersistentBeforeMigrate`), read each abort in the skipped block and ask whether the new mode still needs it.
- For a per-object counter that gates replies to several peers (`stepDue`), ask whether one peer that never answers blocks the replies to the others.
- TLC is the wrong tool when the open question is which messages can be lost: that is a property of the surrounding layers, and a model of the feature's own message types would assume the answer. If the protocol has no cycle by inspection (the acknowledgement path waits on message handling only), enumerate the free sites instead (about ten tool calls here).

### 2026-12-25, reconverse#185 (neighborhood seed balancer, 8fc4941..8a48b6f)
- For a load protocol in which the sender adjusts its own record of a neighbor, write three numbers per pair: the true load, the value the neighbor last reported, and the sender's record. Ask which events change the third without the second. A "changed since last report" test cannot see that gap.
- For a new scheduler source, grep every predicate that means "this PE has local work" (`QueueEmpty(CpvAccess(CsdSchedQueue))`, `QueueTopPriority`), and check whether the source's take function is also the only caller of its maintenance work: then starvation stops that too.
- `_processBufferedMsgs` (init.C) re-enqueues buffered `CK_PE_ANY` creations with `CLD_ANYWHERE`; that settles a seed that arrives before `_initDone`.
- For a slot table, print the table and count who is served from each of the 64 start slots; when a slot's index moves, check every loop that restarts its counter at 0. A handler with its own alternation state (`t_sourceRan`) needs a simulation: slot counts gave 54 to 9, the simulation 2800 to 3600 (reconverse#433).
- For 'iterate by index because a callee may rebuild the list', write the list before and after and step the index: a removal at or before `i` skips one entry. Then ask what the caller concludes from a pass that found nothing.

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- For a change that alters a tree's shape, write each completion condition per entry as the set of members that must arrive through the same path (lcount/ccount against gcount), then ask how that set grows with depth.
- Before rating a depth hazard, check which generation of tree already had the shape: the initial trees were always deep.
- For "does the test reach it", read where the test takes its cookie and how many multicasts each round leaves outstanding.
- In the first ssh call, run `sbatch --test-only` for the debug, shared and wholenode partitions, to decide early between a static review and a run.

### 2026-12-25, charm#4653, section commits (rescale)
- For "A sends state to B ahead of an event that may not happen", list every end of the event (carried out, postponed, refused, superseded, test-only no-op) and ask who clears B's copy at each.
- If the receiver is chosen by `index % count-of-available`, ask whether the next attempt chooses the same one. The guard of the unpack loop must be "I am the sender's receiver for this step", not only "the sender left".
- For a map filled by unpacking, ask what a second arrival with the same key does.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- For a checkpoint of per-PE tables that messages keep in agreement, list the messages that update one PE's table from another's (here `FillVidMsg` and `DeleteVidMsg` to the home) and ask which counter the write waits on for each (`CountMigrations` covers array migrations and balancer steps only). Then replay the restart with each such message lost: what each side's table says, and which abort or loop the first later event reaches.
- For a "write the file only if non-empty" condition, ask whether the container can return to empty (base's vectors could not) and whether the reader distinguishes "no file" from "old file".
- For a test assertion on a counter of forwards or repairs, write the two paths to the PE whose state decides the next step (the direct notice, and the reply through a third PE) and check that one is causally after the other. If not, put quiescence between the first use and the counted uses.
- For a restore loop that builds objects one at a time, ask what a send from a constructor or pup finds for an object later in the loop, and compare with the base's lookup (queue and deliver, against a table lookup at send time).

- 2026-12-25, reconverse efa-put-delivery: "does the completion come after delivery" has three steps: LCI set_protocol (communicate.cpp), the backend post's flags, then the provider's handling of each flag. Name the branch: efa's device-write branch and shm's gdrcopy branch return before the FI_DELIVERY_COMPLETE test. When a completion moves later, list what callers do right after the call (destroy, deregister, exit), then compare message order before and after. That is how "small persistent send then destroy loses its notice" was found. libfabric sources are at ~/software/libfabric; fi_cq(3) "Target completion semantics" states the guarantee.

### 2026-12-25, reconverse#185 later round (seed balancer)
- For a load-report protocol, after the crossing cases also check the same-sender reorder: two reports from one PE applied in reverse. A rule "becoming empty is reported at once" makes this the stuck case, since the empty PE has nothing more to report.
- For a rescale hook that resets paired records on both ends, list the message kinds that can be queued at the rescale point and apply each one after the reset.
- For two branches that both touch the slot table, count conflicts with `git merge-tree`, then ask whether any function rebuilds the table at run time: a slot added only in the init function is lost at the first rebuild.
- In the randomized scheduler, "one message per shared source per iteration" moves messages into the pool whether or not they run, so a load signal read from that source reads 0.

### 2026-12-26, charm#4674 round 2
- For a fix of the form "the write waits for message X in flight", list the user-visible messages whose handling sends X and ask whether one of them can be in flight while X's counter reads balanced. Start the count where the obligation starts (the id reservation), not where the runtime message is sent.
- For a start/finish counter that gets a new, frequent source, re-read the settle condition as a rate condition: no start during one count round. Then read the warning printed while it waits.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- For a remedy of the form "send it to the authority (the home)", ask what happens when the sender shares the authority's state (same process, same table) and when the sender is the authority (a send to `CkMyPe()`). Both were the gap here.
- For a rule that protects a shared entry at one PE (life check at the home), list every PE of the process that handles the same message type (`updateLocation(idx, e)` reaches non-home PEs through `requestLocation(idx)`, `requestLocationAtHome` and the global broadcast) and whether each applies the check.
- When a change turns a hold into a forward, check QD: a held array message is already counted as processed (`ck->process()` precedes `deliver`), a re-sent one is not, so a silent hold becomes a hang at `CkStartQD`.
- Compare the model's saturating counters with the width of the code's field (`unsigned char array_hops`).
- To compare a model action with the code, evaluate the action's destination expression for p = Home separately; the model's `dest = p` hold and the code's send to `homePe` differ only there.
- For a guard built on "own write names this PE" (`isHereOrLanding`), list the arrivals that leave no own write at the destination: every landing from another process. That is the uncovered half (A).
- For a new retry-by-self-send, look for an existing deferral list in the same file (`deferInsertion` / `resumeDeferredInsertions`) and name the statement at the awaited event that could run it.
- For a "pending" set erased inside a notify call, list each early return above that call in every caller (`homeNoteLocation` stale return), and each other caller that reaches the erase for a different life.
- For a once-per-move flag on a record, list every constructor of the record (insertion, landing, `restore`, `resume` with `notify` false) and what the default means in each; read the checkpoint macros (`STREAMING_INFORMHOME`) for the real `notify` value.
- For a dedupe map keyed by (id, epoch), ask whether the epoch restarts (re-creation at 0) and whether the request it suppresses can have been dropped by the receiver.
- `scheduler_registered.cpp` at the pin (e1eeada): urgent and thread queues every loop, then a rotating slot table (thread 16, node 1, priority queue 16, progress `backend_poll_freq`). A self-sent Charm message cannot starve a same-process Converse message or the network poll.

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- For a refusal or check that reads a per-step flag (lbStepPending) inside a function that re-runs after each deferral (emigrate -> CkPersistentBeforeMigrate), list every deferral (holds, nextPe, the +LBAsync post) and ask whether the event that clears the flag (the resume) can come between the first and a later evaluation. orderedMoveWaiting() being false for lbOrderedAsync is the line that lets the resume through.
- When a new refusal's first line is copied from an existing predicate (migratesAtSyncStep's `lbAsync() || !isLBOrdered...`), re-read each disjunct for the new purpose: there it means "not a blocking step"; here it turned the refusal off under +LBAsync.
- When a copy "at the call" becomes a copy "at a completion", list what the caller could legally do right after the call on the base (delete the element, reuse the buffer with no .done), and grep the element-deleted hook for the new in-flight counter (msgCopies absent from CkPersistentElementDeleted while msgGets is handled).
- For a completion that looks its record up by incarnation, check maybeFree's conditions for the new counter and what a re-created record with the same incarnation receives.
- For a new hold that replaces "messages follow the element", ask the 2026-12-14 C5 question again (can arrivals keep the count above zero), including the posted-resume window where a new arrival re-raises the hold.
- For a gate test "one more pass of the scheduler, then open": write the two messages (the Converse reply and the Charm message behind it) and check whether the final check distinguishes the two orders.
- Three greps settled reentrancy quickly: thread_local in conv-region-device*.cpp, every onComplete( registrant, every caller of ops->poll().

### 2026-12-26, S1b round 2 (device regions under +region_messages; delta 9162d4bde..b9518096e)
- For a decision moved from "read at departure" to "recorded at order", list which other predicates on the same path are still live (migratesAtSyncStep stays live and runs first); trace the pair, not the new field alone.
- For a per-record snapshot written at an event, list the records that do not exist at that event (first region made after the order, a bound partner's first record) and read the fallback for them.
- For a snapshot named after a later moment (orderAtSafePoint), list every site that parks the move after the snapshot.
- For a new abort guarded by "whole array gone", re-read the single-element branch above it for the entries it skips (ownerInc == self.inc): the self-origin is uncovered.
- A unique-per-creation incarnation (nextInc++) settles "does a completion hit a re-created record" in one grep of `inc =`.

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- For a name or key built from environment variables with "first one set wins": list, for each variable, which
  ancestor sets it and whether two concurrent launches can share that ancestor. A variable set by an OUTER ancestor
  (the interactive step's SLURM_STEP_ID) that wins over the innermost launcher's id makes concurrent inner launches
  collide. Concatenating all set ids is safe when each is set by a common ancestor or by the launcher for all children.
- For "every process must compute the same X before create/open": read the open call's flags. O_CREAT on the opener
  turns a mismatch into a silent wait; check which barrier already guarantees the file exists (here CmiBarrier =
  node barrier + comm_backend::barrier + node barrier, convcore.cpp:1911), then O_CREAT is removable.
- To state the effect of two jobs sharing a segment name, trace inode by inode: who mapped the file before the remove
  (keeps the old inode), who opened after (gets the new one), and which table (the opened[] matrix) each side reads.
  This gave a wrong-data case, not only the hang.
- Per-device pools: confirm the pool index and the lock are derived from the same per-PE value (my_device_id) at every
  caller; three greps (reclaim callers, findFreeIpcEvent caller, device_map users) settled it.
- lcrun's source is readable on the Mac in any reconverse build dir: <build>/_deps/lci-src/lcrun.
- When IPC handles are opened by rank 0 only, ask which device was current there and which PE later records/queries
  each event (affinity question; handed to the GPU run).

### 2026-12-26, seed-local-first (process-first seed balancer, own change before its PR)

- For a reported value that is a function of records and not only of own state, list every writer of each input and check that each ends in the "recheck" flag. The writer inside the check itself is cleared only if the same call always changes state afterwards.
- For "can a dependent report cascade", write which records enter the reported value. If a neighbor's report never changes what is reported back to it, the cascade depth is 1.

### 2026-12-26, charm#4656 round 6 (merge of next with #4648, and a72e7a1f1; head db934082e)
- For a flag that refuses calls "during arrival", list the delivery routes that consult the arrival buffer (grep bufferedActiveRgetMsgs: ck.C _processArrayEltMsg and two broadcast sites in ckarray.C) against those that do not (CkDeliver_inline in CkArray::sendMsg, generated ckLocal() for [inline], whole-array destruction): the second list reaches the refusal without the user's pup.
- For a merge that widens a guarded loop (if (mode) loop -> loop), compare body and position against both parents (git show --cc); if the mode's path is statement-identical, the review reduces to the other parent's change plus any new check.
- For a device-ops callback added on a send path, three reads settle it: the implementation body (poll or lock?), grep g_mockLock for locks held across callbacks, and the same call's existing callers in reconverse.
- Read a worktree's contrib/reconverse pin files by copying them out with git show "${PIN}:path" to scratch first.

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- For a fix of the form "defer X while key K is in a map, retry where K is erased": find the statement that erases K and list everything the same function does after it; user code after the erase is unprotected, and any member read after that code is the reentrancy exposure.
- For "the manager outlives every operation it issued": list every caller of the element-level delete (git grep "ckDestroy()" -- src) and mark which arrive as array messages (buffered) vs direct calls or Converse messages (not buffered).
- For "is the deferred action covered by quiescence": find the QdProcess of the counted operation and what travels between it and the deferred action (an uncounted CmiSyncSend); state whether the order rests on a count or on queue order.
- "As if the message had come later" reduces most of the review to the base: check (a) side effects before the early return, (b) every end of the wait, (c) what the retry's new call site changes.

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a fix that adds a release at deletion: list who performs the re-check (turnOn -> checkBarrier) at the end of the protocol per balancer family (grep RegisteringObjects src/ck-ldb/*.C: CentralLB and DistBaseLB hold an anonymous registration released after the resume; TreeLB holds none); a release moved earlier than the resume removes TreeLB's only re-check.
- CkSyncBarrier::kick records curKickEpoch before its startedAtSync return; resumeClients never calls checkBarrier: any path where the last registration is released while startedAtSync is set loses a recorded kick on a PE with no clients.
- For a turnOn() added in a destructor: check the object's own receivers are removed before the call, and that the group-table slot is cleared only in ~IrrGroup.
- Print a separator between files in multi-file sed -n output.

### 2026-12-26, fix for charm#4687, round 2 (held arrival report for zero-copy pup arrivals; direct-call aborts)
- For "the balancer cannot order X while Y is held": split arrivals by the kind the hold reports (waited, asynchronous, uncounted) and for each name the statement that stops the next step on that PE; a kind with none is the gap; then list step starts that bypass the gate (periodicLB, StartLB).
- For a new abort described as "direct call only": list every caller up to its roots and mark messages (buffered) vs runtime calls (recvMigrate, takeDeferredMove, checkBufferedMigration, resumeDeferredMigration).
- For a guard added after one user-code call site, list every user-code call in that function and the member reads after each; check the wait predicate's exemptions against what that user code may legally do (delete or migrate itself).
- Source mark vs destination behaviour: write both predicates side by side and ask on which PE each is evaluated.
- _processArrayEltMsg buffers a message for a pending id before ck->process(), so it stays uncounted-as-processed for QD until delivered.

### 2026-12-26, own fix before its PR: reconverse seed-count-messages (waiting messages count as load)
- For a value sampled in a scheduler source's take function, write for each scheduler what it can be there: old (only with an empty queue, so always 0), randomized (what the last handler enqueued), registered (about every 9th short message; 7 of 64 table positions reach the seeds before the queue).

### 2026-12-26, charm#4684 round 2, independent later round by the recharm session (head 1a63d3917f)
- For a per-record flag that a notice carries, list every constructor of the record (createLocal on landing, restore) and grep the flag for pup and in the migrate message's fields. A flag set at creation and read at death is lost by any move in between.
- When an abort becomes a hold, check whether the held message is already counted as processed for QD (silent loss) and whether a print-only timer exists nearby to copy.
- For a set that gates a hold and is erased at the start of a retry, read the retry's early returns (!alive, a listener returning false, re-hold, forward) against the flush on its last line.

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- For a fix that adds an unconditional check at a site, ask at which callers the gate (on) is already true before the code that used to open it (the early release; steps not started by the barrier: CkStartLB); compare the fire position with the base's fire position in each caller.
- on == (omsRegistering == 0) follows from three writers plus a grep showing LocalBarrierOn/Off have no callers; that settles every claim that a balancer's hold keeps the check off.
- kick returns before propagateKick while startedAtSync: a PE in a step breaks the kick chain until it fires; 3-process 1-PE rows put the held PE mid-chain; one-process rows don't (rank 0 kicks all ranks directly).
- List which balancers resume inline and which by a message to their own PE (grep "thisProxy *\[CkMyPe()\]\.\(ResumeClients\|resumeClients\)" src/ck-ldb/*.C): only message resumes leave a window.

### 2026-12-26, charm#4684 round 3, independent later round by the recharm session (head fe0402b681)
- For "can this abort fire with no event coming": list the writers of the exact table value the predicate tests, then read each writer's function for every return between the write and the send.
- When a hold is removed for one message kind, re-ask the earlier rounds' "only if the hold stays" items for the kind that keeps it (ZC-WINDOW survived for the [createhere] message).
- A release done as a queued self-send inside createLocal runs before any tail that returns early (ZC); check which buffer catches it: bufferedActiveRgetMsgs catches only messages whose target object exists.
- For a flag passed as a default argument, grep every re-entry of the function (resumeDeferredInsertions).

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- For "a shared record sent by whoever takes the count to 0": list every statement after the decrement in the completion function and in each caller up the chain (CommRgetLocalHandler, putDataHandler, CkRdmaDirectAckHandler); mark which use the record and which only the per-operation info.
- For "send the original instead of a copy": read the same-process branch of CmiSyncSendAndFreeNoPersistent for anything after the push, and check the own-queue branch is taken only by the owning thread.
- To find inline completions of CmiIssueRget on reconverse, read its first branch: same node, or len == 0 without copy-based mode; for zero-copy pup only the zero-length case applies.
- For one-ack-per-get, walk each transport and check where opMode is rewritten, so the Charm++ completion cannot run twice.
- For a decrement that replaces a lock, ask what besides the record it must publish (here the landed buffer bytes, so acq_rel).
- zsh: git show $PIN:src/... applies the :s modifier; write "${PIN}:path".

### 2026-12-26, charm#4684 round 4, independent later round by the recharm session (head 5a5cbe1689)
- For "approve once" protocols: prove closure by induction over approvals (each ends at U or N), then look for the base case made outside the protocol (explicit insert, sibling-record creation, an update with life 0).
- For a re-request sent as a self-message: compare the waiter test at the send with the tests at the handler.
- For "table empty but alive": list the erasers of the shared entry and whether each is followed by a reinstall or a notice.

### 2026-12-26, charm#4698, independent first round by the recharm session (head 9d584324da)
- For a counter with a per-object flag plus anonymous holders, tabulate per balancer family who holds a count at each point of a step (location managers via begin/end receivers; CentralLB and DistBaseLB anonymously; TreeLB and HybridBaseLB none). The family with no own hold is the only one where a release can reach 0 inside a step.
- For "can this destructor run inside an iteration", grep the callers of the delete (deleteManager, CkDeleteChares) before reading the iterating loops.

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For a "skip the destroyed entry" fix in a per-PE loop that packs or counts: find the statement that resets the per-PE "since checkpoint" counters and check it is in the same handler as the pack; then a destroy on that PE is either before (skipped) or after (counted), and a mixed cross-PE order reduces to the existing refusal.
- For a test that orders a broadcast before a check by quiescence and asserts on PE 0 only: ask what a PE that has not handled the broadcast would do later in the same test.
- "Ids reused": grep the counter (_numGroups) for every writer; for "NULL means destroyed", check that the id table is appended only after the object pointer is set (CkCreateLocalGroup).
- A NULL-skip fix leaves unguarded lookups by packed id (recoverAll): list which earlier check keeps a destroyed id out of the packed data on each path.

### 2026-12-27, reconverse seed balancer, statuses on a timer (own change, for #185)
- For "report on a timer plus immediate exceptions": list each early return between the load change and the send, then ask what the caller does next. Here it starts a seed, so the next check is one entry method away, not one period.
- For a stale record, compute what its holder decides with it. An overestimate of PE Q made neighbor N keep its seeds from third PEs; looking only at whether Q is served missed that.
- When all PEs act on the same clock boundary, values derived from neighbors' reports are computed just before those reports arrive: one extra period of lag.

### 2026-12-27, charm#4657, independent first round by the recharm session (head 392187cd49)
- For a flag moved from an initnode to a group constructor, three places settle the ordering: where option parsing writes the same variable (_loadbalancerInit), the last barrier of _initDone, and the restore order in CkRestartMain.
- For a startup print moved into a mainchare's normal constructor, check the mainchare's migration constructor: CkPupMainChareData uses it at restart, so the print is lost.

### 2026-12-27, #4687 r7 (rule version, branch zc-pup-destroy at 3f96347ffe; own fix before its PR)
- For a rule whose protection is "the element cannot rejoin until its parked resume", ask which elements have no resume at all (usesAtSync false, unbound): steps migrate them and nothing parks for them. Then check whether the balancer's order is a message or a direct call (CkLocRec::migrateMe is direct; only the ArrayElement migrateMe macro sends ckEmigrateCounted).
- For "flag X is set only while key K is in map M" used as an early-out, list the writers of X between the clearing walk and the erase of K, including the callees the walk itself runs.
- grep pup_buffer under src/libs and src/conv-core before clearing AMPI: Isomalloc uses it, so every AMPI rank is in scope of a zero-copy pup rule.
- An abort whose predicate reads a flag set by a message (ResumeClients) and a set changed by a completion (gets) is order-dependent by construction; write both orders and name the one the tests pin.

- 2026-12-27 (charm#4710): compare an abort's predicate with the defect's. Erasing a std::list node other than the one the loop stands on is safe, so "any removal while the loop runs" refuses programs that worked; a per-object count is the exact predicate. Check binding dispatch (charm4py sends resumeFromSync as a message; Charm.jl runs its hook inline) before saying binding code runs inside a runtime loop.

### 2026-12-27, charm#4688, independent first round by the recharm session (head 36bdb7f1b8)
- For a create-then-attach protocol, write each path's sequence of barrier calls and place the create relative to the first node barrier inside CmiBarrier; that settles "attach before size" without a run.
- For an abort that replaces a wait, list every remover of the named file (remove, shm_unlink) across launches, not only across the processes of one launch.

### 2026-12-27, reduced rescale port for 9.0 (rescale session, static)
- For a port, compare the two patches, not the two trees: per file, diff the sorted changed lines of the original and of the port. This cut 2,800 lines to about 250.
- `git merge-base --is-ancestor <commit> <original head>` for each recent base commit shows which ones earlier rounds never saw. For each that changes a rule, grep the port for places that state the old rule (a loop over _groupIDTable without a NULL-object test).

### charm#4656 independent round 1 (2026-12-28)
- For a balance kept per (origin, target), write the three event orders (apply/report, report/apply, report after erase) against each lifetime state of the region and counter (Live, Destroying, convPending, erased).
- For any reply addressed by a stored PE and epoch, ask who refreshes them in the new mode.
- For "the origin replies 0 for a key it has not registered", ask what a copy arriving later does in each mode.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- For a credit reconciliation of the form "flag + count of listed items after seq S", look for a reply that reports the flag for an item it does not name (free=0 with taken_seq below the occupant): that is the only way an item is debited twice. For each writer of the flag (busy), note which variable carries the item's seq and whether pup keeps it.
- When a fix carries a list that was cleared before, look for cases where the clearing made a wrong reply come out right; the fix exposes them.
- Zero-byte payloads: every `bytes > 0` or `landed_unseen > 0` test used to mean "a put is there" is a candidate.
- `git status --short` in the worktree shows changes the head commit lacks (uncommitted doc edits here).

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- A deletion-only PR: grep the head for each removed identifier and for the names its macros declare; no remaining reference and no instantiation means no ordering change. Check `git rev-parse HEAD` in the worktree before trusting the grep.

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- For a commit made through a third party (a coordinator), compare what the committer validates after the reply with what the third party has already sent to others.
- For an abort triggered by a socket timeout, ask when the peer sees the close: at process exit, not at the abort call.
- For "is X in progress across a point", list waits that hold no message and no reduction (a CcdCallFnAfter re-poll), which the vote cannot see; then check the object on a PE that joins (only what its pup carries).
- 2026-12-28 (miss, charm#4726, two ordering rounds): Ritvik found (review 12-28 19:26Z) that attach() takes no migration hold, so an element can attach, migrate, and attach or put again before the first resolve request is answered. The older request, handled last, makes a copy that has left current, so a later put hangs or corrupts data. It is deterministic: the older request waits at the receiver's previous PE and is forwarded late. Step that would have found it: for every request whose reply updates "current" state, ask whether two requests from one sender can be outstanding, through an operation that takes no hold, and what happens if they are answered out of order. Also list which operations take a migration hold and which do not.

## 2026-12-28 charm#4717 round 3 (P76 checkpoint-at-step check)
- For an "X in progress" flag: find the message that clears it and the message that tells the user X is done. If they are two messages sent from one handler toward different targets (barrier contribution vs a node-queue FinishedCheckpoint), the user's next action can precede the clear. The fix that gives a causal order is a direct call that clears before the contribution, not a swap of two sends.
- For an abort check at a vote: for each state of the checked protocol (broadcast in flight, reduction in flight, timer re-poll, writing, callback in flight), name which value sees it (the flag, the QD counts, the reduction counts). A state none sees is the escape.
- For "skipped when expired" written as `pending.seq != seq`: list every writer of pending.seq (expiry, supersession, refusal) and check each skip also means no action at this step.
- Check Anvil with `sbatch --test-only` before preparing a job (debug QOS refused at 2 pending jobs; wholenode estimated 10 days out on 12-28).

## 2026-12-28 reconverse#185 round 3
- For a module-private epoch counter compared across PEs, write its value for each way a process enters the job (first start, survivor pass, newcomer via joinJob) at k = 1 and k = 2; k = 1 can match by coincidence. Compare with the runtime counter the join already synchronises (_Cmi_rescalePass via shareState).
- When a PR adds a container that holds work, grep every "are the queues empty" predicate of other protocols on the branch it will be merged with (CmiRescaleNonemptyQueues on main via #441), not only its own base; then read the layer above's vote before calling it a loss (Charm's QD pair caught it).

## Miss, charm#4717 (found by Ritvik 12-29, after rounds 1-3 and the 99a19149e5 check)
- Defect: an element destroyed before a rescale and inserted again after it (hashed ids, array created empty) loses messages. PEs that knew the old id keep the index bound to it; the dead id is in retiredIds only at the OLD home, so after the rescale the new home's handleUnknownByID holds the message forever.
- Step that would have found it: for every per-home table (retiredIds, bindings, pending lists), ask what happens to its entries when the home of an index changes at a rescale, and trace a send that uses an entry the new home never saw. Lifecycles across a rescale (destroy before, insert after) are the shape to enumerate.

### 2026-12-29, rescale in GPU builds

- For "is X visible to the rescale vote", list each `QdCreate`/`QdProcess` pair with the process and the context of each half. Only network completions run inside `ConverseCleanup`; a decrement in a handler or a Ccd callback cannot give a false balance there.
- For the end of a protocol step, ask which acknowledgement its completion does not wait for; that one races with the next broadcast.

## 2026-12-29, charm#4726 round 3 (CkChannel attach() hold)
- For a hold or check keyed on "the running element" (`CkActiveObj`), list the places the manual tells an application to make the call and check each for a `CkCallstackPush`: ckJustMigrated runs from `callMethodWhileHere`, which pushes nothing, so the running object there is the location manager's group (null `myRec`). `CkPostCurrentObject()` returns the element the runtime opened a `CkPersistentScope` for.
- For "request X is covered by operation Y's hold", ask whether Y's end is caused by X's answer (a queued put is issued from the answer: yes) or by another message (a staged put's DONE follows its announce, not the answer: no).
- A test that relies on an urgent message being handled before a normal one holds under scheduler_old.cpp and not under scheduler_randomized.cpp, which drains the urgent queue into the same random pool.
- 2026-12-30 (rescale-map-check): when an index loop over a runtime vector becomes a range-for and the body calls an application virtual, grep for `push_back` on that vector (`CkCreateLocalGroup` for `_groupIDTable`) and ask whether the virtual can reach it.

### 2026-12-30, charm#4745 and #4742
- For a hook that runs on PE 0 between the rescale resets and sendState(), ask of each thing it may send whether its effect is also in the packed state. A group-creation broadcast reaches the joiner twice: in the state and from _buffQ after _initDone; _processBocInitMsg has no duplicate test.
- Trial merge without touching the clone: `GIT_OBJECT_DIRECTORY=<scratch>/obj GIT_ALTERNATE_OBJECT_DIRECTORIES=<clone>/.git/objects git merge-tree --write-tree --name-only A B`.
- For a lock-free check before a locked recheck, list every non-atomic field the check reads and every writer of it across reuse of the same record; "written before the flag" covers only one publication.
- 2026-12-30 (charm#4745): when a pup pass calls application or map code (procNum, homePe) besides packing, ask whether that call changes anything packed EARLIER in the same pass: the sizing pass then changes what the packing pass writes. grep for writes to members in the called function (`dynamicIns[...] = true` in a query) and compute such values before the sizer.

### 2026-12-30, charm#4653 later round
- For "is X counted at the rescale point", list the vote entries first (pointCheck plus reconverse's kQueued and reduction slots), then classify each in-flight thing: array message, Converse message with qdCreate, CmiPushPE, or state with no message. Only the last class needs its own count.
- For a pool or free list, ask what each pooled object recorded at creation (ownerPe) and which check reads it after a renumbering.

### 2026-12-30, charm#4747
- When an [exclusive] entry is replaced by a direct call, read charmxi's generated protocol (xi-Entry.C: trylock, resend, unlock) and check the direct call takes the same __nodelock, that nothing under the lock runs the caller inline, and that no holder sends off-process (progress()).
- For an "in progress" flag, grep every early return that tests it: a request dropped because the flag is still set is a second symptom of a late clear (a hang, not an abort).

## 2026-12-30: a pool emptied at the rescale point (msg-rescale-donepool)
- Write the two events that bound "outside the pool" (doneCounter, doneFired), then for each caller of the first find the quiescence count that precedes the next scheduler return (`grep -n -E 'qdIssued|qdCount\(' src/conv-region.cpp`). reconverse's ConverseCleanup vote loop runs only network completions between rounds, and a completion there only pushes a fire message, so state that only a scheduler-run handler changes is fixed from the rescale point's handler to the jump.

### 2026-12-31, charm#4750
- When a pooled record becomes freeable, grep every dereference of the record pointer in the layer below and classify each as before or after that record's own decrement; only reads after the decrement on a non-owner thread can be a use-after-free.
- List every checkOwner (or similar guard) call a new path adds, not only the one the PR set out to fix (CmiCounterDestroy in direct mode).

### 2026-12-31, charm#4653 round 3
- For a rebuild pass over records that are never freed, ask for each object a record names (array, client, group) whether it can be destroyed while the record stays; grep the pass for ckLocalBranch() without a NULL test.

## 2026-12-31: per-process state extended by each process itself (charm#4674 round 3)
- Write its value for each way a process enters the job (first start, restart, survivor of a rescale, joiner) for two successive events; then list the other statics set at the same event and check that the joiner's state message carries them (this found two that it did not).
- When a routine clears state that an in-flight message indexes, find the caller's guard before building the race: the rescale vote requires equal quiescence counts, so no counted notice is in flight there.

## 2026-12-31 (charm#4674 post-merge; R53)
- For a change that replaces "queue at the sender until ready" (VidBlock) by "self-send and hold at the handler", write where the earlier message sits between the send and the hold (CsdSchedQueue) and which message makes later sends skip the hold (the location notice). Then compare scheduling classes: on reconverse a message whose handler is _charmHandlerIdx runs from the thread queue, which is drained before CsdSchedQueue; a CldEnqueue or self-send goes to CsdSchedQueue.
- After "X overtakes M1", ask which entry can run between X and M1: only messages queued before M1, or of higher priority. That sets the severity.
- For "tell the sender once, then go direct", the inversion needs only a backlog at the forwarder between the first and the next message from the same sender.
- For "a new process takes the job's options except list L", grep each option in L's parse site for CmiRegisterHandler on each side of the flag's branch. A handler-count check catches a count difference but misses an order difference.
- For an argv swap inside ConverseInit, list every saved argv copy (Cmi_argvcopy, Cmi_argv, CmiMyArgv, Cmi_startArgv) and confirm each is taken after the swap.

## 2026-12-31, charm#4726 round 4 (CkChannel)
- For a new abort keyed on two ids being equal, check how the id is made and whether it repeats across a restart (a per-PE counter starting at 0) or across lives, then read the manual's restart instructions against the check. Found: channel ids repeat after +restart, so the prescribed re-exchange hit the new operator= abort.
- For an abort whose rule is "wait until X", ask which query or callback tells the program X. A staged put's done callback precedes its lookup's answer, and no query reports it.
- Work-stealing deque (reconverse#452): list the owner's store of tail and load of head against the thief's loads of head and tail. The owner needs a full fence; the thief needs its two loads in order, free on x86 and a barrier on ARM. For a slot read before the CAS, show that every later writer of that slot makes the CAS fail. Removing the head/tail fence was NOT detected by 120 million stressed tasks on an M-series Mac, so a passing stress run is no evidence for it.
- 2027-01-01 (reconverse#454): on the abort path, list CmiAbort's once-per-process steps (runAbortFlush, runAbortHook, comm_backend::abortAll) and which have the once-and-wait guard. For an atexit-based fix, three orders matter: handlers run newest first; the calling thread's thread_local destructors run before any atexit handler; a second concurrent exit() may continue with older entries (libc-dependent).
- 2027-01-01 (reconverse#454 round 2): for "never freed at teardown" fixes, check the container too: a static vector of non-deleting unique_ptrs still frees its element array. Grep readers of the container separately from readers of element pointers, and classify each as setup-only or steady-state. For a registration moved to the first statement of an abort function, check first whether a fault-signal handler reaches that function.

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- For per-PE state set at a step's start and read at its resume (a flag, a stored callback), ask what a PE that joins by rescale in between holds (`sendState`/`RescaleStateMsg`, `LBManager::rescaleJoined`, group pup) and whether it takes part in the reduction the others make at the resume (`git grep -n contribute -- src/ck-core/ckrescale.C`: joined PEs contribute on the same group).
- For a `CkCallback` stored before a rescale point and used after it, `git grep -n rescaleRenumber -- src` lists every stored callback that is renumbered; one missing from that list is stale when PEs leave. `peField` (ckcallback.C) gives the callback kinds affected.
- lbrescale's default `request()` is a no-op (same PE count, all kept): read what a "rescale row" asks for before counting it as membership coverage; the `shrinks`/`expands` rows change membership.
- For a refusal that reads a per-PE flag another message clears (`on`, cleared by `remoteDoneInserting`), name that message and what orders it before the refusing broadcast; then mark which start methods the manual recommends give that order (quiescence and the same array's reduction do; a group's reduction does not).
- Before concluding that a group's base-class state (`redNo`) is not carried by a `pup` that names only `IrrGroup::pup`, read `recursive_pup_impl<T, true>` in charm++.h: `parent_pup` runs the parent's pup (`Group::pup` -> `CkReductionMgr::pup`) first.
- For a `CkCallback` member pupped unconditionally, find where the stored copy's pointers were allocated (`bcastSection` arrays from the unmarshalled parameter, allocated by `CkCallback::pup` and never freed) before reporting a shallow copy as dangling.
- For "A before B on PE 0 at the rescale point", read `CkRescaleResume` top to bottom and mark the one line that can yield (`none` before `sendState`).
- For a test comment "X, sent before this message, was handled", look for an observation of X in the handler; with none, the row passes without the path.

## 2027-01-01, charm#4783 (MPI interop: an abort after startup through CmiAbort)
- When a PR description credits a step of a function in the submodule (CmiAbort's exit handler that ends the process with abort()), grep the submodule at the pin the PR builds with (`git -C contrib/reconverse show <pin>:<path>`; when the worktree's submodule store lacks the pin, read it from another clone that has it). Here the step existed only in an unmerged PR (reconverse#454): correctness did not depend on it, the claimed benefit did.
- At an interop abort, name where each rank is (the aborting thread, the other PE threads of its process, the other processes in MPI or in the scheduler) and which guard keeps two threads from entering MPI at once (the hook's once-per-process compare-and-swap).

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- When one completion produces both a hold's release and a program callback, write both queue entries (the migration's resume from noteMigrationRelease, the `.done` callback) and ask which is delivered first and on which PE. A `.done` counter is per PE and not a hold cause, so its callback can follow the element to its new PE; `.local` is a hold cause and has no such gap.
- A test's pup comment that carries data "because the callback may run after the migration" points to a rule the manual does not state.
- After a submodule merge, `git diff --stat <old pin> <new pin> -- src/conv-region*` shows whether reentrancy or completion order could have changed under the Charm++ side.
- For an assert at a deferred completion, find the single erase site of the container it reads.

## 2027-01-02, charm#4784 round 3 (quiet steps)
- For a delivery check that lets one message kind through as "the runtime's own", list what the handler does when the receiver is in each migration state (owner, closing, packed, arrived but not reopened) and whether the sender holds anything (a migration hold, a count) until the answer. A passed message that is queued instead of answered, while its sender holds a migration hold, stops a step whose PEs resume together.
- `grep -n 'sendStaged\|sendData(' ckpersistent.C` and `grep -n 'requestResolve()\|ev.kind = ' ckdevicechannel.C` give the complete sender lists for ArrayElement's runtime entries; with them, "can the runtime itself trigger the abort" takes a handful of call sites.
- For a test that hands a held message on "inside the step", note which receiver list the hand-on is registered in: a `CkSyncBarrier` begin receiver runs before any migration, so the row does not cover the forwarded or arrived-but-not-reopened receiver states.
- `CkCallback::rescalePe()` is the creating PE for a chare whose id is still virtual (onPE = -(PE+1)) and a node number for a nodegroup callback; a test `rescalePe() == 0` is not "runs on PE 0".

## Miss (probable), charm#4726 round 4 (request hold in requestResolve, f2128d729a)
- Defect, found by the #4784 round-3 ordering angle (traced at a quiet step, not run): a channel lookup (RESOLVE) from an attach or a first put holds the sender's migration until the answer. If the balancer orders both sender and receiver to migrate and the lookup reaches the receiver's new PE before the receiver reopens, the receiver's copy there (registered by `arriving()`, not the owner) queues the lookup in `waiting`, answered only in `reopen`. With synchronized resume no PE resumes until the sender's ordered migration lands, so a receiver that reopens at ResumeFromSync (or, at a quiet step, after done) never answers: the step hangs, with only the held-migration stall report. Round 3 had kept "a never-answered request pins the sender" as a documentation item; round 4 added the hold in requestResolve (Q266) and did not ask whether the answer itself can wait for the step's resume. The AtSync form was stated by analogy in #4784 round 3, not traced separately.
- Step that would have found it: for every hold whose release waits on an answer, list the answerer's migration states and find any that defers the answer past the step's resume; with synchronized resume each such state is a hang.

- 2027-01-02 (charm#4781): a ~60-line Python bag-of-messages model with "every PE resumes alone" as the adversarial mode checked a watermark-plus-once-per-epoch-forward protocol in 24,000 runs in seconds; include a mutant that removes the re-check at resume so a clean result means something. For such a protocol, list every writer that raises the watermark and check each implies a broadcast of that value or higher.
