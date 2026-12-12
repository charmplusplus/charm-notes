# Feedback on the feature-combination guidelines (recharm session, 2026-12-11)

Read: `GUIDELINES-feature-combinations-DRAFT.md` (revision of 2026-12-11 with the NAMD notes), and sections 0 and 4.2 of `GUIDELINES-feature-combinations-ANALYSIS-COMBINED.md`. The evidence comes from what this session did:
- the MetaLB fix #4404 (#4425) and its follow-up #4434;
- the location fix #4409 (#4424);
- the Post API work: our #4382 branch, the reviews of #4402 and issues #4383, #4413-#4416;
- earlier fixes such as the empty-kid hang (#4234) and the nokeep and broadcast-migration work (#4093);
- the /pr-angles reviews.

Short answer: the rules would have helped. Most of all, G2 would have kept the #4402 rounds shorter. But the defects this session spent the most time on are not pairs of features. They are one feature meeting a configuration shape or a timing assumption, and the draft has no rule for those (section 2 below).

## 1. Is each rule concrete enough to check?

- **G1.** Checkable once the matrix exists: "lists the other features it combines with" then means "fills its row and column of the matrix". As written, the list is open-ended and a PR can omit a pair without anyone noticing. Suggested wording: "the PR description gives the status of every cell in the feature's row and column; an empty cell is 'not considered, unchecked'". That turns an omission into a visible entry.
- **G2.** Two places will be argued over.
  - **A defect that predates the PR but lies in a supported cell.** Bullet 1 says fix it in the PR; the last bullet says file pre-existing defects as issues. #4402 had exactly this case: #4413 (a peer PE with no element) was older than the PR, in a cell the PR was making supported. The PR then fixed it in passing. Suggested rule: fix it in the PR if the PR's own tests would otherwise fail or the PR changes that code; otherwise file it.
  - **Which cell a corner case belongs to,** when the matrix has no such cell. Examples are MetaLB x insertion and post broadcast x MetaLB (section 4 below).
- **G3 and G9 can conflict.** G3 says build handling only when a real application needs it, and analysis section 0 item 1 says no application uses MetaLB, +LBAsync or the post API. By G3 alone, PR B's hold under +LBAsync would not be built, while G9 favours it because the shared hold covers four cells. State the tie-break: when the shared mechanism already exists and adding a feature to it costs less than writing its refusal, use the mechanism. Otherwise G3 applies.
- **G4.** Concrete. "One transfer, one step" is a bound a reviewer can check.
- **G5.** "Works on the machines we care about" should name them: the CI jobs (linux, reconverse-linux, darwin, windows), plus Anvil and Delta for multi-node. As written, each PR can pick its own set.
- **G6.** "Within noise" needs a definition, or it will be argued on every PR. Use the perf rules we already follow:
  - an exclusive node, PEs pinned one per core;
  - median of N runs;
  - named benchmarks: pingpong at 8 B to 4 KiB, and an AtSync step with E = 1, 16 and 256 elements per PE.

  It should also say which PRs owe the measurement: those that touch the send and delivery path, the location manager, or the AtSync step, not every PR.
- **G7.** Clear, but it will drift unless something checks it mechanically. See section 3.
- **G8.** Clear. One wording change: "one expected-abort test per refusal check" rather than "per refused cell", because one check often covers several cells (for example the +LBAsync check for regions covers M24 and P3).

## 2. What is missing

The four kinds of defect that recurred most in this session are below. None is a pair of features, so G1-G9 would not have caught them. G8 says "tests follow the supported set", but a supported cell is only as good as the shapes its test runs in.

1. **Empty PEs and PEs with no participating element.**
   - #4404: a PE with no objects registered with MetaLB at the wrong index.
   - #4234: an empty kid in the reduction tree.
   - #4413: a Post broadcast never completes when another PE of the process has no element.
   - #4364 part 1: an empty PE takes RECV_MSG from the node queue (`ck.C:1797-1803`) and the broadcast is lost.

   Proposed rule: a supported cell's test runs with at least one PE that has no elements, with 1 and 2 processes, and with a process of 3 or more PEs (an intermediate node in the PE tree). These are the shapes the charm-test-shapes angle checks; making them part of "supported" would move that check from review into the rule.
2. **Timers that decide protocol state, and tests ordered by sleeps.**
   - #4404 was a 10 ms one-shot timer that registered a PE as empty before its first element existed (fixed in #4425 by asking the PE instead).
   - The async_arrival line that #4425 fixed ordered a move by a 2 ms sleep and hung at steps 16-58 under contention (the macOS CI hang).
   - #4402's test line `e` relied on a 50 ms sleep (`bcast_post_many.C:138-142`).

   Proposed rule, which Kale stated on 12-06:
   - no timer decides protocol state; a timer may only print, or trigger spring cleaning;
   - tests order events by messages (a handshake), never by a delay.

   G4's and G9's "warn after N seconds" timers are consistent with this: they print only. Say so.
3. **Stale or late messages across step or broadcast epochs.**
   - #4404's stale `TriggerAdaptiveReduction` made an empty PE contribute an index twice.
   - #3860 was epoch wraparound (#4322).
   - #4383: ALL_DONE queued while an element migrates in.
   - The broadcast-versus-migration ordering work (#4093).

   These sit inside one feature, at its boundary with migration. Proposed rule: a message that refers to a step, epoch or broadcast number carries that number, and the receiver checks it against its own. Where the receiver cannot check, the design note says why.
4. **Identity edge values.** #4409: element id 0 was read as "no id", because a test compared the element-id part instead of the whole recipient id (#4424). Not a combination either, but cheap to state for test shapes: tests include element 0, index 0 and the first collection.

A process point is also missing: before fixing a corner case, check the issue's timeline for an existing PR. #4424 and #4410 duplicated each other (this session's miss). This may belong in AGENTS.md rather than in G1-G9.

## 3. Wrong, or too costly to follow

- **G7's four fields per cell** are affordable only if they can be checked mechanically. Suggestion:
  - each refusal message carries its cell id, for example `[combo M24]`;
  - each expected-abort test greps for that id;
  - a short script checks that every "refused" or "rule-checked" cell in the matrix has a message in the source and a test in a Makefile that a CI job runs.

  Then G7 and G8 cost a script, not a reviewer's attention, and the matrix cannot silently go out of date.
- **G6's per-PR measurement** is too costly if it applies to every PR, and CI cannot do it: runners are shared and not pinned. Proposed: the weekly runs (#4140) measure the simple mode and flag a regression past a threshold. A PR owes its own measurement only when it touches the hot paths listed in section 1.
- **G5's worked example,** regions in message mode for the cloud spiral. It is a fair use of G4. The cost to state: "every region test runs in both modes" doubles the region test time in CI, and gives regions two semantics that the manual must keep apart (when a put lands; what "complete" means for the sender). It is worth recording in G5 that a second mode is itself a matrix column (regions-direct and regions-message), so G7 and G8 apply to it.
- **G2's "postponement that prints a message" as a form of refusal** overlaps with G4's fallback. A postponement is a hold. Suggest G2 says "an abort with a message", and leaves postponement to G4, with its bound.

## 4. Cells I believe are wrong or missing

- **MetaLB x insertion (row MetaLB, column insertion: "—").** This cell has been worked on and should not be empty.
  - #4425 (merged 12-08, `f447c8999`) and #4434 step A (merged 12-09: "an element's sample count travels with a migration; empty PEs keep contributing") changed it.
  - meta_lb_test inserts between steps under MetaLB (Mk:57, 67-69, CI), and its `-arrive` line moves an element onto an empty PE right after a step.
  - The rest of the PR 2 contract is not merged:
    - the insert stamp through CkArrayListener;
    - demand creation is an error under MetaLB;
    - a mid-run insert from something other than an element is an error.

  Proposed cell: "insert from an element between steps: supported (tests meta_lb_test, CI); demand creation and non-element inserts: planned refusal (PR 2, lb-strats)". The question Kale deferred on 12-07 (Q29 item 3: an insert that crosses a step start, abort or tolerate) is this cell's open entry.
- **MetaLB x migrateMe ("—").** Since #4434, an element's MetaLB sample count travels with it. Test: async_arrival shuffle=3 (CI), which moves an element between steps by a handshake. Proposed: "supported (#4434), test async_arrival shuffle=3".
- **Post broadcast x MetaLB, +LBAsync and rescale ("—"), and post node ("—" everywhere).** Open issues cover exactly these cells and should be named in them:
  - #4383: an element migrates in while ALL_DONE is queued; a freed buffer is used;
  - #4413: a broadcast never completes with an empty peer PE;
  - #4414: node buffers abort when a broadcast secondary uses them, and their maps are read outside the lock;
  - #4398: a hold for broadcasts, a fixed bound, and moving elements that have unposted buffers.

  Two paused pieces of work belong in the notes too: #4402 (cabhinaba3: the counting rule and the bounded copy) and our local #4382 branch (a move hold for broadcast posts). Kale's restriction R1 is under discussion in persistentFamily (no migration or destruction while a post or get is pending; dropping Post broadcasts, R4, is postponed). If R1 is adopted, these cells become "rule-checked (R1)". If not, they are "not cons., unchecked" with the issues listed. M45 ("a broadcast post match still waiting when the element migrates aborts") covers one case of R1, not the cells above.
- **Insertion column.** Split it into three, because they behave differently:
  - static insertion;
  - dynamic insertion from an element;
  - demand creation.

  Kale's direction (12-07) was that demand creation keeps static mapping only, and must work with shrink/expand. So rescale x demand creation is a supported-in-a-turn cell, while MetaLB x demand creation is a refusal.
- **A column for stable-locations arrays** (`setAnytimeMigration(false)`, static insertion). This combination changes the cost of other cells. #4402's copy of a broadcast's data is not made for such arrays, and #4093 ordered broadcasts for stable arrays. Programs that choose it get cheaper cells, and the matrix should show that.

## 5. Placement: what our sessions would actually read

- **The matrix and policy go in charm `doc/internals/`.** G7 requires that a PR changing a cell updates the table in the same diff. Only a file in the repository makes that reviewable.
- **AGENTS.md must hold more than a pointer.** The charm repository's `CLAUDE.md` is one line, `@AGENTS.md`, so AGENTS.md (52 lines) is loaded into every Claude session that works in the repository. A pointer alone is followed only when a session already suspects it needs the file. Put a five-line summary there: G1 (fill your row and column), G2 (classify, then refuse or fix), G3, G9, and "no timers decide protocol state". Then add the pointer.
- **reconverse has neither CLAUDE.md nor AGENTS.md.** If reconverse should follow the rules, it needs a file of its own.
- **charm-notes:** sessions on this Mac load charm-notes through the global CLAUDE.md whenever the task involves Charm++. One line in `charm_best_practices.md` pointing to the doc is enough there.
- **The /pr-angles skill is where the rules would actually be applied.** In this session, every corner case of #4402, #4404 and #4409 was found there. Suggestion: add a step 1b to `charm-notes/skills/pr-angles/SKILL.md`: "list the matrix cells the PR touches; check the PR description's G1 entry against them; findings in refused or unconsidered cells are classified by G2 before they are reported". The verifier would then reject "fix this" findings that G2 turns into "refuse and file".

(Written with Claude Code.)
