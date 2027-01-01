# GWZ: where the work stands

Kept up to date by the session that does the work; the newest state is at the top of each list. The plan is
[GwzPhase5Plan.md](GwzPhase5Plan.md), and the phases after it are in [GwzRestartPlan.md](GwzRestartPlan.md).

**Updated 2027-01-01.** Latest release: **1.1.0** (2026-12-26). Next: **1.2.0**, HTTPS through gwz's own connector.

## Now

| | Step | State |
|---|---|---|
| 1 | Settings file `~/.gwz.conf/config` for choices that can go two ways | Built and reviewed. Tests pass on macOS and Linux. On Windows the program and the tests against real servers pass; 7 of 2,344 tests of the core failed there, being looked at |
| 2 | Crate names on crates.io, so that publishing needs no key | Done 2027-01-01 |
| 3 | Publish the crates and the fork of libgit2 (step 5.8) | After 1 |
| 4 | Measure against 1.1.0, release notes, release 1.2.0 (step 5.9) | After 3 |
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

## Open

- **Tests of the core that fail now and then.** On the Windows test machine a few of about 2,340 fail in most runs, others each time; `main` had
  that before phase 5, and GitHub's Windows machine passes them. On Linux one test failed once because its `git` was told to stop, though nobody had
  asked for it. Both are being repeated with their whole output kept.

## Done since the last look

- The two tests that needed a person ran without one, on GitHub's machines: a company certificate in the real stores of macOS and
  Windows, and the real proxy setting of a Windows machine. All pass. They run again with every push to `gwz-crates`.
- Speed against 1.1.0, repositories on GitHub over HTTPS with nothing new, median of 15 runs, in milliseconds:

| Command | Mac, 1.1.0 | Mac, new | Raspberry Pi, 1.1.0 | Raspberry Pi, new |
|---|---:|---:|---:|---:|
| `gwz fetch`, 1 repository | 309 | 286 | 252 | 305 |
| `gwz fetch`, 16 | 364 | 346 | 301 | 342 |
| `gwz fetch`, 32 | 420 | 389 | 604 | 410 |
| `gwz pull`, 32 | 931 | 791 | 1,990 | 1,138 |

  The plan allows the Pi 0.1 s more, to be said in the release notes. There 1.1.0 failed in two runs with many repositories
  (`SSL error: unknown error` in the one whose message was kept); the new build in none.
- 1.1.0 crashed on 11 of 22 odd redirects; the new build tells all 22 as an error.
