# GWZ phase 8: adversarial review, round 3

| Member | HEAD reviewed |
|---|---|
| gwz-git | c8d0cdf |
| gwz-core | fc5741f1 |
| gwz-cli | 50dfe34 |
| gwz-py | 1b37b5f |
| git2-rs | 7fc6eab |
| libgit2 | 48aba9732 |
| gwz-crates | 9cb81a0 |
| root | a474041fb |

## Verdict: GO

N1 to N4 and the rest of R6 are closed. No P0, P1 or P2 is open. Two P3 are new. Both have small corrections, and none is architectural.

**How it was tested.** macOS, my own debug build of this tree, throw-away repositories and homes, no network.
**Windows and Linux were not run.** The full test suites were not run. I changed nothing in the lane.
At the end the HEADs were the same. By then the lane had changes that are not committed: two test files of gwz-git, `Releases.md` and `GwzPhase8Plan.md` (times measured again). They hold no product code and are not part of this verdict.

## Closure

| Finding | State | What I ran |
|---|---|---|
| N1 a signal leaves lock files | **Closed** for commits and tags that gwz makes itself | See the next table |
| N2 the placeholder `/usr/bin/git` | **Closed** | `r3e.py`, `r3j.py`: the real placeholder, made to fail with `DEVELOPER_DIR=/nonexistent`. Two members, with a hook, `commit -a`, `tag -s`, a signed tag by setting, and `git.commits = program`. Nothing changed in any repository. The error names the reason and what `git` said |
| R6 nothing has changed | **Closed** | The same, and a `git` that ends with 1, one that may not be executed, and none |
| N3 a merge just before the lock | **Closed** | `r3e.py`: the commit has both parents. In the same place Git itself still loses the merge |
| N4 `gitdir:`, `gitdir/i:`, `gitdir:~//` | **Closed** | `t5.py` i20, `t5b.py` k4 and k14, and the other cases of both: as Git |

N1 in detail. "Left" counts `index.lock`, `HEAD.lock`, and locks of branches and tags.

| Experiment | Signals | Result |
|---|---|---|
| Stopped while it creates `HEAD.lock`, and `main.lock` (`r3b.py`) | INT, TERM, HUP, QUIT, and six pairs or triples | 20 runs. The commit was finished, none left, `git commit` works after it, and gwz died of the signal |
| No help, 20,000 entries, sent while `index.lock` was there (`r3d.py`) | The four, and INT INT, TERM TERM, TERM INT, INT TERM | 120 runs, 120 with the lock held, none left. All died of a signal that was sent |
| The same under a real `nohup` (`r3o.py`) | HUP alone, and with TERM, INT, QUIT | 24 runs, none left. HUP alone: the commit is made and gwz ends with 0. The other signal still ends it |
| Started with INT ignored, or INT and QUIT (`r3b.py`) | INT; INT INT TERM | INT stays ignored, TERM works |
| Two members and the root (`r3b.py`) | In the first, the second and the root | That repository is finished, and no later one is begun. After one INT the error names the commits made |
| A tag in two members (`r3g.py`) | The four, and INT INT | None left. The second member has no tag |
| At any moment of `gwz commit` and `gwz tag` (`r3m.py`) | One or two at random | 360 runs, 191 ended by a signal. No lock, no hang, no wrong exit status |

## Answers to the questions about the new code

- **Can gwz hang, or outlive a signal that used to end it?** No hang found. The handler takes the mutex only to end the process. The work never takes it twice, and it calls nothing that waits for the handler. gwz outlives a signal by the rest of one repository. That was under half a second with 20,000 new entries. With 400,000 new entries it was 8 s, in a debug build and with every tree new (`r3k.py`).
  While a hook or `git` runs, TERM, HUP and QUIT end gwz at once, as in 1.1.0.
  By reading: if a file system does not answer during the work, only `kill -9` helps. A process in that state mostly does not react to the others either.
- **Can a signal be lost?** In theory, yes: N5.
- **Is there a race between the handler, the mutex and the cancel?** No. The work registers with the cancel first and looks at it after that, so a Ctrl-C is either heard by the operation, or no work begins. If the handler has the mutex, the process ends before the work can.
- **Is the unsafe block right?** Yes. Without a new action, `sigaction` only writes the present one. It is read only after success. Comparing `sa_sigaction` with `SIG_IGN` is right for both kinds of handler, as they share the field.
- **Does a child inherit anything new?** No. A hook and a `gwz forall` command had the same ignored and blocked signals under this build and under 1.1.0, in three settings (`r3i.py`).
- **Does asking write a lock?** No.

## New findings

### N5 (P3). A signal that comes as a repository is finished can be lost

- **Where:** `gwz-cli/src/interrupt.rs:267-269` with `:284-290`.
- **Rule:** the module's own text: what ends gwz by a signal is put off until the work is done, and then ends it.
- **Root cause:** the handler first looks at `ends` and then stores the number in `came`. The end of the work first sets `ends` and then reads `came`. If the handler runs on another thread, both can miss each other: the handler saw `false`, and the main thread read 0.
- **Reproduced in a copy of these lines, not in gwz** (`lost/src/main.rs`, the signal sent to a second thread):

  ```
  as in gwz:    154 of 2000000 signals neither ended the process nor were seen at the end of the work
  number first:   0 of 2000000
  ```

  gwz has two threads during a commit, and the other one does not block these signals. macOS gives a signal nearly always to the main thread, and then nothing is lost. In a test program whose main thread worked on files, the other thread got 2 of some 20,000 (`who.c`). So in gwz this is extremely rare. Linux prefers the main thread in the same way (by knowledge of the system, not run).
- **Impact:** gwz does not end by that one signal. If another repository follows, it ends there, as `came` is still set. Otherwise it goes on to its normal end. No lock is left, and nothing is damaged.
- **Correction:** register `register_usize` before `register_conditional_default`. Then one of the two always sees the other. It also covers the case that the second registration fails.
- **Test:** the order of the two lines, or the small program with a second thread. **Base:** not present. **Architectural:** no.

### N6 (P3). A locked repository is not always named before the first commit, as the documents promise

- **Where:** `gwz-core/src/git/gitbackend/commits.rs:52` and `:162`, `gwz-git/src/native_commit/plan.rs:347-350`. The lock is looked at only if gwz makes the commit itself. What needs Git is known before that.
- **Rule:** `gwz-cli/docs/Releases.md:22`: "If another command has locked a repository, gwz says so before it commits in the first one". `gwz-cli/docs/commands/commit.md:33-34` says the same, and that none has changed.
- **Reproduced** (`r3j.py`), members `m` and `n`, `n/.git/index.lock` is there:

  | Case | `m` |
  |---|---|
  | Both are for gwz; also if the root is the locked one | not committed, as promised |
  | `n` has a hook | **committed** |
  | `gwz commit -a` | **committed** |
  | `git.commits = program` | **committed** |

  ```
  git commit failed: fatal: Unable to create '/n/.git/index.lock': File exists. ...
  Already committed: m. The workspace lock was not updated; run `gwz capture` ...
  ```

  With `-a` and the root locked, both members are committed, and the error does not name the file ("the index is locked; ...").
- **Impact:** half of the commits, and a document that says it cannot happen. It is less than R6 was: it needs a lock of another command, the error says what was done, and the same command finishes the rest afterwards.
- **Base:** until 1.4.0 Git made every commit, so it was always so (by reading, not run). Only the promise is new.
- **Correction:** look for the lock in `check_program` for every commit, also one for Git. Or say in both documents that it holds for commits that gwz makes itself.
- **Test:** the three cases. **Architectural:** no.

## The `index.lock` that `gwz add` and `gwz merge` can leave

I think it is right to leave it out of this release. It is older than this phase, and the time in which it can happen is short: none was left in the 191 runs of `r3m.py` that a signal ended. Git names the file, and gwz now does too.

But the record is not complete: **`gwz commit` has it as well.** After the members, it stages `gwz.conf` in the root through libgit2 (`gwz-core/src/workspace_ops/handle_commit.rs:308` and `:319`), outside the guard. Stopped just after that `index.lock` was made, INT and TERM left it in the root (`r3g.py`), and the next `gwz commit` failed at once and named it. gwz 1.1.0 does the same.
Please name `gwz commit` in that finding, as it is the most used of the three, and say it in `commit.md`, where the other moments of a Ctrl-C are described. The guard of N1 fits there too.

## Noted, not counted

- **A correction of my round 2.** I wrote that `r2b.py` used a repository with 40,000 entries. The index was never filled: a helper failed in the throw-away home, and I did not notice. It had three entries. So 3 of 40 Ctrl-C's left a lock in an ordinary small repository. N1 was worse than I said, not better. This round's `r3d.py` checks that the lock is there when the signal is sent.
- A signal between the members and the root can leave `gwz.conf` in the state "hand edits detected". It happened in 21 of 191 ended runs. `commit.md` describes it, with the repair, which worked each time. It is older than this phase.
- After a Ctrl-C in the last member, a marker stays staged in the root without its commit. The next `gwz commit` takes it along, and `gwz log` was right. `commit.md` says "so a marker is never left pending". That is meant for a selection without the root.
- The difference that round 1 could not explain (the order in `gwz log A...B -- PATH`) came again once in 840 comparisons. The commits have equal dates and the two ends no common ancestor. Git itself gives the other order if the two ends are exchanged. 1.1.0 gives the same as this build. No fault of this phase.
- In `gwz-cli/tests/interrupt/unix.rs:142` the new test stands between another test and its comment.

## Checked and found correct

- All earlier experiments on commits, messages, identities, `includeIf`, index forms, tags, packed references, settings, linked worktrees and file modes again. No new difference from Git.
- The races of round 2 again (`git commit -a`, `git switch`, `symbolic-ref`, `update-ref`): no lost update.
- 840 comparisons of `log -- PATH` with Git: no other difference than the one above.
- gwz dies of the signal it got, so a script sees 128 and the number. Git's check of the repositories found nothing after the 360 runs.
- A Ctrl-C in the last repository: the whole answer is printed, then gwz dies of SIGINT.
- A Ctrl-C while a hook runs: as before, the hook is ended too, after a second.
- `git --version` is asked only if a repository needs Git. An ordinary commit works with the placeholder.
- The message for a lock names the file and does not ask for Git. It comes for the root too.
- What the plan says stays (a Python program that is killed, a closed window on Windows, `kill -9`, a crash) is told truthfully.
- By reading: a panic in the work still gives back the mutex and the signals. On Windows a second Ctrl-C waits for the work too.
