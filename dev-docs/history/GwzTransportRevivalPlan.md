# GWZ transport: revival plan (collapse, ship, extract, split)

Date: 2026-12-06. Revision: **2**. Status: **DRAFT for the operator's decision. It changes no code, plan or design
until ruling A (§7) is given.** Revision 1 was reviewed by two peer-blind reviewers (feasibility; requirements) and
both returned NO-GO; §11 lists what changed. Revision 2 has not been re-reviewed. On ruling A this plan replaces
[GwzTransportReleaseConvergencePlan.md](GwzTransportReleaseConvergencePlan.md) as the live plan and takes the
transport ahead of stages M1–M3 of [GwzRestructureReport.md](GwzRestructureReport.md) §7.

Scope of this document. Deliverable: a phased plan to make the stopped transport work shippable. Repositories the
plan's steps may change once authorised: gwz-core, gwz-cli, gwz-py, gwz-transport, gwz-sspi, the root for records,
and gwz-git and git2-rs for publication metadata only (step 4.6). Reference only: libgit2, taut, gwz-credential,
gwz-core-evidence, gwz-pm-evidence. The merge engine, checked_artifact and the Git backend are out of scope (§8).

## 1. The path in one page

The transport that requests actually use is already built and has never shipped. The live driver/endpoint stack
serves the auth kinds of 1.0.20 on three operating systems, with one gap (Digest on Windows), and reuses
connections within one command. It did not ship because it sits behind `--cfg gwz_transport_candidate` inside
gwz-core, beside a second, unreached stack, while the finish line moved to a general server and carrier design.

So the path is to ship what works first, then fix the structure, then add the split:

| Phase | Milestone | What a user gets | Steps | Raw lane-days |
|---|---|---|---:|---:|
| 0 Reset | main carries 1.0.19 and 1.0.20, is green and measured; rulings recorded | nothing new | 10 | 6–9 |
| 1 One stack, one build shape | **1.1.0-pre.1** on GitHub | connection reuse across members and phases of one command on macOS, Linux and Windows; `native` stays as the user's off switch | 12 | 12–17 |
| 2 Transport out of gwz-core | releasable main (a pre.2 on the operator's word) | same behaviour; gwz-core holds no transport implementation and the transport crates build and test alone | 14 | 18–26 |
| 3 Credential-free core child | **1.1.0-pre.3: the first proof** | `gwz --core=child`: the core runs as a second process that uses no credentials, chosen per invocation, on all three platforms | 11 | 16–24 |
| 4 Release | **1.1.0** | both forms, Digest on Windows, installed artifacts on three platforms, crates.io and PyPI | 9 | 10–14 |

**Cost, stated plainly.** 56 steps and 62–90 raw lane-days. The stopped plan ran at about twice its own estimates.
If this one does the same, it is 124–180 lane-days. At the old programme's pace of about nine lane-days a week,
pre.1 is two to three weeks after the go on the raw figure and four to six on the doubled one; 1.1.0 is seven to ten
weeks raw and fourteen to twenty doubled. The ledger of step 0.6 shows which by the end of Phase 1.

Not in this plan, each to be authorised separately (§8): shrinking the salvaged transport toward the report's
~31k-line target, system OpenSSH delegation, reuse across commands, the persistent server, the remote core, and the
report's M1–M3 restructuring of the rest of gwz-core.

## 2. Where the work stands (read 2026-12-06; nothing has landed on main since 2026-11-05)

- **main:** gwz-core `74d09b65`, gwz-transport `92b8923`, gwz-cli `d179d1c`, gwz-py `0c9c9ab`. It has neither the
  1.0.19 nor the 1.0.20 changes. The 1.0.19 port is parked in lane `fwd-1019n`, reviewed but not gated on Linux or
  Windows. The v1.0.20 tags are on the remotes and are not fetched into this workspace.
- **What requests use today (candidate build only):** the old driver/endpoint stack, `ssh_worker` and
  `placement_endpoint` for SSH and `https_worker`/`https_pool` for HTTPS, joined in process by
  `transport_host::carrier::CarrierLink::in_process` (`transport_host/mod.rs:397`). Nine operations are in scope
  (`transport_scope.rs`): clone of a member, clone of a workspace, fetch, init from sources, materialize, pull of
  HEAD, pull of a snapshot, push, and tag when it reaches a remote.
- **Auth kinds served:** the SSH agent socket, the Windows agent pipe, Pageant, key files, SSH passwords, HTTPS
  credential helpers and gh, Basic, SSPI NTLM/Negotiate and the WinHTTP machine proxy. **Digest is refused**
  (`GwzHttpsAuthModel-DRAFT.md:128`), although 1.0.x answers it on Windows through WinHTTP and amendment 2 revision 5
  kept it. Kerberos was removed from scope earlier (D41).
- **Routes the transport does not bind:** `git://` and `http://` remotes, and any caller that builds a backend
  with no host context, run on libgit2's own transports (`transport_binding.rs:177-185`, `:291-296`). The operator
  accepted that on 2026-10-02 together with the off switch.
- **Reuse works within one command.** On 2026-10-01 (macOS, 32 members over SSH): at four connections per host,
  8.1 s against 18.3 s for 1.0.17; at 32 per host the candidate was slower, 7.0 s against 2.5 s. The causes were
  fixed (TR2.9, TR2.10, TR2.14). On 2026-10-16 a release build beat 1.0.17 over SSH by 0.17–0.23 s and was
  0.04–0.08 s short on Linux HTTPS. The pool was changed after that (R4) and has not been measured since.
- **What no request reaches:** `ssh_adapter` (1.4k), `https_adapter` (1.9k), the connection host and factory (0.9k
  plus 8k of tests), gwz-connection `host` and `instance` (2.3k) and `remote` (3.8k), `server/`, and
  `DriverOnly`, whose only users are its own tests. gwz-credential (3.8k) has no consumer.
- **The two-process form is partly built.** `DriverOnly` is a core-side host with no endpoint. The `Cli` placement
  routes a request to an endpoint in the client's process (`cli_placement.rs:76`, which also holds the live
  dispatcher). gwz-core has a credential-free mode, the `is_cli_context` branches of `transport_support/identity.rs`,
  which reads no identity files. `TransportPlacement::Cli` is in the public protocol. The byte-stream carrier,
  the handshake and the listener exist. What is missing: HTTPS at the `Cli` placement (`CliEndpoint` is SSH-only),
  the per-call composition, a stdio entry, the client side, and any end-to-end row.
- **Size:** transport production code is about 86.5k lines (endpoint 41.6k, transport_host 22.0k, gwz-transport
  22.9k) plus gwz-sspi 8.0k, with about 117k test lines. About 101.6k production lines are candidate-only or parked.
- **Build shapes:** 41 `gwz_transport_candidate` sites in gwz-core's Rust and Cargo files (6 Cargo target tables
  among them), 20 in gwz-cli, 7 in gwz-py, and 26 more gwz-core files outside Rust: six CI workflows and the
  checker and test-preparation scripts. Every change builds and tests twice.
- **The seam.** libgit2 is bound per remote through the fork's `RemoteCallbacks::smart_transport`. The byte-stream
  interface is small: `OpenStream::open` (`git/endpoint/ssh_remote.rs:13`) and `OpenRpc` with `open`, `cancel` and
  `report_failure` (`https_remote.rs:174`). The real seam is wider: `RequestContext::open_with_helpers` carries the
  selected identity, the helper permission and the opened/facts observations, HTTPS streams distinguish a drained
  finish from a cancel (which decides reuse), and typed open failures are turned into gwz-core's `ModelError`.
- **The entry is inverted.** gwz-cli and gwz-py call `transport_host::with_local_transport_native(..)`, which
  builds the `Git2Backend` itself and hands it to the caller's closure (`local_command.rs:11-40`). Moving the host
  out of gwz-core means turning that around.
- **CI at the stop:** the candidate job was red on hosted Windows at `91a584ee` on
  `reuse_auth::p1_6_a_changed_selected_key_file_is_never_reused_by_another_binding`; it passed on the lab machine and
  was never investigated. The results for `74d09b65` were not read. macOS has no hosted candidate job.
- **Release path:** main depends by path on crates that have never been published: the gwz-git2 fork and
  gwz-libgit2-sys, gwz-git, gwz-transport, gwz-connection, gwz-ids and the three gwz-session crates. Phase 2 adds
  about six more. gwz-cli's release script pins gwz-core from crates.io, and gwz-py's publish workflow refuses any
  path dependency.
- **Root `dev-docs/`:** 78 active files with this one, against the 75-file cap of AgentProcessRules L1-33.

## 3. Why this path

Three complete paths were designed independently and scored by two judges, one on delivery and convergence and one
on the operator's requirements. Scores are out of 10; estimates are each proposal's own raw figures.

| Path | First user benefit | Resists growth | Meets the goal | Raw lane-days to 1.1.0 | Verdict |
|---|---|---|---|---:|---|
| Thinnest slice (new SSH route on system OpenSSH, Unix first) | 7, 8 | 6, 7 | 3, 4 | 68–93 | Rejected: ships Unix-only first, delivers the two-process proof last, and leaves SSH different by OS for good. |
| Report order, transport first (delete the candidate tree, rebuild in ~20 small crates) | 3, 4 | 3, 4 | 7, 8 | 120–156 | Rejected as the base: about 90 steps, close to the plan that stopped, and it deletes working code before replacing it. |
| Salvage (delete the unreached stack, one build shape, mechanical extraction, child form) | 8, 8 | 6, 5 | 6, 6 | 53–77 | Base of this plan. |

The judges disagreed on the base and agreed on the order, and this plan is that order. It takes from the other two:

- from the report-order path: the transport does not wait for M2/M3 (the report's only stated link is
  "gwz-service once M3 lands"), every phase ends in something releasable, and the two-process form comes before any
  slimming work;
- from the thin-slice path: one named port between gwz-core and the transport, and a hard size cap on any new wire.

**What this plan does not fix.** The operator stopped the programme over size and structure: "60,000 lines of code
is too much", inside one 430k-line crate. This plan fixes the structure and one build shape: the transport leaves
gwz-core in Phase 2, and about 20k lines of unreached code are deleted. It does not fix the size. About 60k lines
of salvaged transport ship in 1.1.0 against the report's target of about 31k. Shrinking first is the report-order
path, which costs about twice as much before anything ships. Ruling F puts that choice to the operator.

## 4. Finish line for 1.1.0

A row's status changes only in a phase report that names its evidence run. A row that cannot be met is reported to
the operator with the failed assumption; it is not moved to another release unless the operator writes that here.

| ID | Outcome | Measurement | Phase |
|---|---|---|---|
| F1 | One build shape | `gwz_transport_candidate` sites = 0 in code, Cargo files, CI and scripts, in every member | 1 |
| F2 | The transport ships in process on three platforms | each served auth kind passes its rows on macOS, Linux and Windows in hosted CI; real-Pageant, SSPI and machine-proxy rows pass on the lab machine; no SSH or HTTPS network call reaches libgit2's own transports unless the setting is `native` | 1 |
| F3 | Connections are reused per host across members and phases of one command | fetch, then push, then post-push reads, with 16 and 32 members at github.com, over SSH and HTTPS, in both forms: connections created at most the host cap, and wall time no worse than 1.0.20, or a stated gap the operator accepts | 1, 3, 4 |
| F4 | Reuse is safe and members are independent within a command | a changed identity or key file is never served by a reused connection (the `reuse_auth` rows, `p1_6_a` among them, green on three platforms); cancelling one member leaves the others to finish | 1 |
| F5 | gwz-core holds no transport implementation | `src/git/endpoint` and `src/transport_host` are gone; the transport crates build and test with no gwz-core dependency; a DAG check runs in CI | 2 |
| F6 | The core runs as a second process and uses no credentials | the nine operations pass over SSH and HTTPS with `--core=child` on three platforms; the child refuses to start with a credential variable inherited; an open is admitted only for a destination and service the client allows; every network scheme is refused inside the core; losing the link mid-fetch and mid-push ends both sides with a truthful outcome; killing the client ends the child | 3 |
| F7 | gwz-core's own code cannot call the credential code | gwz-core's crate closure contains no endpoint, ssh2, hyper or TLS crate of the transport. The child is the same `gwz` executable, so this is a property of the crate, not of the process image (ruling G) | 4 |
| F8 | Shipping is supportable | installed CLI and Python artifacts on three platforms with source receipts; crates.io and PyPI published | 4 |

## 5. Rules that keep it converging

Each rule answers one measured cause of the stop (gwz-pm-evidence failure modes; report §4.3–4.5). Rules 1, 2, 5
and 9 are numbers the ledger script prints and checks, because rules written only in prose did not hold last time.

1. **Frozen step counts.** §6 lists 56 steps. A new step replaces an existing one or needs the operator's ruling. A
   phase stops for re-planning when its open steps pass 1.25 times its frozen count, or when two of its steps pass
   twice their written-line estimate. Moved lines are reported beside written lines, never in place of them.
2. **A ledger produced by a script** (step 0.6) from git and this file: steps landed and open, written and moved
   lines per step against estimate, days since the last release, cfg sites, and production lines per crate. The
   list of code no request reaches comes from step 0.7's compile-away probe, re-run at each phase exit.
3. **Requirements are test rows.** A new requirement enters with a failing row or a probe result. No new design
   document is longer than 150 lines. Reviews read diffs.
4. **One review per phase, two reviewers at most.** Dual review only for the wire and admission of Phase 3 and for
   the release gate. Two remediation rounds, then the operator.
5. **Nothing new beside something old.** A step that adds a replacement deletes what it replaces in the same step.
6. **Mechanical moves are verified by script,** which shows that content is unchanged apart from paths and `use`
   lines. A trim or rewrite is its own step with its own estimate.
7. **At most three compiling lanes; a lane owns crates.** An interface change lands alone before the lanes that
   use it. The lab Windows slot is for lab-only rows and phase receipts; everything else runs on hosted runners.
8. **Rulings are batched:** one page at a phase boundary, each item with a recommendation.
9. **Stalls are reported.** If no step of the current phase has landed in a week, or a finish-line row due in the
   phase has not moved two weeks after its last step landed, the lane owner stops and reports.

## 6. Phases and steps

"Lines" is written lines, against the aspirational budget of 500 per step. "+ move" marks a script-verified move
reported separately. "∥" lists steps that can run at the same time in other lanes.

### Phase 0: reset (10 steps)

Milestone: main is current, green and measured, and the rulings are on record. Entry: ruling A, except step 0.1,
which is parking under L1-33 and can run now. Exit: 1.0.19 and 1.0.20 are ancestors of main in gwz-core, gwz-cli and
gwz-py; CI is green on main; the `p1_6_a` red is explained; the three inventories and the baseline are filed.

| Step | Goal | Lines | After | ∥ |
|---|---|---:|---|---|
| 0.1 | Move the stopped programme's documents to `dev-docs/history/parked/` unchanged, bringing root `dev-docs/` under 75 files | moves only | — | all |
| 0.2 | Record the rulings of §7 in `GwzOpenDecisions.md`; make this plan the live pointer in `CurrentProgramCheckpoint.md` | 100 | ruling A | all |
| 0.3 | Land `fwd-1019n`: rerun its merge chain, the Linux gate and the Windows receipt, then land | 0 | — | 0.5–0.10 |
| 0.4 | Fetch the v1.0.20 tags and forward-port 1.0.20 to main in gwz-core, gwz-cli and gwz-py, with the `macos-15` runner change and gwz-cli's Windows test job; refresh the three lock files | 500 | 0.3 | 0.5–0.9 |
| 0.5 | Read the CI results on main's heads; reproduce and explain `reuse_auth::p1_6_a` on hosted Windows. Output is a finding; a real pool defect is repaired in step 1.7 | 200 | — | all |
| 0.6 | Ledger script (rule 2), with its first report | 300 | — | all |
| 0.7 | Reachability probe on a lane: delete the trees believed unreached, compile the gwz-cli and gwz-py entry points, and record what compiles away. Output: the exact deletion list for ruling B, each tree with the disposition report D2 gave it | 100 | — | all |
| 0.8 | Route inventory: every caller that builds a backend with no host context and every scheme the transport does not bind, each with a disposition for the in-process and the child form | 100 | — | all |
| 0.9 | Inventory of main's changes since v1.0.20 outside the transport (about +27k/−12k lines in 259 files), naming any on-disk format or protocol change and what a 1.0.x binary does on a workspace a 1.1 binary has used | 100 | 0.4 | all |
| 0.10 | Baseline for F3: fetch, push, reads with 16 and 32 members over SSH and HTTPS on macOS, Linux and Windows, for 1.0.20 and for main's candidate build | 0 | 0.4 | 0.5–0.9 |

### Phase 1: one stack, one build shape (12 steps) → 1.1.0-pre.1

Milestone: one build, the transport on by default, pre-released on three platforms. Entry: Phase 0 exit; ruling B
on step 0.7's list. Exit: F1, F2 and F4 met; F3 in process no worse than step 0.10; installed pre-release artifacts
verified on macOS, Linux and Windows. Kill: if steps 1.7 and 1.8 together need more than 800 written lines of
repair, stop and put the live/unused boundary to the operator.

| Step | Goal | Lines | After | ∥ |
|---|---|---:|---|---|
| 1.1 | Delete the connection host, its factory, `ssh_adapter`, `https_adapter` and their tests, which import one another (4.2k production, 8k tests) | 250 | 0.7 | 1.3 |
| 1.2 | Delete gwz-connection `host` and `instance` (2.3k); keep `AuthContext`, the profile and the ports the live pool uses | 200 | 1.1 | 1.3 |
| 1.3 | Delete the other trees ruling B names that are not part of the two-process form (for example `server/`) | 150 | 0.7 | 1.1, 1.2 |
| 1.4 | Collapse gwz-core's Rust and Cargo gates: 4 module gates, the item gates in `gitbackend` and `identity.rs`, 6 Cargo target tables, `transport_binding`'s stub branch. The transport setting stays as a runtime choice with `native` as the off switch | 400 | 1.2, 1.3 | — |
| 1.5 | Collapse gwz-core's CI workflows and checker scripts (26 files) into one shape | 400 | 1.4 | 1.6 |
| 1.6 | Collapse gwz-cli's and gwz-py's gates and CI, with a hosted macOS job for the transport rows | 400 | 1.4 | 1.5, 1.9, 1.10 |
| 1.7 | Repair gwz-core as its gates measure, and the `p1_6_a` defect if 0.5 found one | 400 | 1.5 | 1.8 |
| 1.8 | Repair gwz-cli and gwz-py as their gates measure | 400 | 1.6 | 1.7 |
| 1.9 | gwz-cli pre-release pipeline: cargo-dist builds from a pinned tuple of sibling checkouts instead of crates.io, published as a GitHub pre-release | 400 | 0.4 | 1.4–1.8 |
| 1.10 | gwz-py pre-release pipeline: wheels for three platforms from the same tuple, with the path-dependency check relaxed for pre-releases only, attached to the GitHub pre-release and not sent to PyPI | 300 | 0.4 | 1.4–1.9 |
| 1.11 | Real-Pageant, SSPI and machine-proxy rows on the lab machine; re-measure F3 against 0.10 | 0 | 1.7, 1.8 | 1.12 |
| 1.12 | Phase review, single, on the diffs of 1.1–1.8; release notes that state the Digest gap and main's unshipped changes from 0.9; cut pre.1 on the operator's word | 200 | 1.9–1.11 | — |

### Phase 2: transport out of gwz-core (14 steps) → releasable main

Milestone: gwz-core holds no transport implementation; the transport builds and tests as crates in the
gwz-transport repository (ruling E). Entry: Phase 1 exit. Exit: F5 met; no moved `.rs` file over 1,000 lines; the
gate time of a transport-only change is measured against Phase 0. Kill: step 2.2 reports how many written lines the
boundary needs. If that figure is over 3k, or 2.3 cannot break the back-edges, stop: 1.1.0 ships with the transport
inside gwz-core only on the operator's ruling.

| Step | Goal | Lines | After | ∥ |
|---|---|---:|---|---|
| 2.1 | Walking skeleton of the two-process form on throwaway lanes, four lane-days at most: one SSH fetch and one HTTPS fetch with the core as a child over stdio, on macOS and on Windows. It tries the built shape first (`DriverOnly` core, the `Cli` placement, the `is_cli_context` mode, the byte-stream carrier) and a core that forwards each open to the client's in-process host second. Outputs: which shape Phase 3 builds, a wire note of at most 150 lines, and the list of two-process code that shape uses | 500 (thrown away) | 1.12 | 2.2–2.5 |
| 2.2 | Boundary inventory: every edge between gwz-core and `endpoint`/`transport_host` in both directions, each with a disposition and a line estimate. Known edges: `ModelError`/`ErrorCode` (translated at the boundary, not moved), `RequestMeta` and the capability types, `OperationContext` and the per-host limits, the environment snapshot, the id source, the spawn gate, `workspace_identity`; and from `transport_binding`: `RequestContext`, the typed open failures, receipts, `BlockingStream` | 150 | 1.12 | 2.1, 2.3 |
| 2.3 | Break the `endpoint` → `transport_host` back-edges (`HttpsOpenFailure`, `SshOpenFailure`, the process gate, `MachineProxy`) by moving those types down | 400 | 1.12 | 2.1, 2.2 |
| 2.4 | Contract crate in gwz-transport with the port: one `Connector` covering what `RequestContext` gives the binding today (open a stream for a URL and service with the selected identity and helper permission; finish against cancel; report failure; the opened, facts and receipt observations; typed open failures) | 450 | 2.2, 2.3 | 2.1 |
| 2.5 | Turn the entry around: gwz-core builds its backend from a `Connector` the caller passes; gwz-cli's dispatch and gwz-py's route build the host and pass it in | 450 | 2.4 | 2.1 |
| 2.6 | Delete the two-process code that 2.1's shape does not use, from the list ruling B approved | 150 | 2.1, 2.5 | — |
| 2.7 | Move the shared endpoint plumbing (stream I/O, agent jobs, socket wait, process tree, setup retry and limit) into its own crate | 200 + move | 2.6 | — |
| 2.8 | Move the agent family (codec, socket, pipe, Pageant, source selection) into `gwz-ssh-agent` | 200 + move | 2.7 | 2.10 |
| 2.9 | Move the rest of the SSH half (keys, host keys, connection, pool, worker, passwords) into `gwz-endpoint-ssh` | 300 + move | 2.8 | 2.11 |
| 2.10 | Move the HTTPS connection, backend, TLS and machine-proxy code into its own crate | 200 + move | 2.7 | 2.8 |
| 2.11 | Move the HTTPS auth, worker, pool and SSPI glue into `gwz-endpoint-https` | 300 + move | 2.10 | 2.9 |
| 2.12 | Move the host (session, request, driver, local command, composition, the in-process link) into `gwz-transport-host`, which implements `Connector`; gwz-core keeps the binding, the scope and the setting | 400 + move | 2.9, 2.11 | — |
| 2.13 | Split every moved file over 1,000 lines into files of at most 500 with rust-split; add the DAG check (gwz-transport never depends on gwz-core; gwz-core depends only on the contract crate and the message types) | 200 + move | 2.12 | — |
| 2.14 | Per-crate CI on hosted runners for three platforms; phase receipts; phase review, single; measure the gate time | 200 | 2.13 | 3.1 |

Two lanes run 2.8–2.9 and 2.10–2.11.

### Phase 3: credential-free core child (11 steps) → 1.1.0-pre.3, the first proof

Milestone: client and core as two processes on one machine, on all three platforms, chosen per invocation, with
every credential and connection in the client. The steps are goals that hold for either shape step 2.1 chooses.
Entry: Phase 2 exit; rulings G, H, I, K and L. Exit: F6 met and F3 measured in the child form. Kill: if running
gwz-cli's dispatch in the child needs more than two steps of change outside the new code, or step 3.6 passes twice
its estimate, stop: that is the operator's decision between the report's M3-first order and a narrower proof.

| Step | Goal | Lines | After | ∥ |
|---|---|---:|---|---|
| 3.1 | The wire between child and client, part 1: frames and bounds per 2.1's note, sans-I/O, in its own crate with its kit. New wire code is capped at 1.5k production lines | 450 | 2.14 | 3.3 |
| 3.2 | The wire, part 2: lanes, flow control, cancel and link loss; the kit runs over memory and pipe duplexes | 450 | 3.1 | 3.3 |
| 3.3 | Core role, `gwz core --stdio` in the same executable: read the call, run the operation with no endpoint, send events and the reply. It refuses to start if a credential variable is inherited (`SSH_AUTH_SOCK`, `GH_TOKEN`, `GITHUB_TOKEN`, `GIT_ASKPASS`, `SSH_ASKPASS`, `GCM_*`, `GIT_SSH*`) | 450 | 3.1 | 3.2 |
| 3.4 | No network in the core: every network scheme is bound to the client or refused by name in the core's binding (ruling I), and every git the core spawns runs with protocols, helpers and prompts off | 300 | 3.3 | 3.5 |
| 3.5 | Client role: scrub the environment, spawn the child in its own process group or Job Object, end it on drop, turn Ctrl-C into cancel, and serve its opens | 450 | 3.2 | 3.4 |
| 3.6 | HTTPS through the split, with drain-on-finish against cancel and reuse kept across the boundary. In the built shape this is the missing HTTPS half of the `Cli` placement | 500 | 3.5 | 3.7 |
| 3.7 | Admission in the client: admit an open only for a destination the client derives from the invocation and the workspace manifest (ruling L), and only for the service its verb implies; refuse a host or user that begins with `-`; the client chooses the identity | 450 | 3.5 | 3.6, 3.8 |
| 3.8 | `--core=child` and `--core=inproc` per invocation, with the environment and config forms; a signed commit or tag in the child form is refused by name (ruling H) | 300 | 3.5 | 3.6, 3.7 |
| 3.9 | End-to-end rows in both forms on three platforms: the nine operations over SSH and HTTPS, each auth kind, kill and cancel, link loss mid-fetch and mid-push, admission refusals, the refused-network rows; the lab rows (Pageant, SSPI, proxy) and F3 in the child form | 500 | 3.4, 3.6–3.8 | 3.10 |
| 3.10 | Map each of the 34 open lifetime questions and cancellation designs C and D to a row of 3.9 or to "dropped", in at most 150 lines, for ruling M | 150 | 3.5 | 3.9 |
| 3.11 | Phase review, dual, on the diffs of 3.1–3.7 (wire and secrets); cut pre.3 on the operator's word | 100 | 3.9, 3.10 | — |

### Phase 4: release 1.1.0 (9 steps)

Milestone: 1.1.0 on three platforms. Entry: Phase 3 exit; rulings N, O and P. Exit: F3, F7 and F8 met. Kill: none;
the scope is fixed, and anything new goes to the next release.

| Step | Goal | Lines | After | ∥ |
|---|---|---:|---|---|
| 4.1 | Digest with helper credentials in the HTTPS auth code, in the challenge order of amendment 2 revision 5, with rows on three platforms (ruling J) | 400 | 3.11 | 4.2–4.6 |
| 4.2 | Closure check as a CI test over `cargo metadata` (F7) | 250 | 3.11 | 4.1, 4.3–4.6 |
| 4.3 | The cold-start wait: one full SSH login before other members open | 400 | 3.11 | 4.1, 4.2 |
| 4.4 | The sensitive-metadata allowlist at the generic git error mapping (old D50) | 300 | 3.11 | 4.1–4.3 |
| 4.5 | git `http.proxy` read at the client (old D43/D51) | 300 | 3.11 | 4.1–4.4 |
| 4.6 | Publication preparation: register the crates.io names together, give the path-only crates versions, publish metadata for the fork packages and gwz-git, pin gwz-py to registry versions | 400 | 3.11 | 4.1–4.5 |
| 4.7 | Measurement against 1.0.20 in both forms on three platforms, and a soak run; report the numbers and any gap | 0 | 4.1–4.5 | — |
| 4.8 | Release-gate review, dual; release notes with every behaviour change from 1.0.20; ordered publication within crates.io's new-crate rate limit; the release | 200 | 4.6, 4.7 | — |
| 4.9 | Post-release check on four machines; write the proposal for what follows (§8) | 100 | 4.8 | — |

## 7. Decisions

**Before step 0.2.** The first page is long because it resets scope. Each line can be answered on its own.

| | Decision | Recommendation |
|---|---|---|
| A | Adopt this plan. It retires the open steps of the convergence plan (2.3h–2.3s, 2.4–2.6, R6, 1.8, Phases 3–6) and sets aside the report's M1–M3 order for the transport | yes |
| B | Delete code built for a later release that no request reaches. This needs your ruling under the release-scoped rule. You rule on the exact list step 0.7 produces, before step 1.1; nothing outside that list is deleted. Expected on it: the connection host and factory, the two adapters, gwz-connection `host`/`instance`, `server/`, and whichever two-process code step 2.1 does not use. Proposed to keep, parked for 1.2.0: the listener and address code (`carrier/local/**`). gwz-credential is not touched. Say also whether you want an archive tag made first | delete what the list names; the tag is your call |
| C | main becomes the 1.1 line. 1.0.x hotfixes keep shipping from hotfix branches and are forward-ported | yes |
| D | Release shape: pre.1 in process with the transport on by default and `native` as the off switch; the child form in pre.3; both in 1.1.0. Pre-releases go to GitHub only; crates.io and PyPI at 1.1.0 | yes |
| E | The extracted crates live in the gwz-transport repository beside gwz-connection. This replaces the 2026-09-28 placement in `gwz-core/candidate-crates/`; the root crate stays free of I/O | yes |
| F | Size. (a) Ship about 60k lines of salvaged transport in 1.1.0, outside gwz-core, and make the reduction toward about 31k the first phase after 1.1.0, with the ledger reporting production lines per crate from Phase 2. (b) Reduce before shipping: the report-order path of §3, 120–156 raw lane-days, first pre-release after 58–76. Under (a), salvaged crates may exceed the report's 8k ceiling until that phase | (a) |
| G | 1.1.0's child form proves that the core does not use credentials, not that it cannot reach them: a same-user process can still open the agent, and the child is the same executable as the client. Confinement and a separate core executable come later (report D16) | accept |
| H | A signed commit or tag is refused by name in the child form in 1.1.0. The signing relay comes later (report D9). The in-process form signs as today | accept |
| I | `git://` and `http://` remotes and callers with no host context stay on libgit2's own transports in process, as accepted on 2026-10-02. In the child form they are refused by name, because the core has no network | accept |
| J | Digest on Windows, which 1.0.x serves through WinHTTP and amendment 2 revision 5 kept: build it before 1.1.0 (step 4.1) and state the gap in the pre-release notes, or drop it | build |
| K | gwz-py uses the in-process transport in 1.1.0. Its child form needs a core executable in the wheel and is not in 1.1.0 | accept |
| L | In 1.1.0 the client derives the destinations it admits from the invocation and the workspace manifest. A client-held record that a core cannot widen (report D17) comes with the remote core | accept |
| M | Designs this plan sets aside, to be parked by step 0.1 and closed by step 3.10's mapping: the owner and handle of `GwzConnectionApiContract`, the host parts of `GwzConnectionReuseDesign`, the session host of `GwzCoreSessionDesign`, `GwzSplitCommandChannel`, the server design, the ChildLifetime design, cancellation designs A–D and `GwzLifetimeRequirements` | accept |

Deferrals from the 2026-10-24 finish line, for a yes or no on each line:

| Old row or decision | In 1.1.0 | Proposed |
|---|---|---|
| R2: a long-lived Python `Client` keeps connections across calls | no | 1.2.0 |
| R6: 10,000 operations on one long-lived owner | no | 1.2.0, with R2 |
| R8: two-machine evidence runs | no | with the remote core |
| R9: gwz-git and gwz-credential adopted in production | no | after 1.1.0 |
| Reuse across commands (report D11); the persistent server and the `gwz server` family | no | 1.2.0 |
| The remote core over SSH | no | 1.2.0 |
| Kerberos | no | unchanged from D41 |

**At Phase 4 entry:**

| | Decision | Recommendation |
|---|---|---|
| N | The native libgit2 network route in 1.1.0: keep it as the off switch and for ruling I's routes, or retire it. Retiring needs a probe that libgit2 builds without ssh and https on three platforms, and about three more steps | keep in 1.1.0 |
| O | crates.io (report D23): publish the fork packages under gwz names; say what becomes of the published `gwz-core` crate's API | publish; keep `gwz-core` as it is |
| P | Mixed versions (report D20): accept or change what step 0.9 found about a 1.0.x binary on a workspace a 1.1 binary has used | by 0.9's finding |

## 8. What this plan drops, defers or leaves unchanged

- **Deferred:** the rows in §7's deferral table; the signing relay; OS confinement and a separate core executable;
  gwz-py's child form; the client-held destination record; retiring the native route.
- **Not started here, proposed after 1.1.0:** reducing the transport toward the report's crates (sans-I/O HTTP auth,
  the per-host cap of D10, system OpenSSH with ControlMaster on Unix of D8); the report's M1–M3 (gwz-base, the Git
  ports, the store and merge split).
- **Unchanged from today:** the adaptive connection governor; SSH on libssh2 on every platform, so `~/.ssh/config`
  is still not read; Windows key files limited to unencrypted RSA PEM; repo-local Git configuration as the native
  route reads it; `tests/transport_consumer/candidate/retained_old_generated.rs`, which becomes an ordinary test.
- **Closed by mapping, not by design:** cancellation designs C and D and the 34 open lifetime questions (step 3.10).

## 9. Risks and claims not yet verified

- **The two-process shape.** The built shape lacks HTTPS at the `Cli` placement, the step class that overran four to
  nine times before. The forwarding shape is unbuilt. Step 2.1 tests both on two platforms in four days, and 3.6
  has its own kill.
- **Process-wide state in a child.** libgit2's global timeouts and the spawn gate may not survive a scrubbed child.
  Step 2.1 finds out.
- **The boundary is wider than a byte stream** (§2). Steps 2.2, 2.4 and 2.5 are the likeliest to overrun; the
  Phase 2 kill is computed from 2.2's inventory.
- **Collapsing the gates** puts about 117k lines of candidate tests into every build, on hosted Windows where the
  candidate job was already red. Steps 1.7 and 1.8 have an 800-line budget.
- **main's unshipped changes** ship for the first time in pre.1. Step 0.9 lists them.
- **`p1_6_a`** may be a real reuse defect. Step 0.5 decides, and F4 holds the release on it.
- **The Windows lab slot** stays a single queue. Phases 1 and 3 each need Pageant, SSPI and proxy rows there.
- **Speed** was never strictly inside the old release rule and has not been measured since the pool changed.
- **Estimates** are unmeasured (§1).

## 10. Sources

Controlling inputs: the operator's goal of 2026-10-24 (convergence plan §1), the operator's inputs of 2026-11-05
(report §2), `build-targets/tools/checkpoint-2026-11-05.md`, and the standing rules in AGENTS.md and
AgentProcessRules.md. The five read-only digests, the three path proposals, the judges' scores and the two reviews
of revision 1 are in `build-targets/revival-plan-evidence/` (outside the workspace, produced 2026-12-06).

## 11. Review of revision 1 and what changed

Both reviews returned NO-GO. Accepted and applied:

| Finding | Change |
|---|---|
| The live/unreached boundary was wrong: `DriverOnly` is unreached, `CarrierLink::in_process` and `cli_placement`'s dispatcher are live, `TransportPlacement::Cli` is public protocol, and a credential-free core mode already exists | §2 corrected; the skeleton (2.1) tries the built shape first; deletions come only from step 0.7's list |
| Extraction is an entry inversion and a wide boundary, not a move | steps 2.2 (inventory with a computed kill), 2.4 and 2.5 |
| Release path incomplete: more unpublished crates; two different pipelines | §2; steps 1.9, 1.10, 4.6, 4.8; gwz-git and git2-rs in scope for metadata |
| Deletion steps were not independent; gwz-core's CI and scripts were not covered | steps 1.1–1.5 |
| The child runs the same executable, so the closure row described the crate, not the process | F7 and ruling G reworded; gwz-py's child form deferred (ruling K) |
| Digest on Windows dropped silently | §1, §2; ruling J; step 4.1 |
| Unbound routes ran on the native transport unstated | §2; step 0.8; ruling I; F2 |
| Deletions beyond the named list; gwz-credential both deleted and deferred | ruling B rules on an exact list; gwz-credential untouched |
| Accepted designs retired without a ruling | ruling M; step 3.10 |
| The stop reason was restated instead of answered | §3; ruling F as a costed choice |
| Old rows R3–R6 and the phases of R1 missing | F3, F4, F6; §7's deferral table |
| One blanket scope ruling; report decisions used without rulings | per-line deferrals; rulings L, O, P |
| Cost shown only at the low multiple; one speed figure omitted | §1, §2, §3 |
| No review steps in Phases 1 and 4; lab rows missing in Phase 3; bundled steps; unmeasurable kills | steps 1.12, 2.14, 3.9, 4.3–4.5, 4.8; kills and rules 1, 2 and 9 reworded |
| The skeleton ran on macOS only and in parallel with the moves it conflicts with | step 2.1 on two platforms, before the moves; 2.6 before 2.7 |

Not applied: moving the port definition ahead of pre.1. pre.1 ships the seam the code already has, including the
credential-free core mode; naming the port first would delay the first release by two steps for no user-visible
gain. The probe of libgit2 without ssh and https was dropped from Phase 0 because ruling N's recommendation keeps the
native route in 1.1.0; it returns if the operator rules to retire it.
