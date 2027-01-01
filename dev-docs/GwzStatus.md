# GWZ: where the work stands

Kept up to date by the session that does the work; the newest state is at the top of each list. The plan is
[GwzRestartPlan.md](GwzRestartPlan.md); each phase has a plan of its own.

**Updated 2027-01-02.** Latest release: **1.5.0** (2027-01-02), everyday commands without `git`: [GwzPhase8Plan.md](GwzPhase8Plan.md).
**With it the plan of 2026-12-24 is done, all nine phases, 0 to 8.** What could come next is under "Open".

## Now

| | Step | State |
|---|---|---|
| 1 | Release 1.2.0 | Done: `gwz-core` and `gwz` on crates.io, five programs on GitHub, `gwz` on PyPI with five wheels. The published Mac program and wheel were downloaded and tried: they clone and fetch over HTTPS, and a server that poses as another gets no password |
| 2 | Phase 6: `core.process = child`, for `gwz` and `gwz-py` | Done. A child costs 7 to 40 ms a command; without one, the speed is that of 1.2.0 |
| 3 | Phase 6: one review by two reviewers | **Accepted.** They said no twice and found 11 faults that held up the release, all only with `core.process = child`. All are mended, each with a test: [GwzPhase6-RemPlan.md](history/GwzPhase6-RemPlan.md) |
| 4 | Release 1.3.0 | Done: `gwz-core` and `gwz` on crates.io, five programs on GitHub, `gwz` on PyPI with five wheels. The published Mac program and wheel were tried in an empty home: they clone in both modes, and a server that poses as another gets no password |
| 5 | Phase 7: a Python client that keeps its connections and frees its memory | **Accepted.** The two reviewers said no twice, with one severe fault (the end of Python could cut a write to a working tree in half) and ten lesser ones that held up the release, then yes. All are mended, each with a test: [GwzPhase7-RemPlan.md](history/GwzPhase7-RemPlan.md), [GwzPhase7-RemPlan-2.md](history/GwzPhase7-RemPlan-2.md) |
| 6 | Release 1.4.0 | Done: `gwz-core` and `gwz` on crates.io, five programs on GitHub, `gwz` on PyPI with five wheels. GitHub's tests held it up, for a good reason: with Python 3.10 and 3.11 on Linux, a program that ended while a call still waited for a server ended as crashed. The cause was found and reproduced on the Raspberry Pi, where it came in 8 of 8 rounds and with the mended client in none. The published Mac program was tried in an empty home: it clones and fetches in both modes, and a server that poses as another gets no password |
| 7 | Phase 8: commits, tags and path history without `git` | **Accepted** in the third round. The reviewer said no twice and found eight faults that held up the release. The worst two: a commit at the same moment as another `git` command could undo that command's work, and a Ctrl-C during a commit could leave a lock that stops Git in that repository. All are mended, and all tests pass on macOS, Linux and Windows. On the Mac, against 1.3.0: a commit in 20 repositories takes 107 ms, not 469; a tag 49, not 251; `gwz log -n 1000 -- PATH` over 4,000 commits 0.08 s, not 17 s |
| 8 | Release 1.5.0 | Done: first the fork of `git2` and `libgit2` (0.21.2) and `gwz-git` 0.1.0, then `gwz-core`, `gwz` and `gwz-py` as before. Everything is on crates.io, GitHub (five programs) and PyPI (five wheels). The published Mac program and wheel were tried in an empty home with no `git` to be found: they clone and fetch in both modes, commit, tag and list, Git finds the result in order, and a server that poses as another gets no password |

## Decided by the operator, 2027-01-01

- Go on without asking, and release when it is needed.
- **A question that can go two ways becomes a setting, and both ways are built.** The settings are in a file in the
  home folder, in the format of Git's configuration. gwz writes the file if there is none. The safer way is built in.
- If a server refuses the Windows account and also takes a password: `https.refusedWindowsSession`, built in as `stop`.
- A user name without a password in an address: `https.nameWithoutPassword`, built in as 1.1.0 did on each system.
  The session that does the work chose this default.

- New settings of phase 6, chosen by the session: `core.process`, built in as `inside`, because it starts faster and is what 1.2.0 does;
  `core.cloneHosts`, built in as `sameHost`, the safer one.

## Waits for the operator

Nothing holds the work up.

- **The crates.io key is needed no more and can be deleted**, with the secret `CARGO_REGISTRY_TOKEN` of `gwz-crates`. All crates have a trusted publisher; `gwz-git` was published with its own.
  If a crate is ever added, its first publication needs a new key for a moment.

- **The E: drive of the Windows test machine is not to be trusted.** See "it is Windows" below. The data on it should be copied elsewhere, and the machine moved off the preview
  build of Windows, or the drive to NTFS. Whether to report it to Microsoft is the operator's choice.

## Open

Nothing that holds up the release.

- Found 2027-01-01, and so in every release that uses libgit2: a part of Git's configuration that counts only for a folder (`[includeIf "gitdir:…"]`) does not count in gwz if the
  folder is named through a symbolic link, or on Windows by its short name. Git compares with the name it was called by as well. What stands there, such as a proxy, is then not
  used, without a word. With the resolved name in the configuration it works. Mended with phase 8 for commits and tags; for the settings of remotes it stays open.

- Found 2027-01-02, seen with 1.1.0 and 1.4.0: `gwz merge` stops half way if a fast-forward moves a submodule's commit. Git leaves the submodule's own files where they were, so the repository
  counts as modified, and `gwz merge --continue` and `--abort` both refuse. Nothing is lost: `git submodule update` in that repository, then `gwz merge --continue`, completes it. It came with phase 8, whose fork has `libgit2` as a submodule.
- Found 2027-01-02, and so in every release: a Ctrl-C, or a closed terminal, at the wrong moment of a command that changes a repository's index, such as `gwz merge`, `gwz stash` or a switch of branches, can
  leave the file `index.lock`. Git then refuses to work there and names the file, which can be removed. 1.5.0 mends it for `gwz commit`, `gwz tag` and `gwz add`. What was made for them fits the others too.

- Found 2027-01-01 with the installed 1.1.0: `gwz commit` in a member stages the new lock in the root. If `gwz merge` of some members comes next, before the root is committed, it merges
  them and then stops with `MergeDrift`; `--continue` stops in the same way. `gwz merge --abort` brings all back. It should refuse before it changes anything.

## Done since the last look

- **A rare false crash report, in 1.2.0 on macOS and Linux, is mended.** A command that had done its work could end as `Abort trap: 6`, because it ended while the encryption for HTTPS
  was still getting ready on another thread. It happened once in some thousands of test runs, and in none of 3,000 real fetches.
- The two tests that needed a person ran without one, on GitHub's machines: a company certificate in the real stores of macOS and
  Windows, and the real proxy setting of a Windows machine. All pass. They run again with every push to `gwz-crates`.
- **The tests of the core that failed now and then on Windows: it is Windows.** For a few milliseconds at a time, when its E: drive is busy, the test machine opens the whole disk
  volume when a program opens a file. It happens to any program: a small one that shares nothing with gwz was hit at the same moments as the tests. The drive is ReFS and the
  Windows a preview build (10.0.26300). `main` had these failures before phase 5, and GitHub's Windows machines, with NTFS, pass all tests.
  In the last whole run there 18 of 2,345 failed; the same 18 passed in each of 6 runs by themselves.
- **A test that once failed on Linux showed a real fault, now mended.** Two backends of `gwz-core` in one program could take the terminal from each other while they committed, and
  one commit was given up. `gwz` and the Python package lend one terminal to all and never had it.
- **The speed on Windows was worse than 1.1.0 and is not any more.** A command on HTTPS took 50 to 90 ms longer. Five causes were found and mended; the plan has the list.
- Speed against 1.1.0, repositories on GitHub over HTTPS with nothing new, median of 15 runs, in milliseconds. 1.1.0 was run beside the new build each time:

| Command | Mac, 1.1.0 | Mac, new | Windows, 1.1.0 | Windows, new | Raspberry Pi, 1.1.0 | Raspberry Pi, new |
|---|---:|---:|---:|---:|---:|---:|
| `gwz fetch`, 1 repository | 306 | 263 | 259 | 268 | 255 | 277 |
| `gwz fetch`, 16 | 365 | 291 | 313 | 316 | 290 | 305 |
| `gwz fetch`, 32 | 410 | 335 | 374 | 354 | 361 | 351 |
| `gwz pull`, 32 | 921 | 697 | 1,321 | 1,297 | 1,208 | 967 |

  The plan allows 5 % or 20 ms more, whichever is larger, and 0.1 s on the Pi.
