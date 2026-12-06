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
