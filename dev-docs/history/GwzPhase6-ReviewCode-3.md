# PHASE 6, THE CORE IN A PROCESS OF ITS OWN — CODE-AXIS REVIEW, ROUND 3

**Review object:** remediation round 2 of phase 6:
- gwz-core `f7c381690f3c1a872864cb2d76d3885aecdf6c9e`
- gwz-cli `1720b97188b2b7b332bd31d9bf28a064b3e9b096`
- gwz-crates `fdb22f293517ef6b505ae6b06415aac43f4ddc57` and gwz-py `db6c18955868ff78c27517702aa8b764d34308f6`, both unchanged
- root `bfe6001e70b32027d8a8365657a07f37db39fdfc`, with the round 2 section of `dev-docs/GwzPhase6-RemPlan.md`

**Baseline:** gwz-core `c3d923c7`, gwz-cli `3af366f0`, root `b74a42ed`.
**Date:** 2027-01-01
**Axis:** Code. Independent, adversarial, read-only. In scope: the rest of P2-5, P3-7, and this diff only.

**Verdict: GO.** P2-5 and P3-7 are closed. The diff brings in one new P3, which does not block: P3-8, a second clone of an address that is already in the workspace.

---

## 0. Evidence base

**Revisions.**
- All five commits were the same at the start and at the end.
- The lane was clean when I copied it. At the end, gwz-cli had uncommitted edits in `docs/Releases.md`, `docs/Settings.md`, `src/interrupt.rs` and `src/lib.rs`, and the root had one in `GwzPhase6-RemPlan.md`. They are not mine, I did not read them, and **this verdict does not cover them**.
- I compared my copies of gwz-core and gwz-cli with the named commits. Tracked files are equal, apart from the tests that I added to one gwz-core test file.

**Read:** the whole diff of gwz-core and gwz-cli, and the remediation plan.

**Run**, in a copy on macOS, with a throwaway home and loopback servers only:

| Run | Result |
|---|---|
| gwz-core `--lib remote_method`, with my added tests | 20 passed |
| gwz-cli `--test network_failures` | 34 passed |
| Reproductions 1 and 2 of P2-5 | closed: see section 1 |
| 25 shapes of Git settings × 5 commands, `inside` and `child`, against a proxy that works | the same in all 125 pairs |
| The 50 parity cases of round 1, ignoring the order inside lists | 50 the same |
| A member whose address changes upstream; a second clone of an address that is here | the first is the same in both modes; the second is P3-8 |
| The previous revision, built again, on the second clone | shows that this diff brought P3-8 in |

**Not run:** Linux, Windows, gwz-py, the full suites, and SSH against a real server.

## Problem, requirement provenance, and scope

The change answers the open part of P2-5, P3-7, and one finding of the other axis. It stays in `admission.rs`, its tests, one test of gwz-cli, and documents. It is proportionate and needs nothing new.

## 1. Findings

### Closure of the prior findings

| Finding | Evidence on the corrected code | State |
|---|---|---|
| P2-5, reproduction 1 | With plain settings, an unknown key and an unknown proxy for a new repository are both refused. Before, both were passed on without the key or the proxy. With `--remote-identity` they are still refused | **Closed** |
| P2-5, reproduction 2 | One `path`, two `path` lines, and an `includeIf` in an included file: in a child all three now fail at the proxy, as inside, with 0 direct requests. Before, the last two made 2 direct requests each | **Closed** |
| P3-7, the number in the record | The record says 4,096, as the constant does | **Closed** |

P2-1 to P2-4 and P3-1 to P3-6 were closed in round 2. This diff does not touch the wire.

### Is an honest core now refused?

I found no such refusal. Each shape was run with `materialize`, `repo clone`, `clone` of a workspace, `pull`, and `init` with sources. A working proxy showed which way the requests went. `pull` registers a new member but does not clone it, so that command mostly tests remotes that are here.

The shapes were:
- **Plain:** no setting, and a proxy for everything.
- **Paths of an `includeIf`:** one, two, `~/`, absolute, quoted with a space, and upwards with `../`.
- **Nesting:** conditional in plain, plain in conditional, and conditional in conditional.
- **Other places:** the XDG file, and a `.gitconfig` that is a symbolic link.
- **Other conditions:** `onbranch`, and `gitdir/i` in capitals.
- **Precedence:** a later line that wins, a conditional file that wins, an empty proxy that clears one, and a proxy for one URL against a general one.
- **Mixed:** a proxy and a redirect rule from two files, a proxy for one remote name, and a key for one remote name.
- **Faults:** an included file with a mistake, and one that is missing.
- **A template folder** with a `config`.

### New finding

### [P3-8] A second clone of an address that is already here gets the first repository's settings, not its own

**Location:** `gwz-core/src/workspace_ops/remote_method/admission.rs`, `Admission::choice`, where new choices are looked up only if `found.is_empty()`, and the first arm of `meant`, `if here && …`.

**Invariant:** a child does what one process does. If it cannot, it says so. `Settings.md`: "If the two do not find the same for a repository that is new, the command fails."

**Sequence:**
1. A command that clones asks for an address that is also a remote of a repository in the workspace.
2. The client then takes only that repository's settings. If they give one choice, it uses that choice and does not look at what the core says.
3. If the core is cloning a second, new repository with other settings, the difference is dropped without a word.

**Reproduction**, the built `gwz repo clone URL second --member-id …` in a workspace that has `URL` as member `a`:

| Settings | `inside` | `child`, `c3d923c7` | `child`, now |
|---|---|---|---|
| An `includeIf` gives a proxy to the folder of `second` only | 0, through the proxy | 0, through the proxy | **0, 2 direct requests** |
| `a` has a proxy in its own `.git/config` that does not answer | 0, direct | 0, direct | **1, `RemoteUnreachable`** |

By reading, the same holds for a key given by remote name, if the two repositories call the remote by different names.

**Impact:** the second repository is reached with the first one's proxy, key and redirect rule, or without its own.

**Why this is P3 and not P2, although it can be silent:**
- It needs the same address twice in one workspace, *and* settings that differ by folder inside the workspace, by remote name, or in the first repository itself.
- The client does nothing that the user's settings do not already have it do for this address. Every fetch of the first repository reaches the same server in the same way.
- The remediation plan records it as a choice: "also for a new repository at the same address". `Settings.md` does not say it.

**Correction:** let the first arm of `meant` hold only for commands that do not clone. In a command that clones, what the core says then has to match what was found for the address, or it is refused. This keeps the other axis's correction, because a core still cannot go without a key, a proxy or a redirect rule. Both rows above then fail with a clear message. If the present behaviour stays, one sentence in `Settings.md` is enough.

**Closure test:** the first row must send no direct request in a child. `a_remote_keeps_what_its_own_repository_says` must still show that nothing is sent with weaker settings; its rows for commands that clone would expect a refusal.

**Architectural:** no. It is one condition.

## 2. Invariant analysis

Attacks on the diff that failed:

- **Files that include each other.** The search keeps a list of files that it has seen and stops at 100, so it ends.
- **Relative paths.** Each file is opened by itself, and its paths are resolved against its own folder. `~/` uses the home folder that the request goes by.
- **Something the search misses** now leads to a refusal for a new repository. It is no longer a silent direct connection.
- **Extra candidates.** A file reached through two levels can also be looked up from the wrong folder. That can only add a file of the user's own, and only to tell choices apart.
- **Connections to one host.** The limit now always comes from the client, so the core can neither raise it nor cause a refusal with it.
- **An address that changes upstream.** `pull` and `materialize` go on using the member's configured remote, so its local proxy and redirect rule count in both modes.
- **The new message** names the cause and a remedy that works.

## 3. Risks and next action

**Residual risks, below the finding bar:**
- On Windows, Git also has a system-wide file under the program data folder, and the search does not read it. By reading, an `includeIf` there with a proxy or key makes a clone fail in a child, with the message above.
- Linux and Windows were not run by me.

**Next action:** nothing blocks on this axis. Take the one-condition correction of P3-8 or document the behaviour, as the owner prefers. The uncommitted edits in the lane need their own check before release, because this verdict is for the commits named above.
