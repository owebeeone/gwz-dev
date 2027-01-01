# GWZ phase 6, review, safety axis, round 2 (re-verdict on remediation round 1)

Result: **NO-GO**. All seven findings of round 1 are closed. The patch brings in one new P2, in the choice of settings in the client. It is a small, local defect and not architectural.

## 1. Object

| Repository | Revision under review | Before |
|---|---|---|
| gwz-crates | `fdb22f293517ef6b505ae6b06415aac43f4ddc57` | `76c8ced6` |
| gwz-core | `c3d923c753ccf25d48febdb805c5e5cd6f74b118` | `bdf23dc6` |
| gwz-cli | `3af366f0c32925435c3e5c5245d1f611f217a732` | `9e652847` |
| gwz-py | `db6c18955868ff78c27517702aa8b764d34308f6` | `50465d5d` |
| root | `b74a42edfa9c673069cf0bf8fff22c31cda6022a` | |

I checked the revisions at the start and at the end, and none moved. The four repositories had no uncommitted changes. The root had 8 uncommitted status entries both times.

Documents used: `dev-docs/GwzPhase6Plan.md` (section 5 above all), `dev-docs/GwzPhase6-RemPlan.md`, L44 to L47a of `dev-docs/GwzRestartPlan.md`, and `gwz-cli/docs/Settings.md`, `Releases.md` and `MachineOutput.md`.

## 2. Evidence base

I worked in a private copy brought to the revisions above, with its own target folder. It was a debug build on macOS with Rust 1.95.0, at most 4 jobs and offline. I used a throwaway home folder, throwaway keys and local servers only. Three things in the copy differ from the object:

- The client can start a core of mine instead of its own.
- `hostile.rs` is that core. It adopts the real protocol and version, then asks for whatever I tell it to.
- Two tests of mine were added to the admission tests.

Run on the corrected code:

- **Original counterexamples of round 1:** the hostile core for P2-1 and P2-2, the killed client and the two Ctrl-C for P2-3, the unreadable key for P2-4, the nested messages for P3-1, and the clone cases for P3-2 and P3-3.
- **Checks from round 1:** 20 forms of an address, two versions, and a silent core.
- **New, for what the patch admits:**
  - which services pass for the listed addresses, in `push`, `tag --push`, `fetch` and a dry run;
  - whether a core can set aside the key, proxy or redirects of an existing remote;
  - which key files are sent.
- **Tests of the object:** the `remote_method` tests of gwz-core and all tests of gwz-wire (3 and 12). All passed.

Not run:

- Linux and Windows.
- gwz-py. I read its diff only.
- The interrupt and network suites of gwz-cli.
- The run under two accounts.
- The timing figures. Times below only show an order of size, because other tests used the machine.

## 3. Closure of the prior findings

| ID | State | Evidence on the corrected code |
|---|---|---|
| P2-1, a command that does not push could send | **Closed** | `tag --fetch`, `tag --list --remote origin`, `fetch`, and `push`, `tag --push` and `tag --delete --remote` with `--dry-run`: listing for a push and the push itself were both refused, and the server got no request. Before, it got a signed-in `POST` with the core's body. `push` and `tag --delete v1 --remote origin` still send, as they must |
| P2-2, a read turned into another request by `?` | **Closed** | `http://HOST/api/v3/user/keys?x=` was refused in `pull`, `materialize` and `repo clone`, with `core.cloneHosts` as `sameHost` and as `any`. So was `#`. An encoded `%3F` stays in the path: the request went to `/api%3Fx=/git-upload-pack`. The server got none of the refused ones |
| P2-3, the core goes on without its client | **Closed** | Client killed while it wrote 40,000 files: the core was gone after 1.03 s (5.72 s before), the lock of the workspace was free, and the branch had not moved. Two Ctrl-C: gone after 1.03 s (4.76 s before), branch not moved (it moved before). What is left over, a `main.lock` and untracked files, is the same as with one process. After the same clean-up the next `pull` succeeded, with all 40,001 files. The second in between is documented |
| P2-4, an unreadable key gave another result in two processes | **Closed** | `fetch`, `pull`, `push`, `tag --push`, `tag --fetch` and a clone with `--identity`: code, text and effect were the same with `inside` and `child`. The code is `PermissionDenied`. The tracking ref of the other member did not move. The clone left no folder |
| P3-1, nested messages end the client | **Closed** | Answers and events nested 2,000, 20,000 and 200,000 deep gave an `InternalError` and exit code 1. Before, the client aborted with code 134. By reading, the walk before the decoder follows the same kinds and lengths as the decoder. What it cannot read, the decoder refuses |
| P3-2, passwords in addresses | **Closed** | The password still reaches the core, as the correction allows. `Settings.md` and `Releases.md` now say so, and name the environment too |
| P3-3, the next command reaches the refused host | **Closed** | The clone was refused with no request. The message names `gwz.conf/gwz.yml`, `gwz materialize` and the setting. `Settings.md` says that the next command reaches the host without a question, and it did |

The checks from round 1 that found nothing still find nothing:

- Every foreign or odd form of an address was refused.
- Another version was refused, with both versions named.
- A silent core still needs a second Ctrl-C. That is recorded as left as it is.

## 4. New finding

### P2-5: in a command that can clone, the core can set aside the key, proxy and redirect settings of an existing remote

**Class:** not architectural. The client already has the right answer for the remote, and a later line adds others to it.

**Location:** gwz-core, `src/workspace_ops/remote_method/admission.rs`, `Admission::choice`, line 338:

```rust
Some(new) if !found.is_empty() => found.extend(new.choices(url)),
```

**Root cause.** For an address that is a remote of the workspace, `found` holds what that remote's own configuration gives. In a command that can clone, the line adds what a *new* repository at that address would get from the user's general settings. Those know nothing of the settings in the repository itself. `meant()` then lets the core pick any of them.

The code before the patch used only the results of the known remotes. So this is new with the patch.

**Violated invariant**

- L45: the client "picks the identity itself".
- `GwzPhase6Plan.md`, section 5, point 3 lists the cases in which the core may pick: two remotes with one address, the names of a new repository's remote, and a proxy for some folders. An existing remote with one address is none of them.
- `Settings.md`: "the key, the proxy and whether redirects are followed come from your own configuration, whatever the core asks for".

**Reproduction 1, whole program.** The member `a` has the address `http://MEMBER/a.git`. `MEMBER` answers with a redirect to another local server, `INTERNAL`. The core asks to list exactly that address, with no proxy and the default for redirects.

| Setting in the member's own `.git/config` | `gwz fetch` | `gwz pull` |
|---|---|---|
| `http.followRedirects = false` | Redirect refused, only `MEMBER` was asked | `MEMBER`, **then `INTERNAL`** |
| `http.proxy = http://PROXY` | Only `PROXY` was asked | **`MEMBER` and `INTERNAL` directly, `PROXY` never** |

**Reproduction 2, a test in the admission tests.** The root's `origin` has `gwzSshIdentity`, and the core names no key.

| The key file | `fetch` | `pull` |
|---|---|---|
| Can be read | The client uses the key | The exchange is opened **with no key named** |
| Cannot be read | Refused: "no agent fallback was attempted" | The exchange is **opened with no key named** |

With no key named, the connector is free to use the agent or the default keys. I read that from the description of `Choice::identity`. I did not run it against an SSH server.

**Impact.** It needs a core that misbehaves, which is the case the admission exists for. In `pull`, the most used of these commands, such a core can:

- sign in with another identity than the one the user fixed for that remote;
- go around a proxy that the user set for it;
- reach a host by a redirect that the user forbade.

The other commands that clone use the same code. An honest core is not affected, since it sends what the client found too.

The address is still one that the user has, and the service is still a read. So it is not a P1.

**Required correction.** For an address in `known`, or in `listed` for its listing, only the results for that address count. The general results are for an address that is not known. If a new repository at the address of an existing remote needs settings of its own, a setting of the existing remote must still not be weakened by it: an unreadable key, a named key, a named proxy and refused redirects all stay.

**Closure test.** In the admission tests, for `pull` and `materialize`, with a remote that has in its own repository each of these: a readable key, an unreadable key, a proxy, and `followRedirects = false`. The core sends `Choice::default()` with the usual `per_host`.

- The connector must get the remote's own values, or the exchange must be refused.
- With the unreadable key nothing may be opened.
- The same rows for `fetch` must stay as they are.

I will also run both reproductions above again.

## 5. What the patch admits, checked without a finding

- **Listed addresses for publishing.** In `push`, a member that only the root's commit names (its folder was deleted) could be listed. Reading from it, listing for a push and pushing were refused, and so was another repository on the same host.
  - `tag --push` admits it only if it publishes a tag of the root. I ran that with `--target @root`, where `inside` and `child` sent the same requests.
  - `fetch` admits none.
  - A dry run of `push` may list it, and cannot send.
- **Named addresses.** An address with `?` passes only if exactly that text was named by the command, the manifest or a remote. `GwzPhase6-RemPlan.md` states this.
- **Names of a new repository's remote.** A key that no setting has is refused (test of the object, passed). By reading, `meant()` matches key, proxy and redirects each for itself, so it can join parts of two entries. The source says that this is meant. All parts are the user's own for that address, so this is no finding.
- **The list of key files.** It holds paths only. An unreadable key was not in it. It is empty if the client cannot read the workspace, and then nothing is admitted either.

One remark on the record, not a finding: `GwzPhase6-RemPlan.md` says of the threads of exchanges "at most 64". The code compares their number with `MOST_EXCHANGES`, which is 4096. The text should give the number that the code has.

## 6. Verdict

**NO-GO**, for P2-5 alone.

| Severity | Open |
|---|---|
| P0 | 0 |
| P1 | 0 |
| P2 | 1 (P2-5, new, not architectural) |
| P3 | 0 |

P2-1 to P2-4 and P3-1 to P3-3 are closed and need no further work. I will give GO on a revision that corrects P2-5 as in section 4, with its closure test, and that changes nothing else in what the client admits.
