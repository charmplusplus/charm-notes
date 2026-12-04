# /pr-angles runs

One line per run: date, PR, head sha reviewed, mode, findings kept (CONFIRMED/PLAUSIBLE). Used to check later issues against PRs the set reviewed (skill step 7).

- 2026-12-03, charm #4167, 4d9ed9c177, static trial: #4363 sites, #4286, C1 (post API migration, still present), C2, C3 (PLAUSIBLE)
- 2026-12-03, charm #4355, cccf5b6cd4, static trial: #4361, #4362, #4363, #4364 (both forms). Missed #4365, #4366.
- 2026-12-03, charm #4348, 14be5699a0, static trial: D1-D3, D6-D9, D11, P1-P4, migrations-happened assert; D4, D5, D10 variant PLAUSIBLE. Missed B1-B4.
- 2026-12-03, charm #4379, 67d998b530, live (shapes job 22551055: defect 1 reproduced on base 142/285, head 0/174, mutant FIFO guard 575/581; fix 2 untestable without a runtime delay; FIFO 90 s timeouts on base too): no defect introduced; similar F1 CONFIRMED pre-existing (PE losing last element mid-period never registers, wall-time MetaLB); perf O(E^2) registration scan pre-existing; ordering stale LoadBalanceDecisionFinal / TriggerAdaptiveReduction PLAUSIBLE pre-existing; epoch-check premise: probe job 22551291, 19 cells x 96 seeds, 0 PE-behind and 0 PE-ahead cases; the early return fired 600 times, always in flight with no objects (insertion mid-step and shrink/expand not run).
- 2026-12-03, reconverse #360, 9e3a0c3b1f, live (shapes job 22551459 ran no shapes, wrong binary name; rerun 22552918; traced: CI skips the shared-mask test, mixed bound/unbound or overlapping masks share CPUs): A main thread narrowed by a library before ConverseInit -> all PEs on one CPU (introduced, medium); B mpirun np<=2 core binding -> PEs stacked (introduced by rule, medium); C +partitions; G emplace per PE; H _procInfo padding; F PLAUSIBLE; D, E pre-existing.
