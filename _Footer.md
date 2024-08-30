Git:

git status – Display a list of files in your staging directory with accompanying file status.
git add – Stage file changes. Running this command with an associated file name will stage the file changes to your staging directory.
git commit – Save changes to your Git repository. Running this command with an associated file name will save the file changes to your repo.
git commit -a – Add all modified and deleted files in your working directory to the current commit.
git commit --amend – [Amend a Git commit](https://www.gitkraken.com/learn/git/problems/git-commit-amend). Edit a Git commit message by adding a message in quotation marks after the command.
git commit -m – Add a Git commit message. Add your message in quotation marks following the command.

Git merge:

git merge – Combine two or more development histories together. Used in combination with fetch, this will combine the fetched history from a remote branch into the currently checked out local branch.
git merge <branch-name> – [Merge changes from one branch](https://www.gitkraken.com/learn/git/problems/merge-git-branch) into the branch you currently have checked out.
git merge --abort – Aborts the merge process and restores the project’s state to before the merge was attempted. This works as a failsafe when a conflict occurs.


Git pull:

git pull – This will perform a git fetch followed by a git merge FETCH_HEAD, and will allow you to fetch from and integrate with another repository or a local branch.
git pull --quiet – Suppress the output text after both git fetch and git merge.
git pull --verbose – Expand the output text after both git fetch and git merge.
git merge --continue – Attempt to complete a merge that was stopped due to file conflicts after [resolving the merge conflict](https://www.gitkraken.com/learn/git/tutorials/how-to-resolve-merge-conflict-in-git).
git merge --squash – Combine all changes from the branch being merged into a single commit rather than preserving them as individual commits.
git merge --no-commit – Combine branch into the current branch, but do not make a new commit.
git merge --no-ff – Creates a merge commit instead of attempting a fast-forward.

Git rebase:

git rebase <target branch name> – Rebase your currently checked out branch onto a target branch. This rewrites a commit(s) from the source branch and applies it on the top of the target branch.
git rebase --continue – Proceed with a [Git rebase](https://www.gitkraken.com/learn/git/git-rebase) after you have resolved a conflict between files.
git rebase --skip – Skip an action that results in a conflict to proceed with a Git rebase.
git rebase --abort – Cancel a Git rebase. Your branch will be back in the state it was before you started the rebase.
git rebase <target branch name> -i – Initiate [interactive rebase](https://www.gitkraken.com/learn/git/problems/git-interactive-rebase) from your currently checked out branch onto a target branch.

Git stash:

git stash – Create a stash with local modifications and revert back to the head commit.
git stash list – Display a list of all stashes in your repository.
git stash show – View the content of your most recent stash. This will show your stashed changes as a diff between the stashed content and the commit from back when the stash was created.
git stash drop <stash> – Remove a stash from the list of stashes in your repository.
git stash pop <stash> – Apply a stash to the top of the current working tree and remove it from your list of stashes.
git stash apply <stash> – Apply a stash on top of the current working tree. The stash will not be removed from your list of stashes.
git stash clear – Remove all stashes from your repository.