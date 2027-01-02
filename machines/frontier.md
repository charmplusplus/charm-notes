# Frontier (OLCF) — manual-run workflow for Kale

Started 2026-08-11, before first hands-on use; verify the two TEST
items on the first login and correct this file. Ritvik has a working
stack and env (see paratreet2 design/fof3-2b-scaling.md for his exact
srun line and env vars) — the fastest bootstrap is to copy his build
script/env rather than rederive them.

## Access model (why the Anvil pattern does not transfer)

- RSA SecurID fob: every ssh needs PIN + a 30-second single-use
  tokencode. SSH multiplexing (ControlMaster) is DISABLED on all OLCF
  user-facing systems — no session reuse, so no laptop-driven
  automated ssh loops. Set `ControlMaster no` for olcf hosts in
  ~/.ssh/config or connections error out.
- Consequence: work happens IN one authenticated session. ssh in once,
  `tmux` immediately; tmux on the login node survives disconnects, so
  one passcode per work session, everything long-running lives in tmux
  panes.

## Getting code there: regular public git clone

Use plain `git clone https://github.com/UIUC-PPL/<repo>` for
paratreet2, unionfind, htram (+ charm). For public repos the https
clone IS read-only-no-credentials; auth is only needed to push.
CORRECTED 2026-09-01: pushing from Frontier WORKS -- ~/.ssh/id_github
authenticates to GitHub as lvkale and charm-notes has been pushed from a
login node -- but see the OLCF agent-policy section below before letting
an agent use that key. This beats tarballs: `git pull` for
updates, branch switching for A/Bs (the unionfind batch-labeling A/B
needs it), and the commit hash in every job log for provenance.
Outbound https from login nodes works in practice (Ritvik builds from
clones there).

A prompt written on the laptop for a Frontier Claude session must name only
files that session can clone (2026-12-15): the G3a prompt pointed at laptop
paths (`/Users/kale/software/commperf/g0-experiments/...`, a plan file) that
were in no repository, and the Frontier session stopped at step 1. Before
handing over a prompt, check that every path it names is in a repository
Frontier can clone (give the clone command and commit), or ship one tarball
with a README mapping the laptop paths (one scp, one passcode).

## Layout

- Source + builds: the project home area (/ccs/proj/<projid>/...),
  NOT user home (50 GB quota) and not Lustre (purged).
- Inputs + run/output directories: Lustre Orion
  (/lustre/orion/<projid>/proj-shared/...) — the 2B tipsy and all job
  stdout live there; it is PURGED (~90 days), so treat it as scratch
  and copy keeper results off.
- Exception (2026-11-15): the multi-node Charm++ test tier runs from a
  Lustre copy of the tree, not from /ccs/proj (NFS). See "Run the
  multi-node tier from Lustre" in the site-run section.
- Results back to the laptop: small logs — paste or one scp per
  harvest (one MFA each); bulk (traces) — Globus (authenticate once in
  the browser, transfers then run unattended).

## Project id

csc710. Job submission `#SBATCH -A csc710`; Lustre space under
/lustre/orion/csc710/ (inputs + run outputs; purged ~90 days).

## Build bootstrap (Ritvik's recipe, 2026-08-12; verify on first build)

BEFORE ANY STEP in this file: check whether the folder, clone, or
build product already exists (Kale may have done steps by hand). An
existing clone means verify its remote and branch (`git remote get-url
origin`, `git branch --show-current`) and pull — never re-clone over
it; an existing build directory means check it is current before
rebuilding.

Modules (his list): `module load PrgEnv-gnu cmake hwloc python`.
Python must be >= 3.8 (LCI's binding generator uses the walrus
operator — the Anvil lesson); the module python qualifies.

Layout: clones in ~/software (Kale's choice, mirrors the laptop);
reconverse ONLY — no classic charm on Frontier. The reconverse clone
lives INSIDE the charm checkout and is consumed in place:

    cd ~/software
    git clone https://github.com/charmplusplus/charm
    cd charm && git checkout reconverse-specific-build
    git clone https://github.com/charmplusplus/reconverse   # -> charm/reconverse, stays on main

Build (the "same build command" as Anvil/laptop; -j8 for login-node
etiquette):

    ./build charm++ reconverse-linux-x86_64 \
        --with-fetch-reconverse-dir=$PWD/reconverse --with-production -j8

HWLOC TRAP (silent): reconverse's FindHWLOC has a broken environment
fallback, so a build can SUCCEED with all CPU affinity compiled out
(+setcpuaffinity not even parsed). Keep the gate: after the build,
`grep RECONVERSE_ENABLE_CPU_AFFINITY <build>/CMakeCache.txt` — must be ON.
That gate is only half the job: the capability still has to be ASKED for at
run time. See "CPU affinity at run time" below for the flags.

CORRECTED 2026-08-29 (this section previously prescribed a remedy that
breaks the build; both halves of it were wrong).

- The remedy is NOT `-DHWLOC_ROOT_DIR=$OLCF_HWLOC_ROOT` appended to the
  build command. buildcmake's arg parser has a catch-all that turns any
  unrecognised argument into a COMPILER flag, so the flag never reaches
  cmake; the build then dies at ~39% with charmc reporting
  "-DHWLOC_ROOT_DIR=... -optimize -production: file not recognized: File
  truncated" on every .ci file. The supported spelling is
  `--with-cmake-args="-DHWLOC_ROOT_DIR=$OLCF_HWLOC_ROOT"` (OLCF modules
  export OLCF_<pkg>_ROOT). See the same rule in
  charm_best_practices.md, "Build-system notes".
- The trap does not actually fire on Frontier, so the remedy has never
  been needed here. FindHWLOC's fallback reads $ENV{HWLOC} — not
  HWLOC_ROOT_DIR — and its guard is written `if(NOT HWLOC_ROOT_DIR AND
  ENV{HWLOC})`, missing the `$`, so CMake evaluates a plain false string
  and the fallback never runs at all. Affinity comes on anyway because
  the unguarded `find_path(HWLOC_INCLUDE_DIR hwloc.h)` finds the loaded
  hwloc module. Two builds on this machine confirm it: both show
  RECONVERSE_ENABLE_CPU_AFFINITY:BOOL=ON with HWLOC_ROOT_DIR never passed
  to cmake. Pass it properly anyway — the ON is luck of the module
  environment, which is exactly why the gate stays.

Runtime env (tcsh — Kale uses tcsh on Frontier; guard the unset case):

    if ($?LD_LIBRARY_PATH) then
      setenv LD_LIBRARY_PATH $HOME/software/charm/lib:$LD_LIBRARY_PATH
    else
      setenv LD_LIBRARY_PATH $HOME/software/charm/lib
    endif
    setenv CHARM_HOME $HOME/software/charm/reconverse-linux-x86_64

App stack, in order (exact make variables from the Anvil
build-stack.sh; `make clean` is MANDATORY in unionfind and paratreet2
on every rebuild — no header dependency tracking):

    cd ~/software/htram
    make unionfind_smp CHARMC_SMP=$CHARM_HOME/bin/charmc
    cd ~/software/unionfind      # BOTH vars needed; PROFILE= empty on purpose
    make CHARM_DIR=$CHARM_HOME PARENT_DIR=$HOME/software PROFILE= AGGREGATION=
    cd ~/software/paratreet2/src && make clean; make
    cd ../fof && make clean; make
    cd ../examples/fof3 && make clean; make

(paratreet2 Makefiles read $CHARM_HOME from the environment and link
../unionfind and ../htram relative to the repo — the sibling layout in
~/software is load-bearing. AGGREGATION empty = htram OFF, the default
since 2026-08-05.)

## Submission

Slurm. Partition `batch`, `#SBATCH -A <projid>` (lowercase project
id), walltime limits depend on the node-count bin (small jobs get the
shortest caps — check the Frontier User Guide "Scheduling Policy"
section; a 16-node 2B run needs well under an hour). Template sbatch
for the fof labeling A/B: paratreet2 design/frontier-labeling-ab.md —
adapt the srun line verbatim from Ritvik's recorded command
(cray_shasta, job_vni, pemap, +lci_ndevices 7 = his min(8, ppn/2)
setting on Slingshot, CXI env vars).

`sbatch` copies the script at submit time (2026-11-15). Editing the file
of a job that is already queued changes nothing about what that job runs:
in the beta1 campaign two queued scripts were edited to move their runs to
the Lustre tree, the jobs ran the original text on NFS, and one had to be
resubmitted. To change a queued job, cancel and resubmit it.

### `module` does not exist in a batch script — source lmod first (2026-09-01)

A `#!/bin/bash` sbatch script runs as a NON-LOGIN shell, and on Frontier the
`module` shell function is only defined for login/interactive shells, so a
bare `module load ...` in a batch script fails with `module: command not
found` and the script keeps going. Observed cost: two jobs (1-node and
2-node GPU sweeps) whose every srun step died in the loader on
`libamdhip64.so.6` because the rocm module never extended LD_LIBRARY_PATH —
Slurm reported both jobs COMPLETED, 8 s elapsed, zero data. Two fixes,
use both:

    source /opt/cray/pe/lmod/lmod/init/bash   # BEFORE any module load
    module load PrgEnv-gnu hwloc rocm/6.2.4

(the lmod tree is /opt/cray/pe/lmod/lmod — the generic
/usr/share/lmod path does not exist here), and gate before the sweep loop
rather than trusting the load:

    if ldd $BENCH/app | grep -q 'not found'; then
      echo "ABORT: unresolved shared libraries"; exit 1
    fi

The gate is what turns the next occurrence of this class of failure into a
one-line abort instead of a full job of loader errors. `#!/bin/bash -l` is
the other conventional fix but changes the whole environment; sourcing the
init is the minimal one.

ROCm module (2026-11-15, Core/26.05 stack): `rocm/6.2.4` exports
`ROCM_PATH=/opt/rocm-6.2.4` itself and provides no `OLCF_ROCM_ROOT`. Do not
override ROCM_PATH after loading it: a script line
`export ROCM_PATH=$OLCF_ROCM_ROOT` sets it to the empty string, and a HIP
build (`./build charm++ reconverse-linux-x86_64 amd ...`) configured that way
had to be stopped and rebuilt with `--force` (beta1 campaign, build G).

## CPU affinity at run time — the flags, and the OS-index trap (2026-08-29)

(READ THE MULTI-PROCESS NOTE FIRST -- the advice below is single-process.)

This file gated the BUILD-time affinity capability
(RECONVERSE_ENABLE_CPU_AFFINITY must be ON) and then never said how to ask
for affinity at RUN time, so every run made here printed
`Charm++> cpu affinity NOT enabled.` with the capability compiled in and
simply unused. Affinity should be ON for any run whose numbers you intend
to quote. It is not needed for correctness — every test here passes either
way — but an unpinned run is not a reproducible one.

reconverse parses exactly three flags (`src/cpuaffinity.cpp`): `+setcpuaffinity`,
`+pemap`, `+showcpuaffinity`. There is NO `+commap` — reconverse has no
communication threads. All of the below verified on Frontier, one node,
reconverse f3f4110, 2026-08-29.

### MULTI-PROCESS FIRST: do NOT pass `+setcpuaffinity` (corrected 2026-08-29)

The rest of this section was written from single-process runs and is right
only there. With one process per GPU -- the supported GPU configuration --
`+setcpuaffinity` makes things WORSE, badly:

    8 processes x 1 PE, srun -n8 -c7 --cpu-bind=cores, same binary, same node

    with +setcpuaffinity       without it (Slurm binding only)
      CPU chunk  19.00 ms        2.04 ms   (requested 2 ms)
      CPU chunk  63.31 ms       40.39 ms   (requested 40 ms)
      kernel     56-69 ms       50.00 ms   (requested 50 ms)
      concurrency   6.71 x         8.00 x  (8 devices)
      "WARNING: Multiple PEs assigned to same core"     no warning

CPU work runs about 10x slow. The warning is telling the truth: with one PE
per process, every process's auto-spread picks the first PU of the list it
sees, and that list is evidently not restricted to the Slurm cpuset -- so all
8 processes land on the same core. Slurm's own binding is already correct
(verified: `--cpu-bind=cores` gives rank 0 `1-7,65-71`, rank 1 `9-15,73-79`,
and so on, disjoint), so charm re-deriving affinity on top of it is both
unnecessary and wrong.

    srun -N1 -n8 -c7 --cpu-bind=cores ... ./app +pe 8      # no affinity flag

Single-process runs are the case the rest of this section covers, and there
`+setcpuaffinity` behaves as described below.

### Multi-process launch also needs PMI_MAX_KVS_ENTRIES

An 8-rank reconverse launch aborts before any application code runs:

    _pmi2_add_kvs:ERROR: The KVS data segment of 30 entries is not large
    enough.  Increase the number of KVS entries by setting env variable
    PMI_MAX_KVS_ENTRIES to a higher value.

`export PMI_MAX_KVS_ENTRIES=1000` clears it. The default 30 is not enough
for 8 processes on a node.

### Single process: use `+setcpuaffinity` by default

It spreads PEs evenly over whatever the job's cpuset actually contains, so it
adapts to the launch shape instead of assuming one. Add `+showcpuaffinity` to
see the result:

    Charm++> cpu affinity enabled.
    Charm++> set PE 0 on node 0 to PU L#0    PE 4 -> L#56
    Charm++> set PE 1 on node 0 to PU L#14   PE 5 -> L#70
    Charm++> set PE 2 on node 0 to PU L#28   PE 6 -> L#84
    Charm++> set PE 3 on node 0 to PU L#42   PE 7 -> L#98

(8 PEs over a 112-PU cpuset: stride 112/8 = 14.)

### `+pemap`: use LOGICAL indices (`L` prefix), not bare OS indices

`+pemap` implies `+setcpuaffinity` (the parser sets the flag when a map is
given), and accepts both range and comma-list syntax. The prefix is what
matters:

    +pemap L0-7                 works — "PE-core map (logical indices): 0-7"
    +pemap L0,2,4,6,8,10,12,14  works — PE i lands on L#2i
    +pemap 1-7                  works — "PE-core map (OS indices): 1-7"
    +pemap 1-8                  ABORTS (core dumped)
    +pemap 0                    ABORTS
    +pemap 8                    ABORTS

THE TRAP: a Frontier job's cpuset EXCLUDES the 8 reserved cores. Observed
inside a job step:

    Cpus_allowed_list: 1-7,9-15,17-23,25-31,33-39,41-47,49-55,57-63

so OS indices 0, 8, 16, 24, 32, 40, 48, 56 are absent. A bare OS index that
is not in the cpuset makes `CmiSetCPUAffinity` resolve
`hwloc_get_pu_obj_by_os_index` to nullptr, and the caller aborts the run.
Any contiguous OS-index map that crosses a multiple of 8 therefore dies.
Logical indices cannot hit this: `CmiSetCPUAffinityLogical` indexes the PU
list positionally (`core % thread_unitcount`), so it always lands inside the
cpuset.

Do not hardcode a PU count either. Two job steps in the same job reported
different cpuset sizes (112 PUs and 56) depending on the srun options used,
so derive any explicit map at run time — `grep Cpus_allowed_list
/proc/self/status`, or `hwloc-ls --restrict binding -p --only pu` — rather
than assuming. `+setcpuaffinity` alone sidesteps the whole question, which
is why it is the default recommendation.

### One measured observation, NOT a recommended map

On qdbench (a ring benchmark), 8 PEs packed onto adjacent logical PUs beat
the auto-spread, consistently across all 10 phases:

    +setcpuaffinity (auto, PE i -> L#14i)   ring 1.28-1.30 ms, settle 0.025, compute ~11.07
    +pemap L0-7     (packed)                ring 1.07-1.08 ms, settle 0.022, compute ~10.29

Packing favours a ring, and adjacent logical PUs may be SMT siblings, which
would hurt compute-bound work. Do not carry this to another application
without measuring it there — the launch-shape section below is explicit that
shape results do not travel outside their operating point. Choosing a real
Frontier map means pairing PEs with each GCD's NUMA domain, which is a
measurement job, not a default.

## Choosing a pemap on Frontier: what a 128-node GPU campaign measured

The section above covers the FLAGS and the cpuset trap. This one covers the
CONSEQUENCES, from the paratreet2/FoF campaign on this machine (2026-08-20 to
08-29, 16 to 128 nodes, up to 7168 PEs). Everything here is measured at scale
and some of it inverts what a single-node benchmark suggests.

### The shipping map, and the launch shape it belongs to

    --nodes=N --ntasks=8N --ntasks-per-node=8 --cpus-per-task=14
    --threads-per-core=2 --gpus-per-node=8 --exclusive
    srun --cpu-bind=none --distribution=block:block ...
      +ppn 7 +pemap 1-7,9-15,17-23,25-31,33-39,41-47,49-55,57-63
      +lci_ndevices 7 +backend_poll_thread 1

That map is exactly the job cpuset the section above reports, and it works
because of `--cpu-bind=none` — Slurm is told not to bind, and the runtime does
it. GATE ON THE READBACK, never on the flag: the application prints where its
threads actually landed, and that print is the only proof.

### THE POINT OF ppn 7: the eighth thread slot is not spare, it is the fix

**Do not fill every hardware thread.** A GPU runtime creates its helper threads
lazily from whichever thread first calls it, and `pthread_create` hands the
child the CREATOR'S affinity mask. Under `+pemap` that creator is a worker PE
pinned to one core, so the helper is born welded to that core and timeslices
against a PE that spins when idle. The general lesson and the remedy are in
`charm_best_practices.md` ("GPU helper threads inherit the pinned PE's affinity
mask"). The MAP-level consequence, which is what belongs here:

**the remedy needs somewhere to put the helper, and the pemap decides whether
that place exists.** At ppn 7 the SMT siblings of the mapped cores are free and
the runtime widens the helper onto them automatically — no Slurm change, no
env var. At ppn 13/14 every sibling is itself a PE, the fix has no landing
zone, and it declines and says so. Measured worth of having that landing zone:
**-22% at 896 PEs and -63% at 7168 PEs**, ranges fully separated at both.

Two follow-ons, both measured, both counter-intuitive:

- **Naming a dedicated core for helpers buys NOTHING** over the SMT siblings
  the runtime derives by itself. Holding the PE count constant and varying only
  whether a spare physical core was named: 860.2 ms against 857.8 ms,
  overlapping ranges. Reserve the explicit route for ppn 13/14, where there is
  no sibling to derive.
- **`--core-spec=0` costs about 1100 SECONDS OF STARTUP PER RUN at 128 nodes**
  and changes the iteration by nothing measurable (1516.9 ms with it against
  1514.9 ms without). It entered as the ppn 13/14 escape hatch and then got
  written down as though it were the fix. It is not. Do not put it in a Slurm
  header above about 16 nodes. This cost sat outside every phase timer and was
  invisible for weeks — REPORT THE WALL NEXT TO THE PHASE TIMER, always.

### SMT: what it is actually worth, so the ppn choice is not guesswork

Four placements, 896 PEs held constant in three of them, 2 billion particles:

    8 proc x  7 PE   896 PEs   56 cores   no SMT    baseline
    4 proc x 14 PE   896 PEs   56 cores   no SMT     +2.6%
    8 proc x 14 PE  1792 PEs   56 cores   SMT        +22%
    8 proc x  7 PE   896 PEs   28 cores   SMT        +79%

Reading the last row: the same PEs on half the cores is 1.787x slower, so
**SMT contributes about 12% of throughput here** (if it gave nothing that would
be 2.0x). Therefore at ppn 14 the extra 896 PEs on the sibling threads cost
more than the 12% they buy. Only 2.6 points of the ppn-14 penalty is
PEs-per-process; the rest is SMT.

### "Is the OS interfering?" — measured, and the answer was no

The natural suspicion when a pemap looks wrong is OS or IRQ noise on the
shared core. It was tested directly and rejected: per-thread runqueue wait from
`/proc/<tid>/schedstat` was 0.10-0.12% of PE cpu time at ppn 14, and LOWEST of
all (0.01-0.02%) in the placement that fills every physical core.

**Keep the method; it is the cheapest way to settle this class of question, and
it comes calibrated.** In the same campaign a PE sharing its core with a GPU
helper thread showed **2.7 SECONDS** of runqueue wait against 0.0 ms for the
same PE unshared. So a real placement problem is three to four orders of
magnitude above the noise. If schedstat says tenths of a percent, the placement
is not your problem and no amount of pemap tuning will help.

### Two things that will waste a day if you do not know them

- **`+lci_ndevices` x `+backend_poll_thread` must equal ppn**, or the run hangs
  at cache-manager initialisation. `+backend_poll_thread` is a poller-per-device
  divisor, not an on/off switch (0 clamps to 1), and ndevices is capped near 7
  per process — 112 domains on a node fails memory registration.
- **Resolution limits are large, so do not chase small pemap deltas.** Across
  allocations this campaign could not resolve better than about 4%. At 128
  nodes, two runs of IDENTICAL code differed by 68.8 ms, which is the
  single-rep noise floor there. At 16 nodes n=1 is about +/-16 ms (0.6%). At
  ppn 14 the spread reaches ~700 ms on a 5.5 s wall. Interleave reps, discard a
  warm-up arm, and compare only within one allocation.

### On carrying the packed-map result forward

The one-node observation above — 8 PEs packed onto adjacent logical PUs beating
the auto-spread on a ring benchmark — is consistent with everything here and
should still not be generalised. A ring is latency-bound and wants neighbours
close; the tree walk is compute- and fetch-bound and wants physical cores and a
free sibling for the GPU helper. Those pull in opposite directions, which is
exactly why that section calls it an observation and not a map.

## Verified 2026-08-12 (first hands-on day, via the on-machine Claude)

- Single-node runs need `srun --network=single_node_vni`; `job_vni`
  only provisions a VNI for multi-node jobs — on one node the CXI
  provider fails (`cxip_gen_auth_key failed: -38` -> fi_domain ENOSYS
  -> an opaque LCI assert). Multi-node keeps `job_vni`.
- Walltime sizing: `sacct -j <id>` on the job ids recorded in
  paratreet2 design notes gives real step times (16-node 2B FoF3 step
  = 52 s; a 9-run 2B campaign = 3m24s total). Size job walls as
  sum(per-step srun -t caps) + ~5 min slack; never hour-scale guesses.
- First run on a cold page cache pays the full input read (36 s for
  the 76.8 GB 2B tipsy vs 18-19 s warm) — treat run 1 as warm-up for
  wall times; phase timings are unaffected.
- Inputs (moved 2026-08-13): use
  /lustre/orion/csc710/proj-shared/cosmo25cmb.768g2_dm.001024 (2B) and
  lambb.00500 (80M) in the same dir. The old copies under
  /lustre/orion/csc710/scratch/rrao/ became unreadable 2026-08-13
  (scratch permissions reset to drwx--S---, killed an overnight
  campaign) and rrao scratch remains closed; Ritvik copied both to
  proj-shared. An 80M fallback also exists at
  /ccs/proj/csc710/rrao/lambb.00500. proj-shared avoids per-user
  scratch permission resets, but Lustre scratch purge policy still
  applies — re-check before relying on it.

## Detached allocations (the Anvil measurement-burst pattern)

TEST on first use, then record the answer here:
1. `salloc -A <projid> -t 60 -N 16 --no-shell` then
   `srun --jobid=<id> ...` from the login shell — standard Slurm,
   works on Anvil, not documented either way by OLCF.
2. Fallback that definitely works: plain `salloc` in a tmux pane gives
   a shell inside the allocation; run srun there repeatedly. tmux
   keeps the allocation usable across ssh disconnects, which is the
   property the detached pattern buys on Anvil.

## Automation status (2026-08-11; cross-session note 2026-08-13)

Cross-session messaging (ListAgents/SendMessage between the laptop and
Frontier Claude Code sessions, replacing the copy-paste relay): checked
from BOTH ends on 2026-08-13 — "No reachable agents" each way. It
requires Remote Control to be connected under the same account, plus
the same OLCF-policy question below (ask help@olcf.ornl.gov). Until
then the git-spec / scp-report relay stands.



No sanctioned unattended-ssh path. OLCF's S3M (token-authenticated
facility API for external systems/agents to trigger jobs) is the
designated future mechanism but is internal-only so far; watch for
external availability. Running Claude Code directly on a login node
inside tmux is plausible (outbound https appears open) and would
restore the assisted workflow without violating the ssh policy.
POLICY CHECK (2026-08-11): OLCF publishes NO explicit rule on AI
tools/agents (policy guide searched and read in full). Asked
help@olcf.ornl.gov; ANSWERED -- see the next section.

## OLCF's answer on running an AI coding agent on a login node (received by Kale, recorded 2026-09-01)

OLCF checked with their Security group. Summary of the reply:

- Running an AI coding agent such as Claude Code on a Frontier login node
  is PERMISSIBLE under current guidance, subject to the applicable policy
  guidelines.
- The user is responsible for all actions taken by the agent.
- The agent must not be given long-lived or unscoped credentials.
  Credentials must not be stored in prompts, configuration files, or model
  memory. Any credential delegation must be time-limited, task-scoped,
  logged, and revoked immediately after the task is complete.
- If the agent has access to project-related data, the PI should be aware
  of its use.
- The guidance is still evolving and the requirements may be updated.

What this means in practice for the sessions run here:

- Login-node use, tmux, job submission, builds, reading and writing files
  in the user's own areas: fine, and that is what every session here does.
- The GitHub ssh key in ~/.ssh is a long-lived credential, and the agent
  uses it when it pushes charm-notes. Kale's decision (2026-09-01, after
  reading the answer): keep the current setup; he is the user responsible
  and accepts it for these public repositories. If the policy tightens,
  the alternatives are: Kale types `git push` himself after the agent
  commits, or a fine-grained, expiring, single-repo token created for one
  task and revoked after it. Never a token pasted into a prompt, a settings
  file, or the agent's memory directory.
- No credentials of any kind in ~/.claude, CLAUDE.md, or the memory files.
- Experiment repositories (Kale, 2026-12-19): since 2026-12-16 a laptop
  session commits a task (prompt plus job scripts) to a transient
  experiments repository, Kale starts the Frontier session with a one-line
  prompt to read it there, and the Frontier session commits its outputs to
  the same repository (first one: charmplusplus/commperf-experiments,
  private). OLCF's answer does not distinguish public from private
  repositories, and Kale accepts the same key for these. Code changes to
  charm or reconverse still come back as a branch or patch in that
  repository; a laptop session reviews them and pushes on Kale's word.
- Generic task repository (Kale, 2026-12-21): charmplusplus/frontier-experiments (private). A laptop
  session adds `tasks/<YYYY-MM-DD>-<topic>/TASK.md` and a `new` row in `TASKS.md`; Kale tells the
  Frontier session "git pull frontier-experiments and do the next new task"; the session marks the row
  `started` (pushed before running), pushes `RESULTS.md` and `results/<jobid>/` into the task folder,
  marks it `done`, and stops. On Frontier: clone at `/ccs/proj/csc710/$USER/frontier-experiments`,
  builds under `/ccs/proj/csc710/$USER/experiments/<task-folder>/`, runs under
  `/lustre/orion/csc710/proj-shared/$USER/experiments/<task-folder>/`. The routine is in its README.
  Focused multi-prompt projects keep their own repos and folders (commperf-experiments,
  lbsim-experiments, `/ccs/proj/csc710/$USER/<project>`).
- Frontier sessions may add the lessons they learn to charm-notes and push
  them (Kale, 2026-12-19): machine facts to this file, general lessons to
  charm_best_practices.md, with `git pull` first, as on any machine.
- PI awareness: Kale is the PI of csc710, so the "PI should be aware"
  clause is satisfied by his running the sessions.
- `gh` is installed at ~/.local/bin/gh (2.99.0, static binary, 2026-09-01;
  ~/.cshrc already puts ~/.local/bin first on the path). It needs its own
  token, which the agent must not create: Kale runs
  `gh auth login --web -p ssh` once in his own shell (device code in a
  browser); the token lands in ~/.config/gh/hosts.yml. Then the agent can
  file issues and open PRs with `gh`, showing the text first.
- Re-check this section against OLCF's current guidance before starting a
  new multi-week campaign; they said it will change.

## tmux on the login node: getting text back out (2026-08-15)

Recurring friction, recorded because it has cost real time ("tmux is a
dumb terminal, cannot paste" — prompt-log 2026-08-14, worked around by
writing temp files). Why it feels dumb: tmux owns the screen, so the
terminal's OWN scrollback stops working (anything scrolled away is in
tmux's buffer, not Terminal.app's), and tmux hard-wraps long lines, so a
drag-select of wrapped output comes back with newlines injected.

### The path that always works, for anything longer than a couple of lines

    tmux capture-pane -pS - > ~/dump.txt     # -S - = the WHOLE scrollback
    tmux capture-pane -pS -2000 > ~/dump.txt # or just the last 2000 lines

then scp it. `-p` prints to stdout, `-J` joins wrapped lines (add it when
you want unwrapped text). This is the same move the Frontier session
already makes when it writes a temp file to paste from — bind it:

    bind-key P run-shell 'tmux capture-pane -pJS - > $HOME/pane-$(date +%H%M%S).txt'

### On-screen selection

tmux's default is `mouse off`, and with it off Terminal.app's native
drag-select + Cmd-C works normally. If mouse mode has been turned ON
(for tmux scrolling/pane clicks) it steals the drag, and then:
- Terminal.app: hold **Fn** while dragging to force a local selection
- iTerm2: hold **Option**
Keep a toggle rather than choosing once:

    bind-key m if -F '#{mouse}' 'set -g mouse off' 'set -g mouse on'

### Copying straight to the Mac clipboard over ssh (OSC 52)

Works in iTerm2 (enable "Applications in terminal may access clipboard"),
NOT in Terminal.app. With it, a tmux copy-mode selection lands in the
local clipboard with no file round-trip:

    set -g set-clipboard on
    set -g allow-passthrough on   # tmux 3.3+; drop the line on older tmux

### Colors/keys

    set -g default-terminal "screen-256color"   # tmux-256color if the
                                                # terminfo entry exists
    set -ga terminal-overrides ",*256col*:Tc"   # truecolor
    set -g history-limit 200000                 # so capture-pane -S - is useful

Check the terminfo entry exists before using tmux-256color:
`infocmp tmux-256color >/dev/null 2>&1 && echo ok` — on a bare login node
it often does not, and a missing entry is itself a cause of "dumb
terminal" behaviour in TUIs.

## Launch shape and leaf size for paratreet2/FoF (final, 2026-08-21, relays 46-65)

Superseding the earlier version of this section (its +17% ppn claim was
measured on a Debug runtime at the GPU arm's leaf size — a relative A/B
at the wrong operating point).

- **Leaf size is a first-order knob with OPPOSITE optima per arm** (full
  sweeps, 2B/16, production builds): **CPU-only -l 32** (shallow U over
  24-48; the default 12 costs +11.5%, the GPU's 128 costs +47%);
  **GPU -l 128** (true interior minimum; 12 costs +28%, 384 +53%). The
  optima differ for a reason: a large leaf is brute-force pair work for
  host phaseA but a better-shaped unit of device work.
- **CPU arm: ppn is a nearly free choice.** At production + leaf 32 the
  ppn-7-vs-14 effect is +0.8% (real, non-overlapping ranges, nearly
  worthless). Best CPU wall 4785-4811 ms (ppn 7, -l 32). The earlier
  SMT decomposition inverts at leaf 32 — do not quote shape results
  outside their operating point.
- **GPU arm: ppn 7 decisive** (2881.9 vs 3991.2 ms with the affinity
  fix; the free SMT siblings are the fix's landing zone). Best GPU wall
  2825-2882 ms (ppn 7, -l 128, fix on).
- piece_pairs_dropped tracks PE count, not set count — do not read it
  as split-deferral cost across shapes.
- Build rules that were worth 25-30% combined: charm --with-production
  ALWAYS (Debug costs 15.6% at 2B), and never link -tracemode into a
  timing binary (7.7% while disabled). --with-production and TRACING=1
  are ORTHOGONAL in buildcmake — an optimized runtime CAN trace; use
  that for traced-but-honest runs (~3% cost, relay65).

## Launcher: plain `srun`, never `--mpi=pmi2` (2026-09-17, GPU validation of charm PR 3980)

Measured in-job on the real binary (`jacobi3d -n 2 +ppn 1`, HIP build of
reviewed-with-reconverse 0130de232 / reconverse 58921e9), on one node and
across two nodes, jobs 5495903 and 5495904:

    srun                     -> Reconverse> Starting Reconverse with 2 processes, 2 PEs   OK
    srun --mpi=cray_shasta   -> Reconverse> Starting Reconverse with 2 processes, 2 PEs   OK
    srun --mpi=pmi2          -> "Starting Reconverse with 1 process, 1 PE" printed TWICE  NOT a job

Under `--mpi=pmi2` the ranks never join. Symptoms downstream, all misleading:
`verify` aborts "Should be run with 2 PEs", the latency benchmark exits "there
should be 2 PEs", a size-flag error prints once per task (every task believes
it is rank 0), and any test that is happy alone simply passes twice. The
build's LCT PMI order is pmix;pmi2;pmi1 (pmix not compiled) with the pmi2
wrapper linked against Cray libpmi2 6.1.15, which evidently reports size 1
under Slurm's pmi2 plugin. The campaign's 8- to 1024-process runs on this
machine always used plain `srun`, which is why the problem never showed there.

GATE EVERY MULTI-PROCESS RUN ON THE READBACK: the job output must contain
`Starting Reconverse with <N> process` for the N you launched, exactly once.
A launcher that "works" without that line has given you N copies of a
one-process run. Add it to the site-run script's per-step check.

Also from the same runs: this reconverse accepts exactly ONE size flag.
`+pe 2 +ppn 1` is rejected ("only one of +pe, +ppn and +p may be specified",
exit 1 before any application code). Two processes with one PE each is
`+ppn 1` alone.

## Charm++ reconverse test tier via tests/reconverse-site-run.sh (2026-09-13)

First Frontier run of the committed site script (charm #3975), on
`reviewed-with-reconverse` 8d21fda / reconverse submodule 58921e9. Result: the
whole CI directory list passes on 1 node (2 processes) and on 2 nodes once the
`frontier)` case below is in the script. Jobs 5481253 (1 node), 5481254 (2
nodes, first attempt), 5481289 (network-flag probe), 5481302 (2 nodes, rerun).

### Clone and build (submodule era)

On this branch reconverse is the git submodule `contrib/reconverse`; there is
no separate clone and NO `--with-fetch-reconverse-dir` (that flag belongs to
the campaign's `reconverse-specific-build` branch in ~/software/charm, which
the Build bootstrap section above describes). Source and build go in the
project home area, per the Layout section, not Lustre:

    mkdir -p /ccs/proj/csc710/$USER/software && cd $_
    git clone --branch recharm --recurse-submodules \
        https://github.com/charmplusplus/charm charm-siterun && cd charm-siterun
    source /opt/cray/pe/lmod/lmod/init/bash      # `module` is undefined in scripts
    module load PrgEnv-gnu cmake hwloc python    # module versions: gcc-native 13.2, cmake 3.30.5, hwloc 2.11.1, python 3.13
    ./build charm++ reconverse-linux-x86_64 --with-production -j8 \
        --with-cmake-args="-DHWLOC_ROOT_DIR=$OLCF_HWLOC_ROOT -DRECONVERSE_ENABLE_CPU_AFFINITY=ON"

About 2 minutes on a login node (LCI is fetched from GitHub at configure time;
outbound https works). Gates that passed: `RECONVERSE_ENABLE_CPU_AFFINITY:BOOL=ON`,
`HWLOC_ROOT_DIR` = the module's prefix, `CMAKE_BUILD_TYPE=Release`,
`include/conv-mach-opt.sh` has `CMK_RECONVERSE="1"` (so `bin/testrun` uses the
reconverse launch idiom). The tree is 527 MB built.

CORRECTED 2026-11-15: the "gcc 13.2" above is the module, not what the build
used. With no compiler on the `./build` line, CMake picks the system compilers
(`/usr/bin/c++`, `/usr/bin/gfortran`, "The CXX compiler identification is GNU
7.5.0"), so libreconverse, LCI and libccs-client are compiled by gcc 7.5,
while charmc compiles libck.a, the AMPI Fortran objects and every application
with the gcc-native 13 `g++`/`gfortran` first on PATH. Name the compilers on
the build line to get GNU 13 for every piece (verified, beta1 build D:
identification GNU 13.3.1 for C, C++ and Fortran,
`CMAKE_CXX_COMPILER=/opt/cray/pe/gcc-native/13/bin/g++`, build directory
`reconverse-linux-x86_64-gcc-gfortran`):

    ./build LIBS reconverse-linux-x86_64 gcc gfortran --with-production -j8 \
        --with-cmake-args="-DHWLOC_ROOT_DIR=$OLCF_HWLOC_ROOT -DRECONVERSE_ENABLE_CPU_AFFINITY=ON"

Gate on `grep 'CXX compiler identification' <build log>`. Nothing in the
beta1 campaign failed because of the mixed build (the pieglobals-f90 exit
abort, charm #4157, reproduced identically with GNU 13 throughout).

### The sbatch recipe that works

    #!/bin/bash
    #SBATCH -A csc710 -p batch -N 1 -t 00:30:00        # -N 2 for the two-node shape
    source /opt/cray/pe/lmod/lmod/init/bash
    module load PrgEnv-gnu cmake hwloc python
    unset SLURM_CPUS_PER_TASK                           # anvil.md 2026-09-12: leaks into every srun
    export SLURM_CPU_BIND=none SRUN_CPU_BIND=none       # otherwise each task gets a 1-CPU cpuset
    cd /ccs/proj/csc710/$USER/software/charm-siterun
    SITE=frontier NODES=1 PROCS=2 CHARM_BUILD=$PWD/reconverse-linux-x86_64 \
        tests/reconverse-site-run.sh 2>&1 | tee results/siterun-1node.out

Whole tier (13 directories, 26 runs, including compiling megatest) took 2:57
on one node and 0:41 on two nodes. WARNING (2026-09-17): as run, every
multi-process case was N independent single-process jobs — the script's
`--mpi=pmi2` default does not join ranks here; see "Launcher: plain srun".
The frontier case sets `FI_PROVIDER=cxi`,
`LCI_NETWORK_BACKENDS=ofi`, `PMI_MAX_KVS_ENTRIES=1000` and appends
`--network=single_node_vni` to both launcher argument sets; the script's
raised defaults (`-N1 -c8` single, `-N1 -c4` two-on-one-node,
`-N2 --ntasks-per-node=1 -c8` two-node) were enough for every case (largest
is +p6; large_bcast's +p10 is only in its test-bench target).

Do not run two instances against one tree at once: each directory's
`site-*.out` and build products are shared. Queue the second job with
`--dependency=afterany:<first>`.

### Run the multi-node tier from Lustre, not /ccs/proj (2026-11-15)

CORRECTION to the recipe above (`cd /ccs/proj/...`), for runs on more than
one node. Several test Makefiles `rm -rf` a checkpoint or map directory in the
shell on the batch host, and the next `srun -N1` step lands on the OTHER node
(Slurm alternated nodes in every probe). That node's NFS client still holds
the deleted directory: `mkdir` succeeds against the stale entry and every open
then fails with ENOENT ("failed to open checkpoint file: ckptlog/RO.dat, mode:
wb"; megatest "Simple1DFileMap failed to open file named 'mapfile'"). Direct
repro (job 5924971: checkpoint on node 2, `rm -rf` on node 1, checkpoint on
node 2 again): NFS 1/10 succeed, Lustre 10/10. The beta1 campaign's 8
stale-NFS cells disappeared when the same tier ran from Lustre.

Recipe: rsync the source tree to `/lustre/orion/csc710/proj-shared/$USER/...`
without `.git` and the build directories, point its `bin`, `lib`, `include`
and `tmp` links at the build (which stays on /ccs/proj), and run the site
script there. Those four links follow the LAST build made in a tree, so
repoint them in every job when one tree holds several builds.

### Launcher facts, all measured in-job with simplearrayhello (+pe 4)

- RETRACTED 2026-09-17: this bullet said `srun --mpi=pmi2` (the script's
  default launcher) "WORKS" on Frontier. It launches, but it does NOT form a
  multi-process reconverse job: every task starts as its own 1-process job.
  See "Launcher: plain srun, never --mpi=pmi2" above. Every "2-process" and
  "2-node" case of the 2026-09-13 tier therefore ran as two independent
  single-process copies (191 "Starting Reconverse" lines in the site-*.out
  files, all "with 1 process"; a -n 2 step shows the line twice). The tier's
  PASS is real only for the single-process shape. The site-run script's
  frontier case needs its launcher set to plain `srun` and the tier rerun.
  What remains true: `srun --mpi=list` offers none, cray_shasta, pmi2;
  cray_shasta is the default.
  FIXED 2026-09-17: the script's `frontier)` case now sets
  `SITE_LAUNCHER="srun"` (charm sync PR #3986, commit b67a31d29), so a fresh
  checkout no longer inherits the `--mpi=pmi2` default. The `frontier` case
  keeps its `--network=single_node_vni` handling unchanged. The 09-13 tier
  still needs rerunning with that commit.
- CORRECTION to "Multi-node keeps job_vni" (Verified 2026-08-12 section): a
  two-node step needs no network flag at all (default rc=0), and
  `--network=single_node_vni` is ACCEPTED on multi-node steps — 2 nodes x 1 task
  and 2 x 2 tasks both completed with it, alone or as `job_vni,single_node_vni`.
  (Those steps were `--mpi=pmi2`, so each task was its own job — see the
  retraction above. RECONFIRMED 2026-09-17 with a REAL two-node job: plain
  `srun --network=single_node_vni -N 2 --ntasks-per-node=1 -n 2` printed
  "with 2 processes" and the inter-node RDMA-get runs passed, job 5495904.)
  What is still true: a step that lands on ONE node aborts without it, in LCI
  rather than with a readable libfabric message:

      terminate called after throwing an instance of 'std::runtime_error'
      what(): .../lci-src/src/network/ofi/backend_ofi.cpp:ofi_device_impl_t:236
              <lci:Assert failed: false> err : Function not implemented

  (SIGABRT, exit 134, and an ~870 MB core file in the working directory per
  aborting rank — `ulimit -c 0` in the job script if you expect any.)
- THE TRAP that cost the first two-node run: a "multi-node" pass is not all
  multi-node. Test Makefiles carry `+p1` cases; testrun clamps processes to PEs,
  so those become `srun -N2 --ntasks-per-node=1 -n 1`, Slurm prints "can't run
  1 processes on 2 nodes, setting nnodes to 1", and the step is a one-node step
  — which then dies as above if only the single-process argument set carried
  `single_node_vni`. 8 of 13 directories failed that way (every one whose test
  target starts with a +p1 case); the 5 without a +p1 case passed. Since the
  flag is harmless on real multi-node steps, the fix is to pass it always.
- `PMI_MAX_KVS_ENTRIES=1000` was set for every run and never tested absent
  here; the earlier finding (8-rank launch aborts at the default 30) stands.
- `make` exits 2 when a test command fails, so a launcher abort shows as
  `exit=2` on the RESULT line; the appended reason (CmiAbort's "Reason:" or
  the C++ `what():` text) is what distinguishes it from a real test failure.

## ChaNGa/reconverse multi-node runs (2026-09-27)

Source: `~/software/changaCache/baselines/frontier/frontierReport1/REPORT.md`
(sections 4-6, addendum) and its `env.sh` on Kale's Mac.

- `PMI_MAX_KVS_ENTRIES=1000` (the value recorded above) is too small at 32
  processes: every rank aborts with `_pmi2_add_kvs: The KVS data segment of
  1000 entries is not large enough for local entries` (job 5554802; 16
  processes worked). `PMI_MAX_KVS_ENTRIES=65536` worked up to 64 processes.
  It also worked at 128, 256 and 512 processes (2026-12-19, 16-64 nodes x 8
  processes).
  LIMIT (jobs 5640009, 5640011 of 2026-10-08, read back 2026-12-24): 65536 was
  too small for ChaNGa at 512 processes x 7 PEs (64 nodes): every rank aborted
  at launch with the same message. The 512-process runs that worked had 4 PEs
  per process and a newer reconverse. Raise it for 512 x 7; the value that is
  enough was not tested.
- Batch scripts do not inherit the `module` shell function from a tcsh login,
  although `LMOD_CMD` is inherited, so a `[ -z "$LMOD_CMD" ]` guard is wrong.
  Use `type module >/dev/null 2>&1 || source /opt/cray/pe/lmod/lmod/init/bash`.
  Under bash `set -u`, sourcing that init prints `FPATH: unbound variable`;
  the modules still load, and the message is harmless (2026-12-19).
- The Core/26.05 stack now provides cmake 3.31.11, hwloc 2.13.0, python 3.14.3
  (PrgEnv-gnu/8.6.0; gcc 13.3.1), replacing the 3.30.5 / 2.11.1 / 3.13 above.
- Batch policy observed: bin 5 (1-91 nodes) has a 2 h max walltime; four
  eligible-to-run jobs per user (later jobs are held). 80M-particle ChaNGa
  jobs up to 32 nodes finished in under 30 minutes each.
- LCI prints `Deadlock alert! The device does not have any posted recvs.
  (current packet pool size 0)` from every process at ~80k lines/s when its
  receive packet pool is exhausted by delivered-but-unconsumed messages. The
  pool is `LCI_ATTR_NPACKETS` (default 65536 x 8192 B = 512 MB per process;
  packet size `LCI_ATTR_PACKET_SIZE`); `+lci_ndevices` does not change it.
  Seen on the 2B-particle box at 32 nodes right after the initial domain
  decomposition; same signature on Delta at 8 nodes. Cap the log (1 GB) in
  the job script so the job is killed rather than filling the filesystem.
  Follow-up the same day: `LCI_ATTR_NPACKETS=262144` (4x) did NOT stop the
  flood; `LCI_ATTR_NPACKETS=1048576` (16x, 8 GB pinned per process) did, at
  8 nodes with 32 TreePieces/PE (zero alerts) and at 32 nodes on the 2B box
  (alerts only in the first minute, during particle loading). ChaNGa with 32
  pieces/PE at 8 nodes triggers the flood deterministically (2 of 2 jobs);
  8 and 128 pieces/PE do not. The pool demand follows the number of
  in-flight exchange messages. Filed as charmplusplus/reconverse#257.
  UPDATED 2026-12-19: at 512 processes the flood also comes with the pool
  full, so the pool size is not the only cause; see "The LCI alert flood with
  a full pool" below.
- `+old-scheduler` does not affect the pool flood (same failure at 32 nodes
  with the default pool), but at 8x56 it was 13-21% faster than the default
  scheduler on every ChaNGa step, for both binaries tested (single rep;
  rep-to-rep spread under 3%). Filed as charmplusplus/reconverse#258.
- ChaNGa rejects command-line options placed AFTER the parameter file
  ("Unrecognized command line argument: <param file>", exit 0, no step
  runs). Put all `+` and `-` options before the parameter file.
- Bin-5 walltime planning: a 2B-particle big step at 32x56 takes about
  800-890 s at 8 pieces/PE, so a 3-step before/after pair needs one job per
  binary with about 1 h per run.
- The Delta cxi settings `FI_MR_CACHE_MONITOR=userfaultfd
  FI_CXI_RX_MATCH_MODE=hybrid` were set on every Frontier job and caused no
  problem; whether Frontier needs them was not tested.
  UPDATED 2026-11-15: the site environment sets `FI_MR_CACHE_MONITOR=kdreg2`
  by default, so a job that does not set it runs kdreg2, not libfabric's
  built-in default. kdreg2 is slow on some large-message patterns; see
  "Large messages: the kdreg2 default and zerocopy" below.
- 56-PE core map for ChaNGa (core 0 of each 8-core L3 group is reserved):
  `+pemap 1-7,9-15,17-23,25-31,33-39,41-47,49-55,57-63` with
  `srun --cpu-bind=none -c $((56 / procs_per_node))`.
- Tracing builds: `charmc -tracemode summary` cannot link configure's test
  program (libck.a is scanned before libtrace-summary.a, leaving PUP symbols
  undefined), so configure without it and run `make LDFLAGS="-tracemode
  summary"`. For Projections use ChaNGa's `./configure --enable-projections`.
  Cost on step time: summary 3-7%; Projections logs at `+logsize 20000000`
  about 2x (6 of 448 PEs flushed their buffers).

## Corrections from the 2026-08-12 bootstrap (folded 2026-09-27)

Source: the on-machine session's `frontier-corrections.md` (paratreet2/FoF
stack, `reconverse-specific-build`, FetchContent era). Items already covered
above (single_node_vni, HWLOC trap, lmod in scripts, sacct walltime
calibration, login-node etiquette) and items overtaken since are omitted.

- Build dir wedged after a failed configure: rerunning `./build` prints only
  `"reconverse-linux-x86_64" already exists but is in an inconsistent state`.
  Add `--force` to the same command (buildcmake behaviour, any branch).
- Legacy `~/software/charm` tree only (FetchContent; the submodule era has no
  such flag): `--with-fetch-reconverse-dir` must be absolute (a relative value
  resolves against the build dir) and is cached in CMakeCache.txt, so a bad
  value survives a corrected command line; use `$HOME/software/charm/reconverse`.
  `charm/lib` (the LD_LIBRARY_PATH entry) is a symlink created by the build.
- Harmless configure message: `Could NOT find Python2 ... Wrong major version`
  is charm's optional Python2 probe, not LCI's Python3 check.
- unionfind: build on `master` (paratreet2 README; the FoF line merged there
  in 972f2d2; `fof_with_aggregation` is stale). Build `prefixLib` first:
  `cd unionfind/prefixLib && make CHARM_DIR=$CHARM_HOME PARENT_DIR=$HOME/software
  PROFILE= AGGREGATION=` (-> libprefix.a), then the top-level make above.
- paratreet2 from a fresh clone: `git submodule update --init; cd
  utility/structures && ./configure && make` (-> libTipsy.a) before `src/`.
- Layout in practice: the FoF stack lives in `~/software` (home quota was not
  a problem); the ChaNGa campaign and site-run tier use `/ccs/proj/csc710/$USER`.
- A libfabric pin is NOT needed: the 08-12 ENOSYS was the missing VNI flag, and
  a binary built against libfabric 1.20.1 runs under the default 2.3.1.
  Diagnostic: `FI_LOG_LEVEL=warn FI_LOG_PROV=cxi` turns LCI's opaque assert
  into the provider's reason (`cxip_gen_auth_key failed: -38`).
- Detached allocations: item 2 (plain `salloc -A csc710 -t <min> -N 1 <script>`,
  many sequential srun steps) CONFIRMED; item 1 (`--no-shell` + `--jobid`) still
  untested. `-N 1` allocations were granted in seconds.
- Walltime: omitting `-t` gives `DefaultTime=01:00:00`; `scontrol` shows
  partition MaxTime 7 days, but the user-guide bin limit (bin 5: 2 h) above is
  the one to plan to. An oversized `-t` is not clamped; it costs backfill.
- FoF3 `-u dist` prints `UnionFindLib: ... Number of components found: 0` on a
  single-process run: that is the cross-process count, legitimately 0. The
  authoritative lines are `FOF3STAT components:` / `FOF3 TEST PASSED`
  (10k -> 3549, 100k -> 33933, serial and dist agree).

## Classic charm (ofi-crayshasta) alongside reconverse (2026-09-28)

The Build bootstrap above says "reconverse ONLY — no classic charm on Frontier". That is no longer true: a
classic build works and is useful as a reference point. It coexists with a reconverse build in the same source
tree (different build directory), so no second clone is needed.

    module load PrgEnv-gnu cmake hwloc python
    ./build ChaNGa ofi-crayshasta smp --with-production -j8     # exit 0, all modules build

Naming `cxi` on the build line (as older recipes do) changes nothing here: CMakeLists sets `CXI ON` for this
arch automatically, and the option's own header is inert (see charm_best_practices.md, "per-arch CXI option
file is dead code"). Unlike the reconverse build, this one compiles the tcharm-based ck-libs too.

Launching: plain `srun` joins the ranks (same rule as reconverse). Gate on the banner
`Charm++> Running in SMP mode: <N> processes, <W> worker threads (PEs) + 1 comm threads per process`.
Classic SMP spends one core per process on the comm thread, so at 56 usable cores per node use
`+ppn <cores_per_process - 1>` and pin with LOGICAL indices inside each task's cpuset:

    srun --network=single_node_vni --cpu-bind=cores -N<nodes> -n<procs> --ntasks-per-node=<ppn> -c<56/ppn> \
        ChaNGa +ppn <c-1> +pemap L0-<c-2> +commap L<c-1> +showcpuaffinity ... <param file>

### More than one process per node exhausts CXI memory registration

With 2 or more processes per node (tested 4 and 8 per node, 8 and 32 nodes, 80M particles) every run dies
before the first step:

    Reason: [80] fi_mr_enable error: -28 handle ... addr ... len 0x4000000 No space left on device

0x4000000 is 64 MB, charm's default OFI memory-pool block (`MEMPOOL_INIT_SIZE_MB_DEFAULT`), which the CXI path
registers whole to aggregate FI_MR_ENDPOINT registrations. One process per node registers it fine; several
processes sharing a node's NIC do not. It is NOT a per-process data-volume effect: the same 4-per-node shape
fails identically at 32 nodes, where each process holds a quarter of what it held at 8 nodes. The failure lands
just after the initial domain decomposition, i.e. on a pool EXPANSION during the first big particle exchange,
not at startup.

What does and does not help:

| init/expand block | ceiling | 4 processes per node | speed |
|---|---|---|---|
| 64 MB (default) | 512 MB (default) | fails | n/a |
| 32 MB | 128 MB | fails | n/a |
| 8 MB | 64 MB | runs | ~5x slower |
| 8 MB | 512 MB | runs | ~5x slower (initial gravity 282 s against 54 s) |

(`+ofi_mempool_init_size_mb`, `+ofi_mempool_expand_size_mb`, `+ofi_mempool_max_size_mb`.) The ceiling is not
the constraint; the block size is, and the block size that performs is the one that exhausts the node budget.
Dropping `FI_MR_CACHE_MONITOR=userfaultfd` / `FI_CXI_RX_MATCH_MODE=hybrid` changes nothing. The shared-memory
alternatives the OFI layer's own comment recommends for intra-node traffic (XPMEM, CMA) are not reachable:
their option files exist for gni/netlrts/verbs and for the generic `ofi` arch, but not for `ofi-crayshasta`,
and supplying them means adding files to the charm tree. So on the current stack, the OFI BUILD is limited to
one process per node. That is an ofi-crayshasta limitation, not a machine one: the MPI build below runs 4 and 8
processes per node without trouble, because charm's MPI layer registers nothing with the NIC itself.

Reference point (80M particles, 8 nodes, one process per node, 55 workers + 1 comm, 14336 tree pieces, same
input and decomposition as the reconverse runs): OFI build 45.7 s per big step against reconverse 14.9 s with
`+old-scheduler`. Do NOT read that as "reconverse is 3x faster": one process per node is the wrong shape for
classic charm, which has a comm thread per process. At its own best shape the MPI build reaches 17.5 s, within
17% of reconverse. See the MPI section below.

## Classic charm on the MPI layer, and the right process shape (2026-09-28)

    ./build ChaNGa mpi-linux-x86_64 smp --with-production -j8      # Cray MPICH 8.1.31, exit 0

Runs several processes per node without the registration problem above. Cray MPICH moves same-node messages
above 8 KB with CMA (`MPICH_SMP_SINGLE_COPY_MODE=CMA`, printed by `MPICH_ENV_DISPLAY=1`), never touching the
NIC, which is what the OFI layer's own source comment says should be done and does not implement here.

Shape sweep, 8 nodes, 80M particles, -p 14336, medians of 2 reps, `+setcpuaffinity`, all runs clean:

| processes per node | one per | workers each | before | after | after/before |
|---|---|---|---|---|---|
| 1 | whole node | 55 | 54.08 s | 22.46 s | 0.415 |
| 4 | NUMA domain | 13 | 17.54 s | 17.35 s | 0.989 |
| 8 | L3 region | 6 | 17.71 s | 17.52 s | 0.989 |

- **Use several processes per node for classic charm: 3.1x faster than one.** One per NUMA domain (4) and one
  per L3 region (8) are equivalent; there is no reason to prefer the finer split.
- The process-shared node cache is worth 2.4x at 55 threads per process and nothing at 13 or 6, which is the
  idle relationship in charm_best_practices.md seen again.
- **`MPICH_OFI_NIC_POLICY`**: Cray MPICH picks a NIC per NUMA domain by default, so ONE process per node
  spanning all four domains aborts in `MPI_Init` with "Unable to use a NIC_POLICY of 'NUMA'. Rank N is not
  confined to a single NUMA node". Set `MPICH_OFI_NIC_POLICY=ROUND-ROBIN` for that shape. At 4 per node the
  policy makes no measurable difference (182.5 s NUMA against 190.3 s round-robin).
  EXTENDED 2026-11-15: any run with `SLURM_CPU_BIND=none` (no Slurm binding) needs
  `MPICH_OFI_NIC_POLICY=ROUND-ROBIN` at ANY number of processes per node, not only one: the beta1 MPI-interop
  job (charm on reconverse with Cray MPICH 9.1.0, 2 nodes x 2 processes) aborted in `MPI_Init` with the same
  message ("Rank 0 is not confined to a single NUMA node") and passed with the variable set (jobs 5924864,
  5925091). The 4-per-node runs above used `--cpu-bind=cores`, which confines each rank to one domain.
- Slurm's `--cpu-bind=cores -c $((56/ppn))` already hands rank r exactly NUMA domain r
  (1-15, 17-31, 33-47, 49-63 for 4 per node). No manual map is needed or wanted; see the affinity trap below.

## Shrinking a queued job's walltime gets it backfilled (2026-09-28)

A 2-node job requesting 2 h was projected to start 5 h later (484 higher-priority jobs pending). Reducing the
limit IN PLACE, no cancel and the same job id, got it running within minutes:

    scontrol update JobId=<id> TimeLimit=00:30:00

Slurm lets a user lower a job's time limit but not raise it. Ask for what the work needs: an oversized `-t`
costs backfill opportunities, and on this machine that cost hours rather than minutes.
Seen again 2026-11-15 at 16 nodes: a job about 2 h behind higher-priority work started within the hour after
`scontrol update JobId=<id> TimeLimit=00:20:00` (from 30 min).


## Two affinity traps that cost a 10x and a 40x misconfiguration (2026-09-28)

- **`+pemap L<n>` logical indices are numbered over the WHOLE MACHINE, not over the calling process's cpuset.**
  With one process per node that is harmless. With 4 processes per node, `+pemap L0-12 +commap L13` makes all
  four ranks resolve to the SAME thirteen cores: 52 threads on 13 cores, 42 cores idle, and the step time goes
  from 17.4 s to 185.5 s. For more than one process per node use `+setcpuaffinity` and let charm spread inside
  the cpuset Slurm already set, or build a per-rank OS-index map. Charm warns ("Multiple PEs assigned to same
  core") -- capture that warning in the job script's own RESULT line and gate on it, or a 10x misconfiguration
  reads as a performance result.
- **`sbatch --export` separates assignments with commas**, so an affinity map containing commas is truncated at
  the first one: `AFF=+pemap 1-7,9-15,...` arrives as `+pemap 1-7`, putting 55 threads on 7 cores (run timed
  out at 900 s). Set such maps inside the batch script, never through `--export`.
- Note the OFI build's automatic affinity is not a drop-in either: `+setcpuaffinity` there assigns PE i to OS
  core i starting at core 0, which Frontier reserves, and the run aborts with "CmiSetCPUAffinity failed to bind
  PE #0 to PU P#0". For one process per node on that build use the explicit 56-core map recorded above.

## Hardware counters and profiling on compute nodes (2026-10-12)

Measured in-job (perf 6.4.0, kernel 6.4.0-150700.53.78-default, glibc 2.38):

- `perf_event_paranoid` is 1: per-process `perf stat` and user-space `perf record` (fp and dwarf call graphs) work
  without `-a`; kernel symbols are restricted (kptr_restrict), so kernel frames print as raw addresses.
- The named AMD events (`ls_dmnd_fills_from_sys.*`) are unknown to this perf (no event JSON for family 19h model 30h).
  Raw PMCx043 umasks work: `r0243` int_cache (L3 or another L2 in the CCX), `r0443` ext_cache_local (another CCX, same
  NUMA node), `r0843` mem_io_local, `r1043` ext_cache_remote, `r4043` mem_io_remote. Five hardware counters; more
  events are multiplexed. The `amd_l3` uncore PMU exists but takes raw `event=,umask=` only and cannot be attributed to
  one process without `-a`.
- `perf lock` and `perf trace` are unusable (no access to /sys/kernel/tracing); `perf record -e context-switches
  -e page-faults -c N --call-graph dwarf -m 4096` is the substitute for "who sleeps on a lock" (the default mmap
  buffer lost 96% of samples at `-c 20` on a 56-thread process; `-m 4096 -c 100` lost none). strace exists.
- No AMD uProf, no likwid. Modules: papi (default 7.1.0.4), hpctoolkit, omnitrace, Cray perftools.
- THP: `enabled` is `never`, `defrag` is `madvise`.
- A node reports 128 CPUs, NPS4 (NUMA node n = cores 16n-16n+15 and their SMT siblings), 8 L3 instances of 32 MB.
- slurmctld timeouts: on 2026-10-12 roughly one `srun` in fifteen failed with `Unable to confirm allocation for job
  <id>: Socket timed out on send/recv operation` before any task started (exit 1, about 35 s), and `squeue`/`sacct`
  calls failed the same way. Gate every step on the banner, retry that signature once inside the job script, and
  treat a failed `squeue` as "still running" in any watcher loop.
- perf data of a 56-thread process at `-F 99 --call-graph dwarf,8192` is 120-420 MB per 10 s run; write it to Lustre.
- jemalloc is not installed anywhere (no module, no system package, no Spack entry); build 5.4.0 from the release
  tarball (`./configure --prefix=... && make -j8 && make install`, under a minute).
- glibc `mallopt` (mmap threshold 32 MB, trim 1 GB, top pad 256 MB) at startup, which cut FoF3's page faults 37x and
  sped it up 1.48x on Anvil (kernel 4.18, glibc 2.28), changes page-fault counts by 0-3% here and timed results by -4%
  to +9% (2026-10-12, 2 nodes, Task Bench, SSSP, FoF3 80M). Do not carry the Anvil malloc result to this machine
  without measuring it.

## AMPI on reconverse: run with address space randomization off (2026-10-28)

AMPI jobs whose ranks migrate between processes, or restart from a checkpoint in new processes, must run with
address space randomization off: a migrated or restored thread resumes on a stack holding return addresses into the
program and into libreconverse, which are valid only if the code sits at the same address in every process. Under
Slurm the prefix goes INSIDE the launch, after srun's arguments: `srun ... setarch x86_64 -R ./app +pe N`. slurmd
starts the tasks, so `setarch -R srun ...` sets the flag on srun only and the tasks run randomized. As of charm branch
`reconverse-launch-setarch` (2026-10-28), `testrun` (every `make test`, including `TESTRUN_LAUNCHER`) and `ampirun`
add the prefix automatically on Linux; opt out with `TESTRUN_VA_RANDOMIZATION=1` / `AMPIRUN_VA_RANDOMIZATION=1`.

## Large messages: the kdreg2 default and zerocopy (2026-11-15)

The site environment sets `FI_MR_CACHE_MONITOR=kdreg2` and `FI_CXI_ATS=0` for every job (printed in each
beta1 job's provenance block; the job scripts set neither). So "do not set FI_MR_CACHE_MONITOR" means kdreg2.
Measured with `benchmarks/charm++/pingpong`, 2 nodes x 1 process, `+pe 2`, charm `db8320b08`, reconverse
`bbb92e1`, medians of 5 interleaved repeats (job 5926152): at 16 MB the "Groups (1 KB pipe, no memcpy, no
allocs)" phase takes 169651 us under kdreg2 against 46242 us under `userfaultfd` and 46073 us under
`memhooks`, and the 2 KB pipe phase 147130 against 23948 and 23877 us: kdreg2 is 3.7-6.2x slower on these
pipelined phases, which send many small pieces of one large registered buffer. At 1 MB the same phases differ
by 3%. Measure with `FI_MR_CACHE_MONITOR=userfaultfd` before attributing large-message cost to Charm++.

Zerocopy on Frontier (same runs): the zerocopy API is 3.6x slower than plain messages at 16 MB between two
nodes, and no tested configuration (`+lci_ndevices 2`, userfaultfd, memhooks) changes that, while Anvil (8%)
and Delta (about parity) do not show the gap. Tracked in charm issue #4270.

GPU runs and the monitor choice (2027-01-02, from Delta; not reproduced here): libfabric before 2.8 has, in its ROCr
(AMD) memory monitor, the same deadlock as the CUDA one in `charm_best_practices.md` ("libfabric's CUDA memory monitor
can deadlock two PEs of a GPU process"); 2.8.0 fixed it. The default libfabric here is 2.3.1. On Delta, kdreg2 avoided
the CUDA version (20 of 20 runs), so the site default probably avoids this one too. A GPU run with 2 or more PEs per
process that sets another `FI_MR_CACHE_MONITOR` should also set `FI_MR_ROCR_CACHE_MONITOR_ENABLED=0`.

## GPU binding flags and what each task actually sees (2026-12-15, jobs 6183066, 6183068)

With `SLURM_CPU_BIND=none` (every task's CPU mask is the whole node), `srun -N1 -n8 --gpus-per-task=1 --gpu-bind=closest`
gave every task `ROCR_VISIBLE_DEVICES=0,1,2,3,4,5,6,7`: "closest" picks GCDs by CPU affinity, and with no CPU binding
all GCDs are closest. `--gpu-bind=single:1` or `--gpu-bind=map_gpu:0,...,7` gave task r `ROCR_VISIBLE_DEVICES=r`;
`--cpu-bind=cores --gpu-bind=closest` gave one GCD per task in topology order (4,5,2,3,6,7,0,1). `--gpus=8
--gpu-bind=none`, `--gres=gpu:8` and `--gres=gpu:8 --gpu-bind=none` gave every task all 8. `rocm-smi` lists all GPUs
regardless of `ROCR_VISIBLE_DEVICES`, so check the variable (or the program's own device count), not rocm-smi.
Same lesson as Delta's 2026-12-14 note: print the visibility variable per task before trusting a binding flag.
Under Slurm's DEFAULT CPU binding (no `SLURM_CPU_BIND=none`), `srun -N1 -n2 -c 8 --gpus-per-task=1 --gpu-bind=closest`
gave task 0 `ROCR_VISIBLE_DEVICES=0` and task 1 `0,1` (CPU sets 1-2,49-54 and 55,57-63): "one GPU per task" is not
what each task got there either (2026-12-15, jobs 6186528, 6186530).

## GPU clock and network-written flags on MI250X (2026-12-24, jobs 6227723, 6227750)

- `wall_clock64()` runs at 25 MHz here, not 100 MHz: `hipDeviceAttributeWallClockRate` reports 25000 kHz, and a check
  against the host clock over 2 s agreed to 1 part in 100,000 (rocm/6.2.4).
- A running kernel sees a flag that the NIC writes into its GPU's memory, also in ordinary coarse-grained `hipMalloc`
  memory. In 2-node runs (8 B to 1 MB, GCDs 0 and 1) it never saw the flag before the data, whether the flag was sent after
  the data was reported delivered or right behind it (0 wrong in 612,000 exchanges per mode, GCD and memory type). The
  kernel used atomic loads on the flag and a system-scope fence before reading the data. Flag right behind the data:
  about 10 us per small exchange, against 16 us when waiting for delivery.

## Which GCD sits next to which NIC (2026-12-15, job 6186469)

Each Slingshot NIC shares a PCI host bridge with exactly one GCD (sysfs `readlink /sys/class/cxi/cxi*/device` and
`/sys/bus/pci/drivers/amdgpu/*`, confirmed by `lstopo`):

    cxi0 c5:00.0 (NUMA 3)  <->  GCD 1 c6:00.0      cxi2 d5:00.0 (NUMA 0)  <->  GCD 5 d6:00.0
    cxi1 cd:00.0 (NUMA 1)  <->  GCD 3 ce:00.0      cxi3 dd:00.0 (NUMA 2)  <->  GCD 7 de:00.0

GCD numbers are HIP ordinals with all 8 visible (KFD node order = rocm-smi order = PCI bus order). The even GCD of
each pair (0, 2, 4, 6) is on a separate host bridge of the same NUMA node. For a GPUDirect measurement through
LCI's default device (cxi0), use GCD 1.

## Device-memory put with signal through LCI is not slowed by delivery completion here (2026-12-15)

LCI f54e1d8 on libfabric 2.3.1 cxi emulates a put with signal as a write with `FI_DELIVERY_COMPLETE` followed by a
zero-length message. On Delta (A100/A40) that path ran device-to-device at 11.3-13.3 GB/s one way and 3.5-4.7 GB/s per
direction with both directions busy. On Frontier (MI250X, 2 nodes x 1 process, GCD 0, reconverse at charm's recharm
pin d4cd713, both rocm 6.2.4 and 7.2.0) the same emulated path gives 19.5 GB/s one way and 36 GB/s both ways
(18 per direction), against 22 / 41 GB/s for RDMA gets. Do not carry the Delta delivery-completion penalty to Frontier.

Also measured the same day: a NIC write into GCD memory followed by a kernel launched after the host saw the
completion showed no stale data on MI250X, with or without a system-scope fence and acquire loads in the kernel
(0 mismatches in 20 stress runs of 7 sizes x 20,000 puts, 1 node and 2 nodes, both ROCm versions; and 0 mismatched
words in every-word kernel checks of 20,000 rounds of up to 4 MiB). HIP has no GPUDirect flush call to compare with.

HIP API note: `hipHostAllocMapped` does not exist (rocm 6.2.4: undeclared identifier); code written as
`cuda`->`hip` token substitution of `cudaHostAlloc(..., cudaHostAllocMapped)` must use
`hipHostMalloc(..., hipHostMallocMapped)`.

## RDMA bandwidth: raw tools, and destination alignment (2026-12-17)

HPE's libcxi tools are installed on compute nodes and need no libfabric: `cxi_read_bw`, `cxi_write_bw`,
`cxi_stat` (`/usr/bin`). Server and client must be two ranks of ONE srun step (separate steps get separate
VNIs and fail with VNI_NOT_FOUND); pass `-v ${SLINGSHOT_SVC_IDS%%,*}` and give the client the server's
hostname. Measured host-memory rates, 2 nodes, one operation in flight: read 4 MB in 199-205 us (about 21
GB/s), write in 177-182 us (23-24 GB/s); 16 in flight 22.5 / 24.2 GB/s. A minimal libfabric RMA program reaches
the same (189.5 / 177.2 us). NIC address-translation counters are readable without privileges under
`/sys/class/cxi/cxi0/device/telemetry/atu_*`.

The NIC writes 2-3.5x slower into a destination that is not 64-byte aligned (see charm_best_practices.md,
"RDMA destination alignment"). Compute-node facts checked the same day: THP `never`, `nr_hugepages=0` (so
`--use-hp=2M` cannot run), cxi_ss1 `hugepage_threshold=1`, `device_hugepage_enable=Y`, ATS not available
(`FI_CXI_ATS=1` gives `cxil_map: write error`). fabtests `fi_rma_bw` at `-W 1` reported only 5-7 GB/s
everywhere; do not use it as the ceiling.

Device memory and the 64-byte fix (2026-12-18, campaign files under commperf-experiments
`g0-experiments/frontier-4270/ALIGN-VERIFY-RESULTS.md`): the same penalty exists for GCD memory, sized by the
GCD's position. Measured with a libfabric program (`hipMalloc` + `FI_HMEM_ROCR`), 4 MB, one in flight, device
to device, destination at 16 (or 32) mod 64 against 0:

    GCD 1 + cxi0, GCD 3 + cxi1 (same host bridge)   read 177 -> 177 us    write 177 -> 377-396 us
    GCD 0 + cxi0, GCD 2 + cxi1 (other bridge)       read 177 -> 460-492   write 177 -> 902-910 us

Even GCDs never share a bridge with a NIC, so with one process per GCD half of them are in the bad case.
Through Charm++ the same holds for CkPut into a device region at a misaligned offset (GCD 0: 928 against
200 us) and for the `CkDeviceBuffer` receive pointer (GCD 0: 8.0 against 21.5 GB/s; GCD 1: unchanged,
because that path is a get).

**Slurm does not pass an exported `ROCR_VISIBLE_DEVICES` into `srun` steps.** The batch shell had
`ROCR_VISIBLE_DEVICES=0,...,7` (set by Slurm) and in a step launched from it the variable was unset; with
`export ROCR_VISIBLE_DEVICES=1` in the script, every process still used GCD 0 (`c1:00.0`) instead of GCD 1. `HIP_VISIBLE_DEVICES=1` does reach the tasks (they reported `c6:00.0`). Gate on the PCI address the
program reports (`hipDeviceGetPCIBusId`), not on the variable you set.

## The LCI alert flood with a full pool, and a 4-PE-per-process map (2026-12-19)

Barnes-Hut load-balancing runs (16.8M particles, about 40,000 tree pieces), reconverse `f336a26`,
LCI `60e8298`, libfabric 2.3.1, 8 processes x 4 PEs per node. Campaign files: lbsim-experiments
`frontier-bh/RESULTS.md`, sections 6.2, 6.3 and 7.

- **The flood with the pool full.** At 2048 PEs (64 nodes, 512 processes) the `Deadlock alert`
  flood came with `LCI_ATTR_NPACKETS=1048576`, and the alert line itself reported the pool full
  (`current packet pool size 1048576`), up to 1.3M alert lines in 35 s. So at this scale the
  pool is not what runs out. Reading of the LCI source (not tested): `refill_recvs` prints the
  alert when the device has no posted receives after trying to post; it posts at most
  `net_max_recvs` (default 4096, environment `LCI_ATTR_NET_MAX_RECVS`; reconverse clamps it to
  npackets / 2 / devices). Raising `LCI_ATTR_NET_MAX_RECVS` is the untested next step.
- **Where it starts.** In every 2048-PE run the first alert line was the line after the
  application's "decomposition done" print, i.e. in the particle redistribution that follows. An
  application change that cut that step's messages about 6x (each PE sends only to the pieces it
  has particles for, instead of to every piece) did not stop the flood (one run each).
- **At 1024 PEs (256 processes) the alerts are transient and not deterministic.** One run was
  stopped by its alert guard and its rerun with the 1M pool passed; a pre-run with 63,949 alerts
  completed with normal iteration times; two runs alerted in different steps. Gate every job on
  zero alert lines and cap the log size, as above.
- **512 and fewer processes:** no alerts with the 1M pool.

A 4-PE-per-process map, verified by the `+showcpuaffinity` readback at 1, 2, 4, 16, 32 and 64
nodes (every PE on its map entry, no "Multiple PEs assigned to same core"):

    srun -N <n> -n <8n> --ntasks-per-node=8 -c 7 --cpu-bind=none --distribution=block:block \
        app +ppn 4 +pemap 1-4,9-12,17-20,25-28,33-36,41-44,49-52,57-60 +showcpuaffinity

(the first four cores of each L3 region, OS indices). plain `srun`; `--network=single_node_vni`
on one-node runs only; `PMI_MAX_KVS_ENTRIES=65536`.

The erand48 race that made identical multi-threaded runs diverge on this machine's glibc (2.38)
is a general lesson: charm_best_practices.md, 2026-12-19.

## The site test tier in late 2026: size, launcher width, launch stalls (2026-12-22)

From the v9.0.0-beta2 pre-tag check (charm e9861807f, reconverse 93b6cbe; frontier-experiments
`tasks/2026-12-21-beta2-sitecheck/RESULTS.md`, jobs 6217042-6217351).

- **The tier is three times bigger than at beta1.** The CI list (82 directories, 81 without objloads)
  makes about 1,300 launches per node count; `tests/reconverse-site-run.sh` with both passes took
  27 min on 1 node and did not fit 45 min on 2 nodes (srun startup is about 1-2 s per launch;
  tests/charm++/persistent alone is 95 launches). Size a job at about 30 min per pass pair, or run
  only the multi-process pass at the larger node counts (the 1-process pass is `srun -N1 -n1` at
  any node count). 2 nodes x 2 processes, multi pass only: about 15 min.
- **The script's single-process width is too small now.** Its `-N1 -c8` was written when the
  largest case was `+p6`; zc_post_async's `post_and_match` has `+p23` lines (since 2026-11-16) and
  reconverse's oversubscription check aborts them ("Multiple PEs assigned to same core"). With
  `-c32` they pass.
- **Intermittent launch stalls.** 8 of about 4,000 launches printed nothing and stalled until the
  60 s cap (reconverse flushes its banner, so they stopped before or inside network
  initialisation), in time clusters (09:52-09:59, 10:27-10:29, 10:44, 10:58 EST) across 5 jobs and
  12 nodes, with clean runs in between, including 60 targeted repeats. In one instance a launcher
  wrapper with no Charm++ code also stalled: it never created its record file in the Lustre run
  directory. Cross-node GPU runs of one command varied 2-59 s and twice stalled past 120 s in the
  same period, under kdreg2 and userfaultfd alike. Most consistent with shared-filesystem stalls;
  not proven (no backtrace was caught). Next time: copy binaries and libraries to node-local /tmp,
  and have any hang catcher write to /tmp first.
- gdb attaches to your own processes on compute nodes (`/usr/bin/gdb` 16.3, no Yama ptrace
  restriction), from an overlapping step:
  `srun --overlap --jobid=$SLURM_JOB_ID -N<n> --ntasks-per-node=1 bash -c 'gdb -p <pid> -batch -ex "thread apply all bt"'`.
- An unquoted heredoc that writes a job script runs any backquoted text in it, including in a
  comment: use a quoted delimiter (`<<'EOF'`) for script bodies.

## System-scope fences in MI250X kernels are expensive: issue one, not one per thread (2026-12-24, jobs 6228838, 6228859)

On gfx90a a system-scope fence compiles to `buffer_wbl2` / `buffer_invl2`: write back and invalidate the level-2 cache of the
whole GCD. In a long-running Jacobi kernel (one node, no network, rocm/6.2.4), fences issued by every thread cost 185-470 us
per iteration. One fence per block of data and direction, with the other threads synchronizing with that thread at device
scope, cost 7-32 us. On 2 nodes that change took an iteration from 107 to 18 us (64x64 cells) and from 272 to 49 us
(256x256 cells). Caution: at 8 and 16 nodes 5 of 17 runs of the one-fence version gave wrong results or got stuck, cause
not established (the fence change itself, or a network race that shorter iterations expose), so verify results at
scale before using the pattern. Code: frontier-experiments `tasks/2026-12-24-device-dag-fence`.

## Reaching a port on a compute node from a laptop (tested 2026-12-24)

A login node can open TCP connections to a user's compute node, so ssh forwarding works; the only cost is one
passcode per ssh login. `ssh -D 127.0.0.1:18080 USER@frontier.olcf.ornl.gov` (a SOCKS proxy on the laptop, through
that one login) reaches any node and port, including jobs started after the login: from the laptop,
`curl --socks5-hostname 127.0.0.1:18080 http://frontier00337:8765/` got answers from a python http.server in a batch
job, about 0.1 s per request. A port with nothing listening shows up as "connection to proxy closed".
`ssh -L PORT:NODE:PORT` is what OLCF documents (Vampir page), but it must name the node at login time.
Use this for CCS (`++server ++server-port N`, always with `++server-auth`), profilers and web interfaces.

## Launch and probe facts from 2026-12-27 (frontier-experiments `tasks/2026-12-27-*`)

- `PMI_MAX_KVS_ENTRIES=524288` works at 1024 processes x 7 PEs (128 nodes, 8 per node; job 6239409) and at 512 x 7
  (job 6239416), default LCI device count. 65536 had been too small for ChaNGa at 512 x 7.
- With plain `srun`, `+p N` is the number of PEs per PROCESS and `+pe N` the total: `srun -n2 ./app +p16` starts
  2 processes with 16 PEs each (32 PEs). A `+p8` in a test Makefile means a total only because `testrun` converts it.
- `AMD_LOG_LEVEL=1` prints HIP errors but not the return codes of API calls. To see whether a call such as `hipEventRecord`
  failed, use `AMD_LOG_LEVEL=3` and look for `<call>: Returned hip...` (rocm/6.2.4).

## Short waits, compilers and an environment trap (2026-12-28)

- The `debug` QOS (`sbatch -q debug`, or `scontrol update JobId=<id> QOS=debug` for a job that is already pending) starts small
  and short jobs much sooner than the normal queue: a 2-node job that had waited 4 h in `normal` started 40 minutes after the
  change, and jobs of 1 to 128 nodes submitted at night started within minutes to half an hour. Limits: one submitted job per user, 2 h
  walltime.
- The login environment sets `CPU=x86_64`. A script that reads an optional variable named `CPU` picks it up; run it with
  `env -u CPU`.
- gcc-native/14.2 is the newest GNU compiler that loads with PrgEnv-gnu (gcc/15 and gcc/16 did not load). It fails with an
  internal compiler error on Charm++'s C++20 coroutine test sparse-coro at every optimization level; 13.3.1 compiles it.
- A job may see 56 CPUs in `SLURM_CPUS_ON_NODE` (the usable cores), not 64 or 128.

## A process of a second srun step joining a running job (2026-12-28, jobs 6245254, 6245269)

From the first Frontier runs of rescale (frontier-experiments `tasks/2026-12-28-rescale-90`), 2 nodes, `srun --overlap`:

- With `--network=job_vni` on both steps, a one-process step can join a job that runs on both nodes and exchange data with it.
- It is not reliable when the steps start at the same moment: 1 of 53 joining steps in each of two jobs exited at once with code
  255. In the job where the message was kept it was the known `fi_domain` "Function not implemented" (no VNI on the node). The
  other processes then waited for it until they were killed. Whether starting the joining steps later avoids this was not tested.
- When the first step runs on one node only, `job_vni` fails every time, for both steps.
- UPDATED 2026-12-29 (jobs 6245606, 6245645, `tasks/2026-12-29-rescale-90-rerun`): `single_node_vni` does not help. With
  `job_vni,single_node_vni` on both steps, Slurm refuses one task on the node they share ("Error configuring interconnect"); with
  `single_node_vni` alone both steps start but cannot communicate ("Network completion failed"). Use `job_vni` alone.
  With 8 processes joining at the moment the job starts, 7 of 160 joining steps failed with the `fi_domain` message.
- A one-node step gets no VNI from `job_vni` (`SLINGSHOT_VNIS` is unset in it), but it works while a two-node `job_vni` step is open on the
  same nodes (job 6246043, `tasks/2026-12-29-rescale-90-vni`). One-process starts: 0 of 6 without such a step, 6 of 6 with a second step
  `srun --overlap --network=job_vni -N 2 -n 2 --ntasks-per-node=1 sleep ...` kept open. But while that step is open, every
  further two-node step is refused ("Error configuring interconnect", 20 of 20), so do not use it for a job on several nodes.
- **Recipe (2026-12-29).** All steps with `srun --overlap --network=job_vni`. Job on two or more nodes: start the joining steps after the
  job's first output (10 of 10 cases, 80 processes, in job 6246043; starting all at once passed 6 of 6 there and failed in some
  cases of the earlier jobs, so the delay is a precaution, not a proven cure). Job that starts on one node: keep the `sleep` step
  above open over all nodes (tested with 1 process and 3 joining).
- `tail -5 a b` (old option form with several files) fails here: "option used in invalid context". Write `tail -n 5 a b`.

## Launch stalls again: give the first start 120 s (2026-12-29)

Three jobs that started between 20:30 and 20:33 EST (two of 32 nodes, one of 8, 8 processes per node, programs and libraries on
Lustre) printed no Reconverse banner in 40 to 60 s and were killed. In one, 187 of 256 processes were in Cray PMI's start-up barrier
(`control_nets_join: _pmi_smp_barrier failed` after the kill) and the rest had not reported. From 21:35 the same programs started
in 2 to 5 s on 8, 32 and 128 nodes. Cause not found (slow shared filesystems suspected, as on 2026-12-22). In a job script, let the first
start have 120 s, keep the per-run limit short after that, and wait an hour before resubmitting; an immediate resubmission failed too.
