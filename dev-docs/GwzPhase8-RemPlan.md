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
