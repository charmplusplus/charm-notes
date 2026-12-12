# How NAMD uses Charm++ features: input for the feature-combination matrix

**Source read:** NAMD `main` at `f68301839` (2026-12-10). I only read the code; I did not change, build or run anything.

**Paths:** NAMD paths are relative to the NAMD source root (`src/...`, `Makefile`, `config`). Charm++ paths carry a prefix:

- `charm:` is the recharm tree at `c40d81714` (2026-11-19).
- `reconverse:` is its `contrib/reconverse` submodule at `b98099f`.
- `classic:` is a classic Charm++ checkout at `291d2bf2a` (2026-09-16).

**"Default build"** means `./config` with no options:

- `Makefile:79` sets `EXTRADEFINES = -DREMOVE_PROXYRESULTMSG_EXTRACOPY -DNODEAWARE_PROXY_SPANNINGTREE -DUSE_NODEPATCHMGR -DBONDED_CUDA -DUSE_HOMETUPLES`.
- `Makefile:91` adds `-DUSE_CKLOOP=1`.
- `Makefile:548` links `-module CkMulticast -module CkLoop`.
- No `-balancer` module is linked.

**Labels:**

- **Inference** marks a statement I did not see directly in NAMD code.
- **Judgment** marks an estimate of likelihood or effort.

---

## Summary: where NAMD differs from ChaNGa, paratreet2 and the charm examples

1. **NAMD never calls `AtSync` on a chare array element.**
   - The objects it balances (patches and computes) are plain C++ objects. NAMD registers them with `LBManager` through the object-manager interface: `RegisterOM`, `RegisterObj`, `ObjectStart` and `ObjectStop`.
   - NAMD synchronizes them through the local-barrier interface: `AddLocalBarrierReceiver`, `AddLocalBarrierClient` and `AtLocalBarrier`.
   - So a feature implemented only in `CkMigratable::AtSync` or in `CkLocMgr` does not reach NAMD's balanced objects. This applies to MetaLB's per-object sampling, to an asynchronous AtSync, and to array-element rescale handling.
2. **NAMD moves computes itself, without pup.**
   - The balancer's migrate callback only moves the LB registration.
   - `ComputeMgr` then deletes the compute on the old PE and constructs a new one on the new PE.
   - Patches never move after startup.
3. **NAMD creates its own balancer group on PE 0.**
   - The default is `NamdCentLB : CentralLB`; `NamdHybridLB : HybridBaseLB` is used on request.
   - It does not use TreeLB, does not pass `+balancer`, and links no balancer module.
4. **Load balancing does not run in GPU-resident mode.** In GPU-offload mode, no GPU work is registered as a balanceable object.
5. **Converse persistent channels are used in one place only: the CPU PME pencil transposes.**
   - On Reconverse, `CMK_PERSISTENT_COMM` is always 1, so this code is compiled into every NAMD build on Reconverse.
   - The destinations are non-migratable pencil elements, and the handles are never destroyed.
   - With default settings, the handles are also used from CkLoop helper PEs that did not create them.
6. **Not used at all:** zero-copy entry methods, `CkNcpyBuffer`, `CkDirect`, regions, `CkChannel`, Charm++ checkpoint/restart, and device data in pup. GPU data moves through NCCL, NVSHMEM and CUDA IPC, outside Charm++.
7. **Many structures are fixed at startup** from `CkNumPes`, `CkNumNodes`, `CkMyNodeSize` and the physical-node topology:
   - PE orderings, PME PE lists and pencil maps, device-to-PE assignment, the NAMD reduction tree, and the hybrid-LB tree.
   - Patches are placed once.
   - At a load-balancing step, NAMD rebuilds only the compute map, the proxies and the proxy spanning trees.
8. **Replica runs use Converse partitions** (`CmiInterSyncSendAndFree`) for all replica traffic.

---

## 1. Load balancing

### 1a. Balancers and their base classes

| NAMD balancer | Charm++ base class | Declared | Created | Used when |
|---|---|---|---|---|
| `NamdCentLB` | `CentralLB` | `src/NamdCentLB.ci:5`; constructor `src/NamdCentLB.C:51` | `CreateNamdCentLB()` (`src/NamdCentLB.C:26-36`), called on PE 0 only, from `LdbCoordinator::createLoadBalancer` (`src/LdbCoordinator.C:204-206`), which is called from `src/Node.C:889` | Default: the `ldBalancer` keyword is absent |
| `NamdHybridLB` | `HybridBaseLB` (declared `group [migratable]`) | `src/NamdHybridLB.ci:20`; constructor `src/NamdHybridLB.C:65-101` | `CreateNamdHybridLB()` (`src/NamdHybridLB.C:49-60`) | `ldBalancer hybrid`. Also the default in memopt builds (`MEM_OPT_VERSION`) when `CkNumPes() > 1400` (`src/SimParameters.C:4452-4456`) |
| `NamdDummyLB` | `CentralLB` | `src/NamdDummyLB.ci:5` | `CreateNamdDummyLB()` (`src/NamdDummyLB.C:15`) is defined but never called. `NamdHybridLB` makes an in-process instance with `AllocateNamdDummyLB()` (`src/NamdHybridLB.C:89`), next to a `NamdCentLB` instance (`src/NamdHybridLB.C:86`), and uses both as helper objects | Inside the hybrid balancer only |
| `NamdNborLB` | — | Not present | `src/AlgNbor.C` is compiled (`Makefile:183`), but nothing references it | Never |

**Strategies.** The strategies are NAMD's own classes, not Charm++ strategy classes.

- The defaults are `TorusLB` and `RefineTorusLB`.
- `ldbStrategy old` selects `Alg7` and `RefineOnly`.
- `ldbStrategy comprehensive` and `ldbStrategy refineonly` force one of the defaults.
- The selection code is at `src/NamdCentLB.C:151-210` and `src/NamdHybridLB.C:413-435`.

**Allowed values of `ldBalancer`:** only `none` or `hybrid` (`src/SimParameters.C:4445-4451`). Any other value is a fatal error, so "centralized" is obtained by omitting the keyword.

**Default balancer (TreeLB) and `+balancer`.**

- NAMD never relies on a Charm++-created balancer.
- In the recharm tree, `LBMgrInit` creates balancers only from runtime `+balancer` or a link-time `-balancer` (`charm:src/ck-ldb/LBManager.C:150-172`). NAMD has neither, so without `+balancer` the only balancer is NAMD's.
- If a user passed `+balancer X`:
  - Charm++ would create X at startup and take ticket 0.
  - NAMD would then create its own balancer and take ticket 1.
  - `LBManager` runs registered balancers in turn (`nextLoadbalancer`, `charm:src/ck-ldb/LBManager.C:827-833`), so X would run at alternate NAMD barriers.
  - X does not write NAMD's `ComputeMap`. `NamdCentLB` writes `ComputeMap::setNewNode` inside its own `Strategy` (`src/NamdCentLB.C:278-279`).
  - So X's moves would re-register LB objects on new PEs, while `ComputeMgr` left the computes where they were.
  - **Inference, not run:** I expect this to fail or to corrupt the LB records.
- The NAMD user guide documents no `+balancer` option.

### 1b. How a load-balancing step is triggered

The trigger is NAMD's own countdown, not a timer and not a manual start. Each step below runs in order.

1. **Each patch's Sequencer thread** calls `Sequencer::rebalanceLoad(step)` at the end of every time step (`src/Sequencer.C:7462-7470`):

   ```
   if ( ! ldbSteps ) { ldbSteps = LdbCoordinator::Object()->getNumStepsToRun(); }
   if ( ! --ldbSteps ) {
     patch->submitLoadStats(timestep);
     ldbCoordinator->rebalance(this,patch->getPatchID());
     pairlistsAreValid = 0;
   }
   ```

   - Callers: `integrate` (CPU and GPU-offload) at `src/Sequencer.C:4889` and `5166`; `integrate_SOA` (CPU SOA path) at `3086` and `3479`; `minimize` at `5324` and `5362`.
   - `integrate_CUDA_SOA` (GPU-resident, `src/Sequencer.C:1337`) has no call.
2. **`LdbCoordinator::rebalance(Sequencer*)`** returns at once when `ldBalancer` is `none`. Otherwise it suspends the thread (`src/LdbCoordinator.C:638-645`).
3. **The Controller thread on PE 0** counts down the same way (`src/Controller.C:5412-5422`), then calls `LdbCoordinator::rebalance(Controller*)` (`src/LdbCoordinator.C:647-660`).
   - That call broadcasts `LdbCoordinator::barrier()` to every PE and suspends the controller.
   - In GPU-resident mode the controller's step loop is not entered: `if(!simParams->CUDASOAintegrate)` at `src/Controller.C:580`, and `}else CthSuspend();` at `688`.
4. **`LdbCoordinator::barrier()`** runs on every PE (`src/LdbCoordinator.C:662-682`).
   - It checks three counts: every local patch reported; every local migratable compute reported `nLocalComputes * numStepsToRun` times; and the controller reported (PE 0 only).
   - Any mismatch is a `NAMD_bug`, except with IMDv3.
   - It then calls `theLbdb->AtLocalBarrier(ldBarrierHandle)` (line 681). **This call is NAMD's equivalent of AtSync.**
5. **Inside Charm++:**
   - When the local barrier completes, the barrier receiver `AtSyncBarrierReached` runs (lines 101-104; it calls `RegisteringObjects`).
   - The balancer then runs its `AtSync`. `QueryBalanceNow` returns `LdbCoordinator::takingLdbData` (`src/NamdCentLB.C:69-77`, `src/NamdHybridLB.C:107-113`).
   - The balancer either runs its strategy or skips it.
   - The barrier client `ResumeFromSync` runs (`src/LdbCoordinator.C:111-116`). It calls `DoneRegisteringObjects` and contributes an empty reduction to `nodeDone` on PE 0.
6. **`nodeDone`** (`src/LdbCoordinator.C:684-694`):
   - If `takingLdbData` is set, it calls `ExecuteMigrations` → `ComputeMgr::updateComputes`. That call must run on PE 0 (`src/ComputeMgr.C:142-153`).
   - Otherwise it calls `updateComputesReady` directly.
7. **`updateComputesReady`** (lines 734-739) broadcasts `resume`, which re-initializes the counters and calls `Sync::openSync`, and starts `CkStartQD(resumeReady)`. `resumeReady` then broadcasts `resume2`, which wakes every Sequencer and the Controller (lines 741-787).

**Searched and not used:** `CkStartLB`, `StartLB`, `TurnManualLBOn`, `LBTurnInstrumentOn/Off`, `LBTurnPredictor`, `+LBPeriod`, and `SetLBPeriod`/`LBSetPeriod`.

- `LBSetPeriod(1.0e-5)` and `SetLBPeriod(1.0e-5)` appear only under `#ifndef LB_MANAGER_VERSION` (`src/LdbCoordinator.C:57-59`, `148-150`).
- Current Charm++ defines `LB_MANAGER_VERSION` (`charm:src/ck-ldb/LBManager.h:19`), so both calls are compiled out.
- NAMD switches instrumentation per cycle with `LBManager::CollectStatsOn` and `CollectStatsOff` (`src/LdbCoordinator.C:476-548`).

### 1c. Cadence

**Parameters and their defaults:**

| Parameter | Default | Where set |
|---|---|---|
| `stepsPerCycle` | 20 | `src/SimParameters.C:578-579` |
| `ldbPeriod` | `200*stepsPerCycle`, which is 4000 | `src/SimParameters.C:4473-4475` |
| `firstLdbStep` | `5*stepsPerCycle`, which is 100 | `src/SimParameters.C:4478-4480` |
| `lastLdbStep` | -1 (never stop) | `src/SimParameters.C:4486-4488` |

- `ldbPeriod` must be greater than `firstLdbStep` (`src/SimParameters.C:4482-4484`).
- With `+traceOff` and tracing available, the defaults become `firstLdbStep` 20 and `ldbPeriod` 100 (`src/SimParameters.C:4523-4527`).

**Timeline with the defaults.** The schedule comes from `LdbCoordinator::initialize` (`src/LdbCoordinator.C:476-513`) and from the balancer's step counter. `CentralLB::MigrationDoneImpl` increments that counter on skipped barriers too (`charm:src/ck-ldb/CentralLB.C:148-150`, `1187`). Steps are counted from the start of the run.

| Barrier at step | Statistics collected in the interval before it | What the balancer does | ComputeMgr migration phase |
|---|---|---|---|
| 20 | no | skip (`QueryBalanceNow` returns false) | no |
| 100 | yes (steps 20-100) | split large computes into partitions only; no moves (`src/NamdCentLB.C:151-171`) | yes: new partition computes are created |
| 120 | no | skip | no |
| 200 | yes | `TorusLB`: full reassignment of migratable computes (`step() < 4`, `src/NamdCentLB.C:191-194`) | yes |
| 300, 400 | yes | `RefineTorusLB`: refinement | yes |
| 4300 | no | skip | no |
| 4400 | yes (steps 4300-4400) | `RefineTorusLB` | yes |
| 4000k+300, 4000k+400 | no, yes | skip, then `RefineTorusLB` | no, yes |

- Every barrier stops all Sequencer threads and the Controller.
- A skipped barrier costs one empty reduction, one broadcast, one quiescence detection (QD) and one more broadcast.
- A balancing barrier costs a statistics gather, the strategy on PE 0, five QD phases (six on the splitting step), a `ComputeMap` broadcast with one Charm++ reduction, and the resume path. The QD calls are at `src/ComputeMgr.C:153`, `205`, `254`, `293`, `345` and `src/LdbCoordinator.C:738`.
- `NamdHybridLB` uses the same `step()` tests (`src/NamdHybridLB.C:413-421`).

**Period in seconds (judgment, not measured here):** 4000 steps × step time. At 1-20 ms per step, which is my estimate for multi-node CPU and GPU-offload production runs, that gives 4-80 s between balancing steps. The first balancing steps fall within the first 400 steps. Users can set `ldbPeriod` themselves, and the code does not show what production inputs use.

### 1d. What is stopped between the barrier and the resume

**Stopped:**

- All Sequencer threads (one per home patch) and the Controller thread are suspended in `rebalance`.
- So no new force computation runs, no position or force messages for the next step are sent, and no NAMD reduction is submitted.
- PME pencils and GPU objects are idle, because no new step begins.

**Running during the step, by design.** The migration itself is carried out by group and nodegroup entry methods:

- The `LdbCoordinator`, `ComputeMgr`, `WorkDistrib`, `ProxyMgr` and `NodeProxyMgr` groups do the work.
- They delete and create computes, create and remove proxies, and rebuild the proxy spanning trees.
- They broadcast `ComputeMap` changes and close a Charm++ reduction (`src/WorkDistrib.C:429-430`).

**Messages that can be in flight at `AtLocalBarrier`:**

- Sequencers call `rebalanceLoad` after they submit the step's reductions and output.
- The Controller calls `rebalanceLoad` only after `printDynamicsEnergies` (`src/Controller.C:595-604`). That function waits for the complete `REDUCTIONS_BASIC` result of the step. So the basic reduction for that step is finished at PE 0 before the barrier broadcast starts.
- Reduction messages of other NAMD reduction sets, and output-collection messages (`CollectionMgr` → `CollectionMaster`) on an output step, can still be in flight. The QD phases wait for them before anything moves.
- "Reductions contributed in the same entry method just before AtSync" does occur, in this sense: each Sequencer thread submits NAMD `ReductionMgr` data and then suspends. These are NAMD group messages, not Charm++ `contribute()` calls.

**Would NAMD tolerate objects that keep running during a step (+LBAsync)?** No.

- NAMD's migration deletes and re-creates computes.
- It rewrites `ComputeMap`, which is shared by the process and written by rank 0 (`src/ComputeMgr.C:276-283`).
- It rebuilds proxies and trees.
- All of this assumes that no compute is running and no position message is outstanding.
- The count check in `barrier()` (`src/LdbCoordinator.C:672-680`) also assumes that every object stopped at the same step.

**Inference.** I did not find `+LBAsync` in the recharm tree I read.

- If `+LBAsync` is implemented in the array-element AtSync path, it does not touch NAMD's objects.
- If it changes `AtLocalBarrier` or barrier-client semantics, for example by resuming clients before the strategy finishes, then `LdbCoordinator::ResumeFromSync` would contribute `nodeDone` early.
- `ExecuteMigrations` could then run before `NamdCentLB` has written the new `ComputeMap` entries. The result would be no migration or a race.

### 1e. Calling AtSync at every step (MetaLB)

**NAMD's structure does not allow it at reasonable cost.** Every `rebalance` call is a full stop: thread suspension, a broadcast to all PEs, the Charm++ local barrier, an empty reduction, a broadcast, one QD and another broadcast. Even the skip path in `nodeDone` → `updateComputesReady` runs one `CkStartQD`. At millisecond step times this cannot be done every step.

**Specific obstacles:**

- Every Sequencer and the Controller count down `ldbSteps`, which they reload once per cycle (`src/Sequencer.C:7463-7466`, `src/Controller.C:5414-5417`). The next barrier step is therefore fixed one cycle ahead, and changing it needs agreement from all PEs at a barrier.
- The barrier check expects `nLocalComputes * numStepsToRun` compute reports (`src/LdbCoordinator.C:591`, `672-680`).
- MetaBalancer gathers per-iteration load and pup size in `CkMigratable::AtSync` (`charm:src/ck-core/cklocation.C:1815-1850`). NAMD's balanced objects are not `CkMigratable`. **Inference from the Charm++ source:** `+MetaLB` would receive no samples from NAMD's objects.

**What NAMD could do instead (judgment).** NAMD already decides when to balance, centrally, in `LdbCoordinator::initialize` (`numStepsToRun` and `takingLdbData`, `src/LdbCoordinator.C:476-513`). An adaptive period could be computed there at each barrier, with no Charm++ change. That is easier than per-step AtSync.

---

## 2. Migration and pinned objects

### Objects registered with LBManager

All of these are registered under NAMD's object manager: `RegisterOM` at `src/LdbCoordinator.C:157`, with OM id `idx = 1` at line 152. The registration code is at `src/LdbCoordinator.C:331-459`.

| Object | `migratable` argument | Line | Notes |
|---|---|---|---|
| Patch (`HomePatch`) | 0 | `src/LdbCoordinator.C:354-356` | Never moves after startup |
| Nonbonded self and pair computes | 1 | `src/LdbCoordinator.C:367-376`, `415` | CPU builds only. In CUDA/HIP builds they are registered only under `NAMD_MIC` (`268-276`) |
| Self bonded computes when not offloaded, LCPO, self Gromacs pair | 1 | `src/LdbCoordinator.C:377-402`, `415` | |
| Non-self bonded computes (bonds, angles, dihedrals, and so on, when not offloaded), Gromacs pair | 0, type `BONDED_TYPE` | `src/LdbCoordinator.C:417-453` | |
| Proxies (`ProxyPatch`) | not registered | — | Created and removed as a consequence of compute moves |

**Non-NAMD objects.** NAMD's strategies treat every LB object with an OM id other than 1 as background load and never move it (`src/NamdCentLB.C:602-608`). The comment there says "like PME array".

### How a move is carried out (no pup)

1. On PE 0, `NamdCentLB::Strategy` writes `ComputeMap::setNewNode` for every moved compute and returns a `CLBMigrateMsg` (`src/NamdCentLB.C:265-287`).
2. Charm++ calls NAMD's migrate callback. `staticMigrateFn` → `Migrate`/`RecvMigrate`/`ExpectMigrate` only moves the LB registration: `UnregisterObj`, then `RegisterObj` plus `Migrated` on the destination (`src/LdbCoordinator.C:62-79`, `708-732`).
3. `ComputeMgr` moves the objects:
   - `WorkDistrib::saveComputeMapChanges` broadcasts the new map.
   - `updateLocalComputes` deletes the compute on its old PE, records it for creation on its new PE, and creates proxies there (`src/ComputeMgr.C:215-258`).
   - `updateLocalComputes3` constructs the new computes and removes unused proxies (`src/ComputeMgr.C:265-295`).
   - `updateLocalComputes5` rebuilds the proxy spanning trees (`src/ComputeMgr.C:317-346`).

   A moved compute starts with fresh state; nothing is packed.

### Migration outside load balancing

- **Objects: none.**
  - `migrateMe` and `ckMigrate` are not called. The only hits are `MigrateInfo` variables named `migrateMe` inside the strategies.
  - Home patches are moved once at startup: `WorkDistrib::distributeHomePatches` (`src/WorkDistrib.C:1068-1088`) calls `PatchMgr::movePatch` and `sendMovePatches` (`src/PatchMgr.C:84-130`).
- **Atoms:** NAMD moves atoms between patches every `stepsPerCycle` steps with its own messages: `PatchMgr::sendMigrationMsgs` (`src/PatchMgr.C:175`), combined per destination PE in `combineMigrationMsgs[CkNumPes()]` (`src/PatchMgr.C:59-61`).

### Chare arrays and pinning

| Array | Compiled and used | Migratable? | Custom map | Source |
|---|---|---|---|---|
| `PmeXPencil`, `PmeYPencil`, `PmeZPencil` (CPU PME) | Compiled by default; used when pencils are chosen (§3c) | `setMigratable(false)` in the constructors; arrays created with `setAnytimeMigration(false)` and `setStaticInsertion(true)` | `PmePencilMap` (`src/ComputePme.C:198-210`), created at `1371-1383` | `src/ComputePme.C:4700`, `4776`, `4840`, `1387-1389` |
| `PmePencilXYZ/XY/X/Y/Z` and `CudaPmePencil*` (GPU PME) | `PmeSolver.C` always compiled; the `Cuda*` arrays under `NAMD_CUDA`/`NAMD_HIP` | `setMigratable(false)` in the base constructors | `PmePencilXYZMap`, `PmePencilXMap`, `PmePencilXYMap` (`src/PmeSolver.ci:9-17`), set at `src/ComputePmeCUDAMgr.C:687-722` | `src/PmeSolver.C:24`, `297`, `416`, `500`, `588` |
| `MsmBlock`, `MsmC1HermiteBlock`, `MsmGridCutoff`, `MsmC1HermiteGridCutoff` | Compiled by default; used only with `MSM on` | Not marked non-migratable. Their pup is compiled out: `MSM_MIGRATION` is defined and then undefined at `src/MsmMap.h:29-30`. They do not use AtSync, and NAMD's strategies never move them | `MsmBlockMap`, `MsmGridCutoffMap` (`src/ComputeMsm.C:1658`, `1692`, `5818-5870`) | |
| `MsmMsa*`, `MoaS`, `MSA_PageArray` | Not compiled by default: `ComputeMsmMsaMgr` is commented out at `src/main.ci:34`, and `ComputeMoaMgr` needs `OPENATOM_VERSION` (`src/main.ci:25-27`) | — | — | |

### What a pup carries

- No object that NAMD moves has a pup routine.
- The pup code that exists is:
  - MSM element pup, compiled out.
  - A `NamdHybridLB` helper struct (`src/NamdHybridLB.h:43`).
  - `PUPbytes` for `cudaIpcMemHandle_t`, `ncclUniqueId` and `NvshmemUniqueId`, used by NAMD's own allGather (`src/SynchronousCollectives.h:392-398`).
  - `PUPbytes(Lattice)` (`src/ParallelIOMgr.C:37`).
  - `Pointer` and `ConstPointer`, packed as raw bytes (`src/Pointer.h:12-26`).
- No pup carries device memory.

---

## 3. Converse persistent channels

### What is compiled and where

**Live code: the CPU PME pencil transposes in `src/ComputePme.C`.** `#if CMK_PERSISTENT_COMM` sets `USE_PERSISTENT 1` and `X_PERSIST`, `Y_PERSIST`, `Z_PERSIST` to 1 (lines 108-116).

| Creator (object) | Handle array | Destination PE | Created at |
|---|---|---|---|
| `PmeZPencil::setup_persistent` | `trans_handle[zBlocks]`, to Y pencils | `yPencil_local->homePe(CkArrayIndex3D(x,0,kb))` | `src/ComputePme.C:4739-4758` |
| `PmeYPencil::setup_persistent` | `trans_handle[yBlocks]`, to X pencils | `xPencil_local->homePe(...)` | `src/ComputePme.C:4802-4820` |
|  | `untrans_handle[yBlocks]`, to Z pencils | `zPencil_local->homePe(...)` | `src/ComputePme.C:4821-4834` |
| `PmeXPencil::setup_persistent` | `untrans_handle[xBlocks]`, to Y pencils | `yPencil_local->procNum(...)` | `src/ComputePme.C:4872-4891` |

- Every channel is created with `CmiCreateCompressPersistentSize(peer, size, compress_start, compress_size, CMI_FLOATING)`.
  - `size` is the message for a full block plus the envelope, the priority and 24 bytes.
  - Reconverse maps this call to `CmiCreatePersistent(destPE, maxBytes)` (`reconverse:include/persistent.h:156-157`).
- **When a channel is created:** lazily, on the first send of the run (`if (trans_handle == NULL) setup_persistent();` at `src/ComputePme.C:5438-5439`, `5659-5660`, `5954-5955`, `6178-6179`). That is the first PME step after the pencils exist.
- **How it is used:** each single send is bracketed by `CmiUsePersistentHandle(&h[isend], 1)` … `CmiUsePersistentHandle(NULL, 0)`, inside `CmiEnableUrgentSend(1)`/`(0)`. Examples: `src/ComputePme.C:5414-5432`, `5486-5500`, `5639-5651`, `5714-5726`, `5923-5927`, `6011-6023`, `6158-6170`, `6236-6248`.
- **Use from CkLoop helper PEs.** Some of these brackets sit in `send_subset_trans` and `send_subset_untrans`. Those run on CkLoop helper PEs when two conditions hold:
  - `useCkLoop` is at least `CKLOOP_CTRL_PME_SENDTRANS` (4) or `CKLOOP_CTRL_PME_SENDUNTRANS` (1);
  - and `CkNumPes() >= 2*xBlocks*yBlocks` (`src/ComputePme.C:5441-5452`).

  The default `useCkLoop` is 5 in SMP builds with at least 2 PEs per process (`src/SimParameters.C:2613-2618`). So with default settings, a handle created by a pencil on one PE is installed and used on another PE of the same process.
- **When a channel is destroyed: never.**
  - NAMD has no `CmiDestroyPersistent` or `CmiDestroyAllPersistent` call (searched).
  - The handle arrays are `malloc`ed and never freed; the pencil destructors do not touch them (`src/ComputePme.C:4647-4655`).

**Persistent code that is not compiled:**

- `ComputePmeMgr::setup_recvgrid_persistent` and its uses: `#if 0 && USE_PERSISTENT` at `src/ComputePme.C:3010-3050` and `3687`, plus `#if 0` around the uses at `3798-3812`.
- `ungrid_handle`: the creation call is commented out (`src/ComputePme.C:4760-4769`).
- Proxy and home-patch multicast over persistent channels:
  - Code: `src/HomePatch.C:1601-1633`, `1987-2021`, `2400-2432`; `src/ProxyPatch.C:40-52`, `392-422`, `428-497`; `src/ProxyMgr.C:1602-1786`.
  - All of it needs `CMK_PERSISTENT_COMM && USE_PERSISTENT_TREE`, and `src/ProxyMgr.h:26-28` defines `USE_PERSISTENT_TREE 0`.
  - Only field declarations remain (`src/HomePatch.h:795-797`, `src/ProxyPatch.h:47-53`).

### a. Across a load-balancing step

- The handles stay alive, and NAMD does nothing with them at a load-balancing step.
- Neither the sender nor the receiver can move: both are pencils with `setMigratable(false)` and `setAnytimeMigration(false)`.
- The computes that do move have no persistent channels.

### b. Destination

The destination is the PE of a non-migratable pencil element, which `PmePencilMap` fixes at startup. It is never the current PE of a migratable object.

### c. Compiled by default? On which layers?

- **Classic Charm++:**
  - `CMK_PERSISTENT_COMM` is 0 in every layer's `conv-common.h` (ucx, ofi, verbs, netlrts, pami, pamilrts, template).
  - It becomes 1 only with the `persistent` build option (`classic:src/arch/common/conv-mach-persistent.h`).
  - Implementations exist for gni, verbs, netlrts and pamilrts (`machine-persistent.C` in each). ucx, ofi, mpi and multicore have none.
- **Reconverse:** `reconverse:include/persistent.h:64` defines `CMK_PERSISTENT_COMM 1` unconditionally, and `converse.h:1911` includes that header. **So every NAMD build on Reconverse compiles the PME persistent code.**
- **When it is used at run time:** only when CPU pencils are chosen.
  - In CPU builds, the pencil heuristic decides (`src/ComputePme.C:939-953`).
  - In GPU builds, the CPU pencils are used whenever `usePMECUDA` is off, and `usePMECUDA` defaults to on only for single-physical-node runs (`src/SimParameters.C:1258`). So multi-node GPU-offload runs on Reconverse use CPU PME, and use persistent channels when the heuristic picks pencils over slabs.

### Reconverse behaviour that matters for NAMD (from the source, not run)

- The send-slot table is per PE (`CpvAccess(persistentSendsTable)`, `reconverse:src/persist-comm.cpp:162-171`).
- `CmiPersistentHandleSend` falls back to an ordinary send when the slot is not found or `destPE` differs (`persist-comm.cpp:644-660`).
- So NAMD's CkLoop-helper sends, which use handles created on another PE, go out as ordinary messages. They are correct, but they do not use the channel.
- Same-node channels forward to the ordinary send path (comment in `persistent.h`).
- NAMD sends one message per channel per PME step, so four buffers per channel (`PERSIST_BUFFERS_NUM`) are enough if the receiver frees each message once it has processed it.

### Classic layers (inference)

In classic Charm++, the persistent state that `CmiUsePersistentHandle` sets is per PE. The gni and verbs send paths were not written for one PE's handle being used on another PE's thread. With NAMD's CkLoop defaults on a `persistent` build, that case occurs.

---

## 4. Zero-copy and one-sided communication: not used

**Searched as whole words** in `src/`, `colvars/` and `lepton/`:

- `CkNcpyBuffer`, `CkSendBuffer`, `nocopy`, `nocopypost`, `nocopydevice`
- `CkPostBuffer`, `CkMatchBuffer`, `CkDirect`, `CkRdmaAlloc`, `CkRdmaFree`
- `CkRegion`, `CkTarget`, `CkCounter`, `CkPut`, `CkGet`, `CkChannel`
- `CkDeviceBuffer`, `CkNcpyMode`, `CkNcpyBufferPost`, `CkNcpyStatus`, `CkDeviceBufferPost`

**Also searched case-insensitively:** `zerocopy`, `zero-copy` and `Ncpy`, excluding `strncpy`.

**The only hit** is NAMD's own `zeroCopy` flag in GPU PME (`src/ComputePmeCUDAMgr.h:420`; `src/ComputePmeCUDAMgr.C:1396-1407`, `1961-1962`).

- When the PME device and the patch are in the same process, NAMD puts a raw host pointer to the forces into a message.
- This is a NAMD convention, not a Charm++ API. It relies on sender and receiver staying in the same process.

**Neither question applies:** there is no receiver that is a migratable array element, and no transfer can be pending at a load-balancing step.

A separate survey on 2026-12-06 (NAMD `47e78a17b`) reached the same conclusion. It found no receive where the post API was likely to pay off:

- The CPU PME X-pencil `recv_trans` messages are a few KB.
- CUDA PME atom fan-in stays within one node by default.
- Proxy data is read in place.

---

## 5. Other long-lived communication structures

### 5a. Proxies and proxy spanning trees (NAMD's own, not CkMulticast)

- **Proxies** (`ProxyPatch`) exist on PEs whose computes need a remote patch. They are created and removed at every balancing step (`src/ComputeMgr.C:233-240`, `289`).
- **Send spanning tree:**
  - Enabled automatically when `numPatches <= CkNumPes()/4`, or (with `NODEAWARE_PROXY_SPANNINGTREE`, on by default) when `CkNumPes() > CkNumNodes()`. In both cases `CkNumNodes() > 1` is also required, and the user must not have set the option (`src/WorkDistrib.C:1126-1139`).
  - `proxyRecvSpanningTree` defaults to 0 (`src/SimParameters.C:2655-2656`).
- **When the tree is built:** at startup (`src/Node.C:968`), and again at every balancing step by `buildProxySpanningTree2` (`src/ComputeMgr.C:324-326`, `src/ProxyMgr.C:573`).
- **Node-aware tree messages** go through `NodeProxyMgr` nodegroup `[expedited]` entries (`src/ProxyMgr.ci:105-112`).
  - These look up patches through per-rank `PatchMap*` pointers (`src/ProxyMgr.h:435`, `453`; `src/ProxyMgr.C:1521-1556`, `1625-1640`).
  - Branch factors: `proxySpanDim` 4 and `inNodeProxySpanDim` 16 (`src/ProxyMgr.C:44-45`).
- **Rebuild:** already done by NAMD at each balancing step. The PE-sized arrays used while building are temporaries (`src/ProxyMgr.C:713`, `780`, `868`, `1012`, `1024`).

### 5b. Sections and CkMulticast

- **`CkMulticastMgr`** is created at startup (`src/BackEnd.C:211`).
- **`SynchronousCollectives`:**
  - A group created only in CUDA/HIP builds (`src/BackEnd.C:222-225`).
  - It has two group sections over the device master PEs; one is delegated to `CkMulticastMgr` (`src/SynchronousCollectives.C:57-68`) and used for master-scope `allReduce` (line 325).
  - The sections are set up once, in `initMasterScope`. Groups do not move, so nothing is rebuilt.
- **MSM** (`MSM on`, not default):
  - Sections of `MsmGridCutoff` and `MsmC1HermiteGridCutoff` are delegated to `CkMulticast` for broadcast and section reduction (`src/ComputeMsm.C:3140-3190`, `3547-3580`; `contribute` at `2296` and `2434`).
  - They are set up once, in `MsmBlock::setupSections`. Their elements never move (§2).

### 5c. CkLoop

- **Compiled by default** (`Makefile:91-92`). `CkLoop_Init()` is called once at startup in SMP builds (`src/BackEnd.C:227-229`).
- **Default `useCkLoop`** is 5 when `CkNumPes() >= 2*CkNumNodes()` (`src/SimParameters.C:2613-2618`).
- **Uses:**
  - CPU PME FFTs and transposes, about 15 sites in `src/ComputePme.C`, plus `src/PmeRealSpace.C:365` and `src/PmeKSpace.C:281`.
  - GPU-offload: `src/CudaComputeNonbonded.C:1176`, `1197`; `src/ComputeBondedCUDA.C:2380-2386`; `src/ComputePmeCUDAMgr.C:1805`.
  - Colvars: `src/colvarproxy_namd.C:1635`, `1672`, `1698`.
- **Rebuild:** each call passes `CkMyNodeSize()` as the chunk count. Nothing needs rebuilding after load balancing. A change in PEs per process would need CkLoop to be re-initialized.
- **Interaction:** with persistent channels, see §3.

### 5d. Nodegroups

| Nodegroup | Holds | Where |
|---|---|---|
| `NodeProxyMgr` (default build) | `PatchMap*` per rank (`localPatchMaps[CkMyNodeSize()]`); a proxy tree node per patch | `src/ProxyMgr.h:426-471` |
| `NodePmeMgr` (CPU PME) | `ComputePmeMgr*` per rank (`mgrObjects[CkMyNodeSize()]`); raw pointers to pencil elements in hash tables. The pencil pointers are registered only under `USE_NODE_PAR_RECEIVE`, which needs CUDA/HIP plus `MEM_OPT_VERSION` | `src/ComputePme.C:692`, `701`; `681-683`; `118-120`; `4906`, `5009`, `5178` |
| `PatchData` (GPU) | `ComputeBondedCUDA*` and `CudaComputeNonbonded*` per rank; device buffers for GPU-resident mode | `src/PatchData.C:32-33` |
| `ComputeCUDAMgr` (GPU) | The per-device nonbonded and bonded GPU computes | `src/ComputeCUDAMgr.ci:4` |
| `ComputePmeCUDAMgr`, `ComputePmeCUDADevice` (GPU PME) | Device grids, pencil proxies | `src/ComputePmeCUDAMgr.ci:78`, `100` |
| `ComputeGridForceNodeMgr` | Grid-force data | `src/ComputeGridForceMgr.ci:28` |

Every pointer held in these nodegroups points to an object that never migrates: a rank-local group branch, a non-migratable pencil, or a NAMD compute owned by the nodegroup.

### 5e. Priorities, expedited and urgent sends

- There are 62 uses of `SET_PRIORITY` and `CkSetQueueing`. The priorities encode the step sequence and the phase (`src/Priorities.h`).
- `[expedited]` entry methods appear in `src/ProxyMgr.ci`, `src/ComputePmeMgr.ci`, `src/WorkDistrib.ci`, `src/ComputeMgr.ci` and `src/SynchronousCollectives.ci`.
- `CmiEnableUrgentSend` brackets PME and proxy sends.
- None of these names a PE, so nothing needs rebuilding.

### 5f. Converse-level messaging for replicas

- `DataExchanger` registers raw Converse handlers (`src/DataExchanger.C:298-306`).
- It sends with `CmiInterSyncSendAndFree` and `CmiSyncSendAndFree`, always to PE 0 of a partition (`src/DataExchanger.C:41-81`).
- The replica commands are gated on `CMK_HAS_PARTITION` (`src/ScriptTcl.C:505`, `599`, `650`).
- The partition count and the PE-0 roles are fixed for the run.

### 5g. Threads and quiescence detection

- **Threads:** one Cth thread per home patch (`src/Sequencer.C:334`) and one controller thread on PE 0 (`src/Controller.C:394`). These are ordinary Cth threads; NAMD never moves them.
- **QD:** NAMD has 15 `CkStartQD` sites; the load-balancing step uses those listed in §1c.

---

## 6. Reductions

**NAMD's own reductions (`ReductionMgr` group).**

- **Sets:** `BASIC`, `MINIMIZER`, `PPROF_*`, `AMD`, `USER1`, `USER2`, `MULTIGRATOR` and `BASIC_GPURESIDENT` (`src/ReductionMgr.h:176-189`).
- **Tree:** data moves up a fixed PE tree with 4 children per node (`REDUCTION_MAX_CHILDREN`, `src/ReductionMgr.h:193`), built once in the constructor (`src/ReductionMgr.C:288-289`).
- **How many are open at once:** each set keeps results by sequence number (step). With several sets enabled, for example basic plus pressure profile, several NAMD reductions are open at the same time.

**Charm++ reductions (`contribute`):**

| Reduction | Where | When |
|---|---|---|
| `LdbCoordinator::ResumeFromSync` → `nodeDone` | `src/LdbCoordinator.C:114-115` | Inside the LB step, after the barrier |
| `WorkDistrib` → `doneSaveComputeMap` | `src/WorkDistrib.C:429-430` | Inside the LB step |
| `Node::traceBarrier` | `src/Node.C:1592` | Tracing only |
| PAPI | `src/Node.C:1650` | PAPI builds only |
| `SynchronousCollectives::allReduce`, plus a section reduction | `src/SynchronousCollectives.C:212`, `325` | GPU builds; every step in multi-process GPU-resident mode, which never balances |
| MSM timers and MSM section reductions | `src/ComputeMsm.C:413`, `436`, `2296`, `2434` | MSM runs only |

**Open at `AtLocalBarrier`:**

- No Charm++ reduction is open; both LB-related reductions begin after the barrier.
- NAMD's `REDUCTIONS_BASIC` for the step is already complete at PE 0 (§1d).
- Messages of other NAMD reduction sets may still be travelling between PEs; the QD phases cover them.

---

## 7. Checkpoint and restart

**Charm++ checkpoint/restart is not used.** Searched: `CkStartCheckpoint`, `CkStartMemCheckpoint`, `CkRestart`, `CkInRestarting`, `CmiMyRestart`, `CkCheckpoint`, `CkMemCheckPT`, `+restart`, `CMK_MEM_CHECKPOINT`.

**NAMD's own mechanisms:**

- **Restart files:** coordinates, velocities and the extended system, written every `restartfreq` steps (`src/Output.h:51-54`, `204-219`). Restarting means starting a new NAMD job that reads these files.
- **In-memory checkpoint for one simulation:** the Tcl commands `checkpoint` and `revert` (`src/ScriptTcl.C:2432-2434`). Each `HomePatch` copies its atom list (`src/HomePatch.C:5521-5535`).
- **Replicas:** `checkpointStore`, `checkpointLoad`, `checkpointSwap` and `checkpointFree` (`src/ScriptTcl.C:2436-2442`; `HomePatch::exchangeCheckpoint`, `src/HomePatch.C:5562`). These exchange data between Converse partitions.
- Both in-memory mechanisms rely on each patch staying on its PE, which holds because patches never move.

**Judgment:** NAMD is unlikely to want Charm++ checkpoints. Its groups hold raw pointers, its Sequencer and controller threads are plain Cth threads, and it has device state; none of these would be saved by pup.

---

## 8. GPU

### Builds and modes

- GPU code is compiled under `NAMD_CUDA` or `NAMD_HIP`.
- There are two run modes:
  - **GPU-offload**, the default for GPU builds.
  - **GPU-resident**, selected with `GPUresident on` (`src/SimParameters.C:813`, `3025-3030`).

### Device assignment

Device assignment is fixed at startup, per PE, in `DeviceCUDA::initialize` (`src/DeviceCUDA.C:164-511`).

- It uses each PE's rank within its physical node, the `+devices` list and `+ignoresharing`.
- The device count must be a multiple of the processes per physical node (`src/DeviceCUDA.C:312-321`).
- A master PE per device is chosen with `pe_sortop_diffuse` (`src/DeviceCUDA.C:372-437`).
- Static tables:
  - `deviceIDList[MAX_NUM_RANKS=2048]`, indexed by `CkMyRank()`;
  - `masterPeList[MAX_NUM_DEVICES=256]` (`src/DeviceCUDA.C:146-150`, `495-511`).
- `GlobalGPUMgr` keeps `peToDeviceIDMap`, `peToDeviceIndexMap` and `peToMasterPeMap`, each sized `CkNumPes()` (`src/GlobalGPUMgr.C:110-112`).

### Objects that own device buffers

| Owner | Kind |
|---|---|
| `ComputeCUDAMgr` → `CudaComputeNonbonded`, `ComputeBondedCUDA` | Nodegroup → NAMD compute objects (not chares) |
| `ComputePmeCUDAMgr`, `ComputePmeCUDADevice` | Nodegroups |
| `CudaPmePencil*` | Chare arrays, `setMigratable(false)` |
| `PatchData` | Nodegroup (GPU-resident) |
| `SequencerCUDA` | Plain C++ object on each master PE |
| `CollectiveDeviceBuffer` | Plain C++ object holding IPC or NVSHMEM buffers |

None of these migrates, and none has a pup routine.

### GPU-offload and load balancing

- Load balancing runs by default, but the GPU nonbonded computes are not registered as LB objects (`src/LdbCoordinator.C:268-276`; only `NAMD_MIC` registers them).
- Bonded computes go to the GPU by default (`bondedCUDA` defaults to `NAMD_BONDEDGPU_ALL`, `src/SimParameters.C:2793`).
- So in a typical GPU-offload run the balancer has no migratable compute, or almost none.
- A previous measurement (2026-09-21, STMV, 2 nodes, on UCX and on Reconverse) printed `LDB: Largest compute -1 load 0.000000` at every balancing step.
- GPU completion is polled by NAMD itself with `CcdCallFnAfter` and `cudaEventQuery` (`src/CudaComputeNonbonded.C:2796`, `2847`, `2876`; `src/ComputeBondedCUDA.C:2859`).

### GPU-resident mode

- No load balancing happens during dynamics (§1b).
- Multi-process GPU-resident mode requires `GPUresidentSingleProcess off`; the default is on (`src/SimParameters.C:815-816`).
- It requires CUDA, and across physical nodes it requires NCCL or NVSHMEM halo exchange (`src/SimParameters.C:5540-5552`).

### GPU-aware communication

All of it is outside Charm++:

- **NCCL:** `NAMD_NCCL`, enabled with `./config --with-nccl`; off by default (`config:180`, `374-375`; `src/NcclManager.C:25-32`).
- **NVSHMEM:** `--with-nvshmem` (`config:181`; `src/NvshmemManager.cu:72`).
- **cuFFTMp:** `--with-cufftmp`.
- **CUDA IPC:** `src/CollectiveDeviceBuffer.C:70-90`, `225`.

NCCL and NVSHMEM unique ids and CUDA IPC handles are exchanged through NAMD's `SynchronousCollectives`, packed as bytes. Charm++ carries no device data.

---

## 9. Assumptions that the PE, process or node count never changes

The last column is my judgment of whether the structure could be rebuilt at a load-balancing step if the runtime reported a new PE count.

| Structure | Depends on | Built | Rebuilt at an LB step today? | Could be rebuilt at an LB step |
|---|---|---|---|---|
| Home patch placement, `PatchMap::node(i)`, with each patch's Sequencer thread and LB handle (`src/WorkDistrib.C:1608`, `1068-1088`) | PE count, PE orderings | Startup | No | Needs new NAMD code: move patches with their atoms, threads and LB handles. `movePatch` exists only for startup. **Hard** |
| `ComputeMap::node(i)` (`src/WorkDistrib.C:2563`) | PE count | Startup, then every LB step | Yes | **Yes.** The strategy arrays are sized from `stats->nprocs()` on each call (`src/NamdCentLB.C:97-101`) |
| `cpuloads[CkNumPes()]`, shared by the balancer and the proxy tree (`src/NamdCentLB.C:31-35`, `src/NamdHybridLB.C:55-59`) | PE count | When the balancer is created | No | **Easy** (resize) |
| `LdbCoordinator` `processorArray[CkNumPes()]` on PE 0, `nStatsMessagesExpected = numNodes` (`src/LdbCoordinator.C:614-622`, `228`) | PE and node counts | First initialize | No | **Easy** |
| Hybrid-LB tree: `TwoLevelTree` or `ThreeLevelTree` from `CkNumPes()` and `hybridGroupSize` (`src/NamdHybridLB.C:72-79`). `hybridGroupSize` is computed from the PE count and the physical node size (`src/SimParameters.C:4490-4511`) | PE count, node size | Constructor | No | Requires re-creating the balancer group. **Moderate to hard** |
| Proxy spanning trees | PE and node counts | Startup and every LB step | Yes | **Yes**, while the process size stays the same. `NodeProxyMgr::localPatchMaps[CkMyNodeSize()]` (`src/ProxyMgr.h:453`) is sized by process |
| Whether the proxy spanning tree is enabled (`src/WorkDistrib.C:1126-1139`) | PE and node counts | Startup | No | **Easy** to re-decide |
| `ReductionMgr` PE tree (`src/ReductionMgr.C:288-289`) | PE count | Constructor | No | **Easy to moderate.** Recompute the tree; no NAMD Charm++ reduction is open at the barrier |
| `PatchMgr::combineMigrationMsgs[CkNumPes()]` (`src/PatchMgr.C:59-61`) | PE count | Constructor | No | **Easy** |
| PE orderings `peDiffuseOrdering` and `peCompactOrdering`, built once on `CcdTOPOLOGY_AVAIL` and guarded by `peOrderingInit` (`src/WorkDistrib.C:186-210`, `95-103`) | Topology | Startup | No | **Easy** to recompute, but every placement derived from them stays stale |
| CPU PME: tables sized `CkNumPes()` and `CkNumNodes()` (`src/ComputePme.C:764`, `899-910`), PME PE lists, pencil arrays with static insertion on fixed PEs (`1364-1392`), persistent handles (§3), FFTW plans | PE and node counts, topology | Startup | No | Requires destroying and re-creating all of PME. NAMD has no such code. **Hard** |
| GPU PME: `CudaPmePencil*` maps on the device master PEs; `ComputePmeCUDAMgr` nodegroup | Device master PEs | Startup | No | **Hard** |
| Device assignment: `DeviceCUDA` static tables and `masterPe` (`src/DeviceCUDA.C:146-150`, `300-437`, `495-511`); `GlobalGPUMgr` maps sized `CkNumPes()` (`src/GlobalGPUMgr.C:110-112`); `SynchronousCollectives` master-PE sections (`src/SynchronousCollectives.C:57-68`); NCCL and NVSHMEM communicators; IPC handles | PE ranks per physical node | Startup | No | **Hard** (CUDA contexts, streams and communicators) |
| Per-process tables sized `CkMyNodeSize()`: `PatchData` (`src/PatchData.C:32-33`), `ComputeBondedCUDA` (`src/ComputeBondedCUDA.C:92-94`), `CudaComputeNonbonded` (`src/CudaComputeNonbonded.C:635-648`), `NodePmeMgr::mgrObjects` (`src/ComputePme.C:692`) | PEs per process | Startup | No | Matter only if the number of PEs per process changes |
| `ParallelIOMgr` `outputProcFlags[CkNumPes()]` and the choice of input and output PEs (`src/ParallelIOMgr.C:295`, `1697`) | PE count | Startup | No | **Moderate** |
| Startup policy decisions from PE counts: `ldbUnloadZero` and `ldbUnloadOne` (`src/SimParameters.C:6152-6153`); `noPatchesOnZero` and `noPatchesOnOne` (`6195-6203`); the `useCkLoop` default (`2613-2618`); the `usePMECUDA` default (`1258`); pencils or slabs (`src/ComputePme.C:939-953`) | PE and node counts | Startup | No | Mostly a performance question. `noPatchesOnZero/One` name PE ids |
| PE 0 roles: the Controller thread (`src/Controller.C:394`); `CollectionMaster` on PE 0 (`src/BackEnd.C:231`); the balancer root; `ComputeMgr::updateComputes` must run on PE 0 (`src/ComputeMgr.C:148-151`) | PE numbering | Startup | No | **Hard**, if renumbering moved PE 0 to another process |
| Converse partitions (replicas) | Partition count | Startup | No | Out of scope |
| `CkLoop_Init()` (`src/BackEnd.C:228`) | PEs per process | Startup | No | Matters only if the number of PEs per process changes |

**Overall judgment.** For shrink or expand, NAMD would need a re-initialization path for patches, PME, devices and several fixed tables. Today a load-balancing step rebuilds only the compute map, the proxies and the proxy trees.

- **Likelihood that NAMD users try rescale soon:** low.
- **Expectation that it works because load balancing works:** low to medium. NAMD developers know that startup fixes the placement of patches, PME and devices.

---

## Table 1: features

| Feature | Used | How (one line) | file:line |
|---|---|---|---|
| Blocking AtSync load balancing | yes, by default; not in GPU-resident dynamics | NAMD's object manager calls `LBManager::AtLocalBarrier` after its own barrier; no `CkMigratable::AtSync` | `src/LdbCoordinator.C:681`; `157-177` |
| Own balancers and their base class | yes | `NamdCentLB : CentralLB` (default); `NamdHybridLB : HybridBaseLB` (`ldBalancer hybrid`); `NamdDummyLB : CentralLB` (helper inside hybrid) | `src/NamdCentLB.ci:5`; `src/NamdHybridLB.ci:20`; `src/NamdDummyLB.ci:5` |
| MetaLB | no | Searched `MetaLB`, `MetaBalancer`. The balanced objects are not `CkMigratable` | — |
| +LBAsync | no | Searched `LBAsync`. Sequencers and Controller are suspended for the whole step | `src/LdbCoordinator.C:638-660` |
| Timer load balancing (+LBPeriod) | no | `LBSetPeriod(1.0e-5)` exists only under `#ifndef LB_MANAGER_VERSION`, which is compiled out | `src/LdbCoordinator.C:57-59`, `148-150` |
| Manual load-balancing start | no | Step countdown in Sequencer and Controller; searched `CkStartLB`, `StartLB`, `TurnManualLBOn` | `src/Sequencer.C:7462-7470` |
| Shrink/expand or rescale | no | Searched `CkRescale`, `rescaleTo`, `ShrinkExpand`, `CkShrink`, `CkExpand`, `LBRescale`, `CcsRescale`, `+shrinkexpand` | — |
| Regions (`CkRegion` family) | no | Searched `CkRegion`, `CkTarget`, `CkCounter`, `CkPut`, `CkGet` | — |
| Zero-copy send API | no | Searched `nocopy`, `CkNcpyBuffer`, `CkSendBuffer` | — |
| Zero-copy post API | no | Searched `nocopypost`, `CkPostBuffer`, `CkMatchBuffer` | — |
| CkChannel | no | Searched `CkChannel`, `nocopydevice`, `CkDeviceBuffer` | — |
| Converse persistent channels | only under `CMK_PERSISTENT_COMM`: always on Reconverse; on classic only with the `persistent` build option | CPU PME pencil transposes; handles created lazily, never destroyed; destinations are non-migratable pencils | `src/ComputePme.C:108-116`, `4739-4891`, `5438-5439` |
| Disk checkpoint | no | NAMD writes its own restart files | `src/Output.h:51-54` |
| In-memory checkpoint | no Charm++; NAMD's own Tcl `checkpoint`/`revert` and replica checkpoints | Per-HomePatch atom copies | `src/HomePatch.C:5521-5535`, `5562` |
| GPU device data in pup | no | Only CUDA IPC handles and NCCL/NVSHMEM ids, packed as bytes in NAMD's allGather | `src/SynchronousCollectives.h:392-398` |
| Sections/multicast | yes, in GPU builds; MSM (`MSM on`) | `SynchronousCollectives` master-PE group section delegated to `CkMulticast`; MSM grid-cutoff array sections | `src/SynchronousCollectives.C:57-68`; `src/ComputeMsm.C:3152-3185` |
| CkLoop | yes (`USE_CKLOOP=1` by default, SMP builds) | PME FFTs and sends, GPU-offload bookkeeping, Colvars | `src/BackEnd.C:228`; `src/SimParameters.C:2613-2618` |
| Nodegroups | yes | `NodeProxyMgr`, `NodePmeMgr`, `PatchData`, `ComputeCUDAMgr`, `ComputePmeCUDAMgr`, `ComputePmeCUDADevice`, `ComputeGridForceNodeMgr` | `src/ProxyMgr.ci:105`; `src/PatchData.ci:3`; `src/ComputeCUDAMgr.ci:4` |
| Non-migratable objects | yes | Patches and non-self bonded computes registered with `migratable=0`; PME pencils use `setMigratable(false)` | `src/LdbCoordinator.C:354-356`, `453`; `src/ComputePme.C:4700`, `1387-1389` |
| State sized by the PE count | yes | PME tables, device tables, reduction tree, LB arrays, PE orderings (§9) | `src/ComputePme.C:899-910`; `src/DeviceCUDA.C:146-150`; `src/ReductionMgr.C:288` |

---

## Table 2: combinations

**Columns:**

- **Likelihood:** how often the combination occurs in real NAMD runs.
- **Ease:** how easy a fix or workaround in NAMD would be.
- **Expected:** how strongly NAMD developers would expect the combination to work because each feature works on its own.

All three columns are my judgment.

### Combinations NAMD relies on today

| Combination | Evidence | Likelihood | Ease | Expected |
|---|---|---|---|---|
| Object-manager LB (`RegisterOM`, `RegisterObj`, local barrier) + `CentralLB`/`HybridBaseLB` subclasses | §1a-1b; `src/LdbCoordinator.C:157-177`, `331-459` | Every CPU run and every GPU-offload run, by default | n/a | Very high. Any change to these `LBManager`/`CentralLB`/`HybridBaseLB` interfaces affects NAMD |
| Load balancing + non-migratable chare arrays as background load | PME pencils: `src/ComputePme.C:4700`, `1387-1389`; `src/NamdCentLB.C:602-608` | Every run that uses CPU PME pencils | n/a | High |
| Persistent channels + load balancing | Handles survive because neither end moves (§3a) | High on Reconverse: multi-node CPU runs and multi-node GPU-offload runs when pencils are chosen. Low on classic, which needs a `persistent` build | n/a | High |
| Persistent channels + CkLoop: a handle used on a helper PE that did not create it | `src/ComputePme.C:5441-5452` with `send_subset_*`; default `useCkLoop` 5 | High in SMP builds with large pencil counts | NAMD could create the handles per helper or skip them in subset sends. **Easy** | Medium. NAMD developers would not think about it. Reconverse falls back to an ordinary send (correct, no channel); classic behaviour is unclear (inference) |
| Load balancing + quiescence detection (5-6 QDs per balancing step) | `src/ComputeMgr.C:153-345`; `src/LdbCoordinator.C:738` | Every balancing step | n/a | High |
| Proxy spanning trees (NAMD's own) + compute migration | Rebuilt at each balancing step (`src/ComputeMgr.C:324-326`) | Multi-process SMP runs | Already handled by NAMD | High |
| Sections/CkMulticast on a group + GPU | `src/SynchronousCollectives.C:57-68` | Multi-process GPU runs | n/a | High; no migration is involved |
| Sections on chare arrays + possible migration (MSM) | `src/ComputeMsm.C:3152-3185`; pup compiled out (`src/MsmMap.h:29-30`) | Low: MSM is not the default | No migration happens. **Easy** to keep that way | Medium |
| GPU-offload + load balancing | Nonbonded GPU work is not registered; bonded work is offloaded by default (§8) | High (on by default) | Users already set `ldBalancer none` | NAMD developers expect it to be harmless, and it is |
| GPU-resident + load balancing | Never runs (§1b) | n/a | n/a | n/a |
| Converse partitions (replicas) + load balancing in each partition | `src/DataExchanger.C:41-81` | Replica-exchange runs | n/a | High |
| Raw-pointer nodegroups + load balancing | §5d: every pointer is to a non-migrating object | Every run | n/a | High |

### Combinations NAMD would want next (my inference)

| Combination | Evidence | Likelihood | Ease | Expected | Suggested matrix entry |
|---|---|---|---|---|---|
| Persistent channels + shrink/expand | Handles name fixed PEs and are never destroyed (§3) | Low near-term | **Hard.** NAMD would have to destroy the handles and rebuild PME | Low | Refuse rescale while persistent handles exist, with a message naming `CmiDestroyAllPersistent` |
| Object-manager LB + shrink/expand | §9 lists many startup-fixed structures | Low near-term | **Hard** | Low to medium | Refuse for applications whose balanced objects come from an object manager rather than arrays, or postpone |
| Object-manager LB + +LBAsync | §1d; `ResumeFromSync` drives NAMD's migration | Low | **Hard** (a NAMD redesign) | Low | Refuse with a message when a local-barrier client is registered |
| Object-manager LB + MetaLB | §1e; MetaLB samples come from `CkMigratable::AtSync` | Low | NAMD could make its period adaptive in `LdbCoordinator::initialize`. **Easy to moderate** | Low | Refuse or ignore with a message when `+MetaLB` is set and no `CkMigratable` uses AtSync |
| Object-manager LB + runtime `+balancer` | §1a; balancers run in turn | Low: no NAMD documentation suggests it | Trivial: do not pass it | Medium. A user may try it and expect it to work | Warn when an application creates its own balancer and `+balancer` is also given |
| GPU + load balancing with measured kernel time | GPU computes are not LB objects (§8) | Low | NAMD would have to register its GPU computes. **Moderate** | Low | Postpone |
| Zero-copy post API in PME or proxy messages | §4; the 2026-12-06 survey found no receive worth converting | Low | **Moderate** | Low | Postpone |
| Charm++ checkpoint/restart | §7 | Low | **Hard** | Low | Postpone |
