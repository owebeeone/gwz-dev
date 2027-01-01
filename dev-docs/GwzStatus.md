# GWZ: where the work stands

Kept up to date by the session that does the work; the newest state is at the top of each list. The plan is
[GwzPhase5Plan.md](GwzPhase5Plan.md), and the phases after it are in [GwzRestartPlan.md](GwzRestartPlan.md).

**Updated 2027-01-01.** Latest release: **1.1.0** (2026-12-26). Next: **1.2.0**, HTTPS through gwz's own connector.

## Now

| | Step | State |
|---|---|---|
| 1 | Settings file `~/.gwz.conf/config` for choices that can go two ways | Built and reviewed. Tests pass on macOS, Linux and Windows, but for a fault of Windows itself on the test machine (below) |
| 2 | Crate names on crates.io, so that publishing needs no key | Done 2027-01-01 |
| 3 | Publish the crates and the fork of libgit2 (step 5.8) | Done 2027-01-01: ten crates at 0.2.0, `gwz-git2` 0.21.1, `gwz-libgit2-sys` 0.18.9+1.9.7 |
| 4 | Release 1.2.0 (step 5.9) | In progress: `gwz-core`, then `gwz-cli`, then `gwz-py` |
| 5 | Phases 6 to 8: two processes, Python client, commits and tags without `git` | After 4 |

## Decided by the operator, 2027-01-01

- Go on without asking, and release when it is needed.
- **A question that can go two ways becomes a setting, and both ways are built.** The settings are in a file in the
  home folder, in the format of Git's configuration. gwz writes the file if there is none. The safer way is built in.
- If a server refuses the Windows account and also takes a password: `https.refusedWindowsSession`, built in as `stop`.
- A user name without a password in an address: `https.nameWithoutPassword`, built in as 1.1.0 did on each system.
  The session that does the work chose this default.

## Waits for the operator

Nothing holds the work up.

- The crates.io key is needed no more: all ten crates have a trusted publisher. It can be deleted.

- **The E: drive of the Windows test machine is not to be trusted.** See "it is Windows" below. The data on it should be copied elsewhere, and the machine moved off the preview
  build of Windows, or the drive to NTFS. Whether to report it to Microsoft is the operator's choice.

## Open

Nothing that holds up the release.

## Done since the last look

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
