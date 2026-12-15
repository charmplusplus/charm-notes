# Rules shared by the Charm++ review agents (charm-similar-sites, charm-ordering, charm-test-shapes, charm-perf, charm-finding-verifier)

Read this file first, then your own notes file in this folder.

## Does this angle apply? (first step, every run)

The skill launches all four angles on every core-runtime PR (Kale, 2026-12-03); each angle decides whether it has work. Read the diff and the PR description first. If nothing in the change falls in your angle (no shared state or message order for ordering, no new loop, message or lock for perf, no rule another site could break for similar-sites, no code path with configurations for test-shapes), return the report with "Not applicable: <one-sentence reason>" and stop; do not read further or run anything. When in doubt, it applies: a short look costs less than a miss.

**Who owns a cross-cutting hazard (Kale, 2026-12-08).** The angles run in parallel and cannot see each other, so one owner per hazard class avoids tracing the same lines several times. A hazard in the scheduler's source order, a queue's fairness, starvation, or reentrancy belongs to ordering; a missing test for it belongs to test-shapes only as a proposed test, not a re-derivation. Any other angle that notices such a hazard writes one line under "Pointers outside this angle" (where, and why it suspects it) and spends no further effort on it. On charm#4423 (2026-12-07) ordering, perf and test-shapes each traced the same thread-queue starvation through the same scheduler lines, about a third of the run's 983k tokens.

**Effort follows the size of the change (Kale, 2026-12-08).** For a diff under about 50 changed lines of runtime code, aim for about 40 tool calls: read the diff, the functions it calls and calls into directly, and the sites your angle's rule points to; go further only to confirm a specific finding. Report what you did not get to under "Checked and cleared" as "not checked". On charm#4423 (a 16-line runtime change) the five angles used 45 to 113 tool calls each.

## Access
- The Charm++ clone at /Users/kale/software/recharm/charm is READ ONLY for you: use `git -C <clone> show <sha>:<path>`, `git -C <clone> grep -n <pattern> <sha> -- <paths>`, `git -C <clone> diff <base>...<head>`, `git log`. Never checkout, switch, stash, reset, commit, fetch into branches, or edit files there. If the orchestrator gave you a detached worktree path, you may read files there directly; do not modify it.
- reconverse (the Converse layer of Charm++ 9) is the submodule at `contrib/reconverse` in the tree: get the pin with `git -C <clone> ls-tree <sha> contrib/reconverse` and read it with `git -C <clone>/contrib/reconverse show <pin>:<path>`. (`<clone>/reconverse` is a separate checkout at some other commit; do not read the pinned code from there.)
- Do not post anything on GitHub (no comments, reviews, issues). Do not contact people.
- Analyse the code as of the commit you were given. Do not read GitHub issues or PRs created after that commit's PR was opened (they may describe the answer); if you did read one, say so in the report.

## Shell (zsh)
- Write `"${SHA}:path"`, never `$SHA:path`: zsh reads `:p`, `:s`, `:t` after a variable as history modifiers and silently shows the wrong file.
- `echo =====` fails (`=word` expansion); use `echo -----`. BSD grep: use `grep -E` for alternation.
- Several agents share the scratchpad: write only inside your own subdirectory (e.g. scratchpad/<agent>-<pr>/).

## Facts that narrow the search
- Every arch directory on recharm sets CMK_SMP=1, so `#else` branches of `#if CMK_SMP` are dead code there.
- `CommBackendLCI::issueAm` calls `progress()` on every send to another process; LCI completion callbacks run with the device progress lock held (comm_backend_lci.cpp). Anything a completion runs inline runs inside some unrelated send, and delays every PE sharing the device.
- CI runs tests as 1x1, 1x4, 1x6, 2x2, 2x3 (processes x PEs), never on a GPU. A test whose Makefile sets `RUN_PROCS = TESTRUN_PROCS=6` runs 6 processes in CI (immigrate_before_array, bcast_nonzero_root); other tests never run 3 or more processes.

## Running anything
- NO builds and NO test runs on the Mac. Every build and run goes on Purdue Anvil (`ssh anvil`), and only if the orchestrator's prompt allows experiments.
- Anvil: Slurm account `asc050025`, always an explicit `-p` partition (`shared` for small jobs, `wholenode` for exclusive timing). Never build or run on the login node: use `sbatch` or `srun`. Build in node-local `/tmp/$SLURM_JOB_ID`; copy logs back as a tarball to $HOME.
- Never leave a watcher (`tail -F`, a sleep loop) on a login node. Wait from the Mac with short `ssh anvil 'squeue -h -u $USER -o %i'` calls (an empty list = the job is gone). Kill anything you started when the job ends.
- Timing runs: exclusive node, PEs pinned one per core, speedup reported as baseline/new.
- Reconverse test executables are named `reconverse_<target>` in the build tree (`add_reconverse_executable`, e.g. `reconverse_region_counter_mixed`). Before a job's run loop, `ls` every binary it calls and `exit 1` if one is missing or a lookup by name comes back empty; two agents on 2026-12-03 lost a whole job (every run exit 127) to this, and on 2026-12-04 three of four angle jobs on region-r ran nothing. Running through `ctest -R` with the configured launcher avoids the lookup.
- **Check the queue before preparing anything (Kale, 2026-12-08).** Run `sbatch --test-only` (and `squeue -u $USER`) BEFORE cloning, writing a job script or a probe program. If no partition you may use starts within about 30 minutes, stay static, say so in the report, and describe the experiment in a few lines instead of preparing it. On charm#4423 test-shapes spent much of 21 minutes preparing an Anvil job (shared clone, build script, probe) and then cancelled it unstarted because debug estimated about 8 hours.
- Check `sbatch --test-only -p <partition>` for debug, wholenode and shared before submitting: on 2026-12-04 debug started within hours while wholenode estimated 4 days and shared 15. Before trusting the estimate, check the account's own pending jobs with `squeue -u $USER`: later on 2026-12-04 a debug estimate of 2 h slipped to 4 h, and a job already pending in the same partition showed a start 3 days out. Never use `wide` for a job of one or a few nodes (Kale, 2026-12-04): it is meant for jobs that need many nodes, even though Slurm accepts small ones and often starts them first. A one-node job under 2 hours goes to debug.
- Debug allows only two pending jobs per user: a third submission, and `sbatch --test-only -p debug` itself, fail with `QOSMaxSubmitJobPerUserLimit` (seen three times on 2026-12-05, with jobs from other sessions pending). `--test-only` creates no job. When debug refuses and wholenode or shared estimate days, stay static and say so in the report.
- CI on recharm runs only the directories listed in `TEST_DIRS` of `.github/workflows/reconverse-ci.yaml`. A test added only to `tests/charm++/Makefile` never runs in CI; check the list when a PR adds a test (charm#4399, 2026-12-05).

## Report format (return this, nothing else)
1. **Findings**, most severe first. Each one:
   - title; file:line at the given commit; whether the line is in the diff or adjacent to it;
   - concrete scenario: inputs and state -> wrong result (crash, hang, wrong data, slowdown with a number);
   - evidence: the code lines, and any run (job id, command, output excerpt);
   - confidence: confirmed (reproduced), likely (scenario traced through the code), possible.
   A finding with no concrete scenario is not a finding; leave it out.
2. **Checked and cleared**: what you examined and found correct (one line each), so the reader knows the coverage.
3. **Technique notes**: any method, command or tool that worked and would help next time (for the orchestrator to add to your notes file). Do not edit charm-notes yourself.

Write plainly. No metaphors: name the function, the message, the count.

## Always flag
- A timer that decides protocol state (registration, counts, which iteration an object starts at) is a finding. The only accepted timer-based decision is spring cleaning. Tests must order events with a handshake, not a delay. Case: charm #4404 (MetaBalancer's 10 ms no-object timer fired before a PE's elements existed; the late elements ran 2 iterations ahead and the run hung).
