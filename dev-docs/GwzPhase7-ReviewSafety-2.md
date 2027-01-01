# GWZ phase 7 (a Python client that lives long): safety review, round 2

- **Object:** gwz-crates `38c934fe4c33362774eb74696b00224286d787f2`, gwz-py `3af6bab318ddb05ec493263dfbfdf8d1b611253c`, gwz-core `652657b5741992364f7ed48540b22fdf62a9018b`, gwz-cli `f8b69bc9475d2e896570b76833d22f4792cb32d9`
- **Date:** 2027-01-01
- **Axis:** safety: who is signed in as whom, and what is left behind. Only F1 to F9 of round 1 and their corrections.
- **Verdict: NO-GO.** One P2 is open: N1, the rest of F2. Its correction is a few lines, and I tried one. Four P3 are open too, and do not hold up a GO.

## Evidence base

- **Read:** `GwzPhase7-RemPlan.md`; the source changes of gwz-crates since `7ce8da9` and of gwz-py since `9e3effd`; their new tests; the new texts in the README and in section 1.4.0 of `Releases.md`.
- **Ran:** my probes of round 1, with one adapted to the new `bridge.py`, and new ones. They are `probe_*`, `probe2_*` and `probe3_*` in the SSH tests, and `test_zz_safety_probe*.py` in gwz-py, all in my copy only.
- **Where:** macOS, Python 3.12, throwaway home, loopback, the native extension that came with the copy. Nothing on Linux or Windows, and no whole suite.

## Closure of round 1

| Finding | State | What I ran |
|---|---|---|
| F1 idle connections stay | **Closed** | One clone over SSH, then no call: the `sshd` session had ended after 60 s. Over HTTP the connection was closed when I looked after 75 s. A narrower case is N4 |
| F2 `fork` | **Open in part** | A child that uses the client works over HTTP and SSH, with one child and with two, and with the core inside and in a child process. Each child had a connection of its own, and the parent kept its own. Over HTTPS the child no longer touched the parent's TLS connection. A child that does not use the client crashes: N1 |
| F3 late certificate file | **Closed** | The fetch after the file was written read it, with the same client |
| F4 cut switch | **Closed** | `switch` with 40,000 files, and the program ends during it. Python waited 7.7 s in all. Branch `big`, clean tree, no lock file, and the next `switch` was ok |
| F5 two keys | **Closed** | With one key gone, the later operation is refused: "the server wants more than the key …" |
| F6 order of the keys | **Open in part** | With one server, the later operation now signs in with key 7, as a new connector does. With two servers the old fault comes back: N2. This is P3 |
| F7 several connections | **Closed** | Four kept connections, one later operation: one signature, not four. The texts are right |
| F8 forgotten client | **Closed** | The hook at the end now runs for a client that was dropped during a fetch. What is left behind is N5 |
| F9 one second for each client | **Closed** | Read only. The limit of one second is gone. Work that waits for a server is cancelled and ends at once |

## New findings

### N1 (P2, not architectural). A forked child that does not use the client crashes at its ordinary end

- **Place:** `gwz-py/src/gwz/bridge.py:250` (`_at_end`) and `:260` (`_forgotten`). `Host.leave` is called only when the child *uses* the bridge.
- **Rule:** the remediation plan says that in another process a bridge leaves its host alone, "neither using nor closing it".
- **Cause:** if the child never touches the client, Python frees the host when the client is dropped or when Python ends. That closes the parent's connections in the child.
- **Steps (ran):** a client fetches once. The program calls `os.fork`.

  | The child then | HTTP | SSH |
  |---|---|---|
  | calls `sys.exit(0)` | killed by signal 5 | killed by signal 5 |
  | drops the client | killed by signal 5 | killed by signal 5 |
  | calls `client.close()` first | 0 | 0 |
  | uses the client first | 0 | 0 |

  With `keep_connections=False`, `sys.exit(0)` over HTTP gave 0. Children of `multiprocessing` also ended with 0.
- **Effect:**
  - A program with a client in the parent and a child that has nothing to do with GWZ now sees that child fail. This is the default setting.
  - The parent's connection went on working on macOS.
  - **Reasoned, not run:** on Linux the crash may not come. Instead, closing there can take the parent's socket out of the list that both processes share, so that the parent no longer hears from its server.
- **Correction:** call `host.leave()` in both functions when the process is another one. I tried exactly that in my copy. All the cases in the table that had crashed then ended with 0, and the parent kept its connection.
- **Test:** the table above, over HTTP and SSH, on macOS and Linux. On Linux also check that the parent's next call reuses its connection.
- **GO when:** that is in and passes.

### N2 (P3, not architectural). The proof for one server is taken for another, and the order of the keys is not looked at

- **Place:** `gwz-ssh/src/session/sign_in.rs:246-264`. The answer is remembered by the pool's name and the key. But it also depends on which keys *this* connection's server had refused.
- **Steps (ran, `probe3_order_with_two_servers`):**
  - Server A takes key 1 only. Server B takes keys 1 and 7.
  - Sign in to B with key 1. Put key 7 before key 1 in the agent. Sign in to A, which refuses 7 and takes 1.
  - A later operation that goes to A first and then to B used B's connection as key 1.
  - A later operation that goes to B alone signed in anew with key 7.
- **Effect:** in a workspace with two servers, who acts at B depends on which member is reached first. It is F6 again in a narrower case. The reverse is harmless: a good connection is closed.
- **Correction:** remember only whether the key has signed, and which keys the agent offers before it. Compare these with the refused ones for each connection.
- **Test:** the probe, expecting a new sign-in at B.
- **GO when:** it does not hold up a GO.

### N3 (P3, not architectural). A silent agent is now waited for once for each kept connection, one after the other

- **Place:** `gwz-ssh/src/session/sign_in.rs:246-264`. The lock is held while the key signs. If that takes too long, nothing is remembered, and the next one begins its own wait.
- **Steps (ran, `probe3_silent_agent`):** limit for the agent 500 ms, four kept connections, four exchanges at once.

  | | Time |
  |---|---:|
  | Round 1 | 0.51 s |
  | Now | 2.03 s |

- **Effect:** the usual limit is two minutes. If nobody touches the key, a fetch with eight kept connections fails after about 16 minutes, not two. A cancel still works at once: in `probe3_cancel_while_waiting` both the one that proved and the one that waited ended within about 10 ms.
- **Correction:** remember a proof that came too late as well, and let those that wait fail with it.
- **Test:** the probe, with a total of about one limit.
- **GO when:** it does not hold up a GO.

### N4 (P3, not architectural). Local calls keep a signed-in connection open

- **Place:** `gwz-py/native/src/host.rs:242` and `:279`. Every call counts as activity, also one that reaches no server.
- **Steps (ran):** one clone over SSH, then only `status` every 30 s. After 150 s the `sshd` session was still there.
- **Effect:** an editor or a watcher that asks for the status is the usual long-lived client. It keeps its session with the server as long as it runs, also past the ten minutes of section 3 of the plan. The README's words ("when nothing has run for a minute") are true. Use of the connection still needs the key.
- **Correction:** count from the end of the last operation that took connectors.
- **Test:** the steps above, and the connection ends within about 70 s.
- **GO when:** it does not hold up a GO.

### N5 (P3, not architectural). A client that was forgotten while it worked stays in memory until Python ends

- **Place:** `gwz-py/src/gwz/bridge.py:260`. Whether the host rests is asked once, when the bridge goes. If something runs then, nobody asks again.
- **Steps (ran):** three clients dropped during a fetch. 30 s later all three hosts rested, and all three were still registered for the end.
- **Effect:** each such client leaves its records and outputs behind, up to 100 of each. The remediation plan says that it "stays while anything runs there". Its connections do go, after a minute (read, not run).
- **Correction:** take the hook away when the last work of a forgotten host ends, or look through the forgotten ones when a new host is opened.
- **Test:** the steps above, and nothing is registered afterwards.
- **GO when:** it does not hold up a GO.

## Seen, and not a finding of this phase

On macOS, a child after a `fork` dies with signal 11 at its first HTTPS connection if the parent had made one before. It does so with `keep_connections=False` too, so keeping connections is not the cause. If the parent had made none, the child works. I think it is the system's check of certificates, which is not made for use after `fork`; I did not prove that. The bridge now says that "after a `fork`, the child begins anew". A half sentence about HTTPS on macOS would be honest there.

## Tried on the corrections and not broken

- **Who can reuse whose proof:** the memory is new for each operation, and the lookup needs the same key and the same name in the pool. `known_hosts` is read for each connection, before the memory is asked. Apart from N2, no proof served where it should not (read, and ran the five cases of round 1 again: revoked key, other key, other port, file gone, agent gone).
- **Load:** 16 threads with 20 operations each, one in five given up: nothing hung (ran).
- **`Trust::config`:** only success is kept. Exchanges that come at once wait for one reading, as before (read).
- **The idle thread:** it holds no strong reference while it waits, ends when its connectors are replaced or closed, and takes the two locks in the same order as `remotes`. It does not close under an operation that runs (read).
- **`close` and a late operation:** one that began before `close` no longer stores a connector (read).
- **The end of Python:** calls that still wait their turn are refused once the host is closed, so they do not prolong the end (read).

## What makes this a GO

N1 corrected, with its test on macOS and Linux. N2 to N5 can follow. N2 and N3 are in the same few lines, and N2 undoes part of what F6 was to mend, so I would take both now.
