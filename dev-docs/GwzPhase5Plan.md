# GWZ phase 5: HTTPS through gwz's own connector

Date: 2026-12-26. Status: **H1 to H3 answered by the operator on 2026-12-26 ("Yes to all 3"): the recommendations in
section 7 are the ruling. Step 5.0 starts when 1.1.0 is released.** Asked for by the operator on 2026-12-26. It details phase 5 of `GwzRestartPlan.md` ("the restart plan"); rows named L… and D… are there.

- **Deliverable of the phase:** one normal release, proposed as 1.2.0, in which HTTPS uses gwz's own connections.
- **May be changed when approved:** gwz-crates (new crates `gwz-http`, `gwz-proxy` and, by H1, `gwz-winauth`; small additions to
  `gwz-connect`, its test kit, `gwz-credentials` and `gwz-git-url`), gwz-core, gwz-cli, gwz-py, the git2-rs fork (its build), documentation, root locks.
- **Reference only:** `main-old`, gwz-transport, gwz-sspi, gwz-credential.
- Sizes are production lines. A step stops at three times its limit, a crate at its limit.

## 1. In short

1. **An experiment comes first (step 5.0).** The restart plan's probe P2 was never run, so its sizes for phase 5 are guesses.
2. **libcurl is out before the experiment starts.** curl 8.24.0 (9 December 2026) removed NTLM. gwz must keep Windows
   sign-in as it is today (R4), and staying on 8.22 would mean carrying code nobody maintains. Two candidates are left,
   and they differ only on Windows (section 4).
3. **The speed gain is not known and may be small.** Old main fetched 32 small public repositories over HTTPS in 0.45 s,
   against 0.48 s for gwz 1.0.17. SSH gained so much because each SSH sign-in is slow. Step 5.0 measures `pull`, `push`
   and `clone` too, before anything is built.
4. **The firm reasons for the phase are others:** HTTPS on Windows can hang for ever today; Ctrl-C ends the program instead of
   the call; proxies are ignored on macOS and Linux; and a core without credentials (phase 6) is not possible while
   libgit2 signs in.
5. **Three questions** were asked and answered on 2026-12-26 (section 7).

## 2. What a user would notice

| Today (1.1.0) | After phase 5 |
|---|---|
| A silent HTTPS server on Windows can hold a command for ever | It ends after the time limit, or at once on Ctrl-C |
| Every contact with a server makes a new connection, and may ask the credential helper again | Connections are shared within a command, up to `--max-per-host`. A helper is asked once per command for the same address and purpose |
| `http.proxy`, `https_proxy` and `no_proxy` do nothing. Windows uses its machine proxy | They work, by Git's rules, on all three systems. The Windows machine proxy stays the default there |
| Redirects behave differently on Windows | The same on all three |
| `GIT_SSL_CAINFO` does nothing. `SSL_CERT_FILE` works on Linux only | Both work on all three. On Windows they add to the system's certificates (L35a) |
| In gwz-py a stalled HTTPS call cannot be cancelled | It can |
| HTTPS on macOS and Linux keeps to `--ssh-timeout`, on Windows only while connecting | On all three. `--ssh-timeout 0` turns off only the limit on silence; connecting still ends after 60 s then, and signing in after 5 minutes (L16a). The help says so |
| Servers with outdated encryption (TLS 1.0, for example) are still accepted | They are refused, and the message says why (H4) |
| `git://` works; `http://` works silently | `git://` is refused; `http://` works with a warning (D13) |

**Unchanged, and to be said in the release notes:** the other `http.*` settings of Git stay ignored as today, among them
`http.sslVerify`, `http.sslCAInfo`, `http.extraHeader`, `http.cookieFile`, client certificates and `.netrc`. No sharing between separate
commands. No proxy scripts (PAC). No Kerberos on macOS and Linux. Supporting any of these is a separate request.

## 3. What exists already

| Need | Where it is | What is missing |
|---|---|---|
| libgit2 over a connector that works in separate requests | `Shape::Requests` in the seam, handled by the core and tested with a fake | Redirects and sign-in: libgit2 did them for its own route, so `gwz-http` does them for this one |
| A user name and password written in an HTTPS address | Works today through libgit2 | `gwz-git-url` keeps them back; the connector must get them, still never in a message |
| Sharing and limits | `gwz-pool` | A key for HTTPS (L9) |
| Credential helpers with time limit and cancel | `gwz-credentials::fill` | Remembering an answer for one command |
| Async runtime and crypto library | Come with `gwz-ssh` (`tokio`, `aws-lc-rs`) | |
| Rules for safe hosts and redirects from 1.0.23 | `gwz-core/src/git/gitbackend/transport_support/server.rs` | Move to `gwz-http`, with their tests. The Windows zone check goes: after a redirect to another host gwz signs in nowhere |
| Tests with small HTTP servers | `gwz-cli/tests/network_failures*`, `sign_in_host.rs`, `interrupt/` | A TLS server and a proxy; the Windows rows are switched off today |
| Servers that ask for NTLM and Negotiate, with channel binding | Private evidence member | They need a Windows host. Reuse the servers, not the scripts around them |

About 700 lines of gwz-core exist only for libgit2's HTTPS (estimated from reading). They go in step 5.7.

**What old main teaches.** Its HTTPS stack had about 15,000 production lines, and gwz-sspi about 7,000 more. Four things
caused most of that, and this plan has none of them: two implementations side by side, Windows sign-in in a separate
process, connection rules shared with a second framework, and work spread over a network protocol. The Windows sign-in
went into its own process because a call *might* block; **nobody ever saw one block**.

## 4. Step 5.0: the experiment

Throw-away programs, never merged. The rules below are fixed before the first run.

| | A: one stack | C: WinHTTP on Windows |
|---|---|---|
| macOS, Linux | `hyper` (HTTP/1.1 only) with `rustls` | The same as A |
| Windows | The same, with Windows sign-in through the system's SSPI calls | Windows' own library, which libgit2 uses today |
| For it | One implementation; gwz alone decides about connections, repeats and redirects | Sign-in, channel binding and machine proxy are Windows' own |
| Against it | gwz must drive the sign-in itself | A second implementation; WinHTTP keeps its own connections, and extra certificates need a check of our own |

| Row | Systems | Passes if |
|---|---|---|
| 1 NTLM push | Windows | List and transfer use one connection; the push body is sent once (L28) |
| 2 Negotiate with enforced channel binding | Windows | Accepted; a wrong binding is refused (L31) |
| 3 Proxy | All | The Windows machine proxy is used with nothing set; plain and tunnelled; `no_proxy`; a setting that is not understood is named, never skipped (L34) |
| 4 Silent server, at each stage | All | Cancel returns within 0.2 s; the time limit works |
| 5 Password from a helper | All | Asked once, only after a refusal, only for that host |
| 6 Certificates | All | A private CA **in the system's own store** (Windows store, macOS keychain, Linux default places) is accepted; one from a file is accepted when configured; otherwise refused. On Linux, with a narrowed `SSL_CERT_DIR`, nothing else is trusted; the variables that `git2` sets by itself at start do not count as the user's (L35) |
| 7 Sharing | All | 32 repositories with limits of 8 and 32; never over the limit; nothing sent twice |
| 8 Large push | All | A body of unknown length is streamed, not held in memory |
| 9 Speed | All | The same `fetch` in one small program, once over libgit2's own route and once over the candidate; local TLS server with a fixed delay of 80 ms; 1, 16 and 32 repositories; median of 15 alternating runs. At most 5% or 20 ms slower, whichever is more |
| 10 Build | All | `cargo install` works on a clean Windows with no extra tool or setting |

**Rule for the choice.** A, if it passes every row.

| A fails | Then |
|---|---|
| Row 1, 2 or 3 on Windows | Try C on Windows, on all rows |
| Row 6 | The system's TLS library in place of `rustls` on that system, and the row again. A server that offers only old encryption is not a failure (section 7, H4) |
| Row 4, 5, 7, 8 or 10 | One attempt to repair the program, then a report |
| Row 9 | A report with the figures; you decide |

If C is tried and fails as well, work stops with a report. C is not built if A passes.

**Baseline.** The same step times the released 1.1.0 over HTTPS, so 1.1.0 must be out first: `fetch`, `pull`, `push --dry-run` and `clone`, 1, 16 and 32 repositories,
with and without a helper. You see the possible gain next to the result of the experiment, before step 5.1.

**What the lab cannot show:** a real company domain, Kerberos, and NTLM between two machines. This goes in the release notes, as before
(L31a).

### Result, 2026-12-26 (the rows with a person: passed 2027-01-01 without one)

**A is chosen.** The operator decided on 2026-12-26 to go on as if the two open rows pass, and to run them later: `attended.py` in the
experiment's folder. **They must have run before 5.8 publishes `gwz-http`**; if one fails, the rule above applies then. **They ran on 2027-01-01, with
`gwz-http` itself, on GitHub's machines, which are thrown away after a run** (workflow "Machine" of gwz-crates, on every push from now on): an authority in the
system's store of macOS 15 and of Windows is trusted while it is there, one for another host is not, and after it is taken out it is refused; the Windows machine proxy
is used for `https` and `http`, its list of exceptions holds, and the user's own variable wins. `attended.py` need not be run any more. A second agent checked the results and tried inputs of its own.

| Row | Result |
|---|---|
| 1, 2 Windows sign-in | Pass, with NTLM on one machine. 1,000 sign-ins leave nothing behind |
| 3 Proxy | Pass, 56 cases on each system. The real Windows machine proxy: pass, 2027-01-01 |
| 4 Silent server | Pass: cancel within 0.4 ms, time limit within 0.16 s. On macOS and Windows a few idle threads of the system's certificate check stay; they belong to the system and are accepted |
| 5, 7, 8 | Pass on all three systems, after repairs in the program |
| 6 Certificates | Pass on Linux. The macOS keychain and the Windows store: pass, 2027-01-01. One regression on Linux, see below |
| 9 Speed | Linux: pass, at most 11 ms slower. macOS and Windows with a stand-in for TLS on libgit2's side: pass after a repair. macOS against GitHub, real TLS for both: 5% to 9% faster than libgit2 |
| 10 Build | Pass, 25 to 37 s; about 2 to 2.5 MB more in the binary. On Windows shown with the tools hidden, not on a clean machine |

**Possible gain in speed: small.** Sharing helps only when there are more repositories than the limit. Local server, 32 repositories: limit 8,
1.70 to 1.17 s; limit 32 (the default), 0.60 to 0.57 s. GitHub, 16 repositories: limit 8, 1.12 to 1.02 s; limit 32, 0.61 to 0.58 s.

**Size, estimated again:** `gwz-http` about 2,200 lines (1,900 to 2,500; planned 2,100, limit 2,500); `gwz-winauth` about 180 (planned 300), with
the call that reads the machine proxy.

**H5, answered yes by the operator on 2026-12-26.** On Linux a self-signed server certificate made with OpenSSL's defaults and named in `SSL_CERT_FILE` works in 1.1.0;
`rustls` refuses it. The rule for row 6 would bring in OpenSSL. Instead `gwz-http` accepts a server certificate that is exactly the one the
user named, with its name and dates still checked. Step 5.3 builds it, with tests for another certificate, a wrong name and an expired one.

**What the steps take over from the experiment**

| Step | To do |
|---|---|
| 5.3 | Try IPv4 and IPv6 addresses side by side (a server on IPv4 only cost 2 s on Windows). Read an answer to its end before a connection is given back; look at a connection before it is used again. Decide whether the limit counts per host or per host and port. Keep the post-quantum key exchange |
| 5.4 | `no_proxy` with a trailing dot, as Git. Name `http.proxySSLCAInfo` when it is set and ignored |
| 5.5 | A server that lists without a password but asks for one on the transfer (push): ask the helper then. Report an early refusal such as 413, not a lost connection. A hung helper must not hold Ctrl-C for a second. (This row also said that gwz-core drops a push whose server makes no report and calls it done. That is wrong: libgit2 always asks for a report and fails without one. A test now holds this.) |
| 5.6 | Certificates signed with RSA-PSS must work. Windows itself takes a named self-signed certificate without basic constraints as an authority; say so in the documentation. Show "the push body is sent once" again with sign-in and the shared connections together |

## 5. Steps

| Step | Goal | Limit | |
|---|---|---:|---|
| 5.0 | The experiment and the baseline. A one-page result | none kept | first |
| 5.1 | The seam: the caller's settings for proxy, redirects and certificates in `Choice`; in `Report`, whether a proxy or redirect was used and the warning for `http://`; failure kinds for a refused proxy sign-in and a setting that cannot be used; `gwz-git-url` hands over the user and password of an address. The test kit's contract covers them | 300 | A |
| 5.2 | `gwz-credentials` remembers a helper's answer for one command, by origin, path and fetch or push; never offers a refused one again; wipes it at the end (L36, L39) | 200 | A |
| 5.3 | `gwz-http`: connect, TLS, certificates loaded once, time limits, cancel, sharing through `gwz-pool`. **One command first:** `gwz fetch` of a public repository, built from `main`, on three systems | 2 × 400 | after 5.1 |
| 5.4 | Proxies: settings by Git's rules, a repository's own proxy, tunnels, Basic sign-in to a proxy, the Windows machine proxy | 300 | after 5.3 |
| 5.5 | Password sign-in, list then transfers with several rounds, streaming, redirects with the host rules of 1.0.23 | 2 × 400 | after 5.2, 5.3 |
| 5.6 | Windows sign-in, which belongs to one connection: `gwz-winauth` with only the system calls (300), its use in `gwz-http` (200) | 500 | after 5.5 |
| 5.7 | CLI and gwz-py use it. libgit2's own HTTP and `git://` clients leave the build of the fork, and the old route leaves gwz-core. A check in CI that the core's dependencies hold no credential code (L44). Tests that use `git://` as a slow server move to `http://` | 400 | after 5.4, 5.6 |
| 5.8 | Publish the new and changed crates and the changed fork, with licence texts. A crate's first publication needs the crates.io key; after that it publishes itself, as in phase 4. **Done 2027-01-01** | | after 5.7 |
| 5.9 | Measure, document, review, release. **Done 2027-01-01: 1.2.0** | | last |

- **5.1 as built (2026-12-26), smaller than planned.** `Choice` has the proxy and the redirect setting that Git's configuration names; the
  core fills them in 5.4 and 5.5. Certificates are not in it: their variables belong to the program, which reads them once. `Report` tells
  only a new kind of identity, the Windows session: nothing would use the fields for proxy and redirect, and the core knows an `http://`
  address without a report. The crates are 0.2.0 from here on, so **a release of gwz before 5.8 has to publish them first**.
- **5.2 as built (2026-12-26): 195 lines.** `Answers` in `gwz-credentials`. The key is origin, path as written, user name, and fetch or push. A refused
  answer blocks only its own key, so the same password can still be offered for another path; each path asks once, also where the helper ignores paths.
- **5.3 as built (2026-12-27): 1,272 lines** (planned 800). The caller's own thread drives its connection, and only connecting has a thread, because a
  look-up and the system's check of a certificate can block. The limit of connections counts per host, over all its ports, as for SSH. A named certificate that is
  no authority's is good for its own server only; the first version let its owner vouch for others, which a second agent found before anything landed. The
  development program is `gwz-cli/examples/gwz_over_https.rs`. On 2026-12-27 it cloned, fetched and pulled from GitHub (macOS), and from a local server,
  plain and encrypted, on all three systems. For the release notes: a certificate with its host in the common name alone is refused on macOS and Linux;
  Windows, which checks certificates itself, takes it.
- **Open from 5.3:** macOS refuses a named self-signed certificate that has no purpose, as `openssl req -x509` makes it, and Git takes it. `gwz-http` and `gwz-ssh` each race a host's addresses, because no shared crate may hold a runtime.
- **5.4 as built (2026-12-27): `gwz-http` +377 lines** (planned 300), now 1,649; `gwz-winauth` 41; gwz-core +130. The core chooses the proxy of Git's
  configuration, because libgit2 does not tell its own choice and does not match hosts as Git does; `gwz-http` knows the proxies of the environment and of the
  Windows machine. All 56 cases of the experiment are tests. A clone reads the settings once its repository exists, so one behind
  `includeIf "gitdir:..."` counts. The development program cloned and fetched through proxies on all three systems, with a sign-in, by configuration and by
  environment. Said in the documentation: no credential helper is asked for a proxy's password; `http.proxySSLCAInfo` is not read, and set for an `https://` proxy it is a failure.
- **Open from 5.4:** `gwz-pool` marks a server as down by host and port, so for about 5 s a dead proxy
  of one repository also stops another repository that reaches the same server through another proxy. Behind a proxy that forwards plain `http://`, a server
  that cannot be reached is told as refused (502).
- **5.5 as built (2026-12-27): `gwz-http` +847 lines** (planned 800), now **2,496 of its limit of 2,500**; gwz-core about +16. A password goes to the scheme,
  host and port of the address, or where a redirect leads to the same host over `https`, for which the helper is asked anew, as Git does. It goes nowhere else.
  An independent review found six defects, each shown by a test, and all are repaired. A push of 500 MiB took 6 MB of memory. The development
  program cloned, pushed 3 MiB and followed `http` to `https` with a password on all three systems.
- **For the release notes, from 5.5:** a redirect on the same host to another port in the clear is followed, but signed in to nowhere; today's gwz signs in there.
  With `http.followRedirects=false` no redirect is followed, also on the same host. A server behind a proxy that has a sign-in and forwards plain `http://` is not quoted.
- **Open from 5.5:** a push to a server that makes no report arrives and is told as failed, as with libgit2's own route today. On Windows an early
  refusal is a lost connection if the server closes at once with the rest unread. On macOS `gwz-process` takes a second to end a cancelled helper; gwz does not wait
  for it. Git lets a helper's user name win over that of the address, gwz does not, as today. `sign_in_host.rs` in gwz-cli expects a text of libgit2: change it in 5.7.
- **5.6 as built (2026-12-27): 489 lines** (planned 500): `gwz-winauth` +197, now 238 of 300; `gwz-http` +292. First the choice of a proxy moved into a crate of
  its own, `gwz-proxy` (225 lines, limit 300). `gwz-http` has 2,580 lines and its limit is **3,000**; both by the operator's word of 2026-12-27.
  A connection is signed in with the list, or before a transfer with a request of nothing, so a push is still sent once. It then serves every repository of the
  server, but only calls that sign in with the session. If the server refuses the session, nothing else is tried (L29). The sign-in is tied to the server's certificate, also to one
  signed with RSA-PSS. On the Windows machine the development program cloned, fetched, pulled and pushed 5 MiB with NTLM and Negotiate, was refused by a server that saw another
  certificate, and lost a connection in the middle of a push without sending it again.
- **For the release notes, from 5.6:** any server that asks for it is offered the Windows session (L30). Tested is NTLM, also where Negotiate was asked for; Kerberos, a
  domain and a server of Microsoft's are not (L31a). A user name and password in the address are used for Basic only: a server that takes only NTLM or Negotiate
  refuses them, and the message says to take the password out. Whether that worked before was not tried; look at it in 5.7.
- **Open from 5.6:** a step that hangs inside Windows keeps its thread until Windows lets go; the caller does not wait, and there is no limit on such threads. A program that
  acts for another user (impersonation) signs in as the user of its process (read, not run).
- **5.7 as built (2026-12-27).** The core loses about 650 lines of its own source, `gwz-http` has about 60 more. `gwz` and gwz-py give the core
  one connector made of two (`Several` in `gwz-connect`). GWZ's libgit2 is built without a network client: `http://`, `https://` and `git://` have a stub
  that fails, and SHA-256 comes from Windows, from macOS, or elsewhere from the code that is safe across threads. OpenSSL is needed no more to
  build GWZ. `check_no_credential_code.py` in the core's CI looks for credential code in its dependencies (L44). The warning for `http://` (D13) had been
  forgotten in 5.1 and is made here: one line for each server.
- **Found in 5.7 by the CLI's tests for the old route, and mended:** `gwz-http` told a status of 500 or 502, and a server with too old encryption, as "the
  server said no", and a clone then left out a private member without a word; a 403 was told as a refused sign-in; and an address in which
  two programs can read two different hosts was no longer refused before anything was sent.
- **For the release notes, from 5.7:** `git://` is refused; `http://` gives a warning; proxies count now; a Ctrl-C while a server is silent ends with a report;
  Windows no longer waits for ever for a silent HTTP server; a status of 500 and the like is `RemoteProtocolError`, not `GitCommandFailed`; building needs no
  OpenSSL. `gwz-core` loses `without_credential_helpers` and `CredentialHelperPolicy`, and `ending_process_with` takes a closure without arguments.
- **Answered from 5.6, by reading and not tried:** up to 1.1.0, on Windows, a user name and password from the address or a helper were also used for
  NTLM, for Negotiate beside NTLM, and for Digest. Now they are used for Basic only. Someone whose server takes no Basic, and who signs in as another
  user than that of the Windows session, can no longer do so. Decide before 5.9: add it, or say it in the release notes.
- **Tests of 5.7:** the crates 362 on macOS and Linux and 357 on Windows; gwz-core 2,393 and 2,409 and, on Windows, see below; gwz-cli 413, 413 and 393;
  gwz-py 990 on macOS; the fork's own tests on all three; and the real `gwz` against real servers on all three, on Windows also with its session.
- **Answered by the operator, 2027-01-01:** a question that can go either way becomes a setting, both ways are built, and the safer one is built in. So L29 holds
  unless the user says otherwise: `https.refusedWindowsSession` is `stop` or `askHelper`, and `https.nameWithoutPassword` is `try` or `askHelper` (built in as 1.1.0
  did: `askHelper` on Windows, `try` elsewhere; the lane owner's choice). They are in `~/.gwz.conf/config`, in Git's format, which the core reads through libgit2
  when a command first reaches a server over HTTPS or HTTP, and writes if there is none. A workspace cannot set them: they decide where a password goes. With `stop`
  a refusal is also a warning, once for a server, so a clone that leaves out a private member is no longer silent about it. Documentation: `gwz-cli/docs/Settings.md`.
  One reviewer looked at the change, as it says where a password goes: NO-GO with two faults in the documentation, then GO.
- **Seen on 2027-01-01, in tests:** the Ctrl-C test failed in 3 of 286 runs on a busy Mac, because one of its two remotes was a folder, and a Ctrl-C while libgit2
  works with a folder ends `gwz` without an answer, as intended. Both are silent servers now: 0 of 343. On Linux one test of the core failed once with "git was stopped: the
  operation was cancelled", though nobody had cancelled. Explained and mended: each default backend of `gwz-core` took the terminal for itself, so two that ran `git commit` at the
  same moment took it from each other, and the loser cancelled. With a terminal, 5 of 6 runs of 108 tests failed on the Mac, and none of 3 afterwards. `gwz` and `gwz-py` lend
  their one terminal and never had it; a program that uses `gwz-core` could have. Now only a backend that is lent the terminal has it. On GitHub's Windows machine closing a busy SSH connection took 180 ms once, where its test allows 100 ms.
- **Answered by the lane owner, 2027-01-01: NTLM and Digest with a password are not added** (see "Answered from 5.6"). To show that it works would need an account with a
  password on the test machine, which its rules do not allow, and code that signs in must not ship untried. The release notes say it.
- **Asked until 2027-01-01, kept for the reasons: a Windows session that the server refuses.** Many company servers offer NTLM or Negotiate and a password. Someone who
  is not signed in to Windows with an account of that server is refused, and gwz stops there (L29). `git` asks the credential helper then
  and signs in with Basic; up to 1.1.0 gwz asked it too and tried the password with NTLM (measured on Windows, over `http://`). So for them HTTPS may
  stop working with the next release, unless their user name is in the address; since 5.7 the failure says so. **But a clone of a workspace says nothing:**
  it leaves out a member marked `private: true` whose sign-in is refused, ends with `status: Ok`, and such members are the likely ones here. To go on as `git` does would change
  L29. Against it: whoever sits between with a certificate that is trusted makes the session fail and is then given the password. For it: that one can offer
  nothing but Basic already. **To weigh with it:** a user name alone in the address, which the failure recommends, is first tried with an empty password, once for
  each repository and once more for a push to it, as `git` does everywhere and 1.1.0 did on macOS and Linux. On Windows it is new. A server that locks an account after a few refusals could
  lock one in a command over many repositories. At least the release notes should say it.
- **Review of the phase (2026-12-27): accepted.** Status: **accepted at gwz-crates fe2145c0, git2-rs ea2e6358, gwz-core b13b08de, gwz-cli 30f2f771, gwz-py 81ff4511,
  gwz-git 1308eb44 and root a3b3fe92 after both reviewers reported GO in round 3; this accepts steps 5.0 to 5.7 only.** Two reviewers, blind to each other, had both said
  NO-GO on the state of 5.7; the design stood, and two rounds of corrections were enough. The reports are in the private evidence repository. Mended: a user name
  alone in the address is sent with an empty password, as `git` and 1.1.0 do (a token); after a refused sign-in of the address the helper is asked, as 1.1.0 does;
  on Linux a file that a setting names is trusted beside the system's folder, and a system that has only a bundle file is trusted; of the
  statuses 4xx only 403, 404, 410 and 451 are a "no" after which a clone leaves out a private member; an empty proxy variable switches the
  proxy off; a Windows session is not used through a proxy that passes requests on, also if it was taken before. In a second round: the release check of
  `git2-rs` makes the packages that it compares; `GIT_SSL_CAINFO` and `SSL_CERT_FILE` are both trusted if both are set (up to 5.7 only the first).
- **For the release notes, from the review:** a proxy setting that names a SOCKS proxy fails HTTPS, where 1.1.0 ignored it (way out: `no_proxy`, or an empty
  `http.proxy` for the address); `SSL_CERT_FILE` or `GIT_SSL_CAINFO` with a file that is gone fails HTTPS on all three systems, where 1.1.0
  ignored it; `GIT_SSL_CAINFO` adds to the system's certificates and does not replace them as it does for `git`.
- **For 5.8, from the review:** the changed fork needs new version numbers, and since the review the release check of `git2-rs` refuses it without them (it would
  have skipped both packages without a word); the licence texts must also be in the `include` lists of the new crates; `gwz-winauth` needs a Windows
  target for its documentation on docs.rs.
- **For 5.9, from the review:** the documentation should have one place that lists the settings, the proxy, a private authority, old encryption and a
  certificate without a host name; a push that got no answer is told only as silent or lost, not that it may have arrived; an idle connection that has gone
  silent costs each call that takes one the limit on silence; a "no" (403, 404) of a proxy that passes requests on counts as the server's.
- **Explained:** on the Windows test machine gwz-py's own Rust tests did not start (exit code 0xc00004bc), those of 1.1.0 neither. The program found the `python3.dll` of the
  store's stand-in first; with Python's own folder first on the path all of them pass. The test script now sets that.
- **Seen in 5.7, explained on 2027-01-01: Windows itself opens the wrong thing.** On the Windows test machine a run of the core's library tests fails in some of about
  2,240 tests, others each time, often with "The parameter is incorrect" (error 87): `main` 9, 7 and 1, step 5.7 11, 0 and 10. For a few milliseconds, every half minute or so under
  load, opening a file or folder on its drive gives the whole disk volume instead, to any program. A small program that shares nothing with gwz and only opened files
  that were there all the time read the first sector of the volume ("ReFS") instead: in 0, 7 and 10 of about 4 million opens in three rounds, in which 0, 11 and 22 tests of the
  core failed. Alone it saw none. The drive is ReFS on a preview build of Windows (10.0.26300). GitHub's Windows machines (NTFS) pass all tests. Nothing in gwz causes it, and nothing
  there can be relied on to notice it: a program that writes at such a moment could write to the volume. Evidence: `gwz-core-evidence`, runs of 2027-01-01.
- **Size:** `gwz-http` 2,580 of 3,000 after its last planned step. Measured after each step; raising the limit is the operator's decision.
- **A release from `main` before 5.8** would also have to publish `gwz-http`, `gwz-proxy` and `gwz-winauth`, which the development program uses. A fix release starts from the last tag instead.
- **Total: 3,300, of which `gwz-http` 2,100 of its limit of 2,500.** The restart plan had 2,500 for the phase; it did not count
  the seam and most of the proxy work. With the overrun of phase 3 (one and a half times) it would be about 5,000, and
  `gwz-http` would pass its limit. So **5.3 is the point to look again**: if it passes 800 lines, you get a new estimate
  before 5.4 starts.
- **At the same time:** 5.1 with 5.2; 5.4 with 5.5. Phase 8 (commits and tags without the `git` program) touches other files and
  can run beside all of it. So can phase 7, until 5.7. Never more
  than three lanes in all.
- **Until 5.7 the released `gwz` does not use `gwz-http`.** A small development program does, as in phase 4, so `main` can be
  released at any time and there is no build switch.
- **Turning libgit2's `https` feature off is not enough.** It would leave a plain HTTP client in the build, and on
  all three systems swap the SHA-256 code for one the fork marks as not safe across threads. Step 5.7 changes the fork's build
  instead and tests that a core without a connector refuses `https://`, `http://` and `git://` (L7).
- **The wire format does not change.** Windows sign-in is reported as "unknown", as today.

## 6. When the phase is done

Through commands of the released build, on three systems:

1. The rows of section 4 pass, and L7, L27 to L35a, L36, L39 and L44 each name a passing test.
2. HTTPS commands never exceed `--max-per-host`, and at 1, 16 and 32 repositories none is slower than
   1.1.0, measured as in row 9. On a Raspberry Pi a miss of 0.1 s or less goes in the release notes. Any other miss stops
   the release.
3. Ctrl-C returns at once from a silent server and leaves nothing behind. In gwz-py it cancels the call, not the program.
4. The tests that exist for HTTPS pass on the new route. Where a test must change, the change is in the review.
5. No libgit2 network client is in the released programs.

The two reviewers the rules allow for releases and secrets are used once, on the whole phase before 5.8. At the first step that handles passwords, 5.5, one
of them looks at that step alone.

### The state of these points, 2027-01-01

| | Test that passes |
|---|---|
| L7 | gwz-core `without_a_connector_no_address_of_a_network_is_reached`; gwz-cli `a_git_address_is_refused_and_says_what_to_use` |
| L27 | `a_silent_server_is_given_up_on_at_every_stage`, on Windows too |
| L28 | `a_new_connection_is_signed_in_before_a_push_which_is_sent_once`; the real NTLM and Negotiate pushes of `winrows.py` |
| L29 | `a_refused_session_is_the_end_of_it`, `after_a_refused_session_the_helper_is_asked_if_the_rules_say_so`; `winrows.py` |
| L30, L31a | The release notes |
| L31 | `the_sign_in_is_tied_to_the_certificate`; `winrows.py`, "tied to the certificate" and "another certificate in between" |
| L32 | `a_new_round_does_not_start_the_time_of_a_sign_in_again`, `a_step_that_takes_long_holds_nobody` |
| L33 | The twelve tests of `redirects.rs` |
| L34 | `the_cases_are_answered_as_git_answers_them`; workflow "Machine" |
| L35, L35a | `certificates_are_read_once_for_a_connector`, `the_files_of_both_variables_are_trusted`; workflow "Machine" |
| L36 | `a_helper_is_asked_after_a_refusal_and_once_for_a_path`, `nothing_that_was_refused_is_offered_again` |
| L39 | `no_text_shows_a_password`, `nothing_shown_holds_the_address_the_name_or_the_password` |
| L44 | `check_no_credential_code.py` in the core's CI |

The network client of libgit2 is not in the program: of its HTTP code only the stub that refuses is left. On macOS the program needs Homebrew's OpenSSL no more.

**Speed** (`build-targets/phase5/speed`, numbers in [GwzStatus.md](GwzStatus.md)). The first measurement was a miss: on Windows every command on HTTPS took 50 to 90 ms more
than 1.1.0, and on a Raspberry Pi 5 a fetch of 1 repository 53 ms. A build that writes the time at each step (`trace.py`) showed where. Causes, and what was done:

- rustls sends keys for X25519MLKEM768 and P-384 only, for it takes its groups in that order. GitHub's servers take X25519 and had to ask for it: one more way there and back for
  each connection. The order is now X25519MLKEM768, X25519, P-256, P-384. Test: `a_server_that_takes_x25519_need_not_ask_for_a_key`.
- `aws-lc` measures the jitter of the processor for its first random number, once in a program: 58 ms on the Pi, 22 to 38 ms on the Mac, 19 ms on Windows. It does so on a thread of its
  own now, which `gwz` starts at once for `clone`, `fetch`, `pull` and `push` (`Http::get_ready`). Leaving it out (`AWS_LC_SYS_NO_JITTER_ENTROPY` at build time) would save more, but is a
  choice about security, and was not made. SSH pays it too, since 1.1.0.
- macOS and Windows check one certificate after the other, 5 to 30 ms each, so 32 connections waited for 32 equal answers. Connections that show the same certificates for the same
  host now share one answer, and a good one is kept for a minute (`tls/once.rs`). That the server holds the key is still checked for each. The check asks Windows whether the
  certificate was revoked, which costs about 15 ms, and stays.
- The first address of a server was tried by a timer that was due at once. On Windows that takes up to 15 ms. Test: `no_timer_is_waited_for_before_the_first_address_is_tried`.
- `gwz fetch` opened its repositories one after the other before it asked a server, 70 ms for 32 on Windows. It does so side by side now, in `gwz-core`, with `--jobs` at a time.

Since then no cell is slower than the plan allows, which is 5 % or 20 ms, whichever is more, and 0.1 s on the Pi.

## 7. Questions for the operator: all answered as recommended, 2026-12-26

The restart plan expected questions on the HTTPS library and on Windows sign-in to come with P2 and P3. H1 and H2 are those.
H3 is a permission. The library itself is not asked: the rule in section 4 settles it, unless a row says "report".

| | Question | Options | Recommendation, and what it means |
|---|---|---|---|
| H1 | May `gwz-http` make Windows system calls directly? The rule in gwz-crates allows such ("unsafe") code only in `gwz-process` | (a) Yes, in one Windows module with a reason at each call; (b) a crate of its own, `gwz-winauth`, that holds only them; (c) no | **(b)**: the rule stays simple, because the code that needs care stays in one small place. (c) ends Windows sign-in, against R4 |
| H2 | Drop probe P3, the slow domain controller? This takes back D12, which stood as a default | (a) Drop it. Sign-in runs on a thread of its own; Ctrl-C and time limits return at once and leave the thread to end by itself, at most a fixed number of them; (b) build a throw-away domain first and maybe a separate process | **(a)**: no case of blocking was ever seen, and the separate process was the largest part of old main's Windows code. The cost: a Python program that runs for long could keep a stuck thread for a while, a small exception to R5 |
| H3 | Two things on the Windows test machine only you can allow: a test certificate added to your user's trust store (it needs your remote desktop session), and the machine proxy changed for a few minutes by an administrator, with an automatic reset | (a) Both, in one session with you; (b) only the certificate; the machine proxy is tested with a stand-in; (c) neither | **(a)**. With (b) or (c) the release notes name what was not tested on real Windows settings |

**H4, ruled by the operator on 2026-12-26, while step 5.0 ran:** servers that offer only old encryption are not supported, and that is
wanted; old encryption should be retired. Applied here as follows: `gwz-http` accepts TLS 1.3, and TLS 1.2 with modern ciphers. It refuses TLS 1.0 and 1.1, and TLS 1.2 where the server
offers only CBC ciphers or only RSA key exchange (the experiment saw all but TLS 1.1 refused). There is no setting to turn them back on.
The release notes say it, and the failure says that the server's encryption is too old.

Settled already and not asked again: the order of the phases (D2), no way back to the old route (D4), `http://` and `git://`
(D13).

## 8. Risks

| Risk | What limits it |
|---|---|
| `gwz-http` outgrows its limit | Second look after 5.3; the stop rule; PAC, Kerberos and the other `http.*` settings are out |
| Old company servers that `rustls` does not accept | Accepted (H4). The failure says that the server's encryption is too old, not "unreachable"; the release notes name it |
| More things trusted than before (it happened once through a helper library) | Row 6 tests a narrowed set on Linux, not only an added one |
| Windows found late | Every step runs on Windows before it lands; the Windows rows come in 5.0, not at the end |
| Proxies now honoured on macOS and Linux break a setup that worked because they were ignored | First item under "What may need a change" in the release notes; the failure names the setting |

## 9. Findings on the way, not part of this phase

- `gwz-core/docs/GitBackend.md` says that on Windows a credential helper comes before the logon session. Measured on 1.0.17
  it is the other way round. (Done in 5.7: the document leaves signing in to the connectors, and `gwz-cli/docs/Settings.md` gives the order.)
- The restart plan's L41 is out of date where probe P5 corrected it.

## 10. Limits of this plan

Nothing was built, run or timed for it. The figures for old main come from its records, and it was compared with 1.0.17, not
with 1.1.0. What the libraries can do was read from their documentation and source; the removal of NTLM from curl was
checked on curl's own site. One reader checked the draft against the source; the twelve gaps it found are closed here, and
the corrected text was not checked again. Which `http.*` settings users depend on is not known: the documentation names none.
