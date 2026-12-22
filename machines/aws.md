# AWS EC2 — machine reference (cross-project)

First recorded 2026-12-16, before any instance was started. Lines marked
UNVERIFIED are plans or recollections, not yet checked against the account.
Keep project status out of this file.

## Account and access

- Illinois-managed AWS account (Kale's, provisioned through CSL). Console
  login: `https://aws.illinois.edu` > "Log in to AWS" > NetID password and Duo
  > SAML role page offering `Admins` and `Prisma`; pick `Admins`. There is no
  IAM Identity Center, so `aws configure sso` does not apply.
- **Command-line login (works, 2026-12-16):** the university's `awscli-login`
  plugin (PyPI, v1.0, Illinois Tech Services), installed in the venv and
  enabled with `aws configure set plugins.login awscli_login`. One-time
  `aws login configure`: ECP endpoint
  `https://shibboleth.illinois.edu/idp/profile/SAML2/SOAP/ECP`, NetID, keyring
  off, Duo factor `push`, role blank. Then `aws login` in a Terminal window
  (tcsh: `source ~/software/aws/venv/bin/activate.csh` first): password, Duo
  push, pick `Admins`. `~/.aws/credentials` then holds only a
  `credential_process = aws-login` line; the temporary keys are in
  `~/.aws-login/credentials` (created world-readable; `chmod 600` it).
- Keys last **1 hour**: the `Admins` role's MaxSessionDuration is 3600 s, so
  `duration` cannot raise it. A repeat `aws login` from a shell with no
  terminal renewed the keys with no password or Duo prompt, using the
  university session cookie in `~/.aws-login/cookies`. **Renew with `aws
  login --force-refresh`**: plain `aws login` prints "already logged in" and
  does nothing while the old keys are still valid, and after they expire the
  `credential_process` path fails with `main() got an unexpected keyword
  argument 'interactive'`. A forced refresh worked 63 minutes after Kale's
  login with no Duo prompt; the cookie's full lifetime is not yet measured.
  `cluster.py` renews this way when under 15 minutes remain.
- Session shell setup: `export PATH=~/software/aws/venv/bin:$PATH
  AWS_DEFAULT_REGION=us-east-2` (`aws-login` must be on PATH).
- **This is the account Aditya Bhosale's charm-aws runs used** (seen in the
  console 2026-12-16): it holds an IAM user `aditya` with an access key, 29
  AMIs named `charm-*` (ucx, lci, gpu, arm, charm4py variants), one VPC with
  two subnets (one named `efa-az1`, the other the subnet hard-coded in his
  `aws.py`), and one stopped t3.large instance named `charm`. Those resources
  are his: read them, do not modify or delete them.
- EC2 vCPU quotas in us-east-2 are already raised (2026-12-16): Standard
  on-demand 768, Standard spot 512, HPC on-demand 192, G/VT on-demand 128,
  G/VT spot 128, P on-demand 192. No quota request is needed for the first
  milestones.
- Spend before
  this work started: $3.35 month to date on 2026-12-16, $2.31 in November
  (AMI snapshot storage, inferred).
- Console trap: `get_page_text` through the Chrome extension returns "Unable
  to load content" on EC2 and VPC console pages although the page renders;
  read those pages from screenshots. Service Quotas, IAM and Billing pages
  return text.
- Home region: **us-east-2** (Kale, 2026-12-16; also the default of Aditya
  Bhosale's `charmplusplus/charm-aws` tool).
- Credentials live only in `~/.aws` and `~/.ssh` on the laptop. Never in a
  repository, an agent prompt, a log or a document. Kale runs the login or
  `aws configure` step himself in a Terminal window; sessions never print a
  key or a token.
- Laptop tooling: the venv `~/software/aws/venv` (Python 3.12) holds
  `boto3` 1.45 and AWS CLI 1.46 (`~/software/aws/venv/bin/aws`). There is no
  system-wide `aws` command on the Mac.

## Cost rules (Kale, 2026-12-16)

- Monthly cap **$100** to begin with (Kale, 2026-12-16; to be raised once
  the workflow is trusted). Two budgets watch it: the university's "Default
  budget" ($100, alerts at 80% and 300% of actual cost) and `charm-dev`
  ($100, created 2026-12-16 from the console's monthly-cost template: alerts
  at 85% and 100% of actual cost and at 100% forecast). A budget only sends
  email; it does not stop instances.
- Development runs use small instances without EFA (LCI over tcp), as
  Aditya's runs did; EFA instances only for the runs that measure EFA.
- Per-run limit **$25**: ask Kale before any run estimated above it, and
  before any p4d or p5 instance.
- Every instance is started by a script that records it, and carries the tags
  `project=charm-dev` and `owner=claude-aws-session`.
- A session ends by stopping or terminating what it started and checking with
  `describe-instances` filtered on those tags. No instance runs overnight
  without Kale's word.
- Report the spend at each milestone.

## Cluster tool

Plain EC2 driven by boto3 scripts (Kale, 2026-12-16), not AWS ParallelCluster:
the ssh fan-out launch does not end the job when a host leaves, which
shrink/expand needs later. Security groups allow ssh from Kale's address and
traffic inside the group only; no public endpoints.

## Instance types and prices (us-east-2, read 2026-12-16)

EFA is offered only on large sizes. Smallest EFA-capable size per family,
Linux on-demand $/hour, and the lowest spot price at the time:

| type | cores | arch | on-demand | spot |
|---|---|---|---|---|
| c5n.9xlarge | 18 | x86_64 | 1.94 | 0.62 |
| hpc6a.48xlarge | 96 | x86_64 | 2.88 | no spot |
| c6gn.16xlarge | 64 | arm64 | 2.76 | 0.71 |
| c7gn.16xlarge | 64 | arm64 | 3.99 | 0.98 |
| hpc7a.12xlarge | 24 | x86_64 | 7.20 (all hpc7a sizes cost the same) | no spot |
| c6in.32xlarge | 64 | x86_64 | 7.26 | 0.79 |
| g6.8xlarge / g4dn.8xlarge / g5.8xlarge | 16 | x86_64 | 2.01 / 2.18 / 2.45 | 0.99 / 1.03 / 1.17 |
| p5.4xlarge | 8 | x86_64 | 6.88 | 4.29 |

hpc7g has no EFA size in us-east-2. Small non-EFA development sizes:
t3.large 0.083, c6i.large 0.085, c6gn.large 0.086, g4dn.xlarge 0.526
(spot 0.03-0.27). Regenerate with `aws ec2 describe-instance-types --filters
Name=network-info.efa-supported,Values=true`, `aws pricing get-products
--region us-east-1` and `aws ec2 describe-spot-price-history`.

## Resources already in the account (Aditya's; read-only for us)

Security group `EFAEnabledSecGroup`, subnets in us-east-2a (`efa-az1`) and
us-east-2b, key pairs `charm`, `Advait`, `sanjit-pair`, cluster placement
groups and launch templates named `charm-breakdown-N-*` and `charm-example-*`,
about 30 `launch-wizard-*` security groups, and 29 AMIs. The newest AMIs are
`charm-lci-norestart-20261209-*` (arm64) and
`charm-lci-gpu-norestart-20261209-200529` (x86_64); the 2025 ones are UCX
builds. None is tagged for this project.

## Starting and stopping a cluster

`~/software/aws/cluster.py` (run with `~/software/aws/venv/bin/python`; first
tested 2026-12-16 with 2 x c6i.large spot, started, reached by ssh, removed):

- `setup` (done once, 2026-12-16): key pair `charm-dev-key`, private half in
  `~/.ssh/charm-dev-aws.pem`; security group `charm-dev-sg` with ssh from the
  laptop's address at that time and all traffic between members. Rerun
  `setup` when the laptop's address changes; it replaces the ssh rule.
- `up NAME --type T --count N [--spot] [--efa] [--az us-east-2a] [--max-hours H]`
  prints price x count x max-hours and refuses above $25 without
  `--over-limit-ok`. Uses one `run_instances` call (all N or none), a cluster
  placement group `charm-dev-NAME-pg` (not for T types), and the latest
  Amazon Linux 2023 unless `--ami` is given. Login user `ec2-user`.
- Each instance runs `shutdown -h +<max-hours>` at boot with shutdown
  behaviour "terminate", so it removes itself without the laptop.
- `status [--month]`, `hosts NAME`, `down NAME | --all`. `down` ends with a
  count of instances, volumes, placement groups and open spot requests that
  still carry the tags; all four must be 0.
- Log of every create and delete: `~/software/aws/logs/runs.jsonl`.

## Image, toolchain, build

Stock Amazon Linux 2023 (x86_64) has no compiler. What a recharm build needs
(2026-12-16, recharm `d53ae99b1`, reconverse `5b01f5d`):

    sudo dnf install -y gcc-c++ make cmake git libfabric-devel hwloc-devel zlib-devel rsync nfs-utils
    git clone --branch recharm https://github.com/charmplusplus/charm.git
    cd charm && git submodule update --init contrib/reconverse
    ./build charm++ reconverse-linux-x86_64 --with-production -j8

- Versions that come with it: gcc 11, cmake 3.22, libfabric 1.14 (providers
  tcp, sockets, udp, shm, psm3 and others; **no efa provider**: EFA needs the
  AWS EFA installer, which puts its own libfabric under `/opt/amazon/efa`).
- Without `zlib-devel` the configure step stops at `Could NOT find ZLIB`.
- The build takes under 2 minutes on c6i.2xlarge (8 vCPUs).
- Saved image: `charm-dev-recharm-d53ae99b1-20261216` (tagged), made from the
  build node: toolchain, the built tree in `/home/ec2-user/charm`, `crun.sh`
  and an ssh key pair in `~/.ssh` that instances started from the image use
  to reach each other. Start with `cluster.py up NAME --ami <id> ...`.

## Launch on several instances (no scheduler)

**Since 2026-12-21 the build ships this launcher as `<builddir>/bin/sshrun`
(charm #4557, recharm `1a7f621b4`): `sshrun -n NPROCS -H hostfile [-x VAR=VALUE]
./app +pe N`. Use it on trees at or after that commit; `crun.sh` below is its
predecessor, still in the two images. `sshrun` at its merged head passed on
2 x c5n.9xlarge on 2026-12-21 (megatest with tcp and efa settings, failing rank,
signal, SIGINT, a host that does not answer); logs in `~/software/aws/logs/s1/`.**

`~/software/aws/crun.sh` (also `~/crun.sh` in the image), run on the first
node: `~/crun.sh -n NPROCS -H hostfile [-x VAR=VALUE] ./app +pe NPROCS`.

- One ssh per rank. LCI finds its peers through LCT's `tcp` bootstrap: each
  rank gets `LCT_PMI_BACKEND=tcp RANK=r WORLD_SIZE=N LCI_MASTER_ADDR=<first
  host> LCI_MASTER_PORT=<port>` (the mechanism Aditya's `charmrun_ssh` uses).
  `LCT_LOG_LEVEL=info` shows "Use tcp as the PMI backend" and "initialized as
  r/N".
- The hostfile holds private addresses, first host = rank 0. Ranks are placed
  in blocks (ranks 0,1 on host 1; 2,3 on host 2).
- One PE per process: `+pe` equals NPROCS.
- Pin the provider with `-x FI_PROVIDER=tcp` on non-EFA instances.
- All ranks need the same working directory contents: megatest's arraymaps
  test has PE 0 write `./mapfile` and every PE read it. Export the tree from
  the first node over NFS (`/etc/exports`: `/home/ec2-user/charm
  172.31.0.0/16(rw,sync,no_root_squash,no_subtree_check)`, `systemctl start
  nfs-server`) and mount it at the same path on the others.
- Since 2026-12-16 21:36 `crun.sh` returns the exit status of the rank that
  failed first, kills the remaining ranks (and their children)
  `CRUN_GRACE` seconds later (default 10), turns core dumps off, and prints
  no rank prefix. It works as `TESTRUN_LAUNCHER="$HOME/crun.sh -x
  FI_PROVIDER=tcp -x LCI_ATTR_BACKEND=ofi"` with `TESTRUN_PROCS=2`, so a
  test directory's `make test` runs across the nodes. `LD_LIBRARY_PATH` is
  set only when `CHARM_LIB` is given (binaries carry an RPATH). Still put a
  `timeout` around every run.

Results on 2 x c6i.2xlarge, one cluster placement group, tcp provider
(2026-12-16): pingpong, 2 processes on 2 nodes, all 19 phases, about 56 us
round trip for small messages and 180-205 us for the zero-copy phases (0.8-1.1
us inside one process); megatest passes with 2 and with 4 processes.

## EFA (first run 2026-12-16, 2 x c5n.9xlarge spot, us-east-2a)

Setup on each node, on top of the recharm image:

    curl -O https://efa-installer.amazonaws.com/aws-efa-installer-latest.tar.gz
    tar xf aws-efa-installer-latest.tar.gz && cd aws-efa-installer && sudo ./efa_installer.sh -y
    sudo systemctl reboot        # the installer says "Reboot is needed!"; its own ping test fails before it
    # after the reboot: re-arm the shutdown timer (a reboot cancels `shutdown -h +N`)
    export OFI_ROOT=/opt/amazon/efa PKG_CONFIG_PATH=/opt/amazon/efa/lib64/pkgconfig
    ./build charm++ reconverse-linux-x86_64 --with-production -j36 --force

- The installer (EFA driver 3.4.0, libfabric 2.7.0amzn4.0 in `/opt/amazon/efa`,
  rdma-core, Open MPI) takes about 4 minutes and exits 1 until the reboot.
  `fi_info -p efa` then lists fabrics `efa` and `efa-direct`.
- Check the fabric before Charm++: `fi_pingpong -e rdm -p efa` on one node and
  `fi_pingpong -e rdm -p efa <peer>` on the other (22-26 us per transfer for
  64 B to 4 KB).
- **Security group: EFA needs an egress rule naming the group itself.** With
  only the default allow-all egress, `fi_pingpong -p efa` completes its TCP
  handshake and then hangs. `cluster.py setup` now adds the rule.
- **Run-time settings LCI needs on EFA** (LCI `f54e1d86`):
  - `LCI_ATTR_BACKEND=ofi`. With rdma-core present LCI is built with its ibv
    backend too and picks it for the EFA device, then aborts with
    `backend_ibv.cpp: Assert failed: ib_srq> Couldn't create SRQ`.
  - `LCI_ATTR_NET_MAX_CQES=32768` (8192 also works). The default 65536 makes
    `fi_cq_open` return "Invalid argument" (`backend_ofi.cpp:295`).
  - `FI_PROVIDER=efa LCI_ATTR_OFI_PROVIDER_NAME=efa`; `LCI_LOG_LEVEL=info`
    prints `Provider name: efa` and `Protocol: FI_PROTO_EFA`.
  - `LD_LIBRARY_PATH` must include `/opt/amazon/efa/lib64` (crun.sh:
    `CHARM_LIB=<build>/lib:/opt/amazon/efa/lib64`).
- Results, 2 processes on 2 nodes, one PE each, same pair of instances, one
  run each, so first numbers and not a benchmark (round trip, us):

  | pingpong phase | efa | tcp |
  |---|---|---|
  | 1D Arrays | 47.7 | 63.3 |
  | Groups | 47.0 | 62.6 |
  | NodeGroups | 46.3 | 62.9 |
  | Groups, zero copy message send api | 672 | 272 |
  | NodeGroups, zero copy direct api | 136 | 182 |

  `+setcpuaffinity` changed the efa numbers by under 5%. megatest passes over
  efa with 2 and with 4 processes. The zero-copy entry-method phases are 2.5
  times slower on efa than on tcp: not yet investigated (commperf owns the
  comm baselines). Logs: `~/software/aws/logs/e1/`.

## GPU instances (first run 2026-12-16, 1 x g4dn.12xlarge spot, 4 x T4)

- G-family quota is 128 vCPUs on demand and on spot. us-east-2 prices per
  hour (on-demand / spot): g4dn.xlarge 1 x T4 0.53 / 0.27; g5.xlarge 1 x A10G
  1.01 / 0.55; g6.xlarge 1 x L4 0.81 / 0.50; g4dn.12xlarge 4 x T4 (EFA) 3.91 /
  1.90; g4dn.8xlarge 1 x T4 (EFA) 2.18 / 1.04. No p3 in this region.
- Base image used: Aditya's `charm-lci-gpu-norestart-20261209-200529`
  (NVIDIA driver 580, CUDA 13.0 in `/usr/local/cuda`, gcc 11). It needs
  `sudo dnf install -y hwloc-devel libfabric-devel` for a recharm build.
- **That image changes a build without notice.** `/etc/profile.d/charm-lci.sh`
  exports `LCI_ROOT=/opt/lci`, `OFI_ROOT=/opt/amazon/efa`, `CUDATOOLKIT_HOME`
  and an `LD_LIBRARY_PATH` containing `~/charm/.../lib`, which overrides a
  binary's RUNPATH (first test attempt: `undefined symbol:
  rescale_t_ep_reinit_done`).
- **An LCI installed under `/opt/lci` overrides reconverse's pinned LCI even
  with `LCI_ROOT` unset**: `/opt` is in CMake's built-in system prefix list
  and `find_package(LCI CONFIG)` matches `<prefix>/lci*/lib64/cmake`.
  Renaming it to `/opt/lci.aside` is still found; a name not starting with
  `lci` hides it. Check the configure log for "Existing LCI installation
  found" and `ldd libreconverse.so`.
- A CUDA build is `./build charm++ reconverse-linux-x86_64 cuda ...`; the
  build directory is `reconverse-linux-x86_64-cuda`. T4 is `sm_75`; test
  Makefiles that default to `CUDA_ARCH=sm_80` need `CUDA_ARCH=sm_75`.
- T4s in a g4dn.12xlarge have no peer access between GPUs (`nvidia-smi topo
  -m` shows PHB), so tests of GPU-to-GPU and cudaIpc paths skip.
- **GPU memory and the network on AWS** (commperf's phase6-g5 tests): LCI
  `f54e1d8` built with CUDA adds `FI_HMEM` to its libfabric hints, and tcp,
  `tcp;ofi_rxm` and sockets do not offer it: every program aborts at start
  (`backend_ofi.cpp:121 ... No data available`). Only `shm` and `sm2` offer
  FI_HMEM (libfabric 2.1.0amzn5.0); under `FI_PROVIDER=shm` one-process GPU
  tests pass and every two-process transfer dies with SIGSEGV in
  `lci::progress_read`. The LCI on Aditya's image (14fc08e) starts on tcp by
  staging device buffers through host memory, and a put from another process
  then delivers zeros. That run had no EFA interface.
- **EFA on g4dn cannot carry GPU memory for LCI** (run 2026-12-16, 2 x
  g4dn.12xlarge with EFA, reconverse 84b603e and charm phase6-g5, LCI
  60e8298 built with CUDA): every program aborts at LCI start
  (`backend_ofi.cpp:122 ... No data available`). libfabric's log: "For CUDA
  and libfabric API version <1.18 EFA cannot support FI_HMEM because the EFA
  device does not have RDMA support", "Unable to register CUDA device buffer
  via dmabuf: Operation not supported", "Failed to register CUDA buffer with
  the EFA device". LCI asks with `FI_VERSION(1,6)` plus FI_HMEM, so the list
  is empty.
- **`fi_info -p efa -c FI_HMEM` returning an entry, and
  `/sys/class/infiniband/<dev>/device/p2p` reading `NVIDIA`, do not mean a
  CUDA program can use the device** (both were true on these nodes): fi_info
  asks with the current API version. Test with the program, with
  `FI_LOG_LEVEL=info`, before planning a run around a capability listing.
- So on AWS G instances a CUDA build of LCI starts only under
  `FI_PROVIDER=shm` (one node, and two-process transfers crash there); device
  transfers between nodes need an EFA device with RDMA (p4d/p5 class, not
  tried) or a change in LCI.
- An aborting test takes 8-15 s on these images because systemd-coredump
  writes a core; `ulimit -c 0` in the launcher avoids it.
- Logs: `~/software/aws/logs/g1/`, `~/software/aws/logs/g2/`.

## Our own GPU image (2026-12-17)

`charm-dev-gpu-cuda13.5-recharm-3f7647bb3-20261217` (tagged; 45 GB disk, 14 GB
used), made on a g4dn.xlarge from our CPU image. Recipe, all from Amazon
Linux 2023's own repositories:

    sudo dnf -y install nvidia-release           # enables the amazonlinux-nvidia repo
    K=$(uname -r); sudo dnf -y install kernel6.18-devel-${K%.x86_64} kernel6.18-modules-extra-${K%.x86_64}
    sudo dnf -y install nvidia-driver-cuda kmod-nvidia-open-dkms   # driver 620.70.10, open module via dkms
    sudo dnf -y install cuda-toolkit             # 13.5.1, 8.9 GB; /usr/local/cuda -> cuda-13.5
    # then the EFA installer (see the EFA section) for its libfabric 2.7

- Install the kernel devel and modules-extra packages for the RUNNING kernel
  before the driver: the driver wants `kernel-modules-extra`, and the 6.1
  kernel's package also provides that name. A later kernel update needs the
  matching `kernel6.18-devel` for dkms to rebuild the module.
- `nvidia-open` pulls 189 packages (gtk3, X libraries); not needed headless.
- **The EFA installer's libfabric is required even without an EFA device:**
  the distribution's libfabric 1.14 has no provider with CUDA FI_HMEM, so a
  CUDA build of LCI cannot start. Build with `OFI_ROOT=/opt/amazon/efa
  PKG_CONFIG_PATH=/opt/amazon/efa/lib64/pkgconfig` and run on one node with
  `FI_PROVIDER=shm LCI_ATTR_OFI_PROVIDER_NAME=shm LCI_ATTR_BACKEND=ofi`.
  Verified on the image: megatest of a CUDA build passes with 1 process x 2
  PEs and with 2 processes x 2 PEs.
- Nothing named `lci*` under `/opt`; the only login script added is the EFA
  installer's `zippy_efa.sh` (PATH entries for efa and openmpi). The CUDA
  packages add ld.so.conf entries.
- Use it in place of Aditya's GPU image, which redirects builds (above).
- On a ONE-GPU instance (g4dn.4xlarge, Aditya's image, 2026-12-17)
  `tests/charm++/cuda/migmanifest`'s two-process channel line fails every
  time, on unpatched recharm d53ae99b1 as well: `-chan round 0 did not finish
  in 20 s: 32/32 takes, 16 arrivals, 32 dones`. It passed on a 4-GPU
  g4dn.12xlarge the evening before. Not investigated.

## More EFA results (2026-12-16, run for reconverse#393)

- Reconverse's own tests (cmake `-DRECONVERSE_AUTOFETCH_LCI2=ON
  -DRECONVERSE_BUILD_TESTS=ON`, `OFI_ROOT=/opt/amazon/efa`) run across 2
  nodes by replacing ctest's `lcrun -n 2` with `crun.sh -n 2`. 90 two-process
  entries: all cross-process ones pass on main `9fc0b49` and on the LCI-pin
  branch `a27aff2`, except `rdma_ping`.
- **`rdma_ping` fails intermittently over efa on both LCI pins** (f54e1d8:
  17 of 32 runs; 60e8298: 14 of 32): `data received by rdmaPut of N bytes:
  byte 0 is 0xc2, expected 0x8a`, N = 1 or 7. Not investigated.
- LCI master `60e8298` still needs `LCI_ATTR_BACKEND=ofi` and
  `LCI_ATTR_NET_MAX_CQES=32768` on EFA.
- A build made on the stock image also contains LCI's ibv backend once
  rdma-core-devel is installed (it comes with libfabric-devel), so after the
  EFA installer even a tcp run needs `LCI_ATTR_BACKEND=ofi`.
- `crun.sh` returns the exit status of its `sed`, not of the ranks; `pkill
  -x` cannot match binary names longer than 15 characters (use `pkill -f`
  with the absolute path). Logs and `results.html`: `~/software/aws/logs/e2/`.

## CI test directories across two nodes (2026-12-16, 2 x c6i.4xlarge, tcp)

- Recipe: build the tree on node 1 (shared over NFS), then from the tree
  `DIRS="<TEST_DIRS of reconverse-ci.yaml>" CI_RESULTS=~/ci-results-2node
  TESTRUN_PROCS=2 TESTRUN_VA_RANDOMIZATION=1 TEST_TIER=full CI_TIMEOUT=600
  TESTRUN_LAUNCHER="$HOME/crun.sh -x FI_PROVIDER=tcp -x LCI_ATTR_BACKEND=ofi"
  .github/ci/run-tests.sh build 2p` and `... test 2p`, with `CHARMC` set as
  CI does. No test Makefile calls lcrun directly, so every multi-process
  line goes across the nodes. Build 2 minutes, test pass 44 minutes.
- Result at recharm `3f7647bb3`: 72 of 76 directories pass. `objid_wide`,
  `load_balancing/migrate_then_atsync` and `persistent` timed out and
  `reduction_empty_kid` failed (the launcher's port was in use); each failing
  line passed on rerun and all four pass on one node.
- **About 1% of two-process launches across two hosts hang or abort during
  start-up** (8 of about 790; 0 of 450 with both ranks on one host, with
  lcrun or crun.sh). Hung runs print nothing; gdb shows rank 0 in
  `ConverseInit -> CommBackendLCI::barrier -> progress` while rank 1 is past
  that barrier. The aborts are `lci::peer_failure_error: Network completion
  failed for peer rank N` in `CommBackendLCI::init` or `::barrier`. Not yet
  filed. Backtraces: `~/software/aws/logs/c2/extract/hang/`.
- 64 test lines force one process and run on node 1 only; five directories
  have no two-process line in this build (`cxx_standard`, `objloads`,
  `dynamic_insertion_deletion`, `rescale`, `tests/util/rangeheap`).

## CI test directories across two nodes over efa (2026-12-17, 2 x c5n.9xlarge)

- Same recipe as the tcp pass, with `TESTRUN_LAUNCHER="$HOME/crun.sh -x
  FI_PROVIDER=efa -x LCI_ATTR_OFI_PROVIDER_NAME=efa -x LCI_ATTR_BACKEND=ofi -x
  LCI_ATTR_NET_MAX_CQES=32768"`, recharm `3f7647bb3` built against libfabric
  2.7. Build 136 s, test pass 19 minutes. 74 of 76 directories pass.
- **efa-specific failures** (3 of 3 on efa; pass on tcp on the same nodes):
  `zerocopy/zc_post_async` `./ref_post +pe 2` aborts in
  `register_memory_impl ... Operation not supported` on a registration of
  size 0 (a zero-length array; efa refuses `fi_mr_regattr` of 0 bytes, tcp
  accepts it); `persistent` `./region_holds +pe 4 halo -nocounter -get
  -delay 0 +balancer RotateLB` aborts at exit with `EFA internal error: (5)
  Local memory registration is invalid, has insufficient access flags or does
  not match IOVA`, read while `CommBackendLCI::exit` drains the network.
- **No start-up hang with libfabric 2.7**: `migrate_then_atsync` 0 failures
  in 600 launches on efa and 0 in 300 on tcp on these nodes, against about 1%
  on the c6i pair with the distribution's libfabric 1.14 tcp;ofi_rxm. The two
  sets differ in libfabric and in instance type; the old provider is the
  likely cause, not a shown one. Build against the EFA installer's libfabric
  even for tcp runs.
- `crun.sh` did not pass the caller's environment to the ranks, so a Makefile
  line that sets `CHARM_PERSISTENT_STATS=1` failed (`region_migrate -measure`:
  "no statistics were recorded"). Since 2026-12-17 it forwards variables named
  CHARM_*, CK_*, CMI_*, LCI_*, FI_*, CUDA_*; the port is now chosen below the
  ephemeral range and checked free. Neither change has been run yet.
- Logs: `~/software/aws/logs/e3/`.

## Traps

- **Keys expire during long sessions:** boto3 calls made outside
  `cluster.py`'s `ensure_login()` fail with `main() got an unexpected keyword
  argument 'interactive'` once the hour is up; run `aws login --force-refresh`
  (it worked without Duo 4 hours after the login) or call
  `cluster.ensure_login()` first.
- `crun.sh` picks a random port (20000-39999) for LCT's tcp bootstrap; in a
  151-line test pass one line failed with `bind() ... Address already in
  use`. Not yet fixed.
- **Spot reclaim (2026-12-16 21:37):** one of two c6i.4xlarge spot instances
  was terminated by AWS 5 minutes after start ("Spot instance termination,
  service initiated"), the first reclaim in 7 launches that evening. The node
  held the tree, the build and the NFS export, so the run was lost, and the
  other node's NFS mount (`hard`) would hang on any access. Use spot for
  short runs someone is watching; use on-demand (about 2.7 times the price
  for c6i) for unattended runs of an hour or more, or keep the tree on a
  volume that outlives the instance. After a reclaim, run `cluster.py down
  NAME` at once: the surviving node keeps charging.
- Spot capacity is per zone: 2 x c6i.large spot failed in us-east-2b with
  `InsufficientInstanceCapacity` and started in us-east-2a seconds later. The
  error message names the zones that have capacity. Spot prices differ by
  zone as well (c5n.9xlarge 0.62 to 0.79 on 2026-12-16).
- After a spot instance is terminated and its request cancelled,
  `describe-spot-instance-requests` still lists the request as `active` for
  up to about a minute. `down` waits for that.
- A security group description rejects the apostrophe character.
- `run_instances` with `DryRun=True` fails on a placement group that does not
  exist yet, so the dry run cannot validate a request that would create one.
- **megatest aborts when ranks alternate between hosts** (found 2026-12-16,
  recharm `d53ae99b1`): 4 processes placed 0,2 on host 1 and 1,3 on host 2
  abort every time with `arraymaps: HilbertArrayMap 1D: 20 of 37 elements
  created on PE 1, at most 10 expected`; the same 4 processes placed 0,1 /
  2,3, or all on one host, pass. Cause: `TopoManager::coordinatesToRank` adds
  t to a host's first PE (charm#4521). The fix on branch `fix-4521-toporank`
  was verified on 2 EC2 hosts the same day (abort before, pass after).
  Alternating placement with crun.sh: a hostfile listing the hosts A, B, A, B.
- Private-network round trip between two c6i.large in one cluster placement
  group: 0.13-0.35 ms by ping (tcp path, not EFA).

## EFA without RDMA read (c5n): gets in flight at exit abort the target (2026-12-17)

c5n's EFA device has no native RDMA read (`ibv_devinfo`: `max_qp_rd_atom 0`;
`fi_info -p efa -f efa-direct -c FI_RMA` returns -61), so libfabric 2.7 emulates
`fi_read`: the target's provider sends the data from the target buffer under
that buffer's registration. A program that exits with gets still in flight
(`tests/charm++/persistent` `region_holds ... -nocounter -get`, last round)
makes the target close the registration in `deregisterAllMemory` and the
provider then calls `abort()` inside `fi_cq_read` with "EFA internal error: (5)
Local memory registration is invalid" (`EFA_IO_COMP_STATUS_LOCAL_ERROR_INVALID_LKEY`).
The completion belongs to no operation LCI posted, so LCI's error branch never
runs. tcp abandons such gets without a message. To find the operation: build
LCI with `-DLCI_DEBUG=ON`, run with `FI_LOG_LEVEL=warn FI_LOG_PROV=efa`, and
break on `abort`. Logs: laptop `~/software/aws/logs/e4/`. Owner of the cure:
the commperf project.

Other facts from the same run: the GPU image `ami-0f0064f7146dfc22f` boots on
c5n and its CPU build runs over efa with no installer step or reboot (23
minutes of node time for a diagnosis); spot c5n.9xlarge had no capacity in
us-east-2a or 2b at 09:00 CST on a weekday, on demand started at once;
`crun.sh`'s free-port choice and variable forwarding are verified. reconverse
#397 (no registration for a 0-byte region) cures the `ref_post` abort on efa.

## Run of 2026-12-18 (2 x c5n.9xlarge, libfabric 2.7): alignment timings, rdma_ping, sshrun

- **RDMA destination alignment (charm #4550 / reconverse #402) makes no
  difference on efa**: 4 MB Direct API get 1535 us and put 1623 us one way on
  both builds (2.7 and 2.6 GB/s). Entry-method zero copy is slower than a
  regular message at 1 MB (777 against 530 us) and 4 MB (2108 against 1897 us)
  and faster at 16 MB (7.8 against 17-22 ms). Tables:
  laptop `~/software/aws/logs/m1/item1-summary.md`.
- **`rdma_ping` wrong data over efa is late data**: puts of 1, 7 and 63 bytes
  are reported done at the target while the buffer still holds its previous
  contents; one more progress call (median 1.9 us) and the data is there.
  12 of 32 runs; 0 of 32 on tcp; 0 of 32 with `LCI_ATTR_MAX_INJECT_SIZE=0`.
  Owner: the commperf project.
- `sshrun` (the launcher proposed for the build, from crun.sh) passed launch,
  variable forwarding, failure handling, interrupt and `TESTRUN_LAUNCHER` use.
- megatest with ranks alternating between two hosts passes on recharm
  `91cda8873` (the #4531 merge), also with 2 PEs per process and with
  `+skip_cpu_topology`.
- **Spot was reclaimed 9 minutes after launch** (second reclaim in 12
  launches). **A delegated agent can stop without tearing down** (account
  limit reached mid-run): the nodes then idle until their shutdown timer.
  Keep `--max-hours` tight and check `cluster.py status` whenever an agent
  ends for any reason.
- A wait loop `while pgrep -f NAME` run through `ssh host '...'` matches the
  remote shell's own command line and never ends; match a pid instead.
