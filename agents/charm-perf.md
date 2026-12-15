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
