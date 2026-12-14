# A Guide to using `git`
`git` is a version control system created by Linus Torvalds, the founder of the Linux operating system. To find if you have `git`, open a terminal (Command Prompt or PowerShell if on Windows), and type `git --version`. The `git` version should then be outputed, but if not then proceed with the installation below. Please see the `git` [Glossary](https://git-scm.com/docs/gitglossary) for any unknown terms used in this guide. `git` version used was 2.46.

<https://learngitbranching.js.org/>

## Installation
To install `git` simply go to the git website by following [this link](https://git-scm.com/download/win), and donwloading the installer for your operating system and installing. Leave all settings to the default and install. Now by opening a terminal and typing `git --version` should output no error and you should see the `git` version.

For the rest of the guide the commands can be inputted in any terminal, in Windows that would be either Windows PowerShell, the newly installed Git Bash, or Windows Command prompt.

## Creating a repository
To create and use a repo, it must first be created at the remote server where all of the repos and files will be stored. To do that, login to GitLab and make sure you are on the homepage by clicking the logo on the top left. Then, under `Your Work`, click `Projects`, then at the top right click `New Project`, and then create a `Blank Project`.

Name your repo and choose the visibility level; this depends on who you want to have access to the repo. You must also choose the group that this repo will get created in. Selecting your username will create a personal repo. A `README` contains a repo description, but it doesn't have to exist so that can be unselected if desired.

After filling out all the information, clicking `Create project` at the bottom, your repo is created.

## Adding an SSH key
The easiest way to use `git` without having to login when you execute certain commands, is by adding an SSH key.

Now open a terminal and type `ssh-keygen` and press the enter key twice to create the new SSH key. Go to where you saved the file and find `id_rsa.pub`. Double-clicking will open it with Microsoft Publisher so `Right Click -> Open with -> Notepad`, and copy all the contents from that file.

Now add this key to your profile by clicking your profile on the top left then go to `Preferences -> SSH Keys -> Add new key`. Paste the file contents in the `Key` text box, make sure usage type is `Authentication & Signing`, and click on `Add key`. This has added the SSH key to your account.

## Cloning your repo
Going again to the `Projects` tab, you should find your new repo somewhere there. Clicking on the repo will open it and will place you in the `main` branch. To use your repo, it must be cloned locally to your PC, this is done by clicking the blue `Code` button, and copying the `Clone with SSH` box contents. Go to the location you want to store your repo and execute the command `git clone <copied SSH link>` where `<copied SSH link>` is replaced by what you just copied. This makes cloning and later pushing to the repo a lot easier since no logging in is required.

Documentation link for [git clone](https://git-scm.com/docs/git-clone/en).

## Pushing changes to the remote repo
Once local changes have been made, some commands need to be executed in order for them to be stored in the remote repo.

The first command is `git add .` which adds all locally modified files and directories in the repo, to the repo index. The index holds the current state of repo branch, therefore the new changes need to be added to it so that it the index can be ready for the next command. The `.` can be replaced with any path if you require to add singular files or folders.

The next command is `git commit -m "MESSAGE"`, where this records the current state of the index along with a mandatory message for the commit. Replace `MESSAGE` with your messaging relating to the commit.  If no `-m "MESSAGE"` is used then it will force a message by entering the default text editor which is Vim. Best to avoid Vim so make sure to use `-m "MESSAGE"` . If you made a mistake and would like to change the message you can do `git commit --amend -m "NEW MESSAGE"` .

The final command is to push all the changes to the remote repo. To do this you execute `git push -u origin main`. This pushes the changes to the `origin` repo's `main` branch. The `-u` is short for the `--set-upstream` option, and is used to set the local repository to track the remote `main` branch on `origin`.  After the very first push, the command can be shortened to `git push` since the upstream has been set.

The reason it's called `origin` is because that is the default name that was setup when the repo was cloned. It simply points to the repo and that can be examined by running the `git remote -v` command.

Documentation links here for [git add](https://git-scm.com/docs/git-add), [git commit](https://git-scm.com/docs/git-commit), [git push](https://git-scm.com/docs/git-push).

## Pull new changes from remote
When someone makes changes to a branch and you want to get the latest version of the repo, you don't have to re-clone the repo and can just do `git pull`.

### _Some notes_
So far the guide covers basic `git` usage with one-branch repos. There are other ways of setting up a repo (i.e. using `git init`) but this method was decided on being the most hassle-free. The following information is for use based on the situation and not an actual set-up guide.

## Checking current branch status
Using `git status` will give the current status of the branch index, meaning any files ready to be added, if its staged for commit, and any pending changes that need to be added to the index. It also shows the current branch name, repo reference (origin or other), and if the local branch is ahead or behind of the remote upstream.

## Checking commit history
Using `git log` you can see the commit history of the currently used branch. It's useful especially if the branch is ahead by the commits you staged and you want to see them in more detail. Useful also for resetting/restoring commits.

## Making a new branch
Go to the repo you want to make a new branch for. Execute the command `git branch <branch name>` to create the new branch with name `<branch name>`. Then do `git switch <branch name>` to switch to the newly creted branch. The new branch's contents will be based on the current local repo contents. To push the contents to the new branch do `git push -u <repo> <branchname>` where `<repo>` is `origin` and `<branch name>` is the newly created branch. This sets the local branch to track the remote branch for pushin/pulling. Any subsequent pushes can be done with just `git push`.

The first two commands can be executed together using `git switch -c <branch name>` where `-c` essentially creates the new branch, and then `switch` switches to it.

## Merging
When merging in `git`, it is meant that two repos become one by joining them together. The changes in one overwrite the files were the changes occured, whereas when no changes have happened they aren't touched.

To make a merge do a switch to the branch you want to merge to e.g. `git switch <branch destination>` and do `git merge <branch to merge with>` to merge the desired branch to `<branch destination>`. Change the branches depending on where you want to merge to. They can be combined in one line with `git merge <branch destination> <branch to merge with>`.

#### Error cases
There are cases that when merging,  can cause conflicts because of the commit history of the two branches. For example, let's assume there is a `main` branch, and two development branches, `dev1` and `dev2` that branched off on the same `main` branch commit. Changes are then made to `dev1` and is merged with `main`. When changes are made to `dev2` and it is merged with `main`, conflicts arise, which have to manually be delt with.

This is done by choosing what to keep using a text editor (e.g. VSCode), saving the file, and executing `git add .` and `git commit -m "MESSAGE"`. In the case where the conflict is an added or removed file, the file has to either be added or removed by executing `git add <file>` or `git rm <file>` respectively.  ([Source](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/resolving-a-merge-conflict-using-the-command-line))

Best practice for this would be to merge `main` **TO** the `devX` branch, resolve conflicts, and the merge the `devX` branch **BACK TO** `main`. This is to avoid any accidents in `main`. Another precaution would be to use `git diff <branch A> <branch B>` which would show the differences between the two commits in each branch.

Documentation links here for [git merge](https://git-scm.com/docs/git-merge), [git diff](https://git-scm.com/docs/git-diff)

## List and delete branches
To list the local branches execute `git branch` and to list the remote branches do `git branch -r`. To get a more detailed list of the branches do `git branch -v` or `git branch -vv` to show the upstream branch (will show if the command `git push --set-upstream <remote> <branch>` was used for the branch).

To delete a local branch do `git branch -d <branch name>` and do `git push <repo> -d <branch name>` to delete the remote branch. The `<repo>`  is usually `origin`.

## Undo a pull
Sometims we pull by accident. If that happens it can be reverted to the previous commit by using `git reset --hard`. A more advanced command could be `git reset --hard <commit>` where commit is the commit code to reset back to. This can be found by executing `git reflog`. Press `q` to exit the `git reflog` if using the default Vim editor.

Due to `git pull` essentially executing a `git fetch` and a `git merge`, this can also be done after an accidental merge.

## Forcing a push
You may need to force a push to finish your pending business if you went back to a previous commit, made changes, and want the new commit to be the most recent commit. Maybe you're 100% sure the local repo is the one that should be on the remote. Then you can do `git push --force` to tell `git` that you don't care about its errors and that you are unhinged. A more safe option would be instead of `--force`, to use `--force-with-lease` which will not overwrite any new commits to the branch. There are very little cases where forcing a push should be done.

## Forcing a pull
There are some cases where local changes were made that prevent pulling from the repo. If that happens and pulling is for sure necessary, there are ways of getting around that. Firstly, do `git fetch` to get the latest version of the repo, but without merging it locally (pulling does a fetch, then a merge). Then do `git reset --hard` to reset the local main branch to point to the most recent fetch. Then do `git pull` to actually get the new files it's pointing to.

An alternative to this is by using `git stash` to stash the local changes and go back to a clean working directory, then doing `git pull` will pull the latest version from the repo. The benefit with this method is your changes are temporarily saved and can therefore be recovered if necessary.

## Temporarily saving changes in directory
As mentioned above, `git stash` can be used to save the changes to the working directory, and to go back to a clean directory. The stash entry created can be listed with `git stash list`, and then its name can be used to apply the changes back to the directory using `git stash apply <STASH NAME>`. An example stash name can be `stash@{0}`.  If you want to apply the changes and remove the stash entry use `git stash pop <STASH ENTRY>`.

## Deleting files on repo only
Useful to do this when a new `.gitignore` is added and the repo needs to be refreshed to remove the necessary files. First remove the cached files with `git rm -r --cached .`. Then add, commit (with a message saying you removed the files), and push normally.

## Pushing to multiple repos simultaneously
To push to multiple repos at the same time, the remote repo must first be added with `git remote add <repo>`. Just by doing this command, another remote has been set up, meaning you can push and fetch from this repo with the corresponding commands. To push to two simultaneously another URL (or `pushurl`) must be added to an existing remote, therefore the command `git repo set-url --add --push <existing remote> <second remote>`.

For example, create the remote called `all` with `git remote add all <repo>`, then add to it the URL of a second repo, `git repo set-url --add --push all <second remote>`. Now using `git push all` would push everything to the two repos using one remote name. ([StackOverflow Question](https://stackoverflow.com/questions/14290113/git-pushing-code-to-two-remotes)).

If pulling from the second repo outputs the error about unrelated histories, use `git pull` with the `--allow-unrelated-histories` option. This may not be appropriate for some cases so use with caution. ([StackOverflow Question](https://stackoverflow.com/questions/45272492/git-is-refusing-to-merge-unrelated-histories-what-are-unrelated-histories)).

## Rebase
The command `git rebase <branch>` is used in place of the aforementioned `git merge <branch>` . Its main use is for creating linear repo histories, whereas when using the typical `merge`, the repo's commit history happens in parallel with other branches (it forks). Need to experiment with this a bit more but here's some reading to help understand, [Stack Overflow Question](https://stackoverflow.com/questions/13193787/why-would-i-want-to-do-git-rebase), [Atlassian](https://www.atlassian.com/git/tutorials/merging-vs-rebasing).

## Undo pushed commits
A case where this may be necessary is when pushing to the wrong branch. The  command to use is `git revert <COMMIT> ` where `<COMMIT>` is the commit code either retrieved by using `git reflog`, or with `git log`, or by looking in the repo commits and figuring out which one you want to revert back to. This command also adds to the commit history showing that you reverted back.

Another method is executing `git reset --hard <COMMIT>` and then doing `git push --force <repo> <branch>` or most commonly `git push --force origin main`. This may be helpful if there are merges involved with the undo. Note that this method does not leave a paper trail of the revert - it acts more like a rollback in time.

## Cancelling an unpushed but staged commit
This is useful when you realise you should have pulled before attempting to push. There are three options:
    - Undo commit and keep all files staged: `git reset --soft HEAD~` .
    - Undo commit and unstage all files: `git reset HEAD~` ,
    - Undo the commit and completely remove all changes - **beware data loss**!!:  `git reset --hard HEAD~` .

## Cleaning up repos
After using and making edits, branches, merges etc. on a repo, unreachable objects or references that don't point to anything anymore should be cleaned up. The recommended method is to use the built-in git garbage collector with `git gc` .

Other methods are available for more specific cleanups such as using `git prune` to cleanup objects that don't refer to anything anymore (such as old branches). Before running that command it is useful to execute `git prune --dry-run` to see what will get removed first.

Cleaning up local branches must be done manually with `git branch -d <branch>`.

Using `git remote prune <remote>` removes all the refs that don't point to anything anymore. After a local branch has been deleted locally and remotely, it may still appear when listing branches using `git branch -a`. To remove all such stale references from this list run `git remote prune origin.`

Docs: [git-gc](https://git-scm.com/docs/git-remote#Documentation/git-remote.txt-empruneem), [git-prune](https://git-scm.com/docs/git-prune), [git-remote prune](https://git-scm.com/docs/git-remote#Documentation/git-remote.txt-empruneem).

## Config settings (username, email, etc.)
Do `git config --list`. To edit directly, can do
    - Edit system configuration run: `git config --system --edit`.
    - Edit global configuration run: `git config --global --edit`.
    - Edit local configuration run: `git config --edit`.

## Moving a tag to the newest commit
Make sure you are in the branch with the newest commit and do `git tag -f <tag name>`. Push the new commit if not already pushed. Then force push the new tag with `git push origin -f <tag name>`.

## Working in a separate branch from main
When wanting to leave main untouched but still continue working on it (especially if multiple people are collaborating on a project), it would be wise to create a separate branch and then slowly push to main each change. If main is being worked on and those new changes are desired, then merging main to this dev branch first would be best.

## Merging and overwriting the conflicts
For example, if working on a local branch and want to merge and overwrite the changes from main, use `git merge -X ours main`. This option resolves conflicts by favouring changes from the current branch.

Another option is `git merge -X theirs branch`. This option resolves conflicts by favouring changes from the branch being merged in.

Docs: [git-merge ort strategy docs](https://git-scm.com/docs/git-merge#Documentation/git-merge.txt-ort), [Merge Strategies](https://www.matillion.com/blog/mastering-git-at-matillion-merge-strategies)

## Refresh Repo with new .gitignore
Remove files from cache with `git rm . -r --cached`. Then add all files `git add .` which will use the new .gitignore. Then commit for new .gitignore to apply refresh `git commit -m ".gitignore refresh"`, and then push. ([SO Answer](https://stackoverflow.com/questions/7075923/resync-git-repo-with-new-gitignore-file))

## Exploring Another Commit
If you want to explore another commit and not just reset to it do `git branch <branch name> <commit>` which will create a new branch on that commit.

## Using a .gitignore
By inputting any file name or folder name (e.g. `test.txt` and `build/`) it ignores those folders anywhere in the repo. Here's a[ collection of useful .gitignore templates](https://github.com/github/gitignore).

## Connecting to an existing repo from a non-empty directory
Do `git init` and `git remote add origin <repo>`. Then do `git fetch origin <branch>` to get the repo data, then do `git reset --hard origin/main` to reset to the most recent commit on the remote.

## Diff between files or branches
Do `git diff <branch or commit or revision or HEAD~x>:path/to/file <branch or commit or revision or HEAD~x>:path/to/file` to compare the same file in different branches. 

## Resetting commit history
[link](https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github)

## Changing commit author name
[link](https://stackoverflow.com/questions/3042437/how-can-i-change-the-commit-author-for-a-single-commit)

## Rebasing instead of merging
If you want to just get the newest remote without creating a merge commit, you can do `git pull --rebase`. This appends new commits ontop of your current local branch.
[link](https://stackoverflow.com/questions/2472254/when-should-i-use-git-pull-rebase)

## Faster clones
If you want a fast clone of a repo e.g. for CI purposes, you can do `git clone --filter:blob:none --depth=1 <url>`. Maybe try the two flags separately if it's too slow. It seems that `--depth=1` is the fastest.
- [git clone --filter](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---filterfilter-spec)
- [git clone --depth](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---depthdepth)
