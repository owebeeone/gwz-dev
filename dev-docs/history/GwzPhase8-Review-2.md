# GWZ phase 8: adversarial review, round 2

| Member | HEAD reviewed |
|---|---|
| gwz-git | 3eecd3a |
| gwz-core | 935f6ba1 |
| gwz-cli | 22c1502 |
| gwz-py | d2f85f1 |
| git2-rs | 7fc6eab |
| libgit2 | 48aba9732 |
| gwz-crates | 9cb81a0 |
| root | c24a9a1cc |

## Verdict: NO-GO

Eleven of the twelve findings are closed. R6 is closed except on a Mac without Git. Two P2 and two P3 are open. All have small corrections, and none is architectural.

**How it was tested.** macOS, my own debug build of this tree, throw-away repositories and homes, no network. My experiments of round 1 ran again, with Git 2.52.0 on a twin.
**Windows and Linux were not run.** Nothing was changed in the lane. The full test suites were not run.

## Closure of R1 to R12

| Finding | State | What I ran |
|---|---|---|
| R1 lost update | **Closed.** A new fault in the correction: N1. A small rest: N3 | `git commit -a` and `git switch` just before the lock: the commit then has the new index and the new branch, or "nothing to commit". The same two while the lock is held: Git refuses them. `git symbolic-ref` and `git update-ref` just before `HEAD.lock`: gwz refuses, HEAD stays. A `HEAD.lock` that is there: refused |
| R2 links in `~` and `./` | **Closed.** Two rare forms are left: N4 | Identity, hook, signature, by both names, and a linked worktree: all as Git. 47 more cases, all but the three of N4 as Git, with names that hold `[` `]`, no case, a home with a final `/`, and the XDG file |
| R3 names in `packed-refs` | **Closed** | Both directions, also two levels apart, packed, annotated, and a first branch without reflogs |
| R4 `:(optional)` | **Closed** | Relative, absolute, and in `include.path` |
| R5 empty variables | **Closed** | `XDG_CONFIG_HOME` and `GIT_CONFIG_GLOBAL` empty |
| R6 nothing has changed | **Closed if no `git` is on the path; open on a Mac without Git: N2** | Commit and tag with two members, the second one needs Git |
| R7 `git replace` | **Closed** | The same five commits as Git |
| R8 only signed-off-by | **Closed** | One line, and one between blank lines; kept with `verbatim` |
| R9 scissors with `commit.verbose` | **Closed** | `true`, `1`, and with `verbatim` |
| R10 `/dev/null` for hooks | **Closed** | Commits without `git` |
| R11 no automatic `git gc` | **Closed** by telling it in two documents with the command | Read |
| R12 no current folder | **Closed** | The C program: 0 from a deleted folder |

**The `Oid` hash** (`git2-rs/src/oid.rs`) is right. Equal ids now give equal hashes: both look at the bytes of the format and at no more. By reading; another 840 comparisons of `log -- PATH` with Git showed no difference, but on macOS, where the fault was not seen.

## New findings

### N1 (P2). Ctrl-C during a commit leaves `index.lock`, and then no command of Git can change that repository's index

- **Where:** `gwz-git/src/native_commit/index_lock.rs:20-26` (only `Drop` takes the lock away), `gwz-cli/src/interrupt.rs:72` (if nobody waits for the signal, the process ends at once, and no `Drop` runs). The commit does not say that it is at work.
- **Rule:** a commit that is stopped leaves the repository usable, as with Git. Git takes its lock files away when it ends by INT, TERM, HUP, QUIT or PIPE.
- **Reproduced, without any help** (`r2b.py`): 40 commits in a repository with 40,000 entries, a Ctrl-C at moments spread over the 80 ms that one takes:

  ```
  of 40 commits with a Ctrl-C at a spread moment 3 left index.lock
  git commit -> fatal: Unable to create '.git/index.lock': File exists.
  ```

- **Reproduced at a chosen moment** (`r2a.py`, `r2g.py`):

  | Ended by TERM while it creates | Git leaves | gwz leaves |
  |---|---|---|
  | `HEAD.lock` | nothing | `index.lock` |
  | `refs/heads/main.lock` | nothing | `index.lock`, `HEAD.lock` |

  HUP, as when a terminal is closed, does the same as TERM.
- **Impact:** every later `git add`, `git commit` and `git switch` there fails until somebody removes a file by hand. Without `git`, gwz says only "git commit needs the program git, which was not found: of the state of the index: index.lock", which is misleading.
  With many repositories the lock is taken twice in each, first to ask and then to commit, so the time in which this can happen is not short.
- **Base:** not present. `git` was the one that held the lock. In round 1's tree gwz took no `index.lock`. Its reference locks could be left behind, for a much shorter time.
- **Correction:**
  1. Let the work be one that the signal waits for: register with `Cancel` (`on_cancel`) for the time of `needs_git`, commit and tag, as is done for a program. gwz then ends after the repository that it is in, and reports.
  2. For TERM and HUP, take the files away in a handler, or end in the same orderly way.
  3. Only asking (`needs_git`) needs no lock file. It can look whether one is there.
  4. If a lock is there and there is no `git`, name the file and say that another command, or one that crashed, holds it.
- **Test:** hold the commit while the lock is taken, send INT and, separately, TERM: no `*.lock` is left, and `git commit` works. One without `git` for the message.
- **Architectural:** no.

### N2 (P2). On a Mac without Git, gwz takes the placeholder `/usr/bin/git` for Git: some repositories are changed and the reason is not named

- **Where:** `gwz-core/src/git/programs.rs:78-83`. Any file called `git` on the path is taken for a Git that works.
- **Rule:** the D6 row of the plan, and `gwz-cli/docs/Releases.md`: "Without Git the command fails, the error names the reason, and nothing has changed in any repository".
- **Root cause:** macOS has `/usr/bin/git` always. Without the developer tools it is only a placeholder that prints an error and ends with 1. So on a Mac "no Git" nearly never means "no file called `git`".
- **Reproduced** (`r2e.py`) with the real `/usr/bin/git`, which I let fail with `DEVELOPER_DIR=/nonexistent`. This Mac has the tools, so I did not see one without them. Members `m` and `n`; `n` has a hook and wants signed tags:

  ```
  gwz commit -m x   -> git commit failed: xcrun: error: missing DEVELOPER_DIR path: /nonexistent
                       Already committed: m. The workspace lock was not updated; ...
  gwz tag v1 -m z   -> git tag failed: xcrun: error: ...
                       Already tagged: m.
  ```

  A file `git` that may not be executed does the same ("Permission denied", `m` is committed).
- **Impact:** the promise of this release fails on the system where most people without Git will meet it. The user reads about developer tools and not about a hook, and has half a commit. The workspace lock is behind.
- **Base:** there every commit needed Git, so the first repository failed and nothing was changed.
- **Correction:** start `git --version` once for each command when something needs Git, and take only success for "there". It is asked only when a repository needs Git, and Git is started then anyway. When it fails, give the usual error with the reason, and what `git` said. On macOS one can ask `xcode-select -p` only for `/usr/bin/git`, if the start costs too much.
- **Test:** two members, a `git` on the path that ends with 1, and one that may not be executed: nothing changes, and the reason is named.
- **Architectural:** no.

### N3 (P3). A merge that is started just before the lock is committed as a plain commit

- **Where:** `gwz-git/src/native_commit/plan.rs:314-315`. `in_progress` is asked before the lock is taken.
- **Reproduced** with the shim (`r2e.py`): `git merge --no-commit --no-ff o` runs between the two lines. gwz commits the merged files with **one** parent and leaves `MERGE_HEAD`. A later `git commit` would record the merge.
- **How likely:** very seldom. A whole merge has to fit between two neighbouring lines. Git has a like gap: at the same place it committed without the merge and removed `MERGE_HEAD`. So this is no worse than Git, but the lock is there and can close it.
- **Correction:** exchange the two lines. **Test:** that sequence. **Base:** Git's own gap. **Architectural:** no.

### N4 (P3). Two forms of `gitdir:` are still read otherwise than by Git

- **Where:** `gwz-git/src/native_commit/plan.rs:143-146` lets them pass; `libgit2/src/libgit2/config_file.c:670-672`.
- **Reproduced** (`t5.py` i20, `t5b.py` k4 and k14): `gitdir:` and `gitdir/i:` with nothing behind count everywhere in Git and nowhere in gwz. `gitdir:~//ws/` counts nowhere in Git and counts in gwz, since joining drops the second slash.
- **Impact:** another identity, hook or signature, as in R2, but only with what looks like a typing mistake. The empty form was already so in round 1. I saw it then and failed to report it.
- **Correction:** let an empty condition, and one that has `//` after `~`, be Git's. **Test:** the three. **Base:** not present. **Architectural:** no.

## Answers to the three questions

- **Can a lock be left behind?** Yes, by a signal: N1. Not otherwise. Every refusal and failure that I caused removed `index.lock` and `HEAD.lock`, also before `git` was started.
- **Can the command refuse what it did before?** Only where Git refuses too: an `index.lock`, a `HEAD.lock`, a conflicting name. Repositories with nothing to commit are not asked. A commit is now also refused at once, before the first repository, if a later one needs Git and there is none; that is intended.
- **Can `check_program` give another answer than the commit that follows?** Yes, if `git` is there and does not work: N2. Else it asks the same plan with the same message and the same environment. What changes in between (another command, a new lock) can differ, and then the error names what was done.

## Noted, not counted

- If another command commits while gwz fails in the same repository, the error says "Already committed: m" though gwz made no commit there (`handle_commit.rs`, `CommitsDone::commit` compares HEAD only). It was so before this phase.
- In round 1, I wrote that Git holds `index.lock` until HEAD is written. For a plain commit it had let it go by then. It is safe because it reads HEAD first and compares it. Holding the lock longer, as gwz does now, is safe too.
- The times in `Releases.md` were taken before each repository was asked first. I did not measure again.

## Checked and found correct

- All comparisons of round 1 again: commits, messages, identities, time zones, index forms, tags, deleting tags, states in progress, settings of signing. No new difference.
- `git.commits = program` still sends everything to `git`.
- `name_is_free`: names with a common beginning (`v1`, `v1.0`) do not conflict.
- A commit without an index file, and a message of blanks with `verbatim` (left to Git).
- The two functions in libgit2, by reading: every buffer is freed on each way out, the literal part is compared before the pattern goes past it, a home that is not there makes the condition false, and a relative name without a current folder leaves the called name unknown.
- `has_replacements`: with replaced objects and no `git`, the error says that Git was needed.
