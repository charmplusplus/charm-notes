# charm-test-shapes: techniques

- Shapes that found real defects: a PE or process with no elements (#4364: arrays created as CkNumPes()*k never have one); several elements per PE with uneven counts; 1 process (#4365 leaked only there); 3+ processes (#4351); a tree with an intermediate node (6+ processes, #4273); loads that force migrations (half the elements hot, rotating; #4348's test migrated nothing).
- Identity checks, not data checks: in a broadcast every receiver has the same data, so only comparing the pointer received with the pointer posted catches a wrong buffer (#4362).
- Guard bytes after receive buffers, or ASan, wherever posted and sent sizes can differ (#4361).
- Tests must assert that the thing under test happened (migrations counted, the inline path taken).
- Trial 2026-12-03 (blind): on #4355 it stayed on the group path the diff touched and never tried arrays with an empty PE (#4364), though its checklist lists 0 elements. Lesson: enumerate EVERY collection kind and mode that shares the changed function (group, array, nodegroup; send vs post; inline vs async post), not only the one in the diff, and run each through the 0/1/many/uneven element counts.
- It did propose the identity assert (`b1 == this->buff1`) that would have caught #4362, and on #4348 the missing "elements migrated" assertion.
- Check which branch a test's flags actually reach, not which flags appear: `+LBScatterThreshold 1` skips the scatter copy loop; a GPU trigger with no device never votes.
- A deterministic way to test "a completion runs inside a send": a busy entry method that sends to a remote process in a loop (each send calls progress()).
- reconverse-cuda.yaml's path filter excludes src/ck-ldb and cklocation.C: CUDA-guarded LB code compiles in CI only when a PR also touches src/arch/cuda or cmake.

## From the live run on #4379 (2026-12-03)
- Mutant builds (head with each new check turned off) separate "the test reaches the new code" from "the test passes": a line that passes on base, head and the mutant tests nothing. Build base, head and one mutant per fix in one job.
- meta_lb_test waits for quiescence between iterations and its -emptype start waits 100 ms, so registration races never occur there; free-running iterations with a step-count assert are needed.
- Put the empty PE at PE 0: it is then the last contributor and its own registration sits next to ReceiveMinStats in its queue, which makes the order deterministic under FIFO.
- Check that a test asserts the event happened (steps > 0, every PE the same count), not only that iterations completed.
- Run timed-out tests with `stdbuf -oL` (reconverse CmiPrintf does not flush): killed runs otherwise lose all output.
- A test with two reductions whose results may arrive in either order gives spurious aborts; use one reduction.
