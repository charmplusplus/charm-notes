# NCSA Delta — machine reference (cross-project)

Machine facts, module recipe, and Slurm idioms for building and running
Charm++/reconverse on NCSA Delta. Keep project status out of this file.
First recorded 2026-09-15 from a CUDA (charm-on-reconverse) build and GPU runs.

## Machine

Cray Shasta, Slingshot-11 interconnect, RHEL 9. Login nodes
`dt-loginNN.delta.ncsa.illinois.edu`. CPU nodes are AMD Milan; GPU nodes are
64 cores with 4 GPUs each. Two GPU families:

| partition | GPU | arch | nodes | max nodes/job | max wall | priority |
|---|---|---|---|---|---|---|
| `gpuA100x4` | A100-SXM4-40GB | sm_80 | 99 (`gpua[002-100]`) | unlimited | 2 d | tier 100 |
| `gpuA100x4-interactive` | same | sm_80 | 100 | **4** | **1 h** | **tier 10000** |
| `gpuA40x4` | A40 | sm_86 | 98 (`gpub*`) | unlimited | 2 d | tier 100 |
| `gpuA40x4-interactive` | same | sm_86 | 100 | **4** | **1 h** | **tier 10000** |

**The interactive partitions are the practical route for validation work.**
On 2026-09-15 both production GPU partitions had ~1750 jobs pending while the
interactive ones had 2, and every interactive job started within seconds. They
take up to 4 nodes and 1 hour, which covers single-node and multi-node
correctness runs; their QOS allows **1 running and 2 submitted jobs per user**,
so chain jobs rather than submitting a batch of them. `DefMemPerCPU=1000`, so
pass an explicit `--mem` (e.g. `--mem=32g`) for anything that needs host memory.

`sinfo -p <partition> -o "%T %D"` plus `squeue -p <partition> -t PD -h | wc -l`
is the check worth doing before choosing A100 vs A40; build for the one you
get (`CUDA_ARCH=sm_80` A100, `sm_86` A40).

**Login-node limits (NCSA policy, 2026-12-01):** a process started outside
the batch system is killed after 30 CPU minutes or 7 days of wall time; the
admins email the account owner. A forgotten `tail -F` of a job's output was
killed this way on dt-login04. Wait for jobs from the laptop with short ssh
calls, and kill any watcher when its job ends.

## Access model (Duo two-factor)

Every new connection to `login.delta.ncsa.illinois.edu` needs a Duo push, so an
agent session cannot open one on its own. The working arrangement is an SSH
control master that a human opens once interactively and that everything else
reuses. In the laptop's `~/.ssh/config`:

    Host delta
        HostName login.delta.ncsa.illinois.edu
        User <your-ncsa-username>
        ControlMaster auto
        ControlPath ~/.ssh/cm-%r@%h:%p
        ControlPersist 12h

**Password rejected although correct (2026-09-24):** pasting the NCSA
password from 1Password into the ssh prompt added extra characters, and every
attempt failed as "Permission denied" with nothing pointing at the paste.
Type it, or check what the password manager inserts. `kinit lkale@NCSA.EDU`
tests the Kerberos password on its own and names the failure (incorrect /
expired / revoked), which ssh does not. The identity portal accepting an
ACCESS (CILogon) login proves nothing about the NCSA Kerberos password; they
are separate. Note each ssh attempt allows 3 password tries, so a few failed
attempts can trip an account lockout.

The human runs `ssh delta` once and answers Duo; after that `ssh delta '<cmd>'`
and `scp delta:...` multiplex over the master with no prompt. Check with
`ssh -O check delta` ("Master running (pid=...)"); if it reports no master,
stop and ask the human to reopen it rather than triggering a Duo prompt.

## Accounts and storage

`accounts` prints the allocations and remaining hours, e.g.

    Account                        Balance(Hours)   Deposited(Hours)  Project
    <proj>-delta-cpu                        60508             69579   ...
    <proj>-delta-gpu                          922              2943   ...

GPU jobs must use the `-gpu` account; CPU jobs the `-cpu` one. GPU hours are
billed per GPU (`TRESBillingWeights` charges GRES/gpu=2000 on A100), so a
2-GPU 25-minute job is under one GPU-hour — cheap enough to re-run, but not to
leave idle in an interactive allocation.

Writable space: `/projects/<alloc>/<user>` (persistent, where builds belong)
and `/work/hdd/<alloc>/<user>` (scratch). Home is small.

## Module recipe (CUDA build)

The login default environment already carries most of it: `PrgEnv-gnu/8.7.0`
(`gcc-native/14`, gcc 14.2.1), `cudatoolkit/26.5_13.2` (CUDA 13.2, which sets
`CUDA_HOME` and `CUDATOOLKIT_HOME` to the hpc_sdk prefix), `libfabric/2.3.1`,
`craype-network-ofi`, `craype-accel-nvidia80`. The one thing to add is cmake —
the system cmake is 3.26.5:

    module load cmake/3.31.8

There is **no hwloc module and none is needed**: hwloc 2.x is installed system
wide (`/usr/include/hwloc.h`, `/usr/lib64/libhwloc.so`, with a `.pc` file) and
reconverse's `find_package(HWLOC)` picks it up with no cmake arguments, giving
`RECONVERSE_ENABLE_CPU_AFFINITY:BOOL=ON`. PMI1, PMI2 and PMIx libraries are all
present in `/usr/lib64` and LCT builds all three backends.

Also export, per charm's `tests/reconverse-site-run.sh` case `delta`:

    export FI_PROVIDER=cxi
    export LCI_NETWORK_BACKENDS=ofi

For GPU runs with 2 or more PEs per process, also (2027-01-02):

    export FI_MR_CUDA_CACHE_MONITOR_ENABLED=0

Without it, libfabric 2.3.1's CUDA memory monitor can deadlock two PE threads, one in `cudaFree`/`cudaMalloc` and one
registering device memory (1-6 hangs in 20 runs of `region_device_migrate`). Keep it until reconverse sets it by default
(prepared, not merged). Details in `charm_best_practices.md`, "libfabric's CUDA memory monitor can deadlock two PEs of a
GPU process". Also do not run with `FI_PROVIDER=shm` on this libfabric: LCI segfaults on every message above 8116 bytes
and every region put; see the entry after that one for the workaround.

## Build command that works

From a fresh `git clone --recurse-submodules` of charm, on the login node:

    ./build charm++ reconverse-linux-x86_64 cuda -j8 --with-production

No `--with-cmake-args` needed. ~6 minutes; build dir
`reconverse-linux-x86_64-cuda`. Put `$CBUILD/lib` and `$CUDA_HOME/lib64` on
`LD_LIBRARY_PATH`. CUDA examples build in the build tree (its example
directories are symlinks to the sources) with, e.g.,
`make -C $CBUILD/examples/charm++/cuda/gpudirect/jacobi3d CUDA_ARCH=sm_80`.

Keep the module loads and exports in an `env-cuda.sh` sourced by both the login
shell and every batch script; `module` is not defined in a non-login shell, so
guard it with
`[ -z "$LMOD_CMD" ] && source /usr/share/lmod/lmod/init/bash`.

## Standalone reconverse build: ask for the LCI backend explicitly

Configuring reconverse on its own (not through charm's `./build`) with just

    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release

builds it with **no LCI backend** on Delta. `RECONVERSE_TRY_ENABLE_COMM_LCI2`
is ON by default, but LCI2 is not installed site wide and
`RECONVERSE_AUTOFETCH_LCI2` defaults to OFF, so the LCIv2 backend is skipped
without an error. Every rank then initializes as its own one-process job and
all multi-process tests pass vacuously — the same false pass as the
`--mpi=pmi2` trap below, from a different cause. Configure instead with

    cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
          -DRECONVERSE_AUTOFETCH_LCI2=ON

and confirm the startup banner reports the expected process count
(`Reconverse> Starting Reconverse with N processes`) before believing any
multi-process result. Observed 2026-09-16; it invalidated job 22124061.

## The launcher trap: use `--mpi=pmix`, not `--mpi=pmi2`

**`srun --mpi=pmi2` does not bootstrap a multi-process reconverse job on
Delta, and it fails silently.** Each rank initializes as its own job —
`Reconverse> Starting Reconverse with 1 process` printed once per rank — so a
2-process test runs as two isolated 1-process runs and a test that only checks
exit status false-passes. Forcing `LCT_PMI_BACKEND=pmi2` does not change it.
The cause is LCT's default backend order `pmix;pmi2;pmi1;...`: without the
pmix plugin the site's `libpmix` still initializes as a singleton of size 1.

    srun --mpi=pmix -N 2 --ntasks-per-node=1 -c 8 --gpus-per-task=1 ./app +pe 2
    # -> Reconverse> Starting Reconverse with 2 processes, 2 PEs, 1 PE per process

`--mpi=pmix` prints two harmless lines per step,
`PMIX ERROR: PMIX_ERR_FILE_OPEN_FAILURE in file gds_shmem2.c at line 1056`;
they are not a failure. Always confirm the "N processes" line before believing
a multi-process result. `srun --mpi=list` gives `none pmix pmi2 cray_shasta`.

charm's `tests/reconverse-site-run.sh` on the reviewed line now defaults
`SITE=delta` to `srun --mpi=pmix` (PR #3982, merged 2026-09-16), so
`LAUNCHER=` no longer has to be set there.

**A step on fewer nodes than the allocation can hang at start-up (2026-12-23,
reported second-hand, not reproduced here).** In a 4-node allocation, 2-node
`srun --mpi=pmix -N 2 ...` steps sometimes hung before the program started,
with a PMIx `collective timeout`. Naming the nodes of the step,
`srun -w <node1>,<node2> -N 2 ...`, avoided it. This is Slurm/PMIx behaviour,
not Charm++'s: if a step hangs before the "N processes" line, name its nodes.

Unlike Frontier, Delta does **not** need `--network=single_node_vni`:
single-node steps under the cxi provider work without it.

Reconverse rejects `+pe` and `+ppn` together ("Error: only one of +pe, +ppn and
+p may be specified"), so a Frontier-style `+pe 2 +ppn 1` becomes plain
`+pe 2` — `+pe` is the total PE count across processes and the per-process
split follows the launcher's rank count.

## sbatch recipe (GPU)

    #SBATCH -A <alloc>-delta-gpu
    #SBATCH -p gpuA100x4-interactive
    #SBATCH -N 1
    #SBATCH --ntasks=2
    #SBATCH --cpus-per-task=8
    #SBATCH --gpus-per-node=2
    #SBATCH --mem=32g
    #SBATCH -t 00:25:00

    source <workspace>/env-cuda.sh
    unset SLURM_CPUS_PER_TASK
    export SLURM_CPU_BIND=none SRUN_CPU_BIND=none
    nvidia-smi -L
    srun --mpi=pmix -n 2 -c 4 --gpus-per-task=1 ./app +pe 2

`--cpus-per-task` in the header and an explicit `-c` on each `srun` are both
needed; `unset SLURM_CPUS_PER_TASK` keeps the header value from colliding with
the per-step `-c`. Wrap each step in `timeout <s> stdbuf -o0 -e0` and follow it
with `echo "RESULT <name> exit=$?"` so a hang shows as exit 124 with its output
flushed instead of silently eating the whole allocation. A step that asks for
fewer nodes or tasks than the allocation is fine, so one allocation can hold
both a 1-node and a 2-node shape (allocate `-N 2 --ntasks-per-node=2
--gpus-per-node=2` and use `srun -N 1 -n 2` / `srun -N 2 --ntasks-per-node=1`).

**Reconverse's own ctest suite does not run inside an allocation.** It
launches its single-process tests as bare binaries, with no `srun`, and
inside a Slurm allocation those hang: LCI bootstraps from the inherited job
environment and waits for peers that never start. Split the suite — run the
bare-binary single-process tests on the login node and only the
`srun`-launched multi-process ones inside an allocation. Observed 2026-09-16
(job 22125300 hung this way).

## A CUDA build runs nowhere without a GPU, not even single-process (2026-11-08)

Any binary of a `reconverse-linux-x86_64 cuda` build, including a Python
extension that links its libcharm, aborts at startup on the login node:
`_deps/lci-src/src/accelerator/accelerator_cuda.cpp:169: 'cuInit(0)'`
failed. LCI is built with its CUDA accelerator and initializes the driver
before anything else runs, so the "single-process bare binary on the login
node" rule above holds only for CPU builds. Every smoke test of a CUDA
build, even `./app +pe 1`, goes into an allocation (`srun -n 1`). Also:
a build made with `./build charm4py ...` defines `CMK_CHARM4PY`, under which
every charmxi program aborts with "No callback for CkRegisterMainModule"
(init.C); C++ tests need a separate `./build charm++ ...` of the same source,
with its `lib/` first on `LD_LIBRARY_PATH` (which outranks the binaries'
RUNPATH). Seen while bringing the thin charm4py up on Delta, jobs 23670123
and 23670313.

## Classic Charm++ (ofi, Slingshot) build and launch (2026-09-23)

Target that works: `./build charm++ ofi-crayshasta smp cxi -j16 --with-production`
(main @ 163833d2d; startup prints "OFI CXI extensions enabled"). The `cxi`
option's script runs `module load cray-libpals cray-pmi libfabric`; Delta has
no `cray-libpals` module, so Lmod loads NOTHING from that line and the build
dies at `pmi_cray.h: No such file` / CrayNid.c `#error "Load the cray-pmi
module"`. Fix: before `./build`, `module load cray-pmi` and add
`/opt/cray/pals/1.8/lib/pkgconfig` to `PKG_CONFIG_PATH` and
`/opt/cray/pals/1.8/lib` to `LD_LIBRARY_PATH`. The Lmod "unknown module
cray-libpals" errors still print and are harmless.

Launch with `srun --mpi=cray_shasta` (not pmix) and `+ppn <workers>`; one
core per process goes to the comm thread, so `-c 8` fits `+ppn 7`. After a
segfault in one rank, srun did not tear down the step: wrap classic runs in
`timeout`. Reconverse CPU build (no cuda) is plain
`./build charm++ reconverse-linux-x86_64 -j16 --with-production`, run with
`srun --mpi=pmix`. Worked example: /projects/mzu/lkale/nokeep-audit
(env.sh, env-classic.sh, run.sbatch).

## Multi-process runs (reconverse/LCI over cxi) (2026-09-27)

From the ChaNGa node-cache campaign (lambb.00500, 1-8 nodes, account
mzu-delta-cpu; job script `audit.sbatch` in
/projects/mzu/lkale/software/changa-cache/audit).

- **cxi environment for more than one process per node.** With the
  default libfabric MR-cache monitor, every run with more than one
  process per node aborted at the first load-balancing migration with
  `cxil_map: write error` and LCI `backend_ofi.cpp register_memory_impl:394`
  `fi_mr_regattr` "Invalid argument" / "Bad address". Working setting,
  in addition to the existing `FI_PROVIDER=cxi` and
  `LCI_NETWORK_BACKENDS=ofi`:
  ```sh
  export FI_MR_CACHE_MONITOR=userfaultfd FI_CXI_RX_MATCH_MODE=hybrid
  ```
  **No longer needed from reconverse b23a7fb (reconverse #281, in charm
  from 30be41e21 / v9.0.0-alpha2, 2026-10-19):** reconverse turns LCI's
  registration cache off on OFI and sets hybrid RX matching itself.
  Verified on 2026-10-19 (job 23018835, 2 nodes, that tree): the site-run
  set, pingpong and megatest ran with neither variable set and the logs
  held no libfabric or LCI warning. Keep the export only for builds
  older than that pin.
  `FI_MR_CACHE_MONITOR=disabled` or `FI_MR_CACHE_MAX_COUNT=0` removes the
  registration error but then aborts with "LE resources not recovered
  during flow control. FI_CXI_RX_MATCH_MODE=[hybrid|software] is
  required", and is slow. `memhooks` fails like the default; `kdreg2` +
  hybrid timed out. (Triage jobs 22456361, 22456454.)
- **Put `ulimit -c 0` in job scripts.** Aborted ranks wrote 7-24 GB core
  files each into the working directory and filled the mzu 500 GB project
  quota once.
- **8-node hang with log flood.** At 8 nodes (8x64), two runs hung after
  the last "Big step" line until the timeout, with LCI printing
  `refill_recvs:172 ... Deadlock alert! The device does not have any
  posted recvs. (current packet pool size 19)` at about 70k lines/s
  (19.7 GB and 11.2 GB logs). Cap log growth: a watchdog on the login
  node cancelled any step whose log passed 1 GB. Treat 8-node timings as
  suspect until this is understood.
- **Partitions.** `cpu-preempt` preempted two jobs mid-campaign (one
  after 15 runs, one by another of our own jobs); `cpu-interactive` ran
  the short reruns; the main jobs used `cpu`.
- **Core map for the 128-core nodes** (NUMA domains are 16 contiguous
  cores; core 0 of each domain left free):
  - 64 PEs/node: `+pemap 1-8,17-24,33-40,49-56,65-72,81-88,97-104,113-120`
  - 120 PEs/node: `+pemap 1-15,17-31,33-47,49-63,65-79,81-95,97-111,113-127`

  Launch: `srun --mpi=pmix --cpu-bind=none -N<nodes> -n<np> -c<128/procs-per-node>
  ./ChaNGa +pe <total> +pemap <map> +showcpuaffinity` (the script also
  exports `SLURM_CPU_BIND=none SRUN_CPU_BIND=none`). Reconverse maps PE
  to core[globalPE mod list length], so the processes on a node take
  disjoint domains.
- **Moving large inputs.** Anvil to Delta, a 2.9 GB file (2902376480 B)
  streamed as `ssh anvil cat <f> | ssh delta 'cat > <f>'` through the
  laptop's shared ssh connections took 144 s; check md5 on both ends.

## CCS from a laptop to a running job (2026-10-20)

Reconverse has no charmrun relay: PE 0 of the job listens on its compute
node. Give the job a fixed port (`++server ++server-port 1234`; the output
prints `ccs: Server IP = <addr>, Server port = 1234`), then forward from the
laptop through the login node, `ssh -L 1234:<node>:1234 delta`, and point
the client at `localhost 1234`. Verified with examples/converse/ccstest
(server under `srun --mpi=pmix -n 2 ./server +pe 4` on cpu-interactive, job
23066028, node cn095; client built on the Mac against the local reconverse
build): replies from all four PEs, both from the laptop through the forward
and from the login node directly. Compute nodes accept TCP from the login
nodes; no firewall rule got in the way. The server never exits on its own,
so `scancel` the job when done. The same path serves liveViz.

**Port forwards through the ssh master (2026-10-20).** With the
ControlMaster setup, `ssh -f -N -L port:node:port delta` registers the
listener inside the MASTER process; killing that client leaves the
listener in place, and the next `ssh -L` on the same port falls out of the
mux ("mux_client_forward: forwarding request failed: Port forwarding
failed") and tries a fresh Duo login, which fails non-interactively. Use the
mux commands instead: `ssh -O forward -L port:node:port delta` to add,
`ssh -O cancel -L port:node:port delta` to remove (`lsof -nP -iTCP:port`
shows a stale one owned by the master's pid). The laptop driver
`~/software/recharm/lv-delta.sh` does submit, wait, forward, client and
cleanup this way; `--ccs` is its no-GUI self-check (about 40 s end to end).

**2026-10-21 17:20-17:28: /work/hdd write failures on dt-login02 and a dropped master.**
A fresh `git clone` into /work/hdd/mzu/lkale failed at checkout with "unable to
stat just-written file ... No such file or directory" and `git restore` gave
"unable to write file" for other paths; quotas were fine (685 GB of 1000 GB,
1.23M of 3.4M files) and a small test write succeeded; the node's kernel log had
"LustreError ... start_statahead_thread() can't start ll_sa thread, rc: -4". The
ControlMaster then dropped mid-clone (ssh 255), and the next BatchMode command
hit the Duo prompt and failed (one failed login counted). Fallback for a build
tree: /work/nvme/mzu/lkale, or another login node. Always `ssh -O check delta`
before a long remote step, and keep BatchMode=yes so a dropped master fails
fast instead of prompting.
Run a login-node build that takes more than a minute under `nohup` (`nohup env BUILD_ONLY=1 bash job.sbatch > build.log 2>&1 &`) and check its log with short ssh calls: on 2026-12-04 the master dropped during a foreground `BUILD_ONLY` build (`mux_client_request_session: read from master failed: Broken pipe`), which took the build with it, and the client then tried a fresh login that was refused (`Permission denied (gssapi-with-mic,password)`), possibly counted as a failed login.

**A wait loop must check the master before every poll (2026-12-07).** BatchMode stops the prompt, not the
connection: with the master gone, each `ssh -o BatchMode=yes delta squeue ...` opens a fresh connection that
Delta refuses (`Permission denied (gssapi-with-mic,password)`), and NCSA may count each one as a failed login.
On 2026-12-07 the master dropped between 20:33 and 20:43 PST while an agent polled a job every 5 minutes from
the laptop; its loop made 12 refused connections before Kale reopened the master. Every poll in a loop goes
`ssh -O check delta >/dev/null 2>&1 || { echo master gone; exit 1; }` first, and the loop stops at the first
failure and reports; it never retries a connection. Put the same line before each step of a script that
makes several ssh or scp calls.

**`-o ProxyCommand=false` closes the gap between the check and the connection (2026-12-08).** Even with the
check, the master can die in between: at 23:43 PST on 2026-12-07 a poll's `ssh -O check delta` passed, the next
ssh failed with `mux_client_request_session: read from master failed: Broken pipe`, fell back to a direct
connection, and one more login was refused. OpenSSH tries the master first and uses ProxyCommand only for a
direct connection, so `ssh -o BatchMode=yes -o ProxyCommand=false delta ...` (and `scp -o ProxyCommand=false`)
runs normally over a live master and, with the master gone, fails at once on the laptop (`Connection closed by
UNKNOWN port 65535`, 0.01 s) without contacting Delta. Checked both sides on 2026-12-08: with the master down it fails locally,
and over a live master `ssh -o BatchMode=yes -o ProxyCommand=false delta hostname` returns the login node. Use it for every automated ssh/scp to Delta, in addition to the check.

**cpu-interactive allows ONE submitted job per user (QOSMaxSubmitJobPerUserLimit,
2026-10-21).** A second `sbatch` is refused outright, so sessions sharing the
account collide: the appSpector session's 1-node job (23109890) blocked a 2-node
verification job here. Use `-p cpu` for the second job (it queued at once,
23109902) or coordinate. Also: a `+pe` build against a reconverse pin before
#294 (e7e6bba23) prints no stack trace on CmiAbort; the trace arrives with the
pin bump, so its absence is not a build defect.

## MPI programs (Cray MPICH) need `srun --mpi=cray_shasta` (2026-11-03)

Under `srun --mpi=pmix` (the site default) and `--mpi=pmi2`, a Cray MPICH
9.1.0 program starts every rank as its own 1-rank MPI job, with no error:
an MPI hello probe saw world size 4 on 0 of 4 ranks under pmix and pmi2, and
on 4 of 4 under cray_shasta (job 23492866). So any reconverse program that
also calls MPI (MPI interop, `CharmLibInit`) is launched with
`--mpi=cray_shasta`; the "use pmix" rule above is for programs that do not
call MPI. Cray MPICH has no `mpirun`/`mpiexec`; srun is the only launcher.
Related facts from the same runs:
- Cray MPICH links no hwloc, and reconverse uses the system
  `libhwloc.so.15` (2.x), so Anvil's hwloc 1.11-vs-2.5 clash does not occur.
- In a reconverse build, `liblct.so` resolves `PMI_Init`/`PMI2_Init` to
  `/opt/cray/pe/lib64/libpmi.so.0`/`libpmi2.so.0`, so `LCT_PMI_BACKEND=pmi1`
  or `pmi2` works under `--mpi=cray_shasta`.
- MPICH and LCI share the CXI NIC in one process with only `FI_PROVIDER=cxi`
  and `LCI_NETWORK_BACKENDS=ofi` set.
- cpu-interactive: MaxNodes=4, MaxTime=1h; a 45-run 2-node matrix took about
  a minute. Scripts: /work/hdd/mzu/lkale/mpiinterop/.

## Several LCI devices on CXI; srun in a read loop (2026-11-03)

`+lci_ndevices` 1, 2 and 4 all work on CXI with only `FI_PROVIDER=cxi` and
`LCI_NETWORK_BACKENDS=ofi`: the full charm `tests/charm++/zerocopy` suite and a
2 GB `large_p2p` put pass on 2 nodes for reconverse 09d1279 (#315) and d98af57
(#317) (jobs 23496944, 23497186; scripts in /work/hdd/mzu/lkale/zc-devices/).
Cross-node pingpong round trip is about 140 us at 1 MB and 1.75 ms at 16 MB.
charm's pingpong at 16 MB with 200 iterations needs more than 200 s; use 100.
In a job script, `srun` inside `while read ...; done <<< "$LIST"` reads stdin
and swallows the rest of the list, so only the first item runs: give each
`srun` `< /dev/null`.

## /projects/mzu file-count quota (2026-11-11)

The allocation quota on `/projects/mzu` counts FILES as well as bytes: soft
750,000, hard 825,000, shared by every member. On 2026-11-11 it was at
821,632 files (bytes at 412 G of 500 G, no problem) and a `git clone` of charm
failed mid-checkout with `Disk quota exceeded`. `quota -s` shows both
columns. A charm clone plus one build is about 40,000 files; a Python venv
35,000; a pip cache 23,000. Check `quota -s` before cloning or building, and
delete finished experiment trees (a cleanup of four old trees, 190,000
files, took about 4 minutes on Lustre). `/work/nvme/mzu/<user>` has 3.4 M
files of room and works for a throwaway build: set `WS` there and copy the
environment file in. Lustre keeps atime here, so
`find <dir> -type f -newerat <date>` tells whether a tree was read recently
before deleting it.

## About one CPU node in four sends 4x slower: check each node before timing (2026-11-27)

In seven of eight 4-node CPU allocations between 2026-11-24 and 2026-11-27
(partitions `cpu` and `cpu-interactive`, reconverse/LCI over cxi, 8 processes
x 16 PEs per node), one node took about 4 times as long as the others to
SEND the same messages: 9.4-9.6 s against 2.3-2.7 s for a run in which every
PE sends 4 million 16-byte items in aggregated messages. The slow machine was
a different one each time (cn104, cn063, cn082). Because a run ends when its
slowest PE finishes, every whole-machine time from such an allocation is the
slow node's time: we first read this as "Delta costs 2.3 us per item where
Anvil costs 0.6", which was wrong; healthy Delta nodes match Anvil.

What was established (one job, the node found at run time and then tested):
- The node is slow when run ALONE (128 PEs, one node), so it is not the
  network or a neighbour; same-node traffic between processes also goes
  through the card.
- It is slow only as a sender: with only its PEs sending, the run is slow;
  with it only receiving, the run is at the normal rate.
- It stays slow in any position in the rank order, with or without `+pemap`,
  and with `--cpu-bind=cores`.
- It is not multi-tenancy: the jobs had `--exclusive --mem=0`, Slurm granted
  whole nodes, and `sacct -a -X -s R -N <nodes> -S <start> -E <end>` showed no
  other job on them.
- Nothing differs in what a user can read about the node (CPU MHz, memory,
  load, THP, card model and firmware, PCIe link, link errors). The Slingshot
  card's telemetry does differ across a run (`/sys/class/cxi/cxi0/device/telemetry/*`,
  dump before and after and subtract): on the slow node
  `cq_tx_waiting_on_read_0` is 5x and `oxe_stall_with_no_atu_tag` 14x the
  healthy nodes' values (the card waits on host-memory reads and address
  translation), while the healthy nodes show 60x more `cq_cq_oxe_num_stalls`
  (waiting on network flow control). The cause on the node is unknown.

What to do:
- Start every timing job with a check that reports time PER NODE, not one
  number for the run: have each PE print its own send time and host, and
  compare the per-node means. A node above 1.5x the median makes the
  allocation unusable for whole-machine times; either exclude it with
  `srun -w <the other nodes>` (ask for one node more than needed) or resubmit.
- Repeat the check at the end of the job; the state lasted the whole job each
  time we looked (up to 12 minutes).
- srun interleaves the processes' output, so a few per-PE lines get cut;
  parse defensively.
- Comparisons of two builds inside one allocation (same nodes, back to back)
  remain valid as ratios.

## The MI100 node (gpud01): HIP builds, and GPU-to-GPU copies crash it (2026-12-05)

Delta has one AMD node, `gpud01` (8x MI100 gfx908 plus one MI210), in partitions `gpuMI100x8` and
`gpuMI100x8-interactive`; allocation `mzu-delta-gpu` can submit there.

Building charm for HIP from a login node (ROCm `/opt/rocm` = 7.14 there):
- Unload the NVIDIA environment first: `module unload craype-accel-nvidia80 cudatoolkit`, and strip `/opt/nvidia` and
  `cuda` entries from PATH, CPATH, LIBRARY_PATH and LD_LIBRARY_PATH. The login default loads `cudatoolkit`, and the
  Cray `CC` wrapper then quietly adds `-lcuda -lcudart -lcupti`. The HIP build links `libcuda.so.1` (LCT, LCI's UCX,
  reconverse), and every program fails to start on gpud01 with exit 127.
- Load `craype-accel-amd-gfx908`, set `ROCM_PATH=/opt/rocm`, and set `CMAKE_PREFIX_PATH=$ROCM_PATH:$ROCM_PATH/lib/cmake`,
  or reconverse's `find_package(hip)` fails at configure time.
- Gate: `readelf -d <build>/lib/*.so | grep libcuda` must find nothing.

DO NOT run GPU-to-GPU copies there. Two jobs (24998264, 25007474) made one GPU read the other's memory: a same-process
`hipMemcpyAsync` device-to-device copy with peer access on, and a copy out of `hipIpcOpenMemHandle` memory between
processes. Both jobs hung, reported `hipErrorLaunchFailure` (719), and the node went NODE_FAIL minutes later.
NCSA (2026-12-05): the node crashes with what is reported as a hardware error; do not run that test on the node until
they have analysed it. An earlier HIP job (23104951) on gpud01 stalled the same way and the node was drained.
Single-GPU HIP work and one GPU per process passed there. The same tests and a standalone peer-copy program pass on
Frontier MI250X (ROCm 6.2.4), so use Frontier for AMD multi-GPU tests.

## CPU builds and multi-process runs inside a batch job (2026-12-06, charm #4379 FIFO rerun)

- `cpu-interactive` (account `<proj>-delta-cpu`) started an exclusive one-node job within a minute on a Sunday morning; 1 h limit.
- A `reconverse-linux-x86_64 --with-production` charm build inside the job takes about 80 s at `-j40`; three in parallel take no longer. Compute nodes reach github, so LCI's FetchContent works in the job (fallback: a login-node pre-clone of LCI at the pinned tag and `--with-cmake-args=-DFETCHCONTENT_SOURCE_DIR_LCI=<dir>`).
- Clone on the login node into /work/nvme; `cp -a` of a clone and its worktrees to node-local /tmp keeps the submodule `.git` links working (relative paths).
- Unload `craype-accel-nvidia80 cudatoolkit` for a CPU build; set `FI_PROVIDER=cxi LCI_NETWORK_BACKENDS=ofi`; pass `--mem=0` for the whole node.
- Multi-process reconverse launches need `srun --mpi=pmix`; `--mpi=pmi2` (the Anvil idiom) does not start them here. A bare single-process binary without srun bootstraps as one process.
- srun steps could not chdir into the job's /tmp directory and fell back to /tmp: use absolute paths in every step.

## cpu-interactive: one submitted job per user (2026-12-06, reconverse #340 review)

The cpu-interactive partition allows one submitted job per user, counted across all sessions and agents. A second `sbatch` is refused; retry it from the laptop once a minute (one wait took 25 minutes; another agent's 35 tries over 70 minutes never got in). `-p cpu` estimated a start 1-2 days out, even for 32 cores. When several agents need the slot, the coordinator gives each a turn.

## srun GPU options inside a 2-task, 2-GPU allocation (2026-12-14, jobs 25298900 and 25299262)

- Inside an allocation with 2 tasks and 2 GPUs per node, `srun --gpus=2 --gpu-bind=none` gave BOTH tasks
  `CUDA_VISIBLE_DEVICES=1`: one GPU, the same one for both tasks. `srun --gres=gpu:2` gave both tasks `0,1`.
- 2026-12-21 (job 25559747, charm-tests): the same `srun --gpus=2 --gpu-bind=none` gave both tasks
  `CUDA_VISIBLE_DEVICES=0,1`. The result is not stable across jobs (node, Slurm state or allocation shape may
  differ); do not rely on either outcome.
- Print CUDA_VISIBLE_DEVICES per task (for example `srun ... sh -c 'echo $SLURM_PROCID $CUDA_VISIBLE_DEVICES'`) before
  trusting a launch meant to show every GPU to every task.
- Open item, not a conclusion: G0's E3 shape (b) was launched with `--gpus=2 --gpu-bind=none`, so its "both GPUs
  visible" result should be rechecked.

## A CUDA context on GPU 0 in every process, from libfabric's cxi provider (2026-12-22, jobs 25603949 and 25604548)

On an A40 node, 4 processes of a reconverse CUDA build (LCI over ofi/cxi), each seeing all 4 GPUs (`srun --gres=gpu:4 --gpu-bind=none`), each opened a full CUDA context on GPU 0, about 262 MiB each, at startup. That happened before the program chose its own GPU, and even for a program that makes no CUDA call.

- **Cause** (gdb backtrace, the same with LCI 92c1b70 and 60e8298, and without Cray GTL): during LCI's `fi_enable`, Cray libfabric 2.3.1 sets up its receive buffer pool (`cxip_rxc_enable`, then `cxip_ptelist_buf_alloc`). Because CUDA HMEM is on, it registers those host buffers with `cudaHostRegister`. That is the process's first CUDA runtime call, and no device is current, so cudart retains GPU 0's primary context.
- `FI_HMEM=system` removes the contexts, but it also turns off libfabric's device-memory support. Use it only as a diagnostic.
- Workarounds: give each process only its own GPU (`--gpus-per-task=1` or a per-process `CUDA_VISIBLE_DEVICES`), at the cost of the CUDA IPC path. Or make the process's GPU current before the network is initialized, a reconverse change.
- Same jobs: cxi on Delta provides MR mode `[FI_MR_ALLOCATED, FI_MR_PROV_KEY, FI_MR_ENDPOINT]`, without `FI_MR_VIRT_ADDR`, so remote addresses are offsets from a registration's base. LCI's probe reports no `nvidia_peermem` and no CUDA DMA-BUF support on the A40 nodes, yet device puts over cxi work.
- gpuA40x4-interactive waited 35-40 min on 12-22 (about 90 GPU nodes draining for a reboot).

## /work/hdd/mzu over its byte quota (2026-12-23)

`quota` on Delta showed `/work/hdd/mzu` at 1017 GB of a 1000 GB soft quota
(hard limit 1.074 TB). `/scratch/mzu` is the same space. Small files could be
written, large ones stopped part way: `curl: (23) Failure writing output`, or
an empty file with `curl -s`, which hides the error. Run `quota` first (`lfs
quota -g` shows no limit) and put builds in `/projects/mzu`.

## Joining processes from separate srun steps over cxi (2026-12-26)

A rescalable job (`+rescalable +coordinator`) took in processes started by
separate `srun` steps, over two CPU nodes and the cxi provider, with
`srun --mpi=pmix --network=job_vni --overlap ...` on every step, and
`FI_PROVIDER=cxi FI_CXI_RX_MATCH_MODE=hybrid LCI_ATTR_BACKEND=ofi`: 57 of 57
runs, up to 32 processes. Other `--network` settings were not tried.
`cpu-interactive` (1 hour limit) started within minutes at 01:00 when `cpu`
gave 13 hours; a `-g` build with `-j32` in the job took 4.5 minutes.

## CPU nodes: pass `+ipc` when a node runs several processes (2026-12-31, reconverse abf07cb1)

Without `+ipc`, host messages between processes of one node go through the network card. The card takes about
0.3 million messages/s per process in each direction, nearly the same inside a node as between two nodes, and nearly
the same with 1 or 15 PEs per process or with 4 or 15 devices.
- 8 processes x 15 workers on one node, 32-byte messages: 2.7 M/s by default, 65 M/s with `+ipc`; one process 34 M/s.
- A fine-grained molecular dynamics code (64 atoms per cell): 39.6 ms per step by default, 9.8 with `+ipc`.
- A wrong conclusion this produced: "messages between processes are slow on Delta". Check the option before blaming the machine.
- Large messages from many PEs can fill the shared pool (a "segment full" notice; the rate then falls about 20x):
  raise `++ipcpoolsize`. Messages above `++ipccutoff` (32,768 bytes) still use the card.
- 8 processes x `+lci_ndevices 15` aborted in LCI's memory registration in every run; 4 devices work.
