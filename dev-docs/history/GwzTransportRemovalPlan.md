# Removing the transport from main: plan

Date: 2026-12-20. Status: **DRAFT plan for the operator's approval. It authorizes nothing; no step has started.**
Not reviewed. Source: `GwzTransportRemovalScoping.md` (the measurements and section numbers cited below are its).

## 1. Rulings and assumptions

Operator, 2026-12-20: "cut both, revert the protocol, restore the defaults".

| Scoping decision | Ruling |
|---|---|
| 2 Depth | **Ruled: both.** The flag cut and the inert residue |
| 3 Wire protocol | **Ruled: revert** to the v1.0.18 schema; gwz-core stops depending on gwz-transport |
| 6 Defaults | **Ruled: restore** 3 s / 50 jobs / 8 per host |

The plan also needs the decisions below. None is ruled. Each is written in at its recommended answer and marked
where it first matters, so a different answer changes named steps only.

| Scoping decision | Assumed | First needed |
|---|---|---|
| 1 Base | cut main (the ruling presupposes it) | Phase 0 |
| 8 The 1.0.19 forward-port | land it before the residue cut. The standing instruction is not to land it without the operator's word | step 0.3 |
| 9 Gates | delete candidate-only checks; one-shape Windows and Linux tooling; keep the Windows receipt rule | step 0.4 |
| 11 Documents | move the transport document group to `dev-docs/history/parked/`, unchanged | step 0.1 |
| 4 gwz-sspi | remove from gwz-cli and gwz-py | steps 3.5, 3.6 |
| 5 gwz-py call path | **follows from the three rulings**: back to the 1.0.21 path. What it stands on all goes (`session_host`, `transport_scope`, the `Cancelled` code, `Envelope`), and on the libgit2 route `cancel_operation` can only refuse | steps 3.6, 3.7 |
| 7 Native-route rework, libgit2 fork | keep | never touched |
| 10 gwz-transport, gwz-sspi, gwz-credential, `tests/transport_native` | keep as reference, registered, with nothing depending on them | step 5.1 |

## 2. Scope

- **Deliverable:** main of gwz-core, gwz-cli and gwz-py with no transport: no `gwz_transport_candidate` flag, no
  transport-serving residue, the v1.0.18 wire schema, the released defaults, and gates and CI that pass on macOS,
  Linux and Windows for one build shape.
- **May change:** gwz-core, gwz-cli, gwz-py (source, tests, scripts, workflows, documents); the root repository
  (`dev-docs/`, `Cargo.toml` exclude list, lock records); the lane owner's `build-targets/tools/`.
- **Reference only, not edited:** gwz-transport, gwz-sspi, gwz-credential, gwz-git, the git2-rs fork, taut.
- **Must not be touched** (scoping section 5): the gwz-git adoption, native commit and tag, the libgit2 fork and its
  local-fetch fix, the receiver-only family merge, taut 0.10, gwz-ids, the process-globals ratchet, the
  characterization tests, and the native-route rework.
- **Not in this plan:** rebuilding the transport as small crates; making main releasable (path dependencies,
  crates.io bootstrap versions, Bazel). Section 6 lists these as findings.

## 3. Rules for every step

- One lane per step (`new-lane.zsh`), at most three compiling lanes at once, landed serially with `land-lane.zsh`.
- Every commit passes `check_lane_commits.sh`, so a check and the code it polices leave in the same commit or the
  check leaves first.
- Gates per step: macOS; Linux (WSL on dabeest); a Windows receipt when the step changes Windows-only code,
  `Cargo.toml` or `Cargo.lock`, taken again on the merged commit. `run_boundary_job.py` before a gwz-core push, CI
  read after it.
- Review: one review per phase. Steps 4.3 and 4.4 change the wire format and get the dual peer-blind review
  (Consistency and Safety).
- The 500-line aim counts hand-edited lines. Deleted trees and regenerated files are counted separately.
- Dead code a step exposes is removed in that step once proven dead.

## 4. Phases

Six phases, 27 steps. A phase is a milestone: main is green on three platforms at the end of each.

### Phase 0: ground (5 steps). Milestone: main carries the released fixes, has a measured baseline, and its gates no longer need the candidate

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 0.1 | Record the rulings in the scoping document. Move the transport, connection, session, lifetime and cancellation document group (50 active files; the revival plan, the scoping document and this plan stay) to `dev-docs/history/parked/`, contents unchanged, one movement-only commit. Park `GwzTransportReleaseConvergencePlan.md` and re-point `CurrentProgramCheckpoint.md` at this plan | movement only; about 20 edited lines | decision 11 |
| 0.2 | Baseline: run the full gate on today's main on macOS, Linux and Windows and file the results as the comparison for every later step. The scoping pass had none | no code | - |
| 0.3 | Land lane `fwd-1019n` (the reviewed 1.0.19 forward-port): rerun `merge-chain.zsh`, take the owed Linux run and Windows receipt, land, dispose `fwd-1019m` and `fwd-1019` | no new code | decision 8 |
| 0.4 | One-shape gate tooling: `windows_lane_check.py` builds the ordinary shape without `tests/transport_backend/prepare.py`; `check_windows_receipts.py` triggers on ordinary Windows roots; `remote-gates.zsh`, `merge-chain.zsh`, `prepush-core.zsh` drop the candidate shape | about 400 | decision 9 |
| 0.5 | Port the fixes main lacks: gwz-core 1.0.20 (a 19-line template edit); gwz-cli 1.0.19 and 1.0.20 fix commits (about 109 source lines, conflicts by hand in 7 files). Port fix commits, never release commits or tags | about 150 | - |

0.1, 0.2 and 0.5 are independent. 0.4 lands before any step of Phase 1, because the cut needs a Windows receipt
from tooling that today stages through a folder the cut deletes.

### Phase 1: the flag cut (5 steps). Milestone: `gwz_transport_candidate` exists nowhere; this is the part the trial cut measured clean

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 1.1 | gwz-core: retire the candidate-only checks while the code they police still exists: the candidate clippy, switch, carrier-peer, driver-only, spawn-gate-minting and Windows-parity checks with their tests and inventories; their lines in `run_tests.py`, `check_lane_commits.sh` and the boundary workflow; delete `transport-candidate.yml` | about 9k lines deleted; about 200 edited | 0.4 |
| 1.2 | gwz-core: the cut. Delete `src/transport_host`, `src/git/endpoint`, `src/server`, `src/transport_setting*`, `src/session_host/served/{lane,stream}*`, the gitbackend candidate tests, `tests/transport_backend`, `tests/transport_consumer`; strip the 28 `cfg_if` candidate arms in 11 files (the trial's script, then read every edited block); candidate tables in `Cargo.toml`, the `build.rs` line, the lock. Same commit: the 8 stale process-globals rows and the 25 checked-artifact edges | 622 files, 182,790 lines deleted; about 300 edited | 1.1 |
| 1.3 | gwz-cli: strip the flag arms (10 files), delete the 3 orphaned test files, the switch inventory and its test, the check-cfg line, the candidate CI jobs | 752 lines deleted; about 100 edited | - |
| 1.4 | gwz-py: strip the flag arms (4 files), delete `route/transport*`, `build_candidate_extension.py`, the candidate tests and inventory, `transport-candidate.yml`; edit `test_ci_workflows.py`, `run_tests.py --candidate` | about 2,400 lines deleted; about 150 edited | - |
| 1.5 | Phase gate: three platforms against the 0.2 baseline, CI read on all three repositories, one review of the phase | no code | 1.2, 1.3, 1.4 |

1.3 and 1.4 run beside 1.1 and 1.2: the trial showed both repositories check clean against either gwz-core.

### Phase 2: the released defaults (2 steps). Milestone: the three numbers and their help text match 1.0.21

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 2.1 | gwz-core: `DEFAULT_SERVER_TIMEOUT_MS` 9000 to 3000, `DEFAULT_JOBS` 100 to 50, `DEFAULT_MAX_PER_HOST` 32 to 8, and the tests that name them | about 60 | 1.2 |
| 2.2 | gwz-cli: the 9 s fallback in `lib.rs`, the help constants, the `--max-retries` sentence in the `--ssh-timeout` help; regenerate `docs/CLI.md`; tests g00 and g09. gwz-py: `cli_shared.py` help, the `Client` docstring, the README | about 150 plus the regenerated file | 1.3, 1.4, 2.1 |

Acceptance: the help text for `--ssh-timeout`, `--jobs` and `--max-per-host` is byte-equal to v1.0.21's.

### Phase 3: the inert residue (8 steps). Milestone: no session host, session crates, member lock manager, `transport_scope`, binding stub or gwz-sspi in any ordinary build

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 3.1 | gwz-core: remove the member lock manager and the `MemberSteps` plumbing: 9 `enter` sites and 63 references in about 12 `workspace_ops` files, `PreflightPorts`, the four `*_with_member_steps` splits, `memberlockmanager.rs`, `membermutationguard.rs`, `workspace_identity.rs`, `check_member_step_boundary.py`, three test files | about 350 edited; about 1,500 deleted | 0.3 (it edits 8 of the same files) |
| 3.2 | gwz-py native, first half: stop importing gwz-core's `session_host` and `transport_scope` (`client_host.rs`, `route/native.rs`; about 10 lines), so 3.3 and 3.4 cannot break it | about 30 | 1.4 |
| 3.3 | gwz-core: delete `src/session_host` and the crates session-host, session-contract and session-channel; manifest, workspace members, Bazel files, `SESSION_CRATES` in `run_tests.py`, `check_crate_versions.py`, the lock files of all three repositories | about 15k lines deleted; about 120 edited | 3.1, 3.2 |
| 3.4 | gwz-core: delete `transport_scope*.rs` and the no-op `validate_transport_scope` at its 10 call sites; inline the 29-line `transport_binding.rs` stub at its 9 call sites; delete gwz-cli's `src/tests/transport_scope.rs`. Then remove what this leaves dead: the `par_map_per_host_with_cancel` variant and its tests, `regular_file.rs` if uncalled, the unused spawn-gate lines, the git-daemon relay fixture | about 250 edited; about 1,200 deleted | 1.2, 3.2 |
| 3.5 | gwz-cli: remove gwz-sspi: the dependency, `worker_host.rs`, the start-up call, the `build.rs` fingerprint, `self_provision.rs`, `build_sspi.py`, `docs/HostPackaging.md`, its test, the release-script lines, the sibling checkouts in CI | about 600 lines in 10 files, mostly deleted | 1.3, decision 4 |
| 3.6 | gwz-py native: back to the 1.0.21 call path. Delete `client_host.rs`, `client_host/operations*.rs`, `worker_host.rs` and the `sspi_worker_descriptor` export; build backend back to plain `maturin`; drop the gwz-sspi and tokio dependencies. Keep main's non-transport native work (commit, tag, the partial and failed errors) | about 1,500 deleted; about 250 edited | 3.2, decisions 4 and 5 |
| 3.7 | gwz-py Python: `bridge.py` and `client.py` back to the 1.0.21 shape for the removed API (`TransportCleanup`, `Client(max_connections_per_host=)`, `Client.close`, `cancel_operation`, `release_operation`, `GwzError.operation_id`); the six test files, the two documents, `publish.yml`, `package-smoke.yml`, the release pins | about 400 edited; about 1,200 deleted | 3.6 |
| 3.8 | Phase gate: three platforms, CI read, one review; `cargo tree` in each repository names no session crate and no gwz-sspi | no code | 3.3 to 3.7 |

3.1 is sized by reading, not by compiling (scoping section 9): its first act is a compile of the removal, and if
the type errors behind the imports exceed the estimate the step is split before it continues.

### Phase 4: the protocol revert (5 steps). Milestone: the schema is v1.0.18's, the additive pin `4d377a49` is reproduced, and nothing in an ordinary build links gwz-transport

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 4.1 | Feasibility, in a scratch lane, before anything is edited for real: regenerate the v1.0.18 `gwz.taut.py` with today's generator (taut-proto 0.10.0; v1.0.18 used 0.9.1) and run v1.0.18's `check_log_additive.py`. Settle the CBOR runtime: gwz-transport's 705-line `cbor.rs` copied into gwz-core, or v1.0.18's own 610-line file brought up to the 0.10 decode API. File the result and the exact list of ordinary sites that name a removed code, field or type | no landed code | Phase 3 |
| 4.2 | gwz-core: remove the ordinary uses the list from 4.1 names: the `max_retries` refusal in `merge/validate.rs`, the placement refusal, codes 73 to 86 in `model/error_code.rs` and `protocol/convert.rs`, the capabilities extras; gwz-cli test g15 and `docs/MachineOutput.md` | about 200 | 4.1 |
| 4.3 | gwz-core: the revert. `gwz.taut.py` to the v1.0.18 schema without the owner composition and its digest; local `src/cbor.rs`; regenerate `generated.rs`, the corpus and vectors; `tests/protocol.rs`; `docs/MessageCatalog.md`; `check_log_additive.py` to its v1.0.18 form; `regen.py`; drop the gwz-transport dependency from `Cargo.toml` and the lock; decode call sites in about 14 files. **Dual review** | about 450 edited plus one 600 to 700 line file; regenerated output apart | 4.2 |
| 4.4 | gwz-py: regenerate `api.py` and `gwz.ir.json` (about 12k generated lines); delete the five projection tables in `check_protocol_drift.py`; the 31 test files that name removed fields; `codec.rs`. gwz-cli: any packaged protocol copy and its documents. **Dual review**, with 4.3 as one object | about 450 edited; regenerated output apart | 4.3 |
| 4.5 | CI and pins: remove the gwz-transport and gwz-sspi sibling checkouts from the gwz-core, gwz-cli and gwz-py workflows; delete `.github/gwz-transport.commit`, `gwz-sspi.commit`, `gwz-py.commit`; the pin check and the two transport flags in `run_tests.py`, their tests, `release.py`; the root `Cargo.toml` exclude lines | about 250 | 4.3, 4.4 |

Acceptance for the phase: v1.0.18's `check_log_additive.py` and gwz-py's 1.0.21 drift check both reproduce
`4d377a49` with no projection; a 1.0.21 client and the new build exchange every request of the corpus.

### Phase 5: close-out (2 steps). Milestone: the workspace says what it is, and the proof is filed

| Step | Goal | Size | Depends on |
|---|---|---|---|
| 5.1 | Proof on the final commits, three platforms and CI: no source, manifest, script or workflow in gwz-core, gwz-cli or gwz-py names `gwz_transport_candidate`, `gwz_transport`, `gwz_sspi` or `session_host`; `cargo tree` agrees; the Phase 2 and Phase 4 acceptances still hold; the gate results set against the 0.2 baseline | no code | Phase 4 |
| 5.2 | Records: `CurrentProgramCheckpoint.md`, a dated note in gwz-transport, gwz-sspi and gwz-credential that nothing builds against them (their own repositories, so this needs the operator's word: they are reference-only here), the lane owner's checkpoint | about 60 | 5.1, decision 10 |

## 5. Order and parallel work

```text
0.1  0.2  0.5        (independent)
0.4 -> 1.1 -> 1.2 -> 2.1 -> 2.2
       1.3  1.4      (beside 1.1 and 1.2)
0.3 -> 3.1 -> 3.3
1.4 -> 3.2 -> 3.3, 3.4, 3.6 -> 3.7
1.3 -> 3.5
Phase 3 -> 4.1 -> 4.2 -> 4.3 -> 4.4 -> 4.5 -> Phase 5
```

Phases 1 and 2 do not wait for decision 8. Only step 3.1 needs the forward-port landed first.

## 6. Risks, and what this plan leaves alone

- **Two steps are sized by reading:** 3.1 (member lock manager) and 4.3 (the revert). Each starts with a compile or
  a feasibility run and is split if it comes out larger.
- **The generator moved.** v1.0.18 was generated with taut-proto 0.9.1 and main with 0.10.0. If 0.10.0 cannot
  reproduce the pin from the v1.0.18 schema, step 4.1 stops the phase and the question comes back to the operator.
- **gwz-py's native tree mixes transport and kept work** (`operations.rs`, `dispatch/mod.rs`, `error.rs`), so 3.6
  is an edit against 1.0.21 by file, not a checkout of the release.
- **The open CI failure** on gwz-core `91a584ee` (a Windows row in `git::endpoint::ssh_tests::reuse_auth`) is in a
  tree step 1.2 deletes. It is not investigated.
- **Document cap.** Root `dev-docs/` had 79 active files against the cap of 75 before this plan, which makes 80. Step 0.1
  brings it to 30.

Found on the way, outside this plan, each needing its own decision:

1. main cannot be released by `release.py` while it has sibling path dependencies (`git2`, `gwz-git`,
   `libgit2-sys`). After Phase 4 the gwz-transport one is gone; the others remain.
2. crates.io holds only `0.0.0-bootstrap.1` for gwz-git2, gwz-libgit2-sys and gwz-git.
3. `tests/transport_native` is the only proof of the libgit2 fork's local-fetch fix and no CI job runs it.
4. Bazel does not track main.
