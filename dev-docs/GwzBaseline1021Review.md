# GWZ 1.0.21 as a baseline: architecture review

Date: 2026-12-22. Status: **review for the operator's decision. It changes no code, plan or design.**
Object: gwz-cli v1.0.21 (`998e313`), gwz-py v1.0.21 (`abb7a31`), gwz-core v1.0.20 (`6c8151cf`, which both pin).
"1.0.21" below means that tuple. Paths are relative to each repository; `git/`, `workspace_ops/`, `operation/` and
`checked_artifact/` mean `gwz-core/src/...`. Figures are marked **measured** (a script beside this file, named in §9),
**estimated**, or **judged**. Nothing was compiled; the review had a 30-minute limit (§9 says what that left out).

Checked again afterwards by the lane owner, by reading the code: the single credential function and its callers, the
pull failure (issue 8; the same loop is on main and in the unlanded 1.0.19 port), serial tag push and fetch, the
permit leak, the `git+ssh://` rule, the frozen timeout, two connections per member on pull, and the size of the fork's
binding commit. The rest is the reviewer's word. The scripts are in the lane owner's `build-targets/baseline-1021/`.

## 1. Summary

**The base: use 1.0.21, and treat main as a parts bin.** 1.0.21 has one build shape and only published dependencies,
and it carries the pull fix that main still lacks. The case for cutting main was that a restart would re-derive "30k
or more lines". Main's non-transport work is smaller than that suggests: 23 gwz-core commits that touch only ordinary
source, plus 56 that mix ordinary and transport source and need a one-line triage each (measured).

**1.0.21 is a better place to attach a transport than expected.** Every credentialed Git network call goes through
one file (`git/gitbackend/transport.rs`) and builds its callbacks in one function (`remote_callbacks`,
`git/gitbackend/transport_support.rs:140`). The merge engine makes no network calls. So the transport needs one narrow
port at that function, not a rebuild of the product.

**What is structurally wrong, for a transport or session host:**

1. Nothing can be cancelled: no network call takes a cancel signal or a deadline.
2. Network failures lose their kind. A timeout, a refused key and a rejected push all become a message string, so
   safe retry is impossible.
3. Core reads credentials from its own process environment.
4. One process-wide timeout, frozen when the first backend is made.
5. Every network call opens its own connection. A pull opens two per member; tag push opens at least two per
   repository, one repository at a time.
6. Network calls sit in a 105-method Git interface, and URL kinds are judged in at least five places that disagree.

**What is ugly but should be left alone.** `workspace_ops/merge` (35.7k production lines) and `checked_artifact`
(34.6k) are 42% of all production code. They do not touch the network, they own on-disk formats, and almost none of
that code is unreachable. Restructuring them first is the likeliest way to repeat the last programme.

**The restructure is small:** three new crates (`gwz-git-url`, `gwz-connect`, `gwz-ssh`) and one module boundary
inside gwz-core (`git/remote`). About 5k production lines in total (estimated), not the ~40 crates of
GwzRestructureReport §5.

**The first useful transport release** is SSH connection reuse within one command, on all three platforms, with
HTTPS left on libgit2. For 32 members on one host a pull goes from 65 SSH connections to at most 8.

**One correctness bug to fix regardless of any decision:** if a pull fails while applying one member, the members
already updated are not written to the workspace lock and are not reported
(`workspace_ops/pull_head_member_preflight/handle.rs:255-282`).

## 2. The real shape of 1.0.21

### 2.1 Size (measured, `scripts/count.py`)

Production means reachable from a crate root through `mod` lines that are not `#[cfg(test)]`. Inline test modules
count as test. Lines include comments and blanks.

| Area | Production | Test |
|---|---:|---:|
| gwz-core `workspace_ops/merge` | 35,716 | 35,956 |
| gwz-core `workspace_ops`, the rest | 14,641 | 26,563 |
| gwz-core `checked_artifact` | 34,605 | 28,019 |
| gwz-core `git` | 12,007 | 12,649 |
| gwz-core `protocol` (6,641 generated) | 6,979 | 84 |
| gwz-core `local_clone` | 5,905 | 9,625 |
| gwz-core `diff`, `operation`, `filesystem` | 12,195 | 12,197 |
| gwz-core `crates/` (14) | 15,736 | 19,916 |
| gwz-cli `src` | 13,523 | 10,764 |
| gwz-py native | 2,626 | 211 |
| **All Rust** | **158,523** | **166,055** |
| gwz-py Python package | 9,042 | 15,732 |

So production is about **167.6k**, not 216k. The difference is test-only code with production-looking names:
`checked_artifact/interface_tests` (8.5k), the fake repository and filesystem, and inline test modules. The 14 crates
include 1.8k of `local-testrepo`, which is a test harness.

### 2.2 Dependencies (measured, `scripts/edges.py`)

- **Nine of gwz-core's top-level modules form one cycle**: `checked_artifact`, `diff`, `git`, `local_clone`,
  `operation`, `operation_context`, `protocol`, `status`, `workspace_ops`. None can become a crate as it stands.
- **Hubs**: `model` (used by 12 modules), the generated protocol types (9), `git`, `artifact` and `filesystem`.
  `workspace_ops` names protocol types 1,246 times: wire types are the internal data model.
- **`git` reaches upward** into `checked_artifact` (`git/gitbackend/preservation_root/files.rs:4-73`), into `diff`
  (`git/gitbackend/contract.rs:936`), and into `artifact` for two path constants.
- **`operation` and `diff` reach up into `workspace_ops`** for target selection and path routing. Those helpers are
  in the wrong place; the dependency is not essential.
- Below the top level, `checked_artifact` has an 11-module cycle.
- The 14 library crates are clean: none depends on gwz-core, and a gate enforces it.

### 2.3 Why merge and checked_artifact are 70k lines

**checked_artifact** offers 17 crate-visible functions in `entry.rs`, for four purposes: root merge artifacts,
preservation files, the merge record's first write, and the workspace catalogue. It also supplies the lock lease
behind `operation/workspace_mutator_lock.rs`. Behind that are a private binary protocol (6.6k), a capability layer
(12.3k), a bootstrap layer (3.8k) and a namespace layer (3.6k).

- The need is real: replace a file without following links, prove the result after a crash, refuse when unsure.
- The generality is not. `checked_artifact/mod.rs` still carries `allow(dead_code)` blocks marked "frozen interface,
  PERMANENT", because the consumers they were built for were cancelled.
- It is **not mostly dead**. A name-based check finds only 58 of 1,473 functions (about 1.0k lines) unreachable. That
  is a lower bound, but it means shrinking it is a redesign with on-disk compatibility, not a deletion.

**merge** is mainly evidence handling. By file count: `v1_lifecycle/authority` 8.0k, `v1_lifecycle/transition` 3.2k,
`record_wire` 5.2k, `model` 4.7k. That is about 21k lines for representing, reading and re-proving a merge record.
About 14k does the merging, preserving and rollback. Judged: a fresh design might need half as much. Nothing in the
transport goal pays for finding out.

## 3. Architectural issues, ranked

"Before" means it must precede the transport. Sizes are estimated production lines changed or added.

| # | Issue | When | Size |
|---|---|---|---:|
| 1 | No cancellation or deadline on any network call | Before (interface); behaviour with the transport | 500 |
| 2 | Network errors lose their kind | Before | 300 |
| 3 | Credentials and identity files are read inside core | Before (move behind the port) | 300 |
| 4 | Process-wide frozen timeout | With the transport | 100 |
| 5 | One connection per call; limits per call; serial tag traffic | Tag part before; the rest is the transport | 150 |
| 6 | URL kind judged in five or more places | Before | 350 |
| 7 | 105-method Git interface mixes network and local work | Before, network part only | 250 |
| 8 | A pull failure mid-apply loses the record of what moved | Now, independent | 150 |
| 9 | gwz-py operation store: global, never emptied, no cancel | Before a session host | 400 |
| 10 | gwz-core is one cyclic crate | After; cut edges only when needed | - |
| 11 | Test doubles: fake Git by default, chosen by a process global | After; new crates must not copy it | - |
| 12 | merge and checked_artifact are oversized | **Leave alone** | - |

**1. No cancellation.** `GitRepository::fetch(path, remote)` (`git/gitbackend/contract.rs:245`) has no way to receive
a stop signal. The one place libgit2 asks "continue?" always answers yes (`transport_support.rs:82-85`), and only for
clone. `par_map_per_host` (`operation/par_map_per_host.rs:86-103`) keeps taking items whatever happens. gwz-py's
native module has no cancel entry point (no match for "cancel" in `native/src`).
*Consequence:* a CLI user can press Ctrl-C and the process dies. A Python host or a session server cannot stop one
operation. The last programme retrofitted this and collected 70 review findings.
*Fix:* a `CallContext { cancel, deadline }` value on the network port and in the scheduler. Check it between members
and in the transport's read loop. Do not add it to merge.

**2. Errors lose their kind.** `git_error` keeps only the text (`git/verify_checkout_state.rs:132-134`): libgit2's
class and code are dropped. Push then relabels every failure except a missing remote as `RemoteRejected`
(`workspace_ops/push_member.rs:822-826`, also `:519-524`), and so does fetch (`handle_fetch.rs:425-428`).
*Consequence:* a stalled connection, a refused key and a non-fast-forward are the same thing to a program. A
transport cannot tell "safe to retry" from "the server said no".
*Fix:* a closed `NetworkFailure` kind (unreachable, timed out, auth refused, host key, server refused, cancelled,
protocol) carried beside the message, mapped to the existing released codes at the edge. No new wire code is needed
at first.

**3. Core holds credentials.** Core offers the ambient agent (`transport_support.rs:243`), key files (`:211`), any
configured helper through `Config::open_default` (`:250-251`), and the logon session (`:256`). It also resolves the
home directory (`transport_support/identity.rs:125`) and opens the key file to test it (`:136-156`).
*Consequence:* two clients of one long-lived process share one HOME and one agent. A credential-free core is
impossible while this code is inside it.
*Fix:* it is all behind `remote_callbacks`. Put the port there; the SSH half moves out with the first release.

**4. Frozen timeout.** `TIMEOUT_STATE` is a static (`transport_support.rs:11`); a different value is refused after
the first backend exists (`:43-48`), because libgit2's option is global. The CLI sets it at start
(`gwz-cli/src/lib.rs:178`).
*Consequence:* harmless for a one-shot command, wrong for a host serving several clients.
*Fix:* SSH deadlines come from `CallContext`. The static stays for the HTTPS path until that moves too.

**5. Connections and scheduling.** Each `ls_remote`, `fetch` and `push` opens and closes its own connection.
- Pull contacts each member twice: `ls_remote`, then `fetch` (`member_validation.rs:33,49,119`,
  `member_preflight.rs:78`). Push does the same: a read check, then the transfer (`push_member.rs:251-254,329`).
- **Tag push, tag fetch and remote tag list are serial** (`workspace_ops/handle_tag.rs:161-179`, `:269-280`,
  `:305-323`, `:332-336`), although the parallel helper exists. At 2-3.5 s a connection, 32 repositories cost
  minutes. This can be fixed now, with no transport.
- The per-host cap lives inside one call of the helper, so two operations in one process each get the full cap.
- If a worker panics it never returns its permit (`par_map_per_host.rs:98-100`). With enough panics the remaining
  workers wait for ever, so a crash becomes a hang. A drop guard fixes it.

*Fix:* the cap and the pool belong to the connector, which outlives a call.

**6. URL classification.** Separate rules exist in `git/git_host.rs:5`, `git/url_scheme.rs:263`,
`transport.rs:279-283`, `transport.rs:595-618`, `identity.rs:195-200`, `handle_create_repo/invocation.rs:69`,
`crates/repo-factory/src/lib.rs:345` and `gwz-cli/src/clirequest/workspace.rs:152`. They disagree:
`served_by_local_transport` treats `ssh+git://` and `git+ssh://` as smart SSH transports, while identity selection
accepts only lower-case `ssh://` or the scp form.
*Consequence, by reading and not run:* for a `git+ssh://` remote, a configured identity is silently ignored and the
agent is used, and a per-remote override is refused as "non-SSH". A transport adds one more classifier unless there
is one owner. Main hit this as a security finding (its report, T7).
*Fix:* one pure crate returning a typed destination.

**7. The 105-method interface.** `GitRepository` (`contract.rs:25-1046`) covers network, refs, index, stash, merge
and preservation. 58 methods have a default body that fails at run time with "unsupported" (`:1048`).
*Consequence:* a transport's tests would need a fake of everything, and a missing method is not a compile error.
*Fix:* move the 11 or so network methods to a `RemoteGit` trait. Leave the other ~94.

**8. Pull failure mid-apply.** The loop returns on the first error (`handle.rs:257-258`, also `:266-267`). The lock is
written only after the loop (`:282`), and `operation_finished` is never sent.
*Consequence:* members 1 to k have moved, the lock says they have not, and the user is told only about member k+1.
*Fix:* collect a result per member, always write the lock for those that moved, and return a partial result.

**9. gwz-py lifecycle.** `operations.rs:10` is a process-wide store. Nothing in `native/src` removes a record, so a
long-lived process grows with every submitted operation. Each submit starts a raw thread (`dispatch/mod.rs:440`).
This is known (GwzPyResultRetentionPlan.md).
*Fix:* a `Client` that owns its store, connector and threads.

**10. One cyclic crate.** This hurts build and test time and lets lanes break each other. It does **not** block the
transport, because the transport depends on nothing in core. Move target selection and path routing down when a change
needs it; do not schedule a campaign.

**11. Test doubles.** Unit tests use fake Git unless an environment variable says otherwise (`src/test_backend.rs:19`),
read once per process. The transport's test should be a contract kit run against both the fake and the real connector,
with real `git upload-pack` and `receive-pack` over loopback.

**Not problems, or less than expected:** network calls in merge (none); environment reads in core (one, the home
directory); globals (temp-name counters, the timeout, and the gwz-py stores; the thread-locals found are test-only).
The two front ends each have a dispatch table (335 lines in the CLI, about 1.6k in gwz-py) and gwz-py carries a second
6.4k-line command line. Both are duplication worth ending, but neither affects a transport.

## 4. The target structure

```
gwz-git-url   (pure)            <- gwz-connect (port, no I/O) <- gwz-ssh (libssh2, agent, keys, pool)
                                        ^                              ^
gwz-core  (git/remote module) ----------+          gwz-cli, gwz-py ----+   (they build the connector)
```

gwz-core never depends on `gwz-ssh`. The binaries build a connector and hand it to core.

| Unit | Responsibility | Public surface | Prod (est.) | Fed by |
|---|---|---|---:|---|
| `gwz-git-url` | Classify a Git URL once | `Destination::parse(&str) -> {Ssh, Http, Git, Local}`, `host()`, `port()`, `user()` | 0.35k | `git_host.rs`, the rules in issue 6 |
| `gwz-connect` | The network port | `trait Connector { open(&Destination, Service, &CallContext) -> Result<Box<dyn Exchange>, NetworkFailure> }`; `Exchange: Read + Write + Send`; `Observation { reused, credential_kind }`; a fake and a contract kit | 0.4k | new |
| `gwz-ssh` | SSH connections, auth, host keys, reuse, per-host cap | `SshConnector::new(Settings) : Connector`, `close()` | 3.0k | new, with pieces of main (§6) |
| `gwz-core/src/git/remote/` | libgit2 over the port; fetch, push, clone, advertisement; push report and tracking refs | `trait RemoteGit` (about 11 methods) | 1.3k moved, 0.3k new | `transport.rs`, `transport_support*`, `transport_observations.rs` |

Dependencies allowed: `gwz-connect` on `gwz-git-url` only; `gwz-ssh` on those two, `ssh2` and platform crates. Each
crate builds and tests alone. No globals, no build flag, platform code in platform modules.

**Later, and only when the session host starts:** `gwz-service` (one dispatch table replacing the two front-end ones),
then a carrier crate whose client half implements `Connector`. That is how core becomes credential-free without
changing core again.

### Against GwzRestructureReport §5

| Its proposal | View |
|---|---|
| One network port in a small pure crate (`SmartWire`) | **Agree.** The most valuable idea in the report |
| One URL owner; closed refusal vocabulary; one build shape | **Agree** |
| Pool decides, adapters do I/O; a simple cap, not the 4.5k governor | **Agree** |
| Core credential-free from day one | **Agree on the interface, not on finishing it first.** HTTPS stays in core at first |
| A `gwz-base` repository of about 18 crates first | **Disagree.** Nothing here needs it. It would be months with no user benefit |
| System OpenSSH on Unix, owned SSH on Windows | **Disagree.** Two stacks, different behaviour by platform, and it starts honouring `ssh_config`, which 1.0.x ignores. One owned stack also spawns no processes, so child lifetime and Windows handle inheritance never arise |
| An owned HTTPS stack on all platforms | **Not now.** Main spent about 15k production lines there. libgit2 already gives helpers, and WinHTTP gives Windows sign-in |
| Split merge into five crates, replace checked_artifact, a transaction crate | **Disagree for this goal** (§3, issue 12) |

### What not to restructure

Merge; checked_artifact; the local-clone crates; diff and log; the protocol-types-as-model habit; the other ~94 Git
methods; the Python command line; the check scripts. Fix bugs in them. Do not improve them on the way past.

## 5. The transport seam

**Where.** `remote_callbacks` (`git/gitbackend/transport_support.rs:140-192`). Its three users are
`fetch_options_with_progress` (fetch, tag fetch, clone, remote-file read), `remote_push_options` (push) and
`advertised_refs` (both `ls_remote` forms). There are two deliberate exceptions, `fetch_anonymous` and
`push_anonymous` (`transport.rs:296-425`), which are local-only and must stay off the port.

**How.** libgit2 lets a single operation supply its own transport (`git_remote_callbacks.transport`). When the
destination is SSH, core sets that callback to a small adapter that calls `connector.open` and passes bytes through.
libgit2 still does negotiation, packs and refs. HTTPS, `git://` and local URLs keep today's path.

**The one real obstacle: published git2 0.21 does not expose that callback.** Its only alternative,
`git2::transport::register`, is process-wide and gets no per-operation context, which breaks the no-globals rule.
- (a) **Publish the fork.** The binding is one commit, `e883be3` (71 lines added). It needs two crates.io names
  maintained, because gwz-core is published there and cannot use a path dependency.
- (b) Write the callback in core over `libgit2-sys`, which core already pins and calls directly
  (`pull_update/collisions.rs:498-514`). It avoids the fork but means about 400 lines of unsafe code. Untried.
- Offer the commit upstream in either case.

**What core must expose.** `Git2Backend::with_connector(Arc<dyn Connector>)`, and `CallContext` in the existing
`with_transport` scoping, which nine handlers already call.

### Smallest first useful release

SSH reuse within one command, on macOS, Linux and Windows.

- **What a user notices:** pull, fetch, push, clone and tag traffic over SSH are faster with several members on one
  host. For 32 members plus the root, a pull makes 65 connections today and at most 8 after. Arithmetic from the
  known figures (2-3.5 s to connect, 0.5 s reused, 8 at once): roughly 16-28 s of connection time becomes 6-8 s.
- **Auth:** what 1.0.21 has for SSH: the agent (Unix socket, Windows pipe, Pageant) and unencrypted key files. The
  libssh2 source searched here (`libssh2-sys` 0.3.1; the lock file has 0.3.4) contains the pipe and Pageant code, so no
  agent client should have to be written at first.
- **Size:** about 5k production lines including preparation (estimated). `gwz-ssh` is 3k of that.
- **Known limits, stated openly:** no reuse between commands; no HTTPS change; core is not yet credential-free.
- **Main technical risk:** libssh2's agent calls can block without a deadline. The MSYS agent hang exists in 1.0.x
  too. If that is unacceptable, main's agent client (about 3.9k, plus 1.0k for Pageant) is the fallback. Decide it
  with a probe, not in design.

## 6. What to pull from main

"Applies" means `git apply --check` of that one commit's `src`, `crates` and `Cargo.toml` changes on the exported 1.0.20
tree (measured, `scripts/pull_check.sh`). It does not mean it compiles: `828093f2` applies, but it names a policy
field that 1.0.21 does not have.

| Item | Commit(s) | Applies? | Verdict |
|---|---|---|---|
| Receiver-only family merge | `dca4a162` | **Yes**; no overlap with the hotfix | **Pull now** |
| Events delivered in sequence order | `0d355e3b` | **Yes** (59 lines) | **Pull now**; 1.0.21 numbers an event, then delivers it without a lock (`operation/push_event.rs:475-477`) |
| Member errors in the top-level error list | `150d489f`, `96d2b40a` | No: 3 files each | **Pull by hand**, with their gwz-cli halves |
| Per-remote binding in the libgit2 fork | git2-rs `e883be3` | Separate repository | **Pull**, if option (a) in §5 |
| Local-fetch fix in the fork | git2-rs `4c1caab` | Separate repository | Pull with the fork; then drop the `git fetch` fallback (`transport.rs:329-333`) |
| gwz-git library | own repository | Needs the fork; the three adoption commits `0b378bd4`, `63fbd5b1`, `849691c7` all fail | **Redo the adoption, after the first transport release** |
| Native commit and tag | `9d872e88`, `8cefbe40` | No | **Do not port.** It already lives in gwz-git and arrives with it |
| taut 0.10 | `47ea25d6` | No: `Cargo.toml`, `cbor.rs`, flagged files | **Redo** by regenerating, when the schema next changes |
| gwz-ids | in `2514dc19` (69 files) | No, as a commit | **Drop for now.** It is 162 lines; copy it if a consumer appears |
| Process-globals check | `9e674476` | Scripts only; not checked | **Redo small**, for the new crates only |
| Dead V0 runtime removal | `8f3a6add` | No: 4 files | Redo as ordinary clean-up |
| Member-lock manager | `783b306c` | No: 12 files | **Drop.** Inert on main; revisit with a session host |
| Session crates (5.2k), `session_host` (3.3k) | several | Not checked | **Drop from the build.** Reference only |
| gwz-transport (11.7k) and gwz-connection (10.8k) | own repository | - | **Drop from the build.** Built for a general carrier; the pool rules and tests are worth reading |
| SSH parts of `git/endpoint` | host key 0.2k, home 0.2k, keys 0.7k, network 0.9k, channel 0.3k, pump 0.6k, connection 0.1k | Few outside imports, but several use gwz-transport types | **Parts bin** for `gwz-ssh`: copy and simplify file by file |
| HTTPS endpoint (15.2k), gwz-sspi (6.9k) | - | - | **Leave.** Revisit when HTTPS must leave core |
| Spawn gate | `7933e9e7` | No: 16 files | **Drop.** No spawning in this design |
| Defaults 9 s / 100 jobs / 32 per host | - | - | **Drop** |

The 56 mixed commits are listed in `scripts/mixed_commits.txt`. Outside transport paths they change about 11.1k
non-test lines, a third of it in one file-splitting commit (`2e64e88a`); 23 of them change 30 such lines or fewer
(measured, `scripts/mixed_commit_sizes.txt`: total, added, removed, files, commit). **They were not read**; triaging
them is the first task of the restart.

## 7. The base: 1.0.21 or a cut main

| | 1.0.21 | Cut main |
|---|---|---|
| State today | Released | Not releasable by its own script (scoping §7): path dependencies, unpublished crates |
| Work before anything new | Pull 4 small commits; triage 56 | 27 steps in 6 phases (GwzTransportRemovalPlan) |
| Pull hotfix (1.0.19) | Has it | Ported in a lane, not landed |
| gwz-git boundary, native commit | Missing; redo the adoption later | **Has it** |
| Wire schema | Released form | Needs a revert and regeneration in three repositories |
| Structural issues of §3 | Has them | **Has them too**: same merge, same checked_artifact, same pull loop |
| Evidence for the cost | Estimated | **Better**: the flag cut was compiled on macOS |

Outside the transport, session and generated files, main's gwz-core changes about 9.7k non-test lines added and 8.1k
removed against v1.0.20 (measured; by file name, so approximate). About 4.0k of the added and 3.8k of the removed are
in `git/gitbackend`, largely the move to gwz-git. The scoping document's larger figure includes tests and appears to
include the session host and session crates, which are left out here. The two counts were not reconciled line by line.

**Recommendation: 1.0.21.** Cutting main spends six phases to reach a tree with the same structural problems, and
then still has to be made releasable. Starting from 1.0.21 means the first commit is already new value.

**Strongest counter-argument.** The cut was tried and compiles; the restart is an estimate. gwz-git is a real
boundary with its own tests, and 1.0.21 lacks it. Some fixes to shipped behaviour are buried in the 56 mixed commits,
and one missed there comes back as a bug already fixed once.

**What would change this answer:** more than about 10 of the 56 mixed commits turn out to hold shipped-path fixes; or
adopting gwz-git on 1.0.21 proves to need more than about 2k changed lines; or native commit and tag is wanted in the
next release.

**This reopens the 2026-12-20 ruling to cut main.** Choosing 1.0.21 makes GwzTransportRemovalPlan unnecessary. Its
other two rulings (released wire schema; 3 s / 50 / 8 defaults) hold automatically.

## 8. Increments, stop conditions and decisions

### 8.1 Outline

Each increment is releasable. Sizes are estimated production lines.

| # | Increment | Done when | Size |
|---|---|---|---:|
| 0 | Restart: branch from the release tags, triage the 56 commits, pull the four small ones | Released gates pass on three platforms; every mixed commit has a one-line verdict | 1k |
| 1 | Bug-fix release: pull partial failure (8), parallel tag traffic (5), permit guard (5) | A pull whose third member fails leaves a correct lock and reports all members | 0.4k |
| 2 | Two probes, thrown away afterwards: per-remote transport by fork or by `libgit2-sys`; `ssh2` agent and reuse on all three platforms | Measured times and a ruling on D3 | 0 kept |
| 3 | `gwz-git-url`, typed network failures, the `git/remote` boundary with `RemoteGit` | No other URL classifier decides a route; push and fetch report failure kinds | 1.2k |
| 4 | `gwz-connect` and the libgit2 adapter, tested over loopback with the fake | Fetch, push, clone and list pass through a non-network connector; without a connector nothing changes | 0.7k |
| 5 | **`gwz-ssh`: the first transport release** | 32-member pull uses at most 8 connections on macOS, Linux and Windows; cancel returns within a second | 3k |
| 6 | gwz-py `Client` owns the connector and store (9) | Two calls reuse one connection; closing frees everything; one operation can be cancelled | 0.6k |
| 7 | Adopt gwz-git | Core no longer calls `git2` for the migrated calls | 1k |
| 8 | Then decide: HTTPS over the port, or the session host | An operator ruling with fresh numbers | - |

### 8.2 Stop conditions

Any one of these stops work and returns the question to the operator:

- An increment passes **twice its size estimate**, or increment 5 passes 5k production lines.
- The number of open steps does not fall for two weeks running.
- Anything needs a **build flag** to coexist with the shipped path, or a second stack for the same scheme.
- `gwz-ssh` or `gwz-connect` needs to import from gwz-core.
- A new crate has no caller in a released binary by the next increment.
- A design document has more than one review round before any code exists.
- No release to users in six weeks.

The first, third and fifth would each have stopped the last programme early.

### 8.3 Decisions for the operator

| | Decision | Recommendation |
|---|---|---|
| D1 | Base: 1.0.21 or a cut main | 1.0.21. Replaces the 2026-12-20 cut ruling |
| D2 | Leave merge and checked_artifact as they are for this programme | Yes: bug fixes only |
| D3 | Per-remote transport: publish the fork, or bind it in core | Publish the fork, unless probe 2 shows the core binding is small. Offer it upstream |
| D4 | SSH: one owned stack everywhere, or system OpenSSH on Unix | One owned stack |
| D5 | First release: SSH only, HTTPS stays on libgit2 | Yes. Core is then not yet credential-free; say so in the release notes |
| D6 | Agent access: libssh2's own, or main's agent client | libssh2's, subject to probe 2 |
| D7 | gwz-git adoption: before or after the first transport release | After |
| D8 | Ship increment 1 as an ordinary fix release now | Yes |

## 9. Method, refutation and limits

**Scripts** (in `scripts/`): `count.py` (sizes), `edges.py` (module edges and cycles), `sites.py` (network, credential,
spawn, environment and global sites), `reach.py` (name-based reachability), `pull_check.sh` (applicability of main's
commits). They match text; they do not parse Rust. The mixed and ordinary commit lists come from
`git log v1.0.20..HEAD --no-merges --name-only -- src`, sorted by path. Edge counts are approximate; the existence of the cycle is not.

**What the refutation pass changed:**

- *Cancellation* was first ranked as hurting everyone. The CLI installs no signal handler, so Ctrl-C already ends the
  process. Narrowed to embedded and served use.
- *Credentials* were expected at many call sites. There is one function. The issue stays; its cost fell.
- *Lost error kinds* held. The message text does reach the user, so the loss is to programs and to retry.
- *The timeout* held for long-lived processes only, so it no longer has to come first.
- *Scheduling and connections* held, and got worse: serial tag traffic was found while checking it.
- *The module cycle* was expected to block the transport. It does not. Moved from "before" to "after".
- *checked_artifact* was expected to be largely dead. It is not, which strengthened "leave it alone".
- *The base*: the first applicability run reported that every commit applied. That was false. The exported tree sits
  inside another repository, where `git apply` silently skips paths. After the correction 3 of the 17 commits checked
  apply: `dca4a162`, `0d355e3b` and `828093f2`. The restart therefore costs more than the first run implied. The recommendation
  stands on size and on the shared structural problems, not on easy porting.

**What the time limit left out:**

- Nothing was compiled or run. The pull, tag, permit and `git+ssh://` findings come from reading code.
- **Read in full:** `transport_support.rs`, `par_map_per_host.rs`, `git_host.rs`. **Read in most part:**
  `transport.rs`, `identity.rs`, the pull handler. **Read in part:** `push_member.rs`, `publication.rs`,
  `handle_tag.rs`, `entry.rs`, the gwz-py dispatch and store. Everything else was only counted or searched.
- Merge and checked_artifact were judged from structure, sizes and entry points, not from reading their logic.
- **Thinly covered:** filesystem identity, case and Unicode handling, durable-state recovery, build and test times.
  For these see GwzRestructureReport §4.2, which is about main.
- gwz-cli and gwz-py on main were not checked item by item for pulls.
- Of the design documents, only parts of GwzRestructureReport and the scoping, removal, revival, anti-pattern and
  credential-boundary documents were read. The lifetime, connection-reuse and session designs were not.
- Main's facts quoted from documents (the hotfix port's state, releasability, review-finding counts) were not
  re-checked.
- No Windows or Linux evidence was gathered.
