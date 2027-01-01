# Phase 6 of the gwz transport programme: SAFETY-AXIS REVIEW

**Review object:** the core in a process of its own (`core.process = child`), at
- gwz-crates `76c8ced6bc3388a0ff3d7e5b3e3df1b91da4a231`
- gwz-core `bdf23dc698cdc282193ad87d2a5c5c3daa658310`
- gwz-cli `9e6528477e8c696eb1bcbf8659b11f679e573d6d`
- gwz-py `50465d5d5746373a0674398ff48a1084c336ba3a`
- `dev-docs/GwzPhase6Plan.md`, uncommitted, "built, not reviewed or released, 2027-01-01"

**Baseline:** gwz-crates `2fac6820`, gwz-core `76146da8`, gwz-cli `19469057`, gwz-py `78edc37b`. Sources were read in the work tree, which was clean in these four repositories, and with `git diff BASE..HEAD`. The revisions were the same at the start and at the end.
**Date:** 2027-01-01
**Axis:** SAFETY: a hostile or broken core, disclosure of credentials, things left running or half done, mixed versions. Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: NO-GO.** Four P2 findings block; three P3 findings do not. There is no P0 and no P1. All P2 findings concern only `child`, which is not the default. I pre-commit to GO on a revision that resolves P2-1, P2-2, P2-3 and P2-4 as specified.

---

## 0. Evidence base

**Read in full**
- gwz-core: `remote_method.rs`, `admission.rs` with its tests, `process.rs`, and the diffs of `src/git`.
- gwz-wire: `client.rs`, `core.rs`, `frame.rs`, `outbox.rs`.
- gwz-process: `program.rs`, `run.rs`, `unix/mod.rs`, `unix/group.rs`, `windows/mod.rs`.
- gwz-git-url `lib.rs`; gwz-http `exchange.rs` and `redirect.rs`.
- gwz-cli: `remote_call.rs`, `interrupt.rs`, `docs/Settings.md`, and the diffs of the tests and `Releases.md`.
- gwz-py: `dispatch/remote.rs` and the diffs of `lib.rs` and `shims.rs`.

**Read in part**
- gwz-credentials (`fill`, `Answers`), gwz-ssh `command.rs`, the decoder in gwz-core `cbor.rs`.
- The handlers for push, fetch and tag; `gwz-py/src/gwz/bridge.py`; `docs/MachineOutput.md`, section on Ctrl-C.
- `GwzRestartPlan.md`: L44 to L47a and Phase 6.

**Run, on macOS only, debug build, in the private copy**
- The copy has one change in `remote_call.rs`: a variable names another program to start as the core. The client is otherwise the real one.
- The other program, `gwz-cli/examples/hostile.rs`, uses `gwz_wire::accept` and asks for what it is told to.
- All servers were on this machine. `HOME` and the credential helper were throwaway ones, and no agent was used. One test reached this machine's own SSH port and stopped at the unknown host key, before any sign-in.
- The scripts are in `lab/` of the review folder: `hostile.sh`, `matrix.sh`, `clone.sh`, `gone.py`, `more.py`, `life.py`.
- `cargo test -p gwz-wire`: 12 passed.

**Not run:** Linux, Windows, gwz-py, a full disk, and the repositories' own interrupt suites. What is said of these comes from reading.

## Problem, requirement provenance, and scope

- **Requested outcome and authority.** Phase 6 of `GwzRestartPlan.md`, approved 2026-12-24: the core as a child over stdin and stdout, with L44 to L47a tested. The setting follows the operator's ruling of 2027-01-01.
- **Observed problem.** The core reads content from remotes and should not hold or use credentials.
- **Blocking prerequisites.** None. No new dependency or infrastructure is claimed as one.
- **Alternatives.** The plan compares one process with two, and a child that runs the whole command. Cutting at the protocol reuses the existing seam, `gwz-connect`. I found no smaller route to the approved exit.
- **Components.** gwz-wire, gwz-process, gwz-core, gwz-cli and gwz-py are all needed. The small tidying in gwz-process (`Terminal::new`, the pager) and in `protocol/convert.rs` has no safety effect.
- **Scope gap.** The last gwz-core commit serves a core under another account. That is the approved proof run, not something a user can switch on. It changed behaviour for every user of `child`: see P2-4.
- **Conclusion.** The scope is authorised. The findings are defects inside it, with local remedies.

## 1. Findings

### [P2-1] Whether a command may push is decided by the method, not by the request

**Location.** gwz-core `src/workspace_ops/remote_method/admission.rs:119`: `sends: matches!(self, Self::Push(_) | Self::Tag(_))`.

**Violated invariant.**
- L45: "only the matching service (a fetch never opens a push)".
- Plan section 5: "Only what the command needs".
- The comment on `admitted`: "Only a request that pushes may send."

**Reproduction.** `lab/hostile.sh`. The hostile core asks for `ReceivePackList` and `ReceivePack` on the address of a member. In each of these commands the client got the password from the helper and sent the POST to `/a.git/git-receive-pack` with the core's bytes:
- `gwz tag --fetch`
- `gwz tag --list --remote origin`
- `gwz --dry-run push`

`gwz fetch` refused the same request, as it should.

**Impact.** In commands that only read, or that promise to change nothing, a hostile core can push anything to every remote of the workspace with the user's credentials. `Settings.md` also tells the user that `gwz tag` as a whole may send.

**Required correction.**
- Derive `sends` from the request. Allow it only for `Push`, and for `Tag` with `Push`, or with `Delete` and a remote.
- Never allow it if `meta.dry_run` is set.
- Correct the sentence in `Settings.md`.

**Closure test.** Hostile-core rows for each `TagOp` with and without a remote, and for push and tag with `dry_run`. Both receive services must be refused except where the request sends.

### [P2-2] A query in the address of a "new repository" turns a read into a POST to any endpoint of a named host

**Location.** `admission.rs`, `is_near` (line 190) and `Admission::choice`, which compare only scheme, host and port. gwz-http `exchange.rs`, `request`, builds `{base}/git-upload-pack` and keeps a `?` in `base`.

**Violated invariant.**
- Plan section 5, rule 1: every command other than push and tag "may only list and fetch".
- `Settings.md`: "only `gwz push` and `gwz tag` can send anything to a remote".

**Reproduction.** `lab/hostile.sh`, default `sameHost`, a workspace with members on one HTTP host. During `gwz pull`, and again during `gwz materialize`, the core opens `UploadPack` for `http://HOST/api/v3/user/keys?x=` and writes a JSON text. The server received this, first without and then with the password from the credential helper:

`POST /api/v3/user/keys?x=/git-upload-pack`, body `{"title":"t","key":"attacker"}`

No list request is needed before it.

**Impact.**
- The core chooses the path, the query and the body. The client adds the user's credential for that host.
- Many Git servers have their programming interface on the same host and take the same token there. Where one does not insist on the content type, a pull can change the account.
- This applies to all commands that may clone. `fetch`, `push` and `tag` take exact addresses only and are not affected.

**Required correction.** In the branch for new repositories, refuse an HTTP or HTTPS address with a `?` or `#`, unless it is exactly an address that the client read itself. Doing so in admission leaves ordinary remotes with a query as they are.

**Closure test.** For each cloning method and both values of `cloneHosts`: an address with `?`, and one with `#`, on a near host is refused before the connector is asked. The same address as an existing remote still works.

### [P2-3] After a second Ctrl-C, or when the client is killed, the core goes on changing the workspace and holds its lock

**Location.** gwz-wire `src/core.rs:113`: at the end of the input the core is only cancelled. gwz-core `process.rs`, `be_the_core`, sets no limit on how long the main thread may go on. libgit2's checkout does not look at the cancel.

**Violated invariant.**
- Plan step 6.4: "nothing is left running, the workspace can be used at once". It is marked done, with "a core is gone 2 ms after its client was killed".
- `docs/MachineOutput.md`: "A second Ctrl-C ends `gwz` at once."

**Reproduction.** `lab/gone.py` and `lab/more.py`: `gwz pull` of a commit with 40,000 files, interrupted after about 2,000 were written.

| Event | `inside` | `child` |
|---|---|---|
| Client killed | gone at once | core ran on for 5.7 s and wrote the other 38,000 files |
| Next `gwz pull` at once | starts; reports the files left over | `workspace mutator lock is already held` |
| Two Ctrl-C | ended in 0.03 s, files stay at 4,752 | prompt back at 4,568 files; core ran on for 4.8 s to 40,001 files and moved the branch |

The existing test kills the client only while the core waits for a silent server. That is the one moment when the cancel works at once.

**Impact.**
- The user has the prompt back while an unseen process still writes files and moves the branch. Anything done there meanwhile races with it.
- The time grows with the repository.
- The state at the end is better than after a killed single process, which left a stale `main.lock` here. But nobody is told of it, and it is not what the documents promise.

**Required correction.** One of these, in code and in text:
- After its input has ended, the core ends itself after a fixed short time, such as the one second of `GRACE`, whatever its main thread does. This is what a killed single process does.
- Or the core may finish the one repository that it works on. Then step 6.4, S4 and `MachineOutput.md` say so, and the message about the held lock tells that an interrupted `gwz` may still be finishing.

**Closure test.** Kill the client, and separately send two Ctrl-C, during a checkout of several seconds. Assert the chosen bound, that no second repository is begun, and that the next command works afterwards.

### [P2-4] With `child`, a fetch no longer refuses before it transfers if a key cannot be read

**Location.** gwz-core `src/git/gitbackend/transport_support/identity.rs:153-165`: with `KeyReader::AnotherProcess`, `PermissionDenied` counts as readable. It is set for every child by `with_keys_of_another_process` in `process.rs`. It came with commit `bdf23dc6`.

**Violated invariant.** `handle_fetch.rs` states it: "a request that cannot reach one destination is refused whole rather than leaving a half-read report".

**Reproduction.** Two members. `b` has `remote.origin.gwzSshIdentity` set to a file with mode 000. `a` has a new commit upstream.

| `gwz fetch` | Result | `origin/main` of `a` |
|---|---|---|
| `inside` | `PermissionDenied`, whole command refused | unchanged |
| `child` | `Partial`; `b` failed with `InvalidRequest` | moved |

**Impact.**
- The answer to the brief's question is yes: a fetch now transfers before it finds the missing key.
- The error code of the same fault changes too, in `fetch`, `pull`, `push` and `tag`: `PermissionDenied` becomes `InvalidRequest`. For a clone with `--identity` it becomes `RemoteProtocolError`. A program that reads codes sees a different fault for each setting.
- In my runs `push` still refused before sending, because it reads all destinations first. `pull` and `tag --push` changed nothing either.
- Both processes normally have the same account, so this costs every user of `child` and helps only the proof run.

**Required correction.**
- The client has already read every key's state before the call (`Known` holds the failure). Send the core the key paths that the client cannot use, and have `validate_file` refuse those with the usual `PermissionDenied`.
- A key that only the client can read is then still left to the client.

**Closure test.** The table above as a test for both settings: same code, same aggregate result, and no tracking reference moved. Also the same code for `pull`, `push`, `tag --push` and a clone with `--identity`.

### [P3-1] A nested message from the core aborts the client

**Location.** gwz-core `src/cbor.rs:519`, `dec`, which calls itself for each level without a limit. It is called on the core's bytes in `process.rs` (events), `was_cancelled` and `read_answer`.

**Violated invariant.** The comment on `try_decode`: "never panics — on any byte input". L47: fixed limits in both directions.

**Reproduction.** `lab/matrix.sh`. An event or an answer of 2,000 bytes `0x81` ends the client with "has overflowed its stack" and SIGABRT. The same happens with 20,000 and 200,000. This was a debug build; an optimised one needs more bytes, and the wire allows 256 MiB.

**Impact.** A broken or hostile core ends the client without a proper message. In gwz-py this is not an exception but the end of the whole Python process that uses the package. `process.rs` says that an event which cannot be read "is no reason to give up the command".

**Required correction.** A limit on depth in `dec`, such as 64, that gives a `DecodeError`.

**Closure test.** An event and an answer with one level too many. The event is passed over, the answer is reported as unreadable, and the client lives.

### [P3-2] The documents say that the core's process holds no passwords, which is not so for passwords in addresses and proxies

**Location.** gwz-cli `docs/Settings.md`, "Two Processes": "It has no keys, passwords or connections". `docs/Releases.md`, 1.3.0: "That process holds no keys, passwords or connections".

**Reproduction.** `lab/clone.sh`. With `gwz clone http://u:dummy-pass@HOST/x.git` the password was in the request that reached the core. The child also had `SSH_AUTH_SOCK` and an `https_proxy` with a password in its environment. By reading: it also reads the addresses in `.git/config` and `http.proxy` itself, and sends both back when it opens a remote.

**Impact.** Somebody who chooses `child` to keep a token away from the core, and has the token in the address or in `url.*.insteadOf`, is told that it is kept away. `Address::text` says that it "may hold a password", but no user document does.

**Required correction.** Say in both places that a password written in an address, or in a proxy's address, is known to the core, as is the environment. Passwords from helpers and keys are not sent to it.

**Closure test.** A check of the two texts. Also a test that the answer of a helper never appears in bytes to the core, so that the remaining sentence stays true.

### [P3-3] `cloneHosts = sameHost` holds for one command only: what the clone or the core has written counts as "named" in the next one

**Location.** `admission.rs`, `RemoteMethod::read`: it takes the hosts from the manifest and the remotes on disk. The message in `Admission::choice` names only the setting.

**Reproduction.** `lab/clone.sh`. `gwz clone` of a workspace with a member on another host was refused, and the server saw no request. The new workspace with its `gwz.conf` stayed. `gwz materialize` in it, with the setting unchanged, then contacted that host and asked the credential helper.

**Impact.**
- The natural next step after the refusal does what was refused, without a question. The user has settled nothing.
- By the same rule, a hostile core can write a remote, a `pushurl`, an `http.proxy` or a `gwzSshIdentity` into the workspace during one command. The next command takes it as the user's own.
- `Settings.md` says that key and proxy come "from your own configuration, whatever the core asks for". It does not say that the core can change the part of it that is in the workspace.

**Required correction.** Say both things in `Settings.md`. Have the message say that a later command in the new workspace will reach the host. If the lane owner wants the setting to mean more, that is a separate decision; this finding does not ask for it.

**Closure test.** A test that clones, is refused, and runs `gwz materialize`, and so fixes the documented behaviour.

## 2. Invariant analysis

**What a hostile core can make the client do, as built**

| Method | Read from | Send to |
|---|---|---|
| fetch | exact addresses of the workspace's remotes | nothing |
| push | the same | the same, any content |
| tag, every operation | the same | the same, any content: P2-1 |
| pull, pull snapshot, materialize, repo clone | the same, and any path on a named host | nothing by service, but see P2-2 |
| clone, init from sources | any path on a host that the command names, or that a `url.*.insteadOf` of the user names | as above |

With `cloneHosts = any` the host in the last two rows is free. Push and fetch stay exact.

**Attacks that failed**
- **Address forms** (`matrix.sh`, 20 forms, during `pull` and `fetch`):
  - Another host behind `@`, `#@` or `\@` was seen as that other host and refused.
  - Another port, `127.1`, a dot at the end, IPv6 and IPv4 in IPv6 were refused.
  - `file://`, a local path, `git://`, `ext::` and a user name that begins with a dash were refused.
  - Upper case in the scheme made no difference.
- **Another identity or proxy.** The core's choice is only compared with what the client found. A foreign key path or proxy was not used in the existing tests, and I found no way round by reading.
- **A remote added during the command** does not count: the client reads once, before the child is started.
- **The credential helper.** It runs in a neutral folder with no repository, so a `credential.helper` that the core writes into `.git/config` is not run by the client.
- **SSH commands.** The path is quoted. A dash at the start and control characters are refused.
- **Secrets in errors.** The refusals name only the host. What a server said is filtered for the sign-in before it becomes a failure. Sources of errors do not cross the wire.
- **The wire.** Unknown kinds, bad lengths and a second open on one number end the connection. Every failure, identity and service kind of the connector has its code. Memory grows with what arrives, not with the length that is claimed.
- **Versions.** With another version both sides stopped and named both, before the call was sent. A replaced program is therefore refused, or cannot be started, before any work.
- **Pipes and terminal.** Programs of the core get `/dev/null` or the terminal as input and captured output, never the wire. On Windows a list of handles sees to that, by reading. Core code prints nothing to standard output.
- **A killed core.** Its programs are ended by their guards, by reading. The client says that the core has ended, as the lane's test shows.
- **A core that answers and does not end** is killed after one second.
- **The settings file.** It is never changed once it exists. A value that is not known fails before anything is sent. Only the two new settings are read for this, and a workspace cannot set them. gwz 1.2.0 passes over `[core]`.
- **A clone with a key that cannot be read** leaves no folder behind with either setting.

## 3. Risks and next action

**Below the bar**
- **A core that never answers.** One Ctrl-C to the client did not end it in 15 s; the second did. `serve` leaves this to its caller, and no caller sets a limit. In gwz-py a cancelled call would wait for ever. One process that hangs does the same.
- **The user name in a near address is free.** By reading, the core can have the helper asked for another account on the same host, or sign in over SSH as another user there. It can only read.
- **gwz-py starts `sys.executable`.** In a program that embeds Python this can be the program itself. I did not test this.
- **Windows and Linux.** I ran nothing there. The plan calls Windows "running" in 6.3, and 6.4 and 6.5 do not claim it. The exit needs it.
- **Full disk.** I did not test it. By reading, the child adds no file of its own, except the two short-lived names for its pipes on macOS.

**Next action.** Correct P2-1 to P2-4 with their tests, and take the three P3 corrections along. Then have the re-verdict check those IDs only.
