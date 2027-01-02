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
- (charm#4423, 2026-12-07) For an entry-attribute rule ([expedited]), start from charmxi's isSkipscheduler() sites and list every generated call that takes opts; only four runtime functions test `opts & CK_MSG_SKIP_OR_IMM` (ck.C). Then list every re-send by a PE other than the sender, where the flag is lost because the envelope does not carry it: VidBlock::msgDeliver (every ckNew chare proxy is a VID), CkArray::recvMsg with opts 0, sendBufferedMsgs/releaseRetiredMsgs, the BocBcast within-node step, and CkCallback::send (copies only isImmediate).
- reconverse builds cldb.rand.cpp, not cldb.none.cpp (src/CMakeLists.txt); their local CldEnqueue paths differ.
- (charm#4433, 2026-12-08) When a vendor call moves from a ck-core file into hapi_impl.cpp, compare the macros each file defines before its vendor headers: hapi_impl.cpp alone defines CUDA_API_PER_THREAD_DEFAULT_STREAM / HIP_API_PER_THREAD_DEFAULT_STREAM, so any stream-taking call moved there changes what stream 0 means (legacy -> per-thread) with the body unchanged. "Moved verbatim" is not "preprocessed output unchanged". Confirm with `grep -n "define <call> *__CUDART_API_PTSZ" cuda_runtime_api.h`.

- 2026-12-11 (C2a-1): for "what survives a second pass of the start function", list the hook-and-release pairs that write the same slot (`grep -n "_bocHandlerIdx\|_charmHandlerIdx"` in init.C). Compare the value the release writes with the value the slot held at every moment the hook can run, startup included, not only after startup.
- 2026-12-11 (C2a-1): `git grep -p -nE "C[k]?pvInitialize\(" <sha> -- src` names the function around every Cpv initialization in one command, which separates startup inits from run-time inits (constructors). It matters on a second pass: reconverse's `CpvInitialize` keeps the cell on passes after 0.
- 2026-12-11 (C2a-1): for "the topology/affinity calls do the same on both passes", work each flag combination through `CmiInitCPUAffinity`'s survivor branch and `LrtsInitCpuTopo`'s early returns: default, `+setcpuaffinity`, `+pemap`, `+skip_cpu_topology`, `+ipc`, `+replay`, `+restartaftercrash`.
- 2026-12-11 (C2a-1): reconverse `CmiCopyArgs` copies the pointer array only (shallow), so an argv lifetime question is about that array; grep `=\s*argv\s*;` for stored copies.

- 2026-12-11 (PR B v2): when a new migration/destroy hook walks a shared table, check that it filters by message kind as its sibling hooks do (here p2pMessage), then check who owns each kind's envelope (broadcast envelopes are held by CkArrayBroadcaster and shared by local elements; performDelivery delivers inline on the original by default).

- 2026-12-11 (PR B r3): for a table rewrite, for each call that takes a table entry check copy vs reference and whether the callee writes back into the entry; a copy loses the write, a reference can be erased under the callee by inline delivery (found a 2021 broadcast-secondary pointer bug). Read a generated .def.h in the build directory to check charmxi branch rules (closure deref per branch).

- 2026-12-11 (postfix): in charmxi genCall the post branches are an `if (hasRecvRdma) ... else if (hasDevice)` pair; check every fix to one against the other. For non-nokeep entries (threaded, coroutine) CkDeliverMessageReadonly delivers a CkCopyMsg copy that keeps the zero-copy message type and re-enters the post branch.
- 2026-12-13 (#4487 fix): for a "registration replays early arrivals" rule, list every function the replayed immigrate calls (createLocal -> updateLocation -> homePe -> map->procNum) and match each against constructor lines that still run after registration (found storeCkArrayOpts after addManager, RRMap indexInit with default options; pre-existing).
- 2026-12-13 (#4489): for "freed when its count completes" in ckmulticast, list every handler that dereferences cookie.get_val() or rootSid.get_val(), and classify each as counted, causally before the freeup, or neither. Check roots with injected == 0 (retired or rebuilt before the first multicast). Also list holders that are not messages: section proxy copies (CkSectionID copies _cookie by value; only the proxy that sends, rebuilds or resets is updated) and element cookies refreshed by CkGetSectionInfo.
- 2026-12-13 (#4489): `git grep -nE "entry .*\((.*(Ptr|void ?\*|CkSectionInfo)[ ,)])" <sha> -- 'src/ck-core/*.ci'` lists the entry methods that carry raw object pointers; only ckmulticast does.
- 2026-12-13 (mcast-proxy-copy): for a change that gives one pointer field two meanings (CkSectionInfo::val: record in a proxy, entry in a tree), grep every outside reader: `git grep -nE "get_val\(\)|\._cookie|\.val\b|->val\b" <sha> -- src ':!<file>'`.
- 2026-12-13 (mcast-proxy-copy): then list the public calls taking a bare `CkSectionInfo&` (rebuild, setSection(id), contribute, CkGetSectionInfo) and which kind of cookie each caller can hold, including the cookie handed to user reduction-client functions.
- 2026-12-13 (mcast-proxy-copy): for cross-array sections, compare each proxy-facing function's loop over ckGetNumSubSections() with resetSection, which handles `_sid[0]` only.
- 2026-12-13 (mcast-proxy-copy): grep doc/internals for the old struct name as well as the chapter the commit edited.
- 2026-12-14 (mcast-home-root): When a change adds a message to a home/root PE beside existing ones, compare the .ci attributes ([expedited], [inline], notrace) with the messages it must stay ordered with.
- 2026-12-14 (mcast-home-root): When a call gets two branches (local and forwarded), compare who owns each pointer argument in each branch; grep tests for comments stating the old ownership rule.
- 2026-12-14 (mcast-home-root): For "a C-function callback is valid only on its PE", read CkCallback::send and pup per type: callCFn and resumeThread forward to onPE; call1Fn runs wherever it is sent.
- 2026-12-14 (mcast-home-root): Check every proxy-cookie path for the empty and NULL inputs the base loop tolerated.
- 2026-12-14 (C2, post-one-transfer-path): R1 audit (one transfer path): grep the low-level helpers (performEmApiNcpyTransfer(, performRgets?(, enqueuePostCompletion() in ckrdma.C. Every caller outside CkPerformRget is either the send path or a second copy of the post loop.
- 2026-12-14 (C2, post-one-transfer-path): R2 audit (size rule): list every source of a posted size and check each for narrowing and for its own size check:
  - the CkPostBuffer templates (count x sizeof, narrowed to int);
  - the generated buffSizes, computed after the post entry method, which takes size by reference and can change it;
  - CkPostedBuffer::bufferSize;
  - the device and CkDyn equivalents.
  The device path (CkRdmaDeviceIssueRgets) is the sibling a host-only size change misses (finding SS-F1, confirmed).
- 2026-12-14 (C2, post-one-transfer-path): for a library that posts on one object and sends from another (CkIO), compute both sizes for each case of the receiver's loop (first, middle, last, extra-bytes chare). Check the loop bounds for over-iteration.
- 2026-12-14 (C2, post-one-transfer-path): stale-comment check: git grep the removed test names and macros, and read the variables and comments that served the removed variant.
- 2026-12-14 (#4499 C2 round 3): For a "which form is this post" flag, list every writer of the flag (grep postAsync) and every path that copies the post struct into a waiting table (CkMatchBuffer, CkMatchNodeBuffer, CkPostPupElement); check the flag is set before the copy and that the generated mixed-form abort keeps inline and late from mixing.
- 2026-12-14 (#4499 C2 round 3): For "set only the pointer" rules, list every post entry method that takes the length by reference: `git grep -l -E "CkNcpyBufferPost|CkDeviceBufferPost" -- tests examples benchmarks src/libs`. jacobi3d was the only one writing the length.
- 2026-12-14 (#4499 C2 round 3): When a clamp guards a narrowing, check whether it sits where the narrowing happens or one call up (the public *Internal(size_t) functions narrowed while the templates held the clamp).
- 2026-12-14 (#4502 misc2 round 1): When a negative-index check excludes one parameter kind, compare the sentinel values: CLD_BROADCAST (-2) equals CK_DEVICE_DEST_UNKNOWN (-2), so a device send through g[CLD_BROADCAST] ran the unknown-destination protocol to several receivers. CkDyn's CkDynSendGroup/NodeGroup (zcRefuse for pe < 0) is the reference for which zero-copy kinds a negative index must refuse.
- 2026-12-14 (#4502 misc2 Q85): Before treating a public constant as an API to support, read its history: `git log -S"<NAME>" origin/classic -- src` showed CK_PE_ALL/CK_PE_ALL_BUT_ME were 1995 C-Charm internal broadcast codes aliased to CLD_* in 1998, never used on element proxies; `gh search code "<NAME>"` over public GitHub found them only in copies of charm.h. A survey of uses (tree, local app clones, GitHub code search, NAMD via a maintainer) settles keep/remove.
- 2026-12-14 (miss, #4502 misc2 round 1): the misc2 round-1 brief led the angles to treat g[CLD_BROADCAST_ALL] as accidental; the history check (classic, 1995/1998 commits) and a usage survey came only after Kale asked. Step that would have found it: for any change in behaviour of a public name, run the history and survey step above before recommending.
- 2026-12-14 (#4506 round 1): For any claim about a nocopy broadcast forwarding to peer PEs, check the envelope's message type at the call. Since f6eeac59f (2020), group and array nocopy broadcasts travel as BocBcastMsg or ArrayBcastMsg; peers are served by _processBocBcastMsg -> CldEnqueueWithinNode. forwardMessageToPeerNodes forwards ForBocMsg only. `git log -S"msgType == ForBocMsg"` plus `git show f6eeac59f -- src/ck-core/ckrdma.C` settles it in two commands.
- 2026-12-14 (#4506 round 1): CkCopyMsg (msgalloc.C:92) calls the message table's pack, not CkPackMessage, so it never converts CkNcpyBuffer pointers. For a rule about copies of send-done messages, list `git grep -n "CkCopyMsg(" -- src` and the charmxi-generated copies (the [exclusive] retry, xi-Entry.C:2310), then classify which a nocopy entry reaches.
- 2026-12-14 (post-docs-hints round 1): For a "release if registered" predicate, compare it with the condition that decides registration. isDeregReady (ckrdma.C:433-438) is regMode != UNREG && deregMode != NODEREG, which is true for NOREG, a buffer that was never registered, so CmiDeregisterMem runs on an unwritten layerInfo. Also read classic's version of the backend call for a skip lost in the port (ofi LrtsDeregisterMem skipped NOREG; reconverse CmiDeregisterMem does not), and check the broadcast root's release paths the same way.
- 2026-12-14 (reconverse G2 round 1): For a handle exported for a sub-range of an allocation, check that the size returned by the address-range query (cuMemGetAddressRange) is kept and compared with offset + bytes. A check of only the base, or of only the region's end bytes, accepts a region that spans two adjacent allocations, and a peer put past the first lands outside the mapping.
- 2026-12-14 (C5 device-post-hold round 1): When a change adds a hold to one delivery path, list every caller of the function that takes the hold and what each passes for the receiver: CkDyn calls CkRdmaDeviceIssueRgets(env, nullptr) (ckdyn.C:3074), and a null receiver skips the hold, so CkDyn device slots kept the defect the change fixed for arrays.
- 2026-12-15 (#4508 independent review): For "tracking keyed by envelope, ended when the generated wrapper runs", list every code path that replaces the delivered envelope with a copy between enqueue and release: `git grep -n "CkCopyMsg(" <sha> -- src/ck-core src/xlat-i` plus the wrapper assembly order in xi-Entry.C (preMarshall is emitted before genCall).
- 2026-12-15 (#4508 independent review): To turn "an entry is never ended" into a concrete scenario, follow the counter it feeds (CkMigrationStarted) to its readers: checkpoint MigrationCounts (needs started == lastFinished, so a permanent offset of 1 never settles) and the rescale point pair (ckrescale.C:54).

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-4) For a new built-in CCS handler, list every registration: `git grep -nE "CcsRegisterHandler[A-Za-z]*\(" <sha> -- src` in charm (the Converse-level ones are in `src/conv-ccs/ccs-builtins.C`; a pattern that excludes `src/conv-ccs` misses them), and the same grep at the pin in reconverse (`src/ccs`, `tests/ccs`). Reconverse `putHandlerRec` (conv-ccs.cpp) replaces an earlier registration of the same name with no message, so a collision is decided by startup order: initnode and initproc calls first (`enumerateInitCalls`), then mainchares in registration order (`LBMgrInit` first, since `_registerLBManager` precedes `CkRegisterMainModule`); a group created in a mainchare gets PE 0's branch inline (`_createGroup` -> `_processBocInitMsg`). Every other runtime handler has a prefix (`ccs_*`, `debug/*`, `LBObjLoads`, `CkPerf*`, `lv*`) or exists only with its feature; an unprefixed name registered in every run is the outlier (the PR then named its one handler `CkRescaleRequest`).
- (C2a-4) Survey handler-name collisions in local application clones without walking the charm clones: `rg -l -g '!**/charm/**' -g '!**/charm-*/**' -g '!**/recharm/**' -e 'CcsRegisterHandler(Fn)?\(\s*"(name)"' ~/software`; charm worktrees still appear and are recognizable by their `src/ck-ldb` path.
- (C2a-4) For "one reply per CCS token": grep `CcsDelayReply|CcsSendDelayedReply|CcsNoDelayedReply` across src; for a token stored in a request record, list every writer of the record's fields and check that each moves the record out before it replies. Reconverse rejects broadcast and multicast CCS requests on PE 0 for a handler without a merge function (`CcsImpl_netRequest`), so such a handler needs no broadcast guard.
- (C2a-5) `git grep -n -E "migrateMe\(|ckEmigrate\(|ckEmigrateCounted|ckMigrate\(|MigrateToPe\(" <sha> -- src` lists every migrate entry point in one command, CkDyn, TCharm, ckcoro and the control-points redistributor included.
- (C2a-5) When a change adds a second kind of deferral to a migration request (a rescale window beside migration holds), list every path by which a request takes effect later: the original message (`ckEmigrateCounted`), the hold resume (`_migrateResumeHandler` -> `resumeDeferredMigration` -> `emigrate`), the `nextPe` buffer (`checkBufferedMigration`) and binding wrappers (`CkDynMigrateMe`). Check each against the new deferral, and check what each deferral does with the other's pending state.
- (#4512) For a "later request replaces earlier" rule, list every early return in the request's path before the deferral point (`emigrate` returns on `toPe == CkMyPe()` before its hold test) and ask whether a no-op request (a request to stay) should still cancel a pending one. Compare with a sibling deferral (C2a-5's `deferForRescale` stored the own PE; the hold path dropped it). #4512 then made a stay a request.
- (C2a-5) For a field packed "with the migrating element", besides pairing the `IS_MIGRATION`/`IS_CHECKPOINT` sites, ask what a disk checkpoint loses and whether `CkStartCheckpoint`'s migration count still covers the state: a deferral that does not call `CkMigrationStarted` also escapes the checkpoint's wait.
- (C2b-1) For "a strategy now tolerates X under a new step flag", list every CentralLB subclass (`git grep -n -E "group .*: *CentralLB" <sha> -- 'src/ck-ldb/*.ci'`), intersect with the CommonLBs list in `src/ck-core/CMakeLists.txt`, and grep each for its abort on the same condition (`nonmigratable|unavail`). GreedyCentralLB and GreedyRefineCentralGPULB abort on a non-migratable object on an unavailable PE (V1). The manual's balancer section names which balancers abort.
- (C2b-1) When new state makes a condition persist across steps (`rescale_kept`) but the flag that relaxes the strategy is per step (`statsRescaleSeq != 0`), work the step after the state is set, with a new element created there; array maps never read availability (`git grep avail src/ck-core`).
- (C2b-1) When a list is chosen as "pending ? pending : kept", work a second request that keeps a PE the first one emptied, both carried out and refused, and compare with every text that says when the PE becomes available again.

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r2) When a protocol depends on what a proxy carries, list the copy constructor and `operator=` of every class in the proxy family (CProxySection_Group, CProxyElement_ArrayBase, generated classes) and check each keeps delegation; the two often differ in one class.
- (home-root r2) When a change re-implements a mechanism another module already has (per-sender in-order delivery in CkDyn), diff the two; the older one often shows the rule the new one breaks (CkDyn took every number from `ckLocalBranch()`).
- (home-root r3) For an object created lazily at first use (a cross-section reducer at the first client), compare with the sibling init path that creates it eagerly (array vs group variant) and work an operation that straddles the creation.
- (home-root r3) Before calling a race on a manager's state harmless, list every subclass of the base class in charm, src/libs and the sibling libraries, and check each for per-branch member state.
- (lazydel) When delegation depends on "the manager's local branch exists", list how a proxy can reach a PE before that branch: a manager created at run time whose creation broadcast (spanning tree) is overtaken by a direct message, and buffered group creations replayed in creation order on PE k != 0. Compare with an existing deferral (`deferArraySend`).
- (lazydel, miss) Rejected F2 claimed a constructor change newly delegated every element proxy; the base already did so in the member-initializer list. Read the base initializer list, not only the body, before calling a condition change a behaviour change.
- (4517) For a fix that changes how state is reset on restart, list every reset function of that structure (`pup`, `clear`, `flushState`), and for a classic port of a recharm fix diff the recharm PR method by method for the half not ported.

- 2026-12-16: for a reconverse registration policy, grep the lazy-registration funnel (getDeviceMR), not registerMemory; Charm++ device zero-copy enters only via CmiSetRdmaBufferInfo. For a new runtime device allocation, check whether it goes through HAPI's ledger (hapiObjectBlocks -> emigBlocks -> +gpupool admission).

- 2026-12-16 (4531): for a host-membership rule, grep the physical-node queries plus `CmiNodeRankOnPhysicalNode` in both repos and sort each hit into list/list index, count, id comparison or membership, or arithmetic; only arithmetic can break a numbering rule. Then grep `CkMyNode\(\) *%|CmiNodeOf\([^)]*\) *%` and `NumNodes\(\) */ *Cm[ik]NumPhysicalNodes` across src, tests and examples (found a test's expected values and two examples). `CmiNodeFirst(n) = n*Cmi_mynodesize` makes every host list a union of whole process blocks, which settles every `pes[i*nSize]` site. Keep the numbering rule apart from the equal-processes-per-host rule. Check that a site is built before calling it a finding (`NODE_CHECKPOINT` 0, undefined Cray macros, `#if !CMK_SMP`).

- 2026-12-16 (4530): for a fix that adds an early return in front of an action, read to the end of the function: the fall-through after `demandCreateElement` delivered to the pointer looked up before it, and `git -C <recharm clone> log origin/recharm -S"<comment text>" -- <file>` found the recharm fix (#4015) that was never ported. For a "test X stands in for condition Y" check ("index unknown" for "element in flight"), list every writer of X's table (`git grep -n insertID`, then the handlers that call it) and build a sequence where one runs inside Y's window; an assert of the precise condition nearby (`CkAssert(!isRemote(id))`) is usually the better test. For a hold released "on arrival or answer", list every function that empties the buffer: `sendBufferedMsgs(idx, id, pe)` also empties the id buffer.

- 2026-12-16 (4528, own fix cc3d9854d): for a fix that gates one print in a periodic watchdog, list every print in the same callback with its arming condition, and grep each printed counter's increments to see whether it rises in healthy runs; an edited comment that promises silence makes the untouched lines a finding. In a worktree, `git -C <wt>/contrib/reconverse` may not resolve the pin; use the main clone's `contrib/reconverse`.

## 2026-12-17, reconverse #397
- For a "never register X" rule: `git grep -n register_memory -- src` shows one LCI registration call (getDeviceMR), so spend the effort on callers that bypass `CmiNcpyBuffer::init`'s `cnt > 0` check: direct `CmiSetRdmaBufferInfo` callers and direct `registerMem()` calls, including the charmxi-generated one (`xi-Parameter.C`), which a grep of src/ck-core misses.

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- For an "every NIC-written destination is aligned" rule, list issueAm/issueRget/issueRput outside comm_backend in reconverse, and in charm every CmiNcpyBuffer/CkNcpyBuffer destination built from a runtime- or library-allocated pointer (`malloc(`, `new char[`). pup_util.C pup_buffer and AMPI setSystemBuf buffers were the two outside ckrdma.C.
- glibc allocations above the mmap threshold come back at page + 16.

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- For an "event record failed" rule: git grep -n -E "EventCreate|thread_local hapiEvent|_event_pool" -- src. A record fails when the event's and the stream's devices differ, not when the current device differs (CUDA Programming Guide, "Stream and Event Behavior"); query/synchronize work across devices.
- Grep CpvAccess(my_device in src/ck-core too: ckdyn.C keeps its own reader, exposed by charm4py.
- Stream-handle caches keyed by handle treat stream 0 / cudaStreamPerThread as one stream across devices; check them whenever a rule allows device switches.

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- (predict) When a change moves time from one category to another (background to object time), reread every test that creates the moved quantity and ask whether it can still fail: lbsweep `-spin` passed on head but no longer tested unit weights (removing `useUnitWeights ||` from the balancers failed no line).
- (predict) For a documented exception named for one base class ("CentralLB skips the hook on 1 PE"), grep the sibling base classes for the same early return: `DistBaseLB::barrierDone` and `HybridBaseLB::InvokeLB` also return; TreeLB does not.
- (difflb) For a new balancer, list the LBManager calls its siblings make each step (`stepSyncBit`, `setStepSyncResume`, `nextLoadbalancer` in DistributedLB, CentralLB, TreeLB) and grep the new one for each; DiffusionLB made none, which gave two defects (sync bit, balancer chain).

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- charm's contrib/hwloc holds hwloc's per-OS backends. `git show HEAD:contrib/hwloc/hwloc/topology-<os>.c`, read at `hwloc_set_<os>_hooks`, shows which binding calls an OS supports and what they return, with no build. It showed that on Windows a thread query returns one processor group, that process binding exists only with one group, and that darwin has no binding hooks.
- When a PR makes a guarded block compile on a new platform, list the callers of that block in the dependent repo. `git grep CmiCheckAffinity` found charm's init.C calling it on every PE, which turns a dormant check into a live abort path.
- For a companion PR, grep its diff for the feature words; a changed file can still hold stale lines about the feature (charm#4554 README.windows.md still says no affinity).

- 2026-12-19 (#4568): for a 'which load does the flag drop' rule, `git grep -n -E "ignoreBgLoad|clearBgLoad"` lists the readers; then grep each balancer base for code that folds non-migratable time into bg_walltime (obj_nmwalltime, nonMigratableLoad, removeNonMigratable): a fold before a clear is the defect; check the folding function has callers. HybridBaseLB's SHRINK path is active only from 4096 PEs, so a scenario must state the PE count.

- 2026-12-19 (reconverse #408): `git grep -n -E "\[\(?[a-z_>.-]*(key|id|Id|idx) *- *1\)?\]" <sha> -- src` lists 1-based registry lookups in one command. When setup sends move from inline code into a handler, check every backend's ready condition for whether it counts only incoming messages.

- 2026-12-19 (#4574): one git grep for std::sort|stable_sort|priority_queue|make_heap|push_heap|nth_element lists every ordering site in src/ck-ldb; then check each comparator's tie-break and the source of its input order (TreeLB fill, CentralLB depositData). Small hand examples pass arrival order straight through std::sort (n<=16).

- 2026-12-21 (restart-singleton-order): for a restart-order fix, list user code run inline during the restore (migration constructors via CkInvokeEP / CkCreateLocalChare / CkCreateLocalGroup) and each id allocator it can reach (vidblocks.push_back in CkCreateChare, _numGroups++ in _groupCreate/_nodeGroupCreate); check that every allocator's counter moves past the restored ids on every PE, not only PE 0.

## 2026-12-21, charm#4592 (+gputrace)
- New consumers of hapiStreamDevice: HAPI_HAS_STREAM_GET_DEVICE is 0 before CUDA 12.8, so it returns -1; follow the -1 into every key, including Python post-processors.
- Loops over gm.device_managers do nothing under +gpumap none (hapiMapping returns before filling it).
- Shared CUPTI buffers: list every cuptiActivityFlushAll with its flag and decide who owns a buffer completing after it; check the start path for a missing flush.

- 2026-12-22 (reconverse#418): when a cache is layered on a lower layer's cache, read the lower layer's bypass condition at the pin macro by macro (LCI device_inline.hpp bypasses only under LCI_USE_CUDA, so HIP still uses LCI's cache). Compare two caches built on one rule by key, miss sweep, limit/opt-out, and in-flight handling.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- For a new source of a gathered "resume together" bit, grep every place the bit is ORed and every place it is reset: `git grep -n -E "stepSync|levelSync|commSync|sync_resume|syncBit" <sha> -- src/ck-ldb`. TreeLB zeroes it at cutoff levels (`TreeLB.C:325`). The persistent family's abort text (`ckpersistent.C:2993-3000`) and `manual.rst:12196-12200` already list the step kinds that do not gather such a bit; check every new source against that list.
- `+balancer TreeLB` with no tree file chooses the tree by job shape (`TreeLB.C:66-93`): `PE_Process_Root` with root `step_freq` 3 whenever there is more than one process with more than one PE each, so subtree-only steps happen in default multi-process runs. The legacy names (FOREACH_STRATEGY in `TreeStrategyFactory.h`) always build `PE_Root`, which is why rows that select a strategy by name never reach a cutoff step.
- For a per-record flag shared by bound arrays, read the destructor path in which the record survives: `CkLocMgr::reclaim` returns early while any bound array still has the id (`cklocation.C:4549-4553`).
- `git grep -n "LBRegisterBalancer<"` lists the selectable balancers, base classes included: HybridBaseLB registers itself (`HybridBaseLB.C:14`) and is selectable with `+balancer HybridBaseLB`, although no class derives from it. (Wrong: the module is never registered, so it is not selectable; see the 2026-12-23 correction below.)

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
- To check "migration constructor plus pup sets what the constructor sets" for a class tree, write out the unpack order first (charm++.h:429-491; generated `recursive_pup_impl`, xi-Chare.C:296-300): `parent_pup` runs the base's pup, then `p|thisProxy`, then the class's own `pup`. A base's unpack overwrites what a subclass's migration constructor set (`BaseLB::pup` sets the name to "Unknown", `CentralLB::pup` sets "CentralLB"), so a name or flag set only in a subclass migration constructor is lost unless the subclass's own `pup` sets it again. Every CentralLB subclass prints "CentralLB" after a restart for this reason.
- Correction to the 2026-12-22 note on `LBRegisterBalancer<`: that grep lists candidates, not selectable balancers. The call sits in an initnode of the balancer's module, which runs only if the module is registered: a `_register<Module>` call (init.C registers TreeLB only), an `extern module <Module>` in a linked .ci, or a listing in CommonLBs.ci or EveryLB.ci. HybridBaseLB has none of these and there is no libmoduleHybridBaseLB, so `+balancer HybridBaseLB` is an unknown name in every in-tree program, although HybridBaseLB.C is compiled into the core library (src/ck-core/CMakeLists.txt:9). Run `git grep -n -E "_register<Name>|extern module <Name>"` and check the two .ci lists before calling a balancer selectable.
- For "state saved across restart", list every field that changes after construction, not only the constructor's fields: `nextLoadbalancer` advances `currentLBIndex`, TreeLB advances `current_strategy`, public setters such as `setMigrationTolerance` change others. A restart that resets them to the constructor's values still differs from the uninterrupted run (a `+balancer A +balancer B` list starts again at A), and a new test row may depend on the reset.
- `git grep -n -A8 -E "::[A-Za-z]+\(CkMigrateMessage *\*" -- src/ck-core src/ck-ldb | grep -E "thisgroup|thisProxy"`, together with the one-line form in headers, finds the migration constructors that read `thisgroup` before `IrrGroup::pup` restores it. Then check that each one's `pup` sets the value again.

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- For a variable set under a mode condition (`_thread_provided` in the MPI layer), grep every reader and evaluate it at its initial value in the modes that skip the assignment (`CharmLibInit`: stays -1).
- For a thread-level rule, first find which OS thread is the main one: `CmiStartThreads` in `machine-smp.C`. Interop makes the main thread worker rank 0, not the comm thread.

From reconverse#428 + charm#4626 (a poll source in the scheduler, 2026-12-23):
- Charm++ protects start-up by swapping message handlers (`_bufferHandler`). Work that reaches a PE other than as a message is not covered: list every `CsdSchedulePoll` and `CsdScheduler(` caller in both repositories (`conv-topology`, `cpuaffinity`, `cmishmem`, `isomalloc`) and place each against the slot-table build in `converseRunPe`, `Cmi_startfn` and the main chare.
- For "call this before X" in CkDyn check both start-up paths: a shared library with `CkDynStart`, and a C++ program with `CkDynInit` from an `initnode`, which is after ConverseInit began. A rule only one path can follow suggests a per-PE call made while running.
- `doc/ckdyn/manual.rst` claims to list every function of `ckdyn.h`: grep it for each new name.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- When a new kind of message can reach a CkDyn entry, list each inline delivery function (`CkSendMsgInline`, `CkSendMsgBranchInline`, `CkSendMsgNodeBranchInline`, array `ckSend`) and check that it writes the entry index into the envelope: charmxi entries never read it, `viewAny` does. `CkSendMsgInline` did not.
- Evaluate a number carried in the envelope's reference number at 0 and at all ones with the 2-byte default: `refOf` in ckdyn.C treats both as "none".
- For a new CkDyn call also grep the manual for sentences saying the operation does not exist ("has no call to").

From message mode S1 (+region_messages, 2026-12-24):
- For a new transport that skips access updates, grep every origin-side read of fields only updates refresh (ownerPe, epoch) and pair each with its receiver's acceptance test; the deleted-origin count report went stale.
- For counts compared as totals (applied >= expected), list every way a message can be applied without being reported; one unreported message hides an in-flight one.
- For a new hold cause handled only in the recheck, read every other caller of the cause function (the stuck-hold warning) for buffers filled only when a cause is found.
- For a new ifNotThere policy, read every place that holds a message, not only the home's decision (sendToPe's bound-element hold, the home's by-index requestLocation hold).

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn 0fa22a56a, later #4627, 2026-12-23):
- For a "move only if it lowers the larger load" rule, grep the fallbacks to a lighter destination (`procHeap.top()`, `llp`, `lightest_gi`, `least.top()`) and check each for a stay-on-tie comparison. Then grep token loops of the form `while (transferred < load)` for overshoot with no receiver check. That found the TreeLB group-transfer overshoot (#4629) and the TreeLB GreedyRefine tolerance (#4630).
- GreedyRefineCentralLB's `PHeap` breaks ties by heap position; tracing `pop`/`push`/`remove` on 2 PEs by hand settles which tied PE heads the heap. TreeLB's `ProcHeap` breaks ties by lower id.
- Compare each strategy's default tolerance at every call site: TreeLB `GreedyRefine` 1.0 (`greedy.h:119`; the default trees set none), GreedyRefineCentralLB 1.1 (`LBManager.h:143`). `+LBGreedyRefineTolerance` does not reach the TreeLB version.
- `git grep -n <helper> origin/lbsim-sim -- tests/charm++/load_balancing/lbsim` finds simulator copies of balancer drivers that need a new check added.
- Rejected by the verifier: F4, "inflow credited but refused upstream". The upstream process had no positive quota at the default floor, so the scenario could not start. Compute the sender's quota before writing "X sends one to Y".

From charm#4609 round 2 (synchronized resume by default, c5706be03, 2026-12-24):
- For a change that turns an opt-in behaviour into the default, grepping the flag's name is not enough. Also grep tests for comments describing the order the old default produced ("can resume", "handed back on", "resumes before", "shows only under +randomized_msgq"). That found the migmanifest CHANROT rows, which can no longer reach the order they were written for.
- Before accepting a CHANGES placement, check whether the section's release is already tagged: `git log -1 v<ver>` and `git merge-base --is-ancestor v<ver> HEAD`. #4609's entry sat under the tagged beta2.
- For a removed abort, grep doc/internals for its location words ("aborts here", "hence the check in step N", "a step not resumed together") rather than the identifier; the prose referred to the removed checks only by position.
- For a refusal, list every writer of the guarded flag (`git grep -n -E "flag\(\) *="`) and every caller of the apply function, including `pup` on restart, then check what message each path prints.

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2 68109b28f, later draft #4643, 2026-12-24):
- When a change adds an after-last-round copy of a per-round neighbour value, grep every reader of the old per-round array after the rounds end (`grep -n "loadNeighbors\|myPseudoLoad\|stepTarget(" DiffusionLB.C`). `stepTarget()` still read the values from before the last round (GPU builds only; follow-up).
- For a check placed in one subclass of a strategy interface, grep the subclasses on development branches too: `git grep -n -E "class +[A-Za-z]+ *: *public +DiffusionMetric" origin/diffusionlb` found `MetricCentroid`, which a later port would run without the check.
- In phased balancers, pair every receiver-side threshold read with the phase in which the sender computed its own. A phase-less `[expedited]` request beside a plain per-phase broadcast (DistributedLB `InformMigration` against `AfterLBReduction`) lets the two differ.
- `git branch -a --contains <withdrawn sha>` shows where a withdrawn version still lives, so a pushed branch can be checked for it before merges.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, slots claimed on demand, dump format 5; round 1 at bb963b6c4, 2026-12-24):
- For a non-owning pointer in a freely copied struct, list every container and pack site (`git grep LDObjData -- '*.ci'`, the `GetObjData` callers, `vector<LDObjData>` members) and compare each container's lifetime with the owner's deletion path. A fill followed by a deferred pack is where the pointer goes stale; a sibling that copies at once (DistBaseLB) shows the intended rule.
- Out-of-tree consumers: grep the local ChaNGa clones (`~/software/recharm/changa-restart/ChaNGa`, `~/software/changaAlltoall/changa`) for the accessor, and follow each reader's base class through every message that carries the struct. "Not selectable in tree" does not mean unused: HybridBaseLB's module is registered nowhere (the 2026-12-23 correction), but ChaNGa's `HierarchOrbLB` derives from it, so records dropped in `ObjMigrated`/`ObjsMigrated` would have crashed it at level 1 on 8 PEs. A test subclass declared after `extern module HybridBaseLB;` in its own .ci runs HybridBaseLB on recharm (`+p8` builds a three-level tree).
- For a check made at unpack against the receiver's state, list every receive path and ask whether the receiver can unpack before its own first collection.
- A rule "claim in the constructor" must also name the migration constructor (a disk restart builds groups through it, and `LBMgrInit` does not run). Check how the outside user does it (ChaNGa calls `init()` from both) and whether a repeated claim is idempotent.
- For an automatic claim triggered by a flag (`+LBDump` claimed both slots at the first collection), compare each way a value enters: a hook runs after the claim; a setter can write before it and was silently dropped.

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- For a change of clock source, grep every clock call over src once into a file and count hits per file (`cut -d: -f2 | sort | uniq -c`): vendored code (openmp_llvm, GKlib, ROMIO) separates from runtime code at a glance. Grep `CmiWallTimer\(\)` separately: those sites follow the change by themselves.
- Look for code that pairs the timer with another clock that used to share its base (hapi_gputrace fits CUPTI timestamps against TraceTimer): that pairing is the one place a move to a steady clock can make a result worse.
- "Who relies on the absolute value": grep the accessors' readers (CmiInitTime, getCurrentTime, the global), their gate (CmiTimerAbsolute), PUP sites with time fields, and stores of timer values into fields (`(->|\.)\w+ *= *C[km]iWallTimer\(\)`).
- The pinned LCI is in any configured build tree at `<build>/_deps/lci-src`; check its HEAD against `RECONVERSE_AUTOFETCH_LCI2_TAG` before reading it.
- 2026-12-25 (charm #4653): when a rule changes, grep its wording in documents (allow line breaks), not only identifiers, and recheck sentences of earlier review reports that rest on the old rule: "a stale number is always >= the new count" had cleared several sites and stopped being true. An example in a document should give different results under the old and the new rule.

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
- For "every message of kind X gets exactly one answer", list every place an array message can be freed without its entry's `ifDeleted` hook: `_lookupGroupAndBufferIfNotThere` (ck.C:1375; the array is destroyed on the receiving PE, before the array layer sees the message), the sender's own `arrayGoneHere` drops (sendToElement, sendData), the home's `bufferedIDMsgs` for bound arrays, and CkArray destruction with messages still buffered. Only `CkArray::abortDeleted` and `abortDeletedHeld` call the hook.
- For a hold placed in CkSyncBarrier, list every way a step starts without `atBarrier`: `LBManager::AtLocalBarrier` returns early when `!useBarrier` (TurnManualLBOn); CkStartLB runs the start functions directly (`CentralLB::StartLB` broadcasts ProcessAtSync); kicks for PEs with no clients; lbStart's `!hasReceivers()`.
- For a new `[combo Mxx]` id, grep every remote branch, not only next and recharm: `for r in $(git for-each-ref --format='%(refname:short)' refs/remotes/origin); do git grep -q -E "\| M9[3-9] \||combo M9[3-9]" $r -- doc/internals/feature-combinations.md src && echo $r; done`. It takes seconds and found an id already used on an unmerged branch.
- When a mode skips a sibling refusal (an early `continue`, or a predicate that excludes the mode's records), grep the test Makefile for blocks guarded by the mode's variable being empty (`ifeq ($(MSGMODE),)`). They list exactly the refusals the mode turns into passes, and each one's matrix row in feature-combinations.md needs a status under the mode.
- For a claim of the form "the element is stopped by its AtSync, so it cannot do X", check the split form (`AtSyncStart(1)` joins in lbJoinStep and returns; the element runs until `AtSyncWait`) and `+LBAsync`, and check whether the CkLocRec hold has a cause for the new state (`stepHoldCause`'s enum).
- `scheduler_old.cpp` holds inline copies of the idle block and does not call `CmiSchedulerSetIdle`: grep `CmiGetIdleTime|CmiSetIdleTime` when a PR edits an idle or clock helper (reconverse#433).
- For a thread-local-model or symbol-visibility flag in reconverse, read charm's `cmake/detect-features-cxx.cmake` (the charm4py exclusion) and `cmake/reconverse/CMakeLists.txt` (forces a shared library) first. `readelf -lW lib.so | grep TLS` gives the segment size; `python3 -c 'import ctypes; ctypes.CDLL(...)'` tests the load.
- A short script that intersects the .C names of `ck-cxx-sources` with those of each `add_library(module...)` finds sources compiled into both (charm#4657).

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- For a copy-constructor fix, list every member in declaration order and classify each: copied; reset; set later before any read (name the setter); or never read for this kind of entry.
- For "a rebuild hands over state", follow what teardown re-sends and check that each re-sent message carries the fields the receiver's completion test reads. `CkReductionMsg::buildNew(..., buf)` resets gcount to 0.
- `git show origin/classic:<file>` and `git show origin/next:<file>` show quickly whether a fix needs a backport to classic or a merge into next.

### 2026-12-25, charm#4653, section commits (rescale)
- When a refusal is narrowed ("sections" to "sections that cannot move"), list everything the old one covered. Here CkDyn's section table and ids, which hold PE numbers, were no longer covered.
- For a group whose pup counts restarts, look at every other path that unpacks it: a PE that joins a running job is not a restart.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- When a table that only grew can now shrink, grep every "write only if non-empty" condition and find the reader that treats the file's existence as meaning. Ask what an earlier, larger write left on disk (stale `Chares_<pe>.dat` after a second checkpoint into one directory).
- When a "consume once" slot replaces a value that stayed set, list the types with more than one base subobject (`CBaseT2`..`CBaseT9`, `*.ci` lines `chare X : A, B`).
- When a check compares a stored raw allocation with `this`, ask whether the base can be at a nonzero offset, and whether the old code asserted it only in checking builds.
- For "never reused" counters, grep every pup of the counter and check each unpack path separately, including whether its `#if` is ever true: the in-memory recovery path reported here is under `__FAULT__`, and the finding was rejected.
- `\b` does not work in `git grep -E` on macOS; use `git grep -nw <word>`.

- 2026-12-25, reconverse efa-put-delivery: for a rule about what a completion means, list every caller of the shared completion handler (grep the handler's name), not only the backend call in the diff; CommRputLocalHandler is also CmiIssueRputSignal's handler under a weaker semantic. Grep docs and headers for the old explanation's words ("inject", "local completion", "overtake") to find stale reasons.

### 2026-12-25, reconverse#185 later round (seed balancer)
- For a family of functions "moved as is", put the base file beside the head's common file and check that each strategy repeats the old early-return branch, counters included.
- When an init call moves relative to the slot-table build, confirm that nothing between them registers Converse handlers, so the handler numbers stay the same.
- `git grep -n -E "Cld[A-Z][A-Za-z]*\(" origin/next -- src` lists every charm call into Cld. Reading the loop around each call that consumes the message found `_sendMsgNodeBranchMulti`.

### 2026-12-26, audit for process-location section 3.7 (no PR yet)
- For a rule "node X is no longer told Y", list the receivers that drop the alternative message. `CkLocCache::updateLocation` drops by-id repairs in the home's process, which was safe only because the home was told directly.
- For a stale-location rule, grep the libraries that do their own forwarding (NDMeshStreamer `misdeliveredItems`, `processLocationRequest`) as well as the callers of `lastKnown`.

### 2026-12-26, charm#4675 (TreeLB speed units)
- For a units fix, grep every place a load becomes an integer (FLOAT_TO_INT_MULT, (int), roundf) and check its range in the new units: TreeLevel.h:607 overflows when loads are multiplied by a measured speed of 10^6-10^8, and on x86 the INT_MIN result hangs the 4-level group step.
- Grep the "stays if it fits" tests across all balancers (`load *\+ *(obj->|o\.|ptr\(o\)->)(load|getLoad)`) and, per balancer, whether object loads are time x old speed or raw time.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- When an invariant is weakened, grep the tests for code that asserts it (`whichPe|homePe|lastKnown` in `tests/`). Then check which CI job builds each hit: `memckpt_rollback` checks homes only under syncft, so an ordinary local run says nothing.
- To judge such a test, work its balancer by hand for the CI layout (RotateLB, 2x2). Two rotations are enough to show a move out of the home's process and then one inside the new process.
- For "hold or create because the entry names this PE", list every branch that treats `whichPe == CkMyPe()` as "here". `isRemote(idx,&onPe)` returns false for both "here" and "unknown", which hides the landing case.
- For every hold, name the event that releases it, then list what can remove the reason for the hold (sibling moves, sibling dies). `emigrate` and `reclaim` release nothing.
- For "came by message, so out of date", also ask whether the update can be early: the home and the balancer's announcement both know of a move before the landing.
- To judge a commit meant for another branch, diff the two trees for the touched files, and grep the target branch for every file name the commit's doc text mentions.

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- For a refusal guarded by "the element did not join", read the guard's early returns against the function it was copied from (migratesAtSyncStep's lbAsync() means "not a blocking step"; copied into refuseUnjoinedDevice it means "never refuse"); then check whether the join flag survives until emigrate in each mode (posted moves under +LBAsync, hold deferral via orderedMoveWaiting).
- For "the element cannot know it is about to migrate", list the existing ways an element chooses its migration moment: ReadyMigrate(false/true) -> checkBufferedMigration, which keeps isLBOrderedMigrate() set.
- When a host-only feature gains device memory, git grep -n -E "host regions? only|no device region|regions are host memory" over src and doc; the public header ckpersistent.h was missed.
- When a doc says "as reconverse does", read reconverse's dispatch for every path (CmiPut sends 0 bytes to deviceTransfer which waits, and to putDeviceNetwork which does not).
- When a structure's erase moves later (msgGets after the copy), grep every reader and decide for each whether the new window changes its meaning.

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- For a mapping change that turns "one device per process" into "several devices per process", list every GPU object one PE creates for the whole process, and every use from other PEs:
  - start with `grep -n -E "CmiMyRank\(\) == 0" hapi_impl.cpp` near `EventCreate|IpcOpen|StreamCreate|Malloc`;
  - add the Csv pools in gpumanager.h (`streams_`);
  - check each use against "an event record or kernel launch needs the object's device to equal the stream's device; waits and queries do not".
  That found F1 and F2.
- When fixes are taken from another branch, `git show origin/<branch>:<file>` of the functions next to the ported hunks shows what the source branch changed beside them. Aditya's receiver no longer records IPC-opened events, which is why his ipcHandleOpen could stay on rank 0.
- `git grep -n -E "shm_open|getppid\(|SLURM_JOB_ID"` over charm src and the reconverse pin lists every segment-name builder in one command (HAPI, CkChannel, reconverse cmishm and regions).
- Run the processes-per-host grep alone, `git grep -n -E "NumNodes\(\) */ *\(?C[km]iNumPhysicalNodes"`. Combined with other patterns behind `head`, the src hits were cut off by the examples sorting first.
- In a worktree of /Users/kale/software/lb-strats/charm there is no contrib/reconverse clone. Read the pin from /Users/kale/software/recharm/charm/contrib/reconverse.
- For a test said to cover a fix, work out which PE receives and on which device. The 2-GPU Anvil job has D = 1 and cannot show any of the cross-device findings; only the 4-GPU job can.

### 2026-12-26, seed-local-first (process-first seed balancer, own change before its PR)

- When a stored quantity changes its meaning for some entries (a PE's load becomes a group average for some neighbors), grep every `+=` on the arrays that hold it, not only the assignments: incremental updates keep the old unit.
- When a diff moves a modulo from the store to the use (`x = (x + 1) % n` becomes `++x` and `x % n`), check the counter's type, how often it now grows, and the sign of `%` after overflow. Compute the time to 2^31 from the change's own benchmark rate (here 3.9 hours). Four of five angles found this one.
- For a rounded-up average used as a report, work the case of one unit among k members by hand: it hides k-1 idle members.

### 2026-12-26, charm#4656 round 6 (merge of next with #4648, and a72e7a1f1; head db934082e)
- For a pointer-kind check added to one transport, list every memcpy( in the file and sort by whose pointer it reads; owner-side copies may already be covered by reconverse checkMemory in CmiRegionCreate (every build).
- Compare the new check's build guard with the sibling layer's (reconverse CMI_REGION_CHECKS follows Charm++ error checking).
- For a refusal that offers remedies, follow each remedy forward in the same mode.
- When a merge extends a rule to a mode that was exempt, grep the public header and internals doc for sentences stating the exemption, not only the rule's name.
- When a diagnostic exists for one mode only (holdText behind heldAsync), check whether the other mode's abort for the same state gives the same explanation.
- git show <stacked-branch-sha>:<file> | grep -A4 <function> shows whether a wrong remedy is fixed on a stacked branch.

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- List every route into an arriving element: queued messages are only one; also charmxi [inline]/[local] stubs (grep "ckLocal()" src/xlat-i/xi-Entry.C), the local CkDeliver_inline branch of CkArray::sendToPe (inline callbacks, CkDyn, CK_MSG_INLINE), TRAM localDeliver, direct ckDestroy callers (ckDestroyLater handler, CkDynArrayDestroyElement), balancer moves (staticMigrate -> recvMigrate -> emigrate). git grep bufferedActiveRgetMsgs lists the routes that do wait.
- Compare hold kinds: git grep noteMigrationHold shows which transfers into an element's buffers hold its migration; zero-copy pup gets do not.
- "Can the next step start while X is still arriving?": find where the arrival is reported to the balancer relative to the completion that ends the arrival, then list step starters that don't need X to run (+LBPeriod timer, CkStartLB); a quiescence-waiting trigger is not one.
- Production asserts: CkAssert compiles out; check what the production path does with the null pointer.

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a fix of the form "a deleted holder releases its hold", check whether the holder is shared (per-array isInserting maps onto a per-location-manager flag; bound arrays share one manager; deleteManager deletes it only when managers empty); list each way the flag is set and ask which release survives when one bound array is destroyed and another survives.
- git grep -n -E "bindTo|beginInserting|doneInserting\(|ckDestroy\(" over src and src/libs, sorting element destroys from array destroys, shows which libraries can reach a destroy path.
- For any barrier-hold fix, read CkSyncBarrier::kick and checkBarrier together: a kick recorded while off (curKickEpoch) is what a later turnOn recovers.
- git show origin/classic:<file> | sed -n '/fn(/,/^}/p' checks backport need in one command.

### 2026-12-26, fix for charm#4687, round 2 (held arrival report for zero-copy pup arrivals; direct-call aborts)
- For a "report held until X" rule keyed to how an arrival is counted, list the kinds (counted with wait, async, uncounted -1) and for each the step starters that do not wait for it (timer periodicLB -> InvokeLB, manual CkStartLB).
- For an abort at a shared entry whose message names one route, list every caller; rec->isLBOrderedMigrate() tells a balancer order from a direct call.
- For a flag the pack sets and the unpack consumes, pair the predicates and list every constructor and re-send of the message type.
- Checkpoint packers differ in what they wait for: disk waits on CkMigrationCounts, in-memory waits for nothing; check both for rules about migrations in flight.

### 2026-12-26, charm#4684, independent first round by the recharm session (held messages and insertions; head 9d5fc12c7c)
- For a "who writes the shared table" rule, check both process tables (location and index binding). IndexTable::bind is unconditional, and the PR left the index write in the branch where it removed the location write. Every by-index answer a non-home PE of the home's process gets was bound before it was sent, so that write is a no-op or a revert.
- For "released at the landing", list every buffer the landing empties and in what order: createLocal's cache->insert -> notifyListeners re-queues held messages first; each re-queued message gets one more hop in recvMsg, so it is redirected to the home except on the home PE; only on the home PE does it reach the bound demand-creation branch in sendToPe.
- For a hold placed in sendToPe, also read recvMsg's redirect after more than one hop: it sends before sendToPe sees the entry.
- When a new entry copies an existing one's body, grep CkDisableTracing in _ckArrayInit.
- For "act locally only on our own write" rules, check the insertion path (insertElement -> isRemote(idx,&onPe), findInitialHostPe) as well as the message path.

### 2026-12-26, own fix before its PR: reconverse seed-count-messages (waiting messages count as load)
- When a load X becomes X + Y but only X can move: list every early return that relied on "the sender keeps some X", and every average that treats the sum as movable.
- When a function that reports a value gets a second caller, check that both callers write the copy that change detection compares with (0 -> k -> 0 between two samples is otherwise never told).

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- For a fix adding a fire attempt at the resume, list every writer of checkBarrier's four inputs (on, startedAtSync, clients/atCount, curKickEpoch) and the check each makes; confirm only reset() clears startedAtSync.
- For a flag shared by the per-step and insertion registrations, check both directions: a release earlier than the end receiver, and an end-receiver release of a registration the begin receiver did not take (manager created during the step; beginInserting during the step).
- CkArray's ctor never calls startInserting: grep before assuming a bound array's insertion is protected.
- git diff --stat origin/classic <base> -- <file> answers "same body on classic?" in one command.
- zsh: use "${r}:src", not $r:src.

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- When a change replaces an id-keyed table with a per-arrival record, check every other table in the same function keyed by that id and classify each by its value: a vector of messages covers the whole record; a single CkMigratable* cannot, because bound arrays share the id (grep -n "ElemMap\|CkMigratable\*>" cklocation.h).
- Sort candidate tables by scope (process static/Cksv, Ckpv, manager member) and by key (full ObjID, local id, pointer, sequence); ArrayElement::ckGetID() is the full ck::ObjID, CkMigratable::ckGetID() the local id.
- git grep -n -E "C[ks]?pv(Static)?Declare\(" | grep -E "map|set|Table", plus a grep of file-scope static .*map<, lists the shared tables in two commands.
- The pup_buffer_step header (AtSync(0) arrivals do not hold the step's end) and the emigrate comment (arrivals the balancer does not count) name the routes by which a resume arrives before the gets land; the manual's Bound Arrays section permits several AtSync users per record.

### 2026-12-26, charm#4698, independent first round by the recharm session (head 9d584324da)
- For a "deleted holder releases" rule, list the bases that take their own registration through the step (git grep RegisteringObjects -- src/ck-ldb) against the .ci bases (group .* : BaseLB); a limit stated for one base without its own registration applies to every such base (HybridBaseLB here).
- git grep -n -E -A6 "define +CKLOCMGR_LOOP" lists both copies of the macro (two spaces in the definition); diff their NULL tests whenever a change concerns deleted location managers.

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For a rule about destroyed groups, grep the "needs X for restart" aborts in pack loops and check each is gated on present/getObj(); list destroyed classes that are not [migratable] (git grep -n -E "group +[A-Za-z_]" -- '*.ci' | grep -v migratable) and cross with the group-deletion grep; CkIO's ReadAssembler and BufferNodeMap are in-tree cases.
- charmxi registers a migration constructor only for arrays and [migratable] chares and groups (xi-Chare.C:231, xi-Chare.h:99); a C++ X(CkMigrateMessage*) alone does not register one.
- For "a deletion is refused at rollback", trace the counter through ~CkMigratable -> CkLocRec::destroy -> reclaim; the bound-array early return skips the count.
- git grep -n -E "isLocMgr\(\)|isArrMgr\(\)|isReductionMgr\(\)" -- src finds group-table walks that do not name _groupIDTable.
- To check whether a nodegroup is ever destroyed: grep _destroyingNodeGroup and the nodegroup declarations in src .ci files.

### 2026-12-27, charm#4657, independent first round by the recharm session (head 392187cd49)
- When a recording flag's default changes, list the offline readers (dump files via writeStatsMsgs read back by +LBSim) as well as the live readers.
- LBRegisterBalancer<T>'s alloc function calls T's migration constructor: anything added to a migration constructor also runs there; grep the callers of getLBAllocFn.
- Sort modules into buildable (EXCLUDE_FROM_ALL plus a custom target) and never built (no add_library) before counting sites that still follow an old pattern.

- 2026-12-27, charm#4675 round 2 (TreeLB nominal transfer int -> CmiInt8): check a fixed-point conversion at both ends: overflow at the top, and rounding to 0 at the bottom wherever 0 means "nothing expected" (TreeLevel.h's root emitted a move of nominal 0, whose empty token set could complete a destination's count before its decision; found here, confirmed by a run that hung). Count override declarations per remote branch with one `git grep -c` loop to find a branch that adds an override. Before asking how far speed-scaled values reach, check for normalization: CentralLB scales speeds to at most 1 (BaseLB normalize_speed); only TreeLB carries the raw speed factor; METIS and Scotch integer weights are normalized to at most 256.

### 2026-12-27, #4687 r7 (rule version, branch zc-pup-destroy at 3f96347ffe; own fix before its PR)
- Library guards that stand in for "arrival finished": grep `ckLocal()` in each library that sends `pup_buffer` data, list the fields its migration constructor leaves unset until `ckJustMigrated` (AMPI's `parent`, `thread`), and check every `ckLocal()` site for that guard. Two-sided AMPI had it (`parent != nullptr`); all five one-sided paths did not.
- Per-PE tables that a migration constructor fills: grep `insert*(this)` / `register*(this)` from `init()` or the `CkMigrateMessage` constructor (`ampiParent::init` -> `ampiPeMgr::insertAmpiParent`), then read every reader of the table; they see the object before `ckJustMigrated`.
- `_processArrayEltMsg` tests the window only in the branch that finds the element in the object map. A message to a bound sibling that does not exist yet takes `recvMsg` -> `sendToPe(inline)` -> demand creation with no wait; for any rule that relies on "messages wait", check the branch where the object is missing.
- An insertion during an arrival: pair the listener calls (`ckElementCreated` at the insertion, `ckListenersArrived` in `callArrived`) against the reducer counters (`contributorCreated` and `contributorArriving` both add one to `lcount`).
- Extends "follow each remedy forward in the same mode": also work it through for bound arrays in the managers' map order; a walk that clears one flag at a time makes a check over the whole record see the later elements' flags.

- 2026-12-27 (charm#4710, rule-with-abort): list every route into the callee the check guards, not only the loop that crashes (`grep -n "ckResumeFromSync(" cklocation.C` gave six). A check on one route makes a refusal depend on message timing; put the count where all routes meet.

### 2026-12-27, charm#4688, independent first round by the recharm session (head 36bdb7f1b8)
- For a device rule built on hapiGetDeviceCount, work a per-task binding layout with k>1 GPUs per task: visible is per process, while processes-per-host is per host.
- Reconverse's comment on CmiNodeRankOnPhysicalNode names the bad formula; `git grep -n -E "CmiNodeOf\([^)]*\) *% *proc|% *procsPer"` over tests and examples finds copies.
- When a segment-name rule changes, grep doc/internals for the name prefix (charm-chan-, charm-hapi-host), not the function name.

### charm#4656 independent round 1 (2026-12-28)
- For "mode B must match mode A", list every reader of fields that only mode A refreshes (here the origin entry's ownerPe and epoch).
- Before claiming a reconverse check is lost after a migration, grep which flags CmiCounterMove saves (kStateInTarget).
- When a release can now be reached from a new context, read CkLocRec::noteMigrationRelease, which posts the resume and never runs it inline.
- When a hook changes from "then abort" to "then drop", grep the enum comment (charm.h CkArray_IfNotThere_*), the EntryInfo field comment (register.h) and the registrar's header comment, not only the typedef.
- Context lines inside the diff's own hunks are the cheapest place to find stale comments.
- (2026-12-28, charm#4723) For "a trace call kept the caller's pointer", start from what the modules store, not from the callers: grep each trace header for pointer members, then list every reader of each; only stored pointers that are dereferenced later matter. Then list the id-pointer callers, including src/xlat-i (charmxi generates some; the SDAG dummy begin returns with its event open).
- (2026-12-28) Name strings follow the same lifetime rule as ids (UsrEvent::str, EntryInfo::name): compare the manual's lifetime text for each public entry point, including CkDyn wrappers of the same call.
- (2026-12-28) When auditing trace modules, compare each override's parameter list with trace.h: no module but TraceGpu uses `override`, so a mismatch compiles and silently does nothing.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- For a "carried versus reset in pup" fix, list every term of the reconciling formula (free, direct_issued, dones_seen, early credits) and every field the reply builds it from. Ask which term the old reset made zero, and whether that zero cancelled an error in another term: here the empty direct_issued had cancelled replyResolve's wrong taken_seq after a blind ack.
- Where code tests one field to mean "another field is valid" (landed_unseen > 0 for "landed_seq names the put"), list the writers of both (`grep -n "landed_seq\|landed_unseen"`) and try 0 bytes, SIZE_MAX, and a blind ack that overwrites only one of them.
- List the entry points that take no migration hold (`grep -n noteMigrationHold`, compared with the callers of requestResolve; attach() here). Through them a sender can migrate between two protocol events that a held put keeps together.

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- For a deletion of unused code, grep every origin/* branch with the defining files excluded (`git grep -l -I -E "<names>" $r -- . ':!<defining files>'`); run it in the background, it took over 120 s. Hits at the class's earlier location (LBDatabase.h before #2530) are moves, not uses.
- Include the identifiers a macro expands to (`load_entry` from `#define CK_RUNTIME_API SystemLoad load_entry;`) in the pattern.
- "No in-tree user" is not "unused": grep the local application clones first. LDObjStats (lbdb.h) is used only by ParaTreeT's PrefixLB, LB_MANAGER_VERSION only by ChaNGa. NAMD sources are not on Kale's laptop.
- Group and nodegroup destructors run only from CkDeleteChares (ck.C), which has no caller; an unset member read only in a group destructor has no scenario (MetaBalancer::rFmodel in its migration constructor).

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- For a rebuild after a reset, grep every write of each field the reset clears.
- For newcomers that start as a job of one, list the start-up decisions keyed to PE 0 or host rank (CcsInit, affinity, the PMI group that abort reaches).
- To find library groups that should refuse a rescale, grep member initializers from CkNumPes()/CkMyPe()/CkNodeFirst() and check each for ckRescaleRefusal and [migratable].
- 2026-12-28 (miss, ckcheckpoint.C, defect from 2003): CkPupPerPlaceData sets numObjects = 1 on unpack on every PE but 0, so after +restart a group created on a PE other than 0 reuses a pre-checkpoint id and silently replaces that group. It was found only when tests of state after a rescale created new objects after the restart. Step that would have found it: tests of state after a restart (or a rescale) also create new groups, nodegroups and arrays from PEs other than 0, and check ids and values, not only the old objects' data.

## 2026-12-28 charm#4717 round 3
- Library-held PE numbers hide in stored callbacks as well as in members: grep `transformBcastToLocalElem` and `CkCallback(...CkMyPe())` kept in members. A pup that recomputes a PE "after a restart" handles restart, not a removal that renumbers PEs (kept processes are not unpacked).
- Before tracing a restart scenario in a group, check `[migratable]`: charmxi registers the migration constructor only with it, and a checkpoint aborts on a live group without one.
- Map read sites: `git grep -n -w -E "homePe|procNum"` plus `populateInitial`; check src/libs/ck-libs/CMakeLists.txt that a library is built before reporting it.

## 2026-12-28 charm#4734 round 2 (P77)
- For "every creation path checks X", grep what charmxi emits (`git grep -n -E "Create|SendAsync" -- src/xlat-i`), not only the runtime wrappers: the generated callback ckNew skipped the wrapper that carried the check. A string-built name ("CkCreate" << node << "Group(") escapes a full-name grep.
- For a rule that depends on restore order, compare CkRestartMain with ckmemcheckpoint's _handleProcData: they restore chares and mainchares in different orders.

## 2026-12-29 reconverse#443
- For an argv rule, first find which argv each rank parses (`git grep -n CmiCopyArgs`), then compare with classic's ConverseRunPE (rank 0 parsed Cmi_argv in place). List the start modes that return argv to a caller (initret, interop).
- For every per-PE parser, check whether a second call on the caller's argv still removes its options: once-guards that return early (CmiInitCPUTopology's seen == pass+1) leave them behind.

## Miss, charm#4717 (found by Ritvik 12-29)
- Defect: a CUSTOM array map that keeps CkNumPes() in a member and recomputes it in pup (as the manual advises for restarts) disagrees after a join: the newcomer unpacks with the new count, staying PEs are not unpacked. Round 3 rule A covered built-in maps (they override rescaleReset) but not user maps that follow the manual's pup advice.
- Step that would have found it: for each rule about maps, also apply it to a user-written map that follows the manual's own instructions; check whether the runtime gives user maps the same hook (CkArrayMap::rescaleReset) and whether the manual tells users about it.

### 2026-12-29, rescale in GPU builds

- When a change refuses one shared-memory segment, look for the others: `git grep -nE "shm_open|getppid\(|SLURM_STEP_ID"`. Here `+gpushm` was refused and CkChannel's per-host segment was not, so a channel between a process that joined and its neighbour hung.
- A process that joins shares no launch-derived name with the job (Slurm step, PMIx namespace, lcrun directory, parent pid), and it passes startup checks of the form `CmiNumNodes() > 1` because it starts as a job of one. Check every such name and check.
- A count of zero objects does not reset their transport: list the `once_flag`s, `*_init_done` flags and file-scope pointers beside the counted table.

## 2026-12-29, charm#4726 round 3 (CkChannel attach() hold)
- For a hold released "on every answer", list the ways a request gets no answer: an array message with the buffer policy to a deleted element (ckcallback.C, then bufferForLocation), a message to a destroyed array, a request queued inside an object that is deleted before it answers.
- When retire() or a destructor gains the release of one kind of hold, list every hold the object takes (`grep -n noteMigrationHold`) and check whether each one's release is reached through a table entry that retire() erases (here the copy's token): releases by element id survive the copy's end, releases by token do not.

### 2026-12-30, charm#4745 (sizer/packer mismatch)
- When a pup pass calls user or map code after it has packed state, check whether that code changes the packed state (lazy caches such as CkArrayMap::dynamicIns). The PUP::sizer and PUP::toMem passes then differ, and CkAssert(p.size()==s.size()) is compiled out in production. The sizer pass itself can be the one that changes the state.
- List map classes with `git grep -n -E "group .*: *CkArrayMap" -- '*.ci'` plus ": public CkArrayMap"; grep every CMake file before calling a library live (liveViz3d is in none).
- Sort arrays by how CkArrayOptions was built: sized constructors set bounds; setNumInitial and setEnd do not. That decides "is this manager compared".

### 2026-12-30, reconverse#445
- For "decided from the run size" rules, list launch forms in four places: charm manual.rst ~16030-16645, the reconverse branch of src/scripts/testrun (always +pe <total>), .github/workflows/apps-nightly.yaml, the reconverse README Runtime Options.
- For any process-wide libc call made by reconverse, check charm memory.C:1086-1100: under -memory isomalloc (ampiCC) the executable defines stubs (mallopt returns 1) that interpose on libreconverse's calls; memory-os-wrapper.C forwards only what is in its dlsym(RTLD_NEXT) list.

### 2026-12-30, charm#4653 + reconverse#437 (after a merge of a separately reviewed base)
- When a PR merges a newer base whose version of the same feature was reviewed separately, diff the protocol files between base and head (`git diff <base> <head> -- src/rescale tools/coordinator`): a kept-side merge resolution can silently drop the base's review fixes (here commit-by-ids, the version field, "removal does not use the coordinator").
- For fixes on a sibling PR still open, compare with the branch tip commit by commit (the head had commit 1 of 4 of #4745).

## 2026-12-30: runtime-held Converse objects across a rescale (msg-rescale-donepool)
- Rule: every Converse object charm holds is counted (CkPersistentLiveCount's live++) or released at the rescale point. Grep `CmiCounterCreate|CmiRegionCreate|CmiTargetMake` over src and pair each hit with its live++; a pool or cache without one is the site. Survivor passes rerun neither `CkPersistentInit` (_initCharm returns early, init.C ~1439) nor reconverse's `CmiRegionPeInit` (converseResumePe), so any object stamped with CmiMyPe() at creation keeps the old number. PE-stamped id allocators: `git grep -n -E "CkMyPe\(\) *<<|_ckRescaleStartNode\(\)"`.

### MISSES 2026-12-30: checkpoint layout (charm#4747, charm#4745)
- #4747 removed `entry FinishedCheckpoint` from ckcheckpoint.ci. That renumbers the later entry methods, and a disk checkpoint stores entry numbers (callbacks). A checkpoint from the previous recharm, restarted at the head, segfaults; the reverse direction aborts with P77. The review passed it. Rescale found it by restarting across the two builds.
- #4745: Ritvik's suggested `p | numArrays` in RRMap::pup lengthened every program's default-map record by 4 bytes, and the pupLayout marker did not change, so older checkpoints were misread (std::bad_alloc). Ritvik found it himself; our verifier noted only a dynamicIns cross-version case.
- Step that would have found both: for any PR that adds, removes or reorders an entry in a runtime .ci file, or changes any pup() reached from CkPupGroupData/CkPupPerPlaceData, ask whether a checkpoint written by the base restarts at the head (and the reverse). Check whether pupLayout's marker changes. If it doesn't, an older checkpoint is misread instead of refused. Between a release candidate and the release this matters most.

### 2026-12-30, R50 abort-all
- For "every abnormal end is reported over a socket", the kernel's close covers every process that dies; list the ends where the process does not die (blocked flush, stack trace) and the ends after the "normal" marker (LEAVE) but before the last collective (read the backend's exit()).
- When a test script drops its own watcher because the runtime now propagates failures, list the failures the runtime does not propagate (non-members, a job that never registered) and whether the harness has a timeout (charm testrun: none).

### 2026-12-31, checkpoint build identity
- For "refuse before misreading" in a file, write out the writer's and reader's order and list every pup before the check that runs user/binding code or allocates from a length just read (PUP_stl_container_size -> reserve).
- For a same-build identity, scan #if guards inside ::pup bodies (ck.C, cklocation.C, ckarray.C, ckreduction.C, LBManager.C, CentralLB.C, lbdb.h) to list layout switches; check per-PE registrations (initproc) that make a registration hash depend on PEs per process.

- 2026-12-31 (R53, a process takes over another's command line): grep for option values compared with `CkNumPes()`, `CmiNumPes()` or a node number right after parsing, and for `fopen(..., "w")` under a PE 0 guard; the process is PE 0 of a one-process job at that time. The first found `+LBCentPE`, which the author's tests missed.

## 2026-12-31 (charm#4674 post-merge; R53)
- For a reservation counter that checkpoints and rescale points wait on, list every path that ends a creation message without constructing the object (the group-dependency drop reaches NewChareMsg).
- When a table index becomes an id, grep hand-built envelopes: `git grep -n -E "setMsgtype\(ForChareMsg\)|setObjPtr\(" -- src`.
- For a tag stored in a pointer field, check pointer-tagging sanitizers (HWASan top byte, Intel LAM).
- For "the job's options are taken over", also list environment reads (`git grep -n -o -E 'getenv\("[A-Za-z_0-9]+"'`) and run-time setters that mirror an option (LBTurnInstrumentOn/Off, LBTurnCommOn, LBTurnPredictorOn), and check each against the state message, the owning group's pup, and whether the flag is per PE or process-global.

## 2026-12-31: a new, earlier refusal (charm#4758)
- When a new check takes over an existing test's expected message, ask whether the old check can still be reached and whether a test still covers it.
- For "groups already failed here", check the base class: CkArrayMap and CkDelegateMgr derive from IrrGroup and skip the reduction manager's startup checks.
- A new test directory runs in CI only if `.github/workflows/reconverse-ci.yaml` TEST_DIRS lists it; tests/charm++/Makefile is not enough.

## 2026-12-31, charm#4726 round 4 (CkChannel)
- For a hold taken inside a hook, check whether the hook runs before or after the test that honours holds (emigrate tests holds, then calls ckAboutToMigrate).
- After a fix makes a lookup find the element, follow the result into every function it is passed to: LBDatabase::Send looked the source up again with CkActiveLocRec() and undid it.
- Element hooks run with no object on the stack on the zero-copy pup arrival route, and libraries such as TRAM call element code directly: two sources of "the running object is not the element".

- 2027-01-01 (charm#4777): for a change that refreshes a stored field from a "fresher" source (here the process location table), list every writer of the field (`git grep` the recording call: three `->Send(` sites on the LB manager) and where each writer's value comes from. Writers fed by another protocol (persistent OpUpdate via takeAccess, device-channel resolution) can be newer than the "fresh" source and never write it, so the refresh makes their records worse. Reduce the scenario to its minimum (one migration plus any earlier table entry).
- 2027-01-01 (reconverse#454): for "end with abort() when a library's abort calls exit()", list every call in the abort sequence and check that the registration precedes each; Charm++'s MPI-interop hook (mpi-interoperate.h) calls MPI_Abort before abortAll. conv-region-shm.cpp's atExit comment states the exit-while-PEs-run rule; `git grep -n munmap -- src` lists mappings that break it. CmiIpcEnabled() is true for a process alone on its host: grep tests for +expect-ipc/CmiIpcEnabled and compare with CmiIpcNumPeers().

- 2027-01-01 (charm#4778): for a charmxi refusal of attribute X with parameter kind Y, go through each container kind and check whether the stub emits a direct C++ call or a marshalled send with CK_MSG_X, then follow that option's runtime handler (CkSendMsgInline, CkSendMsgBranchInline, CkSendMsgNodeBranchInline) to see whether it tests CMI_ZC_MSGTYPE. That separates "did not compile" from "compiled and skipped _processHandler" from "worked". Also check CkDyn (CKDYN_EP_* flags), a second route that bypasses Entry::check.

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- For a new per-PE flag set by a broadcast start, check what a PE that joins by rescale receives: PE 0's state reaches it only through `sendState`/`RescaleStateMsg`, `LBManager::rescaleJoined` (ckrescale.C) and `LBManager::pup`. A flag missing there means the joined PE misses every gate on it, reductions included.
- For a new `CkCallback` kept in runtime state, `git grep -n "rescaleRenumber()" <sha> -- src` lists every stored callback the rescale renumbers; one missing from the list is a finding whenever it can live across a rescale point.
- For "what does an element get at AtSync/ResumeFromSync that a new path without them misses", read `lbJoinStep` -> `recordLBSizes` (`UserSetLBLoad`) and `ResumeFromSyncHelper` top to bottom and classify each action by the modes it serves (found: model-based loads were 0 at every quiet step).
- A check placed in `CkLocRec::invokeEntry` misses the routes in the "every route into an arriving element" note above; name at least the charmxi `inlineCall` (xi-Entry.C), `CkDynDeliverBroadcast` (ckdyn.C) and TRAM `localDeliver` for each such check.
- For a check placed in a function that both a program call and a message handler reach (`releaseRegion` from the `OpRelease` handler), compare it with the sibling that forwards (`forwardDestroy`) to see on which PE, and at what time, the check runs.

## 2027-01-01, charm#4783 (MPI interop: an abort after startup through CmiAbort)
- For "after startup, abort through CmiAbort", grep `exit(`, `_exit(`, `abort(`, `quick_exit(` and `MPI_Abort(`, and classify each site by when it runs: before Charm++ starts, while PE threads run, after exit. Library-mode interop ranks stay alive between phases, so a test's check between CharmLibInit and CharmLibExit runs while PE threads run. A routine shared with charmrun and tools (default_skt_abort) is fixed at the runtime's caller, not in the shared routine.

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- For messages applied at a completion instead of at arrival, list every function that assumes arrived == applied (balances, the erasure at an origin array's destruction, `.done` counters) and check each for the late application: d8d1435c4b erased positive balances at the destruction, and a device put applied later added one back.
- For a flag or window that gates a migration, ask whether it lives on the element or on the location record. Bound elements share the record, so a partner's ReadyMigrate(true) or AtSyncWait opens a record-level window for an element that closed it.
- Where two unmerged branches decide the same question (the quiet-step branch's migratesAtSyncStep treats a quiet step as joined; S1b's noteLBOrder reads only AtSyncStepInFlight()), report it against both: the merge will show no textual conflict.
- After a merge, diff the doc sentences the merge carried (persistent-family.md on `.done` counters and the Gets hold) against the code paths the other side added.

## 2027-01-02, charm#4784 round 3 (quiet steps)
- For a "these messages are migration traffic" exemption, list every caller of the sending function (`grep -n "requestResolve()"`: four callers, all program calls) and check whether any is reachable from the runtime alone under the rule's promise.
- For a "program traffic in flight aborts" rule, list three classes: delivery routes (into invokeEntry and around it), program callbacks the runtime sends for outstanding operations (`grep -n -E "\.send\(|cb\.send\(" ckpersistent.C ckdevicechannel.C`, then target-side against source-side completions), and external request sources (CCS handlers, liveViz). Source-side completions (a put's `.done` or `.local`, a channel's source-done after DONE) are what a rule written from the target's side misses.
- Compare each new API check with its sibling's implicit forms: the region side checks a handle's release on assignment and destruction, so check the channel's destructor and operator= for the same case.
- A test that sends a callback to a chare "which may run during the step" shows where the usual target (the element itself) would abort; read such comments as evidence against an "unchecked" sentence in the docs.

- 2027-01-02 (charm#4784): for a new step kind said to "count as a blocking AtSync join", list every action of the blocking join (lbStart, lbJoinStep, AtSyncWait): ReadyMigrate(true) is the one that decides whether a balancer's move leaves. `git grep -n "nextPe = toPe"` lists stored moves, `git grep -n "checkBufferedMigration("` the release (invokeEntry only): a step in which elements run no entry methods never releases a stored move. When a PR rewords one stall report, grep the others (arrivalWatch, HeldMoveLister) for remedies the new mode refuses.
