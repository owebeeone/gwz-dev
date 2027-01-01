# GWZ phase 8: corrections after the review

Answers [GwzPhase8-Review.md](GwzPhase8-Review.md) (NO-GO, 2027-01-02). One patch over the tree that was reviewed. Each finding has one correction and a test.
None is disputed.

| Finding | Correction | Test |
|---|---|---|
| R1 | `index.lock` is taken before the index is read, and is held until the commit is made. HEAD is read under it. When the branch is moved, `HEAD.lock` is held too, and HEAD must still lead to the branch that was read. A lock that is there already leaves the commit to Git, which refuses it | `from_the_plan_to_the_commit_no_command_of_git_changes_the_index`, `a_branch_or_head_that_moves_after_the_plan_stays_where_it_is`, `a_held_head_lock_fails_like_git` |
| R2 | In the fork of libgit2: links in the home folder, and in the name of the configuration file for `./`, are resolved as in Git, and the folder of that file is no pattern. `~name/` and `%(prefix)/` in a condition go to Git | `a_condition_counts_as_in_git_when_home_and_the_configuration_are_links` compares ten conditions with Git, by the real name and by the link, for a repository and a linked worktree; one test in libgit2 |
| R3 | Under the lock, a new tag or first branch is refused if a reference has the name of one of its folders, or lies below it. Git's words | `a_name_that_conflicts_with_another_fails_like_git` (four pairs, packed and loose, plain and annotated), `a_first_commit_on_a_name_that_conflicts_with_a_packed_branch_fails_like_git` |
| R4 | A path that begins with `:(` goes to Git, for hooks and for `include.path` | `hooks_behind_an_optional_path_are_for_git_and_dev_null_has_none` |
| R5 | `HOME`, `XDG_CONFIG_HOME`, `GIT_CONFIG_GLOBAL` or `GIT_CONFIG_SYSTEM` set to nothing goes to Git | `a_variable_that_is_empty_is_for_git` |
| R6 | `gwz commit` and `gwz tag` ask about every selected repository before they change the first. If one needs `git` and there is none, nothing is changed. A tag command that fails later names the repositories that it has done, as a commit does | `what_one_repository_needs_git_for_stops_the_command_before_the_first` |
| R7 | With any `refs/replace/*`, `log -- PATH` asks `git rev-list` | `replaced_commits_are_asked_of_git` |
| R8, R9 | A message that has only signed-off-by lines, or a scissors line with `commit.verbose`, goes to Git | `messages_that_git_empties_or_cuts_give_the_same_as_git` |
| R10 | A hook below something that is no folder is no hook | as R4 |
| R11 | Told in `Releases.md` and `Settings.md`, with the command. `git.commits = program` keeps the automatic cleaning up. To start it from gwz would be a new function; see below | none |
| R12 | In the fork: a repository opened by its absolute name needs no current folder | `open_without_a_current_directory` in libgit2 |

Also mended, found on Linux during the review and outside its object: the hash of an `Oid` in the fork of `git2` covered bytes that the comparison leaves out, so `log -- PATH` could show
commits that Git does not. Test: `equal_ids_have_equal_hashes_whatever_lies_behind_them`.

**Not done, for later:** gwz could start `git maintenance run --auto` itself when a repository has many loose objects and `git` is there. It costs one look into a folder for each commit.
The three things that the review noted without counting them stay as they are.

## Round 2

Answers [GwzPhase8-Review-2.md](GwzPhase8-Review-2.md) (NO-GO: R1 to R12 closed but for a part of R6; N1 and N2 are P2, N3 and N4 P3; none architectural). Again one patch.

| Finding | Correction | Test |
|---|---|---|
| N1 | Nothing ends `gwz` in the middle of a commit or tag that it makes itself. A Ctrl-C is heard by the operation, which reports after that repository. A second one, a closed terminal, `kill` and `SIGQUIT` wait until the repository is done, and then end `gwz` as before. Signals that were ignored stay ignored, as under `nohup`. Asking writes no lock. If a lock is there, the command fails before the first repository and names the file; it does not say that Git is needed | `no_signal_during_a_commit_leaves_a_lock`: twelve signals in commits of 20,000 files. `work_with_lock_files_is_finished_before_a_signal_ends_the_process`, `asking_writes_nothing`, `a_repository_that_is_locked_is_named_before_the_first_commit` |
| N2 and the rest of R6 | Once for each operation that needs Git, `git --version` has to succeed. If not, the error names the reason and what `git` said | `a_git_that_does_not_work_is_no_git`: one that ends with 1, and one that may not be executed |
| N3 | The lock is taken before looking for a merge in progress | By reading: the order of two lines in `commit_plan` |
| N4 | An empty condition and `~//` go to Git | `a_condition_with_another_home_is_for_git` |

**What stays:** a program in Python that is killed in the middle of a commit through `gwz-py` can leave the lock, as any program that uses a library can: a library does not take the signals of its program.
`gwz-py` itself waits at the end of Python. On Windows the same holds for a closed window. `kill -9` and a crash leave it too, as with Git.

**Found, outside this object and in every release:** other commands that change the index through libgit2, such as `gwz merge`, `gwz stash` and a switch of branches, can leave `index.lock` behind in the same way when a
signal comes at the wrong moment. What was made for N1 could guard them too.

## Round 3

[GwzPhase8-Review-3.md](GwzPhase8-Review-3.md): **GO.** Its two findings of P3 and its remark on `gwz commit` are mended after it, in a few lines:

| Finding | Correction | Test |
|---|---|---|
| N5 | The signal is noted before the handler looks whether it may end `gwz` | By reading: the order of two registrations. The reviewer's copy of these lines lost none of 2,000,000 signals in this order |
| N6 | The lock is looked for before every commit, whoever makes it | `a_repository_that_is_locked_is_named_before_the_first_commit`, now with a hook, `-a` and `git.commits = program` |
| `gwz commit` stages `gwz.conf` in the root outside the guard | The writing of the index in `stage_paths` is guarded, and so that of `gwz add`. A Ctrl-C then ends `gwz` as before, when the index is written | `a_commit_a_tag_and_the_writing_of_an_index_are_work_to_finish` |
