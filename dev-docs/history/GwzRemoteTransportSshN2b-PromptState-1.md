You are continuing the same retained SSH N2b State-axis review for remediation
round 1. Read this prompt exactly, then read the remediation plan and the
committed review object with `git show`; do not inspect or modify working-tree
implementation files. Return the COMPLETE re-verdict report in the mandated
format and nothing else. File it verbatim as
`dev-docs/GwzRemoteTransportSshN2b-ReviewState-1.md`.

EXACT REVISED TUPLE
- root: 9459ae4c2f5ad5061a2eaba92785a1f87bece938
- gwz-core: 6616a2cd66d64f04f9eb3c370e8a3a677fba1c36
- gwz-core-evidence: 593d2c36780d6278eee21e67dc0cc102673ed887
- gwz-transport: 16a383e7d1c0e7e3234006688986afc2c6e54ca5
- git2-rs: ce78628308e11b4e8901d5061602619109bce21a
- libgit2: b172e3d187a4b6866fd9f696f40a1b8e7f56d348

REVIEW OBJECT
N2b selected admission/pool-worker integration remediation 1. Read
`gwz-core/dev-docs/GwzRemoteTransportSshN2b.md`, the prior committed state
review, and `dev-docs/GwzRemoteTransportSshN2b-RemPlan-1.md`. Recheck your
original P2-1 deadline counterexample and the durable lifecycle implications of
the new deterministic admission tests and refreshed evidence run
`campaigns/ssh-integration/runs/2026-09-22-selected-key-n2b-rem1`.

MANDATE
Verify at start and end that all six SHAs match. Confirm an active helper
interaction cannot outlive the absolute deadline, a ready lease cannot be
claimed after it, and stalled admission ownership remains charged through
expiry and combined shutdown until the helper joins. Confirm no new P0-P2 issue
was introduced. This is a focused re-verdict; do not reopen accepted N2a or
deferred N3/platform/source/HTTPS work. Read-only commands only; no builds that
change the tree, no edits, and no Git mutations.

Your report must use the prior report's complete standalone structure and add
a prior-finding closure table before the verdict. Verdict GO only if P2-1 is
closed and no new blocking finding exists.
