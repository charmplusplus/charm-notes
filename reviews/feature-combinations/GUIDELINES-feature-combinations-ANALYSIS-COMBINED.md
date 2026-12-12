# Feature combinations: combined analysis for the guidelines draft (2026-12-11)

This document merges three reports of 2026-12-10 and a fourth of 2026-12-11 into one, for the draft
`GUIDELINES-feature-combinations-DRAFT.md` (rules G1-G8, section 3 matrix):

- **[base]** `GUIDELINES-feature-combinations-ANALYSIS.md`: the charm runtime, its examples, benchmarks and tests,
  paratreet2, ChaNGa, the matrix, edits to G1-G8, the refusal lists.
- **[local]** `GUIDELINES-feature-combinations-ANALYSIS-local-apps.md`: miniApps, MiniMD, barnesHut, paratreet2
  examples, old paratreet, unionfind, charades, quinoa, and first rows for Enzo-E and SpECTRE.
- **[se]** `GUIDELINES-feature-combinations-ANALYSIS-spectre-enzo.md`: SpECTRE and Enzo-E re-read at newer commits,
  and the SpECTRE v9 patch.
- **[namd]** `NAMD-CHARM-FEATURES.md` (2026-12-11): NAMD `main` at f68301839, read by a Claude session in Ritvik's
  NAMD checkout in answer to `PROMPT-ritvik-namd-features.md`. Added here on 2026-12-11; "N§" is a section of
  that report, and NAMD paths (`src/...`) are relative to the NAMD source root. The version of this document
  before NAMD is `GUIDELINES-feature-combinations-ANALYSIS-COMBINED-2026-12-11.md`.

**How to weigh NAMD (Kale, 2026-12-11).** NAMD is exceptional. It was co-developed with Charm++ and does not use all of Charm++'s features. For
example, its "compute" objects are not chare arrays: it uses groups to build its own equivalent of chare arrays.
Its evidence therefore weighs less for cells about how ordinary Charm++ programs combine features, and more for
features only NAMD uses. From the report, those features are
two: Converse persistent channels, and the object-manager and local-barrier interface of `LBManager`
(`RegisterOM`, `AddLocalBarrierClient`, `AtLocalBarrier`), through which NAMD balances objects that are not array
elements.

Each claim appears once. Where two reports disagree, the better-evidenced claim is kept and the text says so
("Reconciled:"). The source files are unchanged. Nothing was built or run for any of them; all findings
come from reading sources.

Sources, versions and evidence marks are in the appendix at the end. In short: `rch:` is the charm worktree
`lb-strats/wt-c2a` at 66ef1e5c22; paths without a prefix are relative to it; "Mk" is the Makefile of the
directory named. **[V]** = the report's author read the cited lines; **[A]** = taken from a delegated sweep or an
existing survey without re-reading (the [S] mark of [se] is folded into [A]); **[I]** = inference. An unmarked
citation from [se] is [V].

---

## 0. Summary

1. **Every application read uses only blocking AtSync.** Eleven applications use load balancing (amr, leanmd,
   kripke, barnesHut, paratreet, paratreet2, ChaNGa, charades, quinoa, Enzo-E, SpECTRE; NAMD is item 11), and none of the
   applications read uses MetaLB, +LBAsync, regions, the send or post API, CkChannel, persistent channels (NAMD
   excepted) or
   in-memory checkpoints (leanmd has an optional one). The one timer-LB use is a ChaNGa test script that
   the runtime refuses. Inside the charm repository the communication features are used only by their own
   examples, benchmarks and tests. So every cell "communication feature x MetaLB / +LBAsync / rescale" ranks low
   on likelihood today. NAMD does not change this: it uses persistent channels, but with none of MetaLB,
   +LBAsync or rescale (item 11).
2. **The draft's two "supported (holds)" cells describe pending PRs, not `rch:`.** Only CkChannel raises
   migration holds (`src/ck-core/cklocrec.h:59-76`, `ckdevicechannel.C:2171` [V]). Regions abort on a transfer in
   flight (`ckpersistent.C:2402` [V]); the send and post API have a rule in the manual and no check
   (`ckrdma.C` enforces nothing [V]). The holds are #4448 (regions step holds) and PR B (post gets), neither merged.
3. **The most dangerous unrefused cell is zero-copy (send or post API) under +LBAsync, and under MetaLB.** The
   manual's rule needs a barrier after `ResumeFromSync`; under +LBAsync it cannot be followed, under MetaLB it
   costs one reduction per iteration. A violation can free a posted buffer while the get is in flight
   (`manual.rst:6538-6540`): silent data loss. No test runs either pair.
4. **SpECTRE starts its LB step from one non-migratable "indicator" element; all its real elements have
   `usesAtSync = false`** (`sp: Parallel/Main.hpp:221-275`, `DistributedObject.hpp:526-530`). It works in `rch:`
   by the sync-barrier kick (`cksyncbarrier.C:166-187, 218-224`) and no test covers it. The regions rule refuses
   it (`cklocation.C:4790-4808`, `ckpersistent.C:2337-2350`), and SpECTRE's boundary exchange is the use regions
   were proposed for: the proposed experiment would abort at the first LB phase.
5. **Programs quiesce before AtSync by themselves**, by QD, a barrier or a completed reduction (amr, paratreet,
   paratreet2, barnesHut, charades, ChaNGa, Enzo-E, SpECTRE). The exceptions are leanmd and kripke (a
   contribute right before AtSync, which completes during the step) and quinoa `-n` (keeps computing).
   **quinoa calls AtSync every time step by default** (`CmdLine.hpp:158`), the most frequent real cadence and the
   natural MetaLB user; this raises MetaLB x disk checkpoint from L to M.
6. **"Blocking AtSync" names a calling convention, not a guarantee that elements stop.** quinoa `-n` calls
   `AtSync()` and continues; SpECTRE's elements are moved without calling it. For every cell that assumes
   stopped elements (zero-copy barrier rule, regions "quiet" rule, rescale turn 1) these programs behave as under
   +LBAsync, and the runtime cannot tell them apart.
7. **Rescale meets application assumptions the runtime cannot see.** State sized by the PE or process count is
   in nearly every application (`CkNumPes()*8` element counts, one element per process in unionfind, SpECTRE's
   `ResourceInfo`, Enzo-E's particle ids). Non-migratable elements are common (leanmd Cells, paratreet2
   `TreeCanopy`; MiniMD's `Block` and unionfind's element are pinned without saying so). SpECTRE refuses a restart
   on another PE count itself (`Main.hpp:637-661`), which a rescale would bypass. Enzo-E's own balancer waits for
   `migrateMe` arrivals before reaching AtSync, which the planned rescale deferral of `migrateMe` would turn into
   a circular wait (N6). Enzo-E and SpECTRE both run TreeLB by default, which rescale turn 1 refuses.
8. **Refusals exist but several are late, terse or untested, and the rescale refusals are only planned.**
   `+LBPeriod` with `usesAtSync` aborts with a message that names neither option (`cklocation.C:2144-2145` [V]);
   TreeLB refuses asynchronous arrivals mid-step (`TreeLB.C:524-530` [V]); regions under +LBAsync abort at the
   first ordered move (`ckpersistent.C:2346-2351` [V]) and the flag path is untested; none of the eight rescale
   refusals of Q132 is in `rch:`.
9. **CkMulticast section reductions are invisible to the rescale point**: `CkMulticastMgr` derives from
   `CkDelegateMgr`, not `CkReductionMgr` (`ckmulticast.h:32` [V]). leanmd and SpECTRE balance with sections, and
   SpECTRE never refreshes its section cookie after migration. Sections + LB rises from L to M.
10. **CI executes no GPU test** (`.github/workflows/reconverse-cuda.yaml:3-9`, "Build-only" [V]), so every
    supported cell with CkChannel or GPU pup has no CI coverage, and G8 needs a stated substitute. Other defects
    found: `examples/charm++/leanmd` never calls `AtSync()`; charades' pup breaks on checkpoint; MiniMD's `Block`
    migrates without a pup; Enzo-E's per-PE static arrays alias above 64 PEs per process (section 6).
11. **NAMD (read 12-11) fills the persistent-channels column, adds one way of balancing that the matrix did not
    have, and adds no weight to any other column.** [namd] Weigh it by the paragraph at the top.
    - Persistent channels are compiled into every NAMD build on reconverse (`CMK_PERSISTENT_COMM` is always 1
      there) and carry the CPU PME pencil transposes. Both ends are array elements with `setMigratable(false)`;
      the handles are created at the first PME step and never destroyed, so they stay alive across every LB step,
      and neither end ever migrates (M7). A rescale that renumbers PEs would leave them naming old PE numbers (M33).
    - NAMD never calls `AtSync` on an array element. Patches and computes are plain C++ objects registered
      through `LBManager`'s object-manager interface, stopped by NAMD's own barrier, and moved by NAMD itself
      (delete on the old PE, construct on the new one, no pup). MetaLB, +LBAsync and the rescale handling of
      array elements do not reach them (new matrix row, M46-M48).
    - Balancers: `NamdCentLB : CentralLB` (default) and `NamdHybridLB : HybridBaseLB`; no TreeLB, no `+balancer`.
    - Not used: MetaLB, +LBAsync, timer LB, manual start, rescale, regions, zero-copy, CkChannel, Charm++
      checkpoints, device data in pup, `migrateMe`.
    - New: persistent handles used on CkLoop helper PEs become ordinary sends on reconverse, without a message
      (D21); `+balancer` with NAMD's own balancer makes the two alternate (D22); no charm test uses an object
      manager other than `CkLocMgr` (D23, dropped 2026-12-11: charm needs no such test).

---

## 1. The features

Features of the matrix:

1. **blocking AtSync**: `usesAtSync`, `AtSync()`, `ResumeFromSync`, a balancer chosen with `+balancer`, a period
   chosen by the program.
2. **MetaLB**: `+MetaLB` (wall-time trigger) and `+MetaLBGpuTrigger`; AtSync every iteration, a step only when
   predicted useful.
3. **+LBAsync**: `+LBAsync` / `CkLBSetAsync`, `AtSyncStart`/`AtSyncWait`; also the per-element form `AtSync(0)` /
   `AtSyncStart(0)`.
4. **timer LB**: `+LBPeriod`.
5. **rescale**: shrink/expand at run time (`+rescalable`, C2a/C2b/C2c of the port plan); not in `rch:` yet.
6. **regions**: the persistent family: `CkRegion`, `CkCounter`, `CkTarget`, `CkPut`/`CkGet`/`CkSignal`.
7. **send API**: zero-copy entry-method send API (`nocopy`).
8. **post API**: zero-copy entry-method post API (`nocopypost`, `CkPostBuffer`, `CkMatchBuffer`).
9. **CkChannel**: device channels (`CkChannel`, GPU builds).
10. **persistent channels**: Converse `CmiCreatePersistent` / `CmiUsePersistentHandle`.
11. **disk ckpt**: `CkStartCheckpoint`, `+restart`.
12. **mem ckpt**: `CkStartMemCheckpoint`, rollback (syncft builds).
13. **GPU pup**: device buffers carried by a migrating element's pup (`pup_buffer_device`, `PUPMode::DEVICE`).

Application properties that interact with the features (columns of the usage table, not runtime features):

14. **sections**: `CProxySection`, `CkMulticast` section reductions.
15. **CkLoop**.
16. **raw element pointers** held outside the element (group, nodegroup, `ckLocal()` in a bound array).
17. **non-migratable ("pinned") elements**, declared with `setMigratable(false)` or pinned in practice.
18. **state sized or keyed by the PE or process count**.
19. **dynamic insertion and deletion** (`insert`, `ckDestroy`, `doneInserting`).
20. **`migrateMe` between LB steps**, by the application.
21. **how the program quiesces before AtSync** (QD, barrier, completed reduction).
22. **balanced objects that are not array elements** (an application object manager: `RegisterOM`,
    `AddLocalBarrierClient`, `AtLocalBarrier`). NAMD only; a row of the matrix since 12-11.

---

## 2. Application usage

### 2.1 Overview table

Cell values: "yes"/"no"; "—" = not applicable or not reported; "(off)" = available but off by default;
"every N" = every N iterations from a parameter; "own Central" = the application's own balancer derived from
CentralLB; "opt" = on a flag or at a frequency the tests never reach; "QD" = quiescence detection. Detail and
citations for each row are in section 2.2. The NAMD row is [namd]: "own barrier" = no `AtSync` call; NAMD stops
its objects itself and calls `AtLocalBarrier`. Read that row with the paragraph at the top of this document.

| Application | AtSync | Cadence | Before AtSync | Balancer | Other LB modes | Comm feats | Disk ckpt | Mem ckpt | GPU state | Sections | Raw ptrs | Pinned | PE-count state | Insert/delete | migrateMe |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| paratreet2 | yes | every N (off) | QD | stock; own built | no | no | no | no | nodegroup (off) | no | nodegroup | TreeCanopy | yes | re-sort | no |
| paratreet2 examples | via core | -b (off) | QD | stock | no | no | no | no | fof3 nodegroup | no | groups | TreeCanopy | yes (x8) | as core | no |
| old paratreet | yes | every N (off) | QD | own Central | no | no | no | no | no | no | nodegroup | TreeCanopy | yes | as paratreet2 | no |
| ChaNGa | yes | substep, gated | reduction | own Central | timer (script) | no | yes | no | per step | off | nodegroup | no | yes | no | no |
| amr (miniApps) | yes | every N | QD | stock | no | no | no | no | no | no | group | no | yes | AMR | tests |
| leanmd (miniApps) | yes | every 20 | open reduction | stock | no | no | opt | opt | no | CkMulticast | no | Cells | yes | no | tests |
| kripke (miniApps) | yes | once (off) | open reduction | none in test | no | no | no | no | no | no | no | no | yes | no | no |
| barnes (miniApps) | no | — | — | — | no | no | no | no | no | no | group | no LB | yes | no | no |
| charmlu, trisolver | no | — | — | — | no | no | no | no | no | CkMulticast | no | LUBlk | map | no | no |
| hpccg, fft, stream, RA | no | — | — | — | no | TRAM (RA) | no | no | no | no | no | no | 2 of 4 | no | no |
| MiniMD | no | — | — | — | no | no | no | no | no pup | no | ckLocal | Block (no pup) | — | no | no |
| barnesHut | yes | every N (off) | reduction | own Central | no | no | no | no | no | no | group + steal | no | yes | no | no |
| unionfind | no | — | QD (phases) | — | no | no | no | no | no | no | nodegroup | in practice | 1 per process | no | no |
| charades | yes | every N (off) | GVT reduction | stock | no | no | no | no | no | no | group | no | yes | no | no |
| quinoa | yes | every step | not traced | stock | own -n | no | yes | no | no | no | ckLocal | no | per node | — | no |
| Enzo-E | yes | schedule | barrier | TreeLB; own | no | no | CK + own HDF5 | no | no | no | group | root block | yes | AMR | own LB |
| SpECTRE | 1 indicator | schedule | QD | stock | no | no | yes | no | no | CkMulticast | no | indicator | yes | AMR | no |
| NAMD | own barrier | 4000 steps | own barrier | own Central, Hybrid | no | pers. ch. (PME) | no | own (Tcl) | not in pup | group; MSM (off) | nodegroup | patches, pencils | yes, many | computes at LB | no |
| ex. leanmd (charm) | flag only | never | — | none | no | no | no | no | no | no | — | — | — | no | no |
| ex. load_balancing | yes | once; every N | — | stock | no | no | no | no | no | no | — | no | — | no | no |
| ex. heat1d-coro | yes | every 50 | — | RotateLB | no | no | no | no | no | no | — | no | — | no | no |
| ex. zerocopy send | yes | every 5 | — | stock | no | send API | no | no | no | no | — | no | map | no | no |
| ex. zerocopy post | yes | every 5 | barrier after | stock | no | post API | no | no | no | no | — | no | — | no | no |
| ex. gpudirect jacobi | yes | lb_freq (0) | — | none | no | device send | no | no | via host pup | no | — | no | — | no | no |
| ex. gpudirect chan | no | — | — | — | no | CkChannel | no | no | holds | no | — | no | — | no | no |
| ex. wave2d | no | — | — | — | no | no | no | every 200 | no | no | — | no | — | no | no |
| AMPI Cjacobi3D | AMPI sync | every 10 | — | RotateLB | no | no | yes | yes | no | no | — | no | — | no | no |
| AMPI lbimbalance, tests | AMPI | every N | — | stock | async (test) | no | yes | yes | no | no | — | no | — | no | no |
| LB tests meta/async | yes | every iter | — | stock | MetaLB, Async | no | no | no | no | no | — | no | — | no | no |
| bench. persistent etc. | no | — | — | — | no | one each | no | no | no | no | — | no | — | no | no |
| commbench, pingpong | no | — | — | — | no | pers. ch. | no | no | no | no | — | no | — | no | no |

### 2.2 Per-application notes

#### paratreet2 (core) [base; A, with the AtSync sites V]

- Clone `~/software/recharm/paratreet2` at 43e7db4, with siblings `../htram`, `../unionfind`.
- AtSync off by default. The AtSync element is `Partition` (`src/Partition.h:140`, `pauseForLB` `:71-73`) or, in
  single mode, `TreePiece` (`src/TreePiece.h:163, 99-101`). The Driver broadcasts `pauseForLB` and waits with
  `CkWaitQD()` (`src/Driver.h:411-416` [V]); `ResumeFromSync` is empty. QD is the LB-completion signal.
- Cadence: every `lb_period` iterations (`-b`, default 0 = never; `src/Configuration.h:119`); skipped in an
  iteration that rebuilds the decomposition (`Driver.h:411`).
- Balancers: README uses `+balancer GreedyRefineLB` (a TreeLB strategy) (`examples/gravity/README.md:183-186`).
  Own `PrefixLB` and `OrbLB` derive from CentralLB (`src/loadbalancers/*.ci`), are built (`src/Makefile:23`) but
  not linked into the examples; four more (two from DistBaseLB) are commented out.
- Not used: MetaLB, +LBAsync, timer LB, rescale, mem ckpt, disk ckpt, and all communication features: greps for
  `CkRegion`, `CkTarget`, `CkCounter`, `CkPut(`, `nocopy`, `nocopypost`, `CkPostBuffer`, `CkNcpyBuffer`,
  `CkChannel`, `CmiUsePersistentHandle`, `CmiCreatePersistent`, `CkDirect` are empty, also in htram and unionfind.
- GPU (HAPI + Kokkos, `FOF_GPU`, off by default) lives in the nodegroup `FoFPhase1Node`
  (`fof/FoFPhase1.h:488-490`); no GPU pup.
- Pinned and raw pointers: `TreeCanopy` calls `setMigratable(false)` (`src/TreeCanopy.h:26,29`); nodegroup
  `CacheManager` holds raw `Partition*`, kept correct in `Partition::pup` (`src/CacheManager.h:43`,
  `src/Partition.h:353-374`); custom array maps and `bindTo` (`Driver.h:264`).
- PE-count state: `n_readers = CkNumPes()` (`src/Paratreet.h:240`); `UFNodeMap`, one element per process
  (`../unionfind/unionFindLib.h:308-313`); FoF per-PE registries (`fof/FoFPhase1.h:1346-1353`) [A].
- htram only with `-DAGGREGATION` (off). Arrays are recreated on a full re-sort [local pattern 12].

#### paratreet2 examples [local, V]

- `~/software/clusterFinding/paratreet2/examples`, same HEAD as `recharm/paratreet2` (43e7db4).
- AtSync only through the core. gravity documents `-b <iterations>` with `+balancer GreedyRefineLB`
  (`gravity/README.md:180-187`); fof3 takes `-b` for its own use and "does not use load balancing"
  (`fof3/Main.C:21-31`); annotate, fof1 and searchAlgos run with the core default `lb_period` 0.
- fof3's GPU path (HIP + Kokkos) is in paratreet2's FoF nodegroup. Groups only (`*/Main.ci`).
- PE-count state: every example sets `min_n_treepieces = min_n_partitions = CkNumPes() * 8`
  (`gravity/Main.C:41-42`, `fof3/Main.C:33-34`, etc.); fof3 asserts `CkNumNodes() <= 2^kUF2ProcBits`
  (`fof3/Main.C:68`).
- QD throughout. No communication feature, checkpoint or section.

#### old paratreet [local, V]

- `~/software/paratreet` at 8121f3d. Same design as paratreet2: `Partition::pauseForLB` calls `AtSync()`,
  `ResumeFromSync` empty (`src/Partition.h:78-83`), `usesAtSync` (`:149`); `Subtree` has the same methods, its
  call commented out (`Driver.h:355`).
- Cadence every `lb_period` iterations (`-b`), skipped on a complete rebuild; the Driver broadcasts `pauseForLB`
  and waits with `CkWaitQD()` (`src/Driver.h:353-358`). QD before and after the step, so no reduction is open.
- Balancers: own PrefixLB, OrbLB, AverageSmoothLB, DiffusionLB from CentralLB; DistributedPrefixLB and
  DistributedOrbLB from DistBaseLB (`src/loadbalancers/*.ci`). Built: PrefixLB, OrbLB (`src/Makefile:14`), linked
  into the examples with CommonLBs (`examples/Makefile:4-5`). `usesAutoMeasure = false`, `UserSetLBLoad` from
  leaf volumes (`Partition.h:84-90, 151`).
- Nodegroups `CacheManager`, `LocalNodeCalcs` (`src/paratreet.ci:37,91`), `EwaldData` (`examples/Main.ci:31`).
- Non-migratable elements and PE-count state as in paratreet2. Nothing between AtSync and `ResumeFromSync`.

#### ChaNGa [base; A, with the AtSync sites and the script line V]

- `~/software/changaCache/changa`, branch `treecache-nodecache` at b59fb571.
- AtSync: `usesAtSync = true` (`ParallelGravity.h:1446`); `AtSync()` at `TreePiece.cpp:5555` (`startlb`) and
  `:6653`; `ResumeFromSync` contributes to a reduction that resumes Main (`TreePiece.cpp:5558-5562` [V]).
- Cadence: every big-step substep after domain decomposition (`ParallelGravity.cpp:1852, 2360`), before feedback
  (`:2326`), once at startup (`:3039`); gated by `nActivePart/nTotalParticles > dFracLoadBalance`, default 0.0001
  (`:1963, :726`); when the gate is false the TreePiece contributes without `AtSync` (`TreePiece.cpp:5511-5516`
  [V]). Each call that passes the gate is a full LB step.
- Balancers: default `MultistepLB_notopo` (`configure.ac:328`); 6 of its 7 own strategies derive from CentralLB,
  `HierarchOrbLB` from HybridBaseLB (`HierarchOrbLB.ci:7`); they need `CMK_LB_USER_DATA=1`
  (`TreePiece.cpp:5545-5549`).
- Timer LB: `testonestar/run.sh:8` passes `+LBPeriod 0.01` to a program whose elements set `usesAtSync` [V]: it
  hits refusal R1 (defect D2). `LBSetPeriod(0.0)` only for old Charm (`DataManager.h:343,352`).
- Disk ckpt: `CkStartCheckpoint` (`ParallelGravity.cpp:3210`) every `iCheckInterval` = 10 steps
  (`:3187, :340-342`) and at the wall-time limit; the tree is deleted and `CkWaitQD()` runs first
  (`:3201, :3208`); restart redoes domain decomposition and resets object loads (`:2994-2998`).
- GPU: under `CUDA` (off by default) device pointers are set per step from DataManager allocations and freed at
  the end of the step (`TreePiece.cpp:5387, 5434`; `DataManager.cpp:992-996`); `TreePiece::pup` has no CUDA code.
  GPU chosen by `CmiMyNode() % numGpus` (`DataManager.h:336`) [A].
- Raw pointers: nodegroup `DataManager` holds raw `TreePiece*`, rebuilt every tree build (`DataManager.h:23,80`;
  `ParallelGravity.cpp:1979`); per-PE caches recounted each step (`TreePiece.cpp:5058-5059`); `IntraNodeLBManager`
  group; `LvArray` bound to TreePieces.
- PE-count state: `numTreePieces >= CkNumPes()` is checked only at startup (`ParallelGravity.cpp:1358`) [A].
- CkLoop, with LB instrumentation turned off around it (`TreePiece.cpp:4298-4311`). Sections only under
  `PUSH_GRAVITY` (off), created once and never rebuilt after migration.
- Not used: MetaLB, +LBAsync, rescale, mem ckpt, every communication feature (same greps as paratreet2, empty).

#### amr (miniApps) [local, V]

- `~/software/charm-tests/miniapps-repo/charm++/amr` at 537bd62b8.
- AtSync: `usesAtSync = true` (`Advection.C:432`, `Advection.h:144,147`); `startLdb` calls `UserSetLBLoad()` then
  `AtSync()` (`Advection.C:1590-1597`); `ResumeFromSync` starts phase 2, refinement (`:1608-1614`).
- Cadence: every `lb_freq` iterations (argument 4, must be a multiple of the refine frequency, `Main.C:99-101`);
  the root starts QD whose callback broadcasts `startLdb` (`advection.ci:189-190`). Tests: 9 of 200 iterations
  (`Makefile:30`).
- Balancers on test lines: DistributedLB, RotateLB (`Makefile:33-37`); `usesAutoMeasure = false`, load set by the
  program (`Advection.C:431`).
- Group `AdvectionGroup [migratable]` holds per-PE counters, reached with `ckLocalBranch()` (`advection.ci:69`,
  `Advection.C:1005,1236,1480`); no nodegroups.
- PE-count state: `AdvMap` caches `bits = log2(CkNumPes())` in the group (`Main.C:264-268`) and reduces with
  `% CkNumPes()` (`:290`).
- Dynamic insertion (`insert`, `Advection.C:1479`) and deletion (`ckDestroy`, `:1237`) between LB steps;
  `migrateMe` between steps with `-hop N` (`:1651-1653`, `advection.ci:293`), tested with and without a balancer
  (`Makefile:36-37`). The test `test-known-failures` runs `migrateMe` from blocks that resumed early
  (`Makefile:39-50`, charm #4195). Nothing between AtSync and `ResumeFromSync` otherwise.
- None of the miniApps runs in any CI job (no workflow in the repository; `grep -ri miniapps` in `rch:.github`
  is empty).

#### leanmd (miniApps) [local, V]

- AtSync in both arrays: `Cell` and `Compute` set `usesAtSync` (`Cell.cc:7,36`; `Compute.cc:11,15`); SDAG
  `serial { AtSync(); } when ResumeFromSync() { }` (`leanmd.ci:131-135, 194-198`).
- Cadence: from `firstLdbStep` every `ldbPeriod` steps (arguments 5 and 6, defaults 20/20, `defs.h:29-30`,
  `Main.cc:104-114`); each element decides from its own step count. Balancers on test lines: GreedyRefineLB,
  RotateLB (`Makefile:43-44`). This is the working copy that `examples/charm++/leanmd` should be ported from
  (defect D1); it uses `DEFAULT_LDB_PERIOD` (`defs.h:30`).
- Checkpoints: every `checkptFreq` steps (default 100000, never reached on test lines): contribute, then
  `CkStartCheckpoint` or `CkStartMemCheckpoint` (`leanmd.ci:138-153`); `CkDieNow` at step 60 under
  `CMK_MEM_CHECKPOINT` (`:155-163`).
- Sections: each Cell owns a `CProxySection_Compute` delegated to `CkMulticast` (`Cell.cc:99-100`); Computes
  contribute section reductions (`Compute.cc:32,53,55`); `Cell::pup` calls `resetSection()` on unpack and rebuilds
  the section on restart (`Cell.cc:233-243`).
- **Cells are non-migratable by default**: `setMigratable(cellsMigratable || hop...)`, `cellsMigratable = 0`
  unless `-migratable-cells` (`Cell.cc:31,37`; `Main.cc:57,72`). Group `CellMap` uses `CkNumPes()`
  (`Cell.h:33,43`).
- **Reduction open at AtSync**: Cell's `checkForces` contributes to `Main::forceCheck` (`Cell.cc:252`) in the
  `reduceForces` serial (`leanmd.ci:104-105`); at LB steps that are not particle-migration steps
  (`MIGRATE_STEPCOUNT` 20) the next blocking point is the AtSync serial, so contribute and AtSync run in one SDAG
  continuation [I from the SDAG]. Computes contribute their section reduction (`Compute.cc:32,53,55`) and reach
  `AtSync()` in the same continuation. All contributions are made before the barrier completes, so the round
  finishes during the step (C2A-DESIGN finding F4).
- `migrateMe` modes `-hop between/inflight/computes/twice` (`Cell.cc:263-273`, `Compute.cc:84-96`), tested
  without a balancer (`Makefile:45-46`).

#### kripke (miniApps) [local, V]

- `usesAtSync = true` (`kripke.cpp:413`); `serial "LoadBalance" { AtSync(); } when ResumeFromSync() serial {}`
  (`kripke.ci:141-144`).
- Once, at `--lbiter` (default: never, `kripke.cpp:179-180, 252-254`). The test passes no `--lbiter`
  (`src/Makefile:52`), so no balancer runs (defect D7).
- Reduction open at AtSync: `contribute(... Main::particleEdit)` (`kripke.ci:134-137`) is the serial immediately
  before `AtSync()` (`:142`).
- Group map `ScatterLayout`; `ScatterLayout::procNum` uses `% CkNumPes()` (`kripke.cpp:571-572`).

#### barnes (miniApps) [local, V]

- `~/software/barnes` and `~/software/miniapps/barnes` are the same UIUC-PPL/barnes repository at 83b11e6; the
  miniApps copy is that repository imported with history (38a4c8150) plus a build fix (`initnode` instead of
  `initproc` for `registerReducers`, `barnes.ci:8`) and a test target. Same feature profile.
- No LB, so nothing moves. Group `DataManager` receives raw `TreePiece*` (`DataManager.h:174`,
  `Descriptor.h:96`); particles split per PE (`DataManager.cpp:65-68`).

#### charmlu, triangularsolver (miniApps) [local, V]

- No LB. Sections with `CkMulticast` (`charmlu/lu.C:432-446`; `triangularsolver/sparse_solve.C:102,225`).
- charmlu: `LUBlk(CkMigrateMessage*)` aborts "LU blocks not migratable yet" (`lu.h:38`); its map is sized by the
  PE count.

#### hpccg, fft-trans, hpccstream, randomAccess (miniApps) [local, V]

- No LB, no checkpoint, no section. randomAccess uses TRAM (`GroupMeshStreamer`, `randomAccess.ci:25-26`);
  hpccg has a completion-detector group.
- PE-count state in hpccg and randomAccess; fft-trans and hpccstream are the only applications without it
  (local pattern 9).

#### MiniMD [local, V]

- `~/software/MiniMD/charm` at ec2a8c8 (`jaeminMiniMD/miniMD/charm` is an older copy, same features).
- No AtSync, no LB. Threaded entry methods.
- **Device state lives in the element and has no pup**: Kokkos views and HAPI callbacks in `Block`/`Comm`
  (`comm.cpp:366-421, 1043`); `Block` has no `pup` and no migration constructor (grep of `block.h`, `block.cpp`
  empty), yet is migratable by default (defect D8). Device 0 on every node (`ljs.cpp:264-271`).
- Nodegroup `KokkosManager` (`ljs.ci:96`), no element pointers. Bound arrays `Block`/`Comm` (`ljs.cpp:250-253`)
  reach each other through raw `ckLocal()` pointers kept in members (`block.cpp:62`, `comm.cpp:68`).

#### barnesHut [local, V]

- `~/software/barnesHut/AMT-BH-benchmark/charm` at 63bbf44 (`barnesHut/10_26_barnes_1_120` holds only
  Projections logs).
- AtSync: `usesAtSync = true` (`TreePiece.cpp:25,43,296`); `atSync()` calls `AtSync()` (`:304-306`);
  `ResumeFromSync` contributes the element's new PE into an array reduction to `DataManager::lbDone`
  (`:310-316`).
- Cadence: every `-lbperiod` steps from step 2, default 0 = never (`Main.cpp:144, 545`;
  `DataManager.cpp:1824-1836`). PE 0's `DataManager` broadcasts `atSync` after the reduction that ends a step's
  traversals; the comment says TreePieces must not move before (`TreePiece.cpp:301-303`). Loads cleared after
  step 0 (`DataManager.cpp:1799`). No reduction open at AtSync; the next one is opened in `ResumeFromSync`.
- Balancer: own `SfcLB` derived from CentralLB (`SfcLB.ci:3-6`, `SfcLB.h:24`); `run.sh:90` adds
  `+balancer SfcLB`. Work done outside the element's entry methods is charged to it with
  `startTiming`/`stopTiming` (`TreePiece.h:94-97`).
- Group `DataManager`; **per-PE steal queues hold raw `TreePiece*` and other PEs of the process run those
  elements' local walks through shared memory, outside any entry method** (`Steal.h:1-40`,
  `Steal.cpp:31, 125, 140, 166`); a `TreePiece*` travels as an integer in a message (`DataManager.cpp:1376`).
  Idle-callback work is counted as created messages for QD (`Steal.h:34-36`). See D20.
- PE-count state: `numTreePieces` raised to at least `CkNumPes()` (`Main.cpp:237-238`); its own table of each
  TreePiece's PE, `tpHome`, refreshed from the `ResumeFromSync` reduction (`DataManager.cpp:1847-1870`).

#### unionfind [local, V]

- `~/software/tramlib/consumers/unionfind` at bb8ded2 (2026-11-24); `recharm/` and `clusterFinding/` are 7794336
  (2026-08-24), same features minus the `UFInbox` nodegroup.
- No LB. QD for phase ends (`unionFindLib.C:87, 1184, 1371, 1890`).
- Nodegroup `UFInbox` stores this process's element as a raw pointer passed as `uint64_t`
  (`unionFindLib.ci:19-21`, `unionFindLib.h:388`) and runs the element's code from any PE of the process
  (`unionFindLib.h:362-380`); `ckLocal()` pointers to elements (`unionFindLib.h:223,235`); the library array is
  bound to the client array (`unionFindLib.C:1495`). No `setMigratable(false)`, but the `UFInbox` pointer pins
  the element in practice [I].
- **One element per process**: `UFNodeMap::procNum` returns `CkNodeFirst(i)` (`unionFindLib.h:411-415`),
  `n = CkNumNodes()` (`unionFindLib.C:1566`).

#### charades [local, V]

- `~/software/tramlib/consumers/charades/src` at 0868921 (2026-11-16); `~/software/charades` (322819c,
  2026-09-25) has the same LB code.
- AtSync: `usesAtSync = true` (`simcore/lp.C:101`); the `Scheduler` group calls `load_balance()` → `AtSync()` on
  every local LP through raw pointers (`scheduler/scheduler.C:500-506`, `lp.C:130-133`); `ResumeFromSync`
  contributes to `DistributedScheduler::balancing_complete`, which starts the next iteration (`lp.C:135-141`,
  `scheduler.C:509-512`). AtSync is called after the GVT reduction completed, so none is open.
- Cadence: every `--ldb-interval` GVT computations from `--ldb-first`, at most `--max-ldb` times; default off
  (`gvt/gvtmanager.C:19-27`, `setup/setup.C:41-47`, `util/command_line.C:143-147`).
- Balancers: stock, chosen with `+balancer`; with `--ldb-metric` the LP sets its own load
  (`usesAutoMeasure = false`, `lp.C:102`; `setObjTime`, `lp.C:187-245`). No test configuration enables LB (grep
  `ldb` in `tests/` empty).
- Application refusal: `--aggregation=1` (htram) with LB aborts "htram routes events by their chare's home PE"
  (`simcore/aggregation.C:372-375`); the local fast path is turned off under LB, with the reason printed
  (`simcore/fastpath.C:100-102`).
- Group `Scheduler` holds each local LP's token (raw pointer into the element), registered in the constructor and
  moved in `pup` (`scheduler/scheduler.h:94-98`, `simcore/lp_pup.C:17-23`, defect D9); `ckLocal()` element
  pointers on the fast path (`simcore/fastpath.C:76`); nodegroup `NodeWaves` for GVT (`gvt/gvtmanager.ci:45`).
- PE-count state: block mappers per PE and per process at setup (`setup/setup.C:175-178`); GVT wave rounds from
  `CkNumNodes()` (`gvt/bucketed.C:734-735`).
- `g_tw_ldb_continuous` has no command-line option and stays 0 (`globals.C:261`); defect D10.

#### quinoa [local, V]

- `~/software/quinoa-charm/quinoa` at 6cb28bc5 (`commperf/apps/quinoa` 3b14062 is an ancestor).
- AtSync in all four schemes: `usesAtSync = true` (`ALECG.cpp:111`, `DG.cpp:240`, `FV.cpp:108`,
  `OversetFE.cpp:125`); `evalLB` calls `AtSync()` (`ALECG.cpp:1673-1676`).
- **Every time step by default** (`lbfreq` default 1, `Control/Inciter/CmdLine/CmdLine.hpp:158`), plus always at
  step 2 (`ALECG.cpp:1673`); `-l` sets the period. The keyword text expects the runtime to decide: "this does not
  necessarily mean that load balancing will be performed by the runtime system every time step"
  (`Control/Keywords.hpp:376-387`). Each call is a full blocking step in `rch:` when MetaLB is off
  (`cklocation.C:2408-2412` [V]).
- Balancers: stock: 9 active test lines `+balancer RandCentLB`, 1 `GreedyRefineLB`
  (`tests/regression/.../GaussHump/CMakeLists.txt:112`), all with the default period 1, one with `-l 10`
  (`VorticalFlow/CMakeLists.txt:242`).
- **Own non-blocking mode `-n`**: `AtSync(); if (nonblocking) next();` and `ResumeFromSync` does nothing
  (`ALECG.cpp:1675-1676, 516`); "experimental, not well tested" (`Keywords.hpp:361-370`); no test passes `-n`
  [V grep]. With `-n` the next time step runs between AtSync and `ResumeFromSync`, and with `lbfreq` 1 the element
  calls `AtSync()` again before the previous step's resume. `rch:` accepts this for the unsplit `AtSync()` ("one
  that calls AtSync again before the step's resume joins the next step", `src/ck-core/cklocation.C:2323-2329`
  [V]). `LBSwitch` group turns LB off with `TurnManualLBOn` (`Main/LBSwitch.cpp:22-42`).
- Disk ckpt every `rsfreq` steps (default 1000, `CmdLine.hpp:159`): contribute, then `CkStartCheckpoint`
  (`FV.cpp:1063-1076`, `Transporter.cpp:1670-1686`); `resume` broadcasts `evalLB`, so the step after a checkpoint
  also calls AtSync (`Transporter.cpp:1655-1665`). Restart tests on 1 PE
  (`tests/regression/inciter/restart/CMakeLists.txt:5-30`).
- Reductions open at AtSync: none found. The checkpoint `contribute` and `evalLB` are alternatives
  (`FV.cpp:1068-1081`); diagnostics reductions complete before the step's `refine` broadcast
  (`Transporter.cpp:1647`) [V for those two; other reductions in the step not traced].
- GPU: none; Kokkos initialized on the host in `Partitioner` for partitioning (`Inciter/Partitioner.cpp:99`).
- Nodegroup `Partitioner` (`Inciter/partitioner.ci:28`), setup only; groups `MeshWriter` (one per node used,
  `Discretization.cpp:990`), `LBSwitch`, maps. **Bound arrays** (`Inciter/Scheme.hpp:132`) reached through raw
  `ckLocal()` (`DG.hpp:455-457`, `ALE.cpp:297`, `Discretization.cpp:291-336`).
- PE-count state: `Partitioner` splits the mesh per node, `nchare >= CkNumNodes()` asserted
  (`Partitioner.cpp:216, 318-320, 675-677`); `UnsMeshMap` per PE (`LoadBalance/UnsMeshMap.cpp:61-162`).
- AMR-with-migration tests are commented out (`mesh_refinement/dtref/CMakeLists.txt:110, 146, 304`).

#### Enzo-E [se, V; local 1.3 for the first rows]

- `enzo-project/enzo-e` `main` at 4798687a1c (2025-08-13, the repository's last commit; development has been
  quiet since). The commperf checkout `~/software/commperf/apps/enzo-e` is the same commit. Paths relative to
  `src/` unless they start with `doc/`, `input/`, `cmake/`, `test/` or `CMakeLists.txt`.
- AtSync: every `Block` sets `usesAtSync = true` (`Cello/mesh_Block.cpp:80`); `AtSync()` in
  `stopping_load_balance_` (`control_stopping.cpp:219-232`); `ResumeFromSync` calls `stopping_exit_()`
  (`:237-248`), which starts the next cycle's compute phase (`control_charm.cpp:111-139`).
- Cadence: `Balance:schedule` (cycle- or time-based, `Cello/parameters_Config.cpp:349-370`), tested in
  `stopping_balance_` (`control_stopping.cpp:180-210`). When due, every block contributes to a barrier reduction
  whose target calls `AtSync()` (`:203-207`; `mesh_Block.hpp:732-737`), so no reduction is open at AtSync.
  Example: every 2 cycles from cycle 1 (`input/Balance/load-balance-4.in`). Without a `Balance:schedule` group no
  step happens (`parameters_Config.cpp:362-370`).
- Charm++ balancer: chosen at link time, `-module CommonLBs -balancer TreeLB` (`CMakeLists.txt:150-160`;
  [local] cited 150-161 [A]); docs show `+balancer GreedyLB` (`doc/source/tutorial/getting_started_frontera.rst:50`).
- **Own balancer**, the `"balance"` Method (base class Cello `Method`, not a Charm++ LB class): each block
  computes `ip_next = CkNumPes()*index/count` from a Morton or Hilbert order, a reduction counts movers, then a
  broadcast makes each mover call `migrateMe(ip_next)` (`EnzoMethodBalance.cpp:40-120`; the `migrateMe` call at
  `:105-120`); each arrival notifies `EnzoSimulation[0]` from the migration constructor (`EnzoBlock.cpp:19-27`),
  which closes with `doneInserting()` and a `p_method_balance_done` broadcast (`EnzoMethodBalance.cpp:122-151`).
  It runs inside the compute phase, outside any AtSync step, selected with balance type "cello"
  (`control_stopping.cpp:190-197`). Docs: `doc/source/user/problem_method.rst:94-124`. Test: `LoadBalance-2`
  (`test/CMakeLists.txt:301-303`, `input/LoadBalance/test_hilbert-balance-on-bcg.in`), which uses the Method.
- Not used: MetaLB, +LBAsync, `+LBPeriod` (grep also for `CkStartLB`, `setObjTime`, `UserSetLBLoad`: none);
  regions, send/post API, CkChannel, persistent channels, mem ckpt, GPU pup (one comment mentioning Kokkos,
  `Cello/view_ViewCollec.hpp:252`; no CUDA or HIP in `src/Cello`, `src/Enzo`), sections, CkLoop.
- Disk ckpt, two paths. (a) Charm++'s: Output type `"checkpoint"` → `Main::p_checkpoint_output(CkNumPes(), dir)`
  counts one call per PE, then `CkStartCheckpoint(dir, cb, false, 1)` (`Cello/io_OutputCheckpoint.cpp:86-94`,
  `Cello/main.cpp:92-118`; the call at `main.cpp:110-112`); inputs `input/Checkpoint/checkpoint_ppm-{1,8}.in`;
  no test (D19). (b) Its own: Method `"check"` writes HDF5 through an `IoEnzoWriter` array
  (`Enzo/io/EnzoMethodCheck.cpp:50-68`); restart with `Initial:restart` reads through an `IoEnzoReader` array and
  inserts blocks (`Enzo/io/control_restart.cpp:141-146, 373, 405-415`) at `CkNumPes()*index/count` in Morton or
  Hilbert order (`:413`); **any PE count**, as long as PEs <= root blocks ("You can restart with more (or fewer)
  processors", `doc/source/user/checkpoint_restart.rst:66-73`; warning at `parameters_Config.cpp:686-691`).
- Insertion and deletion: initial root blocks inserted by each PE on itself (`Enzo/enzo-core/EnzoFactory.cpp:76-104`)
  [A]; AMR refinement inserts children on the local PE (`Cello/simulation_Simulation.cpp:342-360`,
  `Enzo/enzo-core/EnzoSimulation.cpp:116`; `mesh_Factory.cpp:229-250`); coarsening deletes with `ckDestroy()`
  (`control_adapt.cpp:1002-1005`); the adapt phase ends with QD and the root block's `doneInserting()`
  (`Cello/control_charm.cpp:73-81`, `control_adapt.cpp:166, 203-212`). Also `doneInserting()` after its own
  balancer's moves (`EnzoMethodBalance.cpp:131-133`) and after restart insertion (`control_restart.cpp:373`). An
  `EnzoLevelArray` is created, filled and destroyed per inference step
  (`Enzo/inference/EnzoMethodInference.cpp:68-72, 480, 1133-1143`) [I].
- Raw pointers: no nodegroups. The `Simulation` group (`EnzoSimulation`) keeps raw `Block*` in
  `Hierarchy::block_vec_` (`Cello/mesh_Hierarchy.hpp:146-162`), added in the constructor and in `Block::pup` on
  unpack, removed in the destructor (`mesh_Block.cpp:243, 337, 622`; `simulation_Simulation.cpp:879-902`).
- Non-migratable: the root block, `setMigratable(! index_.is_root())` (`mesh_Block.cpp:256-257`; `is_root` = all
  index words zero, `mesh_Index.cpp:234-235`), placed on PE 0 by `MappingArray` (index 0 → PE 0,
  `charm_MappingArray.cpp:22-37`) [I].
- PE-count state: array maps from `CkNumPes()`: `MappingArray`, `MappingTree`, `MappingIo`
  (`charm_MappingArray.cpp:36`, `charm_MappingTree.cpp:51`, `charm_MappingIo.cpp:20-27`); own balancer and
  restart placement `CkNumPes()*index/count` (`EnzoMethodBalance.cpp:60`, `control_restart.cpp:413`,
  `EnzoFactory.cpp:83, 162`); Main's text-file sync `set_stop(CkNumPes())` (`main.cpp:215-226`); process-wide
  static arrays sized `CONFIG_NODE_SIZE` (default 64, `CMakeLists.txt:94-97`) indexed by
  `CkMyPe() % CONFIG_NODE_SIZE` (`cello.hpp:742-743`), including `ParticleData::id_counter` (D16); star particle
  ids `CkMyPe() + id_counter * CkNumPes()` (`Enzo/particle/formation/EnzoMethodStarMakerStochasticSF.cpp:261`).
- Between AtSync and `ResumeFromSync`: `Block::pup` on unpack inserts `this` into the local hierarchy
  (`mesh_Block.cpp:335-338`); the source copy's destructor (run when Charm++ deletes the emigrated element,
  `rch: cklocation.C:5142-5146`) removes it and, for a block of level > 0, sends its restricted field data to its
  parent (`mesh_Block.cpp:569-622`, D17); the migration constructor sends `p_method_balance_check` to
  `EnzoSimulation[0]` on every migration, including Charm++ LB moves (`EnzoBlock.cpp:19-27`).
- QD for phase ends (`control_charm.cpp:190-195`).
- Build against recharm: **not known to have been tried.** Documents Charm++ 7.0.0
  (`doc/source/tutorial/getting_started.rst:39-46`; CI `CHARM_VER=7.0.0`, `.circleci/config.yml:10`). Blockers by
  reading (D18): `cmake/FindCharm.cmake` requires `charmrun` (`FIND_PROGRAM(CHARM_RUN ...)` `:253-259`,
  `FIND_PACKAGE_HANDLE_STANDARD_ARGS(... CHARM_RUN ...)` `:318-319`), and tests launch through it
  (`CMakeLists.txt:188`); reconverse has no charmrun (`recharm-tip/.../bin` lists `charmc`, `charmxi`, `lcrun`,
  `testrun`, ...). Reconverse is always SMP (`CMK_SMP 1`, `conv-autoconfig.h:162`) while Enzo-E's `smp` option
  defaults to OFF (`CMakeLists.txt:216-226`), which compiles out locks (`problem_MethodCloseFiles.cpp:40-63` warns
  the method "can hang if CONFIG_SMP_MODE is not defined"). The commperf survey
  (`~/software/commperf/apps/enzo-e-survey.md:164`, `:148-149`) records both. Otherwise it uses features `rch:`
  keeps: `CkArrayMap`, `CommonLBs`/`TreeLB` (`rch: src/ck-ldb/CommonLBs.ci`), `-balancer` in charmc
  (`charmc:475`), the 4-argument `CkStartCheckpoint` (`ckcheckpoint.h:57-58`), `CmiCreateLock`
  (`contrib/reconverse/include/converse.h:1315`) [I: not built].
- No mention of elastic, shrink, expand, malleable or rescale in `doc` or `src`. Even so, Enzo-E is the closest
  of the applications read to an elastic-ready program: its placement functions are recomputed from `CkNumPes()`
  on demand, its block list is rebuilt by pup and the destructor, and LB comes after a barrier with no reduction
  open. What a run-time rescale would still meet [I]: the TreeLB default (refused in turn 1); its own `migrateMe`
  balancer under the Q113 deferral (C24); particle ids `CkMyPe() + k*CkNumPes()`, which can repeat once the PE
  count changes (`EnzoMethodStarMakerStochasticSF.cpp:261`); Main's `set_stop(CkNumPes())` counters if a rescale
  falls inside a text-output round (`main.cpp:215-226`); and the static per-PE arrays indexed by
  `CkMyPe() % CONFIG_NODE_SIZE`.
- Not examined: Enzo-E's `Index` type layout against `CK_ARRAYINDEX_MAXLEN`; its `IoReader`/`IoWriter` arrays
  under a Charm++ LB step (migratable non-AtSync arrays the balancer may move); the old `Initial:new` path.
- Reconciled: [local] marked Enzo-E's LB and checkpoint lines [V] and the rest [A]; [se] re-read them at the same
  commit. Where line ranges differ ([local] `EnzoMethodBalance.cpp:105-120`, [se] `:40-151`), both are kept: the
  narrower one is the `migrateMe` call, the wider one the whole method.

#### SpECTRE [se, V; local 1.3 for the first rows]

- Versions: `develop` at 426172004f (2026-12-10, [se] clone); commperf checkout e734530 (2026-11-13, [local]);
  Kale's Anvil port 39e35b9ba (2026-11-20) with the v9 patch, whose key lines (`Main.hpp:245, 647, 860, 877`;
  `DistributedObject.hpp:528, 559, 701`) match 426172004f. Line numbers below are from 426172004f.
  Reconciled: [local] cited e734530 numbers (restart check `Main.hpp:636-655`, element flags
  `DistributedObject.hpp:528-529`, pup `:708-723`, section cookie `Reduction.hpp:301-316`); they differ by a few
  lines; the 426172004f numbers are kept because they were re-read and agree with the Anvil port.
- **One AtSync element.** `AtSyncIndicator` is a 1D array with one element, `usesAtSync = true`,
  `setMigratable(false)`, inserted on Main's PE (`Main.hpp:259-264, 500-503`). `Main::start_load_balance` calls
  `IndicateAtSync()` → `AtSync()`; `ResumeFromSync` calls `main_proxy_.execute_next_phase()`
  (`:267-274, 858-863`). All array elements set `usesAtSync = false; setMigratable(true)`
  (`DistributedObject.hpp:520-530, 553-560`) and are moved by the balancer without calling AtSync. The comment at
  `Main.hpp:221-230` gives the reason: AtSync "effectively requires an additional global sync to the quiescence
  detection we do for switching phases". In `rch:` this works because PEs with no AtSync client join the step
  when the kick reaches them (`src/ck-core/cksyncbarrier.C:166-187, 218-224`). No `rch:` test has this shape;
  `objid_bound -lb` is the nearest, and its non-AtSync array is bound to an AtSync array (D6).
- Cadence: the program decides through its phase control, `VisitAndReturn(LoadBalancing)` in
  `PhaseChangeAndTriggers` (`Parallel/PhaseControl/Factory.hpp:13-19`). Main enters the phase, broadcasts it,
  waits for QD, then starts the step (`Main.hpp:834-838`); every phase change is driven by `CkStartQD`
  (`Main.hpp:709, 835, 840, 854, 947, 1030`). Input files: every 1000 slabs, offset 5, in five GRMHD inputs
  (`tests/InputFiles/GrMhd/.../TovStar.yaml:39-45` and four others); the developer notes suggest
  `Slabs: Specified: [5, 10, 15]` or every 1000 slabs (`docs/DevGuide/LoadBalancingNotes.md:80-88, 158-167`). The
  production BBH pipeline has no LoadBalancing phase (`support/Pipelines/Bbh/Inspiral.yaml:453-470`, only
  checkpoint triggers) and uses a weighted z-curve initial distribution (`Inspiral.yaml:43`).
- Balancers: none of its own. Named in docs: `RecBipartLB` (recommended), `ScotchLB` (optional
  `-DUSE_SCOTCH_LB`, `cmake/SetupCharm.cmake:6, 33`), `MetisLB`, `RefineLB`, `GreedyLB`, `NullLB`
  (`LoadBalancingNotes.md:22-49, 100-118, 124-127`). The notes report 20-30% efficiency with
  communication-unaware balancers (`:27-49`). Links `-modules EveryLB` (`SetupCharm.cmake:38`); Expanse script
  `+balancer RecBipartLB` (`support/SubmitScripts/Expanse.sh:97`). In `rch:` RecBipartLB, MetisLB and ScotchLB
  derive from CentralLB (`RecBipartLB.ci`, `MetisLB.ci:5`, `ScotchLB.ci:5`); GreedyLB and RefineLB map to TreeLB
  strategies (`LBManager.C:296-319`); without `+balancer` the `rch:` default is TreeLB (`LBManager.C:256`).
  **`NullLB` does not exist in `rch:` or classic 8.x**: `+balancer NullLB` exits with "Unknown load balancer"
  (`LBManager.C:144-155`) (D14).
- Not used: MetaLB, +LBAsync, `+LBPeriod` (grep also `LBTurnInstrument`: none; the notes describe a failed attempt
  with `LBTurnInstrumentOff/On` that hung, `LoadBalancingNotes.md:89-98`); regions (planned by us as an
  experiment, port report "Next: persistent communication"); send/post API (grep `nocopy`, `nocopypost`,
  `CkNcpyBuffer`, `CkSendBuffer`, `CkPostBuffer`, `CkMatchBuffer`, `nocopydevice`, `CkDeviceBuffer`: none);
  CkChannel; persistent channels (grep `CmiCreatePersistent`, `CmiUsePersistentHandle`, `CmiDestroyPersistent`,
  `CkDirect`: none); mem ckpt; GPU pup (Kokkos optional, on-node compute only [A]; grep `hapi`,
  `pup_buffer_device`, `CUDA`: only false hits); CkLoop. Its own zero-copy intent lives in a same-node path (raw
  pointers in a message packed only off-node, lock-free inboxes in a nodegroup) [A], not in the Charm++ API.
- Disk ckpt: `CkStartCheckpoint(dir, callback)` in `Main::start_write_checkpoint` (`Main.hpp:866-880`), reached
  after QD (`:839-842`). Triggers: `CheckpointAndExitAfterWallclock` (every 10 slabs in the BBH pipeline, exits at
  23.5 h, exit code 2, `Inspiral.yaml:461-470`, `CheckpointRestart.md:20-29`) or `VisitAndReturn(WriteCheckpoint)`.
  Restart `+restart Checkpoints/Checkpoint_NNNN` (`CheckpointRestart.md:34-42`), then phases
  `UpdateOptionsAtRestartFromCheckpoint` and `Restart` (`Main.hpp:760-767`; `CheckpointRestart.md:80-97`).
  **Same node and PE count required, checked in `Main::pup`**: "Must restart on the same hardware configuration
  used when writing the checkpoint" (`Main.hpp:637-661`; tutorial caveat `docs/Tutorials/CheckpointRestart.md:51-53`).
  Element pup skips observer (de)registration for checkpoints "though it means the restart must occur on the same
  hardware configuration" (`DistributedObject.hpp:704-710`).
- Sections: section reductions only, through `CkMulticastMgr` (`Parallel/Reduction.hpp:298-317`); sections built
  for local-time-stepping regions and multigrid/AMR grids
  (`Evolution/DiscontinuousGalerkin/Initialization/SetupEqualRateRegions.hpp:165`,
  `ParallelAlgorithms/Amr/Actions/ElementsRegistration.hpp:219, 227`). **The section cookie is never refreshed
  after migration** ("might break when elements migrate", `Reduction.hpp:304-314`; the code says "Charm sections
  are buggy") (D12).
- Nodegroups: `GlobalCache` (`Parallel/GlobalCache.ci:16`), `ObserverWriter`
  (`IO/Observer/ObserverComponent.hpp:53`), and optional `DgElementCollection`, which keeps DG elements by value in
  a nodegroup and refuses the LB phase ("Can't do load balacing phase with DG element collection",
  `DistributedObject.hpp:698-703`; no executable enables it, every `use_dg_element_collection` is `false`). Raw
  element pointers are not stored: `Parallel::local` returns `ckLocal()` for immediate use
  (`Parallel/Local.hpp:25-55`). `Parallel::local_branch` calls `ckLocalBranch()` on every access (the lock
  contention fixed by charm #4325, port report).
- Non-migratable: the `AtSyncIndicator` (`Main.hpp:263`). Singletons are one-element arrays placed on chosen PEs,
  some "exclusive" (no elements on that PE) through `ResourceInfo::procs_to_ignore`
  (`Parallel/ResourceInfo.hpp:455-462, 765-789`); they are migratable, and the Charm++ balancer does not know
  `procs_to_ignore` [I].
- PE-count state: `GlobalCache::procs_per_node_` and `number_of_procs()` (`GlobalCache.hpp:445, 769-795`);
  `ResourceInfo` (`procs_to_ignore_`, `procs_available_for_elements_`); element distribution over
  `number_of_procs - procs_to_ignore` (`DgElementArray.hpp:112-134`,
  `ArrayCollection/CreateElementsUsingDistribution.hpp:55-126`); an `Observer` group per PE and an
  `ObserverWriter` per node, registration keyed by node (`IO/Observer/Actions/ObserverRegistration.hpp:135, 177,
  229, 282`); Main's checkpoint records node and PE counts (`Main.hpp:637-661`).
- Insertion and deletion: initial elements inserted by Main with explicit PEs, then `doneInserting()`
  (`Evolution/DiscontinuousGalerkin/DgElementArray.hpp:112-134`). AMR in the `AdjustDomain` phase: children
  inserted by the `amr::Component` singleton with no PE, one at a time, each constructor's callback inserting the
  next (`CreateChild.hpp:41-80`, `CreateParent.hpp:54`); deletion by `ckDestroy()`
  (`CollectDataFromChildren.hpp:62, 123`, `SendDataToChildren.hpp:74`, `ElementsRegistration.hpp:166`); **no
  `doneInserting()` after AMR** (`ParallelAlgorithms/Amr/Actions/CreateChild.hpp:55-80`; [A] doneInserting survey
  `~/software/recharm/SURVEY-doneInserting-2026-11-29.md` row 133) (D13). Charm++ < 8.0.0 disables h-refinement
  (`cmake/SetupCharm.cmake:41`) [A].
- Between AtSync and `ResumeFromSync`: **all elements other than the indicator keep running**; they are quiet only
  because Main waited for QD first. Element pup in the LoadBalancing phase deregisters from observers when packing
  and registers when unpacking (`DistributedObject.hpp:711-724`; `Parallel/ElementRegistration.hpp:45-92`); each
  sends a `simple_action` to the local `Observer` branch (`IO/Observer/Actions/RegisterWithObservers.hpp:55-90`),
  which forwards to the node's `ObserverWriter` (`ObserverRegistration.hpp:229-245, 364-378`): messages are sent
  from pup during the step. The comment at `Main.hpp:822-831` waits for "future versions of Charm++" in which pup
  knows the migration type; `PUP::er::isMigration()` / `isCheckpoint()` exist since 2020 (`rch: src/util/pup.h:268-276`,
  commit bcd0c0bff4; `doc/charm++/manual.rst:2765-2778`) (D15).
- Charm++ version: documents 7.0.0 or later, 8 preferred; `SPECTRE_REQUIRED_CHARM_VERSION 7.0.0` [A]. **Builds
  and runs on 9.0.0-beta1** with the v9 patch (port report: unit suite 1748 of 1753; Python bindings need
  `--build-shared --disable-tls`). Needs from removed features: charmrun (replaced by a stub) and `NullLB`
  (documentation only). Not exercised on 9: LB phase, checkpoint/restart, AMR runs.
- The v9 patch (`~/software/recharm/spectre-v9/spectre-v9.patch`, identical to
  `~/software/recharm/artifact-sources/spectre-v9.patch`; 151 lines against `develop` at 39e35b9ba; build files
  only):
  - `cmake/SetupCharm.cmake`: if `${CHARM_BINDIR}/charmrun` is missing, write a pass-through `charmrun`
    (`exec "$@"`) into the binary directory (Charm++ 9 removed charmrun; programs start as `./app +pe N`,
    multi-process through `lcrun`).
  - `tools/CharmModulePatches/.../BoundaryMessage_v9.0.0.decl.h.patch` (new): in charmxi output the templated
    message constructor `CMessage_BoundaryMessage <Dim> ()` becomes `CMessage_BoundaryMessage()` (a template-id
    constructor is not valid C++20).
  - `.../AlgorithmArray_v9.0.0.decl.h.patch` and `.def.h.patch` (new): for the `[inline]` marshalled entry
    `receive_data`, reorder template parameters and add `using ReceiveData_t = Fwd2;`; add SpECTRE's depth guard
    `not Parallel::detail::max_inline_entry_methods_reached()` to the `ckLocal()` branch; parenthesize the
    `_TRACE_*` arguments; guard `CpvAccess(curPeEvent)` with `CpvInitialized`; register the message-typed
    `receive_data` with `MessageType::base::__idx` instead of `CMessage_MessageType::__idx`. Touches `[inline]`
    entries, `ckLocal()`, tracing macros, Converse `Cpv`, `CkRegisterEp` for templated message entries, and the
    `#if CMK_LBDB_ON` block that charges an inline call to the receiver's LB record.
  - `.../AlgorithmSingleton_v9.0.0.def.h.patch` (new): the same depth guard and trace changes for the singleton.
  - These are the v9 counterparts of SpECTRE's per-version patches of generated code (`_v7.0.0`, `_v7.0.1`,
    `_v8.0.0`), applied by `tools/patch_charm_modules.sh` keyed on the Charm++ version [A]; without them a 9.0
    build applies none and silently drops the inline-depth guard [A]. No file touches load balancing,
    checkpointing, insertion, sections or any matrix feature.
- Elastic runs: no mention of elastic, shrink, expand, malleable or rescale in `docs`, `src`, `support` (the two
  hits are unrelated: `ResourceInfo.hpp:718`, and `AlgorithmSingleton.hpp:27`, "Charm++ singletons don't
  participate in checkpoint/restart when restarted on a different number of procs"). SpECTRE is being ported to
  its own runtime "findus" (issue #6982; PRs #7159, #7595; memory `spectre-findus.md`), so elastic SpECTRE on
  Charm++ is unlikely to be requested. A rescale would bypass Main's PE-count check (Main is not packed) and leave
  stale `procs_per_node_`, `procs_to_ignore_`, exclusive-singleton placement and per-node observer counts [I]. The
  observer re-registration done in pup during the LoadBalancing phase would carry elements that move off a leaving
  PE, but the `Observer` branch on that PE and the `ObserverWriter` counts per node are not rebuilt by anything [I].
- Other local SpECTRE material: port report `~/software/recharm/artifact-sources/spectre-report-2026-11-26.md`
  (+ .html, PDFs of 12-02 and 12-03); `~/software/recharm/EMAIL-spectre-team-2026-12-02.md`;
  `~/Downloads/SpECTRE_on_Charm++_9.0beta_StatusReport.pdf`; `~/software/commperf/apps/spectre-survey.md`.
  SpECTRE files outside `src/Parallel`, the AMR actions, observers, phase control and the cited docs were not read
  for Charm++ calls; the commperf survey covers them [A].

#### NAMD [namd, A; the `rch:` citations V]

- NAMD `main` at f68301839 (2026-12-10), read against recharm c40d81714, reconverse b98099f and classic
  291d2bf2a. Nothing was built or run. NAMD is exceptional (paragraph at the top): its balanced objects are not
  chare array elements, so its evidence counts mainly for persistent channels and the object-manager interface.
- LB objects: patches and computes are plain C++ objects registered with `RegisterOM`/`RegisterObj`
  (`src/LdbCoordinator.C:157, 331-459`). Patches (migratable 0) never move after startup; nonbonded and self
  computes are migratable; proxies are not registered (N§2). No `AtSync`, `migrateMe` or pup of a moved object.
- Step (N§1b): every patch's Sequencer thread and the Controller count steps and suspend;
  `LdbCoordinator::barrier()` checks on each PE that all local patches and computes reported, then calls
  `AtLocalBarrier` (`src/LdbCoordinator.C:662-682`). The barrier client `ResumeFromSync` contributes a reduction
  to PE 0; `ComputeMgr` then deletes each moved compute and constructs it on its new PE, through 5-6 `CkStartQD`
  phases. The balancer's migrate callback moves only the LB registration.
- Cadence (N§1c): `ldbPeriod` 4000 steps, `firstLdbStep` 100 (`src/SimParameters.C:4473-4480`). Barriers at
  steps 20, 100, 120, 200, 300, 400, then two per 4000 steps, the first of each pair a skip. The report estimates
  4-80 s between balancing steps (not measured). GPU-resident dynamics never balances; in GPU-offload runs the
  balancer usually has no migratable compute (N§8).
- Balancers (N§1a): `NamdCentLB : CentralLB` (default), `NamdHybridLB : HybridBaseLB` (`ldBalancer hybrid`; the
  default in memopt builds above 1400 PEs), created by NAMD on PE 0. No `+balancer`, no TreeLB, no balancer
  module linked. With `+balancer X`, X and NAMD's balancer would run at alternate barriers
  (`rch:src/ck-ldb/LBManager.C:1086-1104` [V]) and X's moves would not reach NAMD's `ComputeMap` [I, not run]: D22.
- Persistent channels (N§3): `CmiCreateCompressPersistentSize` in `Pme{X,Y,Z}Pencil::setup_persistent`
  (`src/ComputePme.C:4739-4891`); the destination is the home PE of a pencil element. Created at the first PME
  send, installed around each transpose send, never destroyed (NAMD has no `CmiDestroyPersistent` call). Pencils
  have `setMigratable(false)`, static insertion and a custom map. Compiled when `CMK_PERSISTENT_COMM` is 1: always
  on reconverse (`reconverse:include/persistent.h:64`), on classic only with the `persistent` build option. Used
  at run time when CPU PME pencils are chosen: multi-node CPU runs and multi-node GPU-offload runs. With the
  default `useCkLoop` 5 the sends in `send_subset_trans/untrans` run on CkLoop helper PEs that did not create the
  handle, and reconverse then sends an ordinary message (`reconverse:src/persist-comm.cpp:644-660`): D21. The
  persistent code for proxies and home patches is compiled out (`USE_PERSISTENT_TREE 0`).
- Pinned: patches; non-self bonded computes; every PME pencil array; MSM arrays in practice (their pup is
  compiled out). NAMD's strategies treat objects of other object managers as background load
  (`src/NamdCentLB.C:602-608`).
- PE-count state (N§9): patch placement, PME PE lists and pencil maps, device-to-PE tables, the `ReductionMgr`
  tree, the hybrid-LB tree, PE orderings, and PE 0 roles (Controller, `CollectionMaster`,
  `ComputeMgr::updateComputes`). An LB step rebuilds only the compute map, the proxies and NAMD's own proxy
  spanning trees. The report rates patches, PME, devices and PE 0 roles hard to rebuild after a PE-count change.
- Sections (N§5b): a group section over the device master PEs, delegated to `CkMulticastMgr` (GPU builds,
  `src/SynchronousCollectives.C:57-68`); MSM array sections (`MSM on`, not default). Set up once; no member
  moves. CkLoop is on by default in SMP builds. Nodegroups hold raw pointers only to objects that never migrate.
- Checkpoint (N§7): no Charm++ checkpoint; NAMD writes its own restart files and has Tcl `checkpoint`/`revert`.
  GPU (N§8): no device data in pup; GPU-aware communication is NCCL, NVSHMEM and CUDA IPC, outside Charm++.
  Replicas use Converse partitions.
- Not used, with the patterns searched listed in the report: MetaLB, +LBAsync, `+LBPeriod` (`LBSetPeriod(1.0e-5)`
  is compiled out under `LB_MANAGER_VERSION`, `src/LdbCoordinator.C:57-59`), `CkStartLB`, rescale, regions, the
  send and post API, CkChannel.

#### examples/charm++/leanmd, leanmd-coro [base, V]

- `usesAtSync = true` (`Cell.C:33,66`, `Compute.C:20,24`) and never calls `AtSync()`; `DEFAULT_LDB_PERIOD`
  (`defs.h:20`) is unused. No balancer on test lines (Mk:25). Defect D1.

#### examples/charm++/load_balancing/{hello,kNeighbor,stencil3d}, heat1d-coro [base, A]

- load_balancing: blocking AtSync once (hello); every `gLBFreq` steps (kNeighbor, tests pass 10); every 5
  iterations (stencil3d). Balancers on test lines RefineLB, GreedyLB, GreedyRefineLB, DistributedLB, MetisLB. The
  contribute is in `ResumeFromSync`, not before `AtSync`.
- heat1d-coro: every `lbFreq` iterations (test: 50); RotateLB.

#### examples/charm++/zerocopy (send and post API) [base, A; post-API example V]

- `entry_method_api/*/{simpleZeroCopy,stencil3d}`: blocking AtSync + send API, every 5 of 40 iterations; RotateLB,
  GreedyLB, RefineLB, `+noCMAForZC`; custom round-robin map.
- `entry_method_post_api/{prereg,reg,unreg}/simpleZeroCopy`, `reg/multiplePostedBuffers`: blocking AtSync + post
  API, every 5 iterations; RotateLB, GreedyLB, `+noCMAForZC`. Follows the manual's barrier rule:
  `AtSync(); when ResumeFromSync() contribute(lbReductionCb); when BarrierDone()`
  (`reg/simpleZeroCopy/simpleZeroCopy.ci:25-35` [V]).
- Run in CI through `make -C examples/charm++ test`.

#### examples/charm++/cuda/gpudirect [base, A]

- `{jacobi2d,jacobi2d-imbalance,verify}`: blocking AtSync + `nocopydevice` + device state staged through the host
  in pup; `lb_freq`, default 0; no balancer; excluded from `make test` (`cuda/Makefile:11-23`). `verify.C:181-187`
  calls `AtSync` right after a device send whose completion callback is pending.
- `{chantest,jacobi3d,sdag}`: CkChannel, no AtSync; chantest has `test-abort` (Mk:99-104 [V]).

#### examples/charm++/wave2d [base, A]

- mem ckpt every 200 iterations under `CMK_MEM_CHECKPOINT` (`wave2d.C:276-281`); no AtSync; no test target.

#### AMPI: examples/ampi/Cjacobi3D, lbimbalance; tests/ampi/{chkpt,migrate_colls,async_migrate,memckpt} [base, A]

- Cjacobi3D: `AMPI_Migrate(LB_SYNC)` + disk ckpt + mem ckpt rollback, every 10 iterations, RotateLB.
- lbimbalance and tests: AMPI LB sync; `ampi_load_balance=async` (with `+LBAsync` at `async_migrate` Mk:21); disk
  and mem ckpt; every `-lbperiod` steps; GreedyLB, RefineLB, RotateLB.
- campi refuses async LB and in-memory checkpoints (`src/libs/ck-libs/ampi/campi.C:489-499` [V]; R14).

#### tests/charm++/load_balancing/{meta_lb_test,async_arrival} [base, A]

- The only programs that call AtSync every iteration with MetaLB. Cited per cell in section 4.

#### benchmarks [base, A]

- `benchmarks/charm++/{persistent,zerocopy,cuda/gpudirect,pingpong}`: one communication feature each; no AtSync.
- `benchmarks/charm++/commbench`, `benchmarks/converse/pingpong*`: persistent channels
  (`commbench/converse_cases.C:112,159`); the only users of `CmiUsePersistentHandle` in the repository;
  `src/ck-core` only counts sends for it (`ck.C:1896` [V]). commbench also exercises regions.

---

## 3. Common patterns across all applications

1. **Only blocking AtSync is used.** Eleven applications use LB: amr, leanmd, kripke, barnesHut, paratreet,
   paratreet2, ChaNGa, charades, quinoa, Enzo-E, SpECTRE (plus the AMPI codes in the charm repository). MiniMD, barnes,
   unionfind, charmlu and the remaining miniApps have none. No application uses MetaLB, +LBAsync, `+LBPeriod`
   (except ChaNGa's one script), regions, zero-copy, CkChannel, persistent channels or in-memory checkpoints
   (leanmd has an optional one). CkLoop: ChaNGa, and NAMD (item 15).
2. **The program chooses the period, from a parameter or an input schedule.** The default is "off" in seven
   (paratreet, paratreet2, kripke, barnesHut, charades, Enzo-E by schedule, SpECTRE by input triggers) and "on"
   in four (amr and leanmd by argument, ChaNGa every substep behind its gate, quinoa every time step). Examples
   and tests use every 5 to 50 iterations. Reconciled: [base] called ChaNGa's every-substep cadence "the most
   frequent real use"; [local] showed quinoa's default (`lbfreq` 1, `CmdLine.hpp:158`) is more frequent, and is
   kept. quinoa is the one program whose documentation expects the runtime to decide whether each AtSync balances
   (`Keywords.hpp:383-386`), which is what MetaLB does. Both large codes balance rarely or never in production
   (SpECTRE's BBH pipeline has no LB phase; Enzo-E balances only with a `Balance:schedule`).
3. **The program quiesces before AtSync**: from a QD callback (amr, SpECTRE), after `CkWaitQD` (paratreet,
   paratreet2), from a reduction or barrier target (barnesHut, Enzo-E, charades via GVT, ChaNGa). SpECTRE and
   Enzo-E run AMR, LB, output and checkpoint as separate phases, each entered after QD or a barrier, so at the LB
   step no message, insertion or deletion is in flight and no reduction is open [I]. So "no message or transfer in
   flight at the step", the rule regions check and the zero-copy rule asks for, is what most programs already
   arrange at the program level. Exceptions: leanmd and kripke contribute to a reduction immediately before
   AtSync; quinoa `-n` keeps computing.
4. **`ResumeFromSync` is empty (the SDAG `when`) or one reduction to a manager** (ChaNGa, charades, barnesHut's
   location table, SpECTRE's indicator back to Main, Enzo-E's `stopping_exit_`). No application does other work
   between AtSync and `ResumeFromSync`, except quinoa `-n` and SpECTRE's non-AtSync elements.
5. **Own balancers derive from CentralLB** (ChaNGa 6 of 7, paratreet2 2, old paratreet 4, barnesHut 1);
   DistBaseLB (old paratreet 2, commented out) and HybridBaseLB (ChaNGa `HierarchOrbLB`) are the exceptions.
   Enzo-E has an application-level balancer that calls `migrateMe`. SpECTRE picks CentralLB-derived stock
   balancers by name; Enzo-E links TreeLB as default.
6. **Communication locality matters more than load for the two large codes.** SpECTRE recommends RecBipartLB or
   ScotchLB after 20-30% efficiency with communication-unaware balancers (`LoadBalancingNotes.md:27-49`); Enzo-E
   wrote its own space-filling-curve balancer. Both place elements by a space-filling curve from `CkNumPes()` at
   start.
7. **Program-supplied loads**: `usesAutoMeasure = false` with `UserSetLBLoad` (amr, paratreet, paratreet2,
   charades with a metric), or `startTiming`/`stopTiming` to charge off-entry work (barnesHut). Balancers then see
   the program's estimate, not wall time.
8. **Raw element pointers held outside the element are the norm**: in groups or nodegroups (paratreet,
   paratreet2, ChaNGa, barnes, barnesHut, charades, unionfind, Enzo-E) and in bound arrays reached by `ckLocal()`
   (quinoa, MiniMD, unionfind, paratreet2). Each is kept correct by the program in `pup`, in the destructor, per
   step, or by never migrating. Two run an element's code from another PE of the process (barnesHut stealing,
   unionfind `UFInbox`).
9. **Non-migratable elements next to migratable ones**: leanmd Cells (default), Enzo-E root block, SpECTRE's
   indicator, paratreet2 `TreeCanopy`, charmlu `LUBlk`; MiniMD's `Block` cannot migrate (no pup) without saying
   so. The Enzo-E and SpECTRE ones are on PE 0.
10. **State sized or keyed by the PE or process count** in every application except fft-trans and hpccstream:
    mostly array maps and element counts chosen at startup (`CkNumPes()*8`, `numTreePieces >= CkNumPes()`), plus
    one element per process (unionfind), per-node partitions (quinoa), the application's own PE table (barnesHut
    `tpHome`), per-node observers and `ResourceInfo` (SpECTRE), particle ids from `CkMyPe()` (Enzo-E), and an
    explicit refusal to restart on another configuration (SpECTRE).
11. **Disk checkpoint is the one extra feature combined with LB**: ChaNGa, quinoa, Enzo-E, SpECTRE, leanmd (disk or
    memory), the AMPI codes. It is started from Main after a sync (ChaNGa and SpECTRE after QD). quinoa
    checkpoints and then calls AtSync in the same step. Restart on another PE count: SpECTRE refuses it; Enzo-E
    does it through its own HDF5 restart, not through Charm++'s.
12. **`migrateMe` by AtSync elements between steps**: Enzo-E (production balancer), amr `-hop`, leanmd `-hop`.
13. **Dynamic insertion and deletion with LB, separated from the LB step by QD or a barrier**: amr, Enzo-E,
    SpECTRE (and paratreet2's array recreation on a full re-sort).
14. **Messages sent from migration code** (pup, destructor, migration constructor) during the step: SpECTRE's
    observer re-registration, Enzo-E's parent refresh and balance check; charades moves its scheduler token in pup.
15. **NAMD differs from patterns 1-14 in form and agrees with them in effect.** [namd] It balances at a period it
    chooses (2), stops everything first, by its own barrier (3), has a CentralLB-derived and a HybridBaseLB-derived
    balancer (5), raw pointers in nodegroups (8), pinned objects (9) and more PE-count state than any other
    application (10). The differences: its balanced objects are not array elements and it moves them itself; it
    uses no Charm++ checkpoint (11 does not apply); and it is the only application with persistent channels. By
    Kale's framing, its agreement with patterns 2-10 adds little weight to them.

---

## 4. Ranked combinations and the matrix

### 4.1 Combinations the applications use or would naturally expect

L = likelihood in real programs, E = ease of the fix or refusal, O = orthogonality (how strongly users expect the
combination to work). H/M/L = high/medium/low; "—" = not ranked in the source reports. Rows C1-C15 are [base]
rows 1-15; C16-C27 come from [local] section 3 and [se] N1-N7; C28-C31 are [namd], where "H (NAMD)" means
high in NAMD runs and absent elsewhere. Notes C-n follow the table.

| # | Combination | Who | State in rch: | L | E | O |
|---|---|---|---|---|---|---|
| C1 | AtSync + disk ckpt | ChaNGa, quinoa, +4 | works | H | done | H |
| C2 | restart, other PE count | AMPI, tests | works | M | done | H |
| C3 | AtSync + own Central LB | ChaNGa, paratreet2, +2 | works; policy clash | H | policy | H |
| C4 | AtSync + raw elem ptrs | most apps | works (app keeps) | H | none needed | H |
| C5 | AtSync + QD | paratreet2, SpECTRE, +3 | works | M | done | H |
| C6 | AtSync + rescale | every AtSync program | turn 1 (plan) | H | in progress | H |
| C7 | rescale + PE-count state | nearly all | no rule or hook | H | M | M |
| C8 | rescale + pinned elem | paratreet2, leanmd, +2 | planned refusal | H | easy | M |
| C9 | AtSync + `+LBPeriod` | ChaNGa script | refused, terse | M | very easy | M |
| C10 | AtSync + GPU, no state | ChaNGa, paratreet2 | works | M | done | H |
| C11 | AtSync + CkLoop | ChaNGa | works | M | done | H |
| C12 | AtSync + send/post API | zerocopy examples | rule-unchecked | L | M (PR B) | H |
| C13 | AtSync + regions | tests, commbench | rule-checked | L | done/pending | H |
| C14 | AtSync + CkChannel/GPU | gpudirect, tests | supported, no CI | L (GPU: M) | done | H |
| C15 | MetaLB/Async + comm | nobody | see matrix | L | varies | M |
| C16 | sections + LB | leanmd, SpECTRE | outside matrix | M | — | M |
| C17 | MetaLB + disk ckpt | quinoa (natural) | by mechanism | M | a test line | — |
| C18 | AtSync, not stopped | quinoa `-n` | accepted | L | manual text | M |
| C19 | LB step by 1 element | SpECTRE | works, no test | M | test easy | H |
| C20 | C19 + regions | SpECTRE (planned) | refused | M | M | H |
| C21 | migrateMe between steps | Enzo-E, amr, leanmd | supported | M | done | H |
| C22 | AMR, phase apart | SpECTRE, Enzo-E, amr | works | H | done | H |
| C23 | msgs from pup/dtor | SpECTRE, Enzo-E | works, no rule | H | none needed | H |
| C24 | rescale + migrateMe wait | Enzo-E | not considered | L-M | M | M |
| C25 | rescale + insertion | SpECTRE, Enzo-E | not considered | M | M | H |
| C26 | rescale + sections | leanmd, SpECTRE | not considered | M | easy | M |
| C27 | pup side effects | charades, SpECTRE | no rule | M | docs | M |
| C28 | pers. channels + LB | NAMD | works, fixed ends | H (NAMD) | none needed | H |
| C29 | pers. ch. on CkLoop PE | NAMD | ordinary send, silent | H (NAMD) | easy | M |
| C30 | object-manager LB | NAMD | works, no test | H (NAMD) | test: M | H |
| C31 | own LB + `+balancer` | NAMD, if tried | alternate, unchecked | L | easy | M |

Notes:

- **C1.** Checkpoint waits for a step in flight (`ckcheckpoint.C:327-345` [V]); tests ckpt_restart,
  jacobi3d-coro, tests/ampi/chkpt, tests/campi. Users: ChaNGa, quinoa, SpECTRE, Enzo-E (Charm++ path, untested),
  leanmd, AMPI codes.
- **C2.** [se] split this from C1: the different-PE-count restart has no user in SpECTRE (refuses it) or Enzo-E
  (uses its own restart), so L is M for it while the checkpoint itself stays H.
- **C3.** Collides with the "TreeLB-only end state" (Q60), with rescale's "CentralLB only" (Q132) and with
  regions' "HybridBaseLB needs `+LBSyncResume`". Users: ChaNGa (7 strategies), paratreet2 (2 built), old
  paratreet (4 + 2), barnesHut (`SfcLB`).
- **C4.** Kept correct by the application in pup or per step: paratreet2, ChaNGa, barnesHut, charades, Enzo-E
  (`Hierarchy::block_vec_`), unionfind, quinoa (bound arrays). SpECTRE stores none.
- **C5.** Deferred migrations are counted for QD (`doc/internals/ckchannel.md` "Migration", #4429). [base] ranked
  L as M with paratreet2 as the only user; [local] and [se] add amr, paratreet, unionfind and SpECTRE (QD before
  the step, the stronger form). L may rise to H [I]; not re-ranked by any report.
- **C6.** Turn 1 of the plan; not in `rch:`. H for cloud runs.
- **C7.** Confirmed as common by pattern 10. Two forms need an application hook, not a runtime check: an
  application PE table (barnesHut `tpHome`, refreshed only from `ResumeFromSync`) and one element per process
  (unionfind). SpECTRE's needs are the largest (ResourceInfo, GlobalCache, per-node observers, exclusive singleton
  PEs); its restart check is an application refusal that a rescale would bypass because it does not restart [I].
  E is M: a documented callback after the rescale point.
- **C8.** Planned: evacuate-only refuses the step with a message (`PORT-PLAN-2026-12-09.md:299, 313`). Reconciled:
  [local] raised L from M to H (leanmd Cells by default, Enzo-E root block, paratreet2 `TreeCanopy`, MiniMD
  `Block`, unionfind's element); [se] noted that Enzo-E's root block and SpECTRE's indicator sit on PE 0, which a
  rescale never removes (C2a refusal "a request that names PE 0", C2A-DESIGN :80), so they add no weight. H is
  kept on the remaining users. The planned refusal covers declared elements only; undeclared pinned ones (MiniMD,
  unionfind) would be evacuated and then fail or corrupt [I]. SpECTRE's exclusive singleton PEs are migratable
  elements whose placement rule lives in the application [I].
- **C9.** `cklocation.C:2145`; see R1, K8, D2.
- **C10.** Nothing to carry across AtSync: ChaNGa CUDA (per-step device pointers), paratreet2 FoF (nodegroup).
- **C11.** LB instrumentation turned off around CkLoop (`TreePiece.cpp:4298-4311`).
- **C12.** Manual rule, unchecked; holds pending PR B. See matrix M5.
- **C13.** Supported with rules, aborts on violation (#4437); holds pending #4448. See M4.
- **C14.** Supported with holds; not run in CI (finding 10).
- **C15.** See the MetaLB and +LBAsync rows of the matrix.
- **C16.** [base] put sections outside the matrix (`doc/internals/section-trees.md`), with only ChaNGa
  `PUSH_GRAVITY` (off). [local] and [se] raised L to M: leanmd balances with `CkMulticast` sections and refreshes
  them in pup; SpECTRE combines never-refreshed cookies with its LB phase (`Reduction.hpp:304-314`).
- **C17.** [base] matrix: "supported by mechanism, no disk test under MetaLB" (`async-lb.md:487-499`). [local]:
  quinoa already combines an every-step AtSync with `CkStartCheckpoint` and is the natural MetaLB user, so L rises
  to M; a test line should be added before the cell is called supported (G8).
- **C18.** quinoa `-n`: the element calls `AtSync()` and continues; `ResumeFromSync` does nothing. `rch:` supports
  the unsplit form (`cklocation.C:2323-2329` [V]). Every cell that assumes stopped elements (zero-copy barrier,
  regions "quiet" rule: checked, would abort; rescale turn 1) behaves as under +LBAsync, and the runtime cannot
  tell the two apart. quinoa marks the mode experimental and does not test it.
- **C19.** [se] N2 = [local] section 3 item 3. Works by the barrier kick (`cksyncbarrier.C:166-187, 218-224`); no
  test (D6). `CkStartLB()` manual mode (`manual.rst:3644-3663`) is the runtime's own form of the same idea. L is
  M: one large code, used for years. The rescale design (`reviews/rescale/C2A-DESIGN.md`) does not mention
  elements that do not use AtSync [V grep: no hit for `usesAtSync` or non-AtSync elements].
- **C20.** [se] N3. Refused at the first move of an element that owns regions (`cklocation.C:4790-4808`
  `migratesAtSyncStep`, `ckpersistent.C:2337-2350`); the message tells the user to join with a blocking
  `AtSync()`. The port report and the 12-02 e-mail to the SpECTRE team name "SpECTRE's boundary exchange" as "the
  pattern [regions] are designed for" and propose that experiment next. E is M: accept a step started by
  `CkStartLB()` or after QD as "joined", or document the change SpECTRE must make (every element
  `usesAtSync = true` and calls `AtSync()` on entering the phase, or manual mode). See K2.
- **C21.** [se] N1 = [local] item 4. "Outside a step, that is after such a reduction and before the next
  `AtSync()`, `migrateMe()` is fully supported" (`manual.rst:3772-3779`); Enzo-E's count reduction before the
  moves is the separating reduction [I]. Tests: amr test lines, #4195 for the during-step case. Regions refuse
  `migrateMe` (R4); zero-copy is unchecked; rescale defers `migrateMe` once armed (C2A-DESIGN 2.8, see C24).
- **C22.** [se] N4. Manual rule: no insertion between `AtSync` and `ResumeFromSync`, `doneInserting()` before
  `AtSync()` (`manual.rst:3758-3779`); tests insert between steps
  (`tests/charm++/load_balancing/meta_lb_test/Makefile:57, 67-69`). SpECTRE omits `doneInserting()` after AMR
  (D13); QD makes that safe in practice [I].
- **C23.** [se] N5. Messages to moving elements are forwarded; no rule. Matters for rescale (messages in flight at
  the rescale point) and for the regions "quiet at the step" rule only if they carry region traffic [I].
- **C24.** [se] N6. C2A-DESIGN 2.8 (Q113): from `RescaleArmed`, `migrateMe` records the destination instead of
  moving; deferred moves are issued in `LBManager::ResumeClients` after the rescale step, and "while a request
  stays postponed, the deferral continues". Enzo-E issues `migrateMe` in the compute phase and reaches its AtSync
  step only after `EnzoSimulation[0]` has counted every arrival (`EnzoMethodBalance.cpp:86-97, 122-134`): the
  arrivals wait for the step and the step waits for the arrivals [I: design read, not run]. L is L-M (no elastic
  Enzo-E user). See K4 and G4.
- **C25.** [se] N7. Q132's refusal list does not mention insertion. At the LB step these programs have none in
  flight [I]; a rescale point reached in QD mode (`-raw`, C2A-DESIGN:385) or under MetaLB has no such guarantee.
  The element-id allocator is restored from PE 0 after a shrink/expand (`cklocation.C:3879-3891`). E: count
  insertions like migrations, or refuse a rescale point while `deferredInsertions` or an insertion message is
  pending. See K6.
- **C26.** [local] item 7. `CkMulticastMgr` derives from `CkDelegateMgr`, not `CkReductionMgr`
  (`rch:src/ck-core/ckmulticast.h:32` [V]), so the rescale point's entries 0 and 1 (open reduction rounds and
  reduction messages, C2A-DESIGN :146-147, found with `isReductionMgr()`) do not see a section reduction in flight
  [V for the class, I for the consequence]. Section spanning trees name PEs, and leanmd rebuilds them only in an
  unpacking pup, so not for a Cell that stays [I]. `doc/internals/section-trees.md` has no rescale text [V].
  Reconciled: [se] said sections + LB is "still outside this matrix"; [local]'s class evidence shows it is not,
  for rescale, and is kept. See K7.
- **C27.** [local] item 12. charades attaches side effects to every packing pup (D9); SpECTRE keys on its own
  phase plus QD because it believes pup cannot tell migration from checkpoint (`Main.hpp:822-831`). See K9, G3.

- **C28.** [namd] Handles between PME pencil elements that never migrate stay valid across every LB step; NAMD
  does nothing with them at a step (N§3a). High on reconverse, where the code is always compiled. See M7.
- **C29.** [namd] See P15 and D21.
- **C30.** [namd] Every NAMD CPU run and GPU-offload run. It depends on `RegisterOM`/`RegisterObj`, the local
  barrier, `QueryBalanceNow`, the migrate callback, and `CentralLB` counting skipped steps
  (`charm:src/ck-ldb/CentralLB.C:148-150, 1187`). No charm test, and none is needed (D23, dropped). See M46-M48.
- **C31.** [namd, I] See P16 and D22.
- **C3, C5, C7, C8, C11 with NAMD.** [namd] C3: two more own balancers, one on HybridBaseLB (the second user
  after ChaNGa's `HierarchOrbLB`); the TreeLB-only end state (Q60) and rescale's "CentralLB only" both meet them.
  C5: 5-6 `CkStartQD` phases inside every balancing step, after the barrier. C7: the longest list of any
  application (N§9); NAMD would use the rescale callback to refuse. C8: the pencils are declared non-migratable,
  so the planned refusal fires; patches are pinned inside NAMD's object manager, which a check on array elements
  does not see [I]. C11: CkLoop is on by default in SMP builds. By Kale's framing none of the L ranks changes.

Reading of the ranking: C1-C11 and C21-C23 are what real programs do; none involves MetaLB, +LBAsync or a
one-sided communication feature. C12-C14 are supported for orthogonality, not for a known user. C15 is where a
rule plus a refusal is the right amount of work until an application appears. C16-C20 and C24-C27 are cells the
applications showed that the draft's matrix does not have. C28-C31 are NAMD's; C28 and C30 are the two where
NAMD is the only evidence, so there it weighs fully.

### 4.2 The matrix

Status today in `rch:`. **supported**; **rule-checked** (the program must follow a documented rule and the runtime
aborts on a violation); **rule-unchecked** (rule, no check); **refused** (abort with a message); **planned
refusal** (decided, not in code); **plan** (supported in a planned turn); **by mechanism** (expected to work from
the design, no test); **refusal proposed** (recommended by this analysis or by [namd], not decided); **not
considered**; **—** (not examined by any report). The number is the note below. Rows
are LB modes and rescale, plus two rows for the AtSync variants the applications showed (C18, C19) and one row
for NAMD's balancing of objects that are not array elements (C30). Notes M43-M45 and P10-P14 exist only in the
guidelines draft (post-API columns); the numbers are not reused here.

| | MetaLB | +LBAsync | rescale | regions | send/post API | CkChannel | pers. channels | disk ckpt | mem ckpt | GPU pup | timer LB | sections | insertion |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **blocking AtSync** | supported M1 | supported M2 | plan (turn 1) M3 | rule-checked M4 | rule-unchecked M5 | supported M6 | by mechanism M7 | supported M8 | supported M9 | supported M10 | refused M11 | outside matrix M12 | rule-unchecked M13 |
| **MetaLB** | | GPU yes; wall no M14 | planned refusal M15 | rule-checked M16 | rule-unchecked M17 | by mechanism M18 | by mechanism M7 | by mechanism M19 | supported M20 | by mechanism M21 | not considered M22 | — | — |
| **+LBAsync** | | | planned refusal M23 | refused M24 | rule-unchecked M25 | supported M26 | by mechanism M7 | supported M27 | not considered M28 | supported M29 | not considered M22 | — | — |
| **rescale** | | | | planned refusal M30 | plan (hold) M31 | planned refusal M32 | refusal proposed M33 | not considered M34 | planned refusal M35 | not considered M36 | planned refusal M37 | not considered M38 | not considered M39 |
| **AtSync by 1 element** | — | — | open M3 | refused M40 | rule via QD M41 | — | — | — | — | — | — | — | — |
| **AtSync, not stopped** | — | — | — | refused M42 | rule-unchecked M42 | — | — | — | — | — | — | — | — |
| **LB by object manager** | not considered M46 | not considered M47 | refusal proposed M48 | — | — | — | NAMD relies; no test M7 | — | — | — | — | — | — |

Notes (status, evidence, tests; "CI" = runs in a CI job; "not in CI" = exists, no job runs it):

- **M1** blocking AtSync x MetaLB: `manual.rst:3539-3566`. Tests: meta_lb_test Mk:42-72, async_arrival
  Mk:117-120 (CI).
- **M2** x +LBAsync: a blocking `AtSync()` under `+LBAsync` joins and waits (`manual.rst:3695-3709`). Tests:
  lbsweep Mk:168 [V], async_arrival Mk:84-89 (CI). TreeLB refuses asynchronous arrivals late
  (`TreeLB.C:524-530`, R2).
- **M3** x rescale: turn 1, not in code. Only `set_avail_vector` evacuation exists (lbsweep `-leave`, CI). Turn 1
  must state which elements must have joined: with SpECTRE's pattern only one element joins; if the rescale point
  needs every element stopped by AtSync, SpECTRE is refused; if QD suffices (C2A-DESIGN's `-raw` mode,
  `C2A-DESIGN.md:385`), SpECTRE fits as it is [I]. The turn-1 supported set excludes TreeLB (Q132
  "non-CentralLB" refused); Enzo-E links `-balancer TreeLB` and SpECTRE without `+balancer` gets the `rch:` default
  TreeLB (`LBManager.C:256`), so both hit the refusal on their first request unless its message names a
  replacement (K3).
- **M4** x regions: rule-checked (#4437). An owner or origin migrates only at a step joined with blocking AtSync,
  quiet; a transfer in flight aborts (`ckpersistent.C:2193, 2402`); owners with outside origins need a step
  resumed together, else abort (`:2358, :2392`). Regions raise no migration hold
  (`doc/internals/persistent-family.md:614` [V]); the draft's "holds" are #4448, not merged. Tests: persistent
  Mk:165-199, 239-264 (CI), including expected aborts. Holds only when every bound element calls `AtSync()`; see
  M40.
- **M5** x send/post API: rule: no zero-copy transfer pending when an element migrates; barrier after
  `ResumeFromSync` ("no support for migration of chares that have pending RDMA transfer requests",
  `manual.rst:6271, 6517`; "sends only after all elements completed migration ... a reduction after
  ResumeFromSync", `:6534-6543` [V]). Nothing in `ckrdma.C` enforces it [V]. The draft's "holds, Q57" are PR B, not
  merged. Tests: zerocopy examples (CI through `make -C examples/charm++ test`), atsync_reduction `-z` Mk:24-27
  (CI).
- **M6** x CkChannel: holds (`cklocrec.h:59-76`, `doc/internals/ckchannel.md:340-404`, `ckdevicechannel.C:2171`);
  with TreeLB or HybridBaseLB a dropped move under `+gpupool` aborts (`BaseLB.h:199-206`, R3). Tests: migmanifest
  `-chan 1` Mk:84-86 (not in CI).
- **M7** x persistent channels: by mechanism [I]. A handle names a destination PE, not an object, and Converse
  takes no part in an LB step, so the LB mode (blocking, MetaLB, +LBAsync) makes no difference. A message for an
  element that has migrated away from the handle's PE is forwarded (correct, one more hop); nothing destroys or
  re-points a handle. NAMD [namd] is the only user, and it is in the object-manager row: handles between PME
  pencil elements with `setMigratable(false)`, created at the first PME step, never destroyed, alive across every
  LB step (`src/ComputePme.C:4739-4891`; N§3a), in every multi-node CPU PME pencil run on reconverse. It never
  needs the forwarding case. Rule for the manual, unchecked: create a handle to the PE of an object that does not
  migrate, or destroy and re-create it after the object moves. Tests: none with an LB step (commbench and the
  converse pingpongs use channels without LB). L: H for NAMD on reconverse, L elsewhere; O: H.
- **M8** x disk ckpt: the write waits for the step (`ckcheckpoint.C:327-345`). Tests: ckpt_restart,
  jacobi3d-coro, restart_manual_lb, AMPI (CI).
- **M9** x mem ckpt: supported, with a refusal: rollback is refused if elements migrated since the checkpoint
  (`ckmemcheckpoint.C:1377-1379`, R13). Test: memckpt_rollback Mk:20, 25-46 (syncft CI job).
- **M10** x GPU pup: `manual.rst:10879-10900`. Tests: gpumigrate Mk:41, migmanifest Mk:80-89 (not in CI).
- **M11** x timer LB: refused with a terse message (`cklocation.C:2144-2145`, R1). No test.
- **M12** x sections: [base] left sections outside the matrix (`doc/internals/section-trees.md`). Users: leanmd
  (refreshes in pup), SpECTRE (never refreshes), ChaNGa `PUSH_GRAVITY` (off). See C16, D12.
- **M13** x insertion: manual rule, no check: no `migrateMe` and no insertion between `AtSync` and
  `ResumeFromSync` (`manual.rst:3755-3787`); `doneInserting()` before `AtSync()` (`:3758-3779`). A disk checkpoint
  with insertions in progress is refused (`cklocation.C:3889`, R16). Tests insert between steps (meta_lb_test
  Makefile:57, 67-69).
- **M14** MetaLB x +LBAsync: the GPU trigger is supported by design (`doc/internals/async-lb.md:255-313`), but the
  only test (async_arrival Mk:113-116) starts no step without a GPU. Wall-time MetaLB + +LBAsync: not considered.
- **M15** MetaLB x rescale: planned refusal at the request (Q132), lifted in turn 3. C2A-DESIGN 2.5: MetaLB's
  statistics reduction at the rescale point is "not examined".
- **M16** MetaLB x regions: steps MetaLB starts carry the resume-together bit (`persistent-family.md:770-772`).
  The element must be quiet at every AtSync, since it cannot tell which one migrates [I]. Test: persistent Mk:192
  [V] (CI). The bound-element abort paths are "not tested under MetaBalancer" (`persistent-family.md:585-587`, D5).
- **M17** MetaLB x send/post API: not considered; unchecked. Following the barrier rule costs one reduction per
  iteration [I]; quinoa's every-step cadence would make that expensive [I]. Tests: none.
- **M18** MetaLB x CkChannel: holds do not depend on what started the step [I]. Tests: none.
- **M19** MetaLB x disk ckpt: elements stopped by MetaLB are counted (`async-lb.md:487-499`); no disk test under
  MetaLB. L is M (quinoa, C17).
- **M20** MetaLB x mem ckpt: memckpt_rollback `-meta` Mk:21-22 (syncft CI).
- **M21** MetaLB x GPU pup: `+MetaLB` measures the pup's device bytes (`manual.rst:10840`). Tests: none.
- **M22** timer LB x MetaLB, +LBAsync, regions, zero-copy: not considered. `periodic_lb_broadcast_test` is not in
  CI. NAMD is not a timer-LB user: its `LBSetPeriod(1.0e-5)` calls are compiled out on current Charm++ [namd].
- **M23** +LBAsync x rescale: planned refusal (Q132), lifted in turn 4.
- **M24** +LBAsync x regions: refused at the first migration of such an element (`ckpersistent.C:2346-2351`); the
  message names `+LBAsync` and the remedy. Also `AtSync(0)`/`AtSyncStart(0)`. Test: region_errors atsync_async
  Mk:264 (CI) covers `AtSyncStart(0)`; the `+LBAsync` flag itself has none. Lifted by M2b.
- **M25** +LBAsync x send/post API: not considered; unchecked; **the rule cannot be followed** (no stop, no
  barrier). The posted buffer can be freed by the destructor or the unpacking pup while the get is in flight
  (`manual.rst:6538-6540`). Tests: none. Summary item 3; K1.
- **M26** +LBAsync x CkChannel: holds; `nocopydevice` sends in flight are not held (`async-lb.md:516-519`). Tests:
  migmanifest `-dropmove -chan 1` Mk:94-95 (not in CI).
- **M27** +LBAsync x disk ckpt: the checkpoint waits for the step (`manual.rst:3742-3753`). Test: ckpt_async
  Mk:25-34 (CI).
- **M28** +LBAsync x mem ckpt: not considered; campi refuses it (`campi.C:491`).
- **M29** +LBAsync x GPU pup: supported with a caveat: under `+gpupool` a move whose staging memory was taken
  aborts (`manual.rst:10846-10851`). Tests: migmanifest `-dropmove` Mk:93 (not in CI).
- **M30** rescale x regions (all rescale cells are plans; nothing in `rch:`, no `+rescalable` anywhere [V]):
  planned refusal "tear down first" (decision 12-08 20:3x; Q132 moves it to the request). Later: rewrite every
  origin's access.
- **M31** rescale x send/post API: planned fallback, not refusal: a transfer in flight is a migration hold and
  postpones the rescale point for one transfer (C2A-DESIGN 2.5 entry 3, test `-hold`), but only after PR B;
  before PR B the rescale point cannot see zero-copy transfers (reconverse `rescale.md`, "Sends the counts do not
  cover").
- **M32** rescale x CkChannel: planned refusal (Q132; C2A-DESIGN 3.2 table).
- **M33** rescale x persistent channels: refusal proposed, not decided. reconverse does not count
  persistent-channel sends at the rescale point (`contrib/reconverse/doc/internals/rescale.md:40-42` [V]: once the
  membership changes, such a send in flight would be lost) and `refusal()` does not list them (`:196-205` [V]).
  NAMD [namd] never destroys its handles, and they name PEs fixed at startup, so after a renumbering each handle
  would name a wrong or removed PE. Proposed: refuse a rescale while any persistent handle exists, with a message
  that names `CmiDestroyAllPersistent`. The report rates a NAMD rescale unlikely soon (NAMD would have to rebuild
  PME). See K5.
- **M34** rescale x disk ckpt: independent; restart on another PE count exists. Applications may refuse a
  different PE count themselves (SpECTRE `Main.hpp:637-661`), the same state a rescale would bypass. mem ckpt: see
  M35.
- **M35** rescale x mem ckpt: planned refusal of `CMK_MEM_CHECKPOINT` builds (Q132, "not examined").
- **M36** rescale x GPU pup: no decision: "GPU newcomer not in the first deliverable" (C2A-DESIGN 3.6, R20/R21),
  but no refusal for GPU builds is listed. See K5.
- **M37** rescale x timer LB: `+LBPeriod` is one of Q132's planned refusals.
- **M38** rescale x sections: see C26 and K7.
- **M39** rescale x insertion: see C25 and K6.
- **M40** AtSync started by one element (SpECTRE, C19) x regions: an element that owns regions or holds
  attachments migrates only at a step that it and every element bound to it joined with a blocking `AtSync()`
  (`cklocation.C:4790-4808`, `ckpersistent.C:2337-2350`; R5). A SpECTRE element never joins, so the first
  LoadBalancing phase after it creates a region aborts.
- **M41** AtSync started by one element x send/post API: such an element can follow the zero-copy rule only
  through program-level QD ([local] item 3).
- **M42** AtSync without stopping (quinoa `-n`, C18): behaves as under +LBAsync for every cell that assumes
  stopped elements; the regions "quiet" rule would abort; the zero-copy rule cannot be followed.
- **M46** object-manager LB (NAMD, C30) x MetaLB: not considered, no check, no user. MetaLB samples load and pup
  size in `CkMigratable::AtSync` (`charm:src/ck-core/cklocation.C:1815-1850` [A]); NAMD's objects are not
  `CkMigratable`, so `+MetaLB` would get no samples from them [I]. NAMD also cannot reach its barrier every step:
  each barrier suspends all threads and costs a broadcast, a reduction and a QD (N§1e). Proposed: a startup
  message when `+MetaLB` is set and a barrier client other than `CkLocMgr` registers (K17). L: L; E: easy; O: L.
- **M47** object-manager LB x +LBAsync: not considered, no check, no user. NAMD's step deletes and re-creates
  computes and rewrites a `ComputeMap` shared by the process, assuming that nothing runs; its barrier check
  assumes every object stopped at the same step (N§1d). How `+LBAsync` in `rch:` treats a barrier client that is
  not `CkLocMgr` was not read (the report's charm tree had no `+LBAsync`); if such a client resumes before the
  strategy returns, NAMD's migration would use the old map [I]. Proposed: refuse `+LBAsync` when such a client
  registers (K17). L: L; E: easy; O: L.
- **M48** object-manager LB x rescale: refusal proposed. The rescale design evacuates array elements. NAMD's
  patches, PME and device tables are placed at startup and only NAMD can move them (N§9). Turn 1 would refuse
  NAMD anyway when PME pencils exist (C8). Proposed: refuse a rescale when an object manager other than `CkLocMgr`
  has registered objects, unless the application registered the rescale callback of C7 (K17). L: L; E: easy;
  O: L-M (the report: NAMD developers know that startup fixes placement).

Cells among the features themselves (not in the draft's table, listed for G7):

| Pair | Status | Test |
|---|---|---|
| regions x device memory | refused P1 | Mk:231 (CI) |
| regions x disk ckpt | rule-checked P2 | Mk:209-218 (CI) |
| regions x mem ckpt | not considered | none |
| regions x migrateMe | refused P3 | Mk:262-263 (CI) |
| regions x subtree/Hybrid | refused P4 | Mk:194 (CI) |
| CkChannel x disk ckpt | rule-unchecked P5 | none |
| GPU pup x disk ckpt | supported P6 | none found |
| send/post x disk ckpt | not considered P7 | ckdyn only |
| timer LB x AtSync | refused P8 | none |
| timer LB x others | not considered | none (not in CI) |
| mem ckpt x LB since ckpt | refused P9 | syncft CI |
| pers. channels x CkLoop | ordinary send, silent P15 | none |
| own balancer x `+balancer` | not considered P16 | none |

- **P1** `ckpersistent.C:1791`: "device regions come with phase 6; use CkChannel". Test persistent Mk:231.
- **P2** restored handles abort on use; set up again (`ckpersistent.C:1183, 1199, 1329`; `manual.rst:11528`
  section). Test region_ckpt Mk:209-218.
- **P3** regions x `migrateMe` / `ckMigrate`: `ckpersistent.C:2346-2351`.
- **P4** regions x TreeLB subtree step or HybridBaseLB: refused unless `+LBSyncResume` (`ckpersistent.C:2358-2366`).
- **P5** `manual.rst:11173-11174`; `ckchannel.md:616-619`: a restored endpoint is "unlikely to name a buffer of the
  new run". See K10.
- **P6** device pointers come back null and the chare rebuilds (`manual.rst:10896-10898`).
- **P7** general rule: checkpoint when no message is in flight. Only ckdyn tests it, in sequential phases.
- **P8** `cklocation.C:2144-2145` (R1).
- **P9** `ckmemcheckpoint.C:1377-1389`; test memckpt_rollback `testrestriction` (syncft CI).
- **P15** [namd] reconverse keeps the send-slot table per PE, and `CmiPersistentHandleSend` sends an ordinary
  message when the handle is not in the calling PE's table (`reconverse:src/persist-comm.cpp:162-171, 644-660`
  [A]). NAMD's CkLoop helper PEs meet this with default settings. The message is delivered; the channel is not
  used and nothing is printed. On classic gni or verbs with the `persistent` option the outcome is unknown [I].
  D21.
- **P16** [namd, I] An application that creates its own balancer group (NAMD) run with `+balancer X`: both
  register and run in turn (`LBManager.C:1086-1104` [V]). D22, K18.

### 4.3 What the test map says [base, A]

- Pairs with a CI test: blocking AtSync with MetaLB, +LBAsync, `set_avail_vector`, regions, send API, post API
  (examples), disk ckpt, mem ckpt; MetaLB x regions; MetaLB x mem ckpt; +LBAsync x disk ckpt; regions x disk ckpt;
  +LBAsync x regions (expected abort, `AtSyncStart(0)` form).
- Pairs with a test that CI does not execute: everything with CkChannel or GPU pup.
- Pairs with no test at all: MetaLB or +LBAsync x send/post API; MetaLB x CkChannel; MetaLB x GPU pup; MetaLB x
  disk ckpt; regions x mem ckpt; CkChannel x checkpoint; anything x persistent channels; anything x `+LBPeriod`;
  an LB step started by one element that moves non-AtSync elements (C19); unsplit AtSync called again before
  resume (C18; not looked for on the charm side).
- The expected-abort pattern G8 asks for already exists and is cheap: the `expect_abort` macros in
  `tests/charm++/persistent/Makefile:128-153` (about 60 uses), `tests/charm++/ckdyn/Makefile:47`,
  `tests/charm++/arraymap_insert_abort/Makefile:20`, `tests/ampi/memckpt/Makefile:32`,
  `examples/charm++/cuda/gpudirect/chantest/Makefile:86`, and lbsweep's refusal line (Mk:221-228) [V].
- None of the miniApps or other local applications runs in a charm CI job.
- [namd] The two features only NAMD uses have no charm test in the form NAMD uses them: persistent channels in a
  program that also runs LB steps, and an object manager with its own barrier client. In `rch:` at 68462b34d7,
  `RegisterOM`, `AddLocalBarrierClient` and `AtLocalBarrier` are called only by `CkLocMgr` (`cklocation.C:2138,
  2450, 5902`; grep over `src`, `tests`, `examples`, `benchmarks` [V]). D23 (dropped: Kale, 2026-12-11, charm
  needs no test of NAMD's object manager).

### 4.4 Turn orders

- **Rescale** (draft G5 example; PORT-PLAN last section): the order 1 blocking AtSync, 2 iteration consensus,
  3 through MetaLB, 4 with +LBAsync agrees with the evidence: turn 1 covers every application read, and none uses
  MetaLB or +LBAsync. Additions: (a) before turn 2, the application-side rule for state sized by the PE count (C7)
  and the non-migratable refusal (C8), because both real applications meet them in turn 1; (b) turn 1's supported
  set should say "CentralLB-derived balancers, including an application's own", since ChaNGa, paratreet2 and
  barnesHut bring their own, and HybridBaseLB (`HierarchOrbLB`) is on the refused side; (c) turn 1 states whether
  elements that do not call AtSync (SpECTRE, C19) are evacuated, and which elements must have joined (M3); (d) the
  non-CentralLB refusal names a replacement (`+balancer GreedyRefineCentralLB` or the application's CentralLB
  choice), since Enzo-E and SpECTRE default to TreeLB; (e) the `migrateMe` deferral gets a bound (C24) and
  insertion gets a decision (C25) before an AMR code is offered rescale; (f) [namd] turn 1 refuses a run with
  live persistent handles (M33) and decides the object-manager case (M48), both by one check each.
- **Regions**: in code the order is M2a at blocking AtSync steps (done, #4437), step holds (#4448), M2b any-time
  migration and +LBAsync (branch `persistent-m2b`), then rescale (rewrite origins' access), then device regions
  ("phase 6"). This is consistent with G5. MetaLB is already inside M2a's supported set. The SpECTRE experiment
  needs C20 decided before it starts.
- **Post and send API**: turn 1 is PR B (a pending get holds the migration); that single mechanism also gives
  +LBAsync, MetaLB and the rescale postponement (C2A-DESIGN 3.5: `noteMigrationHold` "is the one place that sees
  every hold"). Until PR B merges, the +LBAsync cell needs a refusal or at least a startup warning (K1).
- **CkChannel**: holds exist; the remaining turns are checkpoint (refusal on restored use, K10) and rescale
  (refused in turn 1).

---

## 5. Refusals

### 5.1 Refusals and checked rules in `rch:` today [base, V unless marked]

"Names both?" = the message names both features and a remedy.

| # | Combination | Names both? | Test |
|---|---|---|---|
| R1 | usesAtSync + `+LBPeriod` | no | none |
| R2 | TreeLB + async arrival | yes | none found |
| R3 | TreeLB/Hybrid + drop move | yes | none found |
| R4 | regions + migrateMe etc. | yes | Mk:262-264 |
| R5 | regions + unjoined bound | yes | Mk:254-256 |
| R6 | regions + no joint resume | yes | Mk:194, 259-260 |
| R7 | regions + not quiet | yes | Mk:242-245 |
| R8 | regions + inflight xfer | yes | test-inflight only |
| R9 | regions owner destroyed | yes | Mk:246-249 |
| R10 | regions restored, used | yes | Mk:210-215 |
| R11 | regions + device memory | yes | Mk:231 |
| R12 | regions, nodegroup origin | yes | Mk:207 |
| R13 | mem rollback + migration | yes | Mk:25-46; ampi Mk:46 |
| R14 | campi + async, mem ckpt | yes | none found |
| R15 | CkDyn sections, zero-copy | yes | ckdyn Mk:66-70 |
| R16 | disk ckpt + insertions | yes [A] | none found |
| R17 | CkChannel misuse | yes | chantest (no CI) |
| R18 | set_avail_vector short | yes | lbsweep Mk:221-228 |
| R19 | reconverse rescale opts | yes [A] | rescale_noop |
| R20 | set_avail_vector off PE 0 | — | #4449 (at tip) |

- **R1** `src/ck-core/cklocation.C:2144-2145`: "You must use AtSync or Periodic LB separately!" Fires at element
  construction; names neither option nor the remedy. ChaNGa's `testonestar/run.sh:8` hits it. K8.
- **R2** `src/ck-ldb/TreeLB.C:524-530`. TreeLB (the default balancer) + asynchronous arrival (`AtSync(0)`,
  `AtSyncStart(0)`, AMPI async); fires when the first one lands, in the middle of a step. K11.
- **R3** `src/ck-ldb/BaseLB.h:199-206`. TreeLB / HybridBaseLB + a move dropped during the step (element destroyed,
  `migrateMe`, `+gpupool` staging).
- **R4** `src/ck-core/ckpersistent.C:2346-2351`. Regions + `migrateMe`, `ckMigrate`, `AtSync(0)`, `AtSyncStart(0)`,
  `+LBAsync`. The test covers all but the `+LBAsync` flag. K12.
- **R5** `ckpersistent.C:2337-2344` (with `cklocation.C:4790-4808` `migratesAtSyncStep`). Regions + a bound
  element that did not join with blocking AtSync. This is what SpECTRE's pattern hits (M40).
- **R6** `ckpersistent.C:2358-2366, 2392-2397`. Regions owner with outside origins + a step not resumed together
  (TreeLB subtree step, HybridBaseLB); the message names `+LBSyncResume`.
- **R7** `ckpersistent.C:2193-2197`. Regions + AtSync step while not quiet (destroy in progress, round partly
  filled, action pending).
- **R8** `ckpersistent.C:2402-2406`. Regions origin + AtSync step with a transfer in flight. Test `test-inflight`
  is not part of `test` (Mk:283-286 [A]), so CI does not check it (D4).
- **R9** `ckpersistent.C:727-731, 2466-2471`. Regions owner + destroy or delete between arrival and
  `ResumeFromSync`.
- **R10** `ckpersistent.C:1183, 1199, 1329`. Regions, counters, targets restored from a disk checkpoint, then used;
  message says "set it up again".
- **R11** `ckpersistent.C:1791`; message says "use CkChannel".
- **R12** `ckpersistent.C:1211`.
- **R13** `src/ck-core/ckmemcheckpoint.C:1377-1389`. Mem ckpt rollback + migration, insertion or deletion since
  the checkpoint. Tests memckpt_rollback Mk:25-46; tests/ampi/memckpt Mk:46.
- **R14** `src/libs/ck-libs/ampi/campi.C:489-499`. campi + `ampi_load_balance=async`, in-memory checkpoint,
  rollback, message logging, two actions in one `AMPI_Migrate`.
- **R15** `src/ck-core/ckdyn.C:708, 2827, 2660, 1723`. CkDyn: zero-copy slot in a section or broadcast message;
  section callback at checkpoint; stale section id after restart.
- **R16** `cklocation.C:3889`. Disk checkpoint + array with insertions in progress [A for the full text].
- **R17** `src/ck-core/ckdevicechannel.C:286, 1835, 2161`. CkChannel put across hosts without usable RDMA; second
  sender; put after destroy. Test chantest `test-abort` (not in CI).
- **R18** `src/ck-ldb/LBManager.C:1020`. `set_avail_vector` with fewer entries than PEs.
- **R19** `contrib/reconverse/doc/internals/rescale.md:196-213`. Reconverse rescale + `+ipc`, shared-memory pool,
  `+randomized_msgq`, `+partitions`, LCW backend, user-level thread at the rescale point [A: not read in the
  .cpp]. Test reconverse `tests/rescale_noop` (per that note).
- **R20** #4449, at the `origin/recharm` tip 7b86253ec0 but not in the worktree read: `set_avail_vector` called
  off PE 0 aborts ("Decisions in force" Q127). Not read.

Refusals inside applications (not runtime refusals; they show what the programs protect themselves against):

- charades: `--aggregation=1` (htram) with LB aborts "htram routes events by their chare's home PE"
  (`simcore/aggregation.C:372-375`); the fast path is turned off under LB with the reason printed
  (`simcore/fastpath.C:100-102`).
- SpECTRE: restart on a different node or PE count aborts in `Main::pup` (`Main.hpp:637-661`); the LB phase with
  `DgElementCollection` aborts (`DistributedObject.hpp:698-703`).
- Enzo-E: a warning when PEs exceed root blocks at restart (`parameters_Config.cpp:686-691`).
- NAMD [namd]: an `ldBalancer` value other than `none` or `hybrid` is a fatal error
  (`src/SimParameters.C:4445-4451`); a barrier at which the patch, compute or controller counts do not match is a
  `NAMD_bug` (`src/LdbCoordinator.C:672-680`); GPU-resident dynamics has no call to the balancer.

Fallbacks that exist (G4 kind, not refusals): CkChannel migration holds (`cklocrec.h:59-76`); disk checkpoint waits
for a step in flight and for deferred migrations, with a message after ten seconds (`ckcheckpoint.C:327-345`,
`async-lb.md:487-499`); `+gpupool` arrival waits, admitted after 120 s with a warning
(`manual.rst:10852-10854`).

Rules stated only in the manual, with no check: no migration with a zero-copy transfer pending (`:6271, :6517`);
post API barrier after `ResumeFromSync` (`:6534-6543`); CkChannel not restored from a checkpoint (`:11173`); no
`migrateMe` and no insertion between `AtSync` and `ResumeFromSync` (`:3755-3787`); `doneInserting()` before
`AtSync()` (`:3758-3770`); any-time migration unsupported with `CMK_GLOBAL_LOCATION_UPDATE` (`:4140-4147`); a
group or chare origin must not use targets during a step (`:11528` section).

### 5.2 Missing refusals: the candidate work, ranked

Ranked by L, E, O as in 4.1, with silent failure breaking ties upward. Order: [base] ranks 1-10 kept in their
relative order, with [se]'s three insertions placed where [se] put them (N3 at 2, N6 after the Q132 refusals, N7
after rescale x persistent channels) and [local]'s three candidates placed by their L/E/O. K17 and K18 are
[namd], appended. NAMD uses none of regions, the send or post API, CkChannel, MetaLB, +LBAsync, timer LB or
Charm++ checkpoints, so K1-K4 and K6-K16 keep their ranks; K5's ratings change and its rank is kept.

| Rank | Candidate | L | E | O |
|---|---|---|---|---|
| K1 | send/post API, +LBAsync | L | M | H |
| K2 | regions, unjoined step | M | M | H |
| K3 | Q132 rescale refusals | H | easy | H |
| K4 | bound migrateMe deferral | L-M | M | M |
| K5 | rescale x pers. ch., GPU | L | easy | L-M |
| K6 | rescale x insertion | M | M | H |
| K7 | rescale x sections | M | easy | M |
| K8 | `+LBPeriod` message, test | M | very easy | M |
| K9 | pup side-effect rule | M | docs | M |
| K10 | CkChannel restored: abort | L | easy | M |
| K11 | TreeLB + async: at start | M | easy | M |
| K12 | regions +LBAsync: warn | L | very easy | M |
| K13 | send/post + MetaLB: docs | L | very easy | M |
| K14 | unstopped AtSync: docs | L | manual text | M |
| K15 | decide 3 opt-in cells | L | unknown | L |
| K16 | `+LBPeriod`: one refusal | L | easy | L |
| K17 | object-manager LB: 3 cells | L | easy | L |
| K18 | `+balancer` + own LB: warn | L | easy | M |

- **K1** Send/post API under `+LBAsync` (and `AtSync(0)`): until PR B merges, abort (or at least warn once on PE 0)
  when an element that has a posted buffer or a pending zero-copy get is ordered to migrate outside a blocking
  step; PR B's hold then replaces the abort. The only cell where the present outcome can be silent corruption; the
  rule cannot be followed under +LBAsync (M25). E: the pending-operation bookkeeping is PR B's own 28 lines in
  `init.C`; if PR B is days away, a manual sentence "not supported under +LBAsync until ..." is the fallback. No
  user in any application read; it keeps rank 1 on the silent-failure tie-break.
- **K2** Regions under an LB step the elements did not join with AtSync (C20): decide whether a step started by
  `CkStartLB()`, or one whose elements are quiet by QD, counts as joined; if not, put in the manual and in the
  abort message what an application like SpECTRE changes (every element `usesAtSync = true` and calls `AtSync()`
  on entering the LB phase, or manual mode). L is M because it is the next experiment proposed to SpECTRE. The
  abort is loud, so it ranks below K1, but it is the only regions cell with a named application.
- **K3** The eight rescale refusals of Q132 at the request (regions or targets live, device channels, `+MetaLB`,
  `+LBAsync`, `+LBPeriod`, non-CentralLB, `CMK_MEM_CHECKPOINT`, no `+rescalable`), each with an expected-abort
  line. Already decided; none is in code, and C2a-3 should carry the tests (C2A-DESIGN section 5 lists only six
  refusal lines; the regions-live and device-channels lines are missing there). L for "non-CentralLB" rises: Enzo-E
  and SpECTRE run TreeLB by default; the message must name a CentralLB replacement.
- **K4** Bound the rescale `migrateMe` deferral (C24): a deferred `migrateMe` must not wait for an AtSync the
  program reaches only after the move. Either refuse a rescale request while an application-issued migration is
  deferred and no step is pending, or warn after a timeout and carry out the move. The clearest example for the
  G4 sentence "the bound must not depend on a later action of the program".
- **K5** Rescale x persistent channels, and rescale on GPU builds: decide and refuse. Neither is in Q132's list.
  reconverse does not count persistent-channel sends at the rescale point and does not refuse them (M33); "GPU
  newcomer" is out of the first deliverable with no refusal named (M36). "Not yet considered: treated as refused"
  (G1) needs an actual check, otherwise a rescale with live persistent handles or device state proceeds. E: in
  reconverse `refusal()`, any live `PersistentHandle`; in charm, a GPU build or `hapi` initialized. [namd] NAMD
  is the only user of channels; it never destroys handles and they name PEs fixed at startup, so the decision is
  to refuse while any handle exists, naming `CmiDestroyAllPersistent` (M33). The report rates a NAMD rescale
  unlikely soon, so L falls from L-M to L and O from M to L-M; E stays easy. NAMD's device-to-PE tables are fixed
  at startup (N§8), which supports refusing GPU builds as well.
- **K6** Rescale x insertion and deletion (C25): decide (count insertions at the rescale point as migrations are
  counted, or refuse while any is pending). Two AMR codes, neither elastic today.
- **K7** Rescale x CkMulticast sections (C26): decide, and refuse until decided. E: easy to refuse when any section
  has been delegated to a `CkMulticastMgr`.
- **K8** `+LBPeriod` with `usesAtSync` (R1): rewrite the message to name `+LBPeriod` and AtSync mode and say what to
  do (remove `+LBPeriod`, or do not set `usesAtSync`); move the check to startup if possible; add one
  expected-abort line. ChaNGa's `testonestar/run.sh:8` is the only user found in all applications read.
- **K9** Document `isMigration()`/`isCheckpoint()` at the pup side-effect rule (C27): "a pup that changes state
  outside the element tests `p.isMigration()` or `p.isCheckpoint()`". Documentation only; see G3.
- **K10** CkChannel restored from a disk checkpoint: abort on use, as regions do (`RestoredFromCheckpoint` flag).
  Today a restored endpoint is "unlikely" to name a live buffer (P5): a probabilistic rule. E: a flag set in pup
  when `p.isCheckpoint()`/restart, checked in `checkLive`.
- **K11** TreeLB with `+LBAsync` or with AMPI async migration: refuse at startup, not at the first asynchronous
  arrival (R2); same for HybridBaseLB-derived balancers. TreeLB is the default balancer, so `+LBAsync` with an AMPI
  async rank and no `+balancer` aborts mid-step; ChaNGa's `HierarchOrbLB` is a HybridBaseLB. The per-element
  `AtSync(0)` form can only be caught at the join. NAMD's `NamdHybridLB` is a third HybridBaseLB balancer [namd].
- **K12** Regions under `+LBAsync`: startup warning plus an expected-abort test for the flag path (R4, M24). The
  abort exists but fires at the first ordered move.
- **K13** Send/post API under MetaLB: state the rule and its cost in the manual (barrier every iteration, or wait
  for PR B). No check is possible before PR B; the manual does not mention this "rule-unchecked" cell (M17). If
  programs that quiesce before AtSync (pattern 3) adopted zero-copy, the blocking-AtSync rule would usually hold
  by construction; under MetaLB they would need the per-iteration barrier [I].
- **K14** AtSync without stopping (quinoa `-n`, C18): one manual sentence that such a program is treated as
  +LBAsync for regions, zero-copy and rescale.
- **K15** Decide (supported, or refuse) the "not considered" cells between opt-in features with no user:
  wall-time MetaLB with `+LBAsync`; mem ckpt with `+LBAsync`; regions with mem ckpt.
- **K16** `+LBPeriod` with MetaLB, +LBAsync, regions, zero-copy: one refusal for all, if timer LB is kept at all.
  No timer-LB test runs in CI; no application uses it deliberately (NAMD included [namd]).
- **K17** [namd] Object-manager LB (NAMD) with `+MetaLB`, `+LBAsync` or rescale (M46-M48). One test, "a barrier
  client or object manager other than `CkLocMgr` is registered", gives a startup message for the first two and a
  refusal at the rescale request. Nobody meets these cells today, so it ranks low on L; it is listed because one
  check covers three cells that have none.
- **K18** [namd] `+balancer X` with a balancer group the application creates itself (P16, D22): print a warning
  at the second registration that the two will run in turn.

---

## 6. Defects found

Priority is by Kale's criteria: L = likelihood in real programs, E = ease of fixing, O = how strongly users
expect the combination to work. Where no source report ranked a criterion, the rank is marked [I].

1. **D1. charm examples, `examples/charm++/leanmd` and `leanmd-coro`** (`Cell.C:33,66`, `Compute.C:20,24`,
   `defs.h:20`): set `usesAtSync = true` and never call `AtSync()`; `DEFAULT_LDB_PERIOD` is unused. The standard
   LB mini-application does not balance on `rch:`. The SC25W comparison used LeanMD with `DEFAULT_LDB_PERIOD 20`.
   Fix: port from the miniApps leanmd, which calls AtSync (`leanmd.ci:131-135, 194-198`), uses
   `DEFAULT_LDB_PERIOD` (`defs.h:30`) and is tested with two balancers (`Makefile:43-44`). L: H (as a
   demonstration); E: easy; O: H. **Priority: high.**
2. **D2. ChaNGa, `testonestar/run.sh:8`**: passes `+LBPeriod 0.01` to an AtSync program, which aborts with the
   terse R1 message (`cklocation.C:2144-2145`). The script fix is ChaNGa's; the message and test are ours (K8).
   L: M; E: very easy; O: M. **Priority: medium.**
3. **D3. charm CI, `.github/workflows/reconverse-cuda.yaml:3-9`** ("Build-only"): no CI job executes any GPU test,
   so gpumigrate, migmanifest (`-chan`, `-dropmove`) and lbsweep's GPU-only lines never run. Not fixable by a PR
   without a GPU runner; record in the matrix and in G8. L: H for GPU cells [I]; E: hard (infrastructure) [I];
   O: H [I]. **Priority: medium (record now; runner later).**
4. **D4. charm tests, `tests/charm++/persistent` Makefile `test-inflight`** (Mk:283-286 [A]): not part of `test`,
   so refusal R8 (`ckpersistent.C:2402-2406`) is not checked in CI. L: L [I]; E: very easy [I]; O: M [I].
   **Priority: low-medium.**
5. **D5. charm regions, `doc/internals/persistent-family.md:585-587`**: the bound-element abort paths are
   untested under MetaLB. L: L [I]; E: easy [I]; O: M [I]. **Priority: low.**
6. **D6. charm tests, no test of an LB step started by one AtSync element that moves elements of another array
   with `usesAtSync = false`** (C19; mechanism `cksyncbarrier.C:166-187, 218-224`; nearest test `objid_bound
   -lb`). SpECTRE depends on it. L: M; E: easy; O: H. **Priority: high.**
7. **D7. kripke (miniApps), `src/Makefile:52`**: the test passes no `--lbiter`, so load balancing is never
   exercised, and the only LB is a single step. Fix: add `--lbiter 2 +balancer ...` to the test line. L: M (the
   miniApps sweep code); E: easy. **Priority: medium.**
8. **D8. MiniMD, `block.h`, `block.cpp`, `comm.cpp:366-421, 1043`**: `Block` is a migratable array element with no
   `pup` and no migration constructor, holding Kokkos device views. Any balancer or rescale would move it and lose
   its state. It should call `setMigratable(false)` until it has a pup (device data in pup is then the GPU-pup
   cell). L: L (no LB today); E: easy; O: M. **Priority: low-medium.**
9. **D9. charades, `simcore/lp_pup.C:17-23`**: `LPChare::pup` unregisters the LP from its PE's scheduler on every
   packing pup and re-registers on every unpacking pup. A disk checkpoint (`PUP::toDisk` with `IS_CHECKPOINT`,
   `rch:ckcheckpoint.C:400`) or a memory checkpoint packs the element while it stays on the PE, so after a
   checkpoint the LP would no longer be scheduled [I]. Latent: charades does not checkpoint. Fix: test
   `p.isMigration()`. L: L; E: easy; O: M. **Priority: low.**
10. **D10. charades, `globals.C:132, 261`; `gvt/cd.C:63-64`; `gvt/bucketed.C:615-617`;
    `scheduler/scheduler.C:501`**: the `g_tw_ldb_continuous` path is dead (nothing sets it, no command-line
    option) and would assert if reached: the GVT code resumes the scheduler and then starts balancing, and
    `start_balancing` asserts that the scheduler is not running; whether that holds in continuous mode was not
    checked [I]. Remove or finish. L: L; E: easy. **Priority: low.**
11. **D11. quinoa, `ALECG.cpp:1675-1676, 516`; `Keywords.hpp:361-370`; `dtref/CMakeLists.txt:110, 146, 304`**: `-n`
    (non-blocking migration) has no test, and with the default `lbfreq` 1 it calls `AtSync()` every step without
    waiting for `ResumeFromSync`. The behaviour is defined in `rch:` (`cklocation.C:2323-2329`) but untested on
    both sides; quinoa's AMR-with-migration tests are commented out. File with quinoa; on the charm side, a test of
    "unsplit AtSync called again before resume" was not looked for. L: L; E: easy [I]; O: M. **Priority: low.**
12. **D12. SpECTRE, `Parallel/Reduction.hpp:304-314`**: section reductions keep a cookie that is never refreshed
    after migration ("might break when elements migrate"; "Charm sections are buggy"). With the LoadBalancing
    phase this is the sections + LB cell (C16). Whether it is a SpECTRE defect or a CkMulticast one was not
    determined; it belongs with C26/K7. L: M; E: unknown; O: M. **Priority: medium.**
13. **D13. SpECTRE, `ParallelAlgorithms/Amr/Actions/CreateChild.hpp:55-80`**: no `doneInserting()` after AMR
    insertions, which the manual asks for before any `AtSync()` (`rch: doc/charm++/manual.rst:3758-3770`); QD makes
    it safe in practice [I]. L: M [I]; E: easy [I]; O: L [I]. **Priority: low.**
14. **D14. SpECTRE, `docs/DevGuide/LoadBalancingNotes.md:124-127`**: recommends `+balancer NullLB`, which does not
    exist in 8.x or `rch:` and exits with "Unknown load balancer" (`LBManager.C:144-155`). Documentation. L: L [I];
    E: very easy; O: L [I]. **Priority: low (note to SpECTRE).**
15. **D15. SpECTRE, `Parallel/Main.hpp:822-831`**: the comment that justifies QD before LB and checkpoint, and the
    indicator design, waits for "future versions of Charm++" in which pup knows the migration type; that exists
    since 2020 (`pup.h:268-276`, commit bcd0c0bff4, `manual.rst:2765-2778`). Not a defect in behaviour.
    **Priority: low (note to SpECTRE).**
16. **D16. Enzo-E, `cello.hpp:742-743`; `CMakeLists.txt:94-97`**: with more than `CONFIG_NODE_SIZE` (64) PEs in one
    process, PEs `p` and `p+64` share a slot of the static per-PE arrays, including the particle id counter [I]. On
    reconverse one process per node is the normal layout (128 PEs on an Anvil node), so this matters for any Enzo-E
    port to Charm++ 9. L: H for a port, L otherwise [I]; E: easy (size by the PEs per process) [I]; O: M [I].
    **Priority: medium if Enzo-E is ported.**
17. **D17. Enzo-E, `mesh_Block.cpp:569-622`**: a refined block sends its data to its parent from the destructor,
    so every migration of a refined block (Charm++ LB or its own balancer) sends one redundant `p_refresh_child`
    [I: harmless, the parent copies restricted data it already has]. **Priority: low.**
18. **D18. Enzo-E, `cmake/FindCharm.cmake:253-259, 318-319`; `CMakeLists.txt:188, 216-226`**: build blockers on
    recharm: CMake requires `charmrun`, which reconverse does not have, and the default non-SMP build compiles out
    locks that a reconverse (always SMP) run needs (`problem_MethodCloseFiles.cpp:40-63`). L: only if ported; E:
    easy (a charmrun stub as SpECTRE's v9 patch does, and `smp` ON) [I]. **Priority: medium if Enzo-E is ported.**
19. **D19. Enzo-E, `Cello/main.cpp:110-112`, `Cello/io_OutputCheckpoint.cpp:86-94`**: the Charm++ checkpoint path
    has no test (inputs `input/Checkpoint/checkpoint_ppm-{1,8}.in` exist). L: L (its own HDF5 restart is the one in
    use) [I]; E: easy [I]. **Priority: low.**
20. **D20. barnesHut, `TreePiece.cpp:301-303`; `Steal.h:1-40`; `Steal.cpp:31, 125, 140, 166`**: not a defect
    today. LB correctness depends on the program's own ordering: steal queues hold raw `TreePiece*` and other PEs
    run those elements' walks outside entry methods; this is safe only because AtSync is broadcast after the
    step's last traversal. Under +LBAsync, `migrateMe`, or a rescale that migrates outside that point, the pointers
    would dangle [I]. State it as a rule in its README. **Priority: low.**
21. **D21. reconverse persistent channels with NAMD's CkLoop PME sends** [namd] (`src/ComputePme.C:5441-5452`,
    `send_subset_trans`/`send_subset_untrans`; `reconverse:src/persist-comm.cpp:162-171, 644-660` [A]): the
    send-slot table is per PE, so a handle installed on a CkLoop helper PE that did not create it gives an
    ordinary send. The message is delivered; the channel is not used, and nothing is printed. With NAMD's defaults
    (SMP, `useCkLoop` 5, `CkNumPes() >= 2*xBlocks*yBlocks`) these sends always take that path. Fix in NAMD: create
    the handles on each helper PE, or install no handle in the subset sends. Fix in reconverse: look the handle up
    per process, or count such sends and report the count (G4: a fallback that persists prints a warning). On
    classic gni or verbs with the `persistent` option the outcome is unknown [I]. Performance only. L: H (NAMD SMP
    runs with CPU PME pencils; no other user); E: easy; O: M. **Priority: medium.**
22. **D22. charm `LBManager`: `+balancer X` with a balancer the application creates** [namd, I; not run]
    (`rch:src/ck-ldb/LBManager.C:1086-1104` [V]): both balancers register and run at alternate barriers. In NAMD,
    X's moves would re-register LB objects on other PEs while `ComputeMgr` leaves the computes where they are.
    Fix: the K18 warning; NAMD could also refuse the option at startup. L: L (NAMD documents no `+balancer`);
    E: easy; O: M. **Priority: low.**
23. **D23. DROPPED (Kale, 2026-12-11).** NAMD's object manager is NAMD's own older abstraction, and charm needs
    no tests for it. The finding is not a defect and asks for no work; the v3 matrix
    (`v3/feature-combinations.md`) leaves out the row "LB by object manager" (M46-M48) for the same reason. The
    number is kept so that D1-D22 and the references to them do not change. Original text, for the record:
    *charm tests: no test of an application object manager* [namd; V grep at 68462b34d7]: `RegisterOM`,
    `AddLocalBarrierClient` and `AtLocalBarrier` are called only by `CkLocMgr` in `src`, `tests`, `examples` and
    `benchmarks`. NAMD's load balancing uses this interface, with a CentralLB and a HybridBaseLB subclass, in every
    CPU and GPU-offload run. A change that touches it (the TreeLB-only end state, +LBAsync, rescale) is checked
    only by building and running NAMD. Fix: a small test with plain objects registered through an object manager,
    a barrier client, a CentralLB subclass with `QueryBalanceNow`, and a migrate callback in which the program
    moves the objects itself. L: H (NAMD only); E: M; O: H. Priority as first written: medium-high; now none.

---

## 7. Proposed edits to the guidelines (G1-G9)

Each edit is small. Sources: [base] section 3 unless marked.

**G1.**
- Add a fourth group: "- supported with a rule: the program must follow a stated rule; say whether the runtime
  checks it." Reason: the largest group of real cells is of this kind (regions at AtSync: checked; send/post API
  with LB: unchecked; CkChannel after restart: unchecked). The three-way split hides the difference between
  "checked" and "unchecked", which is where silent failure can occur (summary item 3).
- Add: "State each cell for the code as merged; a cell that depends on an open PR names the PR." Reason: the
  draft's matrix lists "holds" for regions and the post API, which are #4448 and PR B (summary item 2).
- [local] Name the matrix row "elements stopped at the step" rather than "blocking AtSync", or say which is meant.
  Reason: quinoa `-n` calls AtSync without stopping and SpECTRE's elements are moved without calling it (C18, C19).

**G2.**
- After the second bullet: "A refusal is placed at the earliest point where both features are known: at startup
  or at the request when both are command-line options or build options, otherwise at the first use. A refusal
  that can only fire in the middle of a step says so in the issue." Reason: TreeLB's asynchronous-arrival abort
  and the regions x +LBAsync abort fire mid-run (summary item 8); Q132 already chose "refuse at the request" for
  rescale.
- To the third bullet (refusal expensive or impossible to detect): "Such a cell is recorded in the matrix as
  'rule-unchecked', and the manual states what happens when the rule is broken." Reason: the send/post API rule and
  the CkChannel-after-restart rule are in the manual without the consequence being findable from the matrix.

**G3.**
- Add the example "application state sized by the number of PEs is rebuilt by the application after a rescale".
  Reason: nearly every application has such state (pattern 10); the runtime cannot detect it, so it is a rule by
  construction. [se] adds: SpECTRE checks and refuses a PE-count change itself, which a rescale bypasses, so the
  rescale API needs a callback a program can use to refuse or rebuild [I].
- [local] Reword the example "no reduction open at AtSync", which leanmd and kripke break as worded although they
  are correct: "no reduction round that still needs a contribution made after ResumeFromSync" [I]. Their
  contributions are made before the barrier completes, so the round finishes during the step (C2A-DESIGN F4). No
  application was found that contributes after `ResumeFromSync` to a round opened before AtSync.
- [local] Add a rule: "a pup that changes state outside the element tests `p.isMigration()` or
  `p.isCheckpoint()`" (K9; charades D9, SpECTRE D15).

**G4.**
- The example "a transfer in flight holds a migration instead of aborting it" is true today only for CkChannel.
  Either cite CkChannel, or mark it "(CkChannel today; regions with #4448; post API with PR B)".
- Add to the last sentence: "The bound must not depend on a later action of the program." Reason: C2A-DESIGN 3.5
  relies on it ("Every hold ends when a transfer completes or an element lands, never on a later action of the
  program"); it distinguishes a safe hold from the disk-checkpoint wait, which can wait on a program action and so
  needed the ten-second message (`async-lb.md:487-499`). [se]: Enzo-E's balancer under the planned `migrateMe`
  deferral (C24) is the concrete case where the bound would depend on a program action.

**G5.**
- Add after the example: "The first turn of a feature is chosen to cover the applications in the usage table; a
  later turn is started when an application or a stated plan needs it." Reason: turn 1 of rescale covers every
  program read, and nothing local needs turns 3 and 4 yet.
- Extend turn 1 of the example to read "rescale at a blocking AtSync step, with a CentralLB-derived balancer, no
  MetaLB, no +LBAsync" (Q132; the applications bring their own CentralLB strategies). [se, local]: turn 1 also
  states which elements must have joined the step, whether non-AtSync elements are evacuated, and that the
  non-CentralLB refusal names a replacement (section 4.4).

**G6.**
- "Fixed-period AtSync with a chosen balancer" should read "AtSync at a period the program chooses, with a chosen
  balancer (often the application's own)". Reason: ChaNGa calls AtSync every substep behind its own gate and ships
  seven strategies; quinoa calls it every time step; the simple mode is "the program decides, and every call is a
  full blocking step", not "rare AtSync".
- Add: "Disk checkpoint/restart belongs to the simple mode: a new capability must state its checkpoint cell in its
  first turn." Reason: disk checkpoint is the one extra feature real applications combine with LB (pattern 11),
  and two features (CkChannel, send/post API) have no checked behaviour after a restart.
- [se] The simple mode in its strongest form is "phases separated by QD or a barrier" (SpECTRE, Enzo-E): no
  message, insertion or reduction in flight at the step. A capability may rely on this only if it says so.

**G7.** Add: "Each cell records four things: status, where the check or the rule is (file or manual section), the
test, and whether CI runs that test." Reason: "links to the tests" alone would list migmanifest for the CkChannel
cells and hide that no CI job executes it (D3). Section 4.2 can be moved into `doc/internals` as the first version
of the table.

**G8.**
- First bullet: "...at least one test that runs in CI. Where CI cannot run it (GPU today), the cell names the
  machine and the command that were used, and the PR template's site field records the run." Reason: D3;
  `reconverse-cuda.yaml:3-9` already points at the PR template for this.
- Second bullet: add "The message names both features and the remedy", and note the precedent (`expect_abort` in
  `tests/charm++/persistent/Makefile`). Reason: the `+LBPeriod` abort fails this today (R1); the rescale
  non-CentralLB refusal must name a replacement balancer (K3).

**G9 (new): a hold or check goes in the shared mechanism, not in each feature.** "When several features need the
same protection against migration, checkpoint or rescale, they use one mechanism in the location manager (today
the migration hold, `CkLocRec::migrationHolds`), and the other subsystems read that one count." Reason: this is
what makes one PR B give four cells at once (blocking AtSync, MetaLB, +LBAsync, rescale postponement; C2A-DESIGN
3.5), what lets the disk checkpoint wait for deferred migrations (#4432), and what the regions code does not do yet
(`persistent-family.md:614`). Without the rule each feature grows its own pack-time check and the matrix grows a
cell per pair.

**From [namd] (12-11).**
- G5: NAMD joins the usage table, but a first turn covers it only for the features it uses (persistent channels,
  object-manager LB); a first turn of rescale, MetaLB or +LBAsync may refuse it with a message (M46-M48).
- G6: NAMD is a simple-mode program in every respect except checkpointing: it stops all objects at a period it
  chooses, with its own CentralLB-derived balancer, and writes its own restart files.
- G7: the matrix gets a row "LB by object manager".

No other new rule is proposed. In particular no rule about MetaLB frequency: no application uses MetaLB.

---

## 8. NAMD questions: answers from the report (2026-12-11)

`PROMPT-ritvik-namd-features.md` asked items 1-5; items 6-10 came from the other applications' findings and were
not in the prompt. `NAMD-CHARM-FEATURES.md` [namd] answers all ten, the last one in part. NAMD is exceptional
(paragraph at the top of this document): the answers to 1 and 2 carry the most weight, because they concern
features only NAMD uses.

1. **Persistent-channel handles and LB steps (M7, M33). Answered.** Created lazily at the first PME send by the
   CPU PME pencil elements, to the home PE of another pencil; never destroyed. Both ends have
   `setMigratable(false)`, so no handle outlives a migration of the object it serves, and NAMD does nothing with
   handles at an LB step. Always compiled on reconverse; on classic only with the `persistent` build option (N§3).
2. **Blocking AtSync, base classes, cadence. Answered; the form differs.** No `AtSync` on any element: NAMD stops
   every Sequencer thread and the Controller at its own barrier and calls `AtLocalBarrier`; everything stays
   stopped until NAMD's `resume2` broadcast. `NamdCentLB : CentralLB`, `NamdHybridLB : HybridBaseLB`. Period 4000
   steps by default, first balancing steps within the first 400; 4-80 s per period by the report's estimate
   (N§1).
3. **Zero-copy. Answered: not used** (N§4). The only hit is NAMD's own `zeroCopy` flag, a raw host pointer in a
   message within one process.
4. **PE-count state and non-migratable objects (C7, C8). Answered.** N§9 lists about twenty structures fixed at
   startup; an LB step rebuilds only the compute map, the proxies and the proxy trees. Patches, non-self bonded
   computes and all PME pencils never migrate.
5. **Charm++ checkpoints. Answered: not used** (N§7). The checkpoint columns get no weight from NAMD.
6. **Objects moved without calling AtSync; quiescing (C19). Answered.** No object calls AtSync; every moved
   compute is moved by NAMD's `ComputeMgr` after the balancer decides. Before the barrier NAMD checks its own
   per-PE counts; after it, 5-6 `CkStartQD` phases separate the stages of the move (N§1b-1d). This is not
   SpECTRE's pattern: nothing is moved by the runtime.
7. **`migrateMe`; insertion and deletion (C21, C25). Answered.** No `migrateMe`. Array elements are inserted
   only at startup (static insertion). Computes, which are not array elements, are deleted and constructed at
   each balancing step; atoms move between patches by NAMD's own messages every `stepsPerCycle` steps (N§2).
8. **Sections across LB steps (C16, C26). Answered.** A group section over device master PEs (GPU builds) and MSM
   array sections (not default), set up once and never rebuilt; no member migrates. NAMD's own proxy spanning
   trees, which are not CkMulticast, are rebuilt at every balancing step (N§5a-5b). No weight added to C16; C26
   gains the GPU-build group section, which names PEs.
9. **Pup side effects (C27). Answered: not applicable.** No object that NAMD moves has a pup (N§2).
10. **Code run from another PE through a raw pointer (D20). Answered in part.** CkLoop helper PEs run a pencil's
    `send_subset_*` code (N§3), and nodegroup entries reach patches through per-rank `PatchMap` pointers (N§5a);
    all of these objects are non-migratable, so barnesHut's exposure does not arise. The report did not search
    for other cases, because the question was not in the prompt.

Not answered by the report, and needed for M47: how `+LBAsync` in the current recharm tree treats a barrier client
that is not `CkLocMgr` (the report read recharm c40d81714, which has no `+LBAsync`).

---

## Appendix: sources and notation

- `rch:` = the charm worktree `lb-strats/wt-c2a` at HEAD 66ef1e5c22 (2026-12-10, the reconverse pin bump #4438).
  It is 3 commits behind the local `origin/recharm` ref (7b86253ec0): #4449 (`set_avail_vector` on PE 0 only),
  #4446 (zero-copy broadcast of large readonlies) and #4444 (commbench region patterns, manual text on region
  paths). They were not read; line numbers in `manual.rst`, `LBManager.C` and the lbsweep and memckpt_rollback
  tests may differ by a few lines at the tip, and #4449 adds refusal R20.
- paratreet2: `~/software/recharm/paratreet2` at 43e7db4 (siblings `../htram`, `../unionfind`). ChaNGa:
  `~/software/changaCache/changa`, branch `treecache-nodecache` at b59fb571.
- Other local applications ([local]): miniApps `~/software/charm-tests/miniapps-repo/charm++/*` at 537bd62b8;
  MiniMD `~/software/MiniMD/charm` at ec2a8c8; barnesHut `~/software/barnesHut/AMT-BH-benchmark/charm` at
  63bbf44; paratreet2 examples `~/software/clusterFinding/paratreet2/examples` at 43e7db4; old paratreet
  `~/software/paratreet` at 8121f3d; unionfind `~/software/tramlib/consumers/unionfind` at bb8ded2; charades
  `~/software/tramlib/consumers/charades/src` at 0868921; quinoa `~/software/quinoa-charm/quinoa` at 6cb28bc5.
- SpECTRE ([se]): `sxs-collaboration/spectre` `develop` at 426172004f, shallow clone in that session's scratchpad
  `apps/spectre`; [local] used `~/software/commperf/apps/spectre` at e734530 and the survey
  `~/software/commperf/apps/spectre-survey.md`; Kale's Anvil port `/anvil/scratch/x-lkale/spectre-v9/spectre` at
  39e35b9ba (read once over ssh for line numbers). Enzo-E: `enzo-project/enzo-e` `main` at 4798687a1c (both
  reports; [local] via `~/software/commperf/apps/enzo-e` and `enzo-e-survey.md`).
- Design notes: `rescale/C2A-DESIGN.md`, `rescale/PORT-PLAN-2026-12-09.md`, `rescale/ATSYNC-FREQUENCY-2026-12-10.md`,
  "Decisions in force" in `.claude/open-questions.md`.
- Evidence: [base]'s [A] was a delegated read-only sweep by two Opus agents (paratreet2 and ChaNGa; in-repository
  examples, benchmarks, tests, CI), with the claims the conclusions rest on spot-checked and marked [V]. [local]'s
  [A] was the commperf surveys for Enzo-E and SpECTRE, with LB and checkpoint lines spot-checked. [se]'s [S] (the
  commperf survey and the doneInserting survey `~/software/recharm/SURVEY-doneInserting-2026-11-29.md` rows
  130-138) is written [A] here.
- Patterns searched in every [local] application (a helper script, the same extended regular expressions over
  `*.C *.c *.cpp *.cc *.h *.hpp *.ci *.cxx`, Makefiles, `*.mk`, `*.sh`, CMake files; generated `.decl.h`/`.def.h`
  excluded): AtSync `usesAtSync|AtSync *\(|ResumeFromSync|AtSyncStart|AtSyncWait`; MetaLB / +LBAsync / timer
  `MetaLB|LBAsync|CkLBSetAsync|LBPeriod|LBSetPeriod`; regions `CkRegion|CkCounter|CkTarget|CkPut *\(|CkGet *\(|CkSignal`;
  send API `\bnocopy\b|CkNcpyBuffer|CkSendBuffer|nocopydevice`; post API `nocopypost|CkPostBuffer|CkMatchBuffer`;
  CkChannel `CkChannel|CkDeviceChannel`; persistent channels
  `CmiCreatePersistent|CmiUsePersistentHandle|CkDirect|CmiDestroyPersistent`; checkpoints
  `CkStartCheckpoint|CkStartMemCheckpoint|CkRestartMain|\+restart`; GPU
  `pup_buffer_device|PUPMode::DEVICE|hapiAddCallback|HAPI|cudaMalloc|hipMalloc|Kokkos::|CkDeviceBuffer`; sections
  `CProxySection|CkSectionInfo|ckSectionDelegate|CkMulticast|CkSectionID`; CkLoop `CkLoop`; PE count
  `CkNumPes\(\)|CkNumNodes\(\)|CmiNumNodes\(\)|CkMyNode\(\)`; pinning `setMigratable|ckLocalBranch|bindTo|ckLocal\(`.
  Every one of those applications returned zero hits for MetaLB, +LBAsync, `+LBPeriod`/`LBSetPeriod`, regions, the
  send API, the post API, CkChannel, persistent channels and CkLoop.
- NAMD ([namd]): `main` at f68301839 in Ritvik's checkout, read against recharm c40d81714, reconverse b98099f
  and classic 291d2bf2a; none of its citations was re-read for this document ([A]). The `rch:` citations added
  with it were read in `lb-strats/wt-c2a` at 68462b34d7.
- Skipped by scope (Kale): graphTyles, LibCharmtyles, tramlib
  (other than the consumer clones above), yalis, pgms, smallPgms, charmPgms, CharmArray. Also not analysed:
  `objid/gate-apps` (copies of the apps above), `changaAlltoall/`, `changaCache/*` other than ChaNGa, the graph
  codes (`newgraph`, `savegraph`, `2024_07_17_charm_graph_code-main`, `DiffusionGraphfiles`),
  `seedbalancing/apps/fib*`, `tutorialcharmclaude`, `coroutine-sdag`, `appSpector`. No Enzo-E material on this Mac
  other than the commperf checkout, its survey and the doneInserting survey rows.
