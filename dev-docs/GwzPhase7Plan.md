# GWZ phase 7: a Python client that lives long

Status: **built and accepted, 2027-01-01** ([GwzPhase7-RemPlan-2.md](history/GwzPhase7-RemPlan-2.md)); released as 1.4.0. Phase 7 itself was approved on 2026-12-24 with [GwzRestartPlan.md](GwzRestartPlan.md),
and the operator's order of 2027-01-01 is to go on without asking. The choices below are the session's. Each says why.

## 1. What it is for

Today each call of the Python package makes its own connections and signs in anew, and every operation's record stays in memory until the
process ends. That is right for a command and wrong for a program that runs for days. After this phase a `Client` owns three things:
its connections, its running work and its records. Closing it frees all three.

**What a user notices.** A second `fetch` within a minute needs no new connection: over SSH to GitHub that saves the sign-in, which takes 2 to 9 s. Memory no
longer grows. A Python program ends at once although a call still waits for a server. `gwz`, the program, changes in nothing.

**Boundary.** May change: `gwz-ssh`, `gwz-http`, `gwz-credentials` (small additions), `gwz-py`, documents. Only read: `gwz-core`, `gwz-cli`, `gwz-pool`, `gwz-wire`.
Out: sharing connections between programs (D3: no `gwz server`), and sharing them between two `Client` objects.

## 2. Rules

| From | Rule |
|---|---|
| L8 | Connections outlive an operation. What happens to one operation leaves the connections of the others alone |
| L9a | Before a **later** operation uses an SSH connection again, `known_hosts` is read again and the agent signs again with the key that the server took. The operator's rule |
| L48 | The environment is read at the start of each operation. Python's lock is not held while waiting. The records are emptied |
| L48a | An unfinished call does not hold up the end of Python |

## 3. Design

**Connectors.** `Ssh::for_operation()` and `Http::for_operation()` give a connector that shares the connections and nothing else that an operation learns:

- *Over SSH* an operation has a number, and a connection remembers the last one that proved itself on it. If it is another's, then before use:
  the server's key must still be in `known_hosts`, and the key that signed in must sign a new random text, by the agent or the chosen file. It signs once for all
  connections of the operation. No new key may stand before it in the agent, as that one would sign in now.
  The text is in the form that OpenSSH has for signatures of files (`SSHSIG`), so it can never pass for a sign-in. If anything of that fails, the
  connection is closed and a new one is made, whose sign-in then tells what is wrong. A connection that was opened with a password, or with two keys, is never used by a later operation.
- *Over HTTPS* what helpers answered, what a server took or refused, where redirects led and what was warned of are the operation's own, as now. So a password that was
  corrected meanwhile is asked for again. A connection that the Windows session has signed in serves one operation.
- The thread that gets the crypto library ready is waited for when the last connector goes, at most some 60 ms. Else Python could end while it is at work, which the library punishes
  with a crash report (found in phase 6).

**`gwz-py`, native.** One class, `Host`, has what the module has now as functions and as a global store: `call`, `submit`, the events, the results. It keeps

- the connector, as long as the settings that an operation reads from the environment equal those before, and for ten minutes at most. After that, or if they differ, it makes a
  new one, and the old one ends with its last operation. The ten minutes are because a connector reads the trusted certificates only once: one that is added or taken away counts
  after that time, or at once after `close`;
- the running calls and operations, each with what cancels it;
- the records. The 100 last that have ended are kept, and a running one always;
- the outputs of `diff` and `log`, which had a global store each. As many as of the records are kept.

`close` refuses new work, cancels what runs, waits for it, and lets go of the rest.

A function of the module, `open_host`, makes it. The functions that the module had for all this are gone. They were never documented; the release notes say so.

**`gwz-py`, Python.** `Client.close()` and `async with` close the host. Calls run on threads that do not hold up the end of Python, and at its end
every open host is closed: what waits for a server is cancelled, and what works in a folder is waited for, so that no half-written working tree stays.
The calls of one client share at most 32 threads and take turns. The connections are closed a minute after the last operation that used one. After a `fork` the child leaves what it has of its
parent and begins anew.

**A or B, so both.** How many records to keep: `Client(keep_operations=100)`; `None` keeps all, as now. Less than one is refused, as a result must be there when its own call asks for it. Whether to keep connections: `Client(keep_connections=True)`; `False` is as now.

## 4. Steps

| Step | What | Lines, about |
|---|---|---:|
| 7.1 | `for_operation` for both connectors; the second proof over SSH; the wait for the crypto library | 200 |
| 7.2 | `Host`: connector, records and running work in one owner; the global store goes | 400 |
| 7.3 | `Client.close`, the end of Python, documents | 200 |
| 7.4 | All three systems, speed, one review by two reviewers (sign-in is touched), release 1.4.0 | |

The limit of the restart plan is 800 lines. Work stops at three times that.

## 5. Done when

| | Test |
|---|---|
| L8 | Two overlapping calls of one client: the second uses the connection of the first when it is free. One is cancelled while the other transfers: the other ends well, and a third call uses its connection |
| L9a | The key is taken from the agent between two operations: the server sees no second request on the old connection, and the call says that the agent holds no key. The same with the server's line taken out of `known_hosts` |
| L48 | A proxy that is set in the environment between two calls is used by the second. Another Python thread runs on while a call waits. 1,000 operations leave 100 records |
| L48a | Python ends within 2 s while a fetch waits for a silent server, for a call and for a submitted operation, with and without a cancel |
| Close | After `close` the server sees all connections closed, and no thread of the connectors is left |
| No harm | `gwz` is as fast as 1.3.0 |

## 6. Built

| | Lines changed in the sources | Tests |
|---|---:|---:|
| 7.1 | 183 added, 25 removed | 190 |
| 7.2 and 7.3 | 769 added, 387 removed; some 200 of each are the same lines, indented | 294 |

- The old Python package fails the test of the end of Python, with and without a submitted operation: it waits for the server.
- `GwzPyResultRetentionPlan.md`, a draft of 2026-10-19 for the old `main` that was never reviewed, wanted records that only an explicit call releases. The plan that the operator
  approved on 2026-12-24 took its aim and not its way. With `keep_operations=None` nothing is forgotten before the client is.
