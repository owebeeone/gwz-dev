# PHASE 6, THE CORE IN A PROCESS OF ITS OWN — CODE-AXIS REVIEW, ROUND 2

**Review object:** remediation round 1 of phase 6 (`core.process = child`, `--core-process child`):
- gwz-crates `fdb22f293517ef6b505ae6b06415aac43f4ddc57`
- gwz-core `c3d923c753ccf25d48febdb805c5e5cd6f74b118`
- gwz-cli `3af366f0c32925435c3e5c5245d1f611f217a732`
- gwz-py `db6c18955868ff78c27517702aa8b764d34308f6`
- root `b74a42edfa9c673069cf0bf8fff22c31cda6022a`, with `dev-docs/GwzPhase6Plan.md` and `dev-docs/GwzPhase6-RemPlan.md`

**Baseline:** the round 1 revisions: gwz-crates `76c8ced6`, gwz-core `bdf23dc6`, gwz-cli `9e652847`, gwz-py `50465d5d`.
**Date:** 2027-01-01
**Axis:** Code. Independent, adversarial, read-only. In scope: closure of P2-1 to P2-5 and P3-1 to P3-6, and defects that the patch itself brings in.

**Verdict: NO-GO.** One P2 is still open in part: P2-5. The other four P2 and all six P3 findings are closed. There is one new P3, a wrong number in the remediation record. I pre-commit to GO on a revision that closes the rest of P2-5 as specified below and changes nothing else of substance.

---

## 0. Evidence base

**Revisions.** All five commits were the same at the start and at the end, but the working tree of gwz-core did not stay clean:
- It was clean when I copied it. A late check showed uncommitted edits by someone else in `admission.rs` and `admission/tests.rs`, made after my copy.
- I compared my copy with the named commits afterwards. Its tracked sources are equal to them, apart from my own added tests. Every result below is for the named commits.
- I saw the content of that edit. It changes how a command that clones picks the settings of a remote that is already in the workspace. I had no finding of my own there, so I neither report nor judge it. It does not touch the open part of P2-5.

**Read:**
- The whole diff of the four repositories between the two sets of revisions, apart from parts of the changed `gwz-wire/tests/wire.rs`.
- The remediation plan, and sections 5 and 6 of the phase plan.

**Run**, in a copy on macOS, with a throwaway home and loopback servers only:

| Run | Result |
|---|---|
| `gwz-wire`, its own tests | 3, 7 and 12 passed; the 7 are my attack tests |
| `scripts/check.py` | all checks ok |
| My round 1 `attack.rs`, with the new fourth argument of `accept` | see the closure table |
| New wire attacks: 100,000 opens and drops that are never read; 5,000 opens that hang; 64 threads of a correct core with short deadlines | no lost answer, no panic, no growth |
| gwz-core `--lib admission`, with my added tests | 44 passed |
| The built `gwz`, round 1 scripts, each command run `inside` and `child` | see the closure table |
| New end-to-end probes: `url.*.insteadOf`, three shapes of `includeIf`, seven dry-run and tag commands | one difference between the modes that matters: P2-5 |
| The round 1 `gwz`, built again, on the same probes | used to tell old behaviour from new |

**Not run:**
- Linux and Windows.
- gwz-py, which was not among the folders that I might copy. P3-4 is judged by reading.
- The full suites of gwz-core and gwz-cli, and the new interrupt tests.
- SSH against a real server.

**Correction to round 1.** The phrase "approved 2024-style" in that report is garbled. It should read: approved on 2026-12-24 with "go with the recommendations".

## Problem, requirement provenance, and scope

- **Outcome and authority** are as in round 1: restart plan section 8, phase 6, with L44 to L47a.
- **Scope.** The patch stays in the four named repositories and answers findings of the two reviews. The one unrelated change is a `new_crate` switch in the publishing workflow of gwz-crates. It is release mechanics, so I did not review it.
- **Proportion.** The corrections are local. None of them needs a new dependency or a wider change.

## 1. Findings

### Closure of the prior findings

| Finding | Original counterexample on the corrected code | State |
|---|---|---|
| P2-1, a drop overtakes data | Wire: 0 of 50 answers lost at each of 1, 2, 4, 8 and 24 pushing exchanges (before: 3, 5, 28, 50, 50). Real push with 8 members and Ctrl-C: 40 of 40 runs show the result in both modes (before: 34 of 40 in a child) | **Closed** |
| P2-2, a drop for what was never asked | Deadlines: 0 of 20 calls lost (before: 20). Cancel while opening: 0 of 200 lost with 8 and with 32 openers (before: 34 and 37) | **Closed** |
| P2-3, a core that does not read | The client ends the call after 3 reads, at 11 MiB (before: 16,000 reads, 1,258 MiB, still willing). Opens and drops in a loop no longer grow. 4,000 exchanges with an unread reply to each open: 73 MiB | **Closed** |
| P2-4, publishing with a member that is missing or a fork | All three rows give 0 and `Ok` in both modes. They also do with a manifest address that `insteadOf` rewrites once | **Closed** |
| P2-5, a remote that is not called `origin` | Both round 1 cases now agree with one process: the proxy of `remote.upstream` is used and the server sees 0 requests; the key of `--remote-identity upstream` is used. The second half of the correction is missing: see below | **Open in part** |
| P3-1, interrupted reads | After one `Interrupted` the call gives its answer | **Closed** |
| P3-2, codes | Both rows with an unreadable key are now the same in both modes. The host rule gives `BadSetting` | **Closed** |
| P3-3, text of `core.cloneHosts` | Port 8443 and plain `http` on a known host are now described as "another port or without encryption". An unknown host keeps the old text | **Closed** |
| P3-4, frozen Python programs | By reading: refused, with a remedy, if `sys.frozen` exists or the program's name does not start with python, pypy or graalpy. The test uses a stand-in program and requires that it is never started | **Closed**, by reading |
| P3-5, release notes | Section 1.3.0 has both sentences | **Closed** |
| P3-6, help | By reading, the long text says that other commands ignore the flag, and names `core.cloneHosts`. The change of the short line is in the diff | **Closed** |

Parity: of the 50 cases of round 1, 32 give the same output as it stands. All 50 do when the order inside lists is ignored, which depends on timing.

### [P2-5, remaining part] When the client finds only one choice for a new repository, it silently drops a proxy or key that the core found

**Location:** `gwz-core/src/workspace_ops/remote_method/admission.rs`, `meant`, first arm: `[one, rest @ ..] if rest.iter().all(|other| other == one) => one.clone()`. `networks` in the same file is what leaves the client's reading incomplete.

**Invariant:**
- The round 1 correction: "Where the core's choice matches none of them, fail instead of taking the first." Its closure test: "a core that names a proxy or key that the client did not find, which must be refused."
- The remediation plan says that this was done: "What the core says has to be one of the results, or the exchange is refused." Phase plan section 5.3 says: "Anything else is refused."

**Sequence:**
1. A new repository is to be cloned. Most users have no settings for single remotes, so every choice that the client finds is equal.
2. The first arm returns that choice and never looks at what the core said.
3. If the core found a proxy or a key that the client did not, the difference vanishes and the exchange goes ahead without it. The refusal is reached only if the client found at least two different choices.

The new admission test has `--remote-identity` set, so it always has two choices and cannot see this.

**Reproduction 1**, admission, a new address in a workspace:

| Client's settings | The core names | Result |
|---|---|---|
| with `--remote-identity` | an unknown key | refused, as specified |
| none | an unknown key | passed on, without a key |
| none | an unknown proxy | passed on, without a proxy |

**Reproduction 2**, the built `gwz materialize`. An `includeIf "gitdir:…"` of the user includes a file with `http.proxy = http://127.0.0.1:1`:

| Shape of the setting | `inside` | `child` |
|---|---|---|
| One `path` | fails: no connection to the proxy; 0 requests | the same |
| Two `path` lines, the proxy in the first | fails: no connection to the proxy; 0 requests | **0, `Ok`; 2 direct requests** |
| The `includeIf` stands in an included file, with a path relative to that file | fails: no connection to the proxy; 0 requests | **0, `Ok`; 2 direct requests** |

**Provenance:** the round 1 revision behaves the same in reproduction 2, so the patch did not bring this in. Round 1 listed the two `path` lines as a residual risk below the finding bar, but I had not measured what followed from them. It is a silent bypass, which is the impact that P2-5 names.

**Impact:** a proxy that the user prescribed is bypassed without a word. By the same arm, a key that only the core found is dropped, and the client then falls back to the agent or the default keys.

**Correction:**
- For a *new* repository, require that each part of what the core says is among what the client found, also when all of that is equal. Refuse otherwise.
- For a remote that is already configured, the client has read the repository itself, and its own single choice may stand.
- Optional: let `networks` read every `path` value of a condition and resolve it against the file that holds it. The two shapes above then work, where otherwise they would be refused. The refusal alone closes the finding.

**Closure test:** the last two rows of reproduction 1 must be refused. The last two rows of reproduction 2 must send no direct request in a child.

**Architectural:** no. It is one condition in one function.

### New findings

### [P3-7] The remediation record gives a limit of 64 where the code has 4096

**Location:** `dev-docs/GwzPhase6-RemPlan.md`, row C P2-3: "Threads are counted until they have ended, at most 64". `gwz-wire/src/lib.rs`: `MOST_EXCHANGES = 4096`, which `client.rs` uses for this count.

**Invariant:** the record states what was built.

**Reproduction:** by reading. In addition, a hand-made core had 4,000 exchanges open at once and was not refused.

**Impact:** a reader takes the client's bound to be 64 times smaller than it is. The real bound on waiting replies is 4096 pieces of 64 KiB, about 256 MiB. That is fixed, so P2-3 stays closed.

**Correction:** write 4096 in the record, or lower the constant if 64 was meant.

**Closure test:** the record and the constant agree.

**Architectural:** no.

## 2. Invariant analysis

Attacks on the patch that failed:

- **Order in one exchange.** Taking back what waits and then sending the drop keeps the client's view consistent. On the client side the cancel comes before the take-back, so no reply is added after it. 64 threads that gave up at random moments never broke a call.
- **Memory.** 100,000 opens with drops, never read, left the client alive, and 20,000 in a second run left it small. Opens that hang are refused above the limit, with a clean error.
- **Threads.** A dropped exchange counts until its thread has ended, so a loop of opens cannot pass the limit.
- **Who may send.** `push --dry-run`, `tag --push` with and without a dry run, `tag --delete` with a remote with and without a dry run, `tag --list` with a remote, and `pull --dry-run` behave the same in both modes.
- **Publication reads.** These addresses are admitted for listing only. Push services and reading stay refused.
- **Keys.** The core leaves to the client only the key files that the client can read. All other bad keys keep their old code.
- **Nesting limit.** By reading, 64 levels are well above what the protocol's own messages need.

## 3. Risks and next action

**Residual risks, below the finding bar:**
- Publishing the root fails in a child, and works inside, if an `insteadOf` rule also applies to its own result. GWZ then rewrites an address twice, which one process does as well. My case worked inside only because the test server also answered at the doubled path. Round 1 behaves the same.
- A new repository's address with a `?` or `#` that nobody named is refused in a child. The message says so and the phase plan does, but `Settings.md` does not.
- A core that has given its answer but does not end is stopped after one second, as in round 1.
- Windows and Linux were not run by me.

**Next action:** make the refusal in `meant` hold for new repositories whatever number of choices the client found, add the rows above to the admission tests and to the two-mode proxy test, and correct the number in the record. A check of `admission.rs` alone is then enough for this axis. It has to include the uncommitted edit, if that becomes part of the revision.
