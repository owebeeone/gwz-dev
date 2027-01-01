# PHASE 6, THE CORE IN A PROCESS OF ITS OWN — CODE-AXIS REVIEW

**Review object:** phase 6 of the transport programme (`core.process = child`, `--core-process child`):
- gwz-crates `76c8ced6bc3388a0ff3d7e5b3e3df1b91da4a231`
- gwz-core `bdf23dc698cdc282193ad87d2a5c5c3daa658310`
- gwz-cli `9e6528477e8c696eb1bcbf8659b11f679e573d6d`
- gwz-py `50465d5d5746373a0674398ff48a1084c336ba3a`
- `dev-docs/GwzPhase6Plan.md`, uncommitted, status "built, not reviewed or released, 2027-01-01"

**Baseline:** gwz-crates `2fac6820`, gwz-core `76146da8`, gwz-cli `19469057`, gwz-py `78edc37b`. Sources were read in the working trees, which were clean in all four repositories, and with `git diff`. The revisions were the same at the start and at the end.
**Date:** 2027-01-01
**Axis:** Code: interfaces, call graphs, ownership, wire format, error paths, panics, deadlocks, memory, and whether the code does what the plan and the documentation claim. Independent, adversarial, read-only. The other axis runs in parallel; nothing here relies on it. Filed verbatim by the lane owner.

**Verdict: NO-GO** — five P2 findings block; six P3 findings do not. I pre-commit to GO on a revision that resolves P2-1, P2-2, P2-3, P2-4 and P2-5 as specified.

---

## 0. Evidence base

**Read cold, first:** the `--core-process` text in gwz-cli `docs/CLI.md`, and the changed parts of `docs/Settings.md` and `docs/Releases.md`.

**Read whole:**
- All of `gwz-wire/src` and `tests/wire.rs`.
- In `gwz-process`: `program.rs`, `run.rs`, `error.rs`, `lib.rs`, `unix/mod.rs`, most of `unix/group.rs`, and the changed parts of `windows/`.
- In gwz-core: `remote_method.rs` with its folder and tests, the diff of `src/git`, `transport.rs` (remote calls), `subtransport.rs`, `proxy.rs`, `identity.rs`, `server.rs`.
- In gwz-core, in part: `publication.rs`, `publication_url.rs`, `handle_materialize/apply.rs`.
- In gwz-cli: `remote_call.rs`, `interrupt.rs`, `dispatch.rs`, `tests/interrupt/child.rs`.
- In gwz-py: `dispatch/remote.rs` and the range's diff.
- The plan; restart plan section 8 and L44 to L47a; both AGENTS.md files.

**Run**, in a copy of the permitted folders, on macOS, with a throwaway home and only loopback servers:

| Run | Result |
|---|---|
| The crate's own `tests/wire.rs` | 9 passed |
| `scripts/check.py` in the copy | the checks seen (size, globals, processes, cfg, same code) are ok |
| My `gwz-wire/tests/attack.rs` | P2-1, P2-2, P2-3 and P3-1 reproduced |
| My added test in `admission/tests.rs` | P2-5 reproduced for an SSH identity |
| The built `gwz` against a Git HTTP server, each command run `inside` and `child` | P2-1, P2-4, P2-5 and P3-2 reproduced |

**Not run:**
- Anything on Linux or Windows.
- gwz-py: it was not among the folders that I might copy. Findings on it come from reading.
- The full suites of gwz-core and gwz-cli.
- SSH against a real server.

## Problem, requirement provenance, and scope

- **Outcome and authority:** restart plan section 8, phase 6, approved 2024-style as "go with the recommendations" on 2026-12-24, with L44 to L47a; the ruling of 2027-01-01 that a two-way question becomes a setting. The observed problem is that the part that works on repositories also holds every credential.
- **Prerequisites:** none is unsupported. A new crate (`gwz-wire`), `Program::talk` and the shared `RemoteMethod` table each serve a planned step (6.1, 6.2, 6.5). Moving gwz-py's nine handlers onto the shared table removes a second copy.
- **Alternatives:** the plan considered cutting at the command instead of at the protocol (S1) and gives a sound reason against it. A hand-written codec (S3) is proportionate at about 14 kinds.
- **Scope:** the changes stay in the four named repositories. `core.cloneHosts` is an added setting; it follows from L45 and the two-ways ruling. Small clean-ups in `gwz-process` (the pager, `Terminal::new`) are in the range and harmless.
- **Gap:** none that blocks. P2-4 and P2-5 are defects of the chosen remedy, not reasons for a broader one.

## 1. Findings

### [P2-1] A cancelled push sends its "drop" ahead of its data, and the client then throws the whole answer away

**Location:** `gwz-wire/src/core.rs`, `Ours::end` and `Ours::ask`; `frame.rs`, `is_bulk`; `client.rs`, `take`.

**Invariant:** L47 and plan section 4: a cancel is heard under load and the core still answers. `interrupt.rs` of gwz-cli: on Ctrl-C a push "records and reports what it has done".

**Sequence:**
1. `Ask::Write` waits in the bulk queue.
2. The call is cancelled, so `ask` returns and `end` sends `Ask::Drop`.
3. `Drop` is not bulk, so it overtakes the write of the same exchange.
4. The client removes the exchange, then reads a write for a number that it no longer has. `take` gives `None`, and `serve` ends with "does not keep to the rules".

**Reproduction:**

| Case | Answers lost |
|---|---|
| Wire test, 1 pushing exchange | 3 of 50 |
| Wire test, 2 | 5 of 50 |
| Wire test, 4 | 28 of 50 |
| Wire test, 8 and 24 | 50 of 50 each |
| Real `gwz --json push`, 8 members, Ctrl-C while sending, `inside` | 0 of 40 |
| The same, `child` | 6 of 40 |

In the six lost runs `gwz` printed no result and no error, although one member is small and is normally pushed by then. `tests/wire.rs` misses this because its load consists of reads, and `Ask::Read` is not bulk.

**Impact:** the user is not told which repositories were pushed. The client also closes the pipe and, by `Program::talk`, kills the core one second later, even if that is still tidying up.

**Correction:** keep the order within one exchange. Either remove the exchange's own unsent write when it is dropped, or have `Drop` follow it. Having the client ignore asks for an exchange that was dropped also works, if it can tell one from a number never opened.

**Closure test:** `a_cancel_arrives_under_load` with writes as well as reads, at 1, 8 and 24 exchanges, repeated. Also a Ctrl-C during a large multi-member push in `tests/interrupt`, run both ways.

### [P2-2] An open that is cancelled before it is sent still sends a "drop", which ends the whole call

**Location:** `gwz-wire/src/core.rs`, `Remote::open` with `Ours::ask` and `Drop for Ours`.

**Invariant:** the same as P2-1. A core that follows its own code must not break the rules of the wire.

**Sequence:** `open` checks the context and makes `Ours`. `ask` then checks the context again. If the cancel or a deadline falls between the two checks, `Ask::Open` is never sent, but dropping `Ours` sends `Ask::Drop` for that number. The client finds no such exchange and ends the call as misbehaviour. This is independent of P2-1: no data and no reordering are involved.

**Reproduction:**
- Cancel while exchanges are only opened and dropped: 34 of 200 answers lost with 8 openers, 37 of 200 with 32. The loop is denser than a real command.
- Deadlines that fall inside that gap: 20 of 20 calls lost.

**Impact:** as P2-1, for a Ctrl-C at the moment when a fetch, pull or clone opens connections.

**Correction:** remember whether `Open` was sent, and send `Drop` only then.

**Closure test:** the two loops above, requiring the core's answer every time.

### [P2-3] A core that does not read makes the client hold memory without limit

**Location:** `gwz-wire/src/client.rs`, `Theirs::run` and `take`; `outbox.rs`, `send`.

**Invariant:** L47, "both directions have fixed limits". `gwz-wire/src/lib.rs` says "what waits in memory is bounded by the number of exchanges". The core is the less trusted side (L45).

**Reproduction:** a hand-made core opens one exchange, then asks for reads at the pace at which the client makes them, and never reads its input. `sync_channel(1)` limits unhandled asks, not unsent replies. After 16,000 asks on a single exchange the client went from 11 MiB to 1,258 MiB and was still willing. An open and drop loop also leaves one unsent reply per round, whatever `MOST_EXCHANGES` says.

**Impact:** a faulty or hostile core can exhaust the memory of the process that holds the credentials. The documented limit does not exist.

**Correction:** count a reply as outstanding until it has been written. Treat an ask on an exchange with an unwritten reply as misbehaviour, and count dropped exchanges whose reply is still unsent against `MOST_EXCHANGES`.

**Closure test:** the core above. The client must end the call while it holds a few pieces at most. Repeat with the open and drop loop.

### [P2-4] `gwz push` and `gwz tag --push` of a workspace fail in a child when a member is not cloned here or has another origin

**Location:** `gwz-core/src/workspace_ops/remote_method/admission.rs`, `RemoteMethod::read` (only remotes configured in repositories enter `known`) and `Admission::choice`. The reads that it refuses are made in `publication.rs` through `publication_url::select_read_url`.

**Invariant:** the nine methods do in a child what they do inside. L45 admits "addresses it allowed for this command", and these are addresses that the command needs.

**Sequence:** before the root is published, each locked member is proven by reading its remote. For a member that is not materialized, or whose `origin` is another repository such as a fork, the address comes from the committed manifest, perhaps in the other URL scheme. Push and tag get no `new` part, so the client refuses every address that is not in some `.git/config`.

**Reproduction**, with the built `gwz`:

| Command | `inside` | `child` |
|---|---|---|
| `--target @root push`, member `b` not cloned here | 0, `Ok` | 2, `RemoteProtocolError: … the core asked for an address that no remote of this workspace has` |
| `--target @root push`, `a`'s origin is a fork | 0, `Ok` | 2, the same |
| `--target @root --remote origin tag v1 --push`, `b` not cloned here | 0, `Ok` | 1, the same |

**Impact:** a workspace with a member that was left out or forked cannot be published in this mode. The message blames the core and offers no remedy.

**Correction:** for push and tag, the client also admits, for `UploadPackList` only, the addresses that publication reads. It can work these out itself from the committed manifest with `select_read_url`. Sending stays limited to configured remotes.

**Closure test:** the three rows above, run both ways. Also an admission test that such an address passes for the list service and is refused for both push services.

### [P2-5] A new repository whose remote is not called `origin` is cloned with the wrong key and without its proxy

**Location:** `admission.rs`, `Admission::choice`: `network.choice(backend, None, "origin", url)`. The core clones with the manifest's remote name (`handle_materialize/apply.rs`, `clone_repo_named(.., &remote.name, ..)`).

**Invariant:** plan section 5.3: identity and proxy come from the client's own reading of the user's settings. `--identity` and `--remote-identity` allow no fallback to the agent.

**Reproduction:**
- The member's only remote is `upstream`, and the user's `.gitconfig` has `[remote "upstream"] proxy = http://127.0.0.1:1`. `gwz materialize` inside fails with "no connection to the proxy could be made", and the server saw 0 requests. In a child it succeeds, and the server saw 2 direct requests.
- Admission test with `--remote-identity upstream=KEY` and a new SSH member. The core, like `gwz` in one process, chooses the key. The client uses no identity, which means the agent or the default keys.

`either` hides this: when nothing equals what the core says, it silently takes the client's first guess.

**Impact:** a proxy that the user prescribed is bypassed, and keys that the user ruled out may be offered to a server. Both happen without a word.

**Correction:** the client knows the names from the manifest that it reads. Offer a choice for each remote name of the workspace, and for `origin`, then pick among them. For a workspace that is only being cloned the names arrive later, so use the names in the user's own options and `remote.*.proxy` settings. Where the core's choice matches none of them, fail instead of taking the first.

**Closure test:** both cases above, run both ways. Also a core that names a proxy or key that the client did not find, which must be refused.

### [P3-1] A signal that interrupts a read ends the wire

**Location:** `gwz-wire/src/frame.rs`, `Message::read`: `input.read(&mut head[..1])?`.

**Invariant:** a `Read` that returns `Interrupted` is to be tried again. `read_exact` and `read_to_end`, used for the rest of the same message, do so.

**Reproduction:** a reader that returns `Interrupted` once makes `serve` fail with "the other process does not speak as gwz does". `ctrlc` restarts system calls; Python's `signal.signal` does not. So in gwz-py's child a Ctrl-C during the first read on the main thread can take this path. That last step is from reading, not run.

**Impact:** a false and confusing error, or a lost answer, in a host program with such handlers.

**Correction:** retry the first read on `Interrupted`.

**Closure test:** the reader above, on both sides, at the first message and between messages.

### [P3-2] What the client refuses is reported as a protocol error

**Location:** `admission.rs`, `refused` (`FailureKind::Protocol`) and `either` (`BadSetting`).

**Invariant:** a failure keeps its code. `FailureKind::Protocol` means that the two sides did not understand each other.

**Reproduction:** the identity file cannot be read by this user, `gwz fetch`:

| Case | `inside` | `child` |
|---|---|---|
| With `--identity` | `PermissionDenied` | `RemoteProtocolError` |
| With `remote.origin.gwzSshIdentity` | `PermissionDenied` | `InvalidRequest` |

The refusal by `core.cloneHosts`, which is a setting of the user, also arrives as `RemoteProtocolError`.

**Impact:** scripts and gwz-py callers that branch on codes behave differently in the two modes.

**Correction:** pass on the code of the client's own error, and use `BadSetting` for the host rule.

**Closure test:** the rows above, comparing codes both ways.

### [P3-3] The `core.cloneHosts` message says that a host was never named when only its port or scheme differs

**Location:** `admission.rs`, `Admission::choice` and `is_near`.

**Reproduction:** the range's own admission test refuses `https://member.example:8443/…` and `http://member.example/…` in a workspace that names `https://member.example/…`. The text says "on member.example, a host that neither the command nor the workspace has named before".

**Impact:** the user looks for a wrong host name. The remedy offered is `any`, which opens every host.

**Correction:** if the host is known, name the port or the scheme as the reason.

**Closure test:** assert the text for the two addresses.

### [P3-4] In a frozen or embedding Python program the "child" can be the program itself

**Location:** gwz-py `native/src/dispatch/remote.rs`, `python`: the first absolute path among `sys._base_executable` and `sys.executable`.

**Sequence** (from reading, not run):
1. In a frozen program both names are the program, not an interpreter. It ignores `-I -S -c …` and runs its own main code.
2. If that code makes a remote call, the copy reads the same user setting and starts another copy, and so on.
3. Each waits for a hello. A copy that prints something first ends its parent's call with "does not speak as gwz does".

`core.process` is one setting per user, so turning it on for `gwz` also affects such programs.

**Impact:** a growing chain of processes, or a second instance of the application, where `inside` works.

**Correction:** refuse with a clear error if `sys.frozen` is set, and mark the child's environment so that a child never starts another. Say in the documentation that the mode needs a real interpreter.

**Closure test:** a stand-in program as `_base_executable` that runs a remote call itself. Exactly one child may be started.

### [P3-5] The release notes do not say what L44 requires

**Location:** gwz-cli `docs/Releases.md`, section 1.3.0.

**Invariant:** L44: "that proves non-use, not inability; say so". Plan section 1: "The release notes say so".

**Observation:** the notes say that the process "holds no keys, passwords or connections" and gets "nothing else". The limit stands only in `Settings.md`. They also do not mention that in this mode a clone whose members are on another host fails until `core.cloneHosts` is changed.

**Impact:** a reader of the notes takes the mode for a barrier against a hostile core under the same account.

**Correction:** one sentence for each point.

**Closure test:** both sentences are in the 1.3.0 section.

### [P3-6] The help for `--core-process` does not say that the flag is ignored elsewhere, and its short line gives neither values nor default

**Location:** gwz-cli `src/globalargs/parser.rs`; `docs/CLI.md`. This is the finding of the **surface section**.

**Cold reading:**
- The short line, "in this process or in its own", names neither `inside` nor `child`, nor the default.
- The flag is global, so `gwz status --core-process child` is accepted and runs in one process. The long text only implies this with "in a command that reaches remotes". `Settings.md` does not say so for the flag either.
- "Gets from remotes only what the command needs" does not hint that a clone may be refused by `core.cloneHosts`. That setting has no mention in `gwz clone --help`.
- Otherwise the surface holds: names and values agree between flag and file, the defaults are stated, an unknown value is refused with the allowed ones, and "Two Processes" in `Settings.md` is clear.

**Impact:** a user can believe that a command ran in two processes when it did not.

**Correction:** put the two values and the default in the short line. Say in the long text that other commands ignore the flag, and name `core.cloneHosts`.

**Closure test:** the generated `CLI.md` holds these words.

## 2. Invariant analysis

Attacks that failed:

- **Frames from the wire.** Lengths below 5 and above the limit, unknown kinds, trailing bytes, bad enum places and bad UTF-8 all end in `InvalidData`, by reading. The body grows with what arrives, not with what the length says. I found no panic reachable from input. A server's words are cut to 500 characters, so a failure stays below the limit of a piece.
- **Numbers.** Reuse while open, an ask for an unknown number and a second open are refused. A late reply to a dropped number is ignored by the core.
- **Deadlock.** The client's reading thread never blocks on sending. The core's `event` waits for room, which a closed wire also ends. `answer` and `flush` return when nobody reads.
- **Versions (L47a).** Both sides send first and flush before they refuse, so both name both versions. The repository's tests cover both directions.
- **A side that goes away.** The end of the pipe ends the other side on both paths. The crate's tests for this pass.
- **Pipes and grandchildren.** Programs and watchers below the core get streams of their own, so none inherits the wire on Unix. On Windows `NUL` or `CONIN$` is used and handles are listed, by reading. Killing only the core is enough, because watchers and job objects end what it started.
- **Parity.** I ran 50 cases over `init` with sources, `repo clone`, `push`, `clone`, `fetch`, `pull`, `materialize` and `tag`. They covered JSON, JSON lines and human output, dry runs, `--partial`, a missing repository and no workspace. Apart from P3-2, output and exit codes were equal after removing times and identifiers. The only other difference was the order of transport attempts, which depends on timing. A snapshot pull also gave the same result both ways.
- **What a method reads from its process.** The folder comes from the request and the home folder from the message. The environment is inherited. Time limits for remotes stay with the client. I found no terminal or settings read in the core that differs.
- **Admission.** Push services are refused to all commands but push and tag. An unreadable workspace admits nothing. The address is compared as written, user name included.
- **Codes.** `same_codes!` makes a code that only one list has a compile error.
- **Repository rules.** New conditions sit in `cfg_if` blocks. There are no new globals, thread-locals or unsafe code.

## 3. Risks and next action

**Residual risks, below the finding bar:**
- `networks` reads `includeIf.*.path` with a lookup that gives one value. Two `path` lines under one condition count as the last one only.
- An `includeIf` file with a syntax error makes the client admit nothing, even if its condition does not apply.
- A key file whose name is not Unicode works inside and is refused in a child. The message is clear, but the documentation does not mention it.
- `Program::talk` kills the core one second after the wire ends. Once P2-1 and P2-2 are mended, only a broken core should meet that.
- Windows was judged from the source only. The plan says that the Windows runs were not finished.

**Next action:** mend P2-1 to P2-5 with their closure tests, take the P3 items that are cheap, run the three `GWZ_TEST_CORE=child` suites on all three systems, and return the revision for a check of these items only.
