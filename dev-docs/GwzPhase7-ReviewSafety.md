# GWZ phase 7 (a Python client that lives long): safety review

- **Object:** gwz-crates `7ce8da93e1a48ba6bd7f7e9ec9085584b257765f` against `d80ce814`; gwz-py `9e3effda7f05942219f9b23335cdce86f45e8278` against `db6c1895`
- **Date:** 2027-01-01
- **Axis:** safety: who is signed in as whom, and what is left behind
- **Verdict: NO-GO.** No P0 and no P1. Five P2 and four P3 are open.

The core of the sign-in rule holds. I found no way to use a pooled SSH connection after its only key, its server line or its agent was taken away. The open points are about connections that stay too long, `fork`, a failure that is remembered, local work that is cut, and servers that want two keys.

## Evidence base

**Read whole**
- Phase 7 plan.
- The diffs of the sources of gwz-ssh, gwz-http, gwz-credentials and of `gwz-py/native`.
- gwz-ssh: `lib.rs`, `session.rs`, `sign_in.rs`, `known_hosts.rs`, `dial.rs`, `engine.rs`, `conversation.rs`.
- gwz-credentials: `identities.rs`, `agent.rs`, `keyfile.rs`.
- gwz-http: `session.rs`, `dial.rs`, `tls.rs`, `link.rs`.
- gwz-pool: `pool.rs`, `lease.rs`. gwz-connect: `cancel.rs`. gwz-process: `unix/group.rs`.
- gwz-py: `host.rs`, `shims.rs`, `lib.rs`, `dispatch/remote.rs`.

**Read in part**
- `exchange.rs`, gwz-http `lib.rs`, `book.rs`, gwz-py `operations.rs`, `bridge.py`, `client.py`.
- The signature checks of ssh-key 0.7.1, the agent client of russh 0.67.1, and the tests.
- The new README section and section 1.4.0 of `Releases.md`.

**Ran**, on macOS only, with Python 3.12, a throwaway home, no agent of the user, loopback only:
- Throwaway tests named `probe_*` and `probe2_*` in `gwz-crates/crates/gwz-ssh/tests/ssh/reuse.rs`.
- `gwz-py/src/tests/test_zz_safety_probe*.py`, five files.
- The Python probes used the extension that was already in the copy. I did not rebuild it. It was built before the two commits were made, but it has the new `Host`.

I ran nothing on Linux or Windows, and no whole suite.

## Findings

### F1 (P2). An idle client never closes its signed-in connections

- **Place:** `gwz-py/README.md:58`, `gwz-py/src/gwz/bridge.py:219`, `gwz-pool/src/pool.rs:17`, `gwz-py/native/src/host.rs:131-150`.
- **Rule:** the README and the bridge say that connections are "closed after a minute without use". The plan says a connector is kept "for ten minutes at most".
- **Cause:** nothing keeps either time. The pool has no thread and closes idle connections only when it is used next. The ten minutes are only looked at when the next remote operation begins.
- **Steps (ran):**
  - One clone over SSH, then no call: the `sshd` session was still alive after 100 s. A local call after that did not close it.
  - The same over HTTP after 75 s, and in Rust with the stand-in server after 70 s with an empty agent.
- **Effect:**
  - A program that fetches once and then waits for days keeps a signed-in SSH session, its threads and a place at the server.
  - GWZ asks the server for a sign of life every 60 s, so the session tends to stay up.
  - It stays also after `ssh-add -D`. It cannot be used then without a new proof, but it is there. 1.3.0 closed connections at the end of each operation.
- **Correction:** a timer in the host that closes what is over its time.
- **Test:** one operation, no further call, and the server sees the end within about 70 s.
- **GO when:** that test passes. Changing only the text would remove the false statement, but not what is left behind.

### F2 (P2). After `fork`, the child uses the parent's connections

- **Place:** `gwz-py/native/src/host.rs:131-150` (`Owner::remotes`). Nothing notices that the process is another one.
- **Rule:** the plan allows "no connection sharing between programs". This also worked before, and still works with `keep_connections=False`.
- **Steps (ran):** a client fetches, the program calls `os.fork`, and the child fetches with the same client.
  - **HTTP and HTTPS:** the child sent its request on the parent's own connection. The server saw it there, inside the parent's TLS session. Then the child died with signal 5. The parent lost that connection and made a new one.
  - **SSH:** the child's first fetch took 9 s and failed with "gwz's own part of the connection broke down". The next two failed at once with the same text.
  - **With `keep_connections=False`:** all of the child's calls over HTTP and SSH ended as the parent's did.
- **Effect:**
  - `fork` is the usual start method of `multiprocessing` on Linux up to Python 3.13. A client made before the workers start breaks in them by default.
  - **Reasoned, not run:** parent and child hold copies of the same TLS keys and counters. If both send, or two children do, two different texts are encrypted with the same key and nonce. That weakens the protection of those requests, which can carry a password.
- **Correction:** keep the process number with the connectors and the running work. In another process, leave the old ones alone without closing them, and begin anew. `os.register_at_fork` can do the same.
- **Test:** fetch, fork, fetch in the child and then in the parent, over HTTPS and SSH. Both end well, and the server sees no request of the child on the parent's connection.
- **GO when:** that test passes on Linux and macOS.

### F3 (P2). A certificate file that could not be read once stays unreadable for ten minutes

- **Place:** `gwz-http/src/tls.rs:34` and `:84`. The stored value is a `Result`, so a failure is kept too. `Http::for_operation` shares it.
- **Rule:** recovery and diagnosis. The plan accepts that *certificates* are up to ten minutes old. It does not say that a *failure* is.
- **Steps (ran):** `GIT_SSL_CAINFO` names a file that is not there, and a fetch fails. I wrote the file and fetched twice more. Both said "the certificate file that GIT_SSL_CAINFO names cannot be read", which was no longer true. With `keep_connections=False` the second fetch read the file.
- **Effect:** the message sends the user to a file that is in order. A service whose certificates are put in place a little late fails for up to ten minutes. 1.3.0 recovered at the next call.
- **Correction:** do not keep a failure past its operation.
- **Test:** the steps above, and the second fetch reads the file.
- **GO when:** it passes.

### F4 (P2). The end of Python cuts local work in the middle, without a word

- **Place:** `gwz-py/src/gwz/bridge.py:20` and `:173-202`. In `shims.rs`, `local()` gives a new `Cancel` that nobody holds, so `close` cannot stop these calls. `merge` uses it too.
- **Rule:** L48a and the release note are about a call that waits for a *server*. The README says that what still runs "is cancelled". Local work is not; it is killed after one second.
- **Steps (ran):** `client.switch("big")` on a member with 30,000 files. The main coroutine ends after 0.7 s, so `asyncio.run` cancels the task.

  | Threads | Exit code | Time | Result |
  |---|---:|---:|---|
  | As now | 0 | 1.8 s | Nothing printed; branch still `main`; 32 untracked folders |
  | As before (`asyncio.to_thread` put back) | 0 | 6.5 s | The switch was complete |

  In a run with 40,000 files, the next `switch` was then refused with `DirtyMember`.
- **Effect:** a half-written working tree that the user has to clean by hand, and a program that reports success. `merge`, `branch`, `stash`, `add` and local clones take the same way; I did not run those.
- **Correction:** let only work that can be cancelled be cut off. Wait for local work that changes files, as before, or give it a cancel that stops at a safe point. Whichever is chosen, say it in the release notes.
- **Test:** the steps above. Afterwards the tree is either as before or complete.
- **GO when:** it passes, or the operator rules that local work may be cut and the README, release notes and an error message say so.

### F5 (P2). With a server that wants two keys, only the last one is proved again

- **Place:** `gwz-ssh/src/session/sign_in.rs:318-322` and `:212`. A key that was accepted "but not as enough" is only kept as text for an error.
- **Rule:** L9a: the agent signs again with the key that the server took. Here the server took two.
- **Steps (ran, `probe_two_keys`):** a server that wants keys 1 and 2. One operation signs in. Key 1 is taken out of the agent. A new sign-in fails with "the server wants more than the key …". A later operation of the old connector used the connection (`reused: true`).
- **Effect:** the user takes a key away, and GWZ goes on with access that needed it. It is limited to such servers (`AuthenticationMethods publickey,publickey`) and to ten minutes.
- **Correction:** remember every key that the server accepted, and prove each, or do not reuse such a connection.
- **Test:** the probe, expecting a refusal.
- **GO when:** it passes.

### F6 (P3). A later operation can act as another user than a new sign-in would

- **Place:** `gwz-ssh/src/session/sign_in.rs`, `holds_good`. It asks only whether the agent still holds the key. The pool's name for all agent keys is just `agent`.
- **Steps (ran, `probe2_order`):** signed in with key 1. The agent then held key 7 and after it key 1. The later operation went on as key 1. A new connector signed in as key 7.
- **Effect:** somebody who changes the account by changing the order of the keys pushes as the old one for up to ten minutes. L9a taken literally allows it.
- **Correction:** reuse only if the keys before the accepted one are the same as at the sign-in. Or document it.
- **GO when:** it does not hold up a GO; either correction closes it.

### F7 (P3). A key that asks for a touch asks once for each connection, not for each call

- **Place:** `gwz-py/README.md:58-63`, `gwz-cli/docs/Releases.md`, section 1.4.0: "your key signs once more for each call".
- **Steps (ran, `probe_many_connections_sign_each`):** one later operation over four kept connections asked the agent four times.
- **Effect:** a user of a hardware key is told to expect one touch and gets several. Reasoned: if he refuses one, the new connection asks again.
- **Correction:** correct both texts, or prove a key once for each operation.
- **GO when:** it does not hold up a GO; correct texts close it.

### F8 (P3). A client that is forgotten while it works is not closed at the end of Python

- **Place:** `gwz-py/src/gwz/bridge.py:248-249`. The handler for the end is removed as soon as the bridge is collected, though its work still runs.
- **Rule:** plan, section 3: at the end "every open host is closed".
- **Steps (ran):** submit a fetch to a silent server, drop the client, end Python. The closing step did not run. With the client kept it did.
- **Effect:** the work gets neither a cancel nor its second of grace, and until then nobody can stop it. In 60 runs over HTTPS no crash followed.
- **Correction:** keep the host, not the bridge, for the end, until it has no work.
- **GO when:** it does not hold up a GO.

### F9 (P3, reasoned only). One second for each client, not for all

- **Place:** `gwz-py/src/gwz/bridge.py:197-202`. Each bridge has its own handler, and Python runs them one after the other, each with 1,000 ms.
- **Effect:** ten clients with local work that cannot be cancelled hold up the end for about ten seconds. L48a and the README speak of one.
- **Correction:** one handler with one deadline that first cancels all and then waits.
- **GO when:** it does not hold up a GO.

## Tried and not broken

**SSH reuse (ran)**
- Each of these ended the reuse. The failure said why, and no service was started on the old connection:
  - the server's key revoked by a pattern
  - another key listed
  - the line only for another port
  - `known_hosts` gone
  - the agent's socket gone
- 16 threads ran 20 operations each over at most three connections, with one in five given up. Nothing hung or failed.

**SSH reuse (read)**
- A connection has one borrower at a time, so a proof never runs beside another operation's transfer.
- A failed, cancelled or late proof closes the connection, because the lease is dropped.
- A connection opened with a password, a helper's answer or no proof at all has no key, and is closed.
- User, host, port, chosen key and password are in the pool's key. Other settings make another connector.
- An agent that hangs ends the operation after two minutes, as in a new sign-in.

**`Identities::prove` (read)**
- The text has the SSHSIG form with a purpose of its own. A sign-in text begins with the length of the session number, so neither can pass for the other.
- The signature is checked against the key that the server took. For a certificate that is the key inside it.
- RSA asks for SHA-512, and the check uses the hash that the signature names. The existing tests cover certificates, RSA files, a refusing agent and nonsense.
- The library can also check the two kinds of hardware key. I had none to try.

**HTTPS reuse (read)**
- Sign-ins, redirects, warnings and rules are new for each operation. There are no cookies.
- The proxy's identity is in the pool's key.
- A connection signed in with the Windows session carries the operation's number.

**Settings that are not compared (read)**
- `PATH`, `GIT_*` and Git's configuration are read when a helper starts or a remote is opened, so they are not stale.
- `HOME`, `SSH_AUTH_SOCK`, the proxies and the names of the certificate files are compared. The content of those files is the documented ten minutes, apart from F3.

**Secrets (read)**
- No password of a helper outlives its operation in the sign-in memory. Records now go after 100.
- The proxy settings, which can hold a password, stay with the connector, and so as long as F1 lets it.

**Close and end**
- Python's lock is not held while `close` waits (read).
- PyO3 0.28.3 lets late threads hang instead of unwinding (read).
- On macOS and Linux a helper's group is killed by its guard when GWZ goes, however it goes (read).
- A forked child that ended while the parent waited for a credential helper did not disturb the parent (ran).
- An operation that began before `close` can still store an empty connector in the closed host. It is cancelled and opens nothing (read).

## What makes this a GO

F1 to F5 corrected, each with its test, or an operator's ruling on F4 that is written in the documents. F6 to F9 can follow later. The texts of F7 should be right before 1.4.0.
