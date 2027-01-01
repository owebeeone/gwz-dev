# Phase 7: what was done about the findings of the second review

Round 2, 2027-01-01, the last one allowed. Reviews: [GwzPhase7-ReviewCode-2.md](GwzPhase7-ReviewCode-2.md) (C),
[GwzPhase7-ReviewSafety-2.md](GwzPhase7-ReviewSafety-2.md) (S). Both said NO-GO. No finding is disputed, and all are corrected, also those that do not hold up a GO,
except for C N4, which is described. All corrections are one patch over `gwz-crates` and `gwz-py`, with the texts in `gwz-cli` and here. A finding is closed when its
reviewer has checked it again.

**Accepted 2027-01-01** at gwz-crates `f989abe`, gwz-py `851401b`: both reviewers say GO and have closed all findings, [GwzPhase7-ReviewCode-3.md](GwzPhase7-ReviewCode-3.md)
and [GwzPhase7-ReviewSafety-3.md](GwzPhase7-ReviewSafety-3.md). The safety reviewer asks that the `fork` tests have run on Linux before the release.

Both found two faults without knowing of each other: the order of the keys with two servers (C N1, S N2), and the child that only drops the client (C N2, S N1).

| Finding | What changed | Closure test |
|---|---|---|
| C N1, S N2: what one server refused is taken for another | An operation remembers that a key has signed, and which keys would be offered before it. Each connection compares these with what its own server had refused. If the order is wrong for one connection, nothing signs, and nothing is remembered about the key | `what_one_server_refused_says_nothing_about_another`, whichever server is reached first. It fails with the comparison left out |
| C N2, S N1: a child after a `fork` that does not use the client crashes | The native host knows the process that opened it. In another one it is not freed when it is dropped, whoever drops it and when. Python no longer has to tell it, and `leave` is gone | `test_a_child_after_a_fork_leaves_the_connections_of_its_parent_alone`, over HTTP and over SSH: children that end, that drop the client, that close it and that use it. Afterwards the parent still has its one connection |
| C, noted: the new process ID is set before the new host is there | It is set last, and one thread at a time begins anew | Read |
| S N3: a silent agent is waited for once for each connection | That nothing came in time is remembered too, and those that wait fail with it | `a_silent_agent_costs_a_later_operation_one_wait` |
| S N4: calls that reach no server keep the connections | The minute counts from the end of the last operation that has opened an exchange | `an_operation_that_reaches_a_server_begins_the_wait_anew`, `connections_are_closed_when_nothing_has_run_for_a_while` (both Rust) |
| S N5: a client that was forgotten while it worked stays until Python ends | A thread waits for the end of that work, and then takes away what is called at the end | `test_a_forgotten_client_stays_for_the_end_only_while_it_works` |
| C N3: a given bridge is no longer closed by `async with` | In the release notes | `test_a_bridge_of_another_kind_is_not_closed_either` |
| C N4: the bound on threads is for each client | In the README and the release notes: for many calls at once, use one client. A bound for the whole process would have to be a global variable, which this workspace does not have | |
| S, seen: HTTPS after a `fork` on macOS | The README says to start such a child with `spawn` | |

Linux and Windows also had a complaint of `clippy` about the size of a variant in `sign_in.rs`. It is boxed now.
