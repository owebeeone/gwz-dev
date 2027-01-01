# Phase 7, review of SAFETY, round 3

- **Object:** gwz-crates `f989abe6`, gwz-py `851401bf`, gwz-core `b519427c` (pin only), gwz-cli `710e42a1` (pin and release notes), and `GwzPhase7-RemPlan-2.md`.
- **Date:** 2027-01-01
- **Axis:** SAFETY. Who is signed in as whom, and what is left behind.
- **Scope:** my findings N1 to N5 of round 2, and what was changed for them. Nothing else was searched.

## Verdict: GO

N1 to N5 are closed. I found no new fault in the corrections. No P0, P1 or P2 of this axis is open.

## Closure

I ran my counterexamples of round 2 again on the new tree, on macOS. The Python ones use the built extension that lies in the tree.

| Finding | Round 2 | Now | State | Holds up a GO | Cause architectural |
|---|---|---|---|---|---|
| **N1** (P2): a child after a `fork` that does not use the client crashes | Killed by signal 5, over HTTP and over SSH | Every child ends with 0, over HTTP and over SSH, whether it uses the client, drops it, closes it or only ends. The same with `multiprocessing`. The parent keeps its one connection | Closed | No | No |
| **N2** (P3): what one server refused is taken for another | The second server's connection was used again as key 1, though key 7 would sign in now | It is not used again. The call signs in anew and offers key 7, whether or not the other server is reached first. The first server's connection is still used again | Closed | No | No |
| **N3** (P3): a silent agent is waited for once for each connection | 2.03 s with four connections and a limit of 500 ms | 0.51 s with four connections, as with one. All four calls say that the agent did not answer. A cancel still ends the one that proves and the one that waits within about 10 ms | Closed | No | No |
| **N4** (P3): calls that reach no server keep the connections | One SSH session alive after 150 s of `status` every 30 s | None alive after the same 150 s | Closed | No | No |
| **N5** (P3): a client that was forgotten while it worked stays until Python ends | Three of three still registered 30 s later | None registered | Closed | No | No |

## The corrections themselves

Two new probes, both run with the core in the process of the client:

- **A `fork` while an operation runs.** A fetch waited for a server in another thread, as a call and as a stream. Children that ended, dropped the client or closed it all ended with 0.
- **The end of Python just after a client was forgotten at work.** The new waiting thread is then still there. Five of five programs ended at once with 0. With a `fork` in between, parent and child also ended with 0, five of five.

These I read and reasoned about, but did not run separately:

- **The native host in a child.** It is kept from being freed by its own `Drop`, so it no longer matters who lets go of it, or when. This removes the cause of N1, not only the cases that I had found.
- **The memory of proofs.** It is new for each operation. It is kept for each key and each name in the pool. `known_hosts` is checked for each connection before that memory is asked. "Too late" is remembered only if the call itself was neither cancelled nor out of time, so one call's cancel does not fail another.
- **The minute of rest.** It does not begin while an operation still holds the connectors, so a long operation does not lose them.

## Limits of this check

- I ran nothing on Linux or Windows. The coordinator says that the fork tests run on Linux separately before the release. That run should stay a condition of the release.
- HTTPS in a child after a `fork` on macOS is now described in the README, with the advice to use `spawn`. I had noted it in round 2, not as a finding, because it also happens without kept connections. It does not hold up a GO.
- I ran no whole suites. My throwaway probes are only in my copy.
