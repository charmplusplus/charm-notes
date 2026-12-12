# Feature combinations: rationale and history

Background for charm `doc/internals/feature-combinations.md` (rules F1-F6 and the matrix). This file is in charm-notes, `reviews/feature-combinations/RATIONALE.md`. It keeps what the policy page left out: the reasons, the worked example and the history. It is not policy.

## Why the rules exist (Kale, 2026-12-10)

- Each feature is sound alone. The work comes from combinations: a feature that must survive load balancing, load balancing that does not stop elements, a rescale in the middle of either.
- Review finds corner cases in the combinations. Each one, once fixed, brings its own tests, reviews and new corner cases, and most of the work of a PR goes there.
- Charm++ is production software. A combination we do not support must fail with a clear message at the point of use. Supporting every combination at once is not possible, and failing without a message is not acceptable.

The features that began to interact in 2026-12: shrink/expand, the persistent family (regions, counters, targets), the zero-copy post API, CkChannel, MetaLB and asynchronous load balancing (+LBAsync).

## From G1-G9 to F1-F6

The draft had nine rules. An evaluation against charm#4458 and charm#4448 (`EVAL-guidelines-actionability.md`) found that a reviewer could decide a PR with G8, with G2's placement and message clauses, and with G7 once the matrix is a file in the repository. G1, G4, G6 and G9 needed a required PR section or a number. G3 and G5 were design advice. The recharm session's feedback (`FEEDBACK-recharm-guidelines.md`) added the test shapes, the timer rule, the two tie-breaks and the cell ids.

| v3 | From | What changed |
|---|---|---|
| F1 declare | G1, G7 | a required PR section, posted before review; the matrix is a file changed in the same diff; execution contexts added |
| F2 classify | G2 | a findings table; a refusal is only an abort; priorities recorded as L/M/H |
| F3 mechanism test | G3, G5 | one test a reviewer can apply: each added mechanism names its supported cell and a failing test |
| F4 holds | G4, G9 | merged; warning times fixed at 5 s and 10 s; extended to refusal reasons; timer rule |
| F5 tests | G8 | required shapes; one expected-abort test per check; the removal clause |
| F6 measured | G6 | which PRs measure, which benchmarks, the 2% threshold |

Guidance that stays advice for design notes, not a PR check:

- **Prefer a rule plus an abort to machinery (G3).** Build automatic handling only when a real application needs it. Rules the runtime can check: "tear down regions before the rescale point"; "call set_avail_vector on PE 0". Rules only the application can follow: "state sized by the PE count is rebuilt by the application after a rescale"; "a pup with side effects outside the element tests `p.isMigration()` or `p.isCheckpoint()`".
- **Correctness first, then performance, in a fallback with a bound (G4).** An example of a bound that depends on an unstated later action, and deadlocks: Enzo-E calls `migrateMe` between steps and reaches AtSync only after every such element has arrived; if a pending rescale deferred those calls until after the step, the moves would wait for the step and the step for the moves.
- **A refusal is never a silent skip (G2).** PR B's example: an in-memory checkpoint rollback while a post transfer is in flight aborts with a message naming both features. Skipping the transfer instead would let the get write into memory that has been freed.
- **Develop in turns, each usable on its own (G5).** Each turn adds cells to the supported set, with tests and documentation, and leaves the rest refused.
- **The production default is the simple mode (G6).** ChaNGa calls AtSync every substep behind its own test; quinoa every time step; NAMD stops all its objects at its own barrier every 4000 steps and writes its own restart files. A functional review does not find cost: PR B's review found about 150-350 ns added per post message, and table walks of O(E^2) per step.

## Worked example 1: turns of shrink/expand

1. Rescale at a blocking AtSync step, with a CentralLB-derived balancer, no MetaLB, no +LBAsync. The turn states which elements must have joined the step (in SpECTRE one element calls AtSync and the balancer moves the others). Its refusal of TreeLB names a CentralLB replacement (`+balancer GreedyRefineCentralLB`), because Enzo-E and SpECTRE run TreeLB by default.
2. An iteration-consensus trigger.
3. Through MetaLB.
4. With +LBAsync.

## Worked example 2: two sequences of turns, by deployment context (Kale, 2026-12-11)

The features in progress were regions and counters, the post API, shrink/expand, +LBAsync and MetaLB. Supporting all their pairs at once meant extending migration holds, access updates and teardowns to every way a migration can start. Instead:

- **Supercomputers and clusters, first.** Regions, counters and posts at blocking AtSync with a chosen balancer, plus disk checkpoint. No +LBAsync and no repeated AtSync calls in the MetaLB style. Holds are needed only at a step the program starts.
- **Clouds and elastic runs, second.** Shrink/expand, +LBAsync and migrateMe. Here regions and counters use a different, simpler mechanism: CkPut is a message to the owner element and CkGet a request and reply, and messages in flight follow migrations through the location manager's ordinary forwarding. There are no holds, access updates or teardowns. This message mode is on whenever +LBAsync, rescale or MetaLB is enabled, or by an option. Every region test runs in both modes. The differences in meaning are documented: a put lands when the owner handles it, and a sender's completion means "sent".

What it shows: splitting by deployment context removed the pairs between the two groups from both sequences; in the harder context a slower, simpler mechanism replaced an extension of the fast one; the cells that would have needed holds stay refused until the second sequence. The cost (recharm feedback): two modes double the region test time in CI and give regions two meanings that the manual must keep apart, so the second mode is a matrix column of its own.

## NAMD (Kale, 2026-12-11)

NAMD was co-developed with Charm++ and does not use all its features; its compute objects are not chare arrays. Its evidence weighs less for cells about how ordinary programs combine features, and more for Converse persistent channels (its PME pencils). Its object manager is NAMD's own older abstraction: the matrix has no row for it and charm needs no tests for it (analysis D23, dropped). NAMD's PME communication over persistent channels is expected to be replaced by a region with several pieces; on supercomputers neither PME chares nor patches migrate, so no pair of persistent channels with migration is needed there.

## History and sources

- 2026-12-10: first draft from Kale's remarks (G1-G8).
- 2026-12-11: three revisions (combined analysis; PR B applied; NAMD added), then the evaluation, the recharm feedback, and v3 in the short form (Q149).
- Files, in this directory: `DRAFT-v2.md` (the last long draft, `GUIDELINES-feature-combinations-DRAFT.md`, kept unchanged, with the full text of G1-G9; its dated earlier versions are not copied here); `EVAL-guidelines-actionability.md`; `FEEDBACK-recharm-guidelines.md`.
- Evidence: `GUIDELINES-feature-combinations-ANALYSIS-COMBINED.md`: application usage (section 2), the matrix notes M1-M48 and P1-P16 with file and line citations (section 4.2), merged refusals (5.1), missing refusals ranked (5.2), defects D1-D22 (6).
