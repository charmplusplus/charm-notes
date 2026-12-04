# charm-ordering: techniques

- Charm++ guarantees no order between two messages, even from one sender to one receiver. Any code that assumes A is handled before B (teardown before freeup, a setup before its first use, a resume before a late arrival) is a candidate. Known cases: #4032 (multicast retire vs redNo), #4380 (multicast teardown vs freeup), #4348 (AtSync(0) arrival after the destination resumed).
- `+randomized_msgq` (reconverse) ignores FIFO order, priorities and [expedited]; `+randomized_seed <N>` fixes the seed (pass it in multi-process runs so every process uses it). Run many seeds; record the failing seed.
- Record and replay on reconverse: build with `--enable-tracing --enable-replay -g` (separate build dir); record with `+record +recplay-logsize 129` (per-record flushing is required on reconverse), replay with `+replay`. Use it to turn a rare failing order into a deterministic one.
- Races among PEs of one process: look for two separate atomic operations used as one check (#4366, updatePeerCounter), state shared through CsvAccess/node groups, and entry methods run inline from inside progress() (#4167).
- Rates depend on output buffering and print volume (#4343: 35/100 default, 95/100 under stdbuf -oL). A race not reproduced is not a race excluded.
- Data from process A to B against a control message from C to B needs 3 processes to show over TCP (#4351).
- TLA+: for a small protocol (counts and acks across PEs, a state machine of 2-4 message types), write a spec and model-check it with TLC on an Anvil compute node: `module load openjdk/11.0.8_10; java -XX:+UseParallelGC -cp ~/tools/tla2tools.jar tlc2.TLC -workers <cores> Spec.tla` (jar v1.8.0 installed at ~/tools on Anvil). Model message delivery as an unordered bag (a set or a function msg -> count), not a queue, so TLC explores every order.
- Trial 2026-12-03 (blind): on #4167 found the four inline broadcast sites (#4363); on #4355 found #4361, #4362, #4363. MISSED: #4366 (it cleared `updatePeerCounter` because `decNumElems` is one atomic; the race is between that read and `getNumPeers()` while another PE runs `incNumElems` then `decNumPeers` in `updateTagArray`). Lesson: when a check reads two counters, list EVERY writer of both counters and interleave them; one atomic operation per counter is not one atomic check.
- MISSED on #4348: an AtSync(0) element arriving after its destination resumed is never resumed WITHOUT +LBAsync (lbCheckWaitRelease returns early unless +LBAsync). Lesson: when a new mechanism handles a race "under mode X", check the same race with mode X off; the old mode may now reach the race too.
- For a change that turns an inline handler call into a queue push: (a) what state does the pushed message point into (posted buffers, store slots, ncpyEmInfo), and what can change it in one scheduler turn (migration, another post)? (b) which type field is written on a message that is also reachable through another container (storedBcasts)?
- For a runtime flag that can change after startup (CkLBSetAsync), grep every read of the derived field inside constructors or init() (TreeLB.C:105 read syncResume once).
- Barrier questions: write out LBClient::epoch, curEpoch, atCount per event; a client with epoch == curEpoch that never calls atBarrier blocks checkBarrier.
- A per-process ledger of QdCreate sites against `ck->process()` passes, as a function of P, per posting mode, exposes a wrong delivery model at once.

## From live runs 2026-12-03 (#4379, reconverse #360)
- Reconverse test binaries are named reconverse_<target> in the build tree; check names with ls before scripting runs (a whole job's runs returned 127 from this).
- Anvil queues can hold debug/wholenode jobs for 10+ hours: check `squeue --sort=-p` and `sinfo -N` before submitting; make jobs size themselves from SLURM_NTASKS so a pending job can be shrunk with scontrol; report and stop instead of polling for more than ~15 minutes.
- A probe build that prints when the PR's claimed invariant is false at its point of use (e.g. PROBE_BEHIND) tests the claim in every run, not only in runs that hang.
- meta_lb_test cannot show stale-message orders across iterations: MetaBalancer messages count toward its quiescence wait, which drains them.
- For "can this broadcast be stale?": find where the receiver's sequence counter is reset (ResumeClients resets lb_msg_recv_no); a per-step req_no check is useless across steps.

## From the probe job on #4379 (2026-12-04)
- period_selection contributes to `migrated` from `pup` on arrival, so it is valid only when every element migrates (RotateLB, as its header says). Cells with RecBipartLB aborted about half the time with "mis-matched client callbacks in reduction messages" on base and head alike: a test-program limit, not a runtime defect. Read a test's header for the strategies it supports before building cells on it.
- Count a probe's firings with their conditions (in flight, objects present, resumed count) rather than just "the branch was taken": 600 firings of the new early return, every one with the step already in flight, no objects and no extra resume, settled the premise for the shapes run.
- The job hit its 55-minute limit in round 12 of 12; a cell whose last seed shows "Unable to create step" is the time limit, not a failure.
