# Phase 6: the core without credentials, as a process of its own

Status: **accepted by both reviewers on the third look, 2027-01-01; release 1.3.0 is next.** Phase 6 itself was approved on 2026-12-24 with
[GwzRestartPlan.md](GwzRestartPlan.md) (section 8). This page says how, as it was built. Learnings L44 to L47a there are its tests. Released `gwz` 1.2.0 is the baseline.

## 1. What it gives

`gwz` runs as two processes when it is told to:

- **The client** is the program that the user started. It reads the command, holds every credential and connection, prints.
- **The core** is its child. It works on repositories and files. It asks the client for everything beyond this machine.

The core can then run under another account that has no keys. On one machine under one user this shows that the core does
not *use* credentials, not that it *cannot* (L44). The release notes say so.

Not in this phase: a core that outlives its client, one that several clients share, a core on another machine.
Only the nine methods that reach remotes run in the child: clone, init from sources, repo clone, materialize, pull, pull a
snapshot, push, fetch, and tag with a remote. All other commands stay in the client.

## 2. What exists already, and is used

| Need | Already there |
|---|---|
| The seam between the core and whatever reaches remotes | `gwz-connect`: `Connector`, `Exchange`. `gwz::run` already takes a connector from outside |
| A test that any connector must pass | `gwz-connect-testkit::contract` |
| Requests, answers and events as bytes | The `GwzCore` protocol with its CBOR, as `gwz-py` uses it |
| A table from a method's name to its handler | It was in `gwz-py` only. For the nine methods it is now `RemoteMethod` in `gwz-core`, which `gwz` and `gwz-py` both use |
| Starting and ending a child | `gwz-process`. It lacked a child one talks to while it runs; that is `Program::talk` |
| Proof that the core's dependencies hold no credential code | The check in `gwz-core`'s CI, since phase 5 |

## 3. Decisions

| | Question | Chosen | Why |
|---|---|---|---|
| S1 | Where to cut | At the protocol: a request goes to the core, events and an answer come back; the seam runs the other way on the same two pipes | The other way, a child that runs the whole command, would have it read arguments and write to the terminal too. The Python package could not use it |
| S2 | One process or two | A setting, `core.process` in `~/.gwz.conf/config`: `inside` (default) or `child`. `--core-process` for one command | Operator's ruling of 2027-01-01: build both, make it a setting. One process stays the default because it is what 1.2.0 does and starts faster |
| S3 | Encoding of the wire | A frame is a length, a kind, a number and bytes, written by hand in `gwz-wire`. Protocol messages travel inside as they are | About 15 kinds. A generated codec would make the crate depend on `gwz-core` or on a second generator |
| S4 | Who decides that the client is gone | The end of the core's input. Then the core cancels, tidies up and ends | No signal, process number or lock file to go wrong. It also holds if the client is killed |
| S5 | Ctrl-C | The client hears it and sends a cancel. The core does not act on the signal itself | Otherwise both act on it, in no fixed order |
| S6 | Hosts in a workspace that is only being cloned | A setting, `core.cloneHosts`: `sameHost` (default) or `any` | The member list arrives with the clone, so the client cannot know it beforehand. The safer choice is the default; the message names the host and the setting |
| S7 | The program that the Python package starts | Python itself with the package's own module | No second program in the wheel, and always the same version |

## 4. The wire

Two pipes: the core's standard input and output. Nothing listens anywhere (L46). Whatever the core or its children want
to say to people goes to standard error, or to the terminal as today.

- **First frame each way:** the versions of the wire and of `gwz`. If either differs, both stop before any work, and the
  message names both (L47a).
- **Client to core:** the call, a cancel, and one reply to each thing that the core asks.
- **Core to client:** events, the answer, and for an exchange with a remote: open, send a piece, read, finish, drop.
- **Limits** (L47): a piece is at most 64 KiB, and each exchange has one question on the way at a time, so nothing piles up and
  no scheme for room is needed. A cancel does not wait for data. A frame that breaks a limit or has an unknown kind ends the
  connection.
- **Deadlines** are not sent. The client has them, and the core learns of their end from the reply.
- **Cancelled:** the answer says whether the core's side was cancelled, because a Ctrl-C that a program with the terminal got
  is noticed there.

One process uses the same bytes for the request and the answer, without the wire, so both ways run the same code.

## 5. What the client lets the core do (L45)

The client treats the core as the less trusted side. Before it opens anything it checks:

1. **Service.** Only what the request needs: a push, `tag --push` and `tag --delete` with a remote may send, and not in a dry run.
   Everything else may only list and fetch.
2. **Address.** For fetch, push and tag exactly the address of one of the workspace's remotes, as the client read them before
   the call. To publish the root, the repositories that its commit names may also be listed, not read or written. A command that
   may clone can also read from other repositories on a host that the command or the workspace
   names, or that `url.*.insteadOf` of the user's own settings names; or from any host with `core.cloneHosts = any`. Such an
   address over HTTP has no `?` or `#` unless exactly it was named, or a read could become a request for anything that the server does.
3. **Identity, proxy, redirects.** From the client's own reading of the configuration. What the core sends only picks between those
   that the client found itself: two remotes with one address; the possible names of a new repository's remote; or a proxy that the
   user has only for some folders (`includeIf`), where only the core knows the folder of a new repository. Anything else is refused.
   For the address of a remote that is here, only the settings of its own repository count.
4. **Settings** such as `https.refusedWindowsSession` are read by the client, as now.
5. If the client cannot read the workspace, it admits nothing.

The client also tells the core the home folder and which of the key files it can read itself. The core then leaves only those to the
client, and refuses any other bad key before anything is sent, as one process does.

## 6. Steps

| Step | Goal | State, 2027-01-01 |
|---|---|---|
| 6.1 | Crate `gwz-wire`: frames and the seam over two byte streams, limits, cancel under load, first frames | Done. `contract` passes for both shapes |
| 6.2 | `RemoteMethod` in `gwz-core`; `Program::talk` in `gwz-process`; `gwz core --stdio` | Done |
| 6.3 | What the client admits (section 5), with a core that misbehaves on purpose; `core.process`, `--core-process` | Done. Tests run both ways on all three systems |
| 6.4 | Ctrl-C, a killed client, a killed core: nothing is left running, the workspace can be used at once | Done. A core that waits for a server is gone 2 ms after its client was killed. One that writes files goes on for up to one second |
| 6.5 | Python: the same setting, the same rows | Done on macOS |
| 6.3, proof | One run with the core under an account that has no keys | Done on Linux: clone, fetch, pull and push over SSH and HTTP, with the client as one account and the core as another that cannot open the key. It found one defect: the core opened the key file itself, only to see whether it is there |
| 6.6 | One review of the whole phase by two reviewers (wire format and credentials); release 1.3.0 | Both said no in the first round. Everything they found is mended, and both said yes on the third look: [GwzPhase6-RemPlan.md](history/GwzPhase6-RemPlan.md). The release is next |

**Exit:** clone, fetch, pull and push run split on macOS, Linux and Windows, over SSH and HTTPS. L44 to L47a each have a
passing test. With `core.process = inside` nothing is slower than in 1.2.0. What a child costs is measured and told.

**Time**, on the Mac against GitHub over HTTPS, median of 15 runs, in milliseconds:

| Command | 1.2.0 | `inside` | `child` |
|---|---:|---:|---:|
| `gwz fetch`, 1 repository | 259 | 264 | 270 |
| `gwz fetch`, 16 | 291 | 297 | 320 |
| `gwz fetch`, 32 | 335 | 322 | 363 |
| `gwz pull`, 32 | 743 | 746 | 759 |

**Stop rules** are those of `GwzRestartPlan.md` section 9. `gwz-wire` may have 1,000 lines.
