# NCSA DeltaAI — machine reference (cross-project)

First recorded 2026-12-04 from the first login (no builds yet). Keep project
status out of this file.

## Machine

- 152 nodes `gh[001-152]`, each with 4 NVIDIA GH200 superchips: 4 Grace ARM CPUs
  (72 cores each, 288 per node, SMT off) and 4 H100 GPUs (96 GB HBM3 each);
  480 GB LPDDR5 CPU memory per node, of which `--mem` can request 10-15% less.
- Slingshot-11, one 200 Gb NIC per superchip (4 per node).
- **aarch64 everywhere** (login nodes too): Charm++/reconverse need an ARM
  Linux build (no x86 build from Delta or Anvil runs here).
- Login: `dtai-login.delta.ncsa.illinois.edu` (round robin over
  `gh-login01`..`04`). Login nodes have no GPUs.

## Access

NCSA username and password plus Duo, as on Delta; **SSH keys are disabled**
(only Science Gateway PIs can get them by ticket). Laptop `~/.ssh/config` has
`Host deltaai` pinned to `gh-login01.delta.ncsa.illinois.edu` with the same
ControlMaster/ControlPersist 12h recipe as `delta.md`: the human runs
`ssh deltaai` once in a Terminal window; agents check `ssh -O check deltaai`
and ask the human to reopen it rather than triggering a Duo prompt. The Delta
master does not carry over (different login hosts).

## Usage policy (Kale, 2026-12-04)

The allocation is small: use it conservatively. Basic tests are fine; no long
runs (such as hours of repeated runs to hunt races) and no many-node jobs. Long
or wide campaigns go to Delta (A100/A40) or Anvil (CPU).

## Accounts, partitions, storage

- `accounts` lists `<proj>-dtai-gh` (2026-12-04: `mzu-dtai-gh`, 150 hours).
  Delta's `accounts` does not show DeltaAI projects.
- Partitions (`sinfo -s`): `ghx4` (default, 2 days), `ghx4-interactive`
  (2 h, at most 2 nodes per `scontrol`, 1 job per user queued or running,
  charge factor 2), `test` (2 nodes, 2 h), `full` (1 day). Billing is
  dominated by `GRES/gpu=2000`, as on Delta's A100 partitions.
- Default `--mem` 1000 MB per core and 30 min wall time: pass both.
- Storage: `/u/<user>` (100 GB home), `/projects/<alloc>/<user>`,
  `/work/hdd/<alloc>/<user>`, `/work/nvme/<alloc>/<user>`.

## Default environment (2026-12-04)

`PrgEnv-gnu/8.6.0` with `gcc-native/14`, `cray-mpich/9.0.1`,
`craype-network-ofi`, `libfabric/2.3.1`, `xpmem`, `cudatoolkit/25.5_12.9`,
`craype-accel-nvidia90`, `nccl-ofi-plugin`. Also available: `gcc/14.2.0`,
`cmake/3.30.2`, `cuda/12.x` and `13.x`. No hwloc module seen yet: check
before any timing build (benchmarks need an hwloc build).

Login-node policy: NCSA's Delta rule (process killed after 30 CPU minutes or
7 days) presumably applies; wait for jobs from the laptop with short ssh
calls, never a watcher on the login node.
