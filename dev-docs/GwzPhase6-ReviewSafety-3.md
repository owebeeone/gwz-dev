# GWZ phase 6, review, safety axis, round 3 (re-verdict on remediation round 2)

Result: **GO**. P2-5 is closed: both reproductions now fail. No P0, P1 or P2 is open. One new P3 about the documentation remains, and it does not block.

## 1. Object

| Repository | Revision under review | Before |
|---|---|---|
| gwz-crates | `fdb22f293517ef6b505ae6b06415aac43f4ddc57` | unchanged |
| gwz-core | `f7c381690f3c1a872864cb2d76d3885aecdf6c9e` | `c3d923c7` |
| gwz-cli | `1720b97188b2b7b332bd31d9bf28a064b3e9b096` | `3af366f0` |
| gwz-py | `db6c18955868ff78c27517702aa8b764d34308f6` | unchanged |
| root | `bfe6001e70b32027d8a8365657a07f37db39fdfc` | `b74a42ed` |

The revisions were the same at the start and at the end. The four repositories had no uncommitted changes, and the root had 8 uncommitted status entries.

I judged only this diff: `choice`, `meant`, `networks` and `included_for_some` in `admission.rs`, the tests, and the documents. I did not read the other reviewer's report, which the root now holds.

## 2. Evidence base

I worked in a private copy at these revisions, with its own target folder. It was a debug build on macOS, offline, with at most 4 jobs. The home folder and keys were throwaway ones, and all servers were local. The client in the copy can start a core of mine that asks for whatever I tell it to.

Run:

- Both reproductions of P2-5.
- The counterexamples of P2-1 and P2-2 again, because they pass through the same function.
- 20 places for a proxy or redirect setting, each with `gwz repo clone` in one process and in two.
- Six runs with a key given on the command line: three forms, each in one process and in two.
- The `remote_method` tests of gwz-core: 20 passed, two of them mine.
- `network_failures` of gwz-cli: 34 passed.

Not run: Linux, Windows, gwz-py, and the scripts for P2-3, P2-4 and P3-1 to P3-3. This diff does not touch the code behind those. The test of the object for unreadable keys in both processes did run, and passed.

## 3. Closure of the prior findings

| ID | State | Evidence |
|---|---|---|
| P2-5, the core could set aside the settings of an existing remote | **Closed** | See the two tables below |
| P2-1, P2-2 | Still closed | Every attempt was refused again, with both values of `core.cloneHosts`, and the server got none of the refused requests. `push` and `tag --delete --remote` still send |
| P2-3, P2-4, P3-1 to P3-3 | Closed in round 2 | Not touched by this diff |
| Remark on "at most 64" threads | Corrected | The text now says 4,096, as the code does |

**Reproduction 1, whole program.** The member's server redirects to another local server, `INTERNAL`. The core asks for the member's exact address, with no proxy and the default for redirects.

| Setting in the member's own `.git/config` | `gwz pull` in round 2 | `gwz pull` now |
|---|---|---|
| `http.followRedirects = false` | `MEMBER`, then `INTERNAL` | `MEMBER` only, and the redirect is refused |
| `http.proxy = http://PROXY` | `MEMBER` and `INTERNAL`, directly | `PROXY` only |

`fetch` gives the same as `pull` in both rows.

**Reproduction 2, in the admission tests.** The root's `origin` has `gwzSshIdentity`, and the core names no key.

| The key file | `pull` in round 2 | `pull` now |
|---|---|---|
| Can be read | Opened with no key named | Opened with the remote's key |
| Cannot be read | Opened with no key named | Refused: "no agent fallback was attempted" |

The new test `a_remote_keeps_what_its_own_repository_says` has the rows that I asked for: a readable key, an unreadable key, a proxy and refused redirects. It covers `fetch`, `pull` and `materialize`.

## 4. What the diff brings in, checked without a finding

- **Refusal for a new repository.** The core's key, proxy and redirects must each be among what the client found, also when all its findings are the same. Otherwise nothing is opened, and the message says what to do. The refusal goes to the safe side.
- **Honest commands are not refused by it.** In all 20 places, one process and two reached the same server and gave the same message. They include:
  - a proxy for all addresses, for one address, and for one remote name;
  - `include`, and `includeIf` by folder, by branch and by remote address;
  - an `includeIf` two files deep, and a path from the home folder;
  - an empty proxy for one folder;
  - the XDG file, the root's own configuration, a template folder, and settings in the environment.
- **Keys on the command line.** `--identity` and `--remote-identity` gave the same result in both modes, also with a relative path.
- **Reading of included files.** It stops at 100 files, and a file that names itself is not read twice. By reading, files that include each other end at that limit too. A file that is missed leads to a refusal, not to a silent choice.
- **`per_host`** now comes from the client, so the core no longer has a say in it.
- **A new repository at the address of an existing remote** gets the settings of that remote. This is what I asked for, and the plan states it.

## 5. New finding

### P3-4: the settings of a repository hold for the exact text of its address only, and the documents do not say so

**Class:** not architectural.

**Root cause.** The client looks up an existing remote by the exact text of its address. Any other spelling counts as a new repository on a known host, which a command that clones may read with the user's general settings.

**Location:** `Admission::choice` in `admission.rs`, and `gwz-cli/docs/Settings.md`: "For one that is here, its own settings count".

**Reproduction.** As reproduction 1, with both settings in the member, but the core asks for `http://MEMBER/a.git/`, with a slash at its end. In `pull` the client asked `MEMBER` directly and then followed the redirect to `INTERNAL`. `PROXY` got no request.

**Impact.** A core that misbehaves can still read the same repository past a proxy or redirect rule that stands only in that repository's own configuration. By reading, the same holds for its key.

**Why it is a P3 and not P2-5 again:**

- The plan lets a command that clones read *any* repository on a known host with the general settings. A setting in one repository never bound the host.
- The settings used are still the user's own, and the service is still a read.
- Comparing spellings cannot close it, because a server may know one repository under many names.

It is not new with this diff. My script already showed it in round 2, and I should have reported it then.

**Required correction.** One sentence in `Settings.md`: what stands only in one repository's configuration holds for exactly that address. Who wants a key, a proxy or a redirect rule for a whole host in commands that clone should put it in the user's own file, for example as `http.<address>.proxy`.

**Closure test:** the text. No further round is needed for it.

## 6. Verdict

**GO.**

| Severity | Open |
|---|---|
| P0 | 0 |
| P1 | 0 |
| P2 | 0 |
| P3 | 1 (P3-4, documentation, does not block) |

The GO is for the revisions in section 1, on the evidence of one system, macOS. Linux and Windows still rest on the project's own test runs.
