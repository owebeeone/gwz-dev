# Review of phase 7 (a Python client that lives long): code axis, round 3

**Object:** gwz-crates `f989abe6cb34611f0b9362ea1102138d0b9c9bcd`; gwz-py `851401bf947202527d6e8867e999e05eea3cd7ba`; gwz-core `b519427c56e78fb9d6b460c69ac6cdb7d909c05f` (pin only); gwz-cli `710e42a1a6afb4e8fa751f5cde0e5d869c231617` (pin and release notes).
**Date:** 2027-01-01
**Axis:** CODE
**Verdict: GO.** N1 to N4 are closed. I found no new fault brought by their corrections.

## Closure

| Finding | State | Holds up a GO | Architectural | What I did |
|---|---|---|---|---|
| N1: the order of keys found at one server was used for another | **Closed** | No | No | My two-server probe now passes: the first server is signed in to anew. All `gwz-ssh` reuse tests passed with it (19), including `what_one_server_refused_says_nothing_about_another`. |
| N2: a forked child that dropped an unused client was killed | **Closed** | No | No | My fork probe, three runs for each of six cases: over `http://` and `https://`, with a child that drops the client, uses it, or just exits. All 18 children exited 0. The native host now decides this by process ID when it is dropped. |
| N3: a given bridge with `close()` is no longer closed, and the notes did not say so | **Closed** | No | No | Read. The release notes now say it, and what it was before. This matches the code, and a test holds it. |
| N4: the bound on threads is for each client | **Closed** as a documented limit | No | No | Read. The README and the release notes say that the bound is per client, that `gwz.status()` makes a client each time, and to use one client for many calls. The behaviour is unchanged, so I did not run the 1,000-call probe again. |

The point I noted without raising it, about a fork child with several threads, is also corrected: the process ID is now set last, under a lock. I only read this.

## Evidence

- **Read:** the RemPlan of round 2; the diff of gwz-crates; the diff of gwz-py in `native/src`, `bridge.py`, the README and the tests; the diff of the release notes.
- **Ran, on macOS only:**
  - the two probes above;
  - `test_native_host.py`, `test_native_ssh.py` and `test_operation_records.py` (54 passed).
- **Not run:** the Rust unit tests in `host.rs`, whole suites, Linux and Windows.

My probe test was added in my copy only and then removed.
