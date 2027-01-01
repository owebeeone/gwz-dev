# Phase 7: what was done about the findings of the review

Round 1, 2027-01-01. Reviews: [GwzPhase7-ReviewCode.md](GwzPhase7-ReviewCode.md) (C), [GwzPhase7-ReviewSafety.md](GwzPhase7-ReviewSafety.md)
(S). Both said NO-GO. No finding is disputed. All corrections are one patch over `gwz-crates` and `gwz-py`, with the texts in `gwz-cli` and here.
A finding is closed when its reviewer has checked it again.

Both found two faults without knowing of each other: local work that is cut in half (C F1, S F4), and idle connections that stay (C F4, S F1).

| Finding | What changed | Closure test |
|---|---|---|
| C F1, S F4: the end of Python cuts a write to a working tree in half | The end of Python cancels everything and then waits until it has ended. What waits for a server ends at once; what works in a folder is finished. A Ctrl-C ends the waiting | `test_python_ends_only_when_the_working_tree_is_whole`: a stash of 3,000 files |
| C F2: `close` during a stream gives "operation not found" | An operation keeps the bridge that it began with to its end. What a closed client has kept can be read until it begins anew | `test_a_stream_that_is_read_while_the_client_is_closed_says_so` |
| C F3: closing a client closes a bridge that the caller gave | A client closes only a bridge that it made | `test_a_given_bridge_is_not_the_clients_to_close` |
| C F4, S F1: idle connections stay | The host has a thread that lets go of the connections when nothing has run for a minute. It ends with them | `connections_are_closed_when_nothing_has_run_for_a_while` (Rust, 50 ms in place of a minute) |
| C F5: outputs of `diff` and `log` without limit | As many of each are kept as of the records: 100, or what `keep_operations` says | `only_the_last_outputs_are_kept` (Rust) |
| C F6: calls without a bound | The calls of a bridge share at most 32 threads, and no more than there are processors and four, and take turns. Reading events, results and outputs takes no place. One that is cancelled while it waits its turn is never begun | `test_many_calls_at_once_share_a_few_threads` |
| C F7, S F7: one signature for each connection | A key signs once for an operation. Its connections that wait for the same key wait for that answer | `a_key_signs_once_for_all_connections_of_a_later_operation` |
| C F8: missing tests | The default of 100 records through a `Client`; the overlap with a cancel over HTTP and over SSH; the hook at the end | `test_a_hundred_operations_are_kept_if_nobody_says_how_many`, `test_a_cancelled_call_leaves_the_connections_of_others`, `a_cancelled_operation_leaves_the_connections_of_others`, and those of C F1 and S F8 |
| S F2: a `fork` | In a process that did not make it, a bridge leaves its host alone, neither using nor closing it, and makes a new one | `test_a_child_after_a_fork_has_connections_of_its_own` over HTTP. Over SSH there is no test of its own: the host is left in the same place, before it knows what it reaches |
| S F3: a certificate file that could not be read stays so | Only success is remembered | `a_named_file_that_comes_late_is_read_by_the_next_exchange` |
| S F5: a server that wants two keys | Such a connection serves one operation | `a_connection_that_took_two_keys_serves_one_operation` |
| S F6: the agent's order | A connection is used again only if each key that the agent would offer first now was refused at the sign-in | `a_connection_is_used_again_only_by_the_key_that_would_sign_in_now` |
| S F8: a forgotten client | What is called at the end knows the host and not the bridge, and stays while anything runs there | `test_a_forgotten_client_stays_for_the_end_only_while_it_works` |
| S F9: one second for each client | There is no such second any more. What waits for a server ends at once | That of C F1 |
