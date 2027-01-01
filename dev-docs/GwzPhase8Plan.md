# GWZ phase 8: everyday commands without the `git` program

Status: **built and released as 1.5.0, 2027-01-02; the [review](history/GwzPhase8-Review.md) and its [second round](history/GwzPhase8-Review-2.md) said NO-GO, the findings are [corrected](history/GwzPhase8-RemPlan.md), and the [third round](history/GwzPhase8-Review-3.md) said GO.** What came out otherwise than planned is in section 6. Phase 8 itself was approved on 2026-12-24 with [GwzRestartPlan.md](GwzRestartPlan.md) (decision D6, lessons L49 to L51),
and the operator's order of 2027-01-01 is to go on without asking. The choices below are the session's. Each says why.

## 1. What it is for

gwz reaches remotes by itself since 1.2.0. Four places in `gwz-core` still start `git`:

| Place | When |
|---|---|
| `commit` (`src/git/gitbackend/repository.rs`) | Every commit |
| `tag_create`, `tag_delete` (`src/git/gitbackend/refs.rs`) | Every tag |
| `gwz log -- PATH` (`src/operation/commit_log/mod.rs`) | Once **for each commit shown**, and each starts again from the newest |

**What a user notices.** gwz commits, tags and shows the history of a path on a computer without Git. Where Git is installed, `gwz commit` over many repositories starts no program for most
of them, and `gwz log -- PATH` no longer gets slower with every commit it shows.

**What stays with `git`** (D6): hooks, signing, `commit -a`, and whatever else gwz cannot do exactly as Git does. Without Git, those are refused, and the message names the reason.

**Boundary.** May change: `gwz-git`, `gwz-core` (the four places, the reads, the settings), the fork of libgit2 and its two packages (one fault), `gwz-cli` and `gwz-py` (tests, documents, versions).
Out: `gwz-crates`, the network, merges, and `commit -a` without Git, which once recorded deletions that were none (L51).

## 2. What exists already

- `gwz-git` has commit and tag over libgit2, about 2,600 lines with a rule that says when Git is needed, and some 4,000 lines of tests, many of which do the same thing with real Git and compare. It comes from
  the time before the restart, was reviewed then, and runs in CI on three systems. Nothing that is released uses it.
- It also has reads (HEAD, tags, status, ancestors, remotes) that `gwz-core` has a second time.
- Its name is reserved on crates.io, which already trusts its `release.yml`; that file is still to be written.
- The fork of libgit2 has the fix for local fetches of things that are not commits (L49). The `git fetch` that stood in for it is gone since phase 4.

## 3. Design

**`gwz-git` starts no program.** Today it has a second route that runs `git` through a door that the caller gives. `gwz-core` already runs `git` for these, on the terminal, with Ctrl-C and limits, which
that door cannot do. So `gwz-git` either does the work or answers why it will not, and `gwz-core` then runs `git` as now. The second route, the door and the unused `commit -a` go.

**A or B, so a setting.** `git.commits` in `~/.gwz.conf/config`:

| Value | Meaning |
|---|---|
| `auto`, the default | gwz does it where the result is exactly Git's, else `git` does. This is the operator's decision of 2026-10-12 |
| `program` | Always `git`, as until 1.4 |

**When `git` is needed and not there**, the error says both: what in this repository needs Git (the hook `pre-commit`, signing, a filter), and that no `git` was found.

**`gwz log -- PATH`.** For plain paths gwz walks the history itself and leaves out what Git leaves out: a commit that is the same as a parent in these paths is not shown, and only that parent is followed.
For the special forms of Git (`:(exclude)`, `*`, and so on) it starts `git rev-list` **once** and reads its output as it comes. Both are compared with Git over made and real histories.

**A fault in the configuration, found in phase 6.** `[includeIf "gitdir:…"]` compares only the resolved name of a folder; Git also compares the name by which it was called. Mended in the fork, with Git's own cases as the test.

## 4. Steps

| Step | What | Lines, about |
|---|---|---:|
| 8.1 | `gwz-git`: no program, one answer "done" or "why not"; `release.yml` as `git2-rs` has | 200, and 400 fewer |
| 8.2 | `gwz-core` commits and tags through it; the setting; the message without Git | 300 |
| 8.3 | `gwz log -- PATH`: own walk for plain paths, else one `git rev-list` | 350 |
| 8.4 | The fork: `gitdir:` also by the name it was called with; new versions of its two packages | 60 |
| 8.5 | One set of reads: `gwz-core` uses those of `gwz-git` and loses its own, or `gwz-git` loses what nobody uses | 300 |
| 8.6 | Everything once without `git` on the path; three systems; speed; one review by one reviewer; release 1.5.0 | 150 |

8.1, 8.3 and 8.4 need nothing from each other. 8.2 comes after 8.1, and 8.5 after 8.2. No step may be over 500 lines by the restart plan; work stops at three times a step's number.

## 5. Done when

| | Test |
|---|---|
| D6 | With no `git` to be found: clone, fetch, pull, push, status, diff, commit, tag, branch, merge, `log` and `log -- PATH` all work. With a hook, signing or `commit -a` the command fails, names the reason and changes nothing |
| Same as Git | The comparisons with real Git in `gwz-git` pass on three systems: same commit, same tag, byte for byte, with names, dates, messages and encodings of every kind that is done without Git |
| L51 | `commit -a` always goes to Git |
| Setting | With `program`, every commit and tag goes to Git |
| `log -- PATH` | The same commits in the same order as `git log -- PATH` over histories with merges, equal dates, and ranges; 1,000 commits in the time of one start of Git, about |
| `gitdir:` | A condition with the link's name counts, and one with the resolved name still does |

## 6. What came out otherwise

- **`gwz log -- PATH` with Git's special forms starts `git rev-list` a few times**, not once: each asks for twice as many commits as the one before, so a thousand commits take five starts and not a thousand.
- **The name of a link counts for commits and tags only.** To use it everywhere, gwz's own working folder would have to be the link, and gwz refuses a workspace that is a link, on purpose.
  Remote settings such as a proxy or `insteadOf` under a `gitdir:` condition still need the resolved name. Recorded as open.
- **The reads (8.5):** `gwz-core` uses those of `gwz-git` and lost its own, 13 in all. `read_commit` has no user in gwz; it stays as the way to read back a commit that the crate has made.
- **A commit that Ctrl-C stopped** is told as "git commit was stopped", no longer "git was stopped".

Measured on a Mac after the corrections, median, against the released 1.3.0. The corrections of the review cost 6 ms of the commit:

| | 1.3.0 | New |
|---|---:|---:|
| `gwz commit`, 19 repositories and the root | 469 ms | 107 ms |
| `gwz tag`, 20 and the root | 251 ms | 49 ms |
| `gwz log -n 20 -- PATH`, 4,000 commits | 211 ms | 11 ms |
| `gwz log -n 1000 -- PATH`, 4,000 commits | 16,792 ms | 76 ms |
| `gwz --version` | 6.1 ms | 6.3 ms |
