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
