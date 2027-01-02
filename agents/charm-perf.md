# charm-perf: techniques

- Target scale to reason about even when no test runs it: 1000 physical nodes x ~100 cores x 4-8 GPUs, ~100,000 PEs, ~10^6 chares (array elements), many arrays and sections.
- Per change, ask: work per message on the hot path; work per PE, per node, per element, per array; anything O(P) or O(N_elements) on one PE (PE 0 especially); any message that every PE sends to one PE (a gather without a tree); a broadcast followed by P replies; a lock taken by every PE of a process on every message; a global barrier or reduction added to a path that had none; a chain of dependent messages whose length grows with P or the tree depth (critical path); memory per element or per PE that becomes large at 10^6 elements.
- Reconverse single-process runs at 128 PEs were 4.8x slower before the SpECTRE lock fix: a lock per message per process matters at full node width.
- Measurements: Anvil, exclusive node, pinned, hwloc build (check CMakeCache), report speedup = baseline/new.
- Trial 2026-12-03 (blind): on #4348 found the O(P)-at-PE-0 GPU-trigger sample stream and vote, an O(n^2) per-sample loop (GetObjDataSz twice per contribution), and independently two items of the human review (CUPTI map read without its lock; hapiClearCuptiData never called). On #4167 found that the change takes entry methods out of the LCI device progress lock (a benefit at full node width).
- Grep for "count to CkNumPes() on PE 0" patterns (point-to-point to PE 0 from every PE) - the first thing to check at 1e5 PEs.
- When code depends on an epoch-gated build, grep for callers of its reset function.
- For an added QdCreate/QdProcess: on worker PEs it is one add; the only path that sends a message needs CMK_IMMEDIATE_MSG (0 on every reconverse arch).
- Without a GPU, the GPU-trigger sample stream still runs point to point, so its O(P) cost can be measured on CPU nodes.

## Many-to-one and one-to-many: name the collective (Kale, 2026-12-03)

Every PE sending a message to PE 0, or PE 0 sending P (or E) point-to-point messages in a loop, is a known pattern with a known fix: a reduction for many-to-one, a broadcast (or section multicast for a subset) for one-to-many, and where neither is available a simple spanning tree over PEs that does the same thing by hand. The finding must name the replacement and its depth (O(log P) steps) against the serial O(P) on one PE. Look first for a reduction that already runs on the same schedule: adding a flag or a count to it costs nothing extra. Examples from #4348 and #4379 (MetaBalancer.C): empty-PE registrations to PE 0 (could ride on the statistics reduction every PE already contributes to), `TriggerNoObjPes` (E sends from PE 0 per iteration; a group broadcast or section multicast instead), `RequestEmptyReports` and the GPU-trigger vote counted to CkNumPes on PE 0 (a reduction).

## From live runs 2026-12-03 (#4379, reconverse #360)
- Count E (PEs with no objects), not P, for MetaLB's PE-0 loops; under TreeLB the no-object list is never cleared, so a per-registration scan is full length every step.
- A stuck group reduction keeps buffering later contributions in futureMsgs/futureRemoteMsgs (ckreduction.C): follow ContributeStats there to cost a stalled MetaLB.
- Reconverse CmiReduce and node broadcast are 4-ary trees, but a concatenating merge still sends O(P) bytes to the root.
- Adding a field to a per-PE gathered struct: check padding (_procInfo 20 -> 32 bytes, not 28).
- libstdc++ map::emplace allocates before the key lookup; libc++ (Mac) does not, so a Mac build hides the cost. Prefer try_emplace.

## 2026-12-04, reconverse region-r (pre-PR)
- Where completions run decides who pays per-completion work: on ibv with native put-signal, puts up to LCI's max_bcopy (8192-byte packet minus header) complete inside the post, on the issuer; larger puts and every RDMA get complete through progress, on whichever PE holds the device lock (one device per process by default).
- To measure added per-completion cost: 8-byte RDMA get rate at 1, 8 and 32 PEs per process, base and head interleaved, 5 reps, pinned with `+pemap`. Spread is about ±1% at P=1 and P=8; at P=32 about one run in five is ~14% slow on either build, so compare medians. region-r's in-flight atomic pair measured within 2% (job 22551779); benchmark `region_rate_bench.cpp` kept in ~/software/commperf/angles-rcR/perf/.
- 64 KB puts at P=32 are unfair across PEs (slowest PE 3.6-11x the fastest within a run); use the mean per-PE time and do not judge from that configuration alone.
- Existing limit, not caused by region-r: one LCI device per process caps RDMA get completions at about 0.95 M/s for P=1..8 and 0.53 M/s at P=32. Worth a separate look with `+lci_ndevices`.
- Small-message ping-pong moved 15% between two builds that differ only on an unrelated path (code placement). Before reading a 1-5% difference at small sizes, build the same code twice.
- Compute cache-line layout of an alignas(64) record by hand from the static-asserted sizes; compute base and head separately (region-r: the growth from 256 to 384 B came from the embedded CmiTarget, not from the new field).

- 2026-12-04 (#4389 port): for a change that turns a vendor guard into a neutral one, the code newly compiled in the target build is the old vendor guards now neutral PLUS every block that already tested the neutral macro (list with git grep -n -w CMK_GPU <base> -- src); those blocks are not in the diff but carry most of the new cost. In strategy code, look for a scan over all PEs nested inside the loop over objects and compare with the #else path, which may use a heap. A per-step device query can look cached when the cache is filled only by another path (props_initialized set only under CUPTI).

## 2026-12-04, charm persistent-m1 and Q11 (pre-PR)
- Before costing a hook "per message", grep the hooked function's callers: `CkLocMgr::callMethod` is a migration, LB and deletion path; ordinary entry methods go through `CkLocRec::invokeEntry`.
- Converse caps counters and regions at 65,536 per PE (`kMaxCountersPerPe`/`kMaxRegionsPerPe`, `+counter_table`). Check any pool that holds Converse counters against the peak outstanding inside one entry method, since counter actions run from the scheduler, never inline (persistent-m1's `.done` pool).
- In teardown code, look for a loop over an owner's whole record set inside a per-region operation (O(R^2) over a full teardown), and for per-object messages where Converse already aggregates per process.
- On recharm Linux, `CkMyPe()`/`CmiMyPe()` is a PLT call into the shared libreconverse with a general-dynamic TLS access: about 15-25 instructions, not one load.
- Whether urgent messages can keep ordinary messages from ever running reduces to bounding the supply: what produces each urgent message, and whether a handler can produce another without ordinary work in between.

## From the #4382 fix review (2026-12-05)
- For a per-record container, ask its maximum length for one record: a many-to-one gather makes it N long, and front erase with FIFO completions is O(N^2) per gather. In the Post API the regular-entry message is the same envelope as the post message, so an envelope flag can replace a side table.

## 2026-12-05, reconverse #360 round 2 (4e833fe)
- An affinity "does the mask fit" test must say whether it counts PUs (hwloc_bitmap_weight) or cores. On SMT hosts a one-core mask passes a PU count with 2 PEs and puts both on sibling threads. Anvil has no SMT and cannot show it; use frontier.md's SMT table for the cost.
- Struct size of a gathered entry: compute offsets at base, the previous round and head separately (an 8-byte field at offset 20 pads 20 -> 32 bytes).
- A per-PE loop on PE 0 whose key is per process: a "skip if already filled" check cuts work by PEs per process.

## 2026-12-05, charm#4399 (drop messages for destroyed groups)
- A hot-path question can be settled without a timing job by comparing compiled code. Find an existing build whose relevant sources are byte-identical to the base: compare `git -C <wt> rev-parse HEAD:<path>` with the base's blob hash for each file, check `git status` is clean and the object is newer than the source, and check `flags.make`, the compiler and the reconverse pin. Then diff one function at a time with `objdump -d -r --no-show-raw-insn`, path by path. Compare only functions whose inputs are all identical: unrelated header changes (cklocation.h) moved other functions by ±40 instructions.
- `objdump -d -r <obj> | grep ARM64_RELOC_BRANCH26 | sort | uniq -c` over one function lists what it calls; on both builds it shows whether a helper is inlined.
- On reconverse `CmiImmediateLock`/`CmiImmediateUnlock` are `CmiLock`/`CmiUnlock` (a pthread mutex): every group message takes `_groupTableImmLock`, about 20-40 ns uncontended. Count a lock and an unlock per call when costing group-table paths.
- reconverse `CmiAlloc` sets the zero-copy type field to `CMK_REG_NO_ZC_MSG` (convcore.cpp:1034-1040), so a Converse message cast to `envelope*` (`CkInsertIdxMsg`) reads as an ordinary message in zero-copy type tests.

## 2026-12-05, charm#4399 second run (after rework, 29181c0a2)
- A compiled `push_back` shows a struct's size without building anything new: in `deferArraySend` the end pointer advances by `add xN, xM, #0x28` on base and `#0x30` on head.
- When the base stand-in build differs from the base in one header, compare only the branches the PR changed and account for each remaining difference: the defer path of `CkSendMsgArray` differed by exactly two `mov`s (the default arguments), which separated the PR from the header change.
- `[inline]` group entries (`insertElement`) are called directly by `CkSendMsgBranchInline` when the destination is local, so code that re-issues held inserts runs element constructors inside its own handler; include them when bounding how long that handler runs.
- For held work that changes from "re-queued at the back" to "re-issued in the handler", the total work is unchanged. State the cost as the per-PE bound E x per-item cost added to the wait of messages already in the queue, and check that E per PE does not grow with P.
- `sbatch --test-only -p debug` answering `QOSMaxSubmitJobPerUserLimit` means the account's own pending debug jobs fill its quota (two on 2026-12-05), not that the partition is unusable. `--test-only` creates no job (checked with squeue).

## 2026-12-06, charm#4350 (device pool, staged migration, admission check; c9ae5b4ae2)
- To cost a device allocator, list every runtime caller of `hapiMalloc`/`hapiFree` (`gpumanager.h:626/683`, hapiWorkRequest buffers, is a per-work-request path), then count mutex acquisitions along one migration at source and destination.
- Look for loops of driver calls (`cudaEventQuery` reaps, `cudaMemGetInfo`) inside process-wide locks, and O(free blocks) free-byte sums; a running counter or "check pool free first" usually removes them.
- A "skip this walk when X" suggestion must list every way the skipped quantity can be nonzero while X holds: the verifier rejected "skip the sizing walk when the element has no ledger blocks", because raw `cudaMalloc` buffers pupped with `PUPMode::DEVICE` have no ledger blocks and a nonzero payload.
- 2026-12-06 #4402: a guard "skipped for stable arrays" means "paid by default" (anytime migration defaults to on, init.C:460).
- Anything left in an array's `BcastQueue` without stable locations is kept 60-120 s (spring cleaning): steady-state memory is about rate x size x 90 s per process per array; with LCI a `CmiAlloc` of 16 MB or more is also registered (pinned).
- To answer "how much of the zero-copy gain is given back", tabulate CPU copies, runtime buffers, retention, and what the other elements wait for, at one element per process and at n.
- 2026-12-06 (reconverse #360 r3): trace `getPUListForAutoAffinity` by queue: a child goes into `depthqueues[parent->depth]`, so the container's children share its queue and its grandchildren interleave. One PU per core first holds whenever the cores' parent is not the container; the order across packages for the first few ranks is not breadth-first.
- 2026-12-06 (reconverse #360 r3): to judge a "fall back to main's placement" policy on SMT hosts, compare the fallback map with the within-mask map under the launch's real cgroup. Under Slurm (step cgroup = union of the task masks) they coincide when PEs = PUs; they differ under taskset, numactl or mpirun, and two co-located runs that both fall back choose the same PUs.
- 2026-12-06 (reconverse #360 r3): frontier.md's "+pe 8 -> L#14i over 112 PUs" shows hwloc's logical PU order there is core-major with siblings adjacent; use it to map rank blocks to Slurm masks without a run.

## 2026-12-06, charm#4350 round 2 (12 local commits 7ed3533163..929cfc2869)
- When the perf programs ran against an older build (deploy11-perf.sh used c9ae5b4ae2), ask which measured function differs between that build and the head: grep the measured entry points (`hapiDevPoolMalloc`, `hapiDevPoolFree`, `hapiDevPoolReachBytes`) in the diff.
- For a changed admission formula, bound new minus old over all inputs (here (0, unit]) instead of working examples; then check that admitted growth cannot exceed free memory, and whether grown segments are ever released (`grep -n hapi_devpool_arenas` shows only `push_back`).
- For held work retried on events, list the retry triggers (`requestArrival`, `releaseArrivalSet`, `stagedPayloadSent`, the timer; not every `hapiFree`) to bound retries per step, then cost one retry per state: a hold by the check costs a check; an admitted take that fails costs a full take plus one failing `cudaMalloc` under the pool mutex (buddy_allocator.cpp:98-105), measurable on any GPU node with a raw ballast.
- Removing a "try without growing first" pass loses nothing when the remaining pass calls the same function from the state the removed pass restored; the saving per miss is the removed pass's k calls and k frees.
- Manual text is in scope: a recommended blocking `hapiStreamSynchronize` is a perf item. The non-blocking form is `hapiAddCallback(stream, CkCallback(fn, param))`; a function callback runs on the PE that built it.
- 2026-12-06 (reconverse #340): moodycamel's `try_dequeue` stops after 3 non-empty producers (concurrentqueue.h:1132), so its walk is long only when most registered producers are empty. Use this to predict where a shared FIFO beats it (ping-pong after fan-in) and where it does not (many active producers).
- 2026-12-06 (reconverse #340): for any "first touched by the consumer" claim in reconverse, check the order in `converseRunPe`: `CmiInitState` runs before `CmiInitCPUAffinity` (called by Charm++'s `_initCharm` or a test's `moduleInit`), so per-PE structures built there are touched by unpinned threads.
- 2026-12-06 (reconverse #340): for a recycling pool, trace which objects circulate after a burst from the claim order and the deposit order (first non-null, first null); it shows whether producer-allocated memory stays in use.
- 2026-12-06 (reconverse #340): before reading a throughput benchmark with no flow control as "contention", estimate its backlog (senders x count against the consumer's rate). If the backlog grows, the benchmark measures allocation.
- 2026-12-06 (reconverse #340): on x86, a store must drain before the next locked RMW, so a push that stores into a cache line shared with other producers adds a serialized line transfer in front of the counter's.
- MISS (2026-12-06, reconverse #340): perf stated that memory stays bounded by the largest backlog, repeating the header's claim. The verifier rejected it for repeated bursts, and Delta job 25043937 measured about 129 new segments per round. Trace the allocate-or-reuse path and ask whether the allocating thread can reach every free object, instead of repeating a bound stated in the header.

## 2026-12-07, charm #4350 round 2 (b196ef21bd)
- For a per-item worst-case reservation, test two inputs: k >= 2 items of one size, and a pool that already holds a free block that fits. A sum of per-item worst cases counts shared growth twice (one 2B arena holds two staging blocks of size B), and a free block that the reach already counts is counted again by the reservation.
- To cost a hold that is too strict, check whether the event that lowers the held-for quantity is one of the retry triggers. A pack is not one (`emigrate` only calls `ckClearPendingPack`), so another PE of the device sees the floor drop only through the retry timer (2 ms doubling to 1 s, reset only at a grant), and holds are served in arrival order, so every later arrival waits behind the held one.
- vmm sizing: `RangeHeap::grow` maps `roundUp(need - tail, chunk)`, but placement skips to the next chunk boundary when the block does not fit the tail, so chunk tails are wasted. Count chunks per block for blocks above half a chunk, never bytes.

## 2026-12-07, charm #4395 later round (e715505640..3041b58fcf)
- For a blocking host wait added as a correctness fix, find which stream it waits on. `hapiStreamSynchronize` on the default post stream (`hapiStreamPerThread`, ckrdmadevice.h:32) waits for every kernel the PE has queued, not only the copy, so one receive in a halo exchange can block for milliseconds and overlap is lost.
- Before accepting such a wait, look for a completion callback that already exists on a LOCAL event (`hapiAddCallback` driven by `recordEvent`, hapi_impl.cpp:3019). Moving the flag store into that callback keeps the fix without blocking the PE; the cost is one HAPI poll of delay before the peer can free the buffer.
- Look for waits inside per-buffer loops: k buffers give k serial host round trips. Issue all copies, then wait once per distinct stream after the loop.
- After a wait is added, list the operations that became dead (an event recorded that nothing reads, a callback queued after a completed wait).
- A transport that loses copy/flight overlap may become slower than the fallback (RDMA) at small sizes; propose a measurement and a size threshold, not a verdict.
- For a strategy that replaces a scan with ordered sets (GRCG), check equality with the old result including ties and exact keys, cost per object, and memory at P=1e5 (about 13-15 MB here).
- When a new path reuses per-PE helpers (fillData, PHeap), check whether the normal path uses a different unit when device time binds (per GPU group); in CentralLB search mode an early return in work() saves only the strategy, not the stats broadcast already done by ReceiveStats (C1b, 2026-12-07).
- (charm#4423, 2026-12-07) reconverse's thread queue is a moodycamel ConcurrentQueue: 1 atomic RMW per enqueue (`pushed`), 3 per dequeue for implicit producers, and `try_dequeue` walks producers newest first with ties to the newest, so a one-deep self chain can pass over another producer's single message forever. CsdSchedQueue (CsdEnqueue) has no atomics. reconverse's tests/self_pingpong (#267) measures one self-send cost with a single standalone build.
- Before assuming AMPI traffic takes a Charm++ send path, check AMPI_PE_LOCAL_IMPL: production AMPI delivers PE-local sends inline.

- 2026-12-11 (C2a-1): to cost a reconverse backend collective, read the LCI source in a build's `_deps/lci-src` at the tag reconverse pins (`RECONVERSE_AUTOFETCH_LCI2_TAG` in reconverse's CMakeLists.txt). At f54e1d86 `allreduce_x` and `reduce_scatter_x` implement only `direct` (N-1 sends per rank); `reduce_x` is a binary tree, `broadcast_x` picks a tree above 8 ranks, `barrier_x` is dissemination. Any reconverse caller of `allreduceSumLong` is O(N) per process.
- 2026-12-11 (C2a-1): `+rescalable` forces one PE per process, so cost a rescalable path with N = P processes (1e5 PEs = 1e5 LCI ranks, 100 per node).
- 2026-12-11 (C2a-1): in a "loop until two rounds agree" protocol, check the initial value of the "previous" vector: {-1,-1} makes 2 rounds the minimum and doubles the collective cost of every call.
- 2026-12-11 (C2a-1): reconverse's line "quiet after N flush rounds (x ms)" starts its clock after round 0, so it times one barrier plus one allreduce: a ready probe for an N-sweep with no code change.
- 2026-12-13 (#4487 fix): for a change that only moves existing calls within one function, confirm the moved calls are constant per array per PE, that the one looping call keeps its bound, and that the move crosses no loop or send; 6 tool calls.
- 2026-12-13 (#4489): for a fix that adds counted messages, check two things. First, each new counted send to a child precedes that child's freeup. Second, the increments sit on per-rebuild handlers, not per-multicast ones. That settles "held longer" and "hot path" without a run.
- 2026-12-13 (mcast-proxy-copy): for a forwarding-pointer design, ask three things:
  - is each record reused;
  - does any path shorten the chain;
  - what does a hop wait for ([expedited] skips the queue but not the running entry method).
- 2026-12-13 (mcast-proxy-copy): hop latency is about network latency plus half the application's grain, times the chain length. sizeof(CkSectionInfo) = 24 bytes.
- 2026-12-14 (mcast-home-root): For a "root stays at home, others forward" design, cost three terms per forwarded operation: latency + size/bandwidth (unpipelined: the split starts only at home), about half the running grain at home for an [expedited] forward, and the return hop of the reduction result. Compare against the per-LB cost of the removed protocol.
- 2026-12-14 (mcast-home-root): An empty error-checking helper under `if (x == CkMyPe())` still costs a call in production: CmiMyPe() is opaque at the reconverse pin.
- 2026-12-14 (mcast-home-root): The concentration question for a fixed-home design reduces to where ckNew/ckSectionDelegate runs for each section that resetSection was called on (OpenAtom Hartree: readonlies created on PE 0).
- 2026-12-14 (C2, post-one-transfer-path): when a change routes an inline batch through a per-item function, check whether that function re-parses shared state (here the PUP buffer, ckrdma.C CkPerformRget). That gives an N^2 term. Then bound N from the IDL: for posts, N is numRdmaRecvParams (xi-Entry.C), the count of nocopypost parameters, fixed per signature.
- 2026-12-14 (C2, post-one-transfer-path): CkNcpyBuffer entries in a marshalled message vary in size, because CkCallback::pup writes per-type fields. A walk can stop early at an index, but it cannot jump to it without recording offsets.
- 2026-12-14 (C2, post-one-transfer-path): performRgets is a plain loop of performRget, not a batch API. A "batch vs per op" question in Charm++ zero-copy reduces to issue order, not to the number of network operations.
- 2026-12-14 (#4506 round 1): For a change that swaps pack and unpack around a shared nokeep forward, count conversions per process per broadcast before and after along each caller, including the pack/unpack inside deregisterMemFromMsg under CMK_REG_REQUIRED.
- 2026-12-14 (#4506 round 1): Writes by the first receiver to a block shared by peers (in-place unpack) invalidate cache lines on every reading peer; moving them to the forwarder before the push is a small gain.
- 2026-12-14 (reconverse G2 round 1): For a lock held across driver calls, list every function that takes that lock (here g_lock: attach, detach and the urgent attach-protocol handlers) and the driver call's cost (an IPC open is 0.1-2.7 ms). A batched attach of many allocations then holds it for milliseconds to seconds. Fix shape: open outside the lock under a table-only lock with an "opening" state; collect closes under the lock and run them after the unlock.
- 2026-12-14 (reconverse G2 round 1): In a per-registration path, do the table lookup before any device query; a driver query that is slow on its first call (cudaGetDeviceProperties, about 1 ms per device) run under a lock belongs at init or in a key cache.
- 2026-12-14 (C5, post-docs-hints round 1): Price per-message bookkeeping against the message kind's fixed cost (one map node allocate/free plus 2-3 hash operations, about 0.2-0.5 us, against a device message) and check whether it arms a timer. For registration changes, count registrations per transfer and note that LCI registerMemory takes the process-wide m_liveMrsMutex on each registration and deregistration.

## 2026-12-15, rescale C2a-4 (#4510), C2a-5 with the #4463 fix (#4512), C2b-1
- (C2a-4) For a change that relies on CCS, cost the server path, not the handler. A handler that takes `CcsDelayReply` and returns does not block, but PE 0 blocks in `skt_recvN` for up to 600 s per read (sockRoutines.cpp:468, `skt_select1(..., 600*1000)`) before any handler runs, and each received byte restarts the wait (reconverse#366). `CcsServerCheck` exists only under `++server`, `++server-port` or `++server-auth`, only on PE 0, and polls at `CcdPERIODIC` (1 ms) with one zero-timeout `select`. The stall does not depend on P, so 1 to 4 nodes measure it; give the loss as T x P core-seconds (600 s at 1e5 PEs is about 16,700 core-hours per silent connection).
- (C2a-4) A `CkCallback(fn, param)` built and sent on PE 0 runs inline (ckcallback.C:277-279); check where `cb.send` is called to see whose critical path the callback's work (a socket write) is on. For a reply token held until the final outcome, bound the number outstanding through the supersede logic (here at most 2: the pending request and the one in the rescale point).
- (C2a-5) sizeof a class without a new build: `objdump -d` of a function that does `new T` shows `mov w0, #<size>` just before the `__Znwm` relocation; a Converse message's size is the immediate before `_CmiAlloc`. Valid when the worktree's build object is newer than its head and `git status src` is clean. Field offsets in the disassembly (`[x20, #0x88]`) confirm a hand layout.
- (C2a-5) Allocator rounding: a glibc or dlmalloc chunk is round16(n + 8). Two stacked PRs that each add one int after a bool can each be free (160 -> 168 stays in the 176 chunk) and together cost 16 B (176 -> 192); check the combined stack. An int placed after a bool that shared a 4-byte slot with another field costs 8 bytes, not 4 (VA6).
- (C2a-5) Before asking for a timing run under rule F6 (doc/internals/feature-combinations.md), look up the spread of earlier such jobs (AtSync E = 1/256: 85-124% on Delta). When the predicted effect is far below that spread, propose the objdump comparison as the deciding evidence and the timing run as the formality.
- (C2a-5) For a design that defers work to a step's end and issues it inline, cost moving the work from the step's idle wait onto the critical path after the resume (D x per-item cost per PE), and check whether the resume is a direct call (cksyncbarrier `resumeClients` calls `fn()` directly), which decides what waits behind the loop.
- (C2b-1) For a "cost when the option is off" question, list the values the state can take with the option off (`rescaleRefusal` lets only an empty or all-ones keep list through), then grep the tests for how they call the API (lbrescale passes an explicit all-ones vector, so the "loop over an unused P-byte list" case is the one tested; V15).
- (C2b-1) A conditional `char` store in a loop over two `std::vector<char>` blocks hoisting and vectorization (a char may alias anything); cost it at about 1 ns per entry.
- (C2b-1) Check a new reducer's streamable flag against the reducer it replaces (`sum_int` is streamable, ckreduction.C:1847); the critical path stays the same, and only the time at which the reduction is computed moves.

## 2026-12-15/16, CkMulticast home root rounds 2-3 (mcast-home-root), lazy delegation lookup (proxy-lazy-delegation)
- (home-root r3) A per-sequence-number map entry reset to 0 instead of erased grows by one node per completed operation once its owner becomes long-lived; cost it per section per step over a run.
- (home-root r3) Price a change on the undelegated send path by disassembling the production object of the send function (two instructions and one taken branch here), not by a timing run.
- (home-root r3) A lookup reached from every send can enter `CkLocalNodeBranch`, which runs `CsdScheduler(0)` until the nodegroup exists; flag a scheduler loop inside the caller's entry method.
- (lazydel) Once a pointer is no longer cached, generated code that calls `ckIsDelegated()` then `ckDelegatedTo()` does two lookups; emit one lookup into a local. Group ids created off PE 0 are negative and take the hash path; unpublished nodegroup ids take a process-wide lock.
- (lazydel) A sizeof change of a base proxy class is an ABI change: list out-of-tree builders (charm4py extension, sibling libraries) and ask for a CHANGES line.
- (lazydel) A fix that turns silently undelegated sends into forwarded ones moves payload to the root: K non-root senders cost O(K) at the root; say so in the docs.
- (4531) `+skip_cpu_topology` turns every process into its own physical host; `LrtsPeOnNode` then locks a process-wide mutex on every call. Check for it whenever a per-element loop goes through `CmiGetPesOnPhysicalNode`. The same flag lets host-indexed loops be measured at 128-1025 hosts with that many single-PE processes on a few nodes.
- (4531) For a space-filling-curve enumeration, compute the number of points from the dimensions (pow2(max dim)^ndims), not from the valid points, and check it for int overflow at machine sizes (1025 hosts: 2048^3 wraps to 0).
- (4531) For a "called only when a map is built" claim, list each map's constructor, `registerArray` and `procNum` separately, then grep the C wrappers (`TopoManager_*`) for callers in charm and in the reconverse pin; some have none.
- (4530) For a fix that adds a location request on a "never seen this id" path, ask whether the reply can be older than the information that sent the message here. On classic `requestLocation(id)` asks the id's home while `informHome` updates only the index home (they differ after `insert(onPE)`), a new `CkLocEntry` has epoch -1 and accepts any reply, and the hop cap in `recvMsg` is commented out, so held messages bounce between two PEs until the `immigrate` runs.
- (4530) To bound a walk over a cache map across a long run, grep for its erase or clear: `idx2id` has neither, so it holds every index the PE ever created, received or addressed by index. To learn whether an application inserts with an explicit PE (which separates the id's home from the index home), grep its `.insert(` calls for a trailing PE argument.
- (4528, own fix cc3d9854d) For a change confined to a `CcdPERIODIC_*` callback, check how often the callback runs and how often the changed code runs inside it, then cost loops per process per minute; this settles "not applicable" in under 10 calls.
- (4528) A per-rank array written once per tick costs nothing measurable even with 16 ranks per cache line; false sharing matters only at per-message rates.

## 2026-12-17, charm#4270 RDMA destination alignment (local pre-PR, reconverse rdma-align-64 014520e + charm rdma-align-64 e46914e3b)
- reconverse `comm_backend::malloc`'s fallback is the allocator for every one-process run (init exits the backend when gNumNodes == 1) and every LCW run (no malloc override); a change there is on the common-regime hot path.
- LCI slot = pow2(request + 48). To cost a header-layout change, write the request formula before and after.
- glibc `posix_memalign` with alignment > 16 bypasses tcache and takes the arena lock (before 2.38); charm's reconverse build uses glibc unless RECONVERSE_USE_JEMALLOC.

## 2026-12-18, HAPI +gpumap none follows the current device (local branch hapi-gpumap-none-device, base e1fd11ef2 head b2e87c676)
- When a change touches an accessor that has a cached sibling (hapiMyDevice / hapiMyDeviceKey), grep the callers of both before costing LB and migration paths; here every LB caller used the cached key.
- When a "reported once" flag changes from thread_local to a process-wide atomic, look for an unconditional exchange/fetch_or on a frequent path; recommend load-then-exchange, and list the file-scope statics the hot function reads as false-sharing candidates.
- Before costing an added call per completion, note what the function already pays (here a 1-3 us driver call); that bounds the share without a run.

## 2026-12-18, charm lb-predict-load (local, before its PR; 7d9ed0d1f, round 2 5eb211d05) and diffusionlb-port (local, before its PR; 81be2748a, verified at b26b021fc)
- (predict) For a per-element hook added to a stats pass, count what a program pays when it overrides nothing (indirect call, manager map walk, one virtual call per bound array) and compare with the base per-object cost of the pass: here 2-3x `GetObjData`'s. Registering the callback only when a class overrides the hook removes the cost.
- (difflb) For an iterative balancer, multiply PE 0's per-round gather (one message per process root, about 3 us each) by the round limit: 40 rounds at 8,000 processes is about 1 s per step. A tree that replaces the gather must keep its messages `[expedited]` (lb-strategies dropped a CkMulticast reduction that was not: 0.3 -> 64 ms).
- (difflb) A convergence test that divides by `max(load, 1e-12)` lets the lightest process set the round count; check for exact-zero cutoffs before claiming it always runs to the round limit.
- (difflb) Grep balancer constructors for `LBTurn*On`: an unconditional `LBTurnCommOn()` charges every array send of the program (about 0.2-0.5 us each), also in one-process runs where the records are never used.

## 2026-12-19, reconverse#406 (Windows hwloc affinity, ericjbohm, head c7d3d92)
- For an affinity or porting PR, first grep the callers of every function in the diff. If all are init-time binding paths and the only messages are the existing physical-node-0 gather in `CmiCheckAffinity` (`CmiNumPesOnPhysicalNode(0)-1` senders, not P), the angle does not apply. That took 6 tool calls.

- 2026-12-19 (#4568): a diff that only rearranges a scalar assignment in a per-step stats builder is settled 'not applicable' in a few calls: caller count, whether the message-allocation line changed, bit-identical value when the flag is off.

- 2026-12-19 (reconverse #408): for a setup-only protocol change, cost it as added rounds and hops relative to what the base protocol already does on the same PE, and check the n=1 (one process per host) path. Ask whether holding the existing exchange's reply would give the same guarantee with zero added messages.

- 2026-12-19 (#4574): check comparators for out-of-line CkNumPes()/CkMyPe() (nm the .o: _CmiNumPes undefined in reconverse builds); count tied comparisons as N*log2(run length); check whether a new sort repeats an existing one on the same primary key. Legacy LB names map to PE_Root at every scale (TreeLB.C:36-39).

## 2026-12-21, charm#4592 (+gputrace)
- Function-local static accessor: count the guard-byte load when costing "a branch at most".
- CUPTI record parsers: std::string from k->name + emplace into a string map = 2 malloc/free + hash per record; CUPTI shares the name pointer, so key a cache by pointer.
- Process-wide consumers (one CUPTI thread): state cost against PEs per process, not P.

- 2026-12-22 (reconverse#418): a standalone CUDA microbenchmark (nvcc, -lcuda, no charm build) settled driver-query costs in one Delta job: cuPointerGetAttribute 37.5 ns live, 1.16 us on a freed pointer; pointer queries serialize per process (8.1 M/s at 1 thread, 3.1 M/s at 32). Delta A100s report DMA_BUF_SUPPORTED=0. A cyclic working set larger than an LRU cache gives 0 hits, so "past the limit it behaves as before" is false when a miss costs O(L).

- 2026-12-22 (reconverse regcache follow-up): when a cache key changes from buffer to allocation, cost the registration size, not only the count: a whole-allocation key registers a user's 40 GB cudaMalloc for one 1 MB send, a failure is fatal (getDeviceMR passes no allow_fail), and a lazy per-device slot lets several PEs register the whole range before the CAS. nvcc rejects -Wl, flags: use -Xlinker. Delta gpuA40x4-interactive starts in minutes when A100 interactive does not.

## 2026-12-22, charm#4609 (stepSyncBit for non-AtSync migratable objects)
- To find who newly pays a gated collective, list every `RegisterObj` caller: one in the tree (`cklocation.C:2676`), plus the public `LBManager::RegisterObj` used by applications such as NAMD (NAMD's source is not on this Mac; its claim stays PLAUSIBLE). Then grep `src/libs/**/*.ci` for `array [` and check each class for usesAtSync, `setMigratable(false)` or `bindTo`. Here that found CkIO's `BufferChares` and `WriteSession` (`ckio.ci:175`, `:183`). ChaNGa's source is at `~/software/changaAlltoall/changa`, for checking whether its helper arrays are bound.
- Addition to the C2a-5 sizeof note: after reading the base size from the `mov w0, #imm` before `__Znwm` and computing the head by hand, apply each allocator's rounding: glibc chunk = round16(n+8) (112 and 120 both take 128), macOS 16-byte quantum and jemalloc classes 96/112/128/160 (112 -> 128). A new `bool` declared beside an existing small member (`LBObj::joinedStep`) keeps the size.
- `sync_resume_check -mode 1` against `-mode 2` is a ready A/B for the cost of the synchronized resume: the same program with helpers pinned and not pinned.

## 2026-12-23, local fix for charm#4565 (DistBaseLB restart)
- For a fix that moves constructor code into a pup-on-unpack function, three checks settle the perf angle without a run, in about 20 calls: (1) grep the init function's callers (constructor and pup only); (2) list every unpack site for that object kind: groups unpack only in `CkPupPerPlaceData` (ckcheckpoint.C:718), which creates the group with its migration constructor just before `virtual_pup`, ckmemcheckpoint does not pup groups, and `CkPupProcessorData` has no caller; (3) list what the init allocates or registers (`AddStartLBFn` adds one heap record to a list that `LBManager::pup` does not save).
- `LBManager::ProcessorSpeed` is a function-local static that returns 1 unless `+LBTestPESpeed` is given. With that flag, the first call per process runs a CPU benchmark of about 0.6 s.
- Addition to the 2026-12-18 `LBTurnCommOn` note: a restart fix that calls `LBTurnCommOn` again in the unpack restores the per-send recording cost that the first run already pays. Report it as restored, not added.

From charm#4618 (`+mpi_thread_multiple`, classic MPI-SMP, 2026-12-23):
- For a change of MPI thread level, count MPI calls per message and per comm-thread pass. In the classic MPI layer the multiplier is `ReleasePostedMessages`: one `MPI_Test` per outstanding send per pass, caps compiled out. A ping-pong keeps that count near 1; `benchmarks/converse/ping_ack -msg_count N` does not.
- If an option is required for correctness, the application has no valid "off" baseline: measure its cost with a program that does not need it.

From reconverse#428 + charm#4626 (a poll source in the scheduler, 2026-12-23):
- Slot-table changes: port `add_list_of_handlers` to a few lines of Python, print the 64 slots, and count the start indices from which a sweep reaches the new handler before a `CsdSchedQueue` slot. The slot count alone misleads: a handler pushed after `pollProgress` lands at the end of the table, so weights 1 to 8 gave the same service.
- A timer's delay is bounded in time, a slot's delay in messages. Compare them over a range of entry-method lengths; empty messages show only the slot's favourable end.
- A managed-language callback polled on idle may be a garbage-collection safepoint: idle PEs then join every collection.

From reconverse#428 + charm#4626, second round (2026-12-23):
- When a new handler's slots each precede the PE queue's slots, also compute the PE queue's share while the handler always has work (here 9 of 64 turns). The bound on the new handler's wait does not show it.

From the CkDyn regions branch (C wrapper over CkRegion/CkCounter/CkTarget, 2026-12-24):
- For a C API that wraps a C++ handle API compare three things: the lookup done on every call, the allocator that turns handles into integers (does `add` scan from 0?), and the closure allocated for a C function callback.
- For any "destroy a singleton chare" path count what stays in `chare_objs`, `chare_types` and `vidblocks`; none shrinks, and `CkPupChareData` walks them all.

From message mode S1 (+region_messages, 2026-12-24):
- For a run-time mode test on a hot path, disassemble the head object already in the worktree build (newer than the source, `git status src` clean) and find the inserted test by field offset and global load; a file-scope bool is a plain load.
- For "messages instead of RDMA" modes, trace the in-transit case: with the default _messageBufferingThreshold every message goes to the home and back to the destination until the migration message is unpacked; +objid_diag's lookupMiss counts these.

From the DiffusionLB within-process churn fix (local branch diffusionlb-churn 0fa22a56a, later #4627, 2026-12-23):
- Lazy-deletion heaps (push the new entry, skip stale ones at the top): sort the stale entries into smaller and larger than the live entry of the same key. Smaller ones reach the top and are popped at once. Larger ones (a count that drops) stay until the end, so the heap is O(keys + updates), not O(keys). The verifier measured about +0.1 s per 10^6 objects that leave their PE; accepted.
- Selection loops that end on a "tried" set: check first whether the base already leaves through the all-tried exit. If it does, a new refusal filter adds no failing passes.
- DiffusionLB's pieces (`DiffusionWithin.h`, `DiffusionSelect.h`, `DiffusionMetric.{h,C}`) use only the standard library. A base-against-head microbenchmark needs no charm build (`git show <base>:<path>` into a scratch include directory and a 40-line driver), and origin/lbsim-sim drives the same headers at multi-process scale.
- lbsweep step time on the shared 8-core Mac (load 10-20) bounds nothing below tens of percent: one binary differed from itself by -58% to +48% between two sets of 5 runs. Report the function's own time from a driver (0.1-1.4 us per root and step here) and leave step time to an exclusive node.

From charm#4609 round 2 (synchronized resume by default, c5706be03, 2026-12-24):
- The legacy names (`+balancer GreedyLB | GreedyRefineLB | RefineLB | RandCentLB | DummyLB | RotateLB`) run TreeLB with a PE_Root tree (`LBManager.C:303-325`; see the 2026-12-19 note). Check which class a measurement ran before attributing it: the PR's "GreedyRefineLB" row was presented as CentralLB, and the table had no CentralLB row.
- Judge a claimed per-step synchronization cost against δ (one empty reduction plus a broadcast) before reading the table. Nearest measured value for reconverse: 0.7-0.8 ms at 1,024 processes on Frontier (charm_best_practices, 2026-11-02). Differences of 7-110 ms per step, and -36.7% for TreeLB at 1 node from an added wait, show the noise floor, not the cost.
- Without a common clock, measure per PE `t_resume - t_done` on the local clock. The minimum over PEs is about δ (the last PE to finish waits only for the collective); the sum is the imposed idle core-time.
- "57 steps" pooled from 3 runs are a sample of 3 when the strategy is seeded from the wall clock (`DistributedLB.C:87`). Ask for per-run medians.
- `sacct -j <ids> -X --format=JobID,JobName,Partition,NNodes,AllocTRES,WorkDir -P` shows the partition, nodes and work directory of another agent's measurement jobs, for checking its method.
- For a "skip when nothing moved" proposal, look first for where a global move count already exists: CentralLB's broadcast decision carries every move (`n_moves`, `CentralLB.C:1411`); DistributedLB's phase reduction carries `total_migrates` only under `+LBDebug`.
- TreeLB's `cutoff()` depends only on the step number, so every PE agrees which steps are subtree steps. A per-tree "resume subtree steps locally" option would be consistent across PEs, unlike a bit gathered per step.

From the DiffusionLB between-process check v2 (local branch diffusionlb-improvecheck2 68109b28f, later draft #4643, 2026-12-24):
- For an exchange added after an SDAG round loop, check whether the next iteration's first message carries the same value. If it does, sending that message before the convergence collective makes the post-loop exchange free and removes one hop from every round. Adopted (76e78b4e2); simplify proposed the same change.
- A wait for neighbours after a tree verdict loses overlap: shallow tree nodes that worked while the verdict went down the tree now wait for the deepest neighbour. Cost it as 1 hop typical and (1 + d) hops as the bound.
- When a branch's commits separate a protocol change from the logic that uses it (dee371d9b), build the intermediate commit as a third binary to isolate the protocol cost.
- DiffusionLB round cap and tree depth: d = floor(log2 P) for parent (k-1)/2, cap = min(200, max(40, 10*ceil(log2 P))). P = 1000: d 9, cap 100. P = 8000: d 12, cap 130. P = 1e5: d 16, cap 170.

From charm#4647 (local branch lb-userdata, later draft PR #4647: LB user data always compiled, slots claimed on demand, dump format 5; round 1 at bb963b6c4, static, from the worktree build's objects, 2026-12-24):
- `+LBDump <step beyond the run>` (e.g. `+LBDump 1000000`) claims both slots and dumps nothing: a ready A/B for the claimed cost against no flag, with no code change.
- Addition to the message mode S1 disassembly note (2026-12-24), for "no cost when unused" on a per-object path: a loop that stores a value already stored shows as a store at the struct's stride, and a per-object `blr` through vtable slot 0x38 inside a PUP loop is one `PUP::er::bytes` call per object, which one call over the contiguous block replaces (3-5 ns per object on PE 0).
- Before costing a per-object hook on the LB path, check for a second `CkLocMgr::callMethod` walk beside `stepLoad`'s; each walk does two hash lookups per bound array. The two walks became one callback after review.
- "Nothing claimed" still cost PE 0 an O(N) loop and one empty buffer per message. Before calling an on-demand feature free, look for an early return when the size is 0 and a push only when it is not.
- Claimed slots add 32 B per object to every CentralLB statistics message: about 32 MB more into PE 0 per step at 10^6 objects.
- Measurement plan kept, not run (on 12-24 `sbatch --test-only` on Anvil gave debug the next day and wholenode 13 days out): atsync_step `+pe 128 +pemap 0-127 +balancer GreedyRefineCentralLB -steps 500 -warmup 50`, E = 1, 16, 256, 1024, no flag against `+LBDump 1000000`, ABBA x 5, median of run medians; then E = 1024 at 2, 4 and 8 nodes. Predicted: unclaimed within ±1%; claimed, PE 0 pays N x (5-10 ns + 32 B) and each PE E x 11-50 ns.

### 2026-12-25, reconverse#434 (CmiWallTimer on steady_clock)
- Clock cost on Linux x86 (EPYC 7543, tsc, glibc 2.28): CLOCK_REALTIME and CLOCK_MONOTONIC through the vDSO about 29-33 ns, most of it an ordered TSC read; plain rdtsc 10 ns; lfence;rdtsc / rdtscp 25 ns; CLOCK_MONOTONIC_COARSE 8.6 ns at 1 ms resolution (unusable). Mac: CmiWallTimer 24-26 ns, mach_absolute_time 11.6 ns.
- Raw counters are not NTP-disciplined: `chronyc tracking` (unprivileged) gives the drift bound; Anvil login nodes were corrected by 10-13 ppm, so raw counters on two nodes drift apart by up to about 10 ms per hour. A counter for LB timing belongs behind a separate per-PE tick API, not as CmiWallTimer's clock.
- "2 timer reads per entry" (LBObj.h StartTimer/StopTimer) holds only when `LBDatabase::statsAreOn` is set (a balancer constructed, or LBTurnInstrumentOn); with no balancer an entry reads the clock 0 times.
- Anvil login nodes cap each user at 2 cores (CPUQuotaPerSecUSec=2s): runs above +pe 2 measure the cap, not contention. Pinning to core 0 doubled per-call times; use a middle core. `ssh anvil` lands on a random login node, so keep build and runs in one ssh session.
- `nm -n -S` plus gawk strtonum groups globals by cache line; on the Mac, map `__MergedGlobals` offsets from PAGEOFF12 relocations with their addend.

### 2026-12-25, charm#4656 round 4 (message mode S1 + Q205-Q209, 359418b3c..c8eb4516e)
- Addition to the 2026-12-05 `QOSMaxSubmitJobPerUserLimit` note: Anvil's debug quota is per account and shared by every session: part-debug MaxSubmitPU 2, MaxJobsPU 1 (`sacctmgr -n show qos format=name%20,maxsubmitpu,maxjobspu`). Before preparing a job, run `squeue -u $USER -p debug`: two pending debug jobs of any session mean no debug job is possible. Run `--test-only` after that check, not before.
- Network-free builds on compute nodes (prepared, not yet run): on the login node, `git init --bare x; git -C x fetch --depth 1 <url> <full sha>; git -C x archive <sha> | gzip` for charm base, charm head, the reconverse pin and LCI (`RECONVERSE_AUTOFETCH_LCI2_TAG`): 4 files, 36 MB, under a minute. In the job, extract to /tmp, put reconverse into `contrib/reconverse` and pass `-DFETCHCONTENT_SOURCE_DIR_LCI=<dir>` (reconverse's lci/CMakeLists.txt handles it). No build tree lands on scratch, so no file-count cost or cleanup.
- srun inside an `--exclusive` sbatch (from srun's documented input variables, not yet run): `SLURM_NTASKS_PER_NODE` and `SLURM_CPUS_PER_TASK` from sbatch are inputs to srun. Unset them and give explicit `-n`, `--ntasks-per-node` and `-c` so the step's cgroup holds all 128 CPUs; log `nproc` and `Cpus_allowed_list` per launcher to check. Reconverse indexes `+pemap` by `CmiMyPeGlobal()` (cpuaffinity.cpp:876), so `+pemap 0-127` is right for 8 processes x 16 PEs on one node.
- Nested scans in per-message handlers: look for "for each pending item, scan a per-object container" inside a handler that runs per message (`checkStepAcks` -> `originOwes`). Cost it for the gather pattern (one owner, N origins), where both containers grow with N. Then check whether an expedited control message can overtake the data it counts; that turns O(N^2) into O(N^3).

### 2026-12-25, reconverse#185 (neighborhood seed balancer, 8fc4941..8a48b6f)
- For a slot-table claim, port `add_list_of_handlers` (reconverse scheduler_registry.cpp) to Python and count the first productive handler per starting slot. The last handler added gets the leftover adjacent slots, and so far fewer turns than its weight suggests (weight 8 against 16 gave 7 of 64).
- For a model with per-item costs, rerun it with each cost at 0 and with the grain at 1x, 5x and 20x before quoting numbers. Here the headline value moved about 10x while the direction held.
- When a PR links or registers more modules by default, read each module's `initnode` functions: they run whether or not the module is selected. `LBTurnCommOn()` in the `lbinit` of MetisLB and RecBipartLB records every send under any balancer; measured on a Mac, one PE: 160 to 230 ns on a 360 ns message (charm#4657).
- For a change to polling order, turn the gaps between polls into a mean wait (sum of gap squared / 2 / 64), and repeat the count with the table reached only at every 2nd, 3rd and 4th iteration.

### 2026-12-25, charm#4666 (CkMulticast copy constructor bfactor)
- `ST_RecursivePartition` uses the branching factor only between hosts and between the processes of a host, so a one-process run cannot show any bfactor effect. The root's fan-out for a "flat" request is (hosts - 1) + local PEs, not P - 1.
- A/B for a factor that is ignored, with one build: `ckNew(-1)` against `ckNew(2)`.
- `entry->children` is in recvCookie arrival order, local leaves first. Cost each level as local fan-out x (copy + enqueue) + remote sends + latency.

### 2026-12-25, singleton chare ids, stage 1 (charm#3994, 49fac03836..138ba58945)
- For a new location cache, model the steady-state hit rate against the number of distinct targets. A direct-mapped cache under a cyclic access order falls to 0% at twice its size, and each miss may cost more messages than the design it replaces.
- For a repair or notice message, ask whether it is sent once per message or once per sender. Cost bursts inside one entry method, messages released from a hold queue, and senders that send only once.
- For multiplicative (Fibonacci) hashing of an id with packed fields, only the low (64 - shift) bits of the constant act on a field at that shift. Model equal serials across consecutive and strided keys in a few lines of Python; random ids do not show the clustering.
- Mac function sizes: `objdump -d -r --no-show-raw-insn X.o | c++filt`, then plain awk, skipping RELOC lines. Two sibling worktrees built at base and head with identical `flags.make` and reconverse pin give a direct comparison.
- Include Anvil's `standard` partition in the `sbatch --test-only` loop: on 2026-12-25 its estimate was the next day, against January 5 for `wholenode`.

- 2026-12-25, reconverse efa-put-delivery: for a completion-semantic change, check the provider flags before costing traffic (the inject write already carried delivery completion, so only the completion report moved). The base's step between an 8 B and a 4 KB put, minus the get row's step, predicts the added latency without a run. Check runtime-internal users of small puts beyond the obvious: CkDyn's CK_BUFFER_UNREG zero-copy sends become small puts (the verifier corrected the "no internal user" claim).

### 2026-12-26, charm#4675
- Before costing a new CkNumPes()-sized array in a TreeLB strategy, check ProcHeap::getProc: its slot 0 is a default processor, so it already gives a PE-id lookup with a fallback. When timings on a shared node disagree in sign between sets, compare the two binaries' disassembly of the changed function (otool -tV -p <symbol>; llvm-objdump --disassemble-symbols did not match Mach-O names here) and check that the decisions (migration sequences) are identical.

### 2026-12-26, objid moves within a process (charm#4684 and the section 3.7 branch)
- For "one eager notice replaced by corrections on demand", compute the break-even as messages in flight per event. Ask whether the correction is per message or per event. A flag on the record usually turns the first into the second.
- When corrections depend on one delivery function (`multiHop`), list the delivery paths that bypass it. TRAM `localDeliver` and section-tree leaves do, so a stale entry lasts there.
- Classify location cases by H = A or not before estimating. With a block map and no displacement, the saving and the cost are both close to zero.
- `objid_bench -k bounded` inserts every element on its home PE, so the first migration has the home as source. Use `-k unbounded` for home-update questions, and 2 processes for the case where every remote sender is in the home's process.
- `hashedHomePe` spreads homes over the ranks of a process, not onto rank 0. Read it before claiming a hot home PE.
- zsh: quote grep's `'--include=*.C'`, or the command fails with "no matches found".

### 2026-12-26, S1b: device regions of array elements under +region_messages (charm local branch on #4656 + reconverse#439)
- When a change routes traffic through a reconverse resource whose docs call it "not a hot path" (the staging pool), compute the working set per iteration against its cap at the large-regime layout; with one process per node, cap per process / GPUs per process = cap per GPU.
- Find where a pinned buffer is taken relative to the stream wait; one taken at the call is held through the program's kernel and the scheduler queue, so a burst's total is the working set. Apply power-of-two rounding to realistic face sizes (258^2*8 B -> 1 MiB).
- reconverse records a batch's event when CmiRegionDevicePoll closes it at the next scheduler iteration, not at issue; copies that capture their data at the call (kNotify n > 0, kStagedPut) could record the event at the call (check persistent-family.md:953-962 first).
- Before proposing a later copy or another stream, check the source-reuse rule (src read until .local's decrement); a burst still takes all buffers in one pass, so W shrinks only with a per-PE in-flight cap.
- Owner-side batching is per scheduler iteration, so each arriving message gets its own event: count driver calls per arrival, not per batch.
- A design doc's cost section and planned benchmark give a ready baseline; check the benchmark was added before citing numbers as measured.

### 2026-12-26, hapi-map-shm-fixes (own 9.0 fixes from Aditya's rate-aware-gpu-lb: +gpumap block, +gpushm)

- For a HAPI mapping fix, first list the shapes in which the old and new rules differ. Here procs_per_host = 1 or D = 1 gives identical devices, representatives, slots, pool and peers. Where they differ, the base was broken (IPC slots out of range), so there is nothing to time: cost the head against its design and settle the review in about 20 calls.
- +gpushm segment size = D x procs_per_host x (96 + 176 x pool_total) + procs_per_host^2 bytes on x86_64 glibc, with pool_total = +gpuipceventpool x ceil(PEs/D). `hapi_ipc_event_shared` is 176 B (two 64 B IPC handles, two bools padded to 8, a 40 B `pthread_mutex_t`), 184 B on aarch64. Every slot is written at startup, so the whole file is resident.
- On reconverse, `CpvAccess(v)` is `*Cpv_v` through a `__thread` pointer (converse.h:182 at e1eeada), while `CkMyRank()` is the out-of-line `CmiMyRank()`. Swapping one for the other on a send path costs nothing.
- In a peer-access loop, check whether the loop variable is a local index or a global device number. Enabling access to a device the process does not drive likely makes that device's primary context exist in the process (device memory and startup time on every node); `nvidia-smi --query-compute-apps` shows it.
- The HAPI stream division by PEs per device (gpumanager.h:469) is under `#if !CMK_SMP`, dead code on recharm. Do not cost stream counts through it.

### 2026-12-26, seed-local-first (process-first seed balancer, own change before its PR)

- For "local first, then remote" with an early return, compute the checks needed to level locally, S / ((n + 1) x batch limit), and compare the total batch limit per check at base and head.
- Check when a PE reports relative to when it starts work: a report made before the take leaves neighbors with an old value for one whole grain.
- For a balancer that compares rounded averages, tabulate the largest load at which the sender stays silent for neighbor records of 0, 1 and 2.

### 2026-12-26, fix for charm#4687 (whole-array destroy waits for a migrating element's zero-copy pup gets; own fix before its PR)
- For a fix that defers rare work and retries it on an event, cost three things: the always-run check at each site (disassemble), the rescan on each retry (stops at first match? when can non-matching entries come first?), and whether new arrivals can extend the wait without limit.
- A scan over a usually-empty std::unordered_map costs a load and a branch whatever the bucket count: begin() reads the first-node pointer.
- Before costing a new loop over managers per arrival, check whether callArrived/callMethodWhileHere already walk managers on the same path.
- Production-ness of a worktree build: grep CMK_OPTIMIZE include/conv-mach-opt.h; grep CMK_ERROR_CHECKING include/conv-autoconfig.h; under CMK_OPTIMIZE CkAssert/CmiAssert are ((void)0) at the reconverse pin (converse.h:1365).

### 2026-12-26, own fix before its PR: LBDatabase::UnregisterOM releases a deleted location manager's registration (region_pairs hang)
- For a fix confined to a destructor that updates a registration counter: grep the callers, disassemble the head object (newer than source, clean src, CMK_OPTIMIZE 1), follow the rare branch and compare with the existing call; a fire the base never reaches because it hangs is a correct run's work, not added work.
- CkSyncBarrier::turnOn is inline (cksyncbarrier.h:147): strb #1 at `on` then a tail branch to checkBarrier.

### 2026-12-26, own fix before its PR: reconverse seed-count-messages (waiting messages count as load)
- For a rule "N changes, then quiet", ask what the quiet PE reports: a false 0 with work waiting brings work that is sent back, once per N changes. Keeping the last report until really empty avoids it.
- Review the message count per event AND rerun the benchmark that the change was not meant for: here the loops became 7 times faster and the fib tree 21-25% slower, which no angle predicted.

### 2026-12-26, own fix before its PR: CkSyncBarrier::resumeClients re-checks the barrier (TreeLB lost kick)
- One-line call on a per-step path: disassemble the caller in the head object (newer than source, clean src, CMK_OPTIMIZE 1), read the callee's early-return lengths, then map which early return each balancer family takes.
- Second fire attempt next to an existing one: if the existing attempt evaluates the same state just before, the added call costs at most one repeated client scan and adds a fire only where the base hung or fired later on an outside event; cost the "fired later" variant as at most one redundant kick per neighbour (reset() clears receivedFrom* flags).

### 2026-12-26, own fix before its PR: each zero-copy pup arrival counts its own gets (zc-pup-count, Q234)
- Lock plus map replaced by a per-record atomic: disassemble the head function from the worktree build (object newer than source, git status src clean, CMK_OPTIMIZE 1); look for ldaddal at the field offset and no _CmiLock/_CmiUnlock relocations. On recharm CmiSyncSendAndFree appears as _CmiFreeSendFn, the mov w1,#imm before it is the record's size. Placement new of std::atomic<int> is a plain str. Mac symbol __Z17zcPupGetCompletedP10ncpystruct; extract with awk from objdump -d -r.
- reconverse CmiSyncSend is CmiAlloc + memcpy + CmiSyncSendAndFree (convcore.cpp:1611-1616 at abf07cb): switching to SendAndFree saves one alloc, copy and free and moves the free to the destination PE.
- Zero-copy get completion route: CommRgetLocalHandler (conv-rdma.cpp:825) -> ncpyDirectAckHandlerFn -> CkRdmaDirectAckHandler (ckrdma.C:354); remote gets complete inside progressDevice's try-lock (comm_backend_lci.cpp:1372), loopback gets inline in CmiIssueRget (conv-rdma.cpp:959-976). A mutex in such a completion delays every PE sharing the device.
- invokeZCPupHandler and zcPupDone are reconverse code (conv-rdma.cpp:734-756); git grep in the charm superproject finds only the calls.

### 2026-12-26, charm#4698, independent first round by the recharm session (head 9d584324da)
- For a fix confined to a destructor path, four greps settle the perf angle: callers of the changed function, whether the getter is inline, the condition for the one added send, and whether that send is local; check the send happens only on a transition to 0.
- Before judging a barrier change at scale, read CkSyncBarrier::propagateKick: kicks between processes form a linear chain (left/right neighbours), an O(processes) critical path any kick-dependent change inherits.

### 2026-12-26, own fix before its PR: checkpoints skip destroyed groups (memckpt-destroyed-group, Q240)
- For a change to a macro that loops over the group table, cost it with three greps: git grep -n CKLOCMGR_LOOP HEAD -- src (callers), the callers of each caller (place them off the message path), and _groupIDTable)->(push_back|erase) (whether G only grows).
- Before judging the cost of a loop with a test added, check whether the shared copy of the macro already had the test.

### 2026-12-27, charm#4657, independent first round by the recharm session (head 392187cd49)
- An A/B run with one binary, default vs +LBCommOn, isolates the cost of communication recording; most of it is snprintf in LBCommData::compute_key.

### 2026-12-27, charm#4688, independent first round by the recharm session (head 36bdb7f1b8)
- For a "fallback when a driver call fails": find which device each handle was opened on and which stream uses it. If the PE layout decides the outcome, the fallback is a fixed path for those PEs, not a rare one.

### 2026-12-27, reduced rescale port for 9.0 (rescale session, static)
- For an opt-in feature compiled into every build, extract an object with `ar x` and list the functions that relocate to the feature's helpers (`objdump -d -r`): these are its callers on ordinary paths.
- When two sibling accessors get the same change, compare their guards; the unguarded one changes ordinary runs.

### charm#4656 independent round 1 (2026-12-28)
- Extract base and head copies of the file with `git show` and diff only the hot functions (CkTargetPath::enter/put/get, CkSignal). That isolates the added tests in a few calls.
- putcost's CmiPut column serves as a control inside each run for base-against-head CkPut comparisons.
- In handlers that run per message, check for an object id (objIdOf, with its dynamic_cast) built only to read one field.

### 2026-12-28, own fix before its PR: CkChannel pup carries direct_issued (charm#4726)
- For a change confined to an object's pup: (1) list who calls that pup: grep `PUP::sizer` / `toMem` in the object's file to tell the object's pup from its endpoints' pups, and check CkMigratable::recordLBSizes (cklocation.C:2212), which sizes every element per LB step only under _lb_psizer_on or MetaLB; (2) bound the length of any newly pupped container from the check that fills it (the credit check in CkChannel::put, and its pull-mode exception for zero-byte puts). About 12 tool calls.
- A new field in a pup stream changes the checkpoint layout: a checkpoint written by a base build does not restart on a head build. Report it as a pointer, not a perf finding.

### 2026-12-28, charm#4728 (remove unused CK_RUNTIME_API / SystemLoad; deletion-only PR)
- A deletion-only PR: one `git grep -n -E '<removed names>' <base> -- src tests examples benchmarks`; if the only hits are the definitions, the angle is Not applicable.

### 2026-12-28 runs: reconverse#441 (2 rounds), charm#4717 (2 rounds), charm#4726 (round 2)
- At the LCI pins, allreduce_x and allgather_x are direct, so any allreduce of an O(N) vector costs O(N^2) bytes per process.

### 2026-12-29, rescale in GPU builds

- For "can work in flight postpone a protocol forever": what increments the voted count, which scheduler condition decrements it, and does the voting loop run that condition (`CcdSCHEDLOOP` does not run in `ConverseCleanup`).
- Multiply the restrictions of a new combination (PEs per process x GPUs per process x disabled transport) to get processes per GPU and the transport of each message.

### 2026-12-30, charm#4745
- For anything added to a pack function, count how often the pack runs per event (sendState: one sizer + one pupState per joiner), then ask whether the added data depends on the destination; if not, pack once and copy.
- The default array map is one group shared by every array without setMap: a per-manager call into a map that loops over its arrays is O(L^2).

### 2026-12-30, reconverse#445
- glibc: the trim threshold governs only the main arena; thread arenas trim in heap_trim on frees of 64 KB or more; a top pad >= 64 MB (one heap) stops both partial trims and deletion of empty heaps. Setting any of trim/pad/mmap disables dynamic thresholds, so always set the mmap threshold too.
- reconverse message allocator by run shape: one process and LCW use std::malloc; LCI multi-process takes messages under 16 MB from the per-PE mempool.

## 2026-12-30: draining a pool at a protocol point (msg-rescale-donepool)
- Three reads settle it: does the destroy complete inline (tryCompleteCounter's exits, postDoneOn with a null fn, the scheduleReport guard); does the refill allocate messages (reconverse caches one FireMsg per counter index); is the pool bounded per PE and independent of P (g_counterLimit, 65,536). Compare cap x per-slot cost with the protocol step it precedes. When a broad flag (g_changes) gates it and a narrower one (g_renumbers) sits beside it, cost the difference as one refill per extra point.

### 2026-12-31, charm#4750
- A pool replaced by create/destroy turns slot reuse from most-recent-first to reconverse's oldest-first free list; block benchmarks cannot show it; test a burst followed by single transfers.

### 2026-12-31, charm#4653
- When a struct embedded by value grows, grep `<Type> [a-z_]*;` in headers: CkSectionInfo sits in CkCallback's union and in CkReductionMsg, so its growth reached every reduction message.

## 2026-12-31 (charm#4674 post-merge; R53)
- For a checkpoint change, count openCheckpointFile calls per PE at base and head; one extra file per PE is about 10^5 metadata operations at scale.
- Before disassembling an object from a sibling worktree, compare its time with the source file's time.
- Model a direct-mapped index `serial + c*key` on targets spanning adjacent keys: overlap starts at c serials per key.

- 2027-01-01 (charm#4777): for a new debug print, count lines per step: per PE (P) or per process; reconverse CmiPrintf is fwrite+fflush per line, serialized per process. For work added per PE before a gather, compare with the root's existing serial work over procSize PEs' records.
- 2027-01-01 (reconverse#454): for an abort-path change, grep the changed function's callers; if every caller ends in abort() a few lines later, the angle does not apply. Check only the message count per aborting process. An exit()->abort() swap can write core files where none were written (ulimit -c); compare with the existing path (CmiExit(1) already aborts).

## 2027-01-01, quiet steps (branch quiet-step-regions, no PR number yet)
- A field added to a runtime object is easiest to follow in the disassembly by its offset (`quiet_step` at LBManager+0x4c0 in the Mac build): `grep '#0x4c0'` over a function's disassembly shows each added flag test.
- When a worktree's source is newer than its objects, check that `git diff --stat <commit> <head> -- src/...` is empty for every reflog commit since the build, and that the object contains the change's new symbols (`nm | c++filt | grep`).
- For an API where "the program quiesces, then the runtime runs a step", cost it against AtSync as start broadcast + completion reduction - kick chain, plus the quiesce method the manual suggests; quiescence detection is at least two broadcast-and-reduction waves (qd.C phase handlers).

## 2027-01-01, charm#4783 (MPI interop abort through CmiAbort)
- For an abort rerouted from MPI_Abort or exit() through CmiAbort, count stderr lines per aborting process (CmiAbort prints a reason block and a stack trace). A check that fails on every rank (a numbering mismatch) gives about 10^5 lines at 8000 processes instead of 10^4: bounded and once per run, so not a finding.

## 2027-01-02, S1b round 3 (device regions under +region_messages)
- For a device transfer given no stream, find the stream its completion event is recorded on. reconverse's native table records on `(GpuStream)NULL`, the legacy default stream, because that translation unit does not define CUDA_API_PER_THREAD_DEFAULT_STREAM (HAPI's does, hapi_impl.cpp). The legacy stream synchronizes with every blocking stream (cudaStreamCreate, which GPUManager uses), so a stream-less put waits for the kernels of all PEs sharing the GPU.
- Count process-wide mutex acquisitions per transfer (the pinned staging pool: 4 per device transfer) times transfers per step per process; the report proposed a per-PE thread_local free list in front of the pool.
- Before accepting a struct size growth (CkMigratable 152 -> 160 B), look for a hole the new member fits in (a 1-byte hole at offset 0x53 here); a size change is an ABI change for out-of-tree builds.
