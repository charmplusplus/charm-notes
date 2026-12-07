# Using the review angles

A set of Claude Code subagents that review one Charm++ or reconverse change,
each from a single angle, plus a skill that runs them and checks their
findings:

| file | role |
|---|---|
| `definitions/charm-similar-sites.md` | other sites in charm and reconverse that follow or break the rule the change fixes |
| `definitions/charm-ordering.md` | message ordering, races between PEs of a process, reentrancy inside progress or a send |
| `definitions/charm-test-shapes.md` | configurations the code path can meet that the tests do not run; missing test cases |
| `definitions/charm-perf.md` | added cost on hot paths and at scale (O(P) work on one PE, serial chains), with a measurement plan |
| `definitions/charm-simplify.md` | handling of cases that cannot happen, and repeated checks one action could replace |
| `definitions/charm-finding-verifier.md` | rechecks every finding against the code; CONFIRMED, PLAUSIBLE or REJECTED |
| `../skills/pr-angles/SKILL.md` | the `/pr-angles` skill: identify the PR, launch the angles, verify, report, record |

The rest of this folder is what the agents read at run time: `COMMON.md`
(access rules, cluster rules, report format), one notes file per angle
(`charm-<angle>.md`: techniques, past cases, misses), and `RUNS.md` (the run
log).

## Install (Claude Code)

Link the definitions and the skill from a clone, so `git pull` updates them:

```sh
git clone https://github.com/charmplusplus/charm-notes ~/software/charm-notes
mkdir -p ~/.claude/agents ~/.claude/skills
for f in ~/software/charm-notes/agents/definitions/charm-*.md; do
  ln -s "$f" ~/.claude/agents/
done
ln -s ~/software/charm-notes/skills/pr-angles ~/.claude/skills/pr-angles
```

The definitions look for the clone at `~/software/charm-notes`. With a clone
elsewhere, give its path in the prompt (the skill passes it to each agent).
The `model:` lines name the models the maintainers use; to change one, copy
the file into `~/.claude/agents/` instead of linking it. Cluster runs follow
`COMMON.md` and the profiles in `../machines/`; without access to those
clusters, run the skill with `static`.

## When to run

- First review of a PR that changes core-runtime code (src/ck-core,
  src/ck-ldb, src/conv-*, runtime src/util, reconverse src/): `/pr-angles <N>`
  launches all five angles. Not for test-only, doc-only or src/libs PRs.
- As the author, on your own branch before asking for review.
- Later rounds of the same PR: the verifier checks whether each earlier kept
  finding is fixed, and only the angles the new commits touch run again (see
  the skill, step 2).

The skill never posts on GitHub; a review or comment goes out only on the
user's word.

## RUNS.md

One line per run: date, PR, head sha reviewed, mode (static, live with job
ids, number of angles), and the findings kept, each named in a few words with
its issue or PR number once filed. Rejected findings may be noted with the
reason. Before reviewing a PR, a reviewer checks `RUNS.md`: if the set already
ran at an earlier head, rerun only on the delta since that head, or run one
independent angle for a second opinion, instead of the whole set. When a later
issue or CI failure shows a defect the set missed in a PR listed there, record
the miss in the owning angle's notes file (skill, step 7).
