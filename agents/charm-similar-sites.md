# charm-similar-sites: techniques

- #4167 changed the two inline `CmiHandleMessage` calls in `enqueueNcpyMessage` and left four more in the broadcast path of `ckrdma.C` (filed later as #4363). Grep for the call AND for its wrappers and for code paths that reach it (forwardZCMsgToSpecificElem delivers directly too).
- State the pattern as a rule first ("an entry method must not run inline inside a send or a post call"), then search for every place that breaks the rule, not only for the same text.
- Trial 2026-12-03 (blind, on #4167, #4355, #4348): found #4363's four sites and the group-branch missing QdCreate (#4286, filed by Ritvik 10 days after #4167 merged) on #4167; both forms of #4364 on #4355 ("check that every decrement of either counter is followed by the completion test").
- To find completions running inside progress(): start from `ncpyDirectAckHandlerFn` call sites in reconverse conv-rdma.cpp and follow `CkRdmaDirectAckHandler`'s opMode switch.
- For "returns 0 instead of abort" changes: grep every caller AND the helper call on the line before (e.g. `GetObjHandle(dbIndex)`), which can fail first. For "the object died" rules, check slot reuse in the registry (LBDatabase reuses the last freed slot) and whether the lookup compares identity.
- For a change in how an event is reported to balancers, compare every balancer base (CentralLB, DistBaseLB, HybridBaseLB, TreeLB) for how it counts the event.
- For a new `CcdCallOnConditionKeep(CcdPERIODIC_*)`, check reconverse `CcdNumTimerCBs`/`CsdPeriodic`: one permanent timed callback makes every PE run the timer heap every few scheduler iterations.

## From live runs 2026-12-03 (#4379, reconverse #360)
- Compare the GPU and wall-time branches of each registration path line by line; a condition that gates one branch only (NoteDeparture's gpuTriggerOn()) is where a sibling is missed.
- `git grep -nE "metabalancer->|getMetaBalancer\(\)->" <sha> -- src` lists every runtime call into MetaLB; check each element event (created, arrived, left, resumed) has its update.
- For "is this mask/state the one the launcher set": list everything that can run before the read (libraries' constructors, MPI_Init in interop, OpenMP runtimes at load), not just the runtime's own earlier code.

## 2026-12-04, reconverse region-r (pre-PR)
- When a change exempts one source of contributions from a count (region-r: `landedBase` keeps migrated contributions out of the destroy's landed count), list every other new path that feeds the same word and check that it also feeds the matching expected count. That found the CmiCounterContribute defect (V1, later reproduced).
- For a "a late X aborts" claim after an object ends, list every in-flight context that holds the raw record pointer (region-r: `PutCtx/GetCtx::local`), not only the lookups by index and generation.
- For a create-from-state validity check, enumerate the reachable states for each flag combination (region-r: CMI_COUNTER_AUTO_REARM implies one round open).
- reconverse's LCI backend calls a local completion in three places: `localCallback` for posted operations, and `op.localComp` for `PostResult::done` in both `submit` and `postPending`. Check all three when auditing "raised once, lowered once".

- 2026-12-04 (#4389 port, guard renames): a small script that prints the enclosing #if stack for each line matching a pattern turns "is X only reached under the vendor macro" into one command. For which macros charmxi sees, read the .ci file's own #include lines first: charmc preprocesses .ci with cpp -P plus only command-line -D/-I (charmc:1953), so a .ci that includes conv-mach-opt.h sees every build macro whatever ci-files.cmake passes. Before trusting a claim that two copies of a header (charm and reconverse) agree, check include order inside the reconverse sources and which copy is installed into the charm build's include directory.

## 2026-12-04, charm persistent-m1 and Q11 (pre-PR)
- charmxi's delivery forms for "registered when delivered as an entry method parameter" rules: marshalled parameters are PUPed in `_call_` after `CkCallstackPush`; an array `[inline]` call to a local element is a direct C++ call (xi-Entry.C:667-670, copy constructor, no PUP); `[local]` is a direct call; array parameters `T a[n]` are memcpy'd and cast (xi-Parameter.C:15, 512, 1043); threaded entries start with `CthResume`; group and chare `[inline]` build a message. persistent-m1's targets were unregistered on the second and fourth routes (verified).
- Running-object rules: `git grep -n CkCallstackPush` and `git grep -n -- "->call("` find code that runs an object without making it current (TRAM's `ArrayMeshStreamer::localDeliver`); then grep other readers of `CkActiveObj()` (ckdevicechannel.C `chanActiveRec`) to see whether a new scope mechanism should cover them.
- Pack/unpack symmetry: grep `IS_MIGRATION|IS_CHECKPOINT` and pair each pack site with its unpack site (ckmemcheckpoint.C packs with no flag and unpacks with IS_CHECKPOINT).
- For a "used only on PE X" check on a copyable object, list every path that writes the per-PE tables the object is in (Q11: `retire()`, called from `operator=` and the destructor), not only the API entry points; a missed erase on the wrong PE leaves a stale pointer in the right PE's table.

## From the #4382 fix review (2026-12-05)
- For a per-element count of a broadcast transfer, list every place an element joins the delivery set (primary localElemVec at preprocess, forwardZCMsgToOtherElems with epoch == k, peer ranks via CmiForwardMsgToPeers, ALL_DONE at localElemVec[0], bringUpToDate on creation or arrival) and check the counting set uses the same test.
- A new deferral splits a store and its use that ran in one call: look for state stamped from the store inside that window (ckElementStamp) and for the delivery set shrinking inside it.

## 2026-12-05, reconverse #360 round 2 (4e833fe)
- When each group chooses between its own placement and the host-wide placement, check whether the host-wide branch counts processes of groups that kept their own. Work two groups with masks of different sizes on one host by hand.
- When a notice moves from "every affected process prints" to "PE 0 prints", list launches where PE 0's process is unaffected but another is.
- reconverse's CmiNodeSize(n) is CmiMyNodeSize(): per-process sizes are uniform, so group decisions can differ only through masks.

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- To list every way a group-table entry reaches "ready, object NULL" (destroyed), grep `setObj(`, `delete .*ckLocalBranch|delete .*CkLocalBranch` and `delete this` in group classes, then read the destructors those deletes run. Found CkLocCache deleted in `~CkLocMgr` (cklocation.C), and CkIO's `BufferNodeMap` (`unregisterArray`) and `ReadAssembler` (ckio.C).
- For a "the drop counts like delivery" claim: pair each case of the `_processHandler` switch (ck.C) with its `ck->process()`. Then grep `QdProcess` inside entry methods (TRAM counts per item, NDMeshStreamer.h) and list state the message carries for other operations (piggybacked device acks, resolved only in `CkRdmaDeviceIssueRgets`). A drop at lookup matches neither.
- For a "a destroyed group is never needed again" premise, read the deletion rule of every shared group: `CkLocMgr::deleteManager` deletes when this PE's `managers` is empty, and a bound array is added there only in its constructor; `CkArray::ckDestroy` deletes `mCastMgrID` whatever its owner (`setMcastManager`). Then work a bound array's creation message arriving after its sibling's destroy.
- `git grep -n "_groupIDTable" <sha> -- src` lists every group-table walk; check each for the NULL-object test. ckmemcheckpoint.C redefines `CKLOCMGR_LOOP` without the `obj &&` test that ckcheckpoint.h has.
- recharm CI runs only the directories in `TEST_DIRS` of `.github/workflows/reconverse-ci.yaml`, not `tests/charm++/Makefile` DIRS. Check that a PR's new test directory is listed there.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- For a rule about sends from a PE that has no branch of the group yet, list the charmxi-generated paths as well as the runtime APIs: `grep -n "ckLocal()\|ckLocalBranch()" src/xlat-i/xi-Entry.C` finds the `[inline]` stub (`ckLocal()` before `ckSend`), `[local]` and `[aggregate]` (`ckLocalBranch()->getGroupID()`).
- For a check that looks up an entry by a dependency id, note which table it reads: `CkGroupID` carries no group/nodegroup kind (charm.h:242-257) and `isGroupDepUnsatisfied` reads the group table only. Grep `doc/` (persistent-family-design.md has a SpECTRE inventory) for programs that pass a nodegroup id to `setGroupDepID`.
- A drop inside the dependency check reaches entry-method messages as well as creation messages: `CkAllocateMarshallMsgNoninline` (msgalloc.C:159-168) copies `CkEntryOptions` dependencies into any marshalled call, and CkDyn (ckdyn.C:674-676) sets one on every non-section message.
- When a deferral changes from "re-queued at the back of the scheduler queue" to "performed inside the creation handler", compare its new order with what `CkReadyEntry` re-queues in the same call, and with stamps taken at re-issue (`prepareCtorMsg` -> `ckElementStamp`).

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- For a floor or reservation that counts owed work, find where the per-object amount comes from and whether anything sets it by default: `git grep <setter> -- examples tests benchmarks` (here `setGPUPupSize`: no caller; `_lb_psizer_on` never set true). Warnings that always print "owed ... 0" are the hint.
- When a port moves one consumer of a datum to a new source (arrivals moved to the device ledger), grep the other consumers of the old source (the floor still read `lbGpuPupSize`), and any second copy that is cleared differently (`LBObj` clears with the loads, `CkLocRec` never).
- For a non-waiting free added beside an ordered variant, list every free entry point (`hapiFree`, `hapiFreeAsync`, `hapiFreeMigratable`, `CkDeviceFree`, `hapiDevPoolFree`) and check that each has an ordered form that accepts the pointers its users hold (arena-interior pointers).
- For "excluded because it waits on X", list every consumer of the buffered state: `nextPe` is consumed by `checkBufferedMigration` and by `CkLocRec::MigrateToPe` (TCharm `allow_migrate`); the new flag was set on one only (V6).
- 2026-12-06 #4402: for "a late recipient gets it from the store" rules, list late recipients by cause: migration arrival, creation stamped on another PE, zc-pup arrival, and residents behind because an earlier transfer on their PE is still running (exists even for stable-locations arrays).
- Post API size rule: transfers copy min(posted, source), but later copies from the primary's buffer use the source size. Grep `memcpy(` near `srcSize|.cnt` in ckrdma.C and xi-Parameter.C (#4361 class; #4402 added a third).
- 2026-12-06 (reconverse #360 r3): for "one PU per core" claims about `getPUListForAutoAffinity`, a 60-line Python model of its queue-per-depth traversal answers each topology shape in seconds. The property fails exactly when the container is the cores' parent, because the container's children are queued in the container's own queue.
- 2026-12-06 (reconverse #360 r3): when a fit test changes its unit (CPUs to cores), check the unit of the grouping key too: groups were still keyed on exact CPU sets, so processes on sibling threads of the same cores formed separate groups and shared a core.
- 2026-12-06 (reconverse #360 r3): for "groups decide differently" conditions, recall `group_pes = processes x CmiNodeSize`: unequal process counts per mask matter as much as unequal mask sizes. Check the package-branch `node_rank % package_count` numbering against the launcher's distribution (block:block versus cyclic).

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- For an admission test `reach >= need + floor`, check that each term on the right is counted the way the reach counts growth. Work it with the default 256 MB arena and a block of one unit: arena doubling (`bytes < need*2`) makes a block S above half an arena grow 2S, so a floor counted in bytes admits arrivals after which the owed departure cannot grow its arena and aborts.
- When a function written for one context gets a new caller (`lbCheckWaitRelease`: arrival, now a dropped move), diff it against its sibling (`ResumeFromSyncHelper`) and test each "no need to do X because Y" comment against the new caller.
- Configured versus effective sizes: `grep -n "ChunkBytesConfigured\|chunkBytes()"` shows which code uses the rounded chunk (the reach used the configured one, growth the rounded one). Check whether a failed operation's side effects are undone (pool segments are never released).
- For a callback that cannot be cancelled and holds a raw pointer: `git grep -nE "CcdCallFnAfter|CcdCallOnCondition" <sha> -- src`, compare each pointer argument with the groups that can be deleted (the #4399 notes above), and check the destructor for a cancel and reconverse's converse.h for whether one exists.
- For "out-of-memory aborts say what ran out": grep `hapiCheck\((hapiMalloc|hapiMallocHost|hapiHostAlloc|cudaMalloc)`, `fprintf(stderr` followed by `abort()` in hybridAPI, and wrappers that abort (`CkDeviceMalloc`), with their runtime callers.
- When a doc commit changes the manual's advice for an API, grep the API names in the headers (hapi.h, hapi_portable.h, pup.h, ckrdmadevice.h): developers read those comments, and they are rarely updated with the manual.
- 2026-12-06 (reconverse #340): when a PR adds a wait to a push path, grep the backend for its rule about code run inside callbacks (comm_backend_lci.cpp `g_in_progress_callback` and the comments near it). CommRemoteHandler runs every PE-queue push that arrives from the network under the device lock, so the wait runs there too.
- 2026-12-06 (reconverse #340): when a queue changes from "count after enqueue" to "take a ticket, then store", completed pushes stop being visible once an earlier ticket's slot is still empty. Grep the scheduler comments for drain-completeness promises ("drained before the sweep") and list the poll-until-empty callers (`git grep -n "CsdSchedulePoll()"` in both repos) to classify each.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- For a reservation counted "in the units the reach counts", check each branch of the reservation separately against what an admitted arrival's rounded-up growth leaves behind. A byte-sized entry is safe only where that leftover can hold the departing block: under buddy it can; for a vendor-allocator block and in vmm chunk tails it cannot. Work one example per branch with an empty pool and free memory just above the admit threshold.
- When a branch newly keeps state alive, list every unconditional cleanup earlier in the same function and follow the cleaned resource to its reader (`retireCreditSlot()` before the changed condition in `onCloseAck`).
- For a fix of the form "an element skipped at the resume gets X", list every early return of `ResumeFromSyncHelper` and ask which can see an element whose `commonInit` ran against the pre-resume stream (the third return, for an element that arrived during the step, also skipped `clearMetaLBData`).
- For a channel or migration fix, grep `doc/internals/` for the functions it changes, not only the chapter the commit edited. `ckchannel.md` came in through a merge and was missed.
- For a test said to exercise a call, compare the call's first guard with the test's state at that moment: `lbCheckWaitRelease` returns at `!lbStepPending` after an `AtSyncStart(0)` join.
- vmm packing: `placeIn` plus the tail-aware `grow` settles "how many chunks" by hand; blocks above half a chunk never share one.

## 2026-12-07, #4404 fix (local, base 6d11c5bae)
- For "every index is -1 after a resume", grep the per-index rings (`grep -n "total_count_vec\|max_objs_vec" MetaBalancer.C`) and check which function clears them. Only `ContributeStats` does, so a sample counted above the closed period index survives the resume.
- `git grep -nE "CcdCallFnAfter|CcdCallOnCondition|CcdPERIODIC" <sha> -- src/ck-ldb src/ck-core tests/charm++/load_balancing` covers both the runtime and the LB tests for the no-timer rule. Then read each callback's body: most are polls or prints. The ones to report set state, or order a test.

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- For a build-flag fix in one test Makefile (`-fPIC` for hipcc in hapitest), grep every Makefile that compiles with the same compiler line (`HAPI_ARCH_FLAGS = --offload-arch=...`) and check which of them any CI job builds. Seven more lacked the flag; the HIP CI job builds only four directories.
- For a vendor fix that removes readers of IPC-opened events, list every reader of an IPC-opened event in src (channels and CkDyn endpoints use mappings and local callbacks, so they are not affected) and check reconverse.
- After a vendor guard rename, check that every remaining old-vendor guard is truly vendor-specific (CUPTI, `cudaMemcpyBatchAsync`, `cudaStream_t` API forms).
- When load bookkeeping moves to keyed ordered sets, check that every write of the load erases and reinserts the key.
- Include the manual and comments next to the changed code: a change from polling to blocking makes the old wording wrong.
- For a deletion PR, run one `git grep -n -I -E` over the head with every removed identifier, the macro, the option name and its CMake template variable, excluding contrib/hwloc, ROMIO, memory-gnu-internal.C and openmp_llvm (their REALLOC names add noise); then the same grep on the reconverse submodule at the pin. Also grep pre-CMake build files (`src/ck-ldb/Make.lb`, `Makefile_lb.sh`) with `(^|[^a-zA-Z_])name\.(C|h|o)([^a-zA-Z_]|$)`; `\b` does not work in `git grep -E` on macOS (charm#4419).
- To clear "default build unchanged" for a removed `#if CMK_X` block, read each block with its `#else` at the base (`git diff -U6 base...head | grep -v '^-'` shows what is kept), and list separately the unconditional globals the PR removed and grep their readers at the base. `conv-autoconfig.h` defines every CMake variable (cmake/detect-features.cmake), so removing `set(CMK_X ...)` silently makes `CMK_X` undefined: grep the whole tree for `CMK_X`, not only `#if CMK_X`.
- `doc/check-migration-ledger.sh` diffs with three dots (merge-base to branch), so deleting files on recharm never makes it fail; ledger rows for deleted files need a manual check.
