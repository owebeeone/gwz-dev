# Review of phase 7 (a Python client that lives long): code axis, round 2

**Object:** gwz-crates `38c934fe4c33362774eb74696b00224286d787f2`; gwz-py `3af6bab318ddb05ec493263dfbfdf8d1b611253c`; gwz-core `652657b5741992364f7ed48540b22fdf62a9018b`; gwz-cli `f8b69bc9475d2e896570b76833d22f4792cb32d9`.
**Date:** 2027-01-01
**Axis:** CODE
**Verdict: NO-GO.** F1 to F8 are closed, two of them with a small remainder. The corrections bring two new P2 faults.

## Closure of F1 to F8

All runs were on macOS with Python 3.12, on 127.0.0.1 and in throwaway workspaces. `test_native_host.py`, `test_native_ssh.py` and `test_operation_records.py` passed (51 tests).

| Finding | State | What I ran |
|---|---|---|
| F1: exit cuts a write in half | **Closed** | The stash probe with 30,000 files. The call was unfinished when `main` returned. The tree was clean afterwards and the stash was there. My old control run no longer works, because an internal signature changed. |
| F2: `close` during a stream | **Closed** | `close` during `fetch_stream` against a silent server now raises `GwzOperationError`. The committed test also asserts "cancelled" and that the same bridge is read. |
| F3: a given bridge is closed | **Closed** | One bridge across two `async with` blocks works, and so does reusing the client. See N3. |
| F4: idle connections stay | **Closed** | After 90 s idle the HTTP connection was closed and no SSH session was alive. |
| F5: outputs without limit | **Closed** | With `keep_operations=1`, 200 diffs took memory from 66 to 72 MB, and the first log was released. 100 unread `log()` calls took open files from 9 to 10. |
| F6: calls without a bound | **Closed** for one client | 1,000 `status()` calls on one client, limit 256 files: 17 threads, no failures. See N4. |
| F7: one signature for each connection | **Closed** | The `gwz-ssh` reuse tests, including `a_key_signs_once_for_all_connections_of_a_later_operation`, passed. The way it was done brings N1. |
| F8: missing tests | **Closed** | Default `keep_operations` set to `None`: 4 tests fail. `atexit.register` removed: 4 tests fail. |

## New findings

### N1 (P2): what one connection finds about the order of keys is used for another

**Architectural:** no.

**Place:** `gwz-crates/crates/gwz-ssh/src/session/sign_in.rs:246-264`.

**Rule:** a connection is used again only if each key that the agent would offer before its key was refused **at that connection's sign-in**. The method's own comment and the RemPlan row for S F6 say this.

**Cause:** `proved` is stored under the pool identity (`"agent"`, or the key file) and the key. The value holds both the signature and the order check. The order check uses `self.refused`, which differs from one connection to another. It is then returned for every host that the same key signed in to.

**Ran:** a probe test in `reuse.rs` with two servers that both take key 2 only.
1. With key 2 alone in the agent, connect to server A. Nothing is refused.
2. With keys 1 and 2, connect to server B. Key 1 is refused.
3. In a new operation, use B again and then A.

The connection to A was used again, although key 1 would be offered first now and A was never asked about it. The probe failed with "reused although key 1 would be offered first".

**Effect:** a later operation can act on a server as the old identity, where a new sign-in would use the new one. This is the fault that S F6 was meant to end. Whether it happens depends on which connection is checked first.

**Correction:** remember only whether the key signed. Check the order for each connection against that connection's refused list. Keep the offers of the operation if asking the agent again is to be avoided.

**Test:** the probe above. It needs a limit above 1 per host; with 1 the second server pushes out the first connection and the test passes for the wrong reason.

### N2 (P2): a forked child that drops a client it never used is killed

**Architectural:** no.

**Place:** `gwz-py/src/gwz/bridge.py:260-264` and `:325-332`; `gwz-py/native/src/lib.rs:109-113`.

**Rule:** RemPlan, S F2: in a process that did not make it, a bridge leaves its host alone, "neither using nor closing it".

**Cause:** `leave()` is called only when the child asks for `_host`. A child that just lets the client go drops the host, and with it the parent's connectors, in a process that does not have their threads. `_forgotten` removes the exit hook there and leaves nothing to keep the host.

**Ran:** the parent fetches once and forks. The child runs `del client; gc.collect()`.
- The child died with `SIGTRAP`, over an `http://` and over an `https://` address.
- In three further runs each: without `leave()` it died all three times. With `client.bridge._host` read first, so that `leave()` ran, it exited 0 all three times.
- A child that used the client exited 0. So did a child that never touched it and called `sys.exit(0)`.

**Effect:** a forked worker crashes when a client that it inherited is collected. That can happen without any line of the program naming the client. I did not find which part of the drop traps. I ran this on macOS only.

**Correction:** decide it where the host is dropped: the native owner records its process ID, and in another process forgets its connectors instead of dropping them. `os.register_at_fork` that leaves every living host would also work.

**Test:** the fork test, with a child that only drops the client and collects.

### N3 (P3): a caller's own bridge with `close()` is no longer closed

**Architectural:** no.

**Place:** `gwz-py/src/gwz/client.py:205-209`; `gwz-cli/docs/Releases.md`, section 1.4.0.

**Rule:** a change of public behaviour is in the release notes.

**By reasoning, from the diff:** at the baseline, `__aexit__` called and awaited `close` on any bridge that had one, a given one too. Now a given bridge is left alone. The docstring says so. The release notes do not.

**Effect:** a program with its own bridge, for example a remote adapter, and `async with` now leaks what that bridge holds. My F3 suggestion led here.

**Correction:** one line in the release notes.

**Test:** a stand-in bridge with `close`; assert that the client does not call it.

### N4 (P3): the bound on threads is for each bridge, not for the program

**Architectural:** no.

**Place:** `gwz-py/src/gwz/bridge.py:23` and `:320`; `client.py:1338-1340`.

**Rule:** compatibility, as in F6. `asyncio.to_thread` bounded all clients of a loop together.

**Ran:** 1,000 `gwz.status(root=...)` calls gathered, limit 256 files. This public helper makes a client for each call.
- This revision: 989 threads, **341 calls failed** with "Too many open files" (411 in an earlier run).
- Control with `asyncio.to_thread`: 17 threads, no failures.

**Effect:** many gathered calls over many clients, or through `status()`, fail where they worked before. I rate it below F6 because it needs many clients at once.

**Correction:** one bound shared by all bridges of the process or of the event loop, held by an explicit owner. The other choice is to say in the release notes that the bound is per client.

**Test:** the probe above.

## Noted, not raised

- **Idle connections and local calls:** any call resets the minute, also `ls()`. With one `ls()` every 20 s, the HTTP connection was still open after 160 s. This is what "when nothing has run for a minute" says.
- **A fork child with several threads (by reasoning):** `_begin` records the new process ID before it opens the new host (`bridge.py:315-316`). A second thread could see the ID and take the parent's host.

## What would make me say GO

| Finding | Needed |
|---|---|
| N1 | The order is judged for each connection, and the two-server test is in the suite |
| N2 | A child that only drops an inherited client lives, and a test holds it |
| N3, N4 | These do not block GO. A line in the release notes closes each |

My probes were added in my copy only and then removed or restored. I did not run the whole Rust or Python suites.
