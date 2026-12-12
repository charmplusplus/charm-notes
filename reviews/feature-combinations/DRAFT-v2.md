# Developing features that combine: guidelines (draft, revised 2026-12-11)

Draft from Kale's remarks of 2026-12-10, after shrink/expand, the persistent family (regions, counters, targets), the zero-copy post API, CkChannel, MetaLB and asynchronous load balancing (+LBAsync) began to interact. Revised 2026-12-11 from the combined analysis of the runtime and the applications, `GUIDELINES-feature-combinations-ANALYSIS-COMBINED.md` (its section 7 edits and section 4 matrix). Revised again 2026-12-11 after the persistentFamily session applied the guidelines to its PR B (zero-copy post API rules). Revised a third time 2026-12-11 after Ritvik's NAMD analysis (`NAMD-CHARM-FEATURES.md`) was added to the combined analysis. Earlier versions are kept as `GUIDELINES-feature-combinations-DRAFT-2026-12-10.md`, `GUIDELINES-feature-combinations-DRAFT-2026-12-11a.md` and `GUIDELINES-feature-combinations-DRAFT-2026-12-11b.md`.

## 1. The problem these guidelines address

- Each feature is sound alone. The work comes from combinations: a feature that must survive load balancing, load balancing that does not stop elements, a rescale in the middle of either.
- Review finds corner cases in the combinations. Each one, once fixed, brings its own tests, reviews and new corner cases, and most of the work of a PR goes there.
- Charm++ is production software. A combination we do not support must fail with a clear message at the point of use, not hang or lose data. Silently refusing to work is not an option, and neither is supporting every combination at once.

**Weighing NAMD's evidence (Kale, 2026-12-11).** NAMD is exceptional. It was co-developed with Charm++ and does not use all of Charm++'s features. For example, its "compute" objects are not chare arrays: it uses groups to build its own equivalent of chare arrays. Its evidence therefore weighs less for cells about how ordinary Charm++ programs combine features, and more for features only NAMD uses: Converse persistent channels (its PME pencils), and the object-manager interface of `LBManager`, through which it balances objects that are not array elements.

## 2. Rules

**G1. Declare the supported combinations before writing code.**
A design note (or the PR description) for a feature lists the other features it combines with, in four groups:

- supported: tested and documented;
- supported with a rule: the program must follow a stated rule; the note says what the runtime does when the rule is broken: "rule, checked" (it aborts), "rule, warned" (it cannot abort, but prints a warning naming the rule once the state persists; example, Q74 in PR B: no AtSync or migrateMe while a multi-buffer post message is only partly posted), or "rule, unchecked" (nothing);
- refused: the runtime aborts or refuses with a message that names both features and what to do instead;
- not yet considered: meant to be treated as refused until someone decides, but most such combinations have no check in code, so in practice they run unguarded. The note marks such an entry "not considered, unchecked". This shows which entries need a refusal check; G2's judgment (likelihood, ease, orthogonality) ranks them.

Each entry describes the code as merged. An entry that depends on an open PR names the PR (for example "planned: holds, #4448"). The manual entry of the feature carries the same list.

**G2. A corner case found in review is first classified, then handled.**

- In a supported combination: fix it in the PR, with a test that fails without the fix.
- In a combination that is refused or not yet considered: add or extend the refusal (one check and one message), file an issue that describes the case, and do not fix it in this PR.
- A refusal goes at the earliest point where both features are known: at startup or at the request when both are command-line or build options, otherwise at the first use. A refusal that can fire only in the middle of a step says so in the issue.
- A refusal is an abort, or a postponement that prints a message; it is never a silent drop or skip. Example (PR B): an in-memory checkpoint rollback while a post transfer is in flight aborts with a message naming both features. Making the rollback quiet instead, by skipping the transfer, would let the get write into memory that has been freed.
- If the refusal itself is expensive or impossible to detect, state the rule in the manual and say so in the issue; do not build machinery to detect it. The matrix records such a cell as "rule, unchecked", or "rule, warned" when the runtime can see that the state persists (G4), and the manual states what happens when the rule is broken.
- Pre-existing defects found in review are always filed as issues. Their priority is a judgment made consciously each time, on three things: how likely the case is in real programs, how easy the fix is, and orthogonality in Kale's sense: how strongly users will expect the combination to work because each feature works on its own (if A works and B works, users assume A with B works; the more natural that pairing, the higher the priority). Strictly orthogonal features would always work together; the judgment is about how far short of that a pairing may fall for now (Kale, 2026-12-10). Unlikely, hard and rarely-expected cases wait; likely, easy or commonly expected ones are fixed soon, in their own PR.

**G3. Prefer a rule plus an abort to machinery.**
When a case can be excluded by a rule a program can follow, state the rule, enforce it with a check that aborts or postpones with a warning, and stop. Build automatic handling only when a real application needs it.

A rule a program can follow attaches to a call the program makes. The program starts a migration when it calls AtSync or migrateMe; the runtime starts one under +LBAsync, or when a balancer moves elements that did not call AtSync (SpECTRE). A rule about the element's state at migration (for example "no transfer pending") can be followed only for migrations the program starts. For migrations the runtime starts, the feature needs a hold (G4) or a refusal. Examples:

- rules the runtime can check: "tear down regions before the rescale point"; "call set_avail_vector on PE 0"; "no reduction round that still needs a contribution made after ResumeFromSync" (leanmd and kripke contribute just before AtSync, and their rounds complete during the step, which is correct);
- rules only the application can follow: "state sized by the PE count is rebuilt by the application after a rescale" (nearly every application has such state; the rescale API therefore needs a callback in which the program rebuilds it or refuses the rescale); "a pup with side effects outside the element (registration, sending messages) tests `p.isMigration()` or `p.isCheckpoint()`".

**G4. Correctness first, then performance, in a fallback.**
When two features cannot both run at full speed, keep correctness and give up performance in a documented fallback. Examples:

- a transfer in flight holds a migration (migration hold) instead of aborting it: true today for CkChannel only; regions get it with #4448, point-to-point posts with PR B (broadcast and device posts carry no hold);
- a rescale postpones to the next AtSync step instead of carrying a reduction across the rescale point (planned).

The fallback must have a bound (it waits for one transfer, one step) and must print a warning if it persists; the warning comes from the shared mechanism (G9). The bound must not depend on a later action of the program unless that action is stated as a rule (G3) and the runtime warns when the hold persists (status "rule, warned"). Example of a stated dependence: a multi-buffer post transfer holds the migration until the program posts the remaining buffers, and the rule is Q74. Example of an unstated dependence, which deadlocks: Enzo-E calls `migrateMe` between steps and reaches AtSync only after every such element has arrived; if a pending rescale deferred those `migrateMe` calls until after the step, the moves would wait for the step and the step for the moves.

**G5. Develop in turns (spiral), each usable on its own.**
Each turn adds one combination to the supported set, with its tests and docs, and leaves the rest refused. A turn is finished when its supported set works on the machines we care about. The first turn of a feature covers the applications in the usage table (analysis section 2.1); a later turn starts when an application or a stated plan needs it. NAMD is in that table, but a first turn must cover it only for the features it uses (persistent channels, load balancing by object manager; see section 1); a first turn of another feature may refuse NAMD's way of balancing with a message. Example, shrink/expand:

1. rescale at a blocking AtSync step, with a CentralLB-derived balancer (including an application's own), no MetaLB, no +LBAsync. The turn states which elements must have joined the step, including programs in which one element calls AtSync and the balancer moves the others (SpECTRE), and whether elements that do not call AtSync are evacuated. Its refusal of TreeLB names a CentralLB replacement (for example `+balancer GreedyRefineCentralLB`), because Enzo-E and SpECTRE run TreeLB by default. Two more refusals are proposed for this turn from NAMD: a run with live Converse persistent handles (M33), and a run whose balanced objects come from an application object manager (M48);
2. an iteration-consensus trigger;
3. through MetaLB;
4. with +LBAsync.

Worked example: two spirals by deployment context (Kale, 2026-12-11; specific to the work under way, recorded here as an example of how these rules reduce the work). The features in progress were regions and counters, the zero-copy post API, shrink/expand, +LBAsync and MetaLB. Supporting all their pairs at once meant extending migration holds, access updates and teardowns to every way a migration can start. Instead:

- **Supercomputer/cluster spiral, first.** Regions, counters and posts at blocking AtSync with a chosen balancer, plus disk checkpoint (G6's simple mode). No +LBAsync and no MetaLB-style repeated AtSyncs. Holds are needed only at a step the program starts.
- **Cloud spiral, second.** Shrink/expand, +LBAsync and migrateMe. Here regions and counters use a different, simpler mechanism: CkPut is a message to the owner element and CkGet a request and reply, and messages in flight follow migrations through the location manager's ordinary forwarding. There are no holds, access updates or teardowns. This message mode is on whenever +LBAsync, rescale or MetaLB is enabled, or by an option. Every region test runs in both modes. The semantic differences are documented: a put lands when the owner handles it, and a sender's completion means "sent". Zero-copy regions under asynchronous migration come in a later turn, only if measurements show they are needed.

What the example shows:
- splitting by deployment context removed the pairs between the two groups from both spirals;
- in the harder context, a slower but simpler mechanism replaced extending the fast one (a G4 fallback chosen per run, not per transfer);
- the cells of the matrix that would have needed holds (MetaLB, +LBAsync, rescale and migrateMe with regions) stay refused until the cloud spiral, and then become "supported, message mode";
- one mechanism that already covers every migration kind (PR B's per-transfer hold for posts, G9) needs no second mode.

**G6. The production default is the simple mode.**
The simple mode is AtSync at a period the program chooses, often with its own balancer, plus disk checkpoint/restart. It is what applications do on supercomputers (ChaNGa calls AtSync every substep behind its own test; quinoa every time step; NAMD stops all its objects at its own barrier every 4000 steps by default, with its own CentralLB-derived balancer, and writes its own restart files instead of Charm++ checkpoints). New capabilities must not slow it down or change its behaviour, and each states its disk-checkpoint cell in its first turn. "Must not slow it down" is checked by measurement, and the PR reports it: for example, per-message pingpong time within noise at small message sizes, and AtSync step time with E elements per PE for several E. A functional review does not find such costs: PR B's review found about 150-350 ns added per post message, and table walks of O(E^2) per step. Many programs also separate phases by QD or a barrier (SpECTRE, Enzo-E); a capability may rely on that only if it says so. A capability for clouds or elastic runs (MetaLB at every iteration, +LBAsync, rescale) is opt-in and may refuse the heavy communication features until a later turn supports them.

**G7. Keep the combination matrix in one place.**
One table, in doc/internals (or the manual), with features as rows and columns. Each cell records four things: its status (G1's groups, or "planned" with the PR), where the check or the rule is (file or manual section), its test, and whether a CI job runs that test. The rows separate migrations by who starts them: the program (blocking AtSync, migrateMe) or the runtime (+LBAsync, a balancer that moves elements that did not call AtSync). The table has a row "elements stopped at the step", separate from "blocking AtSync", which names only how AtSync is called: quinoa `-n` calls AtSync and keeps computing, and SpECTRE's elements are moved without calling it. A program that balances objects which are not array elements, through `LBManager`'s object-manager interface (NAMD), has its own row. A feature whose variants differ in holds or checks has one column per variant: the post API has point-to-point, broadcast, node-level and device columns. A PR that changes a cell updates the table. Section 3 below is the first version.

**G8. Tests follow the supported set, not the space of all combinations.**

- Each supported cell has at least one test that runs in CI. Where CI cannot run it (GPU today: the CUDA job only builds), the cell names the substitute: the machine and command used, recorded in the PR template's site field.
- Each refused cell has one expected-abort test that checks the message (the `expect_abort` macro in `tests/charm++/persistent/Makefile` is the pattern). The refusal message names both features and the remedy. When that test needs a special build (syncft, CUDA) that no CI job runs it in, the cell names the substitute in the same way.
- Corner cases outside the supported set get an issue, not a test.

**G9. A hold or check goes in the shared mechanism, not in each feature.**
When several features need the same protection against migration, checkpoint or rescale, they use one mechanism in the location manager (today the migration hold, `CkLocRec::migrationHolds`), and the other subsystems read that one count. One hold for pending point-to-point post-API gets (PR B) then gives four cells at once (blocking AtSync, MetaLB, +LBAsync, rescale postponement). The warning for a hold that persists also goes there: CkLocRec's deferral of a migration prints, after N seconds, the kinds of hold still raised. CkChannel, regions and the post API then all get the warning, and no feature polls its own holds. Without this rule each feature adds its own pack-time check and the matrix gains a cell per pair.

## 3. Combination matrix (status in `rch:` 66ef1e5c22, 2026-12-10; planned cells from PR B and #4458, 2026-12-11)

From the combined analysis, section 4.2, where each note (M1-M42, P1-P9) gives the evidence, the check or the rule, the tests and whether CI runs them. Features are listed in its section 1. Notes M43-M48 and P10-P16, and the changes to M3, M5, M7, M17, M25, M31, M33, M34 and P7, are listed below the tables.

Status words: **supported**; **rule-checked** (rule, violation aborts); **rule-warned** (rule; the runtime cannot abort, but prints a warning naming the rule once the state persists); **rule-unchecked** (rule, no check); **refused** (abort with a message); **planned refusal** (decided, not in code); **refusal proposed** (recommended by the analysis, not decided); **plan** (supported in a planned turn); **by mechanism** (expected from the design, no test); **not cons., unchecked** (not considered, and no check in code: the combination runs unguarded); **—** (not examined). A status followed by "(PR B)" or "(#4458)" is planned in that open PR and not merged; the note gives the status in `rch:` today. Rows: the program starts the migration in "blocking AtSync" and "migrateMe"; the runtime starts it under "+LBAsync", and in "AtSync by 1 element" for the elements that did not call AtSync. "blocking AtSync" assumes every element calls AtSync and stops; the next two rows are the programs where that is not so. In "LB by object manager" (NAMD) the program stops its objects at its own barrier and moves them itself; the runtime moves only their load-balancing records.

| | MetaLB | +LBAsync | rescale | regions | post p2p | post bcast | post node | post device | CkChannel | pers. channels | disk ckpt | mem ckpt | GPU pup | timer LB | sections | insertion |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **blocking AtSync** | supported M1 | supported M2 | supported (#4458) M3 | rule-checked M4 | supported (PR B) M5 | rule-checked (PR B) M45 | — | not cons., unchecked M43 | supported M6 | by mechanism M7 | supported M8 | supported M9 | supported M10 | refused M11 | outside matrix M12 | rule-unchecked M13 |
| **migrateMe** | — | — | — | refused P3 | supported (PR B) M44 | rule-checked (PR B) M45 | — | not cons., unchecked M43 | — | — | — | — | — | — | — | — |
| **MetaLB** | | GPU yes; wall no M14 | planned refusal M15 | rule-checked M16 | by mechanism (PR B) M17 | — | — | not cons., unchecked M43 | by mechanism M18 | by mechanism M7 | by mechanism M19 | supported M20 | by mechanism M21 | not cons., unchecked M22 | — | — |
| **+LBAsync** | | | planned refusal M23 | refused M24 | by mechanism (PR B) M25 | — | — | not cons., unchecked M43 | supported M26 | by mechanism M7 | supported M27 | not cons., unchecked M28 | supported M29 | not cons., unchecked M22 | — | — |
| **rescale** | | | | planned refusal M30 | by mechanism (PR B) M31 | — | — | — | planned refusal M32 | refusal proposed M33 | supported (#4458) M34 | planned refusal M35 | not cons., unchecked M36 | planned refusal M37 | not cons., unchecked M38 | not cons., unchecked M39 |
| **AtSync by 1 element** | — | — | open M3 | refused M40 | rule via QD M41 | — | — | — | — | — | — | — | — | — | — | — |
| **AtSync, not stopped** | — | — | — | refused M42 | rule-unchecked M42 | — | — | — | — | — | — | — | — | — | — | — |
| **LB by object manager** | not cons., unchecked M46 | not cons., unchecked M47 | refusal proposed M48 | — | — | — | — | — | — | NAMD relies; no test M7 | — | — | — | — | — | — |

Pairs among the other features:

| Pair | Status | Test |
|---|---|---|
| regions x device memory | refused P1 | Mk:231 (CI) |
| regions x disk ckpt | rule-checked P2 | Mk:209-218 (CI) |
| regions x mem ckpt | not cons., unchecked | none |
| regions x subtree/Hybrid | refused P4 | Mk:194 (CI) |
| CkChannel x disk ckpt | rule-unchecked P5 | none |
| GPU pup x disk ckpt | supported P6 | none found |
| post p2p x disk ckpt | supported (PR B) P7 | ckdyn only |
| post x mem ckpt | refused (PR B) P10 | not recorded |
| post in ckAboutToMigrate | rule-checked (PR B) P11 | not recorded |
| partly posted x migration | rule-warned (PR B) P12 | not recorded |
| timer LB x AtSync | refused P8 | none |
| timer LB x others | not cons., unchecked | none (not in CI) |
| mem ckpt x LB since ckpt | refused P9 | syncft CI |
| rescale during startup | rule-checked (#4458) P13 | not recorded |
| rescale, nested scheduler | rule-checked (#4458) P13 | not recorded |
| rescale x runtime options | refused (#4458) P14 | not recorded |
| pers. channels x CkLoop | silent ordinary send P15 | none |
| own LB x `+balancer` | not cons., unchecked P16 | none |

Notes added or changed 2026-12-11 (the others are in the analysis, section 4.2):

- **Rescale row and column.** The cells marked "(#4458)" are for the no-op rescale of C2a-1 (a rescale that keeps the same PEs), planned in #4458. The other rescale cells are for a rescale that changes the PEs, which is still plan (turn 1).
- **M3** blocking AtSync x rescale: no-op rescale supported with a CentralLB balancer (#4458, test `-lb`); in `rch:` today, plan (turn 1).
- **M5** blocking AtSync x post p2p: supported with PR B (the pending get is a migration hold); in `rch:` today, rule-unchecked.
- **M17** MetaLB x post p2p: by mechanism with PR B (the same hold); in `rch:` today, rule-unchecked.
- **M25** +LBAsync x post p2p: by mechanism with PR B, test being added; in `rch:` today, rule-unchecked, and the rule cannot be followed.
- **M31** rescale x post p2p: by mechanism with PR B, once the rescale waits for migration holds (C2a-2).
- **M34** rescale x disk ckpt: no-op rescale supported and tested (#4458); in `rch:` today, not considered.
- **M7** persistent channels x load balancing (changed with NAMD): by mechanism. A handle names a destination PE, not an object, so the load-balancing mode makes no difference; a message for an element that migrated away from that PE is forwarded. NAMD is the only user: handles between PME pencil elements that never migrate, created at the first PME step, never destroyed, alive across every step; compiled into every NAMD build on reconverse. Rule for the manual, unchecked: create a handle to the PE of an object that does not migrate, or destroy and re-create it after the object moves. No test with a load-balancing step.
- **M33** rescale x persistent channels (changed with NAMD): refusal proposed. reconverse does not count persistent-channel sends at the rescale point and does not refuse them; NAMD's handles name PEs fixed at startup and are never destroyed. Proposed: refuse a rescale while any persistent handle exists, with a message naming `CmiDestroyAllPersistent`.
- **M43** device post x any migration: not considered, unchecked; device posts raise no hold. Issue #4459.
- **M44** migrateMe x post p2p: supported with PR B; this reverses Q57. In `rch:` today, rule-unchecked (the same rule as M5).
- **M45** post broadcast x migration: rule-checked with PR B: a broadcast post match still waiting when the element migrates aborts. Broadcast posts carry no hold.
- **M46** object-manager LB (NAMD) x MetaLB: not considered, unchecked, no user. MetaLB samples array elements at AtSync and would get no samples from NAMD's objects; NAMD's barrier is too costly to reach every step. Proposed: a startup message.
- **M47** object-manager LB x +LBAsync: not considered, unchecked, no user. NAMD's step deletes and re-creates computes and assumes that nothing runs. Proposed: refuse `+LBAsync` when a barrier client other than the location manager registers.
- **M48** object-manager LB x rescale: refusal proposed. NAMD's patches, PME and device tables are placed at startup and only NAMD can move them.
- **P3** regions x `migrateMe` / `ckMigrate`: refused (moved from the pairs table to the migrateMe row).
- **P7** post p2p x disk ckpt: supported with PR B; the checkpoint waits for post messages. In `rch:` today, not considered.
- **P10** post x mem ckpt: refused with PR B; the abort names both features (see G2).
- **P11** posting in `ckAboutToMigrate` when a match is waiting: rule-checked with PR B (Q72).
- **P12** AtSync or migrateMe while a multi-buffer post message is only partly posted: rule-warned with PR B (Q74). The migration is held until the program posts the rest, and the runtime warns once the hold persists.
- **P13** a rescale order during startup, or inside a nested scheduler: rule-checked with #4458.
- **P14** refused at startup with #4458, by reconverse#382: `+ipc`, `+randomized_msgq`, `+partitions`, LCW, the shmem pool.
- **P15** a persistent handle used on a CkLoop helper PE that did not create it (NAMD's PME sends, by default): reconverse sends an ordinary message and prints nothing. Correct, but the channel is not used (analysis D21).
- **P16** `+balancer X` with a balancer the application creates itself (NAMD): the two run at alternate steps; not run, inferred from the code (analysis D22).

The cells most in need of action (analysis sections 0 and 5.2): the post API under +LBAsync (M25: until PR B merges the rule cannot be followed, and a posted buffer can be freed during the get) and under MetaLB (M17); device posts at any migration (M43, #4459); regions with SpECTRE's one-element AtSync (M40); every CkChannel or GPU cell, which has no CI run (G8); and the "not cons., unchecked" cells, which G2's judgment ranks for a refusal check. From NAMD: a charm test of load balancing by object manager, which no test covers and every NAMD run uses (analysis D23), and the proposed rescale refusals M33 and M48.

**Regions in the cloud spiral.** See G5's worked example: the future status of M15/M16, M24, M30 and P3 is "supported, message mode (cloud turn 1)"; until then they stay refused. CkChannel cells stay as they are until both spirals are done.

**NAMD's PME and persistent channels (Kale, 2026-12-11).** NAMD's CPU PME pencil transposes use Converse persistent channels (`CmiCreatePersistent`, reconverse `src/persist-comm.cpp`), which are separate from CkChannel (GPU device channels). That PME communication is expected to be replaced by a region with several pieces; this was one of the two motivations for the region and counter abstraction, the other being Nils's stencil suggestion of a put that decrements a counter, which avoids a trip through the scheduler. On supercomputers neither PME chares nor patches need to migrate, so the supercomputer spiral needs no combination of persistent channels with migration or rescale. On elastic clouds this must be addressed in the cloud spiral, by then through regions in message mode. Until then, a rescale is refused while persistent handles exist (M33).

## 4. Open questions for Kale

1. Where the guidelines live (open; Kale is weighing it). Recommended split: the policy (G1-G9) and the matrix in the charm repository under `doc/` (for example `doc/internals/`), with a pointer to them in both AGENTS.md files (charm and reconverse) and in charm-notes `SKILL.md`.
2. (Answered 12-10: pre-existing defects are filed and prioritized by likelihood in real programs, ease of fixing and orthogonality; see G2.)
3. (Done 12-11: the combined analysis covers the charm runtime, its examples, benchmarks and tests, the miniApps, LeanMD, AMPI codes, paratreet2, ChaNGa, Enzo-E, SpECTRE and other local applications. NAMD was added 12-11 from Ritvik's session; the answers to the questions for it are in the analysis, section 8.)
