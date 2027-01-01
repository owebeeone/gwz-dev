# GWZ transport restart: why old main ended up as it did, and the plan from 1.0.21

Date: 2026-12-24. Status: **decision page 1 answered by the operator on 2026-12-24: D1 to D7 as recommended, D8 to D13
stand. The operator approved the cut-over and its push the same day ("You can push"); `main` is now 1.0.21 and the
previous main is `main-old` in gwz-core, gwz-cli and gwz-py.** Asked for by the operator on 2026-12-24.
**State 2026-12-25:** phase 1 is on `main` with green CI; the operator said not to release 1.0.22 yet. Probes P1, P4 and P5
are finished and **D14 to D16 are answered (§7.2): `russh`, the libgit2 fork stays, and Ctrl-C ends a running commit at once.** Next is phase 3. P2 and P3 (HTTPS)
have not started.

- **Deliverable:** this plan. **May be changed when approved:** gwz-core, gwz-cli, gwz-py, one new repository, the
  gwz-dev root (member list, locks, Bazel lists), and gwz-git in the separate Git track (§8, phase 8). **Reference
  only:** old main, gwz-transport, gwz-sspi, gwz-credential, the libgit2 and git2-rs forks.
- **"Old main"** is the branch `main-old`. **"1.0.21"** is gwz-cli v1.0.21, gwz-py v1.0.21 and gwz-core v1.0.20.
- **Replaces:** `GwzTransportRemovalPlan.md` (now in `history/`), and §4 and §8 of `GwzBaseline1021Review.md`. That review's
  findings about the 1.0.21 code still stand, except where §6 corrects them.
- Sizes are production lines and are **limits, not forecasts**: a step stops at three times its limit (operator, 2026-12-25; it was twice), a crate at its limit.
  Old main passed its estimates by 3 to 9 times.

## 1. The answer in short

**Why old main ended up this way.** The job began as a speed fix: libgit2 opens a new SSH connection for every Git
operation, and reusing one is far faster (16.5 s against 7.1 s for six operations). Two requirements were then attached:
credentials should live in as few places as possible (by October: the core holds none), and nothing may fall back to the
old routes. To meet both inside one program, gwz had to take over everything libgit2, libssh2 and Windows had been
doing. Each thing it took over raised the next question, and most of those questions came up after code existed.

So it was mostly one decision after another, not a series of careless mistakes. The record holds 330 transport rulings
and design decisions in the 52 days from 14 September to 5 November, more than six a day. About a quarter (86) existed
only to serve the structure of the day. What was avoidable was **the order** (design, then code, then requirement, then
a real user), **the place** (one crate, two build shapes) and **the lack of a stop**.

**What the restart does differently:**

1. Asks the operator for decisions **twice** before transport code, not hundreds of times during it (§5, §7).
2. Measures the four library questions first. Two strong candidates, `russh` and libcurl, were never evaluated.
3. Gives each capability one small crate with one owner, and deletes the old path in the milestone that replaces it.
4. Uses **one process boundary**, not three. Old main designed separate ones for credentials, Windows sign-in and
   helpers.
5. Ends every building phase in a release, and stops by rule, not by discussion (§9).

**Nothing learnt is dropped.** Every one of the 330 decisions has a verdict, and the ones that still matter are in the
ledger (§4), each with the crate that must honour it and the test that proves it.

## 2. How it happened

### 2.1 The chain

Kind: **fact** = forced by how something outside gwz behaves; **requirement** = the operator asked for it; **choice** =
other answers were open; **consequence** = followed only from an earlier choice; **mistake** = wrong on what was known
then, or contradicted by its own evidence.

| # | When | What happened | Kind | What it led to | In the restart |
|---|---|---|---|---|---|
| 1 | 15 Sep | libgit2 closes the SSH session with each stream, so reuse needs a transport of our own | fact | 2 | Stays. SSH reuse is the first transport release |
| 2 | 15 Sep | Pooled libssh2 picked over system OpenSSH in one sentence; `russh` not considered | choice | 10, 13 | Probe P1 compares four stacks |
| 3 | 15–19 Sep | Operator: expose credentials in as few places as possible, and be able to move where connections and sign-in happen. Agent: a core that cannot sign at all, written as "should"; the operator made it a requirement on 24 October | requirement, extended by the agent | 4, 5, 7, 11 | Stays. The seam is built for it from the start |
| 4 | 19 Sep | "The layer that carries messages between processes is supplied elsewhere" | mistake: no such layer existed | 11 | The seam's tests run through a real pipe from day one |
| 5 | 23–28 Sep | Python must overlap operations; four designs of session ownership failed review | requirement, then choice | plans of 116 steps with no code | Ownership is a small compiled type first, prose after |
| 6 | 1–2 Oct | Full parity inside the new transport, no old-route stand-ins | requirement | 8, 10 | Kept as a goal, but **per release**, with a written exceptions list |
| 7 | 22 Sep | An HTTPS stack of our own, first built in days. WinHTTP and libcurl were not compared. From 1 October the parity rule (6) meant it also had to do Windows sign-in | choice, then consequence of 6 | 8, 9 | Probe P2: let WinHTTP or libcurl do it |
| 8 | 3 Oct | Windows sign-in in a separate worker process with its own repository and wire format | choice (operator), on an unproved risk | containment, spawn gate, worker packaging, fingerprints, three releases | Probe P3 first. If needed, reuse the one process boundary |
| 9 | 2–3 Oct (Windows 10–11 Oct) | Helpers put in their own process group so that they can be killed | consequence | Ctrl-C stopped reaching them; 11,000 lines of cancel and lifetime documents | One process crate decides kill, Ctrl-C and terminal together |
| 10 | 13–17 Oct | Windows key exchange fails 0.75% of the time; retry added, then a second | fact of that library | retry rules | Measure again: the crypto options have changed (P1) |
| 11 | 24 Oct | Credential-free core and two processes become the goal of the release | requirement (from 3) | new connection library, pipe and socket carrier, peer checks, a server design | Same goal, reached in steps, over the child's own stdin and stdout |
| 12 | 19 Sep–5 Nov | New layers built and reviewed before any command used them; old ones kept beside them | mistake | two SSH and two HTTPS stacks; 6,000 lines that never served a request | A step is not done until a command built from `main` uses it; a phase is not done until a released one does |
| 13 | throughout | All of it inside gwz-core behind a build switch | mistake | every check run twice; defects visible in one shape only | One build shape. New code in new crates |

Steps 1, 3 and 6 were real. Step 7 was a choice nobody examined, and steps 8 to 10 followed from it and from owning
more. Steps 4, 12 and 13 are what turned a large job into one that did not converge.

### 2.2 The six root reasons

1. **Owning one more layer always brought the next question.** The unit of decision was "how do we handle X now", never
   "should we own X".
2. **"Forced" was often a design rule restated as a fact.** For example, "gwz must do Windows sign-in itself" was true
   only because gwz had chosen its own HTTPS stack.
3. **Requirements arrived after the code that had to meet them:** Ctrl-C reaching helpers (accepted as not needed on 2
   October, required on 31 October), overlap and cancel in Python, connection-bound sign-in.
4. **Decisions were framed by the agent and taken as framed.** Of 44 late rulings where this could be checked, 41 took
   the agent's recommendation, often in bundles. Several were reversed once their effect on a user was spelled out.
5. **Documents were reviewed until they passed, instead of being tried.** A review that accepts a text does not show
   that anything works.
6. **Nothing had the authority to stop it.** Size warnings fired at 3 to 9 times the estimate and work went on. Users
   got no transport release at all. In the 48 days from 1.0.17 to the stop, the only release before the last day was a
   one-defect hotfix from the old line.

### 2.3 Common explanations, checked

| Explanation | What the record shows |
|---|---|
| One decision led to the next; few were careless | **Supported**, with the exceptions in §2.1 |
| The same code was written several times because earlier work was forgotten | **Partly.** Repeats are real, but mostly deliberate and mostly whole subsystems (§2.4). One plan did set out to build something already in production, because a document still said "proposed"; review caught it before code. Forgetting within a session cannot be ruled out: transcripts were not searched for it |
| gwz-sspi exists because Windows sign-in cannot be stopped reliably | **The concern is sound; a hang was never observed.** The baseline test row says "unproved". Ending the worker frees what gwz holds, not work inside Windows itself |
| Windows blocking unsigned programs caused the Windows failures | **Some, not most.** At least three failures carry the exact Windows message, one of them first misdiagnosed. Most other flakes have a named, reproduced cause. No record says the blocking was turned off, so the retry for it stays until a test shows it is |
| The Git fork exists because the library was broken | **Partly.** It carries one small bug fix, one lost error class, and a missing feature (a transport per remote), which now looks possible without a fork (P4) |
| gwz should stop using the `git` command | **Recorded** on 18 and 20 September. Whether gwz must work with **no Git installed** was never settled (D6) |

### 2.4 Repeated code, measured

The project's code-embedding database was searched for functions that mean the same thing and look alike, among 6,373
production functions of eight lines or more on old main.

- 219 groups, almost all pairs; only 8 groups of three; none of four. About 4,000 extra lines, or 2.4%.
- Only 6 of the 364 functions in the newer connection stack closely match one in the older stack. It was a **different
  design for the same job**, not copied code.
- So the costly repetition was: two SSH stacks, two HTTPS stacks, two reuse checks, two Windows process launchers, two
  key readers, message routing twice, one step built twice (about 3,600 lines thrown away), and the Python session
  design four times. Smaller: five or more URL classifiers, three copies of one hash helper, three of the safe
  file-write routine.

Causes: no shared home for the code, private functions that could not be called, a brief that forbade the right file,
and replacements that were never finished. The database covers the final state only; code deleted earlier is not in it.

## 3. What the restart is for

**Requirements carried over unchanged** (all current in the record):

| | Requirement |
|---|---|
| R1 | Connections are reused, up to `--max-per-host`, across repositories and phases. The old figure of 8 for GitHub was an expectation: it refused nothing at 32 (measured 24 October) |
| R2 | The core can run holding no credentials; the client that holds them makes every outbound connection |
| R3 | macOS, Linux and Windows are equal. Nothing ships that works on two |
| R4 | A setup that works on 1.0.21 keeps working: agents (Unix, Windows OpenSSH, Pageant), key files, configured helpers and `gh`, Windows sign-in, the Windows machine proxy |
| R5 | Ctrl-C ends everything gwz itself is doing: no orphan of its own, no lock of its own, no half-written state. The exceptions are in L42 |
| R6 | gwz-py keeps its interface, uses the same layers as the CLI, and can overlap and cancel operations |
| R7 | The core starts no background service on its own |
| R8 | gwz never silently switches an operation to another route |
| R9 | Small crates with narrow interfaces, an acyclic graph, no globals or thread-locals |
| R10 | Less reliance on the `git` program |

**Kept but not scheduled here (D3):** a long-running `gwz server`, reuse between separate commands, a second machine as
a supported feature. The seam must not prevent them; no phase may build for them.

**Out of scope:** the merge engine, `checked_artifact` (70,000 lines together), local-clone crates and diff. Bug fixes
only.

## 4. The learnings ledger

This section is the check that nothing is lost. **Kind:** F measured or observed fact; S read in source, not run; R
operator requirement; B behaviour already settled. **Every row must name a passing test before the phase that owns it
closes.** The full register of 330 decisions, with a verdict on each, and the research notes are in the private evidence
member (`dev-docs/restart-2026-12-24/`).

| Verdict on the 330 | Count | Where it goes |
|---|---:|---|
| Requirement / platform fact / settled behaviour | 21 / 21 / 82 | §3 and the tables below |
| Process rule | 43 | §9 |
| Must be asked or measured again | 51 | §5 and §7 |
| Replaced later / only meaningful in the old structure / not transport | 17 / 86 / 9 | Register only; any learning inside is noted there |

### 4.1 The seam (`gwz-connect`)

| ID | Learning | Kind | Test |
|---|---|---|---|
| L1 | The seam must carry finish, cancel, failure kind, chosen identity and whether the connection was reused, not just bytes | F | Contract tests, run directly and through a child process |
| L2 | Git over HTTPS is one list request, then **one or more** transfer requests: libgit2 opens a new one for each round of negotiation. Over SSH it is one conversation. The seam needs the four Git service actions, not "open a stream". libgit2 never says a request is complete; the first read after a write means it | S | Same tests with a fake that takes three transfer requests |
| L3 | A stale connection may be replaced only **before** the exchange starts. Never resend a push | B | Fault at each boundary |
| L4 | Every call takes a cancel signal and a deadline. Added later, this produced 70 review findings | F | Cancel at each boundary, bounded return |
| L5 | libgit2 needs a transport per remote; its global registration breaks R9 | S | P4; source check |
| L6 | Failures keep their kind (unreachable, timed out, sign-in refused, host key, server refused, cancelled, local limit) to the user | B | One row per kind through a real command |
| L7 | libgit2 always contains its own `http://` and `git://` clients, so an address gwz does not serve would make the core connect by itself. From phase 5 `http://` goes through `gwz-http` without TLS, with a warning, and `git://` is refused (D13) | S | A core with no connector refuses both |
| L7a | With `--verbose`, JSON output shows per remote call: new or reused, attempts, and time spent waiting, connecting, signing in and transferring. Never an address, credential or server text | R | Opened plus reused equals calls |

### 4.2 Connection reuse (`gwz-pool`)

| ID | Learning | Kind | Test |
|---|---|---|---|
| L8 | The pool outlives an operation. Ending one operation never closes shared connections | B | Two overlapping operations, cancel one |
| L9 | The key holds scheme, user, host, port, identity and, for HTTPS, the credential's origin, path and fetch-or-push class. Never serve key B on a connection opened with key A. An explicit key file is read again before every lookup; with an agent, the connection records the public key the server accepted | B | Two keys, one host |
| L9a | Reuse by a **later** operation in the same process: the operator kept the rule that the agent must sign again, over a cheaper check. `known_hosts` is checked again too. Matters from phase 7 | R | Remove the key from the agent between two operations |
| L10 | A fetch is done when its pack is complete; a push only when the server has closed its output, because hooks may still be running. Closing continues behind it. Until then the connection counts against the limit, and it is reused only after a clean close | B | Push to a server whose hook writes after its report |
| L10a | At 32 members and 32 connections old main took 7.0 s against 2.5 s for 1.0.17, because opens were capped at 8 and closes queued. At 1.0.17's own defaults (8 per host) it was 7.0 s against 8.7 s | F | Timing at both limits |
| L11 | A request may wait, for a bounded time, for a connection that is closing, instead of opening another | F | Same |
| L12 | A local limit queues; it is not an error. The connect clock is paused while queued | F | 64 requests, limit 8 |
| L13 | Returning a connection and cancelling its user is one decision, made once | F | Race test on a virtual clock |
| L14 | Idle connections close after 60 s; none lives past 10 minutes | B | Virtual clock |
| L14a | The limit counts per host and SSH user, across ports. A server that refuses for load lowers it for a while, never for good. A refused connect is retried; an operating-system timeout is final. Members of a host that is down share one retest and fail together after two. "Too busy, retry later" has its own error code | B | Refusing and dead hosts, 32 members |
| L15 | One credential holding every slot must not starve another | F | Two-credential load |

### 4.3 SSH (`gwz-ssh`)

| ID | Learning | Kind | Test |
|---|---|---|---|
| L16 | The stall clock runs only while the server owes bytes: not while Git packs locally (libgit2 inflates a whole blob first), nor while a user confirms a key. Both pauses have a ceiling (600 s for packing). In phase 6 the "busy packing" signal must cross the pipe | F | Large-blob push; confirm prompt; a packer that never finishes |
| L16a | `--ssh-timeout 0` turns off only the SSH stall limit. Agent, helper and Windows sign-in calls keep their own limits. HTTPS has its own setup limit, and the help says so | B | Each blocking call with 0 |
| L17 | GitHub sign-in takes 1.9 to 9 s. Of 20 measured logins, 4 failed at the 3 s default and 1 at 9 s | F | Slow-login fixture |
| L18 | Windows libssh2 with system crypto: RSA host keys and unencrypted RSA key files, though agents also sign with Ed25519 and ECDSA. Modern key exchange needs a build flag that `cargo install` does not set and gwz cannot pass on. The flag may also widen the host keys accepted; not run | S | P1; install from crates.io on Windows |
| L19 | Key exchange on that build failed 575 times in 77,058. Without a retry, large pulls lose members. Not measured since the flag | F | P1 |
| L20 | An explicitly chosen identity never falls back to the agent. A `.pub` file selects exactly one agent key | R | Two keys, one refused |
| L21 | Agents sign with every key type 1.0.21 accepts, on the Unix socket, the Windows service pipe and Pageant | R | Matrix per platform |
| L22 | The Windows agent service runs as the system account, so "same user" checks wrongly refuse it. Pipe names ignore case | F | Service row |
| L23 | The library's agent calls ignore gwz's timeout. An MSYS agent socket on Windows hangs 1.0.21 | F | Silent-agent fixture |
| L24 | An ambiguous signature result stops; only a clear refusal moves to the next key | S | Fixture |
| L25 | Host names in `known_hosts` ignore case; "not listed" and "changed" are different messages; `ssh_config` is not read; a password in an `ssh://` address works as today | B | Rows on 1.0.21 first |
| L25a | One home folder, read once, serves `known_hosts` and `~/`; Windows paths with non-English characters work. A passphrase-protected key file gets its own message. An SSH sign-in failure suggests `--url-scheme https` | B | One row each |
| L26 | Windows agent and Pageant rows need an interactive login on the test machine, arranged with the operator | F | Attended run |

### 4.4 HTTPS and Windows sign-in (`gwz-http`)

| ID | Learning | Kind | Test |
|---|---|---|---|
| L27 | libgit2 on Windows sets send and receive timeouts to infinite and ignores gwz's setting, so HTTPS there can hang for ever | S | Silent server on 1.0.21 |
| L28 | NTLM and Negotiate sign in a **connection**, not a request. List and every transfer request must use the same one; probe without a body before a push; never resend the push | F | NTLM push on the lab server |
| L29 | Windows offers the logon session to Negotiate and NTLM; a helper answers Basic. If the logon session is refused, stop (since 2027-01-01 unless the user's settings say `askHelper`) | B | Lab rows |
| L30 | Offering the logon session to any host that asks is accepted, and must be documented | R | Release note |
| L31 | 1.0.17 passes servers that enforce channel binding. The new stack must too | F | Enforcing server |
| L31a | Lab success with Negotiate used NTLM. Kerberos, hardware security keys and certificates held by Pageant are untested, and the exceptions list says so | F | Release note |
| L32 | Sign-in has one deadline that new rounds do not reset. Certificate checks block, so they must not share one worker thread between members | F | Timing at 32 members |
| L33 | Redirects are followed at discovery. The credential goes only to the same origin, is never erased by a redirect, and `https` to `http` is refused | F | git behaviour on three platforms |
| L34 | Proxies: the Windows machine proxy as today, `http.proxy` and the proxy variables by git's rules. Never go direct because an entry was not understood; name the setting at fault | R | Proxy rows |
| L34a | 1.0.21 ignores proxy settings on macOS and Linux, so honouring them is a change to announce. A member repository's own proxy is honoured or refused by name, never ignored | R | Member with its own proxy |
| L35 | Load the CA bundle once. On Linux follow OpenSSL's default paths; a helper library silently widened trust | F | Count loads; narrowed-trust row |
| L35a | On Windows, `GIT_SSL_CAINFO` and `SSL_CERT_FILE` add to the system roots; document it. A private CA was never tested on macOS | R | Private CA on three platforms |

### 4.5 Credentials and child processes (`gwz-credentials`, `gwz-process`)

| ID | Learning | Kind | Test |
|---|---|---|---|
| L36 | Ask helpers only after a refusal, once, with terminal prompts off (a sign-in window is allowed) and a time limit. Never re-offer a rejected credential | B | Counting helper |
| L37 | Helpers run through `git credential fill`; the address goes only inside its encoded `url=` line; helper choice ignores repository-local settings | B | Hostile-address rows |
| L38 | "No helper configured", "helper declined" and "helper failed" are different messages | B | Three rows |
| L39 | A credential lives in memory for one operation, is wiped at its end, and is never logged or sent to the core. Parse errors can contain one: name the file and line, not the text | B | Log scan with a marker secret |
| L40 | On Windows every child inherits inheritable handles. Create the job and handle list **with** the child, and send **every** spawn in the program through one owner. A published gwz-sspi got this wrong | F | Source check; handle listing |
| L41 | A new process group lets gwz kill a helper, and also stops Ctrl-C and the terminal reaching it. Decide both together, per kind of child | F | P5 |
| L41a | A helper that **succeeds** leaves what it started alone: a credential cache, a browser opened for sign-in. Kill the tree only on timeout, cancel or failure | F | Helper that starts a long-lived child |
| L41b | If gwz itself is killed, its children must not live on. Windows jobs do this; Unix needs something extra (a small watcher was chosen, never built). Never signal a process number that may have been reused | B | Kill gwz during a helper and a git child |
| L42 | On cancel: helpers, network, and a running `git commit`, hook or signer stop at once (D16); repositories already committed stay committed and are listed; pagers and `forall` commands are never killed; lock files are reported, not removed; exit code 130. A second Ctrl-C kills children and network at once, while local writes run to the next safe point | B | Ctrl-C at each kind |
| L43 | Kill only processes gwz started. A test tool once killed the login service of the test machine | F | Review of the crate |

### 4.6 Core, wire, Python and Git library

| ID | Learning | Kind | Test |
|---|---|---|---|
| L44 | Without credentials means the core's dependencies contain none. On one machine under one user that proves non-use, not inability; say so | S | Dependency check in CI |
| L45 | The core is the less trusted side. The client admits only addresses it allowed for this command, only the matching service (a fetch never opens a push), and picks the identity itself | B | Hostile-core rows |
| L46 | The child's own stdin and stdout need no listener, address, peer check or lock file. Old main's only top-severity finding was on the listener | F | Phase 6 |
| L47 | Control messages overtake bulk data; both directions have fixed limits | B | Cancel under load |
| L47a | The first message each way carries the wire and gwz versions. A mismatch is refused before any work, naming both | S | Old client with new core, and the reverse |
| L48 | gwz-py reads the environment once at the start of an operation, releases Python's lock while waiting, and must empty its operation store | S | Two-thread rows |
| L48a | An unfinished async call must not hold up Python's exit | F | Exit during a stalled fetch |
| L49 | libgit2's local fetch fails on refs that are not commits; its dry-run checkout skips conflict checks and rewrites the index | F | Non-commit import matrix |
| L50 | A "safe" checkout with case-insensitive names can delete a directory that upstream turned into a file. Still in 1.0.21 | S | Reproduce first |
| L51 | libgit2 runs no hooks and signs nothing; `commit -a` through it recorded false deletions. Native commit must refuse what it cannot match | F | gwz-git's own suite |

## 5. Decision page 1: before anything starts

**Answered on 2026-12-24: "go with the recommendations". Every recommendation in this table is now the
ruling.** Several reopen something you ruled on earlier; each says so.

| | Question | Recommendation | What you would notice |
|---|---|---|---|
| D1 | Restart from 1.0.21, keeping old main for good as the branch `main-old`? This reverses your 20 December ruling to cut main | Yes | Main can be released again at once. The released protocol stays, as you ruled |
| D2 | Order of the releases. On 24 October you put two processes first | SSH reuse, then HTTPS, then two processes | Faster SSH first; the credential-free core arrives with the third. The alternative is to swap the last two |
| D3 | `gwz server` and reuse between separate commands. You ruled them in on 27 September, later moved to the second release | Leave them out of every release planned here; decide again after phase 6 | Each new command still pays its own sign-in |
| D4 | A setting that lets a user go back to the old route by hand? You adopted one on 27 September | No: the old route is deleted in the release that replaces it | If the new route fails for someone, their way out is the previous gwz version |
| D5 | Defaults. On 20 December you ruled to restore 3 s and 8 per host | 9 s now, in the fix release. Keep 8 per host until the phase 4 timing, then 32 if it confirms the gain | Fewer false sign-in failures, not none; a dead host takes longer to report. Later, faster first pulls |
| D6 | Must gwz work with no `git` installed? | Network and everyday commands: yes. Helpers, hooks, signing and `commit -a`: no | Settles R10, open since September |
| D7 | May the stop rules in §9 halt work without asking? | Yes | You hear "stopped, and why", not "should we continue?" |

**These have a safe default. They stand unless you object.**

| | Default | Why |
|---|---|---|
| D8 | "Keeps working" (R4) is measured against 1.0.21, with a published list of exceptions per release | No open-ended parity work |
| D9 | The installed `ssh` is used only if P1 shows it is best, and then on every platform, never as a fallback | It would start honouring `ssh_config`, which gwz ignores today |
| D10 | One new repository for the new crates; gwz-transport stays as reference. The alternative is gwz-core's `crates/` folder, which already has a publish job | One home for shared code |
| D11 | The two processes talk over the child's stdin and stdout, not the local socket or named pipe accepted in October | Nothing to protect from strangers; but a client cannot attach to a running core |
| D12 | P3 uses a disposable virtual machine as a slow domain controller | Without it P3 cannot run |
| D13 | `git://` is refused from phase 5; plain `http://` keeps working, with a warning | L7 |

## 6. Target structure

```
gwz-git-url  <-  gwz-connect (the seam)  <-  gwz-ssh, gwz-http, later gwz-wire   <-  gwz-cli, gwz-py
                      ^                        |  use gwz-pool, gwz-credentials
                      |                        v
                  gwz-core  -------------->  gwz-process  (every child process in the product;
                                               uses gwz-connect for the cancel signal only)
```

The programs build a connector and hand it to the core. The core never depends on `gwz-ssh` or `gwz-http`, and from the
end of phase 5 not on `gwz-credentials` either.

| Crate | Owns | Must not own | Limit |
|---|---|---|---:|
| `gwz-git-url` | Deciding what kind of address this is, once | Any I/O | 400 |
| `gwz-connect` | The seam, call context (cancel, deadline), failure kinds; a test kit with fakes | Any protocol or credential | 500 |
| `gwz-process` | Starting, containing, signalling and reaping every child, on all platforms | What the child is for | 1,000 |
| `gwz-pool` | Which connection to use, wait for, open or retire. Decisions only, with a virtual clock | Sockets, threads, time | 1,000 |
| `gwz-credentials` | Agent and helper access, choice of identity, wiping | Connections | 1,500, or as reset on page 2 (§10) |
| `gwz-ssh` | SSH connect, host keys, sign-in, streaming | Pool rules | 2,500 |
| `gwz-http` | HTTPS connect, sign-in, proxy, trust, redirects | Pool rules, helper launch | 2,500 |
| `gwz-wire` (phase 6) | The seam over stdin and stdout | Sockets, sessions, a server | 1,000 |
| gwz-core, `git/remote` | libgit2 over the seam; the 11 network methods, taken out of the 105-method interface | Credentials, connections | 600 new |
| `gwz-git` (exists) | One repository's `.git` and files | Any network or credential | separate track |

About 11,000 lines in total. The SSH half of old main alone was about 22,700.

**Why this should hold where the 1.0.21 review's version might not.** That review proposed three crates and about 5,000
lines, and left hard parts out. Corrections:

- It said an owned SSH stack starts no processes, so child lifetime never arises. **Wrong for the product:** libgit2's
  binding runs credential helpers through `sh` with no time limit, and gwz runs `git`, hooks and pagers. Hence
  `gwz-process`, before anything else uses a child.
- It left HTTPS on libgit2 as good enough. On Windows that has no send or receive timeout (L27).
- It did not mention the possible data loss (L50), the 3 s default (L17) or the `cargo install` gap (L18).
- It assumed libgit2's own agent handling would do. That handling ignores gwz's timeout (L23).

**One process boundary.** Old main had, or was designing, three: core from client, Windows sign-in from gwz, and each
helper from its parent, with two wire formats. Here `gwz-process` starts every child, and `gwz-wire` is the only
protocol between gwz processes. If P3 shows that Windows sign-in can hang, the answer is to run the **whole connector**
as a child over `gwz-wire` and end that child, not to add a sign-in worker. The cost: ending it also ends other
transfers in that child, so the affected members fail and say so. For a single command, ending gwz itself is already
enough; the question matters for long-lived Python programs.

## 7. Probes, then decision page 2

Four library questions and one process question shape the design. Each gets a small throw-away program, a question and a
rule for reading the result **fixed before it runs**. Probe code is never merged. No probe may turn into a design.

| | Question | Compare | Decides |
|---|---|---|---|
| P1 | Which SSH library, on all three platforms? | libssh2 with system crypto and the flag; libssh2 with OpenSSL; `russh`; installed `ssh` with connection sharing | Fixed set: key exchange failures in 20,000 connections; connect and reuse time against GitHub and a local server; agents, Pageant and key types; whether a stuck agent, connect or read can be cancelled; build cost; works from `cargo install` on Windows with nothing set by hand |
| P2 | Can Windows or libcurl do HTTPS and sign-in for us, with timeouts, cancel and reuse? | WinHTTP called directly; libcurl on all platforms; the owned stack as the known cost | Five lab rows: NTLM push, Negotiate with enforced channel binding, machine proxy, silent server with cancel, helper-supplied Basic |
| P3 | Does Windows sign-in really block, for how long, and what does ending the process release? | Unreachable and slow domain controllers | Whether R5 and R6 need sign-in in a child at all |
| P4 | Can gwz do without a libgit2 fork altogether? | Published `git2` plus its public low-level types, as 1.0.21 already does for checkout | Three things the fork provides: a transport per remote; a failure keeping its kind on the way out; local fetch of refs that are not commits |
| P5 | Can a child be killed **and** still receive Ctrl-C and use the terminal? | Own group, shared group and job, on three platforms, with a real helper, signer and hook | The rule per kind of child in `gwz-process` |

What is already known, so that nobody repeats it: `russh` has agent, Windows pipe and Pageant support in its published
source; libcurl has carried channel binding for Windows sign-in, though the first version with it was not confirmed; the
published `sspi` Rust crate was tested on 3 October and cannot use the logged-in user's session, so it is out.

**Decision page 2** is then at most five questions, one per probe, each with numbers beside the options, plus reset
limits where P1 changes them. If a probe is inconclusive, the simplest option that meets R1 to R5 wins; it is not
extended.

### 7.1 Results of P1, P4 and P5 (2026-12-25)

The pass rules were written before the first run and not changed. Raw results are in the private evidence member
(`campaigns/transport-restart-probes/`).

**P1, SSH library: `russh`.** The only candidate that passed every row on macOS, Linux and Windows.

| | Result |
|---|---|
| `russh` 0.67 | 0 failed key exchanges in 20,000 connections on each system. Cancels a silent agent, a dead address and a silent server in 0.2 s. All key types, including Ed25519 host keys on Windows. Builds with plain `cargo install` once gwz sets its `prebuilt-nasm` feature |
| libssh2, system crypto (today's) | Out: on Windows no Ed25519 host keys even with the build flag, and the flag must be set by hand. Its agent call hung for more than 8 s with no way to stop it (macOS, Linux) |
| libssh2 with OpenSSL | Out: does not build on Windows without installing Perl. Same agent hang |
| Installed `ssh` | Out: connection sharing works with neither Windows' nor Git's `ssh` |

Speed does not separate them. A first figure of 0.39 s against 0.59 s for a reused GitHub exchange came mostly from how the
probe was written. `TCP_NODELAY` must be set with any library: without it a reused exchange took 47 ms instead of 1.5 ms
on Linux. `russh` reports a connection lost during sign-in as a refusal, so gwz must tell the two apart. It brings about
120 more packages and the tokio runtime. **Not run:** the real Windows agent service and Pageant (L26, attended).

**P4, libgit2: gwz could do without the fork.** (The operator kept it, D15.) All rows pass on three systems with published `git2` 0.21 and `libgit2-sys` 0.18.8: a transport
per remote with no global registration, the exact failure kind in 64 of 64 cases, and a local fetch of refs that are not
commits. 349 lines, or 416 with the types a fork would need too; 120 are `unsafe`. Three things to carry:

- Clone copies the remote **without** its transport and silently used libgit2's own SSH, against R8. The glue avoids this, and
  gwz should also build libgit2 without `ssh` and `https` once each route is replaced (tried for `ssh://` on macOS only).
- The glue relies on one internal of `git2`, checked when it runs. An update of `git2` can turn that into a refusal.
- A full local import takes 5 to 10 times as long as `git fetch`, the same as libgit2 today, and cannot be cancelled yet.

**P5, child processes: yes for stopping them, with one conflict.** A stuck child and what it started are gone within 0.1 s, and
also when gwz itself is killed. Windows does this with a job; macOS and Linux need a small watcher process beside each
child. A new process group does not keep Ctrl-C from Git Bash programs or Windows' `ssh-keygen` (corrects L41). Children
that may ask a question must run one at a time, since a terminal serves one group. gwz without a console must start its
children detached on Windows, or `ssh-keygen` hangs. If gwz is killed during a prompt on Windows, the console stays with
echo off.

The conflict is with L42, "a running `git commit`, hook or signer finishes" on the first Ctrl-C:

- **Windows:** a signer must share the console to ask for its passphrase, and there Ctrl-C ends it. No way passes.
- **Linux:** a hook run by `dash` that reads the terminal ends too (inferred from two measured facts).
- **Danger:** with a new process group on Windows, Ctrl-C cut a pre-commit hook short and Git **still made the commit**, 4
  times in 4. That way must not be used, whatever is decided.

### 7.2 Decision page 2, SSH part: answered 2026-12-25

| | Question | Options | Recommendation and effect |
|---|---|---|---|
| D14 | SSH library | (a) `russh`; (b) libssh2 with OpenSSL, everyone who builds on Windows installs Perl, and gwz writes its own agent handling | **Answered 2026-12-25: (a), `russh`.** Closes L18, L19 and L23 |
| D15 | libgit2 | (a) published packages; (b) keep the fork | **Answered 2026-12-25: (b), keep the fork** unless there is a very good reason not to. Recommended was (a), and the evidence does not support it: the fork is about 95 lines of binding and one line of C, clone works through the normal call, and gwz should not need the 120 `unsafe` lines or the reliance on a `git2` internal (read from the diffs, not built). A later `git2` or libgit2 change is fixed in the fork |
| D16 | The first Ctrl-C while `gwz commit` runs Git, a hook or a signer | (a) it ends that commit at once, as plain Git does; (b) it lets the running commit finish and then stops, which cannot be kept on Windows when signing asks for a passphrase, nor for some Linux hooks | **Answered 2026-12-25: (a), it ends at once.** L42 is changed to match. gwz 1.0.21 already behaves this way in a terminal, because it has no handler and Ctrl-C reaches Git directly |

What D15 needs: the fork's two packages have only name placeholders on crates.io, so they must be published before the first
release that uses them (step 4.9), or `cargo install gwz` cannot build.

P2 and P3 bring their own questions later: the HTTPS stack, and whether Windows sign-in needs a child of its own.

## 8. Phases and steps

Each phase ends in a release or a decision. Steps marked with the same letter can run at the same time. Sizes are
production lines.

### Phase 0. Cut over and keep what we know (no product change)

| Step | Goal | |
|---|---|---|
| 0.1 | Operator answers decision page 1. **Done 2026-12-24** | |
| 0.2 | **Cut-over. Approved and done 2026-12-24.** In gwz-core, gwz-cli and gwz-py, create branch `main-old` at today's `main`. Then `main` gets a commit whose contents are exactly the release and whose parents are the release and old main, so nothing is force-pushed. Proof: same tree id as the release tag. A second commit in gwz-cli and gwz-py restores main's development form (`gwz-core` by path, development version, new lock); without it their checks fail on main, and a gwz-core change would not reach them. Each `release` branch then records that commit while keeping its pinned version, so later releases do not pick the path up. The gwz-dev root gets matching locks, member and Bazel lists. Tags are not touched. **Rehearsed in throwaway clones on 2026-12-24; what that added is below the table** Proof: checks green on main, and a dry run of the release script passes | |
| 0.3 | **Done 2026-12-24.** All 274 commits read and given one verdict: gwz-core's 56 mixed and 45 mostly ordinary ones, gwz-cli's 65 and gwz-py's 108. Take 23, redo 15, already in the release 10, later phases 67, drop 159. The table is in the private gwz-pm-evidence member. Take and redo feed phase 1. Old main's commits are picked one at a time; the branch is never merged | A |
| 0.4 | Checks as scripts, before the first new crate: capability table (one owner, one entry point, its users); same-code finder over the new crates and what they replace; one place that starts processes; no globals; allowed dependencies; size limits | A |
| 0.5 | **Done 2026-12-24.** Archive the superseded transport documents unchanged, bringing the active count to 57 of a cap of 75. 25 documents are listed; no script reads them. Goes in with 0.2 | A |

**What the rehearsal of 0.2 added.** Each is part of 0.2:

- The `release` branches hold 1.0.20: 1.0.21 shipped from hotfix branches. They first move forward to v1.0.21. Then the
  recording commit keeps the pin; without it, the next release would pick up the development path (shown both ways).
- 1.0.21 uses taut 0.9; the workspace has since moved to 0.10. The root therefore stops overriding `taut-shape` with the
  local checkout, and root CI installs taut 0.9.1 again. Three core tests and gwz-py's drift check also read the
  neighbouring `taut` checkout, so this workspace's `taut` member is set to v0.9.1. Taking 0.10 later is a separate change.
- CI at the release tags still asks for `macos-14` runners, which GitHub no longer serves. All three repositories need
  `macos-15` before their checks can run.
- Two document checks fail on the released pair itself (seven rows): they expect wording that the released docs do not
  have. The checks' rows change, not the product. Step 1.4b changes four of them back with the missing-remote fix.

One script does all of it, creates local commits only, and stops if any branch has moved since the rehearsal. **Proved on
macOS:** the three trees equal the release tags; core, gwz-cli and gwz-py suites, compatibility, pin and protocol checks
pass; a rehearsed gwz-cli 1.0.22 release merges, builds, tests and packages with the pin kept. gwz-py's release was
rehearsed only as far as the merge, because its script needs published tags. **Not proved:** Linux and Windows, which CI
covers after the push.

### Phase 1. Fix release from 1.0.21

Users get these fixes without waiting for a transport. Every row starts with a failing test; a bug that does not
reproduce is dropped.

| Step | Goal | Limit | |
|---|---|---:|---|
| 1.1 | A pull that fails on one member still records the members already moved, and reports all of them. Confirmed by reading: the function returns before the lock is written | 200 | A |
| 1.2 | The checkout that can delete a directory (L50) | 150 | A |
| 1.3 | Tag push, fetch and list run in parallel; a crashed worker returns its slot | 200 | B |
| 1.4a | From 0.3, errors and events: failed members appear once in the error list (core `150d489f`, `96d2b40a`; gwz-cli `99e96a4`, `236f753`; gwz-py `f471cb6`, `a7203d3`); events arrive in order (`0d355e3b`) | 300 | B |
| 1.4b | From 0.3, refusals: a lane merge accepts a member only the receiver has (`dca4a162`); an unknown `--remote` is reported as a missing remote; `fetch` checks SSH keys before starting, as pull and push do; paths that are not valid Unicode are refused instead of altered; large files no longer stop the history check (`197d4191`) | 350 | B |
| 1.4c | From 0.3, Python only: waiting for a result no longer freezes the event loop, and a failing call can no longer deadlock the interpreter (`53cb3e1`; measured on 1.0.21: frozen 530 ms of a 540 ms wait, 12 ms with the fix; it also fails `test_native_stream_yields_before_operation_result_is_ready` now and then on Windows); a reused request id no longer returns the old result; progress events are limited to one per 100 ms | 350 | B |
| 1.4d | From 0.3, tests and CI: collisions between test folders, leaked `git daemon` processes, Windows checks that hid failures, Rust tests on main for Windows and gwz-py | tests only | B |
| 1.5 | SSH default (D5), in core, gwz-cli and gwz-py, with the two tests that assume less than 10 s; the hanging MSYS agent socket gets a clear refusal; a Windows build without the key-exchange flag says so and names the variable to set. The real cure comes with P1's library | 200 | C |
| 1.6 | A credential helper is asked once, not again after a refusal. A broken line in a Git config file is no longer echoed: it can contain a proxy password. Name the file and line instead | 150 | C |
| 1.7 | Release | | |

Step 1.4 was one step of 400 lines before the triage. It is now three of 300 to 350 and one of tests: about 1,000
lines, all for faults in the released code.

**Exit:** each fix shown with the released command on three platforms.

### Phase 2. Probes P1 to P5

All five can run at once, and alongside phase 1, limited to three compiling at a time on one Mac. **Exit:** decision
page 2 answered.

### Phase 3. Prepare the ground, in released code

Every step replaces code that released commands already run.

| Step | Goal | Limit | |
|---|---|---:|---|
| 3.1 | New repository with checks on three platforms and a publish job. A released gwz-core cannot use an unpublished crate, and the first publication of each needs the operator's token | 200 | |
| 3.2 | `gwz-git-url`, and `gwz-connect` with only the call context and the failure kinds. Replace the five or more address classifiers and delete them | 500 | after 3.1 |
| 3.3 | `gwz-process`; move every process start in core, CLI and gwz-py onto it | 2 × 500 | A |
| 3.4 | Failure kinds kept through fetch, push, clone and pull | 300 | A |
| 3.5 | `gwz-credentials` starts with gwz's own helper call, through `gwz-process`, in place of the one inside `git2`, which cannot be timed or stopped. Also fixes helpers for IP-address hosts and stray line ends in passwords, both faults inside `git2` | 400 | after 3.3 |
| 3.6 | The 11 network methods leave the 105-method Git interface; each takes a call context; Ctrl-C is checked between members. libgit2's calls still cannot be interrupted, so a Ctrl-C inside one ends the process as it does today, after gwz has ended its children and released its lock | 450 | after 3.4 |

**Exit:** a normal release. Ctrl-C during a pull leaves no network child, helper or gwz lock, and names any lock file
git left, on three platforms, including against a server that accepts and then says nothing. L4, L6, L36 to L38 and L40
to L43 each have a passing test.

### Phase 4. First transport release: SSH reuse

| Step | Goal | Limit | |
|---|---|---:|---|
| 4.1 | `gwz-connect` gains the seam and its test kit, run directly and through a child process | 400 | |
| 4.2 | libgit2 over the seam, through the fork's transport per remote (D15). Core, CLI and gwz-git all use the fork, so one libgit2 is linked | 400 | after 4.1 |
| 4.3 | **One command first:** `gwz fetch` of one member over the seam, with one agent key and no pool, built from `main` on three platforms. Its code counts towards 4.5 to 4.7, and each later step extends what this command does | 800 | after 4.2 |
| 4.4 | `gwz-pool`, from old main's rules and tests | 2 × 500 | A |
| 4.5 | `gwz-ssh`: connect, host keys, key exchange | 2 × 500 | A |
| 4.6 | `gwz-credentials`: agents and key files | 2 × 450 | A |
| 4.7 | `gwz-ssh`: sign-in, streaming, stall clock, cancel | 3 × 500 | after 4.5, 4.6 |
| 4.8 | CLI and gwz-py use it, connection figures appear in the output (L7a), and **libgit2's SSH route is deleted** | 400 | |
| 4.9 | Measure and release | | |

Until 4.8 a small development program on `main` builds the connector and runs the real commands with it. The released
`gwz` does not, so `main` stays releasable and there is no build switch.

**Exit:** a pull never exceeds `--max-per-host`, and is no slower than 1.0.21 at the same setting, for 1, 8, 16 and 32
members and limits of 8 and 32, on three platforms. L1 to L26 each have a passing test, except L7 (phase 5) and L9a
(phase 7). Release notes say that there is no reuse between commands yet and that HTTPS is unchanged.

If a problem appears in the field, users go back to the previous release (D4).

**New estimate, 2026-12-25, from the sizes phase 3 really had.** Phase 3 came out about one and a half times its plan, but
not evenly. A crate that stands by itself stayed at or under its size (git addresses 362 of 400, credential helpers 294 of
400, processes 1,000 of 1,000). A step that has to reach every command took about twice its size (3.6: about 875 against
450). So in phase 4 only 4.2 and 4.8, which do that, are raised:

| Step | Planned | Expected | Why |
|---|---:|---:|---|
| 4.1 The seam and its test kit | 400 | 450 | Stands by itself |
| 4.2 libgit2 over the seam, on the fork | 400 | 700 to 800 | Core, CLI and gwz-git move together |
| 4.3 One command first | (800) | | Its code is part of 4.5 to 4.7 |
| 4.4 `gwz-pool` | 1,000 | 900 to 1,000 | Rules and tests exist on old main |
| 4.5 `gwz-ssh`: connect, host keys | 1,000 | 800 to 1,000 | `russh` does the key exchange; the probe needed 311 lines for a whole client |
| 4.6 `gwz-credentials`: agents, key files | 900 | 900 to 1,000 | `russh` talks to agents, the Windows pipe and Pageant |
| 4.7 `gwz-ssh`: sign-in, streaming, cancel | 1,500 | 1,000 to 1,500 | As 4.5 |
| 4.8 The programs use it; the old route goes | 400 | 800 to 900 | Reaches CLI, gwz-py and the output |
| **Total** | **5,600** | **5,550 to 6,650** | At phase 3's average overrun it would be 8,400 |

### Phase 5. HTTPS release

| Step | Goal | Limit | |
|---|---|---:|---|
| 5.1 | Helper answers keyed by origin, path and fetch-or-push class | 200 | A |
| 5.2 | `gwz-http`: connect, trust, proxy, by the P2 result | 2 × 500 | A |
| 5.3 | Basic sign-in, the list-then-transfer exchange with several rounds, redirects | 500 | after 5.2 |
| 5.4 | Connection-bound Windows sign-in | 500 | after 5.3 |
| 5.5 | Programs use it, and libgit2's HTTPS route is deleted. Every remote except a local path gets gwz's transport; one that no connector serves is refused. Core now contains no credential code | 300 | |
| 5.6 | Measure and release | | |

**Exit:** the five P2 rows pass through released commands; L7, L27 to L35 and L39 each have a passing test; the
dependency check for L44 passes. An HTTPS fetch at 1, 16 and 32 members is no slower than 1.0.21 at the same setting.
Old main missed this only on a Raspberry Pi, by 0.05 to 0.11 s: a miss that small goes in the release notes, a larger
one stops the release.

### Phase 6. The core without credentials: two processes

| Step | Goal | Limit |
|---|---|---:|
| 6.1 | `gwz-wire` over stdin and stdout passes the phase 4 test kit unchanged | 2 × 500 |
| 6.2 | `gwz core --stdio`; the client's admission rule (L45) | 500 |
| 6.3 | One flag runs any command split in two. Proof run: the core child under another account with no keys | 300 |
| 6.4 | Ctrl-C, a killed client and a killed core leave nothing behind | 300 |
| 6.5 | Release, including how the Python package ships the core program | |

**Exit:** clone, fetch, pull and push work split on three platforms, over SSH and HTTPS. L45 to L47a each have a passing
test.

### Phase 7. Python as a long-lived client

Can start after phase 4, beside phase 5. A `Client` object owns its connector, pool and operation store (400); overlap
and cancel per operation (400). **Exit:** two overlapping calls share a connection; cancelling one leaves the other
alone; closing the client frees everything. L8, L9a, L48 and L48a each have a passing test.

### Phase 8. Git library (separate track, not transport)

Runs in its own lane any time after phase 3, and never blocks a transport phase. Adopt gwz-git for reading; remove the
`git fetch` workaround (L49), through the fork's fix (D15); native commit and
tag where they match Git exactly; `gwz log` with a path filter without one process per commit. Limit 500 per step.
**Exit:** D6 holds and is tested with no `git` on the path.

## 9. Controls

Each control answers something that happened. Those marked ⚙ are scripts from step 0.4, because written rules were
broken within a week of being made.

| What went wrong | Control |
|---|---|
| Work grew through derived needs | Each new requirement names who asked: operator, measured fact or design preference. A preference cannot add a step |
| Decisions arrived one by one, already framed | Two decision pages. A later question must show at least two options, what a user would notice, and what it forces next. Never "accept all as recommended" for more than one page |
| Libraries built before use; replacements unfinished | ⚙ Every step is shown through a command built from `main`; by the end of its phase every crate has a caller in the released program, and the code it replaces is gone |
| The same thing built twice | ⚙ Capability table and same-code finder. Every step brief starts with "what already exists", with paths, and checks that the files it forbids are not the ones it needs |
| Documents reviewed in place of trying | Two rounds at most, then a prototype. One review per phase; two reviewers only for the wire format, secrets and releases |
| Ran far past estimates | ⚙ Three times a step's limit, or a crate's limit, **stops the work** |
| Windows found late | Windows is built and tested in the same step, with a named error for blocked programs. Each run records the machine's security state |
| Too many lanes | At most three; none may depend on another's unmerged interface |
| Two build shapes | ⚙ No build switch for unfinished code |
| "Nearly done" | Progress is the list of phase exits that pass through a released command, and the count of steps left |

**Stop rules (D7).** Any one stops the phase and brings a one-page report: a step at three times its limit, or a crate at its
limit; the number of steps left not falling for two weeks; six weeks without a release; a third structural fault in the
same crate; a need for a second stack, a build switch or an import from gwz-core; a phase needing more than two
decisions that page 1 and page 2 did not cover.

## 10. What to take from old main

Copy a file at a time into its new crate, with its tests, and cut what the seam no longer needs. None compiles
unchanged: the types around each have changed.

| Take | For | Verdict |
|---|---|---|
| Agent, Windows pipe and Pageant code (about 3,100 lines) | `gwz-credentials` | Only if P1 picks a library without it. Then decision page 2 resets the limits of that crate and step 4.6 from the measured size of what is taken, before phase 4 starts |
| Pool rules and tests from gwz-transport | `gwz-pool` | Take the rules that L8 to L15 need; leave the rest |
| Stall clock rule and its four tests; host-key and key-container readers | `gwz-ssh` | Take |
| Windows contained launch, and about 600 lines of containment tests from gwz-sspi | `gwz-process` | Take the idea and the tests |
| Controlled SSH server; NTLM, channel binding, proxy and helper rows | Tests | Take |
| gwz-git; the one-line libgit2 local fetch fix with its tests | Phase 8 | Take. Offer the fix upstream |
| HTTPS sign-in model; key exchange retry; helper runner | `gwz-http`, `gwz-ssh` | Read, then rewrite small |
| gwz-connection, session crates, socket carrier, spawn gate, the old signed-proof code (its rule stays, L9a), gwz-sspi worker, the 1.0.19 port | | Leave. Reference on `main-old` |

## 11. Limits of this work

- Nothing was compiled or run on 1.0.21 for this plan. Rows marked S come from reading source.
- The six research notes were cross-checked by two further readers. The 330 verdicts were given once each and not
  checked row by row.
- The decision record is a capture made by agents. It holds some choices twice, and some entries are commit messages
  rather than the operator's words. So "330" measures the load, not distinct choices.
- Three independent readers attacked the draft, on lost learnings, feasibility against the 1.0.21 source, and history.
  Their 34 findings are folded in; the corrected text has not been reviewed again.
- libcurl was checked through web search and published source listings only.
- Size limits rest on judgement. That is why they stop work instead of predicting it.
