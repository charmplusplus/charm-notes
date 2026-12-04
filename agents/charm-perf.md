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
