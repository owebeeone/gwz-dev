# GWZ phase 8: adversarial review

| Member | HEAD reviewed | Base |
|---|---|---|
| gwz-git | ee67ae9 | e5a420c |
| gwz-core | 5d58681e | 333b1edc |
| gwz-cli | 35d6749 | origin/main |
| gwz-py | 77446a5 | origin/main |
| git2-rs | 62cced7 | 7ba18de |
| libgit2 | aa3bd9a8f | b172e3d18 |

## Verdict: NO-GO

No P0 and no P1. Six P2 are open, and six P3.

The HEADs were the same at the start and at the end. At the end `git2-rs` had an uncommitted change in `src/oid.rs`. I was told of it while
I worked: the hash of an `Oid` covered 32 bytes where equality compares 20. That change, and the pins that follow it, are **outside this
tuple**. I did not review it. Whoever accepts it has to do so separately.

**How it was tested.** macOS, the debug build of this tree, throw-away repositories and homes, no network. Each commit or tag was made by gwz in one copy and
by Git 2.52.0 in a twin, with the same dates, and then compared: object, references, reflogs, status, `git fsck`.
"Base" below is what gwz did while it gave every commit and tag to `git`. I ran gwz 1.1.0 for it. The 1.4 code for `commit` and `tag`
(`333b1edc`) also gives everything to `git`; that I read and did not run. **Windows and Linux were not run.**

## P2

### R1. A commit made beside another Git command can silently undo that command's work

- **Where:** `gwz-git/src/native_commit/plan.rs:279-310` (the index is read at 279, `index.lock` is looked for at 280, HEAD is read at 310);
  `gwz-git/src/native_commit/exec.rs:90-96` uses the same old index and only looks whether a lock is there.
- **Rule:** the same commit as Git or none; no lost update.
- **Root cause:** the index is read before HEAD, and no lock is held. Git reads HEAD first. It holds `index.lock`, and it checks the old value of HEAD when
  it writes. gwz checks the branch against a tip that is *newer* than its index, so that check passes.
- **Sequence:** gwz reads the index. Another command, which held or takes `index.lock`, finishes. gwz sees no lock, reads the new HEAD, and commits the old index on top.
- **Reproduced**, by a shim that runs the other command at the moment gwz looks for `index.lock` (`race3.py`, `t10.py`, `pause.c`):

  Other command `git commit -qam "concurrent commit"`, which changed `f` from `f-old` to `f-new`:

  ```
  gwz: status: Ok
  gwz commit         f | 2 +-        <- puts f-old back
  concurrent commit  f | 2 +-   s | 1 +
  HEAD:f=f-old
  ```

  Other command `git switch other`:

  ```
  gwz: status: Ok
  branch other:  gwz commit    b | 2 +-   o | 1 -   s | 1 +     <- the files of main, committed on other; o deleted
  ```

- **How likely:** the window is short. 324 rounds of plain racing with an index of 60,000 entries did not hit it. It grows with the index.
- **Also part of this:** gwz ignores `HEAD.lock`. With that file there, Git refuses ("cannot lock ref 'HEAD'") and gwz commits. Reproduced (`locked_head`).
- **Impact:** success is reported, and the newest commit takes back a colleague's, an editor's or an agent's change. The other commit stays in the history, so it can be recovered by who notices.
- **Base:** not present. Git did it.
- **Correction:** take `index.lock` before the index is read and hold it until the reference is written. Read HEAD before the index. Under the locks, check that HEAD still names the same branch
  and that the branch has the tip that was read. Reading HEAD first is not enough alone: after `git switch` the old branch would get the new branch's tree.
- **Test:** an observer between the reads, like the one that tags have (`tag_create_observed`), which runs `git commit -a` and, separately, `git switch`. gwz has to fail or to keep both changes. One more with `HEAD.lock`.
- **Architectural:** no. It is the order and the locks of one function.

### R2. `gitdir:~/…` is not seen when the home folder is a symbolic link: wrong name, no hook, no signature

- **Where:** `libgit2/src/libgit2/config_file.c:611-615`; accepted as safe in `gwz-git/src/native_commit/plan.rs:117-122`.
- **Rule:** what gwz cannot do exactly as Git goes to Git.
- **Root cause:** Git resolves the links in `~` and in the folder of a `./` pattern before it compares. libgit2 puts in `$HOME` as it is written. The change in this phase adds the *called* name of the
  repository. That helps only if it is called by the same link, and if its `.git` is a folder.
- **Reproduced** (`t6.py`, `t11.py`). `HOME` is a link to the real home. The workspace is in `~/work/ws`. `.gitconfig` has `[includeIf "gitdir:~/work/"] path = ~/inc`.

  | In `~/inc` | Reached by | gwz | Git |
  |---|---|---|---|
  | `user.name = INC` | the real name | commit by `A Person` | commit by `INC` |
  | `core.hooksPath`, `pre-commit` refuses | the real name | **commits**, hook not run | refuses |
  | `commit.gpgSign = true` | the real name | **commits, unsigned** | tries to sign |
  | `user.name = INC` | the link, member is a linked worktree | commit by `A Person` | commit by `INC` |

  The same fault with `gitdir:./ws/` and a `.gitconfig` that is a link into a folder of dotfiles: gwz took the section where Git does not, and the reverse (`i15`, `i16` in `t5.py`).
- **Impact:** homes that are links are common (moved disks, network homes). A work identity, a required hook or a required signature is dropped without a word. This is the fault that 1.5.0 says it has mended.
- **Base:** not present for commits and tags.
- **Correction:** in the fork, resolve the home folder and the configuration file's folder as Git does. Until then, answer `NeedsGit` for a `gitdir:` condition with `~/` or `./` where resolving changes the name.
- **Test:** the four rows above and the two `./` cases, each compared with Git.
- **Architectural:** no.

### R3. gwz makes a tag that Git refuses, because names in `packed-refs` are not checked

- **Where:** `gwz-git/src/native_commit/exec.rs:177-189`. A reference transaction of libgit2 does not call `reference_path_available` (`libgit2/src/libgit2/refdb_fs.c:1100`), which its ordinary writes do.
- **Rule:** nothing where Git would have refused; a valid set of references.
- **Reproduced** (`t7.py`; the reverse order, `a/b` packed and then `a`, in `t3.py`):

  ```
  git tag v1; git pack-refs --all
  gwz tag v1/rc1        -> status: Ok
  git tag v1/rc1        -> fatal: 'refs/tags/v1' exists; cannot create 'refs/tags/v1/rc1'
  git push --tags       -> ! [remote rejected] v1 -> v1 (refname conflict)
  git refs migrate      -> error: cannot process 'refs/tags/v1' and 'refs/tags/v1/rc1' at the same time
  ```

- **Impact:** tags are packed by every `git gc` and `git clone`. Afterwards the repository holds two names that cannot both exist. Pushing all tags fails, and the remote got the wrong one. `git fsck` says nothing. Deleting the new tag mends it.
- **Base:** not present (Git's refusal was reported).
- **Correction:** under the lock, look for a reference that is a folder of the new name, or below it, and fail as Git does; or mend the transaction in the fork. Do the same in `move_reference` for an unborn branch. There both cases that I tried failed, but only
  because of the folders of the reflogs (`branch_df`, `branch_df2`).
- **Test:** both directions, packed and loose, for tags and for a first commit, also without reflogs.
- **Architectural:** no.

### R4. A hook is skipped when `core.hooksPath` begins with `:(optional)`

- **Where:** `gwz-git/src/native_commit/hooks.rs:84-102`.
- **Rule:** a hook that Git would run always goes to Git.
- **Root cause:** Git 2.52 reads the prefix `:(optional)` on settings that are paths. gwz takes it for a part of a folder's name, finds no such folder, and so no hook. The code refuses `~user/` and `%(prefix)` for this very reason.
- **Reproduced** (`t10.py`): `hooksPath = :(optional)hk`, and `hk/pre-commit` ends with 1. Git: "HOOK RAN", no commit. gwz: `status: Ok`, commit made. The same with an absolute path.
- **Impact:** a check that has to run is passed over silently. The form is new, so few have it.
- **Base:** not present.
- **Correction:** any value that begins with `:(` is Git's to read. Look for other settings that are paths and that matter here.
- **Test:** both forms, compared with Git, and a unit case beside `%(prefix)`.
- **Architectural:** no.

### R5. A variable that is set but empty chooses another configuration than in Git

- **Where:** `gwz-git/src/native_commit/plan.rs:70-79` passes both; `libgit2/src/libgit2/sysdir.c:402` (`XDG_CONFIG_HOME`), `libgit2/src/libgit2/repository.c:1441` (`GIT_CONFIG_GLOBAL`).
- **Rule:** same identity, hooks and signing as Git.
- **Reproduced** (`t10.py`):
  - `XDG_CONFIG_HOME=` with `commit.gpgSign = true` in `~/.config/git/config`. Git reads the file, tries to sign, and fails here. gwz does not read it and **commits without a signature**. A name set there is lost too (`i27` in `t5.py`).
  - `GIT_CONFIG_GLOBAL=` with a name in `~/.gitconfig`. Git reads no global file and derives a name from the account. gwz commits with the name in `~/.gitconfig`.
- **Impact:** an unsigned commit, or one with another identity, without a word. Scripts and service files do set variables to nothing.
- **Base:** not present.
- **Correction:** keep `XDG_CONFIG_HOME` in the captured environment. If `XDG_CONFIG_HOME`, `GIT_CONFIG_GLOBAL` or `GIT_CONFIG_SYSTEM` is set and empty, answer `NeedsGit`. (I did not try an empty `GIT_CONFIG_SYSTEM`.)
- **Test:** each of the three empty, compared with Git.
- **Architectural:** no.

### R6. "Nothing has changed" is not true with more than one repository

- **Where:** `gwz-cli/docs/Releases.md:20`, `gwz-cli/docs/commands/commit.md:32`, the D6 row in section 5 of `GwzPhase8Plan.md`. The fan-out is `gwz-core/src/workspace_ops/handle_commit.rs`; tags do the same in `handle_tag.rs`.
- **Rule:** the acceptance row "the command fails, names the reason and changes nothing".
- **Reproduced** (`t9.py`, `t11.py`), members `m` and `n`, no `git` on the path:

  ```
  n has a pre-commit hook:  gwz commit -m x
    git commit needs the program git, which was not found: the hook pre-commit has to run
    Already committed: m. The workspace lock was not updated; run `gwz capture` ...
  n has tag.gpgSign:        gwz tag v9 -m z
    git tag needs the program git, which was not found: tag.gpgSign asks for a signature
    -> m has the tag v9, and the error does not say so
  ```

- **Impact:** the user reads that nothing changed, and some repositories have a commit or a tag. For a tag not even the error tells. The test `tests/without_git.rs` has one member, so it cannot see it.
- **Base:** without `git` the first repository already failed, so nothing was changed. Stopping half way for other reasons, such as a hook that refuses, is older.
- **Correction:** ask for all selected repositories first whether `git` is needed, and if it is and is not there, fail before the first one. Or say in all three places that it holds for each repository, and name the tagged ones in the error.
- **Test:** two members, the second one needs Git, no `git`: commit and tag.
- **Architectural:** no.

## P3

**R7. `gwz log -- PATH` ignores `git replace`.** `gwz-core/src/operation/commit_log/path_history.rs:31`. After `git replace --graft HEAD~1 HEAD~4`, Git and the base show 5 commits for a path; gwz shows 7. Reproduced (`t8.py`).
`gwz log` without a path always ignored it. `info/grafts` and shallow clones are right. Correction: with any `refs/replace/*`, and no `GIT_NO_REPLACE_OBJECTS` or `core.useReplaceRefs=false`, take the `rev-list` way. Test: that history. Base: not present.

**R8. A message that is only `Signed-off-by:` lines.** `gwz-git/src/native_commit/plan.rs:305`. Git: "Aborting commit due to empty commit message." gwz makes the commit. Reproduced with `--no-commit-marker`; the usual marker adds other lines, and then Git accepts it too.
Correction: for every cleanup but `verbatim`, leave such a message to Git. Test: one and several such lines. Base: not present.

**R9. `commit.verbose = true` cuts a message at the scissors line.** `gwz-git/src/native_commit/message.rs:73`. Git drops everything from `# ------------------------ >8 ------------------------` on, also with `-m` and with `cleanup = verbatim`. gwz keeps it, so the commit differs. Reproduced (`t1.py`).
Correction: `NeedsGit` if `commit.verbose` is set and the message has that line. Test: both cleanups. Base: not present.

**R10. `core.hooksPath = /dev/null` counts as a hook.** `gwz-git/src/native_commit/hooks.rs:33`. This is a usual way to turn hooks off. The system answers "not a directory", and the code takes every answer but "not found" for a hook. With Git the result is right, only slower.
Without Git the commit is refused with "the hook pre-commit has to run", which is false. Reproduced (`t9.py`). Correction: `NotADirectory` is absent too. Test: that value, without `git`.

**R11. No automatic `git gc` any more, and no document says so.** `gwz-git/src/native_commit/exec.rs:81`. `git commit` runs `git maintenance run --auto` afterwards. With a low `gc.auto`, Git packed the repository, and after gwz's commit all 19 objects were loose. Reproduced (`t11.py`).
A repository that is used through gwz only is never packed. gwz reaches remotes without Git too, so nothing else does it. Correction: say it in `Releases.md` and `Settings.md` with the command to run, or start the maintenance when `git` is there. Base: not present.

**R12. A repository cannot be opened once the process's own folder is gone.** `libgit2/src/libgit2/repository.c:1118`. The new function resolves `.` also for an absolute path, and its failure fails the open. `git_repository_open` on an absolute path from a deleted folder: 0 before the change, now
-3, "failed to resolve path '.'". gwz-git reads -3 as "not a repository" (`gwz-git/src/error.rs`, `from_open`), so `is_repository` answers `false` for a good one; that second half is reasoned. Reproduced with a C program against both libraries (`open.c`).
The `gwz` command already failed there, and the Python client asks for its folder first, so this hits other users of the crates. Correction: resolve `.` only for a relative path, and never fail the open because the called name is unknown. Test: open by an absolute path after the folder is deleted.

## Noted, not counted

- Invalid values that Git checks and gwz does not read, such as `commit.verbose = banana`, make Git refuse; gwz commits. Reproduced.
- A vertical tab or form feed at the end of the subject is trimmed from the reflog line by gwz and kept by Git. The commit is the same. Reproduced.
- `gwz log b5..b4 -- ':(exclude)a' .` with equal dates gave another list than `git rev-list` once in some 3,800 comparisons. This goes through `git rev-list` with the ids in another order, as it did in the base. I did not find the cause.
- Older than this change: no commit in repositories with reftable or a split index (the status already fails); `gwz tag v1 -m text` answers Ok and does nothing if a plain `v1` is at the same commit.

## Checked and found correct

- **Commits, same object, references, reflogs and status as Git:** first commit, orphan and detached branches, branches with `/`, packed branches, missing reflogs, index versions 4 and with `skipHash`, `feature.manyFiles`, names that differ only in case with `core.ignorecase`,
  submodule entries, links, modes, skip-worktree, files beside folders of a similar name, an empty tree, grafts and replaced parents, read-only packs, `umask 077`, `extensions.preciousObjects`.
- **Messages:** `commit.cleanup` unset, `strip`, `verbatim` and `scissors`, `commit.template`, CRLF, long subjects, comment lines.
- **Identity and dates:** `GIT_*`, `author.*`, `committer.*`, quoting, escapes, CRLF and a byte order mark in the configuration, four time zones, UTF-8 names. Empty or unusual names go to Git.
- **Left to Git as they should be:** merge, cherry-pick, squash and bisect in progress, intent-to-add, sparse checkout, worktree configuration, `core.sharedRepository`, SHA-256, reflog settings other than the default, a comment character of `auto`, hooks from files and from `hook.*`, `commit.gpgSign` in six spellings,
  unknown `GIT_*` variables. A hook that is not executable is ignored, as in Git.
- **Tags:** plain and annotated, comment lines, loose names that conflict, a name that exists. Deleting: loose, packed, both, annotated, broken, symbolic, with a reflog, with a lock on the tag or on `packed-refs` (nothing changes then).
- **`git.commits = program`:** commit, tag, annotated tag and delete each started `git`, for members and for the root. Without `git`, each names the setting and changes nothing.
- **`gitdir:`** by the real name, by wildcard, `gitdir/i:`, relative patterns, and through a link in `PWD`.
- **`log -- PATH`:** about 3,800 comparisons with `git rev-list` over random histories with merges, several roots, equal, random and wrong dates, two and three dots, `--first-parent`, commit-graph files, folders that became files, and submodules. No difference in the own walk. (Paths of files written with a final `/` were left out: gwz removes the slash before this code, as before.)
  Shallow clones, a missing tree, a missing commit and composed names on macOS behave as Git or as the base. Errors are now clearer.
- **`reads.rs`:** the same answers, error codes and removal of secrets as the code it replaced. By reading only. One difference without effect found: `commit_exists` opens the repository before it looks at the id.
- **The libgit2 change:** by reading, the new field is freed, NULL is handled, and the buffers that are joined with themselves are safe in `git_str`. On Windows the commit side does not rely on it, since any `includeIf` goes to Git there.
- **Not checked:** Windows and Linux at all, a real second user for `safe.directory`, a kill in the middle of a write, and the speed figures.
