# Removing the transport from main: scoping

Date: 2026-12-20. Status: **scoping for the operator's decision; it changes no code, plan or design.** The operator
asked (2026-12-20) what rolling back only the transport on main would take, as the start of building it again later
as small crates. This document says what comes out cleanly, what comes out with bounded edits, what is woven into the
shipped build, and which choices are the operator's.

Method: five read-only mapping agents (gwz-core residue; gwz-cli and gwz-py; tooling, CI and documents; shared-code
changes; main against the 1.0.x line), one trial cut in a scratch copy with a compile after each step, and a skeptic
who tried to refute every "removable" verdict. Nothing in the workspace was changed. Evidence, logs and the scratch
tree are in the lane owner's `build-targets/cut-scoping/` (`level1.md`, `level2.md`, `skeptic.md`, the five
`*.json` maps, and `ws/`, the cut tree with a scratch history per repository).

## 1. Answer in one page

1. **The flag cut is clean, and it was measured.** Deleting everything that compiles only with
   `--cfg gwz_transport_candidate` removes **622 files and 182,790 lines** from gwz-core (about 66k production and
   116k test), 752 lines in 10 files from gwz-cli and 117 lines in 4 files from gwz-py. After it the ordinary
   `cargo check --lib --tests` passes with 0 errors and 0 new warnings in all three, and gwz-core's lock file drops
   from 340 packages to 174. This was compiled on macOS only; Windows and Linux are not yet proven.
2. **What the flag cut breaks is tooling, not code.** Seven source gates fail afterwards, and the Windows receipt
   tooling stages its builds through `tests/transport_backend/prepare.py`. The gates and scripts need rewriting, not
   deleting: about 14.7k lines of scripts, inventories and workflows exist only for the candidate, and the release
   gate (`run_tests.py`) starts some of them.
3. **About 9-11k production lines of transport-serving code sit in the ordinary build and come out with bounded
   edits**: the session host and its three crates, the member lock manager and its plumbing, `transport_scope`, a
   29-line binding stub. All of it is inert in the shipped build.
4. **Three things are woven in and are decisions, not deletions**: the wire protocol (gwz-core links gwz-transport
   in every build for its CBOR runtime and 42 protocol types), gwz-sspi (an unconditional dependency of gwz-cli and
   gwz-py that no 1.0.x release has), and gwz-py's rebuilt call path with new public API.
5. **main's ordinary build is not the released product.** Besides the transport it carries about 20k production
   lines of non-transport work that has never shipped (the gwz-git boundary, native commit and tag, the libgit2 fork
   in place of crates.io `git2`), and three defaults a user can see moved during the programme (section 5).
6. **Cut from main; do not restart from 1.0.21.** The hotfixes main lacks are small and the largest is already
   ported and reviewed. Restarting from the release line would mean re-deriving 30k or more lines of non-transport
   work that is interleaved with the transport across 603 commits.
7. **A correction to the earlier status report:** "nothing landed on main since 2026-11-05" is true of gwz-core
   (`74d09b65`) and gwz-transport (`92b8923`) only. gwz-cli main is `772c620` and gwz-py main is `cd375ba`: both took
   the 1.0.21 Windows key-exchange fix on 2026-12-09.

## 2. Level 1: the flag cut (clean)

| Removed | Files | Production | Test |
|---|---:|---:|---:|
| gwz-core `src/transport_host` | 192 | 22,001 | 38,470 |
| gwz-core `src/git/endpoint` | 362 | 40,491 | 58,330 |
| gwz-core `src/server` | 7 | 271 | 1,846 |
| gwz-core `src/transport_setting*` | 10 | 838 | 2,360 |
| gwz-core `src/session_host/served/{lane,stream}*` | 4 | 727 | 55 |
| gwz-core gitbackend candidate test files | 10 | 0 | 1,981 |
| gwz-core `tests/transport_backend`, `tests/transport_consumer` | 37 | - | 12,337 |
| gwz-core flag arms in 11 surviving files (28 `cfg_if` blocks) | - | 1,040 | - |
| gwz-core `Cargo.toml` candidate tables, `build.rs` line | - | 105 | - |
| gwz-cli flag arms (10 files) and 3 orphaned test files | 13 | 752 lines in all | 431 |
| gwz-py native flag arms (4 files), `route/transport*` | 6 | 454 | 295 |

Every flag site is a `cfg_if` block with an else arm, so the strip is mechanical (the trial used a 100-line script).
In the default fake-git mode the cut tree's library tests give 2,207 passed and 119 failed; all 119 are the
`merge::v1_lifecycle` tests that need the real-git runner mode, where that module's 348 tests pass. The baseline
suite was not run for comparison, so this is "no new failure seen", not a proven equal result.

Also wholly transport and removable with this level: gwz-transport's `crates/gwz-connection` (20.2k lines, candidate
only), the gwz-credential repository (6.1k lines, no consumer), the Transport candidate workflows in three
repositories, the candidate-shape checks and their inventories (about 12k lines), and gwz-py's
`build_candidate_extension.py`.

## 3. What the flag cut breaks: gates and release tooling

- **Seven gates fail after the cut**: `check_candidate_switches` (31 findings), `check_windows_parity` (413),
  `check_process_globals` (8 stale allowlist rows), `check_spawn_gate_minting`, `check_carrier_peer_rule`,
  `check_driver_only_boundary`, and one non-transport gate, `check_checked_artifact_boundaries`, whose pinned
  inventory names 25 edges in the deleted trees.
- **`scripts/run_tests.py` is the release gate** and starts three of the transport checks; it has 52-63
  transport mentions to edit.
- **The Windows receipt tooling must be rewritten, not deleted.** `windows_lane_check.py` builds two shapes and
  stages both through `tests/transport_backend/prepare.py`; `check_windows_receipts.py` triggers on `Cargo.toml`
  and `Cargo.lock`, which the cut itself edits. So the cut needs a Windows receipt from tooling it would remove.
  The lane owner's `remote-gates.zsh`, `merge-chain.zsh` and `prepush-core.zsh` need the candidate shape dropped.
- **gwz-core workflows** check out gwz-transport and gwz-sspi beside gwz-core; only the gwz-sspi half can go while
  the gwz-transport dependency stays (section 4.1), and gwz-cli reads gwz-core's sspi pin for its own build.

## 4. Level 2: transport-serving code in the ordinary build

Each step below was removed alone from the level-1 tree and compiled.

| Item | Production / test | Result of the trial | Verdict |
|---|---:|---|---|
| `src/session_host` (rest) | 2,552 / 2,210 | 2 errors, both a 5-line `From` impl that `memberlockmanager.rs` needs; with it moved, clean. gwz-py imports one 5 s constant | cuts with edits (about 4 files, under 30 lines) |
| `crates/session-channel` | 834 / 1,544 | clean together with `session_host` | cuts with edits (plus Bazel files, `run_tests.py` `SESSION_CRATES`, `check_crate_versions.py`, an inventory) |
| `crates/session-host`, `crates/session-contract` | 4,406 / 2,775 | held by the member lock manager, which uses their `CancellationToken`, `Refused` and `CallControls` | goes only with the member lock manager |
| Member lock manager and `MemberSteps` plumbing | 316 / 1,090 | not compiled away in the trial. Inert: each call makes its own manager for distinct members, so it never waits. 63 references in about 12 `workspace_ops` files, 9 `enter` sites | cuts with edits (about 250-350 changed lines; three test files go) |
| `src/transport_scope*.rs` | 96 / 280 | clean in gwz-core and gwz-cli; gwz-py's ordinary native route imports it (2 files, about 10 lines) | cuts with edits |
| `gitbackend/transport_binding.rs` | 29 / 0 | 5 errors; its 9 call sites in 5 files read constants | cuts with edits (about 40 lines), or keep as the seam for the restart |
| `validate_transport_scope` | 10 call sites | a no-op in the ordinary build | cuts with edits |
| `src/workspace_identity.rs`, `src/git/regular_file.rs` | about 570 | one residue caller each | goes with the items above; the Windows branch needs a receipt |
| `gitbackend/transport_observations`, `transport_support`, `identity` | 1,117 / 0 | 24-29 errors in 9 files: they exist at v1.0.17 and serve the libgit2 route | **keep** |
| `src/git/spawn_gate` | 680 / 504 | 5-13 errors: wired into `gwz log` and commit and tag | **keep**, or trim 150-250 dead lines |
| `crates/ids`, `operation_context` | 495 / 196 | used by durable writes, merge and artifacts | **keep** (not transport) |

Ordering constraint: the unlanded 1.0.19 forward-port (lane `fwd-1019n`) edits 8 of the files that carry the member
lock plumbing. Whichever lands second is redone against the other.

### 4.1 Woven in: the wire protocol and gwz-transport

Removing gwz-core's gwz-transport dependency gives 49 errors: 42 in `src/protocol/generated.rs` (re-exported
transport types; `Envelope` sits in `RequestMeta` and `ResponseMeta`), one for `pub use gwz_transport::cbor`
(gwz-core's own 610-line `cbor.rs` was deleted on 2026-10-25), and six that follow. The schema is composed from
gwz-transport's export by digest. The additions since v1.0.18 are all transport: error codes 73-86, placement,
attachment and `max_retries` fields, the session methods, `SessionLimits`.

- **No released client has any of it.** v1.0.18 to v1.0.21 end at error code 72, so removal breaks no released
  1.0.x client. The v1.0.18 schema reproduces the additive pin `4d377a49`, which is the acceptance test for a revert.
- **Reverting costs a regeneration** across gwz-core (`generated.rs`, the corpus), gwz-py (`api.py`, `gwz.ir.json`,
  about 12k generated lines, the drift projections, and 31 test files that name the fields) and the documents; a
  few ordinary sites use the new codes (`merge/validate.rs`, gwz-py's `Cancelled`, gwz-cli test g15).
- **Keeping it** means gwz-transport's root crate (16.8k lines, no dependencies) stays as the protocol and CBOR
  library, with its commit pin, digest check and sibling checkout in every CI job.

### 4.2 Woven in: gwz-sspi in gwz-cli and gwz-py

Both depend on gwz-sspi unconditionally and run its worker dispatch at start-up (`worker_host.rs`, 196 and 226
lines); only flagged code uses the result. Around it: gwz-cli's `build.rs` fingerprinting, `self_provision.rs`,
`build_sspi.py`, release-script lines and a test; gwz-py's build backend is `sspi_backend` (183 lines) where 1.0.21
uses plain `maturin`, plus `publish.yml` and release pins. No 1.0.x release has any of this. crates.io has gwz-sspi
0.1.1 while both pin `=0.1.2`.

### 4.3 Woven in: gwz-py's call path

gwz-py's ordinary call path was rebuilt for the transport and is on main only: `client_host.rs` and
`client_host/operations.rs` (about 760 lines), `bridge.py` (+214) and `client.py` (+195), new public API
(`TransportCleanup`, `Client(max_connections_per_host=)`, `Client.close`, `cancel_operation`, `release_operation`,
`GwzError.operation_id`), two documents and six test files.

## 5. What main's ordinary build already changed (not behind the flag)

| Change | Released 1.0.x | main | Note |
|---|---|---|---|
| SSH stall timeout default | 3 s | 9 s | the released values survive only inside a flagged arm |
| `--jobs` default | 50 | 100 | ungated constant, changed 2026-09-23 |
| `--max-per-host` default | 8 | 32 | so the libgit2 route would open 32 connections per host |
| Help text and `docs/CLI.md` | old numbers | new numbers; the ordinary `--ssh-timeout` help also names `--max-retries`, which exists only in the candidate | |
| libgit2 | crates.io `git2 0.21` | the fork `gwz-git2` with vendored libgit2 | switched by a transport commit; the family import now relies on the fork's local-fetch fix |
| Native-route behaviour | - | judged URLs, observation classes, URL-password and known_hosts parity, copied member errors, `caller_directory` strictness | shipped-path changes; revert only per commit |

So a flag cut alone would ship the libgit2 route at 100 jobs, 32 connections per host and a 9 s limit.

**Must not be touched by a transport rollback** (non-transport work on main since 1.0.17, about 19.6k production
and 11.9k test lines in gwz-core `src`, none of it released): the gwz-git adoption and the gwz-git repository (9.7k
lines), native commit and tag, the libgit2 fork's local-fetch fix and the removal of the `git fetch` fallback,
the receiver-only family merge, taut 0.10, removal of the dead V0 runtime, gwz-ids, the process-globals ratchet, the
characterization tests. After the flag cut gwz-core still differs from v1.0.18 by +30,589 / -6,969 lines in about
350 files.

## 6. The base: cut main, or restart from 1.0.21

| | A: cut the transport out of main | B: new main from the 1.0.21 line |
|---|---|---|
| Work | the cuts above, then forward-port the hotfixes | re-apply main's non-transport work by theme |
| Size | hotfixes are small: core 1.0.19 is one fix (31 files, mostly tests), core 1.0.20 a 19-line template edit; the 1.0.19 port is built and reviewed in lane `fwd-1019n` (its Linux and Windows gates are owed). gwz-cli's 1.0.19/1.0.20 changes (about 109 source lines) conflict by hand in 7 files; gwz-py conflicts only in `Cargo.toml` and the lock | 30k lines or more, interleaved with the transport across 603 commits, and reconciled with the rewritten 1.0.19 pull flow |
| Risk | the woven-in items of section 4 | losing or mis-porting unreleased work; much larger |

The evidence favours A. Port the hotfix fix commits, not the release tags: a trial merge of gwz-cli v1.0.21 silently
takes `gwz-core = "=1.0.20"` from the release commit.

## 7. Found on the way (not caused by the cut)

- **main cannot be released by its own script**, with or without the cut: `release.py` refuses external path
  dependencies, and main has `git2`, `gwz-git`, `gwz-transport` and dev `libgit2-sys` as sibling paths.
- **crates.io lacks what main pins**: gwz-git2, gwz-libgit2-sys, gwz-git and gwz-transport exist only as
  `0.0.0-bootstrap.1`. A release from main would also publish gwz-ids and the three session crates as permanent
  new names.
- `tests/transport_native` (3,513 lines) is not behind the flag and no CI job runs it. It is the only proof of the
  libgit2 fork's per-remote binding and local-fetch fix. After the cut nothing calls the per-remote binding, but
  the shipped path still needs the local-fetch fix.
- Bazel: the root and gwz-core Bazel files name the session crates but wire neither gwz-git nor gwz-transport, so
  Bazel does not appear to track main.

## 8. Decisions for the operator

| | Decision | Recommendation |
|---|---|---|
| 1 | Base: A (cut main) or B (restart from 1.0.21) | A |
| 2 | Depth: flag cut only; or also the level-2 residue (session host and crates, member lock manager, `transport_scope`, the binding stub) | both: the residue is inert, and leaving it keeps 9-11k lines and three unpublished crate names for no behaviour |
| 3 | Wire protocol: revert to the v1.0.18 schema and a local CBOR (drops gwz-transport from the ordinary build), or keep the additions as inert data and gwz-transport's root crate as the protocol library | operator's call. Reverting is the true rollback and frees the numbers for a clean restart; keeping is far less work now |
| 4 | gwz-sspi in gwz-cli and gwz-py: remove the dependency, the worker dispatch and the `sspi_backend` build backend | remove: no release has it and only flagged code uses it |
| 5 | gwz-py's rebuilt call path and its new public API: keep as the cancellation surface on the native route, or revert to the 1.0.21 path | operator's call; it is unreleased API |
| 6 | Defaults: restore 3 s / 50 / 8, or keep 9 s / 100 / 32 on the libgit2 route | restore: the new numbers were chosen for the pooled transport |
| 7 | Native-route rework and the libgit2 fork | keep; they are shipped-path fixes the family import relies on |
| 8 | Order with the 1.0.19 forward-port | land the port first (it is finished and reviewed), then cut on top of it |
| 9 | Gates: delete the candidate-only checks; rewrite the Windows receipt and Linux gate tooling for one build shape; keep the Windows receipt rule for ordinary Windows-only changes | yes |
| 10 | The repositories gwz-transport (`gwz-connection`), gwz-sspi and gwz-credential, `tests/transport_native`, and the per-remote patch on the git2-rs fork: keep as reference for the restart, detach from the workspace, or delete | keep as reference, unlinked from the build |
| 11 | Documents: move the transport, connection, session, lifetime and cancellation documents (about 23 active files and 7.5k lines, plus the lifetime group of about 8k) to `dev-docs/history/` | yes, as one movement-only change |

**Rulings, operator, 2026-12-20:** "cut both, revert the protocol, restore the defaults". That rules decision 2
(both levels), decision 3 (revert to the v1.0.18 schema) and decision 6 (3 s / 50 / 8). The other eight are open.
The plan that follows from the rulings is `GwzTransportRemovalPlan.md`.

## 9. Limits of this pass

- The trial compiled the ordinary shape on macOS with Rust 1.95.0 only. No Windows or Linux compile of the cut
  exists, and the full test suite was not compared against a baseline run.
- The member lock manager removal and the protocol revert were sized by reading, not by doing; the type errors
  behind the first import errors were not measured.
- Line splits between production and test follow file naming; they reproduce the earlier authoritative figures for
  the big trees but are estimates for mixed files.
- The trial's gwz-py check covered the native crate, not the Python package or its tests.
