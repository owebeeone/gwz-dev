# Review of phase 7 (a Python client that lives long): code axis

**Object:** gwz-crates `7ce8da93e1a48ba6bd7f7e9ec9085584b257765f` (baseline `d80ce8146a5be4d3c6627113e6c7ae5734b38f7c`); gwz-py `9e3effda7f05942219f9b23335cdce86f45e8278` (baseline `db6c18955868ff78c27517702aa8b764d34308f6`); gwz-core and gwz-cli pins and release notes.
**Date:** 2027-01-01
**Axis:** CODE
**Verdict: NO-GO.** One P1 and five P2 are open.

## Evidence base

- **Read whole:** the brief, the plan, the README, release notes 1.4.0, `host.rs`, `lib.rs`, `shims.rs`, `dispatch/mod.rs`, `dispatch/merge.rs`, `diff_logs.rs`, `log_outputs.rs`, `bridge.py`, `test_native_host.py`, and the source and test diff of gwz-crates.
- **Read in part:** `operations.rs`, `client.py`, `cli.py`, the pool, the SSH connector, and the two output registries in gwz-core. Of `dispatch/remote.rs` only the diff. I did not read `dispatch/local_family.rs`.
- **Ran, on macOS with Python 3.12:**
  - I built the extension (debug) from this revision in my copy.
  - `test_native_host.py`, `test_native_ssh.py` and `test_operation_records.py` passed (35 tests).
  - `gwz-crates/scripts/check.py` passed.
  - I ran probes on 127.0.0.1 and in throwaway workspaces, and three source mutations plus one without the exit hook.
  - I did not run the Rust suites.

## Findings

### F1 (P1): the end of Python can cut a write to the working tree in half

**Place:** `gwz-py/src/gwz/bridge.py:173-193` (daemon threads), `:311` (`work.cancel()`), `:197-201` (one second at exit).

**Rule:** a program that ends must not leave a repository half written. The plan's L48a is about calls that wait for a server. At the baseline, `asyncio.run` waited for the call's thread.

**Ran:** a member had 30,000 modified files. I started `client.stash(op="push")` on a client without `async with`. I returned from `main` once the first file had been reset. `asyncio.run` cancelled the task. `Cancel.cancel()` does not stop local work, so the await was dropped, and Python exited.

**Result:**
- The script ended normally, with exit status 0.
- One tracked file was **deleted** from the working tree (status `D`).
- 23,030 files were still modified; the rest had been reset.
- The stash entry existed.

A control run, with `_in_thread` replaced by `asyncio.to_thread` to stand for the baseline, finished the stash and left a clean tree.

**Effect:** the checkout is damaged and nothing says so. I ran only stash. By reasoning, the same applies to `merge`, `stage`, branch switches and other local writes:
- after `wait_for` times out and the script then ends;
- when a sibling task fails and the script exits;
- on Ctrl-C under `asyncio.run`.

With `async with`, the close on the way out waits, unless it is cancelled a second time.

The release notes speak only of a call that waits for a server. The README says "has one second to end".

**Correction:** at exit, and for an abandoned call, leave behind only work that cannot be writing, such as a wait on a server. Wait without a limit for local writes. One way is for the native side to report whether the work is at a server.

**Test:** the probe above. After the program ends, the tree is either as before or as after the call.

### F2 (P2): `close` during a stream ends it with "operation not found"

**Place:** `gwz-py/src/gwz/client.py:204-206` and `:367-369`.

**Rule:** plan section 3: close cancels what runs. The caller should learn that it was cancelled.

**Ran:** I started `client.fetch_stream()` against a silent server, then called `await client.close()`. The stream raised:

`GwzBridgeError: native operation result lookup failed for op_req_…: operation … not found (of those that have ended, the last 100 are kept)`

**Cause:** `_stream_call` reads `self.bridge` again after the events. `close` has already cleared it, so a new bridge with a new, empty host is made.

**Effect:**
- The cancel is lost.
- The message blames the record limit, which is wrong.
- The new bridge is never closed by the caller's `close`.

The same applies to `async with` ending while a task still reads a stream. By reasoning, `diff_output` and `log_output` also end or release on the wrong host after a close.

**Correction:** take the bridge once at the start of each operation and use that object to its end.

**Test:** close during a `*_stream`; expect the cancelled result.

### F3 (P2): closing a client closes a bridge that the caller gave, for good

**Place:** `client.py:200-212`, `bridge.py:256`.

**Rule:** public behaviour must not change silently. The `Client` docstring says "A client that is used again afterwards begins anew".

**Ran:** one `NativeCoreBridge()` was passed to `async with Client(bridge=b)`, and later to a second one. The second failed with `InvalidRequest: the client is closed`. Reusing the first client object failed the same way.

**Effect:** at the baseline the bridge had no `close`, so sharing it between clients or reusing it worked. This is not in the release notes, and the docstring is false for a given bridge. `test_native_host.py` asserts the refusal only for a second, new client.

**Correction:** either a client closes only a bridge that it made, or the change is stated in the release notes and the docstring. The first is safer.

**Test:** two `async with` blocks in turn on one given bridge.

### F4 (P2): idle connections are not closed after a minute

**Place:** `gwz-crates/crates/gwz-pool/src/pool.rs:17` ("closed when the pool is used next"); `README.md:58`; `bridge.py:219`.

**Rule:** the README and the docstring both say that connections are closed after a minute without use.

**Ran:** after one call I left the client idle for 90 s. The HTTP connection was still open. The SSH session to a throwaway `sshd` was still alive.

**Effect:** a program that runs for days and then sits idle holds its connections until the next call or `close`. Over SSH they are kept alive on purpose (`session.rs:90`, a keepalive every 60 s). The ten-minute limit is likewise checked only when a call is made.

**Correction:** sweep the pool and the kept connector on a timer that `close` ends. The other choice is to state the true behaviour and accept it.

**Test:** with short pool times, open a connection, do nothing, and check that the server sees it close.

### F5 (P2): `diff` and `log` outputs still grow without limit

**Place:** `host.rs:23-24`, `lib.rs:247-273`. Nothing calls `DiffLogRegistry::release`.

**Rule:** plan section 1 and release notes: "Memory no longer grows". The plan says a client owns its records and closing frees them.

**Ran:**
- With `keep_operations=1`, 100 calls of `diff(output_format="patch")`, each read to the end, raised resident memory from 79 MB to 259 MB, about 1.8 MB each.
- The first log could still be read in full after those 100.
- 100 calls of `log()` whose output was not read took the open file descriptors from 9 to 109.

**Effect:** a long-running program grows until `close`, and `log` can use up its file descriptors. The old global stores did the same; what is wrong now is the claim.

**Correction:**
- Release a diff log when its last reader ends.
- Bound the unread diff and log outputs, for example by `keep_operations`.

**Test:** count the registry entries after 1,000 diffs and logs, both read and unread.

### F6 (P2): concurrent calls are no longer bounded, and now fail

**Place:** `bridge.py:173-194`, one new thread for each native call.

**Rule:** compatibility. At the baseline, `asyncio.to_thread` used the loop's bounded executor.

**Ran:** with a soft limit of 256 open files (the macOS default), I gathered 1,000 `client.status()` calls.
- Control with `asyncio.to_thread`: 17 threads at the peak, no failures.
- This revision: 1,001 threads, **506 calls failed** with `GitCommandFailed: ... Too many open files`.

**Effect:** code that worked by gathering many calls now fails. `loop.set_default_executor` also no longer has any effect. Neither is in the release notes.

**Correction:** use daemon workers with a fixed maximum and a queue. Waits for events or results must not take the places that running work needs.

**Test:** the probe above; also assert a bound on the thread count.

### F7 (P3): the key signs once for each reused connection, not once for each call

**Place:** `gwz-crates/crates/gwz-ssh/src/lib.rs:219-227`; release notes, "your key signs once more for each call"; `README.md:60`, "a key that asks for a touch asks for each call".

**By reasoning:** the mark is kept on each connection. A call that reuses eight pooled connections signs up to eight times.

**Effect:** a user of a touch key or `ssh-add -c` may be asked several times in one fetch.

**Correction:** say "for each connection that it uses again", or remember the proof for each operation and key.

**Test:** open two connections in one operation, reuse both in the next, and count the agent's requests.

### F8 (P3): some rows of plan section 5 are not proved

**Ran (mutations):**

| Mutation | Result |
|---|---|
| `close` keeps the connectors | caught (SSH test) |
| Settings are not compared | caught (proxy test) |
| Default `keep_operations` changed from 100 to `None` in `client.py` and `bridge.py` | **all 35 tests pass** |
| `atexit.register` removed | **all 24 host tests pass** |

**Also, by search:**
- No test of L8 as the plan words it: two overlapping calls of one client, one cancelled, and a third that reuses the connection. Nothing tests a cancel across `for_operation`.
- "1,000 operations leave 100 records" is tested only on the store, with 100 passed in.
- No test of exit during local work (F1) or of `close` during a stream (F2).

**Effect:** the default that keeps memory bounded, the exit hook and L8 could break unnoticed.

**Correction and test:**
- Check the record count through a default `Client`.
- Have the exit test assert that the silent server saw its connection closed by the cancel.
- Add the L8 scenario against a loopback server.

## Tried and could not break

- **GIL and locks:**
  - The waits I looked at (`close`, results, events, diff and log reads, `submit`) release the GIL.
  - The connectors lock is not held while old connections are dropped.
  - `result()` and `merge_response()` drop the state lock before they build a Python error.
- **Poisoned locks:** the paths that run from a drop take a poisoned lock and do not panic.
- **Record eviction:** running records are never pushed out. A reused request ID does not let the old writer evict the new record. A reader can lose a record only after more than `keep_operations` later operations, which is documented.
- **Handlers without a connector:** the local handlers no longer get one. I found no remote access reached through them.
- **SSH second proof:** I found no way in the code to reuse a connection after the key or the `known_hosts` line is gone. The agent's signature format, including that of security keys, matches what `prove` parses.
- **gwz-crates 0.3.1:** the public additions are additive and documented. The checker's limits, globals and `cfg` rules pass. I saw no house-rule breach in the changed code.

**Noted, not raised:** a call that reaches `Owner::remotes()` after `close` has taken the connectors stores a new set, which stays until the host is dropped (`host.rs:106-157`). It is cancelled by then, so I see no connection opened. `Client(keep_operations=0)` raises only at first use.

## What would make me say GO

| Finding | Needed |
|---|---|
| F1 | The stash probe ends with a whole tree, and a test holds it |
| F2 | A stream closed under it reports the cancel, and no second bridge is made |
| F3 | A given bridge survives `async with`, or the break is decided and written in the release notes |
| F4 | Idle connections close on time, or the README, docstring and plan say they do not |
| F5 | Outputs are released or bounded, or the "memory no longer grows" claim excludes them by name |
| F6 | The 1,000-call probe has no failures |
| F7, F8 | These do not block GO. Correct the wording and add the missing tests |
