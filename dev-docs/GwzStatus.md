# GWZ: where the work stands

Kept up to date by the session that does the work; the newest state is at the top of each list. The plan is
[GwzRestartPlan.md](GwzRestartPlan.md); each phase has a plan of its own.

**Updated 2027-01-01.** Latest release: **1.3.0** (2027-01-01), the core in a process of its own if the user wants it. Next: **1.4.0**, a
Python client that lives long: [GwzPhase7Plan.md](GwzPhase7Plan.md).

## Now

| | Step | State |
|---|---|---|
| 1 | Release 1.2.0 | Done: `gwz-core` and `gwz` on crates.io, five programs on GitHub, `gwz` on PyPI with five wheels. The published Mac program and wheel were downloaded and tried: they clone and fetch over HTTPS, and a server that poses as another gets no password |
| 2 | Phase 6: `core.process = child`, for `gwz` and `gwz-py` | Done. A child costs 7 to 40 ms a command; without one, the speed is that of 1.2.0 |
| 3 | Phase 6: one review by two reviewers | **Accepted.** They said no twice and found 11 faults that held up the release, all only with `core.process = child`. All are mended, each with a test: [GwzPhase6-RemPlan.md](history/GwzPhase6-RemPlan.md) |
| 4 | Release 1.3.0 | `gwz-core` and `gwz` are on crates.io, and the five programs of `gwz` on GitHub. The published Mac program was installed in an empty home and tried: it clones in both modes, and a server that poses as another gets no password. `gwz-py`: GitHub builds the wheels |
| 5 | Phase 7: a Python client that keeps its connections and frees its memory | **Accepted.** The two reviewers said no twice, with one severe fault (the end of Python could cut a write to a working tree in half) and ten lesser ones that held up the release, then yes. All are mended, each with a test: [GwzPhase7-RemPlan.md](GwzPhase7-RemPlan.md), [GwzPhase7-RemPlan-2.md](GwzPhase7-RemPlan-2.md). Next: release 1.4.0 |
| 6 | Phase 8: commits, tags and path history without `git` | Being built: [GwzPhase8Plan.md](GwzPhase8Plan.md). `gwz-git` starts no program any more, and the libgit2 fork goes by the name of a folder that the user called it by (the fault with `gitdir:` below). `gwz log -- PATH` is being compared with Git over thousands of random histories |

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

- **The crates.io key is needed no more and can be deleted**, with the secret `CARGO_REGISTRY_TOKEN` of `gwz-crates`. All eleven crates have a trusted publisher.
  If a crate is ever added, its first publication needs a new key for a moment.

- **The E: drive of the Windows test machine is not to be trusted.** See "it is Windows" below. The data on it should be copied elsewhere, and the machine moved off the preview
  build of Windows, or the drive to NTFS. Whether to report it to Microsoft is the operator's choice.

## Open

Nothing that holds up the release.

- Found 2027-01-01, and so in every release that uses libgit2: a part of Git's configuration that counts only for a folder (`[includeIf "gitdir:…"]`) does not count in gwz if the
  folder is named through a symbolic link, or on Windows by its short name. Git compares with the name it was called by as well. What stands there, such as a proxy, is then not
  used, without a word. With the resolved name in the configuration it works. To be mended with phase 8, which changes the libgit2 fork anyway.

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
