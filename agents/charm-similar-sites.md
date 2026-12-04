# charm-similar-sites: techniques

- #4167 changed the two inline `CmiHandleMessage` calls in `enqueueNcpyMessage` and left four more in the broadcast path of `ckrdma.C` (filed later as #4363). Grep for the call AND for its wrappers and for code paths that reach it (forwardZCMsgToSpecificElem delivers directly too).
- State the pattern as a rule first ("an entry method must not run inline inside a send or a post call"), then search for every place that breaks the rule, not only for the same text.
- Trial 2026-12-03 (blind, on #4167, #4355, #4348): found #4363's four sites and the group-branch missing QdCreate (#4286, filed by Ritvik 10 days after #4167 merged) on #4167; both forms of #4364 on #4355 ("check that every decrement of either counter is followed by the completion test").
- To find completions running inside progress(): start from `ncpyDirectAckHandlerFn` call sites in reconverse conv-rdma.cpp and follow `CkRdmaDirectAckHandler`'s opMode switch.
- For "returns 0 instead of abort" changes: grep every caller AND the helper call on the line before (e.g. `GetObjHandle(dbIndex)`), which can fail first. For "the object died" rules, check slot reuse in the registry (LBDatabase reuses the last freed slot) and whether the lookup compares identity.
- For a change in how an event is reported to balancers, compare every balancer base (CentralLB, DistBaseLB, HybridBaseLB, TreeLB) for how it counts the event.
- For a new `CcdCallOnConditionKeep(CcdPERIODIC_*)`, check reconverse `CcdNumTimerCBs`/`CsdPeriodic`: one permanent timed callback makes every PE run the timer heap every few scheduler iterations.
