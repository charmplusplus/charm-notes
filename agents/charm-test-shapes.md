# charm-test-shapes: techniques

- Shapes that found real defects: a PE or process with no elements (#4364: arrays created as CkNumPes()*k never have one); several elements per PE with uneven counts; 1 process (#4365 leaked only there); 3+ processes (#4351); a tree with an intermediate node (6+ processes, #4273); loads that force migrations (half the elements hot, rotating; #4348's test migrated nothing).
- Identity checks, not data checks: in a broadcast every receiver has the same data, so only comparing the pointer received with the pointer posted catches a wrong buffer (#4362).
- Guard bytes after receive buffers, or ASan, wherever posted and sent sizes can differ (#4361).
- Tests must assert that the thing under test happened (migrations counted, the inline path taken).
- Trial 2026-12-03 (blind): on #4355 it stayed on the group path the diff touched and never tried arrays with an empty PE (#4364), though its checklist lists 0 elements. Lesson: enumerate EVERY collection kind and mode that shares the changed function (group, array, nodegroup; send vs post; inline vs async post), not only the one in the diff, and run each through the 0/1/many/uneven element counts.
- It did propose the identity assert (`b1 == this->buff1`) that would have caught #4362, and on #4348 the missing "elements migrated" assertion.
- Check which branch a test's flags actually reach, not which flags appear: `+LBScatterThreshold 1` skips the scatter copy loop; a GPU trigger with no device never votes.
- A deterministic way to test "a completion runs inside a send": a busy entry method that sends to a remote process in a loop (each send calls progress()).
- reconverse-cuda.yaml's path filter excludes src/ck-ldb and cklocation.C: CUDA-guarded LB code compiles in CI only when a PR also touches src/arch/cuda or cmake.

## From the live run on #4379 (2026-12-03)
- Mutant builds (head with each new check turned off) separate "the test reaches the new code" from "the test passes": a line that passes on base, head and the mutant tests nothing. Build base, head and one mutant per fix in one job. Recipe (region-r, 2026-12-04): copy the clone, `sed` the guard, build both trees, run the same ctest entry on each; also run the existing tests on the mutated tree to show they miss it.
- meta_lb_test waits for quiescence between iterations and its -emptype start waits 100 ms, so registration races never occur there; free-running iterations with a step-count assert are needed.
- Put the empty PE at PE 0: it is then the last contributor and its own registration sits next to ReceiveMinStats in its queue, which makes the order deterministic under FIFO.
- Check that a test asserts the event happened (steps > 0, every PE the same count), not only that iterations completed.
- Run timed-out tests with `stdbuf -oL` (reconverse CmiPrintf does not flush): killed runs otherwise lose all output.
- A test with two reductions whose results may arrive in either order gives spurious aborts; use one reduction.

## From the live run on reconverse #360 (2026-12-04)
- The job ran no shapes: wrong binary name (see COMMON.md). The lesson was already in charm-ordering.md from the same day; it now lives in COMMON.md.
- A skipped test is not coverage: a ctest that exits 77 on small runners (4 vCPUs) never runs the path it was written for. Check the CI runner's CPU count and launcher binding against each test's skip condition.
- For affinity tests, narrow the mask relative to the host (`--host-last-cpus`), not to the start mask, so every process gets the same mask whatever the launcher binds; pair the line with a WILL_FAIL variant that disables the feature (`+skip_cpu_topology`) to show the check detects a failure.
- A wrapper that picks each rank's taskset mask from SLURM_PROCID under `srun --cpu-bind=none` gives each rank its own start mask (mixed, overlapping, distinct).
- With LCI from a source tarball (`-DFETCHCONTENT_SOURCE_DIR_LCI`) reconverse builds on an Anvil compute node in about 26 s with no network.

## 2026-12-04, reconverse region-r (pre-PR)
- Deterministic "transfer in flight" on any backend: with `+nordma`, a CmiGet from another process is a request and reply, and the reply runs only after the issuing handler returns, so inside that handler the get is in flight. A second attachment to the same target keeps the registration alive, so attach/detach loops inside the handler send no messages (region-r reuse_inflight test, confirmed by mutation in job 22551460).
- AddressSanitizer: global `CMAKE_C_FLAGS=-fsanitize=address` fails the configure of LCI's bundled UCX on Anvil with gcc 11.2 ("Please use compiler that supports __attribute__((constructor))"). Scope sanitizer flags to the reconverse and test targets (`target_compile_options`/`target_link_options`).
- glibc 2.28 does not make a use-after-free deterministic: a read of a freed record gave silent passes or a recheck hang, never a crash. Do not count a mutation as "caught" from one passing run.
- Follow-up from the review of reconverse#361 (Ritvik, 2026-12-04): AddressSanitizer did make it deterministic. On a Mac Debug build (LCI over OFI, so no UCX configure problem), with `CmiCounterMove`'s unlink removed, the EXISTING `region_counter_local_move_pe1` and `_pe4` aborted with a heap-use-after-free in 10 of 10 runs (read in `landedOf` from `tryCompleteRegion`). So before calling a use-after-free safeguard "untestable", run the existing tests under ASan; the region-r angle reported it untested because its Anvil ASan build failed to configure.
- ctest without `-V` hides PASS lines; log with `-V` when the PASS content matters.
- CI `-R` alternations: write out the literal prefix that must precede a short alternative. `region_counter_local_(...|early)_pe` does not match `region_counter_local_contribute_early_pe1`. Check new entries against each CI step's regex, especially steps with checks off.

- 2026-12-04 (#4389 port): before crediting a test with a build-flag fix, read its output on the base build of the same machine; a test that passes on base and head with the same output tests nothing for the change (memcontract printed "skipped" with exit 0 on base HIP). On a GPU build +LBTestDevices is ignored, so any test line using it becomes a different test decided by the GPU count ("HAPI> Config: ... device(s) per host"); this hid #4359's -leave line failing on CUDA builds with 2 PEs per GPU. Test Makefiles can read BUILD_CUDA/BUILD_HIP from include/conv-mach-opt.mak to gate GPU-only assertions.

## 2026-12-04, charm persistent-m1 and Q11 (pre-PR)
- reconverse's `CsdSchedulerRegistered` polls the urgent queue, then the Converse thread queue (CmiSyncSend messages, including a PE's own copy of a group broadcast), before the priority queue. A negative priority does not put a local Charm++ message ahead of the PE's own broadcast copy; to act before it, do it inside the same entry method (an `[inline]` entry on a local element).
- Bound-array probe (deterministic 5/5, job 22561149): delete one bound element with its teardown held pending by a 3 s busy group entry on the origin's PE, then migrate the partner.
- `make test` through srun inside an sbatch job: `TESTRUN_LAUNCHER="srun --mpi=pmi2 -N1 --exact -c 4 --mem=4G"` (testrun appends `-n <procs>`). A `-g` charm build on Anvil debug with 32 CPUs took 114 s; 68 test runs took 45 s in four streams.
- An expected-abort mode is tested only if the harness greps the specific message: chantest -n's base build aborted on a different check depending on timing.
- chantest's 2-element block map keeps both elements on PEs 0 and 1; wider layouts need a different map or element count, not a different launch line.

## From the #4382 fix review (2026-12-05)
- Check a new test's element count and message kinds against every code path in the diff before giving weight to its seed counts: one element and point-to-point only left the whole broadcast half unreached (implementer's 50/50 randomized runs proved nothing there).
- Explicit insertion fixes localElemVec order; swap-removal moves a late arrival into slot 0, whose epoch may already be past a stored broadcast.
- Every proposed hang-prone test gets a CcdCallFnAfter watchdog that aborts naming the phase.

## 2026-12-05, reconverse #360 round 2 (4e833fe)
- Read the PR's own CI log first (`gh run list --commit <sha>`, `gh run view <id> --log`, grep test names): it answers ran/skipped, which runtime line printed, and the runner's CPU count (GitHub ubuntu-latest: 4) without a run of our own.
- ctest: SKIP_RETURN_CODE wins over PASS_REGULAR_EXPRESSION; the regex ignores the exit code, but a signal abort may still fail the test. A pass-on-message test is safe only if the launcher turns abort into a plain exit (mpirun and lcrun do).
- With several decision levels (group vs process), find a launch where they differ (here -n 2 --last-cpus 2 +pe 4); otherwise a per-process mutant passes everything. Checkers that verify each group alone miss collisions between groups.
- A wait loop must check that ssh succeeded before reading an empty squeue as "job gone" (#4379 FIFO rerun, 2026-12-04).

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- Published coverage answers "does any test reach line X" without a run: `gh api -H "Accept: application/vnd.github.raw" repos/charmplusplus/charm-coverage/contents/runs/<date>-<sha>/report/ci+all+ex.lcov.gz`, then read `FNDA:<count>,<mangled name>` for the function and `DA:<line>,<count>` for the lines. First check that `git diff --stat <cov-sha> <base> -- <files>` is empty. (#4399: `FNDA:0` for `ckinsertIdxFunc` in every tier, so the PR's new `QdProcess` there was reached by no test.)
- recharm CI runs only the directories in `TEST_DIRS` of `.github/workflows/reconverse-ci.yaml`; `tests/charm++/Makefile` DIRS feeds only the weekly coverage run, which does not gate PRs. Check that a PR's new test directory is in `TEST_DIRS`.
- Deterministic "group not yet created on this PE": at startup, PEs other than 0 create the buffered groups in group-index order (`_processBufferedBocInits`, init.C). A group created in `main` before an array runs its constructor before the array's branch exists on that PE, so an insert or send from that constructor takes the buffered path (the `ckInsertIdx` hold, `deferArraySend`, dependency buffering).
- Deterministic "message for a destroyed group": broadcast `CProxy_CkArray(id).ckDestroy()` twice; on every PE the second copy finds the entry ready with a NULL object. Use it when a test reaches the drop only by timing (#4399's Part 1 would pass on base wherever that timing did not occur). For an element message after the destroy, spin inside the destroying entry method with `CmiNetworkProgress()` so the sender's branch stays alive, but do not abort on the spin's outcome: on a loaded runner a slow PE turns it into a false failure (verifier correction).
- `sbatch --test-only -p debug` is refused with "job submit limit" (`QOSMaxSubmitJobPerUserLimit`) when the account already has 2 debug jobs pending. Check `squeue -u $USER` before planning a debug run.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- For "is a free tested?", look first for an observable other than memory (a callback, a future, a quiescence count). With none, measure `CmiMemoryUsage()`: on reconverse it counts allocated bytes under `mallinfo2` (glibc 2.33+) and `malloc_zone_statistics` (macOS); skip the check under Windows (PagefileUsage) and statm. Measure a second pass: in multi-process runs messages under 16 MB come from the LCI mempool, which grows once and is then reused.
- An identity check ("element idx is on PE pe") checks nothing where the map already puts idx on pe. An empty 1D array uses RRMap (`idx % P`), so insert some indices onto a PE other than `procNum(idx)`.
- When a change does the same work "at the same point" but from a different handler, check the `[inline]` attributes in the runtime .ci files: `CkArray::insertElement` is `[inline]`, so a re-issued local insert constructs the element inside the caller (#4399: inside group creation, at startup inside `_processBufferedBocInits`). Add a test shape that reaches that caller.

- 2026-12-05 (charm#4399 round 2): for a mutation check, `make` in a test directory does not relink against a rebuilt static `lib/libck.a` (test Makefiles do not list it as a dependency), so a mutant can appear to pass. Run `make clean && make` in the test directory after each runtime rebuild, and check the binary is newer than `lib/libck.a` before believing a passing mutant (same trap as charm_best_practices.md, the "does not relink against a rebuilt libck.a" note).
- MISS (2026-12-06): on #4167 it cleared the array Post broadcast ALL_DONE, newly queued by the change (ckrdma.C:2228), as "still handled correctly: `ingestIncoming` expects the epoch to be stored already, and `attemptDelivery` asserts `elBcastNo > epoch`". It checked only the queued message's own handling. The same pointer was held in `storedBcasts`, and an element arriving by migration during the queue trip is delivered that stored message by `bringUpToDate`, which frees it (#4383; the ordering angle reported it, PR #4402 fixes it). Step: before clearing a message that a change now queues, list every other holder of the same pointer (broadcast store, ncpyEmInfo, peerAckInfo) and every path that delivers or frees through that holder (`bringUpToDate` on arrival, spring cleaning, `consumeBcast`), then run each during the queue trip. Shape to add to the list: an element that has not received the broadcast migrates onto the receiving PE (a) while the data is being read, (b) between the last completion and ALL_DONE, (c) onto a peer PE of the process; and the primary element leaves before ALL_DONE.

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- Before crediting a test with an admission term, grep the setters of the term's inputs, and read the run scripts' flags rather than the summaries (every gpubatch line in runs 7-10 passed `-declare 0`).
- A single-step test cannot see whether a dropped move's balancer was told: CentralLB keeps the sync barrier off until `lbdone == 2` (CentralLB.C:488, :1628-1647), so a second AtSync step with a `CcdCallFnAfter` watchdog turns a silent drop into a deterministic hang.
- On a CPU node, `PUP::er` defaults can be tested through disk restart: every kind restores through `PUP::fromDisk`, which has no override; a sentinel set in the migration constructor, with n = 0, works on host and CUDA builds.
- To test a reserve-by-allocating check, write the stated need and what the unpack really allocates, then pick one element per device and one-way moves so reach stays fixed. Redo the allocator's arithmetic block by block: here the stall's cause was the granule term, not the over-stated need (verifier correction).
- 2026-12-06 #4402: `bin/testrun` skips a line silently when the PE count does not divide by `TESTRUN_PROCS`, and a test that exits on `CkNumNodes() != 1` passes; count the CI steps that really run each new line before calling a shape covered.
- 2026-12-06 #4402: a new message type lands in charmxi's generated "final" branch (xi-Entry.C ~1940-2015) and runs every hook placed there; trace which branch each new type takes.
- Overreads without ASan: end the buffer at a PROT_NONE page (mmap + mprotect) for a deterministic SIGSEGV.
- REJECTED 2026-12-06 (#4402 shapes 1): a peer's `delete msg` on a nokeep message drops one reference, not the block; check the reference count before claiming a use after free.
- 2026-12-06 (reconverse #360 r3): the PR's CI log also gives the runner's core and thread layout: `_unbound` printed "CPUs 0-3 (2 core(s))" and `_narrow` "CPUs 2-3 (1 core(s))", so 2 cores x 2 threads with siblings 0-1 and 2-3.
- 2026-12-06 (reconverse #360 r3): when a check's tolerance is computed from the launcher's masks, trace each mutant under a tight-binding launcher (mpirun bind-to-core, srun `--cpu-bind=cores -c 1`) as well as the CI launcher, since the tolerance grows as the masks shrink. Prefer asserting that the event happened (PEs inside the narrowed mask at most one per core) over a share of the launch masks.
- 2026-12-06 (reconverse #360 r3): when a change replaces "count CPUs" with "count cores", list which test masks have more than one thread per core; with only one-thread-per-core masks, placement order inside a mask is never tested.

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- A call added after a state change can run in every test and still return at its first check: trace the state at the call site in each test. In every -dropmove run `decided()` waits for `AtSyncStepInFlight()` to be false, so the new `lbCheckWaitRelease` call returns at `!lbStepPending`, and no test reaches the V9 and V2 fixes.
- For a change to admission arithmetic, compute three numbers per regression line: the old admit threshold, the new one, and what the take really maps (block by block through `hapiDevPoolNewArenaLocked`'s doubling and the buddy free lists). Report the slack on both sides; a line in the middle of a wide window (V8big: 64 MB with the default arena) is better than one 3-4 MB from an edge (the -leave 52 line).
- "waits for device memory" prints for holds by the byte check and by the take alike. `+gpupoolverbose` separates them: a take hold prints "growing for a N-byte request" on each retry; a byte-check hold prints nothing.
- Before designing a test that drops a balancer move, check the balancer's base class: only CentralLB overrides `BaseLB::MoveDropped`, which aborts, so TreeLB strategies (RotateLB among them), DistBaseLB and HybridBaseLB abort on a drop.
- Without +LBSyncResume, a source PE that expects no arrivals queues `ResumeClients` to itself right after `ReceiveMigration` (CentralLB.C:1584). To make a PE resume while one of its moves still waits, give that PE a barrier arrival and delay it.
- To delay a channel's closing ack, make the sender's PE busy before the closing is sent, and keep that PE out of the admission handshake of the arrival that triggers the resume; spinning a PE that also has to send a granted payload delays both and loses the order.
- `CHARM_CHANNEL_STATS=1` prints per PE at exit "staged put read: N" and "move held for the closing ack: N": the in-tree counters for "every put went staged" and "the move waited for a closing".
- vmm `RangeHeap::placeIn` never places a block across a chunk boundary (hapi_range_heap.h:72-77), so compute vmm growth per block, not per byte.
- 2026-12-06 (reconverse #340): for an allocate-or-reuse path whose refill runs only on the consumer, run the shape where the consumer stops consuming (a busy handler, or the consumer pushing to itself), repeat it, and count allocations after each round. A single burst shows nothing; Delta job 25043937 found about 129 new segments per round this way.
- 2026-12-06 (reconverse #340): to count allocations of a private type with `alignas(64)` members, replace the aligned `operator new(size_t, align_val_t)` in the test program and count by size. glibc `mallinfo2` (CmiMemoryUsage) covers only the main arena, so it misses memory that producer threads allocate.
- 2026-12-06 (reconverse #340): under the randomized scheduler, `size()` on a PE's thread queue is reached only by messages from another PE; a self `CmiSyncSend` goes to `CsdSchedQueue`.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- The join kind decides `orderedMoveWaiting()`: `AtSync(0)` and `AtSyncStart(0)` set `lbOrderedAsync`, and `orderedMoveWaiting()` requires it false. Check the test's join before crediting it with the `ResumeFromSyncHelper` skip.
- Applying the reconverse queue order above to that skip: closing acks are urgent, kicks go to the thread queue (`CmiPushPE`), and CentralLB's self-sent `ResumeClients` goes to `CsdSchedQueue`, so both are drained first. The skip needs a closing ack that has not yet arrived when the urgent and thread queues are empty; a test must force that, not hope for it.
- A deterministic "move waits for channel work across the PE's resume", with no timer: the element puts twice into a channel whose receiver keeps put 1 unreleased; put 2, issued from put 1's done callback, waits for credit and counts as channel work; quiescence still fires; the receiver releases on Main's word.
- Admission-floor regression tests need a departure block of at least one growth unit and an arrival whose largest block is at most half a unit; with one element size the reach's granule margin hides the difference between floors. On one device the source's staging copy and the arrival share the pool, so derive the numbers for that case separately.

## 2026-12-07, #4404 fix (local, base 6d11c5bae)
- An empty PE's MetaBalancer state is readable from the test: Main runs on PE 0, so `((MetaBalancer*)CkLocalBranch(_metalb))->get_finished_iteration()` after each QD gives an exact per-iteration index check, deterministic, instead of waiting for the period hang. Before the first step, index j is sampled in iteration j.
- To insert "during iteration k" deterministically, hold one PE's elements out of iteration k (they ignore the broadcast and wait for a per-index `go()`), so reduction k cannot complete and the empty PE stays at index k until the insertion is done.
- When a rule maps a PE state to an index, list every application timing that leads to the same state, and check that they all need the same index.
- The debug partition estimate went from 04:55 PST to 11:34 PST over 4 hours, with 0 debug jobs running. Budget for no run when debug is the only partition allowed.

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- For a request type newly reachable on another vendor (AMPI GPU requests on HIP), run it through every completion call (MPI_Wait, Waitall, Waitany, Waitsome, mixed with Irecv, two requests finishing in either order), not only the one the test uses. Check that its completion function updates the same counters as the generic path: `AMPI_GPU_complete` calls `unblock()`, not `handleBlockedReq`, so `numBlockedReqs` never drops. gpu_invoke_wr used only MPI_Wait.
- Check that each command in a README reaches the path it names: gpumigrate's "CUDA IPC" command runs without `+gpushm`, which `ipcPath()` needs. A test of a transport should assert which transport ran.
- For each half of a vendor change, name the CI job that compiles it (the CUDA job builds charm++ but not AMPI, so the CMK_CUDA halves of the AMPI change compile in no job) and check each job's path filter against the files touched (the HIP filter missed src/xlat-i, charmc and examples/*/cuda).
- An equality program for a data-structure replacement (GRCG ordered sets against the old scan) belongs in the tree, on plain vectors, so it runs without a GPU.
- When a path's balance quality goes unchecked (`-expect random`), check its placement rule instead: for greedy placement every PE that received objects ends at most one object load above the least loaded PE; pair it with an uneven layout of the objects that stay. Process-static state set on one PE (set_avail_vector) reaches other processes only through the decision PE's stats message: check which process the decision PE is in before proposing +LBCentPE variants for the 2-process tier (C1b, 2026-12-07).
- (charm#4423, 2026-12-07) A test shape for queue starvation: a self-re-sending chain plus ONE message from a peer PE, in a single-process run (no network delivery creates the PE's own producer early, so the moodycamel tie-break favours the self chain). A test that sets its flag with an ordinary remote message does not show the thread queue is drained (ordinary cross-PE messages move to CsdSchedQueue via _skipCldHandler).
- A test that counts replies and waits for them before starting the next phase hangs instead of failing when one message is lost: add a per-phase CcdCallFnAfter watchdog that aborts naming the phase.

- 2026-12-08 (M2a): for a protocol hold "until X", test every other way the hold ends (holder dies, peer array destroyed). TreeLB's comm-tree aggregator branch needs 6+ PEs (branching 4). A per-step bit that is ORed and cleared needs a run where it changes between steps. Look for public hooks (noteMigrationHold) that let a CPU test reach GPU-only paths.

- 2026-12-09 (readonly ZC): when a change turns on a code-generator branch that was compiled out, list the element types it must now compile and run for (vector<bool>, non-trivially-copyable T, proxies with vtables); code under a runtime `if` is compiled for every instantiation.

- 2026-12-11 (C2a-1): for a "hold X while Y is pending" protocol, write PE 0's queue step by step under FIFO at equal priority. If the message that starts Y is queued before X, the hold is never reached (here `CkRescaleOrderPoint(); CkExit();` in one entry). To queue X first deterministically, send yourself an entry that starts Y, then do the action that queues X (`thisProxy.orderNow(); CkExit(0);`).
- 2026-12-11 (C2a-1): to show that an exit was held, register an exit function (`registerExitFn`) that checks the hold state and calls `CkContinueExit()`; exit status and output are the same with and without the hold.
- 2026-12-11 (C2a-1): after startup, `_bocHandlerIdx` is used only to create groups, nodegroups and arrays. A test that creates every collection in `main` never checks that handler after a re-initialization; create one after the event.
- 2026-12-11 (C2a-1): on PEs other than 0, startup state (`_initdone`, `_bocHandlerIdx` = `_initHandler`, `_buffQ`) is still live when the first broadcast from `Main::Main` arrives. New code that repoints handlers or drains `_buffQ` needs a 2-process shape that triggers it from the mainchare constructor.
- 2026-12-12 (#4465): when a fix has two independent parts, build the mutant that keeps one and drops the other; if the test still passes, the dropped part has no assertion (here "do not free" alone passed every line, and the suspend abort was satisfied by the other listener).
- 2026-12-13 (#4487 fix): the observable for "replayed from inside the CkArray constructor" is a custom CkArrayMap whose populateInitial records the array id (it runs right after addManager on every PE); carry the event flag in an ack that is already counted, not a separate message, under +randomized_msgq. For a registration-order fix build two mutants: only built-in listeners ahead of registration, and registration ahead of ckBeginInserting.
- 2026-12-13 MISS (#4476, test reduction_while_inserting): the new test migrates elements during insertion; its own +randomized_msgq loop would have shown a SIGSEGV in 3/50 runs (charm#4487, a pre-existing constructor-order defect the test reached). Step that finds it: for a new test that migrates during insertion or creation, loop it 50x under +randomized_msgq with varied seeds before approval.
- 2026-12-13 (#4488): a Makefile `RUN_PROCS = TESTRUN_PROCS=N` line runs in every tier that leaves RUN_PROCS set (the prefix overrides the environment), so count runs per CI step. A test that skips itself by computing its process need from a header constant can pass silently when the constant changes; propose a 'require' flag on the CI line. A multi-step test with no watchdog turns a lost arrival into a 900 s CI timeout.
- 2026-12-13 (#4489): a single-process run builds a flat spanning tree whatever the bfactor (`spanningTree.C` withinPhyNodeTree makes every PE of a node a direct child). Before crediting a run with intermediate tree nodes, count the processes: 2x2 gives depth 3, 3x2 depth 4. CI never runs 3+ processes.
- 2026-12-13 (#4489): coverage lookup: `gh api -H "Accept: application/vnd.github.raw" repos/charmplusplus/charm-coverage/contents/runs/<date>-<sha>/ci.lcov.gz`, then the DA: lines for the file. Check first how the coverage commit differs from the PR base.
- 2026-12-13 (#4489): with an ASan-built charm, charmxi itself reports leaks and fails charmc. Export ASAN_OPTIONS=detect_leaks=0 for every charmc/make call in a job (job 22712638 failed after 6 s on this).
- 2026-12-13 (mcast-proxy-copy): section_migrate's root path is a pure function of (round, hop, index, P); computing it offline shows which lines deterministically produce A->B->A, without a run.
- 2026-12-13 (mcast-proxy-copy): user-visible observables for CkMulticast internals:
  - a copy's ckGetSectionInfo().get_pe() changes only when sendToSection found cur NULL;
  - a delivered message with _cookie.get_pe() == -1 came through SimpleSend.
- 2026-12-13 (mcast-proxy-copy): PEs of one process share memory, so an atomic flag plus spinning entries on two PEs holds a queued runtime message (e.g. retrieveCookie) with no timer. Make the destination PE spin first. A bare self-send can lose the race, because reconverse polls the thread queue before CsdSchedQueue.
- 2026-12-14 (mcast-home-root): For "set X, then use it" calls turned into messages, a test needs an identity check (refnum or a parity entry on the callback); a data check passes either way.
- 2026-12-14 (mcast-home-root): When a change removes the protocol that reached a guard still in the code, find which remaining public call reaches it and git grep for live callers.
- 2026-12-14 (C2, post-one-transfer-path): to find which tests reach the inline-post branch, grep post entry methods whose pointer parameter is a reference (char*& data) and that do not call CkMatchBuffer. In zc_post_rules every migration, park and destroy mode is a late post.
- 2026-12-14 (C2, post-one-transfer-path): before asking for a 2-process abort line, check whether the abort sits before the mode-dependent code; zc_post_rules' expect_abort forces TESTRUN_PROCS=1.
- 2026-12-14 (C2, post-one-transfer-path): zerocopy_with_qd test 7 is the only CI shape with inline posts, several operations, mixed sizes and cross-process RDMA.
- 2026-12-14 (C2, post-one-transfer-path): when a test is deleted, check TEST_DIRS first (zc_post_modify_size never ran in CI). Then list its shapes and find another CI test for each.
- 2026-12-14 (#4499 C2 round 3): In reconverse LCI a one-sided get uses the device of the thread that serialized the source's RMR (getRMR writes g_thread_context.device_idx), so all operations of a message built on one PE share a device. "One message on two devices" needs sources registered on PEs bound to different devices; `+lci_ndevices 2` alone spreads different messages.
- 2026-12-14 (#4499 C2 round 3): A test for an int narrowing of a posted size needs no large allocation when the runtime transfers and registers only source.cnt: claim 4 GiB + k (k < source) over a normal buffer, in the range where the old wrap gave a wrong answer (not 2-4 GiB, which passed by accident). Compute the narrowed value for the element type (char gives 1, double 8) and write `((size_t)1 << 32)`.
- 2026-12-14 (#4499 C2 round 3): When a test round that wrote a parameter is deleted, check which generated-code branch it was the only test of (sdag_post was the only test reaching the SDAG genClosure->arrLen branch).
- 2026-12-14 (#4502 misc2 round 1): For a comment that states a consequence ("or X happens"), check whether any test builds the state the consequence needs (initial elements on the PE that replays immigrants); a stand-in assert catches one mutant, not a rewrite.
- 2026-12-14 (#4502 misc2 round 2): When a test changes CkArrayOptions() to CkArrayOptions(n), check isStaticInsertion(): the constructor then calls remoteDoneInserting, explicit doneInserting becomes a no-op and stops gating reductions; add setStaticInsertion(false) to keep the dynamic shape.
- 2026-12-14 (#4506 round 1): A `RUN_PROCS = TESTRUN_PROCS=N` line with +pM is N processes x M/N PEs (testrun passes +pe M as the total). bcast_nonzero_root's 6-process line is 6x1, so an intermediate node has no peers.
- 2026-12-14 (#4506 round 1): For a fix to an unreproduced race, a receiver-side CkAssert on the state the fix establishes can catch the base in every CI line — but first list every producer of the asserted flag combination and its message type (on #4506 the proposed assert fired on neither base nor head; the verifier rejected it).
- 2026-12-14 (#4506 round 1): For "copy per peer" branches, check that pointers differ between ranks while every copy is held alive (a [threaded] entry plus a CthYield loop), or allocator address reuse gives false failures.
- 2026-12-14 (post-docs-hints round 1): For count-based leak tests, check that the increment and the decrement sit under the same condition (CmiDeregisterMem decrements the registration count for a NOREG buffer that was never counted) and that every release happens before the message the test driver waits for. Assert count != 0 rather than > 0, and use a sentinel (LONG_MIN) for "not counted on this build".
- 2026-12-14 (C5 device-post-hold round 1): A matrix cell for migration x a cross-process transfer needs a 3-process shape: AtSync moves the element to another process, and a sender in a third process, whose location table still names the old process (only the source process records the move unless CMK_GLOBAL_LOCATION_UPDATE), sends again. A test whose cross-process sender is always the next process, with RotateLB moving elements to the next PE, cannot produce it.
- 2026-12-14 (reconverse G2 round 1): Check whether the bytes that identify a cached item decide anything in any test: a mutant zeroing the key's handle bytes passed, because reference counts closed every mapping before the next attach. Add an address-reuse case (owner destroys and frees a region, allocates a new one at the same address, the peer attaches the stale and the fresh target in one handler) and assert the mock's open count. Also compare the CI job's test list and regex with the new test names (one new test was neither built nor matched).
- 2026-12-15 (#4508 independent review): When a change adds tracking released at "the second delivery", list every function that receives the second delivery, not only those in the diff: `git grep zcArrive` gave three CkDyn callers (dispatch, NodeGroupDyn lock retry, CkDynMgr::deposit for futures); the diff covered two.
- 2026-12-15 (#4508 independent review): A phase-end reduction asserting summed CkMigrationCounts started == finished is a cheap deterministic test for any new messageOf user.
- 2026-12-15 (#4508 independent review): Deterministic "lock taken at the regular delivery" for exclusive nodegroups without a timer: a group entry on another PE of the process holds the node lock and spins on an atomic; the posting PE releases its parked completions and self-sends the unlock entry; reconverse runs the CmiPushPE'd delivery (thread queue) first.
- 2026-12-15 (#4508 independent review): reconverse-cuda.yaml compiles d2dtest but not tests/charm++/ckdyn; check which CI job compiles a test's #if CMK_GPU half before crediting it.

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-4) testrun clamps the process count to p, so in a directory whose lines all have a fixed `+pN` (plus `RUN_PROCS = TESTRUN_PROCS=N` lines), the single-process and 2-process CI steps run identical commands: shrink_expand ran 12 server starts per PR, 6 of them duplicates. Count distinct shapes per job, not steps, and gate lines on `TESTRUN_PROCS` so each runs once (done in #4510). The same held in C2a-5 (zc_post_rules' unprefixed `+p4` lines already run as 2x2 in every 2-process step, so a `RUN_PROCS` block line with the same arguments duplicates them) and C2b-1 (`lbpasses` sets `TESTRUN_PROCS` itself, so the rescale multi-process lines run in both steps).
- (C2a-5, C2b-1) A tier variable that no workflow sets means the full-tier lines run nowhere: at 531a5375e no file under `.github` set `TEST_TIER` (the tiers were on origin/ci-tiers). Check that the job that builds the needed option gets the tier before crediting a "pr tier" or "full tier" claim. Check the weekly coverage build's options before citing coverage for an option-gated path (coverage.yaml has no `--enable-shrinkexpand`).
- (C2a-4) Deterministic "request pending when a second one arrives": do not start the array's AtSync loop until the `CkRescaleOnRequest` announcement of the second request arrives; the first reply token is then held with no timer (the supersede test was added this way).
- (C2a-5) For a change that adds the same check at two sites, list which site each test line reaches. In `lbrescale -migrateme` every call was made inside the window, so the call-site check always won, and the second site (`ckEmigrateCounted`) and one of two window openers (`ProcessAtSync`) were reached by no line. (C2b-1) Likewise a predicate read at two sites needs one mutant per site: the PR's mutant removed both reads, and only one site had a failing line (V7).
- (C2a-5) A message made inside a rescale step's `MigrationDoneImpl` (a self-sent `shove`) can be overtaken by the Converse-level rescale point message; treat it as racing the point unless a handshake orders it.
- (C2a-5, not checked by the verifier) Candidate for a deterministic "request made just before `ProcessAtSync`, run inside the window": a receiver registered with `CkSyncBarrier::addReceiver` runs inline from the last `AtSync()`, after the balancer's receiver has queued `ProcessAtSync` to its own PE, so a message sent from it runs right after `ProcessAtSync`. Check the receiver registration order first.
- (C2b-1) With `+LBDebug 1`, GreedyRefineCentralLB prints `evacuate only (host time): moved N object(s) off K unavailable PE(s)` only when the evacuate-only placement ran: a free, deterministic grep that the event happened.
- (C2b-1) For a check placed "after the postponements", find a mode in which a postponement cause and the checked condition hold at the same step (`-asyncjoin` keeps the Cells on the source PE until the resume). Without such a mode, moving the check is an equivalent mutant (V8).
- (C2b-1) A "from step X on" assertion implemented as a flag set once ("at some census after X") does not test that the state persists; check that each census asserts (V9).
- (C2b-1) Before crediting `+LBGreedyRefineTolerance 0` with "every PE computes a candidate", check GreedyRefineCentralLB's `stayAll` early return: with a migratable object on an unavailable PE only the deciding PE computes (V13).

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r2) To decide what a test line covers, run env-gated mutants per line on a cluster and count the protocol events (holds) as well as failures; a line with zero events reaches nothing, and a line whose mutant passes adds no coverage. Delete such lines.
- (home-root r2) Order losses detected in one process can be undetectable in two: a cross-process round trip is slower than the operation that must precede it. Add a mode that places the members in the home PE's process on PEs other than the home.
- (home-root r3) A claim that a randomized line "detects it" needs a measured rate per run; when it is about half, raise the round count until a miss is rare, or add a handshake mode that makes the state deterministic.
- (home-root r3) A test comment stating that messages are "in flight" when nothing orders them should say "may be"; offer a deterministic step (hold flag, expected quiescence phase) instead of relying on timing.
- (lazydel) Use the coverage site (FNDA/DA 0) to find runtime paths no CI test reaches (every default CkDelegateMgr send). A test whose manager does not record which PE's branch ran cannot catch "all PEs use one branch"; store `CkMyPe()` in the test manager and abort on a mismatch.
- (lazydel) For a check placed before a "sender is the root" test, run both a root sender and a non-root sender; with only one, a mutant that keeps the check on one side passes.
- (4517) When a fix saves per-PE state by PE number, trace a chain of restarts N -> fewer -> N and ask which file holds the state of a PE that is absent in the middle run. Run the middle checkpoint right after the restart: new elements created there raise PE 0's counter and hide the defect.
- (4517) Explicit `insert(onPE)` on an array without bounds gives exact id counters per PE; `[createhere]` ids depend on timing.

- 2026-12-16 (G5): reconverse's mock device runs all streams of a PE through one FIFO and lands a copy two polls after issue, so "X waits for the runtime's copy" is undecidable under the mock; lag the runtime-stream ops or run mutants. A test hook that refuses before the backend call leaves the backend's failure branch untested (regfail TS-F1).

- 2026-12-16 (4531): for a host-layout change, first list what one machine can produce: gathered topology gives one host with list [0..P-1]; `+skip_cpu_topology` gives per-process consecutive lists; nothing gives non-consecutive lists, so a revert mutant is equivalent on every CI shape. Coverage proof that CI never sees two hosts: `getHilbertList`'s `pow2 *= 2` line at count 0. megatest arraymaps READFILE is the per-PE identity test for `coordinatesToRank` composed with `rankToCoordinates`; HILBERT checks only the load bound. `+show_cpu_topology` (`Chip #i: <PEs>` on PE 0) is the in-tree check that a multi-host layout happened. For any srun line in a doc, compare it with `tests/reconverse-site-run.sh`'s per-site `--mpi` choice: the wrong plugin turns a multi-process run into 1-process jobs that pass. `testrun` caps TESTRUN_PROCS at p, so a PROCS=4 NODES=2 site pass also runs 3 processes on 2 nodes.

- 2026-12-16 (4530): on classic a migrating element's `immigrate` is in the destination's queue before any message routed by its new location is sent, so one process cannot race it; check the process count of a PR's own tests before crediting them with a migration race. To route a message by id to the destination at the right moment without timers: from a group on the source call `elem->ckMigrate(B)`, then send a group message to the index home (it runs after `updateLocation` on the same channel) and send to the element from there; `CkArray::lastKnown(idx)` confirms the home names B. For "the id's home answers before arrival", insert at procNum so the id's home is the index home, then move twice. Observable: `UsrToEnv(m)->getsetArrayHops()` in the entry method. A message that finds its element is delivered with hop count 0, not 1 (`_processArrayEltMsg` delivers it without passing through `recvMsg`), so "held or re-queued at the receiver" is hops >= 1; the report said 1 and >= 2, and running the test corrected it. Classic CI: netlrts is non-SMP and production, `make test` `+p4` runs 4 processes, testp runs P=2 and P=3; the mpi-smp job has error checking on and its testp line disabled; no coverage site for classic.
- (4530, miss) A test written by reading code compiled only after two fixes and reported 0 held until its threshold was corrected; build and run a proposed test on a multi-process network build (netlrts, 3+ processes) on base and head before trusting it.

- 2026-12-16 (4528, own fix cc3d9854d): for a watchdog on a Ccd periodic, find when the first call fires (reconverse conv-conds.cpp: init + interval) and count the ticks the print needs; a manual run shorter than that never reaches the changed line, so "no lines printed" from it shows nothing. When a change gates a diagnostic, demand a positive-path run (the diagnostic still prints when it should); negative runs alone pass if the gate is always false.

## 2026-12-17, reconverse #397 (0-byte registration)
- For "provider X refuses Y" fixes that CI's tcp provider cannot reproduce, look for a value the skipped call would have written into an exported structure. In LCI 2, `rmr_t.base` is the registered address on both the cache and non-cache paths, so a reconverse test can tell whether a `CmiNcpyBuffer` handle was registered by scanning `layerInfo + CmiGetRdmaCommonInfoSize() + 8..32` for `(uintptr_t)ptr`; pair it with a registered non-empty handle as the positive control, gate on `!CmiUseCopyBasedRDMA`, and read words with memcpy (layerInfo is unaligned). Verified: aborts on base, passes on head, on tcp.

## 2026-12-17, charm #4530 round 2 (CkLocCache destroyedHere)
- (4530, miss) The shapes list for a change in demand creation had migration but not "element destroys itself in the entry that created it, then is addressed again from the same PE"; a human reviewer found the resulting hold-forever with that shape. Add create-destroy-recreate from the creating PE to the shapes for any change touching `handleUnknown`, `sendToPe` or the location cache. Also: for a late-answer race, check which PEs share a process on each Makefile line (smptest `++ppn 2` put home and sender together, so `recreate` could pass with the defect present).

## 2026-12-17, G5 later round
- Windows CI's full tier runs TEST_DIRS in one process with `RUN_PROCS=` on the make line: any hard-coded `TESTRUN_PROCS=N` in `test`/`test-full` breaks it. Gate such lines with `ifneq ($(RUN_PROCS),)` and run them once (`ifeq ($(filter-out 0 1,$(TESTRUN_PROCS)),)`). Confirm a directory passes there today with `gh run download <nightly> -n ci-results-reconverse-win-x86_64` and grep results.tsv.
- IPC mapping counts are per allocation, not per region: pool blocks (`CkDeviceMalloc` under `+gpupool`) share their arena, so a test expecting one mapping per region breaks when regions come from one pool.
- After a site run finds a regression, list its failing cases' flags against the Makefile lines that are meant to guard it (here 3 of 4 shapes were missing).

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- For layout/alignment changes, check that the test fills sources and checks received bytes, not only alignment. For a change that rounds in two places, compute the mutant that changes one site with the test's real sizes.
- Persistent in-buffer delivery: `CmiGetReference(msg) > CMK_PERSISTENT_REFBASE`.
- Coupled reconverse+charm changes: `CHARM_REF: <branch>` in the reconverse PR body pairs them in charm-ci.yml; check `git ls-tree <head> contrib/reconverse`.
- Count runs per CI step before crediting a "now also runs in N processes" Makefile line.

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- For a change that reads the current device per call, look for per-PE caches of device-bound objects filled on an earlier device; a device switch mid-run is the shape that reaches them.
- To know whether a pooled object is reused in the next round, check whether it is returned before or after the callback is sent (hapiPollEvents sends, then pushes the event back).

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- (predict) Addition to the 2026-12-17 Windows note: when a branch touches src/ck-core the PR tier gives the Windows job only SHORT_DIRS, so an ungated `TESTRUN_PROCS=3` line in a new TEST_DIRS directory passes the PR's Windows check and exits 127 (no lcrun) in every full-tier run.
- (predict) For a user hook called inside a runtime loop, list what the hook may do (destroy, migrateMe, insert, send) and write one misuse test per action through the aborts macro; destroy and insert each corrupted `GetObjData` memory without an error.
- (predict, difflb) Name a mutant for each decision and each one-sided assertion: an upper bound alone (`bg < bound`) passes a mutant that clamps at 0, so add the lower side with a deterministic quantity (a 40 ms spin outside any element); deleting DiffusionLB's "stay" pass or zeroing `commDelta` failed no row.
- (difflb) A Makefile line prefixed with `$(RUN_PROCS3)` sets `TESTRUN_PROCS=3` itself, so it runs in every CI step that runs its block (x86 1p and 2p, syncft 1p and 2p, macOS nightly repeats); gate it with `ifneq ($(filter 2,$(TESTRUN_PROCS)),)` to run it once.

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- In a CMake module that saves and restores a list variable, look for an unquoted `${VAR}`: it drops empty elements. Native Windows CMake sets CMAKE_FIND_LIBRARY_PREFIXES to `"" "lib"`, so a restore through an unquoted save changes find_library for the rest of the scope.
- To tell whether platform code is compiled in CI, read the job's configure line together with its package installs.
- PASS_REGULAR_EXPRESSION makes ctest ignore the exit status; pair it with FAIL_REGULAR_EXPRESSION or match the final success line.

- 2026-12-19 (#4568): for a balancer with random choices, write each guarantee as an upper and a lower bound per role (donor, receiver) and pair every bound with a mutant that breaks only it; the missing donor lower bound let 'delete the donor's decrement' pass. When a fix has two halves in one statement, name a mutant for each half. To test that a flag keeps measured time out: a -spin busy-wait in an untimed element gives a PE >= s background; with -scale making s larger than one element's load, the mutant fails by arithmetic and correct code cannot fail on a slow machine.

- 2026-12-19 (reconverse #408): when the fix makes the early party wait for the late one, a reproduction that starts the late party when the early party completes (wakes) deadlocks on the fixed code. Order the late party on "the early party returned from the call" (sent before CthSuspend), then 1-2 round trips with the PE that sends the setup messages so base sees them first if PE-to-PE order holds. List one mutant per gate condition and name the entry that kills it; reverse the call order to reach the gate's other branch; check each mutant against every entry, not only its own.

- MISS 2026-12-19 (#4568, run 5a4bde3df): the review said "TreeLB keeps statistics in arrival order, which reorders equal-load ties; I did not trace whether that can push a -maxmig 0.5 row over its limit". After the merge, the GreedyRefineLB `-maxmig 0.5` row failed in 6 CI jobs on the same day (33-35 of 60, limit 30), because +LBNoBackground made every background exactly 0 and the ties appeared. Fixed by #4574 (deterministic tie-breaks in TreeLB GreedyRefine and ProcHeap). Step that would have found it: when a change removes a source of noise (measured background), list the checks that count or identify moved objects, then run each such row with the statistics order shuffled (a scratch patch that shuffles depositStats/fill order) or under +randomized_msgq, 50 times, before calling it safe. An untraced "could" about a count check is a finding, not a pointer. Note also that CentralLB appends each PE's objects in arrival order (depositData) in every build except CMK_MEM_CHECKPOINT ones, so CentralLB strategies are exposed too.

- 2026-12-19 (#4574): an offline Python model of a TreeLB strategy (exact ProcHeap sift code, fill numbering, LBDatabase slot reuse), checked first against the PR's CI counts, separated the two halves of a fix without a build. A count assertion cannot see a tie-break among PEs: compare per-object destinations across permuted fill orders. For a key built from 'the old PE's load', check objects whose old PE is outside the domain (TreeLB tokens).

- MISS 2026-12-21 (charm #4475, rounds 2-3 on 12-12): #4475's singleton-restart fix made CkPupChareData append a VidBlock and pup vidblocks[i], guarded only by CkAssert(size()==i). ChaNGa's mainchare migration constructor calls ckNew (a singleton) before the singleton chares are restored, so restored vid 0 was unpacked into the new block (FILLED, msgQ NULL) and VidBlock::fill crashed in production builds (asserts compiled out; recharm CI builds are all Debug). Found by the nightly apps workflow (#4591). Step that would have found it: for a restore path, list every constructor or pup that runs inline during the restore and every table it can append to synchronously (ckNew pushes vidblocks inline), and run the test in a --with-production build, since CI's -g builds keep every CkAssert live.

## 2026-12-21, charm#4592 (+gputrace)
- A script that switches on a runtime enum: list the header's values beside the script's constants (callbackType 17/18 swapped).
- GPU stage tests without timing: spin until cudaStreamQuery says done (flag lands inside that entry); first of N fillers waits for the stream (exactly N-1 run between poll and callback; reconverse raises CcdSCHEDLOOP per message).
- One-PE tests satisfy "launched by PE" and "close on last PE" mutants trivially; put the element on CkNumPes()-1 and switch tracing per PE.

- 2026-12-22 (reconverse#418): with mock device memory, check whether the mock's free really returns pages; reconverse's mock keeps the block for the next same-size allocation and CI's software providers use virtual addresses, so a stale registration cannot corrupt bytes: only counts or handle identity can detect it. Add a released counter next to a made counter. Before asking a GPU site to detect stale data, check the fill depends on the round, not only the PE.

- 2026-12-22 (reconverse regcache follow-up): for an rmr.base change, only puts can detect it (gets subtract and add back the base). For a cache that checks K other entries per use, a test needs at least K+2 listed entries or the round robin and any "missed by the check" code (overlap removal) is never reached. A test-owned CmiDeviceOps over a malloc'd pool can place allocations (same base larger, base inside an old range) that the mock cannot.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- For a change to the gathered sync bit, list each balancer path that can zero or drop it, not only the ones that gather it. TreeLB's cutoff step zeroes it (`TreeLB.C:325`), and the default TreeLB tree (`TreeLB.C:79-86`) is 3-level with root `step_freq` 3 whenever there are at least 2 processes of at least 2 PEs. Rows that name a legacy strategy build `PE_Root` and never reach it; a row with `+balancer TreeLB +TreeLBFile 3level.json` (root `step_freq` 2) does.
- Addition to the "read the PR's own CI log first" note: `gh run view --log` refuses while any job of the run is still going; `gh api repos/charmplusplus/charm/actions/jobs/<job-id>/logs` returns a finished job's log at once.
- Counting a test's summary line per job (`grep 'sync_resume_check: mode' | sort | uniq -c`) shows both coverage and duplicate shapes per CI step without a run. Here it showed the 2-process step running the mode loop twice: the unprefixed loop (lbsweep/Makefile:330-332) already runs at 2 processes under CI's `TESTRUN_PROCS=2`, and the `$(RUN_PROCS)` loop (:491-493) repeats it.

## 2026-12-23, charm#4435
- GPU CI jobs are build-only and Debug (TRACING=1 -> hybridapi PRIVATE HAPI_TRACE): an asymmetric configuration is compiled but a runtime check never runs. A compile-only probe (extern "C" char probe_X[sizeof(X)], charmc -c per macro set, nm -S compare) tests layout rules without a device.
- sizeof(Outer) does not cover element types in std::vector members; probe them separately.

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
- On recharm a disk restart calls `ckJustMigrated` on every restored array element (`CkRestartMain` -> `CkPupArrayElementsData` with `notifyListeners` -> `CkLocMgr::resume` -> `callArrived`, cklocation.C:6045-6061, :4975-4979). A move counter kept in `ckJustMigrated` is therefore at least 1 after any restart, and a pupped counter also carries the first run's moves: ckpt_async's "an element migrated" check could not fail in any restart row, the three older CentralLB rows included. Count moves by the iteration at arrival (`if (iter == 8) movesAt8++`) instead.
- Before relying on a restart row, work out what the unfixed object does with every unpupped member zero. A zero-filled DistributedLB has `kTargetRatio` 0 and `kMaxPhases` 0, finds no underloaded PE and ends the step with no move, so the DistributedLB restart rows passed on the base 7 of 10 times at +pe 2.
- `BaseLB::pup` sets every balancer's name to "Unknown". With `+LBDebug 1`, PE 0 prints `[<name>] Load balancing step N starting` and `<name>> step N finished` (DistBaseLB.C:45-49, :305-310): a free, deterministic check that a family's own unpack ran (the base prints "Unknown" every time). It does not catch a missing base-class pup when the derived unpack sets the name. Leave the grep unanchored until a 2-process lcrun run is seen to print the line with no prefix.
- A forced imbalance does not make DistributedLB move for certain: it seeds `rand` from the wall clock (DistributedLB.C:92) and gossips to two random neighbours (:236-240), and at +p4 an overloaded PE 0 that hears of no underloaded PE donates nothing (:285-288). Run such a row 30 or more times before adding an abort on "must move".
- Uninitialized-field fixes (not run; from glibc and clang behaviour, not read in this tree): `GLIBC_TUNABLES=glibc.malloc.tcache_count=0:glibc.malloc.perturb=254` fills every new malloc block with 0x01 (tcache skips the fill, hence `tcache_count=0`), so a bool reads true and an int reads 16843009. macOS `MallocPreScribble`'s 0xAA reads as false through a clang bool. The fill applies to every allocation of the runtime: show the head passing under it before putting it in CI.
- restart_manual_lb's `CkStartQD` abort (restart_manual_lb.C:41, :50, :87-91) cannot be used with DistributedLB, which ends its gossip by quiescence (DistributedLB.C:160-162).
- The in-memory checkpoint does not pup groups (ckmemcheckpoint.C:713-714), so a change to a group's pup is reached only by a disk `+restart`.

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- For a "computation runs while messages flow" test, list the PEs blocked in the long entry method, then follow one message. A ring over all PEs stops at the first blocked PE. Keep the traffic on PEs that never block, and count messages inside the measured interval.
- A test that skips when a feature is absent cannot detect that the option enabling it broke. Compare the skip condition with what a broken option produces.
- On classic, CI runs the whole DIRS list of `tests/charm++/Makefile`; the only MPI-SMP job is `mpi-linux-x86_64` (MPICH; `make test` runs `smptest` when CMK_SMP=1). The Open MPI job is non-SMP.

From reconverse#428 + charm#4626 (a poll source in the scheduler, 2026-12-23):
- "Work already pending at start-up" is a standard shape for any scheduler hook.
- When a test has a "feature not active" branch, check that some run line requires the feature to be active, and that the branch does not return before checks that apply there too.

From reconverse#428 + charm#4626, second round (2026-12-23):
- `CthYield()` from a handler suspends the PE's main thread and starts a stand-in scheduler loop: a one-line way to test any per-loop state.
- When mutating a source file to check a test, confirm in the build output that the file was recompiled: two edits within a second of the last build gave the previous mutation's result.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- For a C wrapper over a tested C++ protocol, make the matrix object kind x hook the call is made from (construct, unpack, destruct, deliver, plain callback), not the protocol's shapes. Both runtime defects came from that matrix.
- If the test itself maintains the "object is gone" counter, try the mutant "the delete does nothing": some assertion must fail.

From message mode S1 (+region_messages, 2026-12-24):
- For "does the test prove the event happened", check which counter each assertion can be satisfied by besides the event under test (kDestroys came from the teardown alone; nothing showed a transfer in flight at the balancer migration).
- When a mode switch turns abort lines into skipped lines, look for another public call that rebuilds the same hazard in the new mode (.local contribution inside CkPut).
- Check that a new test target actually runs in CI (grep .github for it), not only that it exists.

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn 0fa22a56a, later #4627, 2026-12-23):
- A Python port of a standard-library-only balancer header (`DiffusionWithin.h`, `DiffusionFlow.h`) checks itself if it first reproduces the author's measured per-step move counts. After that it answers "which shapes still move" and "is step 0 worse" without a build. Here it found the `recvLoad` formula error (valley 4.5/12/12: 1.158 at step 0 against base 1.053; 12/6/12 with load-2 objects stuck at 1.2) and the churn that remains above one object per PE (#4631).
- For a check built from round-based plan variables, write each term with its round index: values received at the start of round K, flows sent in round K, flows received in round K. The sign of the last term was the defect.
- Minimal graph where a neighbour sends back in the last round: a valley whose degree exceeds its heavier neighbours'. With fixed-size ghost messages, `+LBDiffusionNumNbors 1` on 3 processes builds 1-0-2 deterministically (equal bytes list the lower id), so process 0 is the valley.
- For a "stay unless strictly better" rule in a least-loaded placement: if staying is allowed only on a minimum-load PE, the load multiset equals the base's after every step. That settles balance quality for that half with no run.
- A unit mode that builds its own object and calls the new setter itself (`-selectcheck` calls `setImprovementCheck`) cannot fail when the balancer stops calling it. Mutant A (delete the wiring in `acrossProcess`) survived here and again in the v2 branch; add an integration row whose debug output shows the check acting inside the balancer.

From charm#4609 round 2 (synchronized resume by default, c5706be03, 2026-12-24):
- Comparing head and base CI logs for one row's "event happened" output found a coverage loss with no run of our own. Download both with `gh api repos/charmplusplus/charm/actions/jobs/<id>/logs` (the base commit's push run works), then grep the fallback line ("did not run") and the per-test summary counts. The MetaLB async_arrival row reached its "arrival on a resumed PE" check 2-3 times in 60 steps on base and 0 times in 300 at head, and passed both times.
- When a default changes from mode A to mode B, list the rows that ran in mode A before (those without the flag) and check that each one's diagnostic still fires. A test that prints a line and passes when its event does not happen is where the loss hides.
- For a refusal added at two sites with one shared grep pattern, check which site each abort row reaches first, from the order in which the test program creates objects. The only P52 row made a region before a counter, so the `newCounter` check was never reached.
- An expected value computed from the flag under test (`_lb_args.syncResume() ? a : b`) cannot detect a flipped default. Find the rows that pass an explicit expected value.

From charm#4609 round 3 (4deeedb1f, 2026-12-24):
- For a mutant that loses a race only sometimes, look for a runtime counter the guarded branch increments; persistent's `CkPersistentMigrationCountsHere()` has one per hold kind. A counter assertion at `ckJustMigrated` turned a 50% detector into a 100% one (`heldArrivals`, already used by `region_errors.C:490`).
- A narrowed abort grep is safe only if the first abort is fixed. A local `insert(onPE == CkMyPe())` constructs inline (`insertElement` is `[inline]`), so the element inserted first on the main chare's PE is the first to abort.
- A timer-gated diagnostic needs a delay option and a "reported" getter to be testable: the test polls the flag (not a time) and then releases the hold itself (`+LBStallReportDelay`). `ReadyMigrate(false)` in the same entry right after `AtSync()` holds a balancer's move with no race (meta_lb_test -ahead).
- An abort row whose fallback path aborts with a different text still catches the removal of the new check, as long as the grep targets the new text (the restart abort against `lbApplyAsync`'s).

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2 68109b28f, later draft #4643, 2026-12-24):
- Write room and capacity as algebra on the converged rounds before choosing rows. Equal final loads give room = out + q_n >= quota, and a single-neighbour sender has room = 2 x capacity, so every 2-process first-order row is blind to a "lowers the larger load" check. Only 3+ processes with concentration or unequal stops reach it.
- A 3-process step-0 model (rounds, concentration, uniform selection; about 80 lines of Python) is credible once it reproduces the PR's measured row; it then sweeps thousands of `-blockweights` settings in seconds for rows that kill a wiring mutant. Perturb the inputs of each candidate row by 1e-6 relative (verifier's rule): the first proposal, T1' (0.125/1.5/1.5), sat on two exact ties and stopped telling head from base under the perturbation; 0.125/0.875/1.125 (base 7 migrations, head 6) survives it.
- A symmetric row cannot catch an index mix-up. T1' had two equal senders, so reading the final loads in arrival order (`nborFinalLoad[tempItr]` for `[pos]`) gave the same values; an asymmetric row with each neighbour's value grepped in order does catch it.
- A mutant that differs only with message arrival order needs many sampled lines. Grepping one process's line caught the arrival-order mutant in 3 of 10 runs; grepping the six step-0 planned-load lines of the 6-process row (identical in 30 runs of correct code, 15 with `+randomized_msgq`) caught it in 10 of 10.
- The author's multi-run `+LBDebug 2` logs answer "which rows reach the new branch" with one grep for nonzero counts, without a run.
- (message mode round 2) When a test is skipped because its data check races, check whether the failing runs prove the hold under test occurred; relax the data check instead of skipping. A test that waits for an event before going on can make the event happen in a quiet state: count the element's state at the event. A poll entry that re-sends itself does not order queued messages behind it; a spin inside one entry does.
- (region-repair, 2026-12-24) Before crediting a test, list the plausible narrower versions of the fix ("only when no record is left", "only the first entry", "skip one kind") and check each mode against them; a mutant table against the test's state settles it without a build. For a use-after-free caught by a field check, compare the field's offset with what the allocator writes on free (glibc tcache next at 0, key at 8) to know whether the abort is certain on Linux CI.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, slots claimed on demand, dump format 5; round 1 at bb963b6c4, round 2 at 9ac731811, 2026-12-24):
- `CkMarshalledCLBStatsMessage` is packed even when sent to the same PE, so 1-process rows test the pup; the process count changes only the transport.
- A disk restart builds every group through its migration constructor, and `LBMgrInit` does not run. The mutant "claim only in the normal constructor" ends in a certain null write at the first use after the restart (`hello.C:293`), so the restart row kills it without a grep; follow the unclaimed value to its first use to know.
- For "X claims at the first collection", test a configuration in which nothing else claims the same thing: with `+LBDump` also claiming, the `freeze(false)` mutant survived.
- An identity check written as `CkAssert` checks nothing in an author's `--with-production` runs (CI's -g builds keep it); write it with `CkAbort`.
- `simulationRead` runs in the first LB step and then calls `CkExit` (CentralLB.C:768, :1904-1968): a `+LBSim` row's `work()` output is the read-back only.
- A version gate shared by writer and reader (`_lb_version > 4`) passes any same-build round trip under an off-by-one mutant. Only a file written by the base build tests old-format reading (a 1-2 KB fixture from a base `+LBDump 1` run).
- `vector<T>` pup rebuilds each element from a value-initialized temporary (`pup_stl.h:150-153`), so "set the pointer to null on unpack" in `T::pup` is an equivalent mutant for vector members.
- A multi-field layout check (total size and per-slot offsets): a size-only mutant needs a row with equal size and a different claim order (row `order`: PE 1 claims the position slot before the record).
- Only a row in which objects stay on their PE shows a value left behind in a per-object store (`flip`: the hook answers true at one step and false at the next).
- A refusal's reason and remedy are claims to test: a GPU build refused its own `+LBVersion 4` dump for inline records it did not have, and pointed to lbsim, which refuses every GPU-layout dump.
- A transfer path that no in-tree balancer runs can be reached by a test balancer that derives from the unregistered base (`extern module HybridBaseLB;` in the test's .ci). HybridBaseLB's `ObjsMigrated` runs only with SHRINK (>= 4096 PEs).
- plan.py `classify()`: a branch touching any file outside docs/, tests/ and src/ck-ldb is "other": x86 runs TEST_DIRS, the other jobs run SHORT_DIRS, and Windows builds TEST_DIRS on PRs without running them. A new directory outside SHORT_DIRS runs only on x86 at PR time; check before crediting macOS, arm or Windows runs.

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- A test built on a preloaded libc shim: put a read counter in the shim. Assert "the test's own calls == N" as the interception check and "calls inside the function under test == 0" as the identity check. That replaces a time-difference check (which broke Kale's rule) and catches a clamp-style wrong fix (old clock plus `max(last, now)`), which a "never goes back" check passes.
- Mutants for a change of timer source: the system clock through the new API (system_clock), the old clock plus a clamp (needs the counter), a timer that reads the old clock on some calls only (needs a loop of armed calls), double vs time_point subtraction (indistinguishable when the clock counts from boot).
- The CI toolchain is in the base commit's push-run job logs (`gh api .../actions/jobs/<id>/logs`, grep "Image Release", "gcc (Ubuntu", "openmpi-bin"); Anvil's glibc 2.28 / gcc 11 is far from ubuntu26 / gcc 15.
- Whether libstdc++'s clocks go through a preloaded shim: `objdump -d $(g++ -print-file-name=libstdc++.so.6)` from `<_ZNSt6chrono3_V212steady_clock3nowEv>:` and look for `clock_gettime@plt`.
- gcc's dynamic ASan runtime aborts when a preloaded library loads first ("does not come first in initial library list"); set `ASAN_OPTIONS=verify_asan_link_order=0` in the test's ENVIRONMENT.
- Anvil debug allows two pending jobs per user, and the angles of one review compete for them; the orchestrator should assign the slot. Standalone reconverse with `-DRECONVERSE_TRY_ENABLE_COMM_LCI2=OFF -DRECONVERSE_TRY_ENABLE_COMM_LCW=OFF` fetches nothing and builds a single-process test in about a minute (fine on a login node).
- 2026-12-25 (charm #4653): for a numbering or mapping rule, ask which rows give a different result under the obvious alternative rule; here 1 of 15 did, and a Charm++ test that took the runtime's own map as the truth could not fail at all.

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
- Addition to the C2a-5 `addReceiver` note, to test a "hold the PE's load-balancing barrier" protocol deterministically: register a receiver with `CkSyncBarrier::object()->addReceiver` (or `LBManager::AddLocalBarrierReceiver`). `atBarrier` calls `checkBarrier` inline (cksyncbarrier.C:118-124), so right after the PE's last `AtSync()` returns, "receiver not yet called" means held. In the receiver, read the PE's own counters for what must have happened before the join (acknowledgements, messages applied). With owner and origin on one PE this kills no-hold, early-release, early-acknowledgement and missing-recheck mutants with no timer.
- Addition to the reconverse queue-order note, for an exact order on one PE: a counter whose action has a low priority (1000) puts its message-mode puts behind every default-priority message; expedited self-sends go to `CsdSchedQueue` at INT_MIN (ck.C:1910-1918); persistent's Converse control messages go to the urgent queue (`CmiSyncSendAndFreeUrgent`, ckpersistent.C:434). Together they order report, then any default-priority test entry, then the put, which builds "acknowledgement owed while X happens" shapes (migrate, delete, re-insert).
- Across two PEs of one process, a spin inside one entry on the receiving PE, released by a poll on the other PE that checks an exact runtime counter (`detachesDeferred`) or a test hook, makes "urgent reply before thread-queue report" deterministic. The poll's own self-sends run after any cross-PE message already in that PE's thread queue.
- Before crediting a randomized detection rate, count how many times the line runs per CI run and in which tier (here 4 identical one-process runs per full run, 0 per PR run). Check the PR's own CI log for `TEST_TIER`; a full-tier-only line runs only after the merge.
- A counter incremented next to a guarded call (`stepBarrierHolds++` beside `hold()`) does not prove the call took effect. Observe the guarded object itself (here the barrier's receivers).
- When a check is repeated in a later function (`originArrayGone` at two sites), the earlier copy is an equivalent mutant for the visible event. Look for its side effect before calling it untested or redundant, and check that something reads that side effect: here the balance it keeps out of `stagedOwed` matters only for a region whose Converse destroy has begun (verifier correction; `dataLate` runs only for a missing or destroying region or counter).

### 2026-12-25, reconverse#185 (neighborhood seed balancer, 8fc4941..8a48b6f)
- Test a balancer with repeated small bursts of leaf work, not only with a tree or one large burst: in a tree, loads move by 2 or more and reset stale records. `seed_waves` failed at the second burst; `seed_tree` passed throughout.
- A property the algorithm needs of a generated structure (connected graph) can be tested without the runtime, for many sizes, in under a second.
- A check that greps `nm` output of a library linked whole shows linking, not registration: ask which source change would still pass. `+balancer <name>` with a main chare that exits at once is a cheap registration test, since an unknown name exits with 1 (charm#4657).
- Replay a scheduler table for ALL combinations of busy queues, not only the pair the PR reports: that showed the task queue's drop from 7 to 1 turns of 64 (reconverse#433).
- A stacked reconverse PR (base not main or next) runs only the advisory Charm++ job, not `ci.yml`, and changing the base does not start it: a push or close and reopen does. `ci.yml` builds only the static library.

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- Tree shape is not visible to the members of an array section: `CkGetSrcPe(msg)` in the entry method gives the member's own PE, not its tree parent (measured 2026-12-25, reconverse-darwin-arm8, 2 processes x 2 PEs, CMK_SMP_TRACE_COMMTHREAD 0; an earlier version of this note said the parent). A test built on it passed with and without the fix. To check a shape, print or count in the manager.
- `CkMulticastMgr::rebuild(CkSectionInfo&)` forces a rebuild without migration. Pair it with a check that the entry pointer changed: it does nothing, silently, when the root is not ready.
- Within one host the tree is capped at the number of processes, and one process is always flat. At 2x2 every factor >= 2 (and <= 0) gives the same tree; factor 1 at 2x2 is the cheapest CI shape that tells factors apart.

### 2026-12-25, charm#4653, section commits (rescale)
- For state sent ahead of an event that can still be refused, write the sequence refused, changed, then carried out with a different receiver.
- A test that is expected to be postponed must check the cause in the reply: a postponement for another cause gives the same count.
- Switch each fix off, one at a time, and run the cases named for it. A case that did not run (lock busy) is neither caught nor missed; report it apart.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- For a test of "the runtime learns X after one message", wait for quiescence between the first message and the rest. The reply can overtake the notice.
- For a "the first constructor takes it" rule, test a class with two parents of that kind: `CBaseT2` runs the `Chare` constructor twice.
- When a send function uses -1 for "held", check which old or uninitialized handles can hold -1.
- When a test header says something "must" happen, check that the PASS condition counts it; here one counter was only printed and the nested chare was not counted.
- Compute a table's capacity bound from its shrink rule. Here it is an exact value once the table is empty, while the test's bound was one that a table that never shrinks also met.

### Miss, 2026-12-25, charm#4651 (DiffusionLB passes; reviewed by the set 12-25)
- The 8-process passes row pinned `cut 3072 bytes` in four greps, a count taken on macOS arm64. Linux CI prints 3584 in every pass (ratio 6:7 in every DiffusionLB row: recorded message sizes differ by platform), so the 2p and syncft jobs failed from the first CI run. Fixed in 791c20a32: match any cut, and check that it never rises across passes.
- Step that would have found it: for every number a new test pins exactly, ask what it is made of. Loads set by the test and object counts are portable; byte counts of messages (envelope and header sizes), pointer-sized fields and anything timed are not. Pin the order or a ratio instead, or compare against a value the same run computes.

- 2026-12-25, reconverse efa-put-delivery: a provider that orders one connection (tcp) can still show "message overtakes write" when the two go on different LCI devices. The put follows the owner's RMR device, the message follows the sender thread's device (initThread). Size each existing test's messages against the protocol limit (Converse header 24 B, so persistent's 48 B messages were injectable). ctest's PASS regex list matches any one, so put the event as a FAIL negative. Before proposing counter-based tests, check whether an abort would already make existing tests fail (verifier preferred the abort here).

### 2026-12-26, charm#4674 round 2
- To test "X is counted while in flight", first compare the started and finished sums at quiescence: no control over timing is needed, and a missing count on either side shows.
- To hold one runtime message deterministically, register a wrapper for `_charmHandlerIdx` on the receiving PE with `CmiNumberHandlerEx`, keep that envelope and pass all others to `_processHandler`. Install it after `_initDone`, which registers the handler again.
- When a fix saves and restores state around a constructor, ask for a test whose constructor runs the scheduler.

### 2026-12-26, charm#4675 (TreeLB speed units), own fix
- Exact-arithmetic models of the strategy (Python, from greedy.h/refine.h) found which inputs separate the fix from single-site mutants; then check each mutant against the built test. Keep only cases whose expected result does not depend on priority_queue tie order (libc++ vs libstdc++).
- For "the measured value cancels" arguments, look for exact ties in the inputs (equal integer loads, a final max/avg of 1.000): float rounding of t*s/s can tip a tie, so a count bound with a margin is not proof. Drop or rework such rows.
- `Proc::populate` sets only the background; a fixed-input test with background must call resetLoad(), as LBStatsMsg_1::fill does.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- For a hop-count rule, list each sender class (element's process, home's process, third process; with and without an entry) and write the hop count at each PE. This shows which process count reaches the branch. Here a third process without an entry is required, and a warm-up ping removes the case.
- When a protocol stops reporting an event, list each later event that relied on the report (death, re-creation, bound insertion, leaving the process) and test each one directly after an unreported event. A reported event in between hides the defect.
- A spin that orders messages on one PE does not order them against another PE's queue. For "handled there before X here", send a second message behind the first and spin on its flag.
- `COMMON.md` says other tests never run 3 or more processes. That is out of date: `lbsweep`, `model_load` and `async_arrival` have 3-process lines. The pattern for running one once per CI run is in the `async_arrival` Makefile.

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- When a new hold sits beside an existing mechanism, check whether another hold cause already keeps the element (.local's localIssued -> counterLanded false -> Contributions hold); choose a completion option that adds no other hold (.done).
- A test gate parking "the step after the device copy" cannot show a hold that protects the copy itself (the source read); migrate in the same entry as the transfer instead; with the mock fill the freed source with a marker in the destructor and do not free it (mockAllocDevice hands a freed block of the same size back at once).
- The mock runs all of a PE's streams in one FIFO and lands copies two polls after issue: "waits for work already queued on the stream" is testable by queuing a mock copyAsync into the source just before the transfer; not which stream.
- For a refusal with early returns, compare each with the manual's and the matrix's wording of the rule.
- Under message mode the AtSync(0) side of a join rule needs a CentralLB strategy: TreeLB (RotateLB, STEP) aborts on AtSync(0) arrivals (TreeLB.C:523-530).

### 2026-12-26, charm#4609 round 5 (-hold K resume-together test)

- For a "no PE resumes while a move is held" test, max(epoch) over PEs proves the default (together) side. The per-PE side needs a check at each held move's destination: when two counting sites feed different destinations, the minimum stays K as long as either site still works. Read the destinations on the holding PE from `work[i].ckLocal()->getCkLocRec()->lbOrderedTo` and append a per-PE epoch slot to the same reduction.
- After charm#4609, list the values each mode reads. DistBaseLB's per-destination arrival count (DiffusionLB `arrivalsByRank`, DistributedLB `migrates_expected++`) is read only under `+LBNoSyncResume`, so only no-sync rows can test it, and no-sync rows usually assert only "some PE resumed".
- A test that checks state at quiescence (`CkStartQD` before the step) cannot run with a balancer that calls `CkStartQD` itself (DistributedLB.C:153-156). qd.C:178-183 sends every pending callback at one detection, so the test's callback runs at the balancer's own quiescence, before any move is ordered.
- Counting duplicate runs: `$(RUN_PROCS)` rows inside an ungated `ifneq ($(RUN_PROCS),)` block run identically in every step that runs the directory. For lbsweep that is four steps per PR (x86 1p and 2p, syncft 1p and 2p). Dropping the prefix turns the 1p duplicates into one-process runs, which is the only shape where sync_resume_check's `checkResume` checks landed moves.
- Before crediting a restart row with "the restart resets X", check whether the per-step entry point resets X too (DistBaseLB `LoadBalance` zeroes the arrival counts at every step). If it does, the restart-reset mutant is equivalent.

### 2026-12-26, S1b round 2 (device regions under +region_messages; delta 9162d4bde..b9518096e)
- The reconverse mock is polled only while the PE has runtime device work outstanding (CmiRegionDevicePoll returns at t_outstanding == 0): a mark copy queued by the test is never run when the code under test issues no runtime copy, which makes "waits for the stream" checks deterministic for 0-byte puts and gets (refines the 12-16 note).
- For state recorded "at the order", list every way the record can be missing when read (made after the order, none at the order) and test the fallback branch.
- For a counter that drives an abort, pair each increment and decrement with a test: the abort test covers one increment; a "destroy after .done" must-pass test covers the decrements.
- Bound elements share readiness through CkLocRec::ReadyMigrate, so a partner's blocking AtSync reopens a closed window; an "unjoined + window closed" shape needs a non-bound element.
- A deleted element's persistent record leaves rec->persistent at its destructor, so code that walks rec->persistent at a balancer's order never sees one.

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- For a PE-to-device mapping change, tabulate per GPU host size which lines tell the old and new rules apart before crediting a run:
  - On a 4-GPU host every run with 3+ processes has D = 1 and computes what base computed.
  - Clamping with P >= 2 and D >= 2 needs 6+ GPUs; V % P != 0 with D >= 2 needs 5+.
  - A 2-GPU host never gives a 2-process D = 2 run.
- A fix whose old failure is an out-of-range `std::vector` index is detected only by undefined behaviour. Report the runtime's value (slot, pool size) per PE and check it by bus-id group: the slots of a device's n PEs are exactly {0..n-1}, and n <= slices. This needs a small public accessor, because the generated proxy code copies `CkDeviceBuffer` and the user never sees `event_idx`.
- Peer-access observable without timing: `cudaDeviceEnablePeerAccess` on an already enabled pair returns `cudaErrorPeerAccessAlreadyEnabled` (HIP: `hipErrorPeerAccessAlreadyEnabled`); clear it with `hapiGetLastError`. Pair it with a `+gpunopeer` line that expects success. Keep it off +gpushm lines, since `hapiIpcMemLazyEnablePeerAccess` can enable pairs.
- Job-isolation tests for a renamed shared-memory segment: plant a decoy file under the old name, and under the name without the step, before the run, then check that it survives. This is deterministic and needs one job. Concurrent job steps depend on timing.
- `hapiLBDeviceMemory`'s `commFree` is 0 exactly when a device has no communication buffer (devicemanager.h:70): a public observable for "this device had a representative".
- The fallback counter `CkRdmaDeviceTakeCommFallbacks` is per process and taken with exchange. With several concurrent senders, sum every sender's take after its sends, with no per-PE reset.
- When an author's job script (run.sh) runs lines that the committed Makefile lacks (rr+shm send, 1-process +gpushm), say so: GPU-site `make test` runs later will not include them.
- Reconverse requires `+pe` divisible by the process count (convcore.cpp:910 at e1eeada), so uneven PEs per process cannot reach HAPI. Uneven processes per host can, through srun -n 3 -N 2.

### 2026-12-26, seed-local-first (process-first seed balancer, own change before its PR)

- For a balancer with levels, run a burst of exactly P seeds and a burst of exactly one process's PEs. The first shows whether the levels still reach everyone, the second whether the preference exists. Large bursts and trees hide both.
- Ask which one-line mutant ("the new level is always empty") passes every new test. Here it passed all of them.
- For exact counts across processes, use only the first wave, or a property that late reports from other processes cannot break.

### 2026-12-26, charm#4656 round 6 (merge of next with #4648, and a72e7a1f1; head db934082e)
- When a merge adds a mode-dependent grep (MSGMODE ? text A : text B), check which CI tier runs each side; a side reached only by a full-tier target (test-messages) is never reached by the PR's own CI.
- For an abort whose text says "at a step or outside one", find the site that sets the flag it reads and the migration kinds that reach it; if the path is shared, the gap is the matrix claim, and one migrateMe mode closes it cheaply.
- An expect_abort line whose test prints the same text as its skip (an error-checking-only refusal) passes without reaching the code on a production build: check CMK_ERROR_CHECKING in the build the author ran before crediting a local pass.
- To check that a re-pairing is harmless, read Converse's pairing for idempotence first (reconverse pairedCounters find-before-push).

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- For a "wait, then call again from the completion" fix, the second early return is reached only with two waiting items (two elements, or two arrays sharing one id).
- For a deferred destroy at the end of a completion function: list every later statement touching `this`, and every earlier step whose order the docs promise; a mode with a buffered message is the only reliable detector of a reorder (freed reads are silent under glibc).
- A buffered array message is counted created but not processed, so a QD handshake hangs in any mode that buffers one: poll the runtime's own flag with a self-re-sending entry plus a watchdog.
- When a test hook keeps work out of the QD count, check whether the test's QD steps would ever fire in a real run, and state which window the hook does not produce.

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a fix of the form "decrement under a flag, act at zero", name one mutant per part: a test whose deleted holder is always the last one, or never the last, cannot see the == 0 guard; one whose deleted holder always holds a registration cannot see the flag guard.
- A dynamically inserting array that never gets a doneInserting keeps every PE's AtSync barrier off with no timer; destroying it one PE at a time (CProxy_CkArray(aid)[pe].ckDestroy(), QD between) puts chosen PEs in "kick recorded while off".
- CkSyncBarrier::object()->stepInFlight() is a public in-test check that a PE is inside its step.
- Under TreeLB a deletion inside a step can never fire the barrier (startedAtSync still true): only a creation or beginInserting registration can be the last one released when an element or kick waits.

### 2026-12-26, fix for charm#4687, round 2 (held arrival report for zero-copy pup arrivals; direct-call aborts)
- For a report held per arrival kind, ask for every kind, including "not counted" (-1), what holds the next step.
- For an exemption set that guards an abort, run the remedies the abort's text names: they are the only shapes that reach the exemption.
- When a delta changes a value only one balancer family reads (the move ledger: DistBaseLB under a synchronized step), check +balancer on every line; a test-defined DistBaseLB with a source-step check at QD kills the mutant.
- A test that loads no balancer cannot test what is reported to one.
- The periodic timer is re-armed in LBManager::ResumeClients, so under synchronized resume a held report stops every PE's next periodic step, and QD can be reached.

### 2026-12-26, charm#4684, independent first round by the recharm session (held messages and insertions; head 9d5fc12c7c)
- Treat each clause of a compound guard as a separate mutant and find a test case that reaches each one. Here two of three clauses of `home != CkMyPe() && (remote home || policy != buffer)` were reached by none.
- handleUnknown forwards a small message with a known id straight to the home and sends no request. A "stale answer to the sender's request" shape needs an index without an id in the sender's process (hashed kind), or +messageBufferingThreshold 0.
- A by-index answer for a re-created element of the same id loses the epoch compare (0 vs 0) and leaves another process's stale byMessage entry. A second send after the re-creation tests that state.
- A one-time CcdCallFnAfter watchdog on a PE that later spins cannot fire. Put the watchdog on a PE that never spins, or bound each spin.
- For "does the N-process line add a shape", list the PE and process of every actor in each case. Here `third` = PE 2 was in process 1 in both 2x2 and 3x2.

### 2026-12-26, own fix before its PR: reconverse seed-count-messages (waiting messages count as load)
- When a load measure starts to include work that cannot move, test one PE with much of it beside IDLE PEs (3 or more PEs); with 2 PEs nobody can be starved.
- A busy PE without timing: messages that enqueue themselves again keep the queue length constant, so exact counts can be asserted.
- After swapping one source of a static library for a mutant, build the test target, not only the library: otherwise the old binary runs and the mutant seems to pass.

### 2026-12-26, charm#4684 round 2, independent later round by the recharm session (head 1a63d3917f)
- For a per-record flag read at a death notice, git grep its setters; a single setter in insertElement means migration and restart lose it; then write the move-then-die sequence as a test row.
- When a fix changes a forwarding rule, recheck older cases that passed only because of the old detour (case 12 here).
- The randomized scheduler ignores expedited priority, so it produces "notice before update" orders; a _charmHandlerIdx wrapper produces them deterministically.

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- For a re-check added at a resume, list both branches of the function it calls (empty PE: kick epoch; PE with clients: client epochs) and name one narrow mutant per branch; a test whose held PE has no element reaches only one.
- To get a client into the next step before its PE resumes with no kick: create it on a resumed PE, migrateMe (TreeLB does not count it), AtSync on the held PE, keep other PEs' step elements out until after the held PE's resume; check at QD resumeEpoch() +1 and stepInFlight() true.
- For a test depending on per-PE resume, check origin/next for a different default (synchronized resume there) and copy the sibling tests' guard; otherwise the merge into next shows as a 900 s timeout.

### 2026-12-26, charm#4684 round 3, independent later round by the recharm session (head fe0402b681)
- migrateMe is a message the element sends itself; a message released by createLocal is ahead of it in the queue. For a constructor that migrates, list that queue order before crediting a "first lives move" shape.
- When a per-round count depends on the random queue, sum it over the rounds that share indices; the total can be exact.
- With a fixed +randomized_seed, an order that needs randomization (here "notice before update": updateLocation is expedited, reclaimRemote is not) may be near-fixed on a given CI shape, so a measured loss rate does not give a pass probability.

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- When a test hook parks work, list which function issues the work in parked and in normal runs; an ordering rule inside the normal issue loop cannot be tested by parked tests; check whether any unparked test has more than one operation per batch.
- On reconverse, LCI submit polls after every get post (comm_backend_lci.cpp:988-990): the realistic inline completion is an earlier get completing inside the issuing loop; for pup_buffer the same-process and zero-length branches of CmiIssueRget are never reached.
- To steer completions to another PE's thread: destination on rank 1 and +backend_poll_thread 2 (with one LCI device thread 0 is the device poller).
- CMK_USE_CMA is not defined in reconverse: cross-process pup_buffer on one host always uses RDMA gets; +noCMAForZC changes nothing there.
- For a counter-width fix, work out the base's behaviour at each boundary before crediting a line (one-byte count passes 256 by wraparound).
- A test that starts its final quiescence only after the last expected event hangs when that event is lost: start the quiescence right after the release and assert the count in its callback.

### 2026-12-26, charm#4684 round 4, independent later round by the recharm session (head 5a5cbe1689)
- A second sender per index (two requesters racing for one demand creation) found three real defects under +randomized_msgq in 8/8 seeds after three static review rounds had passed the protocol; propose the two-requester shape for any approve-once creation protocol early.

### 2026-12-26, charm#4698, independent first round by the recharm session (head 9d584324da)
- To test "runs from the scheduler, not inside a deletion", use the group table: during CkArray::ckDestroy -> ~CkLocMgr the array's branch is still in the table (~IrrGroup clears it at delete this); a barrier receiver checking CkLocalBranch(id) == nullptr kills the inline mutant deterministically.
- On recharm the x86 1p and 2p runs are separate jobs; grep both job logs for `testrun(reconverse).*<test>` to count shapes per job; confirm a test does not run on Windows at PR time by a `build <dir>` group with no `1p <dir>` group.

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For a fix that skips NULL or removed entries in a table walk, check where the test puts those entries in table order: entries created last cannot kill a "stop at the first NULL" mutant; create the destroyed collection before a live one.
- A count placed after CkLocMgr::reclaim's "record still in use" early return (cklocation.C:4589-4593) misses element deaths of bound arrays: for any refusal or ledger fed from reclaim, run a whole bound array destroyed while its partner lives.
- debug-charm.C compiles only with --enable-charmdebug, which no CI job uses: report changes there as "compiled nowhere in CI".
- AMPI never destroys a whole CkArray (MPI_Comm_free destroys one element per rank), so AMPI does not reach group-table NULL handling.

### 2026-12-27, reconverse seed balancer, statuses on a timer (own change, for #185)
- When a clock limits a message count, recheck every "count below N" test: the clock may now keep it below N whatever the tested code does.
- Test a timer from both ends: a period longer than any run leaves only the immediate events, with exact counts; the smallest period makes every check a new period. Neither depends on machine speed.
- When a delta only renames options in the tests, the base commit is the "old behaviour" mutant, and its passing suite shows that no test tells the two apart.
- Miss of the earlier rounds: a test that orders "A sent before B" across one idle round is not valid under +randomized_msgq when both can wait in the same pool. Two rounds make it valid. Repeat such tests with several copies at once (0 of 600 alone, 1% with three copies).

### 2026-12-27, charm#4657, independent first round by the recharm session (head 392187cd49)
- When a PR changes a runtime default, grep the tests for `if (...Collecting...)`-style guards around assertions: those tests keep passing while their checks stop running (section_migrate 28/33).
- Check .github/ci/plan.py to see whether the job that holds a new guard runs for the file kinds the guard protects (shared=False for ldb-only PRs).

- 2026-12-27, charm#4675 round 2: for an overflow fix, give the base failure per ISA (x86-64 float-to-int gives INT_MIN, arm64 saturates at INT_MAX), so the test fails on both (a hang on x86 CI, a quality check on arm64). Look for the window where each term fits but the sum does not (three groups at speed 442-644: two moves each under 2^31, their sum over it). Turn a quality-only row into an identity check by grepping an exact debug line (`NodeSetLevel: incoming=0 outgoing=5000000000000` under +LBDebug 2), after checking that the value is exact in float and printed once.

### 2026-12-27, #4687 r7 (rule version, branch zc-pup-destroy at 3f96347ffe; own fix before its PR)
- Windows compiles every TEST_DIRS directory on every PR with MSVC (plan.py `win_build = FULL`; two jobs in reconverse-ci.yaml), even where it runs none: grep new test sources for POSIX-only calls (posix_memalign, unistd.h, sleep) and copy the runtime's `#ifdef _WIN32` pattern (pup_util.C, alignedAlloc in converse_internal.h).
- Extends the round-2 "run the remedies the abort names" note: run each remedy twice, with a one-element record and with a bound record. When a per-record walk clears a per-element flag just before calling user code (resumeIfParked), the bound partner's flag is still set.
- For a manual promise "X runs after Y" (ResumeFromSync after ckJustMigrated), a per-element flag set in Y and checked in X kills a reorder mutant that every data check passes.
- When parking holds a window open, every expected-abort mode is deterministic. Then check which PEs' parking each mode releases: a later migration to a PE still parking ends the run at QD with that arrival incomplete, and its data is never checked.
- For a quiescence count added on a message with no deterministic test: a hook that holds the message, plus the processed-count difference around running it by hand (`CpvAccess(_qd)->getProcessed()`), separates the revert from the fix without a timer.

- 2026-12-27 (charm#4710): for a depth counter keyed on "inside call X", list calls inside X that never return or run a nested scheduler (CkExit runs CsdScheduler(-1)); a message-based removal processed there sees the depth above 0. Deterministic row: ckDestroyLater() then CkExit() on PE 0. With no balancer, LBManager::InvokeLB resumes inline and a one-element PE is handed back by AtSyncWait: a cheap non-loop route; fail fast with a CkStartQD callback, not a timer. (CkExit inside ResumeFromSync on PE 1 hung at the base on reconverse: use PE 0.)

### 2026-12-27, charm#4688, independent first round by the recharm session (head 36bdb7f1b8)
- Before crediting a vendor-specific path in a HIP run, grep HAPI_HAS_* in hapi_portable.h: a Frontier probe can watch for a call HIP never compiles.
- Check every per-site visibility variable against machines/*.md (an exported ROCR_VISIBLE_DEVICES does not reach Frontier srun steps); a -dpp style guard turns a lost shape into a FAIL on both trees. Review a Frontier/cluster task's TASK.md as part of the PR review when the PR depends on it.
- On V=8 hosts, uneven runs of PEs per device need p not divisible by D: use 2x6, since 2x3 clamps to one PE per device.

### 2026-12-27, reduced rescale port for 9.0 (rescale session, static)
- When a port drops a commit that changed a default, list each process-wide flag the default hid, and compare its value on an old process with that on one that joins (command line, pup, state message).
- A test registered only when a feature is detected needs a CI assertion that it was detected: `ctest -R` does not fail when one of its patterns matches nothing.

### charm#4656 independent round 1 (2026-12-28)
- To see whether a PR's full-tier lines ever ran: `gh run list --workflow reconverse-ci.yaml --branch <head> --json event`. On recharm, a push to next runs the full tier.
- A target that re-runs the suite with a flag added through TESTOPTS repeats every line that already carries that flag. Count the literal-flag lines.
- `gh run download <nightly> -n ci-results-<job>`, then results.tsv column 6, gives a directory's seconds per platform without a run.
- For a test that ends at quiescence: if the runtime counts a destroy in QD, a destroy that never completes turns a silent mutant into a watchdog failure.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- Deterministic "put in the buffer, note not taken": the receiver's arrived() keeps the note's bytes without calling event(), which the runtime treats like an SDAG-buffered note. Carry the bytes in the element's pup and rebuild the message with `CkDataMsg::buildNew(len, data)` to take it after the receiver's own migration. Main orders each step by replies and checks "the next put is not done" at quiescence: hapi callbacks are counted in QD and a put waiting for a credit is not, so the test reports the hang instead of hanging.
- Runtime mutant without rebuilding Charm++: compile the modified .C with the flags in `<build>/src/ck-core/CMakeFiles/ck.dir/flags.make` through `<build>/bin/charmc` from `<build>/src/ck-core`, and pass the object on the test's link line (`make LD_LIBS=<obj>`). Compare `nm --defined-only` of the object and of the archive member; if the lists are equal, the member is never linked. Three variants took 70 s on a Delta login node.
- Credit arithmetic: follow the queued put through onCredit, which issues on any credit, so an off-by-one count shows at the second put after the reply; a test needs two more puts. In a two-process one-host layout credits come through the shared-memory word and pollShmCredit issues only if credits > 0, so the same defect fails one put earlier there (verifier correction); a job script that greps one abort text must accept both.
- Delta gpuA40x4-interactive: `sbatch --test-only` gave 08:53-09:10, then the submitted job estimated 14:24-15:20 (48 jobs pending, 8 running). While a job of yours is pending there, `--test-only` is refused (QOSMaxSubmitJobPerUserLimit). Check `squeue -p <part> -t R` and `-t PD` before trusting an estimate.

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- Applicability for a deletion: grep the removed names at head and base, and at the reconverse pin through the main clone (`git -C <worktree>/contrib/reconverse` fails in a detached worktree). Also check whether the removed lines held `#if` branches of a build CI never runs (CMK_LBDB_ON=0, conv-mach-nolb.h, is built by no workflow).

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- An empty `actions/runs?head_sha=` list means no run was ever triggered at that commit.
- Read the tier each make line inside a job forces, not only the job's environment.
- For binding tests, read every +showcpuaffinity line in the CI log for duplicate PUs.
- MISS 2026-12-28 (charm#4727, single review): the review did not check the written record against the reader's parser (the Projections AsciiLineParser): the note record lost the space after its length, so a trace with a note no longer opens. Step that would have found it: for a change to a log or file format, check one record against the consumer's reader, or run the reader; a test that greps for the text anywhere in the line passes on an unreadable record.
- MISS 2026-12-28 (ckcheckpoint.C, defect from 2003): CkPupPerPlaceData sets numObjects = 1 on unpack on every PE but 0, so after +restart a group created on a PE other than 0 reuses a pre-checkpoint id and silently replaces that group. It was found only when tests of state after a rescale created new objects after the restart. Step that would have found it: tests of state after a restart (or a rescale) also create new groups, nodegroups and arrays from PEs other than 0, and check ids and values, not only the old objects' data.

## 2026-12-28 charm#4717 round 3
- When a fix's only effect is a printed line, grep the head's CI output for the line's absence; a row that does not grep for it passes on the base (inpoint).
- Before trusting a "started after the counts" mode, find where the counts are read: CentralLB reads a step's rescale values at each PE's step end, after MigrationDone, so a hook in PE 0's MigrationDone is early for slower PEs. Two abort sites with one text need distinct suffixes before any row can tell them apart. A one-process row can isolate the later site.
- To reach a `pe >= CkNumPes()` guard after a restart: built-in maps recompute when unpacked; only maps that keep a PE table or count in their pup (ReadFileMap, Simple1DFileMap) reach it. ckpt_restart's MapElem ping loop is the cheapest place to add one.
- A proposed "deterministic" sketch must be checked against which PE reads the value and when; the verifier rejected one that depended on two more messages arriving before other PEs' reads.
- `gh api repos/<o>/<r>/actions/jobs/<id>/logs` plus the `##[group]Run` line numbers map each row to its job step.

## 2026-12-28 charm#4734 round 2 (P77)
- Run each documented remedy in every phase where its hook runs: ckJustMigrated runs inside CkRestartMain (resume -> callArrived) while _inrestart is set, so the manual's remedy failed at a restart.
- Grep every mode value a test program defines against its Makefile rows (grouppup was defined and never run).

## 2026-12-29 reconverse#185 round 4
- For a flag-guarded early return, first show which mutants are equivalent per shape: in one process the process level equals the PE's own load, so only a multi-process run tells them apart.
- "PE X has run a check after message M": send a probe after M from the same sender and wait on X's CcdPROCESSOR_BEGIN_IDLE (the registered scheduler sets idle only after a full sweep).
- When a flaky row is fixed by an option, check the sibling rows without the option for the same cause; before crediting a CI regex, check whether another job already runs those tests with the same build option.

## Miss, charm#4717 (found by Ritvik 12-29)
- Two shapes no row had: (1) destroy an element, rescale, insert the same index again, then send from every PE (hashed ids); (2) a custom map with i % n computed in pup, plus a join, with all-to-all sends counted. Random tests that reuse indices across rescales (Ritvik's) found (1) in 6 of 43 runs.

### 2026-12-29, rescale in GPU builds

- A test element with device state needs a rebuild on a non-migration unpack, or every checkpoint line of the test fails in a GPU build.
- Before crediting a GPU balancer or memory test, find who sets `gpuPupSize`; without it the memory contract does nothing.
- For a "refuse or batch" planner, check an unavailable PE as the source of moves.

## 2026-12-29, charm#4726 round 3 (CkChannel attach() hold)
- `getCkLocRec()->migrationHolds` and `pendingMigrateTo` are public: a test can assert that a hold was taken and that a migration was asked and deferred, instead of inferring it from message order.
- Write one mutant per place that releases a hold (each answer path, retire). Taking the hold before the request makes each mutant fail whatever the answer's timing.
- reconverse polls the urgent queue before CsdSchedQueue, so an urgent reply can overtake a local `ckEmigrateCounted` queued earlier: check any test that assumes "the move message is queued first".
- 2026-12-30 (rescale-map-check): for a check that compares a sample, compute by hand which objects are in the sample for each common form of the checked function (cyclic `i%P`, block `i*P/N`, constant), for P to P+1. PE 0's elements are the ones a block map moves least, so a sample of PE 0's elements passes a stale block map; the test used a cyclic map and hid it. For "created before the join, used after", compare each built-in class's migration constructor with its normal one: missing `CkpvInitialize` calls crash on a joined PE.

### 2026-12-30, charm#4745
- For a sampling check, compare each row's compared-array sizes with the sample cap: if every stale array is no larger than the cap, "sample the first n" is an equivalent variant on every row.
- For a reset extended to "every X", look at removal-only rows separately: a stale map whose answers agree on every PE, plus the modulo wrap, still creates each index once; only a placement assert tells old from new.
- Before accepting "no test: needs a map file", grep the tests for the map class (megatest arraymaps writes ./mapfile for Simple1DFileMap and ReadFileMap).

### 2026-12-30, reconverse#445
- A malloc-threshold change can be tested without timing: compare mallinfo2().hblkhd across one malloc sized between the two thresholds.
- Only CmiPrintf honours ++quiet; check new default-on startup lines.

## 2026-12-30: a pool that must be emptied (msg-rescale-donepool)
- To make "dropped without destroying" fail deterministically, run with reconverse's `+counter_table N` at the exact per-PE peak of counter indices. Count the peak from every creator, not from the test source: a CkRegion built with a callback makes a Converse counter (ckpersistent.C newCounter from the region path), which a grep for CkCounter in the test misses. `+counter_table` bounds indices ever allocated (`nextCounter`), reused first-in-first-out from `freeCounters`; regions have their own fixed limit. (The angle proposed 2; the verifier counted 3 and recommended 4.)

### MISS 2026-12-30 (charm#4747, #4745): cross-build restart
- A shape to list whenever a .ci entry or a pup() on the checkpoint path changes: a checkpoint written by the base build, restarted by the head build, and the reverse (2 and 3 PEs). CI never runs two builds, so this needs a manual or cluster run. Rescale did it by hand and found both breaks.

## 2026-12-31: a per-transfer resource sized by +counter_table (charm#4750)
- Derive a `+counter_table` bound from the order of events, not from a run: when the next transfer is issued only from the previous transfer's callback, and the callback runs after the destroy, the per-PE peak is (owners' own counters) + (transfers one round issues), independent of queue order and of `+randomized_msgq`. Confirm with T = peak - 1 aborting every time; where the measured peak is below the bound (gets: fires pushed with CmiPushPE run ahead of queued fetches), say so and keep the bound.
- List every creation site of the resource (ckpersistent.C: localOf for direct put and get, putMsg, handleGetReply) and check one row reaches each; a single shared destroy point means a leak cannot depend on the path, but a row per creation site is what shows it.
- "Excluded at the rescale point" is checked by tracing where quiescence detection counts the object as created (qdIssued for a direct local counter with an action; CmiCounterContribute in message mode; for a message-mode get, the request and reply messages before the counter exists) and as processed (fireHandler), against ckrescale.C pointCheck's paired entry when g_changes and reconverse's queued-message check.
- A `delete` of a heap slot in a counter action is not caught by any CI row; only an ASan build (hunt.yaml) would. Say so rather than add a test.

## 2026-12-31: permanent ids across a rescale (charm#4674 round 3)
- For ids made as base + PE, write per row the bases, the key, P, and the home by the rule and by the obvious wrong rule; a row where both agree tests nothing.
- A uniqueness test needs a different number of new objects on each PE: with equal counts, some wrong bases still give distinct ids.
- A mutant that passes shows which condition hides it: "cache not cleared at a rescale" passed while the object's home had also left, because the range test on the handle came first. Vary who leaves (maker, holder, both).
- A process that joins a rescalable job runs its init calls as PE 0 of a job of one: `CkMyPe() == 0` code in an initproc routine runs there too.
- A default-constructed proxy is not zeroed in production builds (`CProxy_Chare()` sets it under CMK_ERROR_CHECKING only): do not use one as "no value" in a test.

## 2026-12-31 (charm#4674 post-merge; R53)
- A test that polls an internal counter before its next phase (briefsGone) shows a window the program cannot see. Ask what the runtime decides inside that window: here it was the P73 refusal at the rescale step.
- For a changed operator==, check that tests compare two different representations of the same object, not one value with itself.
- When all abort rows fail at the sender, look for the receiver-side abort with a different text.
- For the joining process (PE 0 of a job of one in _initCharm, above), list every CmiMyPe()==0 file write and every option clamped against CkNumPes() on the first pass.

## 2026-12-31, charm#4726 round 4 (CkChannel)
- When a new abort sits on the path a test was written for, check that the test's own failure paths are still reachable: chanattach's M132 verdicts became unreachable once retire() aborted first, so its comments and failure text were stale.
- Check that new test rows are in a scheduled run (site lists, release-testing), not only in make test of a directory CI only compiles.
- Lock-free queue tests (reconverse#452): name the queue length at which each fence matters and check that the test reaches it (carry the length through two rounds by hand); ask whether the test passes if the function under test always returns 'nothing'; start growing indices just below 2^31 and 2^32.

- 2027-01-01 (charm#4777): for an "order-independence" change, look for a mode where a handshake removes the remaining dependence (lbsweep `-trigger 1` starts QD before each step), then diff sorted decision lines of a plain and a `+randomized_msgq` run; leave counts of transient events out of the diff. In DiffusionLB a receiver-PE change matters only through CkNodeOf, so only 3+ process rows can test it; check the process count of every row cited as coverage.
- 2027-01-01 (reconverse#454): to check "the atexit handler runs before static destructors" without timing, use a file-scope object whose destructor prints, plus a FAIL regex. reconverse deletes the comm backend in one-process runs, so backend-only code needs 2+ processes (or a registration outside the backend). LCI picks its PMI-2 client only with PMI_RANK set, never under CI's mpirun. A directory-wide SKIP_REGULAR_EXPRESSION covers every executable there: check that each prints the line, and register a test that proves the skip after the property is set.
- 2027-01-01 (reconverse#454 round 2): for skip tests, pair an "otherhost" row (the skip fires) with a CI check that nothing skips on a one-host runner (grep ctest's "The following tests did not run:" block for `(Skipped)`); either alone misses one direction. Against a static libreconverse, a test-file static is destroyed after the runtime's statics: a deterministic hook for "after teardown". OpenMPI 5 prints `prun:proc-aborted-strsignal` when a rank dies on a signal.

- 2027-01-01 (reconverse#454): for "X is never freed or unmapped at teardown", normal exit cannot catch a revert (ranks > 0 sleep in ConverseExit and never touch shared state). Use a test-file static destructor (static libreconverse: link order makes it run after the runtime's statics) that calls a public API reading the object; an unmap faults, a freed heap object usually does not, and in a shared build the check is vacuous. To show a registration rule dropped nothing, compare per-job test counts between the PR's CI run and the base's last run.

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- For new per-PE state set at a step's start and read at its resume, the rescale shapes are the `shrinks` and `expands` rows (rescale/Makefile) in the new mode; lbrescale rows are no-op rescales and never change membership. `sendState`/`RescaleStateMsg` (ckrescale.C) is the full list of what a joiner learns; `git grep rescaleRenumber` lists the callbacks renumbered at a shrink.
- For a check "no entry method of an array element during X", list ArrayElement's runtime entries in src/ck-core/ckarray.ci (ckDestroy, recvBroadcast, ckEmigrateCounted, ckEmigrate, ckDeviceChannelControl, ckPersistentControl, ckPersistentData) and ask whether the runtime can send each during X.
- For each clause of an exemption in a new abort, find a row where the clause is false and the event still happens. A `CkCallback` to a parameterless array entry sent from a `CkSyncBarrier` begin receiver is delivered through `invokeEntry` inside the step deterministically; count the deliveries inside the step. An `[inline]` call to a local element never reaches `invokeEntry`, so it tests nothing there.
- "Messages in flight at the start" exemptions: in one process under FIFO, a message pushed before the contribution that leads to the start is always ahead of the start's broadcast on the receiving PE, so only a held-envelope hook (the `_charmHandlerIdx` wrapper above) reaches the exemption deterministically.
- To test that a shrink renumbers a stored callback, put the callback on the last PE: the unrenumbered send is then out of range and reconverse aborts in every build ("Destnode N out of range N"). A callback on a middle PE silently reaches the wrong branch and needs an identity check in the target.
- For per-step state a joiner must receive, build two mutants: no pup at all (hang), and the flag without the callback (the joiner aborts through the invalid-callback check, with a misleading text).
- A disk checkpoint is written only when no PE has `stepInFlight()` (`CountMigrations`), so an unpack branch that clears step state on restart is an equivalent mutant.
- A check moved from the owner's handler to the caller needs two rows: caller in its step and owner not (aborts on the caller); owner in its step and caller not (passes; hold the caller PE's own start message with a `_charmHandlerIdx` wrapper). Give each symmetric half of such a check (region and counter) its own rows.

## 2027-01-01, charm#4783 (MPI interop numbering check)
- To force an interop numbering mismatch: `env LCT_PMI_BACKEND=local` under `mpirun -n 2` (LCT's local backend reports rank 0 of 1, so reconverse runs each rank as a one-process job: CmiNumNodes() is 1 against a communicator size of 2). Add `--bind-to none`, or "Multiple PEs assigned to same core" aborts first (cpuaffinity.cpp). Grep CmiAbort's Reason text: the test's own CkNumNodes()==size check also exits nonzero, so an exit-code row passes with the runtime check deleted.

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- When commits relocate Makefile rows between tiers or blocks, list the rows of each target at both commits (awk over the target's lines, sort, diff) and check that the PR tier still runs each shape; here the S1b device rows reached only the full tier.
- For a commit that names the mutant its new row kills, check whether an earlier row already kills it (the PR-tier migrateMe ring killed "zero staged bytes when po->epoch>0"); if so, the new row needs a mutant of its own (here the atSync-branch hold, reached only by timing).
- A self-sent entry that polls `pendingMigrateTo` gives a timer-free "ordered and held" point for a deterministic hold row.
- An empty `gh run list` for a branch means its full tier never ran; dispatch the workflow with tier full before the merge.
- The mock device operations cannot show which stream was waited on, nor a runtime stream on a non-current device; stream-order checks need a real GPU row.

## 2027-01-02, charm#4784 round 3 (quiet steps)
- For a check compiled only with error checking, read the build line of every scheduled run that lists its rows, not only CI's. CI's -g builds never reach a row's "skipped (no error checking)" branch; release-testing.md's production build (run 6, `--with-production`) only reaches it, so the documented GPU run tested none of M147's checks.
- When a delta repeats a check family in a second subsystem (regions' checkNotQuiet, then channels' chanCheckNotQuiet), carry the earlier round's "one row per checked call site" finding over to the new sites.
- For a "call only once X has happened" rule about an asynchronous operation, list every callback the operation delivers to an element (data event, source done, credit) and which of them X does not order. On the channel pull path the source-done callback waits for the receiver's DONE (`done_cbs`, `onDone`).
- For a rule such as "done must run on PE 0", enumerate the callback kinds (`peField` in ckcallback.C) and give every form the manual allows a must-pass row; rows that use one form only (a main-chare entry) pass a narrower check.
