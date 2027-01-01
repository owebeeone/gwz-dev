# GWZ: where the work stands

Kept up to date by the session that does the work; the newest state is at the top of each list. The plan is
[GwzPhase5Plan.md](GwzPhase5Plan.md), and the phases after it are in [GwzRestartPlan.md](GwzRestartPlan.md).

**Updated 2027-01-01.** Latest release: **1.1.0** (2026-12-26). Next: **1.2.0**, HTTPS through gwz's own connector.

## Now

| | Step | State |
|---|---|---|
| 1 | Settings file `~/.gwz.conf/config` for choices that can go two ways | Built, in test |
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

- **Two tests with a person**, one on the Mac (`attended.py cert`) and one on the Windows machine over remote desktop
  (`attended.py cert`, then `proxy`): a company certificate in the real system stores, and the real Windows machine proxy.
- The crates.io key is needed no more: all ten crates have a trusted publisher.
