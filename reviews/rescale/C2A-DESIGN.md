# C2a design: the Charm++ side of a no-op rescale (shrink/expand step 8)

Written 2026-12-10 12:20 CST, before any code. Read-only work: nothing was built or run.

- Target: worktree `wt-c2a`, branch `rescale-c2a`, on recharm 66ef1e5c22 (reconverse pin 2171c94: R2a = reconverse#371, wording = #375).
- File:line references without a prefix are to that tree. "pse" is `origin/paw-atm26-shrinkexpand` at 9964e83312.
- Labels: [C] read in the code; [I] inferred, not built or run.
- Inputs: `PORT-PLAN-2026-12-09.md` (rows 7 and 9, "C2a"), `PLAN-2026-12-09.txt`, "Decisions in force" in `.claude/open-questions.md`, `ADITYA-ANSWERS-2026-12-09.md`, `ADITYA-PUSHES-2026-12-09.md`, reconverse `doc/internals/rescale.md` and README "No-restart rescale", and the persistentFamily session's facts of 12-10 (section 3.5).

One naming correction: the reconverse call is `CmiSetRescaleResumeHook` (`contrib/reconverse/include/converse.h:418`), not `CmiRescaleSetResumeHook`.

## 0. Summary of what this note proposes

1. A no-op rescale is an extra stage at the end of one CentralLB step: at the place where the step would resume its clients on every PE, every PE first goes through reconverse's rescale point (`ConverseCleanup`) and its survivor pass, and then the step resumes its clients exactly as it does today.
2. The rescale point is reached from a Converse handler, not from an entry method, because `ConverseCleanup` leaves by `longjmp` and skips everything Charm does after an entry method returns.
3. Four findings change the plan. Each is an open question in section 7.
   - **F1. The survivor pass cannot run `_initCharm` again as it is, and reconverse's handler replay makes skipping it impossible without one small reconverse addition.** Two ways out: (A) pse's way, run `_initCharm` again with guards, or (B) add a reconverse call that keeps the start function's handler registrations, and run a short survivor function instead. This note recommends (B).
   - **F2. A survivor needs no readonly or group broadcast, and the checkpoint managers are not needed.** In pse a survivor takes nothing from the broadcast except a second copy of the readonlies (pse `ckcheckpoint.C:1026-1175` [C]). The broadcast and `CkRecvGroupROData` move to C2c, where the newcomer needs them. The plan's "arm on `CkCheckpointWriteMgr`" is dropped.
   - **F3. recharm already counts element migrations in progress per PE** (`peMigrations`, `src/ck-core/ckcheckpoint.C:36-45` [C], added for disk checkpoints). The rescale point's migration check uses it. No new counter in `cklocation.C` is needed for that check.
   - **F4. "Contribute, then AtSync in the same entry method" is not postponed deterministically.** Handlers keep running during the LB step, so that reduction round normally completes before the rescale point. The plan's test expectation ("postponed at each step") is wrong; section 5 has a deterministic postponement test instead.
4. A Charm++ build with the option must still run several PEs per process, so a run asks to be rescalable with a command-line option (`+rescalable`); only then does `charm_main` call `ConverseInitRescalable`.

## 1. Scope

### 1.1 What a no-op rescale must do end to end in Charm++

A no-op rescale keeps every process and every PE number. C2a delivers:

1. **Build.** `-DSHRINKEXPAND=ON` (`--enable-shrinkexpand`) builds reconverse with `RECONVERSE_SHRINK_EXPAND=ON` instead of stopping at `CMakeLists.txt:292-293` [C]. `CMK_SHRINK_EXPAND` then comes from reconverse's `converse_config.h`.
2. **Start.** With `+rescalable`, `charm_main` (`src/ck-core/init.C:1986-1996`) calls `ConverseInitRescalable(argc, argv, _initCharm)` after `CmiSetRescaleResumeHook`. Reconverse refuses more than one PE per process at startup.
3. **Request.** A request on PE 0, by API (`CkRescaleRequest`) or by CCS (`set_bitmap`, `realloc`), is checked, recorded and announced to every PE. In C2a the only request accepted is "same size, every PE stays".
4. **Step.** The next CentralLB step that balances carries the request in its statistics and its decision, is resumed on every PE together, and ends at the rescale point instead of at `ResumeClients`.
5. **Checks.** Charm's entries in the rescale point's vote: reduction rounds open, reduction messages sent and handled, element migrations started and finished, migration holds. A failed check postpones the rescale point on every PE; the step then resumes its clients and the request stays pending for the next step.
6. **Survivor pass.** `_initCharm` runs a short survivor path that keeps all Charm state.
7. **Resume.** PE 0 broadcasts the step's `ResumeClients`; every element gets `ResumeFromSync`.
8. **Exit.** An exit requested while a rescale point is ordered is held on PE 0 until the rescale point has been carried out or postponed.
9. **Deferral of `migrateMe()`** from the announcement until after the rescale (decision Q113), with the destination passed through a renumbering function that is the identity in C2a.
10. **A test program and CI lines** (section 5).

### 1.2 Left to C2b (shrink)

- `CmiRescaleRequest` with a real keep vector; the availability vector as the keep bitmap (#4449's decided vector).
- Renumbering: `CkRescaleOldPeToNew` backed by `CmiRescaleOldPeToNew`; the departed-destination warning for a deferred `migrateMe`.
- Resets that only a membership change needs: `CkLocMgr` (cache, homes, `informHome`), reduction trees and `gcount = lcount`, `TopoManager` and `_topoTree`, QD's tree and carried count (R17), `CentralLB::statsMsgsList`.
- The check after the step that leaving PEs are empty; holds on leaving PEs.
- Refusal while persistent-family regions or targets are live.

### 1.3 Left to C2c (expand)

- The newcomer path: `+newcomer`, the readonly, group and nodegroup broadcast from PE 0 (`CkPupROData`, `CkPupGroupData`, `CkPupNodeGroupData`), `CkRecvGroupROData`.
- The expand refusal backed by `CmiRescaleWaitingNewcomers()`. C2a has the refusal's place in the request check, behind a function that returns "enough".
- R19 if it is not done earlier (section 6, C2a-0), R10 if the expand test needs it, the populate round.

### 1.4 Not ported at all (unchanged from the plan)

`flushForDoomedExit`, `worldGen`, `kidsSeen`, `eraMixedRound`, the settling window, the R15 repair, and pse's collective gate (R16). C2a also does not port: the rescale through the exit protocol (`CkCleanup`, `StartExitMsg`, `_rescaleExitRepointHandlers`, pse `init.C:511-524`), `+restart` added to the argument list (pse `init.C:2240-2265`), `lb_in_progress` and `bufferRealloc` (pse `LBManager.h:294-339`), `WillIbekilled` and `StartCleanup` (pse `CentralLB.C:1569-1585`).

## 2. The sequence

New code is in new files `src/ck-core/ckrescale.{h,C}` unless another file is named.

### 2.1 Startup (first pass)

1. `charm_main` scans `argv` for `+rescalable`. If present (and the build has the option): `CmiSetRescaleResumeHook(_ckRescaleResumeHook)`, then `ConverseInitRescalable`. Otherwise `ConverseInit` as now (`init.C:1993`).
2. `_initCharm` (`init.C:1394`), first pass, unchanged except for three additions, all on rank 0 of a rescalable run:
   - register the rescale-point handler: `CmiAssignOnce(&_rescalePointHandlerIdx, CmiRegisterHandler(_rescalePointHandler))`, next to the other registrations at `init.C:1535-1553`. It is registered in every build so handler indices do not depend on the option;
   - `CmiRescaleSetPointCheck(n, kinds, names, _ckRescalePointCheck)` with the entries of section 2.5;
   - nothing else. `CkpvAccess(_buffQ)` already outlives startup (`init.C:1496`; `_initDone` deletes only the init vectors, `init.C:862,882` [C]).

### 2.2 The request, on PE 0

`CkRescaleRequest(int targetNumPes, const char* keep, const CkCallback& reply)` in `LBManager` (PE 0 only; aborts elsewhere, as `set_avail_vector` does under #4449). The CCS handlers `set_bitmap` and `realloc` unpack their payloads (pse `manager.C:131-175`) and call it; the reply callback sends the CCS delayed reply.

Checks, each with a reply text and no state change when it fails:

| Refused when | Reason |
|---|---|
| the build lacks the option, or the run was not started with `+rescalable` | no landing point |
| the exit has started on PE 0 (`_exitStarted`, `init.C:256`) | reconverse aborts when a rescale is armed after the exit |
| the request names PE 0 as leaving | plan section 1.3 |
| C2a only: any PE leaves, or `targetNumPes != CkNumPes()` | membership change arrives with C2b and C2c |
| an expand with too few newcomers | decision Q112; the function returns "enough" until C2c |
| `+LBAsync` (`LBManager.C:440`), `+LBPeriod` (`LBManager.C:339`) | elements are not held at an AtSync step |
| the current balancer is not a CentralLB (TreeLB, DistributedLB) | the step-to-rescale-point code is in CentralLB only |
| `CMK_MEM_CHECKPOINT` builds | not examined |

When accepted, PE 0:

1. records `{seq, targetNumPes, keep, reply}` as the pending request (`seq` counts requests; a newer request replaces a pending one, and the replaced request's reply says "superseded");
2. broadcasts `LBManager::RescaleArmed(seq)` to every PE. From its delivery a PE defers `migrateMe()` (section 2.8). This is the moment "armed" in decision Q113.

No reply is sent yet. The reply is sent at the first outcome: "carried out at step N", or "postponed at step N (entry name); still pending".

### 2.3 The AtSync step

The request travels in the same messages as the step's sync-resume bit [C for the existing fields]:

| Existing field for `sync_resume` | Added field |
|---|---|
| `CLBStatsMsg::sync_resume`, set at `CentralLB.C:440` from `LBManager::stepSyncBit()` | `CLBStatsMsg::rescale_seq`, nonzero only in PE 0's message, from PE 0's pending request |
| `CentralLB::statsSyncResume`, `CentralLB.C:642-643` | `CentralLB::statsRescaleSeq` on the deciding PE |
| `LBMigrateMsg::sync_resume` (`BaseLB.h:312`), set at `CentralLB.C:985`; copies at `:1824` | `LBMigrateMsg::rescale_seq` |
| `LBScatterMsg::sync_resume` (`BaseLB.h:270`), `CentralLB.C:1044,1109,1137` | `LBScatterMsg::rescale_seq` |
| `lbmgr->setStepSyncResume()` at `CentralLB.C:1284,1302` | also `lbmgr->setStepRescale(seq)`, and `setStepSyncResume()` whenever `rescale_seq != 0` |

Consequences:

- A request that reaches PE 0 after PE 0 built its statistics for a step waits for the next step. This replaces pse's `lb_in_progress` and `bufferRealloc`.
- The step is a sync-resume step on every PE, so the persistent-family rule "an owner migrates only at a step resumed together" sees it as one (`LBManager.h:364-383`).
- A step that does not balance (`QueryBalanceNow` false, `CentralLB.C:199-202`) has no decision and takes no rescale. With one PE (`CkNumPes() == 1`, the same lines) there is never a decision: `InvokeLB` on PE 0 sets `setStepRescale(seq)` itself when a request is pending.
- These structs are the ones #4449 changes (`BaseLB.h`, `CentralLB.h` hunks [C]). C2a's CentralLB PR goes after #4449 merges.

### 2.4 Migrations complete; the step orders the rescale point

`CentralLB::MigrationDoneImpl` (`CentralLB.C:1464-1531`) runs on each PE when its arrivals of the batch are in. Its final-batch part ends, at `CentralLB.C:1517-1524`, with either a `contribute` whose target is `ResumeClients` on every PE (sync resume) or a local `ResumeClients`. The change is in that `if`:

```
if (lbmgr->stepRescale() != 0)
  contribute(CkCallback(CkReductionTarget(CentralLB, RescaleStepDone), thisProxy[0]));
else if (lbmgr->takeSyncResume(balancing)) ...   // as now
```

- The `contribute` is required, not a convenience. A PE must not enter `ConverseCleanup` before every PE has installed its arrivals: a PE at the rescale point runs no handler, so an element whose emigration from it is still deferred by a migration hold would never leave, the destination would never finish the step, and the job would wait in the rescale point's first barrier, which the 120 s limit does not cover (`rescale.md`, "The time limit").
- The batch boundary at `CentralLB.C:1474-1479` is untouched: only the final batch reaches this code.
- `RescaleStepDone()` runs on PE 0 when the reduction completes, so the CentralLB group's own round is closed on every PE.

`CentralLB::RescaleStepDone()` on PE 0:

1. If the exit has started on PE 0, or the request was superseded or withdrawn: `thisProxy.ResumeClients(balancing)` and return.
2. Otherwise set `rescalePointOrdered` (PE 0, in `ckrescale.C`), remember `balancing`, and call `CkRescaleOrderPoint(seq, firstAttempt)`: a `CmiSyncBroadcastAllAndFree` of a plain Converse message `{seq, numOld, numNew, firstAttempt, keep bytes}` with handler `_rescalePointHandlerIdx`. It is not a Charm message and is not counted for quiescence.

### 2.5 The rescale point and Charm's checks

`_rescalePointHandler(void* m)`, on every PE:

1. copies the fields to file-scope variables and frees the message (the handler must not hold the message or a C++ object with a destructor across `ConverseCleanup`; README "Starting and rescaling");
2. on a first attempt for this `seq`: `CmiRescaleRequest(NULL, CmiNumNodes(), CmiNumNodes())`. A retry of the same request does not call it again, so PE 0's postponement warning stays "once per request" (`g_postponeWarned` is cleared only there, `rescale.cpp:196` [C]);
3. `CmiSetRescalePending(1)`;
4. `int r = ConverseCleanup();`
5. if `r == CMI_RESCALE_POSTPONED`: section 2.6. Otherwise the call does not return.

`_ckRescalePointCheck(long* v)` fills Charm's entries. It only reads; it sends nothing.

| # | Kind | Name | Value on this process | Source |
|---|---|---|---|---|
| 0 | OPEN | `reduction rounds` | number of `CkReductionMgr` branches (groups and array managers, found with `isReductionMgr()`, `ckreduction.h:571`) and `CkNodeReductionMgr` branches with `inProgress`, or a non-empty `msgs`, `futureMsgs` or `futureRemoteMsgs` (`ckreduction.h:424-435, 595-616`) | new accessor in `ckreduction.C` |
| 1 | PAIR | `reduction messages` | sent: messages one reduction manager sent to another (`RecvMsg` `ckreduction.C:680,2166`; `ReductionStarting` `:460,511,519`; `AddToInactiveList` `:497`; `LateMigrantMsg` `:612`; `MigrantDied` `:330`; the barrier messages `:1096-1145`). done: the same messages handled | two new per-PE counters in `ckreduction.C` |
| 2 | PAIR | `element migrations` | `peMigrations.started`, `peMigrations.finished` | existing, `ckcheckpoint.C:36-45`; needs an accessor |
| 3 | OPEN | `migration holds` | number of local `CkLocRec` with `migrationHolds > 0` | new per-PE count, section 3.5 |

Six of the eight longs of `CMI_RESCALE_POINT_MAX` are used.

- Entry 0 counts rounds open now, not managers that ever completed a round (plan change 4).
- Entry 1 is what finds a round that is closed on the sender and not yet started on the receiver: a partial result that has arrived at the parent and has not run is in a queue, the child's manager shows the round finished, and the parent's shows nothing. This is the case pse's gate bug 3 names ("a completed round's subtree message may still be climbing the tree", R16). A missed counting site makes the two sums differ for ever; the failure is a rescale that is always postponed, with the entry named in the warning, not a wrong rescale.
- Entry 2 [C]: `started` is counted at `CBase::migrateMe` (`charm++.h:471`), at the send of the element (`cklocation.C:5118`), at a deferral by holds (`:2790`) and at a posted balancer move (`:3034`). `finished` is counted at `ckEmigrateCounted` (`ckarray.h:383-387`), at the install (`cklocation.C:5372`, or `:4040` when zero-copy gets were active), at the resume handler (`:2769`), at the posted-move handler (`:3175`) and when a record with a deferred migration dies (`:2678`). A migration deferred by holds is therefore already "in flight" for this entry (decision "migration holds count as in flight").
- Entry 3 covers a hold with no migration pending: a zero-copy or region transfer in flight, which reconverse's message counts do not see (`rescale.md`, "Sends the counts do not cover").
- Where the rescale point is ordered makes entries 2 and 3 true for the balancer's own moves. They are for `migrateMe` calls already in flight when the request was announced, for transfers started by chares that are not held, and for a defect in the ordering.
- The runtime's own reductions: the step's statistics, the batch releases (`CentralLB.C:1008`) and the `contribute` of 2.4 are complete when `RescaleStepDone` runs. MetaLB's statistics reduction under `+MetaLB` was not examined [I]; section 5 has a line for it.

### 2.6 The postponement path

`ConverseCleanup` returns `CMI_RESCALE_POSTPONED` on every PE in the same collective. Each PE's handler then calls `CmiSetRescalePending(0)`, so that an exit between this step and the next does not meet a pending rescale (`rescale.md`, "Exit against the rescale point"), and returns to the scheduler. PE 0 additionally:

1. clears `rescalePointOrdered` and replays an exit request it held (section 2.9);
2. prints, under `+LBDebug`, the number of steps this request has been postponed (reconverse has printed the warning with the entry's name, once per request);
3. sends the request's reply if it has not been sent ("postponed at step N; still pending");
4. broadcasts `thisProxy.ResumeClients(balancing)`: the step ends as an ordinary sync-resume step.

The request stays recorded on PE 0 and announced on every PE. PE 0's statistics of the next step carry it again.

### 2.7 The survivor pass: what `init.C` must and must not do

After the jump, reconverse calls the resume hook and then `ConverseInit` again, which calls the start function, `_initCharm`, with a fresh copy of the first pass's arguments (`rescale.md`, "The survivor pass of a PE").

**The resume hook** `_ckRescaleResumeHook(int pass)`, before `ConverseInit`:

- points `_charmHandlerIdx` and `_bocHandlerIdx` at `_bufferHandler` (`init.C:496-500`) with `CkNumberHandler`. From here until the end of the survivor path a Charm message that runs is queued in `_buffQ`. In a no-op rescale nothing between the hook and the end of the survivor path polls the scheduler, so the queue normally stays empty [I]; C2b needs the window, because there a PE that has finished its resets can send to one that has not.
- sets no other flag. pse's hook reset `_exitStarted`, `_mainDone` and the exit flag (pse `init.C:2207-2236`) because its rescale went through the exit protocol; C2a's does not.

**The handler replay is the constraint (finding F1).** On a survivor pass, registration k of the start function gets index base + k and must be of the same function as on the first pass; fewer registrations by the end of the start function abort (`convcore.cpp:1496-1520, 1560-1578` [C]). On PE 0 the first pass's count includes everything registered until `_initCharm` returns, mainchare constructors included (`init.C:1905-1919`). The registrations are spread over `CcsBuiltinsInit`, `initQd` (`init.C:1294-1296`), `init.C:1535-1553`, `_ckModuleInit` (`ck.C:2442-2445`), `CkPersistentInit` (`ckpersistent.C:2094-2096`), `initEMNcpyAckHandler` (`ckrdma.C:1929-1931`), the device handlers (`init.C:1591-1604`), `init_memcheckpt`, every `initnode` and `initproc` (`_ckArrayInit`, `ckarray.C:943-944`; `CkRegisterRestartHandler`; AMPI's; the program's), and `CmiInitCPUAffinity`/`CmiInitCPUTopology`.

- **Option A: run `_initCharm` again with guards (pse, `_reuseRegistrationStateOnRestart`).** Every function above runs again and must do nothing but register. Needed: a guard at each allocation and assignment in `_initCharm` (`init.C:1492-1528`: `_groupTable`, `_groupIDTable`, `_numGroups`, `_buffQ`, `_nodeGroupTable`, the locks, `_coreState`, `_initdone = false`, `_charmEpoch = 0`), in `initQd` (R17: a new `QdState` loses pending requests and makes every later detection hang), and in each module's init; an audit of about 35 runtime initcalls [C: `grep initnode|initproc` over `src/ck-*/*.ci`], of which at least `LBManager::initnodeFn` (`LBManager.C:570-579`: clears `avail_vector`, allocates a second `_expectedLoad`; this is R19's mechanism) and `_propMapInit` (`cklocation.C:1561-1580`) reset state; every `CcdCallOnCondition`/`CcdCallFnAfter` in an init function guarded (Ccd callbacks are kept); and a rule for programs that their initcalls run again at every rescale and must not reset state. No reconverse change.
- **Option B: keep the registrations (recommended).** A reconverse addition (call it R2a-3, about 25 lines plus a `rescale_noop` mode):
  `void CmiRescaleKeepHandlers(int n)`: on a survivor pass, inside the start function, the next n registrations of the first pass's start function keep their index, their function and their table entry as `CmiNumberHandler` last left it (n < 0: all that remain); and `int CmiRescaleStartupHandlerCount(void)`. The survivor path calls `CmiRescaleKeepHandlers(-1)` and runs none of the functions above. A newcomer (C2c) runs the ordinary first pass, so its indices equal the survivors' first-pass indices. When R2b makes the topology gather run again after a membership change, the survivor path keeps the registrations before `CmiInitCPUAffinity`, calls it and `CmiInitCPUTopology` (which replay their own, as `rescale.md` describes), and keeps the rest; `_initCharm` records the two counts on the first pass.
  Cost: one reconverse PR and a pin bump before C2a-1.

**The survivor path of `_initCharm`** (with option B), at the top of the function:

```
if (CmiRescalePass() > 0) { _initCharmSurvivor(argv); return; }
```

`_initCharmSurvivor` does, in order:

1. `CmiRescaleKeepHandlers(-1)`;
2. `CkpvAccess(Ck_argv) = argv` (`init.C:1456`): reconverse has freed the previous pass's copy, and `CkGetArgv` (`ck.C:674-680`) would return freed memory;
3. `CkRescaleResume()` (section 2.10).

What the survivor path must not redo, and why each is safe to skip in a no-op [C for the line references]:

| Not redone | Where it is on the first pass | State after the jump |
|---|---|---|
| `CkpvInitialize`/`CksvInitialize` and the allocations | `init.C:1431-1528` | kept: same thread, same cells |
| handler registrations | list above | kept (option B) |
| `_parseCommandLineOpts`, `_registerInit`, the `_register*` calls, `CkRegisterMainModule`, `_registerDone` | `init.C:1634-1717` | registration tables kept; the generated `_register` functions are one-shot |
| `enumerateInitCalls` | `init.C:1711` | initcalls not run again |
| readonlies | `_sendReadonlies`, `init.C:1305-1369` | kept in every process; no `RODataMsg`, no `_numExpectInitMsgs` count, no `_initDone` |
| groups and nodegroups | created in mainchare constructors or `_initDone`, `init.C:947-972` | kept; `_groupTable`, `_nodeGroupTable`, `_numGroups`, `_numNodeGroups` untouched |
| mainchares | `init.C:1905-1925` | kept; `_mainDone` stays true |
| `faultFunc` (`+restart`) | `init.C:1866-1876` | not called; C2a adds no `+restart` to the arguments |
| `initQd` | `init.C:1286-1300` | `QdState`, its counters and pending `CkStartQD` requests kept (R17 does not arise) |
| `CmiInitCPUAffinity`, `CmiInitCPUTopology`, `TopoManager_init/reset`, `_topoTree` | `init.C:1764-1783` | kept: no membership change. C2b rebuilds them |
| the three `CmiBarrier()` | `init.C:1729-1733` | skipped on every process alike |
| `_TRACE_BEGIN_COMPUTATION`, `traceCharmInit`, `initCharmProjections`, `CkMessageWatcherInit` | `init.C:1572-1581, 1735-1740` | tracing continues |
| `hapiInit`, `CkRdmaDeviceInit`, `CkDeviceChannelInit` | `init.C:1591-1605, 1803-1810` | kept; device channels refuse a rescale (plan 1.3) |
| `CmiIpcInit`, `CmiMakeIpcManager` | `init.C:1611-1613, 1812-1828` | reconverse refuses a rescale with a shared-memory pool |
| `_exitStarted`, `_exitcode`, `_exitCodeSent` | `init.C:256-262` | untouched: the rescale does not use the exit protocol |

### 2.8 Deferral of `migrateMe()` (decision Q113)

- A program's `migrateMe(toPe)` is `CBase::migrateMe` (`charm++.h:469-473`), which sends the element `ckEmigrateCounted(toPe)` (`ckarray.h:383-387`), which calls `ckEmigrate`. The balancer's moves do not use this path (`CkLocRec::recvMigrate` and `takeDeferredMove`, `cklocation.C:2998-3058`). The deferral is therefore in `ckEmigrateCounted`: if a rescale is armed on this PE (`LBManager::RescaleArmed` was delivered), record `toPe` in the element's record (`CkLocRec::rescaleDeferredTo`, new, `cklocrec.h`) instead of calling `ckEmigrate`. The element stays and keeps running. `CkMigrationFinished()` is still called there, so a deferred `migrateMe` is not "in flight" for entry 2.
- The field is packed with the record when the balancer moves the element in the rescale step (`cklocation.C`, the record's part of the migration message), so the deferred move follows the element. This is the one `cklocation.C` change of the deferral, and it is next to `CkLocMgr::emigrate` and `pupElementsFor`, which persistentFamily's PR B changes.
- After the rescale has been carried out, or the request is withdrawn or superseded with no successor, each PE issues its deferred moves in `LBManager::ResumeClients` (`LBManager.C:1264-1298`), after `CkSyncBarrier::resumeClients()`: `rec->migrateMe(CkRescaleOldPeToNew(toPe))`. `CkRescaleOldPeToNew` is the identity in C2a. Issued there, the move is an ordinary anytime migration of an element that is no longer held, and its `ResumeFromSync` reaches it through the location manager.
- A `migrateMe` in flight when the announcement arrives lands normally; if it has not landed at the step, entry 2 postpones the rescale point (once, in practice).
- **Rule to state in the manual (from persistentFamily):** a deferred `migrateMe` of an element that owns regions or counters with origins on other objects aborts when it is issued, as the same call does without a rescale, because owners migrate only at load balancing steps (M2a); a program destroys those regions first.
- While a request stays postponed, the deferral continues (open question 5).

### 2.9 Exit against the rescale

Reconverse's rule: one PE orders exit and rescale (`rescale.md`, "Exit against the rescale point"). In Charm++ that PE is PE 0, where every `CkExit` arrives as a `StartExitMsg` (`init.C:267-277, 697-711`).

- PE 0 does not order a rescale point after its exit has started (2.4, step 1).
- `_exitHandler`, case `StartExitMsg` and `ExitMsg`, on PE 0: while `rescalePointOrdered` is set, keep the message and return. `CkRescaleResume` (carried out) and the postponement path (2.6) hand it back to `_exitHandler`.
- Hazard [I]: `CkExit` on the calling PE runs a nested `CsdScheduler(-1)` (`init.C:1200-1203`). If that PE called `CkExit` from a threaded entry method, the rescale-point message runs inside a user-level thread and reconverse aborts (`rescale.cpp:238-241`). Proposed: in a rescalable run, `CkExit` called from a user-level thread suspends the thread (`CthSuspend`) instead of running the nested scheduler. From a non-threaded entry method the jump abandons that entry method's frame, which never returns in any case (open question 6).

### 2.10 The resume and `ResumeFromSync`

`CkRescaleResume()`, on every PE, at the end of the survivor path:

1. clears the PE's step-rescale mark and, when the carried-out request is the announced one, the armed mark;
2. calls the per-module reset functions with the old and new PE counts. In C2a each is empty or an identity (section 3); they exist so that C2b adds bodies, not call sites;
3. `_processBufferedMsgs()` (`init.C:887-900`): points `_charmHandlerIdx` back at `_processHandler` and delivers `_buffQ`; and `CkNumberHandlerEx(_bocHandlerIdx, _processHandler, ...)` as `init.C:851`;
4. on PE 0: clears the pending request and `rescalePointOrdered`, replays a held exit request, sends the request's reply ("carried out at step N"), and broadcasts `CentralLB::ResumeClients(balancing)`.

`CentralLB::ResumeClients` (`CentralLB.C:1538-1553`) then runs on every PE as at the end of any sync-resume step: `LBManager::ResumeClients` (`LBManager.C:1264`) takes posted moves, advances `resume_epoch`, clears `step_sync_resume`, and calls `CkSyncBarrier::resumeClients()` (`cksyncbarrier.C:243-252`), which calls `reset()` and then every client's function: `ResumeFromSync` of every element. A PE that receives the broadcast before it has finished its survivor path queues it in `_buffQ` and delivers it in step 3.

Because the clients are resumed by the step's own `ResumeClients`, the sync barrier needs no rescale-specific reset in C2a, and R8 (clients never released after `resetForRescale` cleared `startedAtSync`) cannot occur: `startedAtSync` stays true from `checkBarrier` (`cksyncbarrier.C:220`) to `resumeClients`, across the rescale.

## 3. Charm state: kept, reset or rebuilt

"Kept" means C2a writes no code for it and section 5 tests that it survives. The C2b/C2c column says what a membership change will need; it is not C2a work.

### 3.1 `src/ck-core/init.C`

| Variable | C2a | C2b / C2c | R |
|---|---|---|---|
| handler slots `_charmHandlerIdx`, `_bocHandlerIdx` (`:170,173`) | repointed to `_bufferHandler` in the resume hook, back to `_processHandler` in `CkRescaleResume` | same | |
| `_buffQ` (`:215`, allocated `:1496`) | kept; drained in `CkRescaleResume` | pse drops balancer messages found in it (pse `init.C:905-935`); not needed here, since the step's messages are complete before the rescale point [I] | |
| `_initdone`, `_numInitsRecd`, `_charmEpoch` (`:213-214,224`), `_numExpectInitMsgs`, `_triggersSent` | kept (`true`, final count, 1) | a newcomer sets them through its own startup | |
| `_groupTable`, `_groupIDTable`, `_numGroups`, `_nodeGroupTable`, `_nodeGroupIDTable`, `_numNodeGroups` (`:204-220`) | kept | newcomer: unpacked from PE 0's broadcast (C2c, nodegroups included, decision Q115) | |
| readonly tables and values (`_readonlyTable`, `_readonlyMsgs`) | kept | newcomer: `CkPupROData` | |
| `_mainDone` (`:187`), `_mainTable` objects | kept | | |
| `_exitStarted`, `_exitcode`, `_exitCodeSent` (`:256-262`) | untouched; new: a held exit message on PE 0 | same | |
| `CpvAccess(_qd)` (`initQd`, `:1286`) | kept | tree rebuilt, counts carried, round in flight cancelled | R17 |
| `CkpvAccess(Ck_argv)` (`:1456`) | **reset** to the pass's argv | same | |
| `_topoTree` (`:1781`), `TopoManager` | kept | **rebuilt** (`TopoManager_reset`, clear the spanning-tree cache) | |
| `_myStats`, `_msgPool`, `_coreState`, `_ckout`, `_ckerr` | kept | | |
| `faultFunc`, `_restartDir` (`:290-291`) | not used | newcomer path decides in C2c | |

### 3.2 `src/ck-ldb`

| Variable | C2a | C2b / C2c | R |
|---|---|---|---|
| `_expectedLoad` (`LBManager.C:568,578`), `LastLBInfo::expectedLoad` (`LBManager.h:755`, set `LBManager.C:978`), written for `CkNumPes()` entries at `CentralLB.C:1389` | kept; the size is right in a no-op | **must become a vector sized where it is written** before any expand (heap overrun on pse). Applies to recharm (`ADITYA-PUSHES-2026-12-09.md`). Proposed as C2a-0 | R19 |
| `LBManager::avail_vector` (static, `LBManager.C:564`), `avail_vector_set`, `new_ld_balancer` (`LBManager.h:725-727`); `decided_avail` under #4449 | kept | resized and set to all-available for the new PE count (pse `LBManager.h:323-339`) | |
| `LBManager::mystep`, `resume_epoch`, `step_sync_resume`, `sync_resume_steps` (`LBManager.h:349-383`) | kept; `step_sync_resume` is cleared by the step's own `ResumeClients` | newcomer needs `mystep` and `resume_epoch` (CANOPIE26: the AtSync epoch) | |
| new: pending request, `armedSeq`, `stepRescale` | set and cleared as in section 2 | same | |
| `CentralLB::migrates_expected/completed`, `future_migrates_*`, `lbdone`, `lbCurBatch`, `lbCurNBatches` (`CentralLB.C:148-153, 1474-1498`) | kept: `MigrationDoneImpl` has reset them before the rescale point is ordered, and `ResumeClients` runs `CheckMigrationComplete` as usual. pse needed `flushStates` (pse `CentralLB.C:140-175`) because its rescale left the step before `MigrationDoneImpl` | same | |
| `CentralLB::statsMsgsList` (allocated for `CkNumPes()` at `CentralLB.C:613-618`), `statsData` | kept | **freed and rebuilt** for the new PE count | |
| `CentralLB::cur_ld_balancer` | kept | must name a surviving PE | |
| `MetaBalancer` state | kept; not examined [I] | | |

### 3.3 `src/ck-core/cksyncbarrier.C`

| Variable | C2a | C2b / C2c | R |
|---|---|---|---|
| `startedAtSync`, `curEpoch`, `atCount`, `clients` and each client's `epoch` | kept; `resumeClients()` resets `startedAtSync` (`:243-252`) | newcomer needs `curEpoch` | R8 does not arise (2.10) |
| `rankNeedsKick`, `receivedFromLeft/Right`, `receivedFromRank0`, `isRank0pe`, `curKickEpoch` (`:22-34, 131-188`) | kept | neighbours are node numbers: `reset()` in `resumeClients` clears the flags; `rankNeedsKick` and `isRank0pe` need a check after renumbering | |

No `resetForRescale`, `clientsAwaitingResume` or `resumeClientsIfHeld` is ported in C2a.

### 3.4 `src/ck-core/ckreduction.C`

| Variable | C2a | C2b / C2c | R |
|---|---|---|---|
| `redNo`, `completedRedNo`, `inProgress`, `msgs`, `futureMsgs`, `futureRemoteMsgs`, `finalMsgs`, `adjVec`, `gcount`, `lcount`, the tree (`ckreduction.h:423-435, 593-616`) | kept; entry 0 requires no round open, entry 1 no manager message queued | tree **rebuilt**; `gcount = lcount`, correct because entry 2 holds (plan row 11); zero-contributor leaf | R15 replaced by entry 2; R16 not ported |
| inactive lists (`checkIsActive`, `:425-520`) | kept | a newcomer left with no elements after the populate round: recharm's #3947/#4192/#4234 handle an empty PE; port R10's two parts only if the expand test hangs | R10 |
| new: two per-PE counters of manager messages sent and handled | counted always in a rescalable run | same | |

### 3.5 `src/ck-core/cklocation.C`, `cklocrec.h`, `ckarray.h`, `ckcheckpoint.C`

| Variable | C2a | C2b / C2c | R |
|---|---|---|---|
| `peMigrations.started/finished` (`ckcheckpoint.C:36-45`) | kept; read by entry 2 | a leaving process takes its counts with it: sums must be equal before it leaves, which entry 2 gives | R15 |
| `CkLocRec::migrationHolds`, `pendingMigrateTo`, `resumePosted` (`cklocrec.h:65-67`) | kept | holds on leaving PEs postpone the shrink | |
| new: per-PE count of records with `migrationHolds > 0`, raised on 0 to 1 in `noteMigrationHold` (`cklocrec.h:76`) and lowered on 1 to 0 in `noteMigrationRelease` (`cklocation.C:2794-2797`), and when a record with holds dies | read by entry 3 | same | |
| new: `CkLocRec::rescaleDeferredTo` | section 2.8 | translated; departed destination warns | |
| location cache, home PEs, buffered location requests | kept | **rebuilt** on objid64 (plan row 12) | |
| `globalSpeeds` (`cklocation.C:1541,1563,1577`), sized `CkNumPes()` once | kept | same shape as R19; only `PropMap` reads it; resize or refuse `PropMap` in C2c | R19 (second site) |
| `CkArray` broadcast epochs (`bcastSendEpoch`, `storedBcasts`) | kept | pupped to the newcomer with the group (pse B1, "verified stale") | B1 |
| `CkCheckpointWriteMgr`, `CkCheckpointMgr` | not used by C2a | recharm computes `firstPE` per call (`ckcheckpoint.C:196`), so R18 does not arise | R18 |

Facts from the persistentFamily session (2026-12-10), used above:

- #4448 (step holds) changes 7 lines in `CkMigratable::ReadyMigrate`. Its zero-copy PR B changes about 20 lines in `cklocation.C` (`CkLocMgr::emigrate`, `callMethod`, `immigrateWithDevice`, `processAfterActiveRgetsCompleted`, `pupElementsFor`) and about 28 lines of post-API bookkeeping in `init.C`/`init.h`. Neither touches `init.C`'s start-up path, `ckcheckpoint.C`, `CentralLB.C`, `LBManager` or `cksyncbarrier`.
- `noteMigrationHold`/`noteMigrationRelease` are the one place that sees every hold (device channels, PR A's step holds, PR B's post gets), so the count of entry 3 covers all three users without code in each.
- Every hold ends when a transfer completes or an element lands, never on a later action of the program. A hold can therefore postpone a rescale point for about one transfer (one 16 MiB get or put, or one reply round trip).
- PR A's count check runs only at a blocking AtSync step, so it does not meet a deferred `migrateMe`.
- C2a's `cklocation.C` change goes after PR B; PR B's `emigrate` hunk is the nearest, and persistentFamily will show it before it goes up.

### 3.6 R-numbers at a glance

| R | Subject | In C2a |
|---|---|---|
| R8 | clients never released in hold mode | cannot occur: no barrier reset; the step's own `ResumeClients` releases them |
| R10 | a PE with no elements never announced it | C2c, only if the expand test hangs |
| R15 | `gcount = lcount` with an element in flight | replaced by vote entry 2 (existing counters) |
| R16 | collective gate | not ported; postponement, or the hybrid of section 4 |
| R17 | QD across a rescale | `QdState` kept untouched in a no-op; tree and counts in C2b |
| R18 | checkpoint writer's cached PE | not applicable on recharm |
| R19 | `expectedLoad` keeps its startup size | no fault in a no-op; fix as C2a-0 or in C2c |
| R20, R21 | GPU newcomer | not in the first deliverable; R21 does not apply to recharm |

## 4. Option: the reduction-round hybrid (Q116; Kale has not decided)

**In force:** a reduction round open at the rescale point postpones the rescale to the next AtSync step, with a warning.

**The hybrid as proposed:** at the step, keep delivering messages until the reduction rounds that were open when the step began have completed, with a time bound; if the bound passes or a new round opens, postpone as now.

**What already happens without it (finding F4).** The rescale point is ordered at the end of the step, and handlers run during the whole step. A round that needs nothing from a held element completes during the step. The rounds still open at the rescale point are of two kinds:

1. a round whose last messages are in a queue or on the network when the last PE finishes the step (entries 0 or 1 fail by a margin of microseconds to milliseconds);
2. a round that waits for a contribution from an element held in AtSync, or from code that runs after `ResumeFromSync`. No wait completes it.

**Implementation that fits the vote:** when `ConverseCleanup` returns postponed, PE 0 does not resume the clients at once. It orders the rescale point again after a short delay (a timer callback that sends the rescale-point message; the handler, not the callback, calls `ConverseCleanup`), while the clients stay held, until a time bound T has passed since the first attempt. Then it postpones as in 2.6. This needs no record of "the rounds open at step start": kind 1 is gone by the second attempt, and kind 2 lasts until T. About 30 lines in `ckrescale.C`. Reconverse prints its warning once per request, so retries print nothing more.

Risks:

- **A program of kind 2 pays T at every step** while a request is pending, with every chare held. With T = 100 ms and a step every few seconds this is a few percent; it must be bounded and stated in the manual.
- **Each retry is a full flush** (two rounds of barrier and allreduce per attempt), on every process.
- **PE 0 cannot tell kind 1 from kind 2**, nor a reduction entry from a migration entry: `ConverseCleanup` returns only "postponed"; the entry's name is in reconverse's warning text. Telling them apart needs a small reconverse addition (return the failing entry's index).
- **Chares that are not held keep running during T** and can open new rounds, so the wait may never see a quiet moment; T bounds it.
- **The result callback that starts the next round** (the case in `SLACK-aditya-reduction-gate-2026-12-10.txt`): Main receives a sum and broadcasts the next iteration; the held elements cannot contribute. The hybrid ends at T for that program at every step. Aditya's answers to those three questions are not in yet.
- **The snapshot variant** (record each manager's open round number at step start and wait only for those) needs a job-wide agreement that those rounds completed, which is a reduction or one more vote entry per manager; it does not fit eight longs.

Recommendation: ship C2a without the hybrid, and add the retry later if the postponement of kind 1 shows up in practice. Kind 1 costs one step of delay, not a missed rescale.

## 5. Test plan

### 5.1 The program: `tests/charm++/rescale/rescale.C`

One mainchare, one chare array `Cell` that uses AtSync, one group and one nodegroup that hold a per-branch counter, one readonly. Each iteration: every element updates a value from its neighbours' messages and contributes it; Main receives the sum, compares it with the value computed analytically for that iteration, and broadcasts the next iteration; an element calls `AtSync()` at the start of an iteration every `-lb` iterations (jacobi2d-iter's structure, which Aditya confirms has no open round at the hold point). Requests are made by Main through the API at the iterations given with `-at`. The balancer is one that moves elements (RandCentLB, GreedyRefineCentralLB), so migrations happen in the rescale step.

Checks in every mode, failing with `CkAbort`:

- every sum equals the analytic value (no message lost or run twice);
- on every PE, `CmiRescalePass()` equals the number of rescales the mode expects, read through the group;
- every element's `ResumeFromSync` count equals its `AtSync` count;
- the group's and nodegroup's counters and the readonly are what they were before the rescale; `CkNumPes()` is unchanged;
- `CkWallTimer()` does not go backwards across a rescale;
- an array broadcast and a group broadcast sent by Main right after the reply are each received once per element or branch;
- a `CkStartQD` callback requested before the request fires after the rescale (R17's symptom);
- the run ends through `CkExit(0)` with exit status 0.

| Mode | What it does | Expected |
|---|---|---|
| default | requests at three iterations | 3 rescales carried out, no postponement line |
| `-withhold` | at the first step after each request, element 0 contributes for the current round only from `ResumeFromSync` | per request: exactly one postponement (the warning names `reduction rounds`), carried out at the next step. Deterministic: the round cannot complete while element 0 is held |
| `-sameentry` | every element contributes and calls `AtSync()` in the same entry method | sums correct, every request carried out or postponed and then carried out; the count of postponements is not checked (finding F4) |
| `-migrateme` | after the request's announcement has reached every PE (a group broadcast ordered after it), one element calls `migrateMe(p)` | the element is still on its PE at the step, `ckJustMigrated` has not run; after the rescale it is on PE p (or on the PE the balancer chose and then p); the rescale is not postponed |
| `-migrateme-early` | an element calls `migrateMe(p)` and Main calls the low-level `CkRescaleOrderPoint` from the same iteration, without a step | postponed, the warning names `element migrations`; the retry is carried out |
| `-hold` (after persistentFamily's PR B) | an element has a zero-copy get of 16 MiB in flight when the step ends | at most one postponement naming `migration holds`, then carried out |
| `-exit` | Main calls `CkExit(0)` in the iteration of a request, before the step | clean exit, status 0, no abort |
| `-exitrace` | a non-zero PE calls `CkExit(0)` from a threaded and from a plain entry method while the rescale point is ordered | carried out or postponed, then clean exit; no abort |
| `-raw` (C2a-1, before the LB code exists) | no AtSync; Main waits for QD and calls `CkRescaleOrderPoint` | carried out; all state checks pass |
| `-supersede` | a second request before the step | the first reply says superseded; one rescale |

Refusal lines, one each, checked for the message and the exit status (as lbsweep's `-evacuate refused` line does): no `+rescalable`; `+rescalable` with two PEs in one process (reconverse's startup error, status 1); `+LBAsync`; `+balancer TreeLB`; a request that removes a PE (until C2b); a request that names PE 0.

### 5.2 Lines and where they run

One PE per process, so a line with N PEs is N processes: `TESTRUN_PROCS=N $(call run, ./rescale +pN +rescalable ...)` (the `RUN_PROCS` idiom of `tests/charm++/load_balancing/lbsweep/Makefile:157-159`). Such lines start lcrun in the single-process tier too.

| Lines | CI (Linux, new job built with `--enable-shrinkexpand`) | Mac (local, one lcrun at a time, lcrun lock) | Delta |
|---|---|---|---|
| `+p1` default, `-raw`, `-withhold`, refusals | yes | yes | |
| 2 and 4 processes: default, `-raw`, `-withhold`, `-sameentry`, `-migrateme`, `-migrateme-early`, `-exit`, `-supersede` | yes | yes | yes |
| 3 processes: default, `-withhold` | yes | yes | yes |
| `-exitrace`, 4 processes, 20 repetitions | no (timing; run before each PR) | yes | yes |
| `-hold` | after PR B | after PR B | |
| 6 processes on 2 and 3 nodes: default, `-withhold` | no | no | yes |
| `+MetaLB` default, 4 processes | no until it has passed 20 times | yes | yes |
| CCS: `set_bitmap` and `realloc` same-size through a client | no (needs a client process) | manual | manual |
| the whole `TEST_DIRS` list in the option-on build, both tiers | proposed (open question 9): reconverse runs its whole suite with the option on, and the option adds bookkeeping to every program's first pass | | |

The macOS CI job gets the `+p1` and 2-process lines; the Windows job has no communication backend, so `+p1` only.

## 6. PR split

Order: reconverse first, `init.C` next, checks, then the LB step, then CCS and the manual, `cklocation.C` last. Sizes are added lines with tests [I].

| PR | Content | Files | Size | Depends on |
|---|---|---|---|---|
| **C2a-0** (independent; any time) | R19 port: `LastLBInfo::expectedLoad` becomes a vector sized where it is written; `_expectedLoad` removed | `LBManager.C/.h`, `CentralLB.C:870,1389,1836` | about 40 | nothing. Can instead go into C2c |
| **R2a-3** (reconverse; only with option B) | `CmiRescaleKeepHandlers`, `CmiRescaleStartupHandlerCount`; `rescale_noop -keep`; `rescale.md` and README | reconverse `convcore.cpp`, `converse.h`, `tests/rescale_noop` | about 80 | Kale's answer to question 1 |
| **pin bump** | `contrib/reconverse` to R2a-3 | 1 file | | R2a-3 |
| **C2a-1** the landing | `SHRINKEXPAND` passes `RECONVERSE_SHRINK_EXPAND=ON`; `+rescalable` and `ConverseInitRescalable` in `charm_main`; the resume hook; `_initCharmSurvivor`; `ckrescale.{h,C}` with `CkRescaleOrderPoint`, `_rescalePointHandler`, `CkRescaleResume` (no checks yet); the exit hold and the `CkExit` change; test `-raw`, `-exit`, the two startup refusals; the CI job | `CMakeLists.txt`, `buildcmake`, `init.C`, `ckrescale.*`, `tests/charm++/rescale/`, `reconverse-ci.yaml` | about 350 | pin bump |
| **C2a-2** the checks | `CmiRescaleSetPointCheck` registration; entries 0, 1 and 2: the open-round accessor and the two message counters in `ckreduction.C/.h`, the accessor for `peMigrations`; postponement return path in the handler; tests `-migrateme-early`, and `-raw` with a withheld contribution | `ckrescale.C`, `ckreduction.C/.h`, `ckcheckpoint.C/.h`, test | about 200 | C2a-1 |
| **C2a-3** the request and the step | `CkRescaleRequest`, the refusals, `RescaleArmed`, supersede and reply; `rescale_seq` in `CLBStatsMsg`, `LBMigrateMsg`, `LBScatterMsg`; `setStepRescale`; the `MigrationDoneImpl` hook and `RescaleStepDone`; the postponement continuation and the `+LBDebug` line; tests default, `-withhold`, `-sameentry`, `-supersede`, the LB refusals | `LBManager.C/.h/.ci`, `CentralLB.C/.h/.ci`, `BaseLB.h`, `ckrescale.C`, test | about 300 | C2a-2; **#4449 merged** (same structs) |
| **C2a-4** CCS and the manual | `set_bitmap` and `realloc` handlers with delayed replies, registered from `LBManager` init so a job without a CentralLB replies with the refusal; `examples/charm++/shrink_expand/client.C` (recharm has no such directory today [C]); manual: the rules for reductions, migrations, exit, `+rescalable` | `LBManager.C` or a new `manager.C`, example, `doc/charm++/manual.rst` | about 200 | C2a-3 |
| **C2a-5** migrations (last) | the deferral of `migrateMe` (`ckEmigrateCounted`, `CkLocRec::rescaleDeferredTo`, its pup, the issue loop in `LBManager::ResumeClients`, `CkRescaleOldPeToNew`); the hold count and vote entry 3; tests `-migrateme`, `-hold` | `ckarray.h`, `cklocrec.h`, `cklocation.C`, `LBManager.C`, `ckrescale.C`, test | about 180 | C2a-3; **persistentFamily's PR B merged** (its `emigrate` and `pupElementsFor` hunks are next to this change) |

Notes:

- C2a-1 and C2a-2 touch none of the files persistentFamily's #4448 or PR B change except `init.C`, where PR B's 28 lines are post-API bookkeeping, not the start-up path.
- Core-runtime PRs: `/pr-angles` before each is marked ready (standing rule).
- C2a-1 to C2a-3 are the PRs needed for "a rescale at an AtSync step, every chare held, no restart". C2a-4 and C2a-5 can be reviewed in parallel with R2b.
- If Kale chooses option A in question 1, R2a-3 and the pin bump disappear and C2a-1 becomes two PRs: the guards in `_initCharm` and the module inits (about 250 lines over about 15 files, `ckpersistent.C` among them), then the landing.

## 7. Open questions for Kale, ranked

1. **Survivor pass: option B (keep the handler registrations; one small reconverse PR and a pin bump first) or option A (run `_initCharm` again with guards, as pse does)?** Recommended: B. A needs guards in every module's init and an audit of about 35 runtime initcalls, makes every program's initcalls run again at each rescale, and is where R17 and R19 came from on pse. B's cost is a reconverse addition that changes a design reviewed in #371 (the replay stays for layers that do run again, such as the topology gather). C2a-1 cannot start before this is answered.
2. **No survivor broadcast and no checkpoint manager in C2a (finding F2).** The plan lists "`CkRestartMain`'s broadcast, `CkRecvGroupROData`'s survivor path" and "arm on `CkCheckpointWriteMgr`" under C2a. This note moves the broadcast to C2c (newcomers only) and reaches the rescale point from a Converse handler ordered by PE 0. Confirm, since it changes plan rows 7 and 9.
3. **`+rescalable` as the opt-in.** A build with the option must still run several PEs per process, and `ConverseInitRescalable` refuses them. Is a command-line option acceptable, and is this the name? (Alternative: rescalable whenever the job has one PE per process, which reconverse cannot know before `ConverseInit` parses `+pe`.)
4. **Q116, the hybrid** (section 4). Recommended: not in C2a; add the bounded retry later if needed. Also note finding F4: a program that contributes and calls AtSync in one entry method is usually rescaled, not "never rescaled"; the manual text of the plan needs that correction.
5. **A deferred `migrateMe` while a request is postponed step after step.** Keep deferring until the rescale is carried out or withdrawn (this note), or issue the deferred moves at each postponed step's resume? The first can hold a move for ever in a program that always has a round open; the second puts a migration in flight near the next step. And: should the deferred destination follow the element when the balancer moves it in the rescale step (this note: yes, one pupped field), or be dropped with a warning?
6. **Exit while a rescale point is ordered** (2.9): PE 0 holds the exit request until the rescale point is carried out or postponed, and in a rescalable run `CkExit` called from a threaded entry method suspends the thread instead of running a nested scheduler. Acceptable?
7. **R19 now (C2a-0, about 40 lines, independent) or with C2c?** Recommended: now; it is a fix to a latent overrun that only an expand reaches.
8. **Refusals in C2a.** This note refuses `+LBAsync`, `+LBPeriod`, non-CentralLB balancers and `CMK_MEM_CHECKPOINT` builds at the request. Should C2a also refuse while persistent-family regions or targets are live and while device channels exist (the plan puts these refusals in C2b/C2c), or allow them in a no-op, where nothing is renumbered and entry 3 covers transfers that take a hold?
9. **CI.** A new Linux job built with `--enable-shrinkexpand` that runs `tests/charm++/rescale`; should it also run the whole `TEST_DIRS` list in both tiers, as reconverse does with its option on?
10. **The CCS reply** is sent at the first outcome (carried out, or postponed and still pending), not at acceptance. A client therefore waits up to one LB period. Acceptable, given reconverse#366 (a silent client stalls PE 0)?
11. **Vote size.** C2a uses 6 of 8 longs. C2b will want more (live persistent regions, QD's carried count). Raise `CMI_RESCALE_POINT_MAX` in R2b?
12. **`+MetaLB`.** Not examined. Test it in C2a-3 and refuse it if it fails, or refuse it from the start?

## Addendum 2026-12-10 15:33: PE-count-sized state found in the C2a-0 review

From the review of #4453 (scratchpad c2a0-review.md). For the expand step (C2c), and for any survivor pass whose PE count changes:
- `LBManager::decided_avail` (#4449): sized in `LBManager::init()` (LBManager.C:656), read and written at the current `CkNumPes()` every step (`setDecidedAvail`, LBManager.C:1012-1014; `InitiateScatter`, CentralLB.C:1050). Resize when the PE count changes. Not on Aditya's branch, so his known-issues list does not cover it.
- `CentralLB::statsMsgsList` (CentralLB.C:633-637): allocated once at `CkNumPes()`. Aditya's `CentralLB::flushStates` frees it and `statsData` at a rescale; port that.
- `LBManager::avail_vector` (class static): re-run of `initnodeFn` resets it to all available and leaks a lock (LBManager.C:567-574). The survivor pass must not re-run it (option B keeps registrations; check initnode re-runs separately).
- HybridBaseLB's tree (`span`, `statsMsgsList[nChildren]`) is built at construction: refuse Hybrid balancers at the request (already refused: non-CentralLB).
- `TempAwareRefineLB::procFreqPtr`: sized once; not checked.
- `cklocation.C` `globalSpeeds`: leaks per initnode re-run; `PropMap` keeps its old map (C2a-5).

## Addendum 2026-12-10 20:57: from the application survey (GUIDELINES-feature-combinations-ANALYSIS-local-apps.md)

- **Section reductions are not seen by C2a-2's check.** `CkMulticastMgr` is not a `CkReductionMgr`, so an open section reduction would cross the rescale point undetected. C2a-2 must either count CkMulticastMgr reduction rounds too (another OPEN entry) or refuse a rescale while any section reduction is open. Also: section trees are not rebuilt for elements that stay put (inference; check for C2b).
- **Elements with usesAtSync=false that the balancer still moves** (SpECTRE: one AtSync element, all others usesAtSync=false). The rescale step must handle elements that never call AtSync: they are moved by the decision but never paused. State the rule (they must be quiet at the step, or refuse) in C2a-3.
- **Non-migratable elements on a leaving PE** are common (miniApps leanmd Cells by default, Enzo-E's root block, MiniMD and unionfind elements pinned implicitly): C2b's refusal must name them clearly; its likelihood goes up to high.
- **The manual rule wording:** "no reduction open at AtSync" is too strict for kripke and leanmd (contribute, then AtSync in the same continuation, which normally completes before the rescale point, finding F4). Word it as "no reduction round that still needs a contribution made after ResumeFromSync".
- **migrateMe between steps from a production balancer** (Enzo-E): covered by the Q113 deferral while a rescale is armed.

## Addendum 2026-12-10 21:0x: from the SpECTRE/Enzo-E survey (GUIDELINES-feature-combinations-ANALYSIS-spectre-enzo.md)

- **The Q113 deferral can deadlock with Enzo-E's balancer.** Enzo-E's "balance" method calls migrateMe() outside any step and waits until every block arrived before its next AtSync. Deferring from the moment a rescale is armed would make the program wait for arrivals that wait for the AtSync step. Proposed revision (Q137): defer only from the start of the LB step (the element's AtSync, or the step's ProcessAtSync on its PE) to the rescale point; a migrateMe made between the arm and the step proceeds normally and is counted as in flight by C2a-2's check.
- **Default balancer:** SpECTRE and Enzo-E both end up on TreeLB (Enzo-E links -balancer TreeLB; SpECTRE takes recharm's default). The Q132 non-CentralLB refusal will hit both: its message must name a CentralLB replacement (e.g. +balancer GreedyRefineCentralLB), and TreeLB support for rescale moves up in priority.
- **Messages sent from pup, destructors and migration constructors during the step** (SpECTRE observer registration in pup; Enzo-E's destructor and migration constructor): the rescale point's message counts cover them only if they are sent before the flush; they are, since the step's migrations complete before the rescale point. Note in the manual.
- **Insertion/deletion x rescale:** not covered by Q132's refusal list. Both AMR codes keep insertion out of the LB step (separate quiescence-separated phases); refuse a rescale while insertions are pending (an array not yet doneInserting, or creations in flight), or state the rule.
- **SpECTRE's one-AtSync-element pattern** (all real elements usesAtSync=false, pulled into the step by the sync barrier): the rescale step must evacuate such elements too (the decision moves them; they never pause). Same as the earlier addendum's item.

- 21:1x: Q137 decided as proposed above: defer migrateMe() only from the start of the LB step to the rescale point (C2a-5 implements this).

## Addendum 2026-12-10 23:5x: notes from #4453's review and Kale
- `lastLBInfo.expectedLoad` values are uninitialized unless `+LBPrintSummary` (createMigrateMsg never fills `m->expectedLoad`; only ApplyDecision's printSummary block does), and the scatter path (`ProcessMigrationDecision`) never writes the vector. Any rescale PR that reads expected loads must fill the message every step and cover the scatter path (Ritvik, #4453).
- Kale (note only, no change now): the availability vector (`LBManager::decided_avail`, and the per-process `avail_vector`) holds one char per PE; it can be a bit per PE, and since every PE holds the same decided vector it can be one copy per process instead of one per PE.
- Kale (note only, 2026-12-11): the expected loads need not be doubles. A normalized quantity, for example the fraction of the step's time interval, stored as a 16-bit integer, has enough resolution: finer resolution does not change any decision, and loads are inherently noisy. Together with one copy per process, this shrinks the per-step decision message and the per-process state.

## Addendum 2026-12-11: coordination with persistentFamily's PR B (zero-copy post API rules)

- PR B lands before C2a-2. PR B adds no counter or warning in cklocation.C; it only calls `CkLocRec::noteMigrationHold`/`noteMigrationRelease`. Its own counts are post-local (`PostPe::counts`, ckrdma.C, read only by tests).
- PR B has a post-only warning: `postPoll` in ckrdma.C prints one line (element and entry method in flight) when a record's migration has been deferred by post transfers longer than `+zc_post_warn_seconds`. C2a-2's shared warning in CkLocRec's deferral (naming the hold kinds) can replace it; PR B's line may stay for the entry-method detail.
- PR B's cklocation.C edits: `CkPostPackElement` after `ckAboutToMigrate` in `emigrate`; `CkPostPupElement` in `pupElementsFor` under `isMigration()`; `CkPostMigrationResumed` in `_migrateResumeHandler`; a debug assert in `~CkLocRec`. persistentFamily sends the `emigrate()` hunk before its PR (relevant to C2a-5).
- Rescale with a program that keeps posting: the rescale vote may keep seeing holds > 0; postponement to the next AtSync step with a persistence warning is the intended bound (G4). PR B's manual says a rescale waits for post transfers in flight, as a migration does.

## Addendum 2026-12-11 (b): Kale's two spirals (persistentFamily Q75)

- Supercomputer spiral (now): regions, counters, posts at blocking AtSync with a chosen balancer, plus disk checkpoint. No +LBAsync, no MetaLB.
- Cloud spiral (later): shrink/expand, +LBAsync, migrateMe. Regions and counters get a message-based mode there (CkPut becomes a message to the owner element by element id and region id; CkGet a request and reply; forwarding through the location manager; no holds, access updates or teardowns), on whenever +LBAsync, rescale or MetaLB is enabled, or by option.
- For C2a: the planned refusal of regions at the rescale request stays until the cloud turn; the message mode then replaces the refusal (not holds). Region messages in message mode are ordinary Charm++ messages, so the rescale point's flush and quiescence already cover them. Posts keep PR B's per-transfer hold, which C2a-2's hold count covers.

## Addendum 2026-12-11 (c): stale resume overwrites a newer migration target (persistentFamily finding)

cklocation.C `noteMigrationRelease` / `_migrateResumeHandler` / `deferMigration` (recharm + PR B). An element's migration to p1 is deferred by a hold; the last release posts resume R1 (toPe p1); before R1 runs a new hold is raised and a second request (`migrateMe(p2)`) is deferred with `pendingMigrateTo = p2`; R1 then runs `emigrate(rec, p1)`, which defers again and overwrites p2. The element ends at p1, not p2; with `ReadyMigrate(false)` `lbCheckWaitRelease` runs twice. Counts and QD stay balanced. Existed on #4448 through device-channel holds; PR B makes it reachable in CPU-only programs. Handling for C2a-5: the rule "a later migration request while one is pending replaces it", with the resume handler skipping a resume whose toPe differs from the record's current pendingMigrateTo (and running lbCheckWaitRelease once).

## Addendum 2026-12-11 (d): PR B's cklocation.C hunks (at 70d89dd02d) against C2a-5

Five hunks: `~CkLocRec` CkPostRecGone (debug assert); `_migrateResumeHandler` CkPostMigrationResumed after resumeDeferredMigration when the element stayed (`pendingMigrateTo == -1 && !resumePosted`); `flushLocalRecs` CkPostRemovalScope; `pupElementsFor` CkPostPupElement (migration only); `emigrate` CkPostPackElement loop after ckAboutToMigrate. No conflict with C2a-5: its deferral is in ckEmigrateCounted with `rescaleDeferredTo`, before emigrate. The stale-resume skip (addendum c) goes before resumeDeferredMigration and composes with hunk 2 (a skipped resume leaves pendingMigrateTo set, so posts stay held back). A migrateMe deferred to the rescale point is not "pending" in pendingMigrateTo's sense: posts are not held back for it, and its post holds still block the rescale vote (G4 postponement).

## Addendum 2026-12-11 (e): Converse persistent channels at the rescale request

NAMD's CPU PME uses Converse persistent channels (`CmiCreatePersistent`; reconverse `src/persist-comm.cpp`, RMA buffers on the destination PE), not CkChannel. Kale: the PME communication is expected to move to a region with several pieces; on supercomputers PME chares and patches do not migrate; elastic clouds are the cloud spiral's problem. For C2a-3's refusal list: refuse a rescale request while any persistent handle exists on any PE (a count in persist-comm, voted or checked at the request), with a message naming both features and the remedy (CmiDestroyAllPersistent before ordering, or run without +rescalable). Needs a reconverse accessor (count of live handles); pair it with the next reconverse pin bump.

## Addendum 2026-12-12: PR B merged (charm#4467, cadf8b6c34)

PR B is on recharm. Ritvik's review moved `IrrGroup::CkAddThreadListeners` to `Chare::CkAddThreadListeners` and made `CkMigratable::CkAddThreadListeners` unconditional: nodegroup threads and array threads without LB now carry `CkChareThreadListener`, which pops the object on suspend. This makes #4458's nested-scheduler check (`CkActiveObj() != nullptr && !_ckInCkExit()`) accurate for those threads too (a suspended threaded entry no longer leaves its object on the stack). The cklocation.C hunks are as reviewed (addendum d). #4458 merges cleanly with recharm after #4467 (git merge-tree, 12-12 16:58). C2a-2 and C2a-5 now stack on recharm + #4458.
