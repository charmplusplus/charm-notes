# Are the feature-combination guidelines (G1-G9) actionable enough to adopt?

[2026-12-11 20:19:48 CST] `GUIDELINES-feature-combinations-DRAFT.md` (as modified 20:18 CST) applied to charm#4458 (C2a-1, open, head 68462b34d; rounds `anglesC2a1/verified.md`, `round2.md`) and charm#4448 (persistent step holds, merged 12-11 15:21 CST), with reconverse#382 for G2. Read only: PR bodies, diffs, review files. Nothing was built or run. The draft was not edited.

## 1. Verdict

Adopt in a short form, after the edits in section 3. G8, G2's placement and message clauses, and G7 (once the matrix is a file in the repository) decide a PR as written. G1, G4, G6 and G9 need a required PR section or a number. G3 and G5 are design advice: a reviewer cannot show that a PR breaks them. One added test makes both decidable: **every hold, hook, buffer or state split a PR adds names the supported entry that needs it and a test that fails when it is removed.**

The rules do not replace the review angles. Of round 1's 18 findings on #4458, the rules applied first would have prevented or exposed 9; 6 concern the execution context of a call, which no rule asks about; 3 are general code review (section 5).

## 2. What the two PRs showed

**A rule decided, without argument:**

- G2 "earliest point where both features are known": reconverse#382 cites it and moves five refusals from the first rescale request to startup.
- G8 "message names both features and the remedy": round 2 N8 found one message without a remedy; fixed in 2073cc6b7.
- G1's list, once #4458 had one, was checked line by line: N2 (the list said "tested" for blocking AtSync, and no test called AtSync; `-lb` was added), N7 (the manual said "treated as refused" where nothing refuses).
- G8 "each supported cell has a test": V5 (postponement untested).
- G9, first sentence: #4448 uses `CkLocRec::noteMigrationHold`; `cklocation.C` changes only in `ReadyMigrate`.

**A rule left room for argument:**

1. **G1 has no trigger.** "Before writing code" cannot be checked from a PR; #4458's first version had no list. #4448 merged without a four-group list: its body has "Rules added" and "Unchanged, still aborts", and is silent on +LBAsync, rescale and in-memory checkpoint.
2. **G1 allows any number of "not considered, unchecked" entries.** #4458 puts MetaLB and `+LBAsync` there. Both are known at startup with `+rescalable`, and the matrix calls M15 and M23 "planned refusal". G2's duty to refuse starts only from "a corner case found in review", so no rule says whether #4458 must add those two startup refusals.
3. **G5 constrains the supported set, not the code.** #4458's first version supported only the no-op rescale and still contained the hold of Charm++ messages and the topology split, which only a membership change needs. As written, G5 was not broken; the simplify angle found it (V3). The design document had put the hook in this step, and the rules do not ask that a design's step table be checked.
4. **G3 and G4 give opposite answers and neither says which applies.** #4448 replaces an abort with a hold. G3: automatic handling "only when a real application needs it" (no application read uses regions). G4: a transfer "holds a migration instead of aborting it". The deciding fact is in G3's second paragraph but not stated as a test: an owner cannot see a put on its way to it, so no rule attached to its own AtSync call can be followed.
5. **G2 "a test that fails without the fix" has no exemption.** #4458 has two fixes without a test (V7's return; the handler's `_initdone` abort on a PE other than 0) and says so.
6. **G2 "file an issue"**: neither PR body names an issue for a classified finding (V9, V10, V16).
7. **G6 "checked by measurement, and the PR reports it"**: neither PR reports a time. #4448 says "programs without regions pay nothing" and changes `ReadyMigrate`; #4458 registers a handler in every run. The rule does not say which PRs must measure or what "within noise" is.
8. **G9's warning sentence**: #4448 prints its warning from its own poll (`stepHoldPoll` in `ckpersistent.C`, 5 s, then every 10 s); G9 now says "no feature polls its own holds" and "after N seconds" with no N. Nothing says whether merged code must change.
9. **G9's scope**: #4458's exit hold protects against a rescale but is not a migration hold. V11 (two refusal reasons in Charm++, six in reconverse) is the same defect for checks; the title says "hold or check", the body covers holds.
10. **G7**: the matrix is not in the repository, so neither PR could update it. The rescale cells carry two meanings (no-op by #4458, PE-changing by plan), against G7's "one column per variant".
11. **G5** "one combination", "the machines we care about": #4458 is step 1 of 5 in turn 1 and adds four cells (M3, M34, P13, P14); no machine is named.

## 3. Rule by rule

| Rule | Verdict | Smallest edit; action on failure | Overlap |
|---|---|---|---|
| G1 declare combinations | Needs a required section | PR body section "Combinations": one line per matrix row and column, plus fixed lines "disk checkpoint" and "execution contexts" (section 5). A missing line fails review. Each supported, refused or rule-checked line names its test. Each "not considered, unchecked" line names an issue, and gets a startup refusal in this PR when both features are options. The section is posted (draft PR or issue) before code review starts, and the reviewer checks it first. Scope: runtime-core PRs that add or change an API, option, build flag, hold or refusal. | Same data as the PR's change to G7's matrix |
| G2 classify, then handle | Actionable for placement and message; needs fields otherwise | Required table: finding; inside or outside the supported set; action (fix + test name, refusal + issue number, or issue number). A fix without a test states the unreached line and why. The issue records likelihood, ease and expectation as L/M/H; the reviewer checks that they are present, not their values. | Message clause repeated in G8 |
| G3 rule plus abort before machinery | Too vague | The test in section 1, and one ordered question: can the object making the call see the state the rule is about? Yes: rule and abort. No: a hold through the shared mechanism if it covers the case, otherwise a refusal. On failure: remove the mechanism or move it to the turn that needs it. | Absorbs G5's PR-level content and G4's first sentence |
| G4 fallback with a bound | Needs a threshold | Table per hold or postponement: where raised, each release event, warning text. First warning at 5 s, then every 10 s (as #4448 does). | Merge with G9 into one rule "Holds" |
| G5 turns | Too vague as a PR check | PR states "feature, turn N, step k of m; cells added". Machines: CI plus one multi-node run on a real fabric, in the template's HPC-site field. Drop "one combination". | PR-level content is G3's test; the rest is design guidance |
| G6 simple mode is the default | Needs a threshold | Measure when the diff touches a listed set of per-message or per-step files (`ck.C`, `cklocation.C`, `ckarray*`, `ckreduction*`, `ckrdma*`, `src/ck-ldb`, reconverse `convcore.cpp`, scheduler). Report, production build, before and after, median of 5: pingpong at the smallest size; AtSync step time at 1, 100 and 10000 elements per PE. A difference above 2% or above the run-to-run spread, whichever is larger, is explained or removed. Otherwise the PR writes "no listed file". | Disk-checkpoint clause is a fixed line of G1 |
| G7 one matrix | Actionable once the file exists | `doc/internals/feature-combinations.md`, merged code only; a planned status exists only as the open PR's change to the file. Add a "no-op rescale" column. Template checkbox "matrix cells changed: none / list". | With G1 |
| G8 tests follow the supported set | Actionable as written | Add: a rule-checked cell has an expected-abort test; per supported cell, the PR names the code removed and the test that then fails (V4 and N3 were tests that passed without the code under test); "by mechanism" is not a supported status. | None |
| G9 shared mechanism | Needs a test and a scope | Reviewer test: does the diff add a test of a feature's own state in `emigrate`, `ReadyMigrate`, pup, checkpoint or rescale-point code, or a timer that polls a feature's holds? If so it uses `CkLocRec`'s hold or says why not. Extend to refusals: one function returns the reason and every site calls it (`CmiRescaleRefusal`). Merged code that differs gets an issue. | With G4 |

After merging: five PR-level rules (combination list with matrix; classify findings; a mechanism needs an entry and a failing test; holds; tests) and one measured rule (simple-mode cost). G3's preference, G5's spiral and G6's default stay as guidance for design notes.

## 4. Matrix and adoption form

**(a) Keeping the matrix current.** Possible only if it is a file changed in the same PR as the code. Evidence: the draft was modified 5 hours after #4448 merged and still says "regions get it with #4448"; its header pins the status to a commit of 12-10; it has had four hand-made versions in two days. Size: 122 cells (59 filled) and 18 pairs, with notes M1-M48 and P1-P16 in a 1690-line file outside the repository. The PR author updates it in the PR; the reviewer compares the "Combinations" section with the file's diff. Cells marked "(PR B)" or "(#4458)" become wrong when the open PR changes, so the merged table holds merged state only. A CI script can read each cell's test reference (directory and mode string) and fail when the Makefile no longer contains it. Cost of a stale cell: "supported" or "by mechanism" without protection in code means a program runs the pair unguarded (M25: a posted buffer freed during a get, data lost without a message); "planned refusal" read as "refused" puts a false sentence in the manual (N7); "refused" where the pair now works costs only an unused capability. The 9 "by mechanism" cells are already of the first kind.

**(b) Minimum adoption form.**
1. `doc/internals/feature-combinations.md`: status words, matrix with notes, the five rules on one page.
2. A PR template section for runtime-core PRs, six items: turn, step and cells changed (matrix updated); each supported cell has a CI test or named substitute run, and a named removal that makes it fail; each refused or rule-checked cell has an expected-abort test, a message with both features and the remedy, placed at startup when both are options; each hold or new mechanism has its entry, raise and release events, and warning; findings table with issue numbers; listed hot-path files touched, with numbers if yes.
3. One line in both AGENTS.md files and in the `pr-angles` skill: check the section before the diff.

The full document (section 1, the NAMD paragraph, G5's worked example, the evidence) stays as rationale, not policy.

## 5. What the C2a-1 rounds show is missing

- **Execution contexts.** V1, V2, V7, V9, V10 and V18 ask in which contexts a new call or handler can run. That is not a feature pair; the matrix took two of them in afterwards as P13. Add a fixed list to G1's section for a PR that adds a handler or an API call: before `_initDone`; scheduler nested in an entry method; Ccd callback; threaded entry method; during `CkExit`; inline callback; after `+restart`. Each gets a status word.
- **A trigger and an order**: the list exists before code review (item 1), and a design's step table passes the mechanism test before coding (item 3).
- **Merged code that differs from a rule** (item 8), and **which repository's test counts** for a cell refused in reconverse (P14: charm tests one of five options, reconverse#382 all).

| Kind | Round 1 findings | Rule that would have prevented it |
|---|---|---|
| Code for a later turn, or code no test can reach | V3, V6, V13, V15 | G3/G5 with the mechanism test |
| Supported entry without a test; test that does not reach the code | V5; V4 | G1's list; G8 with the removal clause |
| Two lists of refusal reasons | V11 | G9 extended to refusals; G2 placement |
| Documentation states more than the code does | V8, V17 | G1 "describes the code as merged", if each line cites a test or code line |
| Execution context | V1, V2, V7, V9, V10, V18 | None today; the contexts list (V1 and V10 would also have shown as "rule, unchecked" in a list written first) |
| General simplification; cost of the new operation at scale | V12, V14; V16 | None; these stay with the simplify and perf angles |
