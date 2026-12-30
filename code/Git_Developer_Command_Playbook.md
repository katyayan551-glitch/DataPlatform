# Git Developer Command Playbook

- **Purpose:** A hands-on, end-to-end Git reference from a first repository to team workflows and advanced diagnosis.
- **Platform:** macOS, `zsh`, Visual Studio Code, Git, GitHub CLI, and a personal GitHub repository.
- **Teaching style:** I explain the repository state, run the command, inspect the result, and then ask learners to repeat the operation in a disposable training repository.

> **Scope:** Git has many commands and each command has a large number of options. This playbook teaches the core commands and the options developers use most, then introduces selected advanced tools. It is not a list of every flag. I teach learners to use Git's local help before running an unfamiliar command.

## How I use this playbook

I use this as a companion to the Phase 1 trainer guide. The trainer guide lays out the course and the Dev → SIT/QA → Prod exercise. This playbook is the expanded command workbook: learners can follow the steps in sequence, then keep it as a reference.

I ask learners to use a new, synthetic project for every destructive-command exercise. Never practise `reset --hard`, `clean`, or force-pushing in a real project. Never commit passwords, tokens, private keys, production settings, or private data.

### Learning path

| Level | Focus | Learner checkpoint |
|---|---|---|
| Beginner | Understand the command line, initialize or clone, stage, commit, inspect | Make a local commit and explain what it contains |
| Working developer | Branch, sync, publish, open a pull request, resolve a conflict | Deliver a feature through a pull request |
| Confident collaborator | Stash, amend, revert, rebase, cherry-pick, tag | Choose a safe operation for a stated repository situation |
| Advanced operator | Reflog, bisect, worktrees, remotes, bundles, internals | Diagnose a broken history or reproduce a specific commit |

---

## 1. Command line and Git command basics

### 1.1 The tools I distinguish

A terminal app displays a shell. The shell interprets commands. Git and GitHub CLI are separate command-line programs that can run in the shell.

| Tool | What it does | Example |
|---|---|---|
| macOS Terminal or VS Code integrated terminal | Provides a place to enter commands | Open Terminal or choose **Terminal → New Terminal** in VS Code |
| `zsh` | The default macOS shell on current macOS releases | `pwd`, `cd`, `ls` |
| `git` | Creates and manages local Git history and exchanges commits with Git remotes | `git status`, `git commit`, `git push` |
| `gh` | Manages GitHub objects such as repositories, pull requests, issues, and workflow runs | `gh repo create`, `gh pr list` |
| `code` | Opens files and folders in Visual Studio Code | `code .` |
| `brew` | Installs command-line tools on macOS | `brew install gh` |

I explain that `git` does not create GitHub pull requests. `gh` does not replace Git's local commit and branch operations. VS Code calls Git for its Source Control features.

### 1.2 Command shape

A typical Git command has this shape:

```text
git [global options] <subcommand> [subcommand options] [path or reference]
```

For example:

```bash
git push -u origin feature/add-validation
```

- `git` starts the Git program.
- `push` is the subcommand.
- `-u` is an option meaning `--set-upstream`.
- `origin` is the remote name.
- `feature/add-validation` is the branch being published.

Short options often have a long spelling: `-u` and `--set-upstream`, `-m` and `--message`, `-p` and `--patch`. I check `git <command> -h` when unsure. Long options are often easier to teach because their meaning is visible.

### 1.3 Basic shell commands

These are shell commands, not Git commands:

| Command | Purpose |
|---|---|
| `pwd` | Print the current directory |
| `ls` / `ls -la` | List files, including hidden files with `-a` |
| `cd folder` | Move into a folder |
| `cd ..` | Move to the parent folder |
| `mkdir project-name` | Create a folder |
| `mkdir -p path/to/folder` | Create a folder and missing parent folders |
| `touch README.md` | Create an empty file if it does not exist |
| `cat README.md` | Print a text file |
| `open .` | Open the current folder in Finder |
| `clear` | Clear the terminal display |
| `which git` | Show which Git executable the shell will run |

I start with `pwd` and `ls` so learners know where they are before they run a Git command. A Git command is affected by the current working directory.

### 1.4 Discover Git commands and options

```bash
git --version
git help
git help -a
git help -g
git status -h
git push -h
man git-push
```

- `git help -a` lists available commands.
- `git help -g` lists Git concept guides.
- `git <command> -h` provides a short options page.
- `git help <command>` opens the installed manual page when available.

I teach the help commands early. Git's installed help describes the learner's installed version and is the best starting point for an unfamiliar option.

---

## 2. The Git model I teach first

### 2.1 Four states

```text
Working tree  --git add-->  Index / staging area  --git commit-->  Local repository
     ^                                                                    |
     |                         git checkout / switch                       | git push
     |                                                                    v
     +------------------------- git pull -------------------------- Remote repository
```

| Place | Meaning | Common commands |
|---|---|---|
| Working tree | Files currently present in the project folder | Edit files, `git status`, `git diff`, `git restore` |
| Index / staging area | The exact content prepared for the next commit | `git add`, `git add -p`, `git diff --staged`, `git restore --staged` |
| Local repository | Commits and references stored on this machine | `git commit`, `git log`, `git branch`, `git reflog` |
| Remote repository | Another Git repository, often hosted on GitHub | `git fetch`, `git pull`, `git push` |

Saving a file, staging it, committing it, and pushing it are four different actions. A commit records the staged snapshot. A push sends commits to a remote; it does not upload uncommitted file edits.

### 2.2 Terms learners need

| Term | Explanation |
|---|---|
| Repository | Project files plus Git's history and references |
| Commit | A saved snapshot with an ID, parent commit(s), author information, timestamp, and message |
| Branch | A movable name that points to a commit |
| `HEAD` | Git's reference to the current checkout; usually the current branch |
| Remote | A local nickname and URL for another repository |
| `origin` | A conventional remote name, not a special Git server |
| Remote-tracking branch | A local record of a remote branch, such as `origin/main`, updated by fetch |
| Upstream | The remote branch a local branch tracks by default for pull and push |
| Fetch | Download remote history and update remote-tracking references without integrating it into the checked-out branch |
| Pull | Fetch, then integrate remote changes using a configured or requested strategy |
| Push | Send local commits to a remote reference |
| Merge | Join the history of another branch into the current branch |
| Rebase | Recreate commits on a different base; new commit IDs are produced |
| Tag | A named reference to a specific commit, often used for releases |
| Conflict | Git needs a person to decide how competing edits should be combined |
| Detached `HEAD` | The checkout points directly to a commit instead of a local branch |

### 2.3 The three questions I ask before a command

1. What branch is checked out?
2. Are changes modified, staged, committed, or already pushed?
3. What will this command change: files, the index, local history, remote history, or more than one of these?

Start and finish a risky operation with:

```bash
git status -sb
git log --oneline --decorate -5
```

---

## 3. One-time setup on macOS

### 3.1 Install and verify Git

Apple's command-line developer tools normally provide Git:

```bash
xcode-select --install
git --version
```

If the installer says the tools are already installed, check `git --version` again in a new terminal.

### 3.2 Set commit identity and defaults

```bash
git config --global user.name "Your Name"
git config --global user.email "your-address@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

Use the email address that should appear in commit metadata. GitHub provides a `noreply` address for accounts that do not want a personal email shown in public commit history.

Inspect values and their origin:

```bash
git config --global --list
git config --list --show-origin
git config user.name
```

Configuration levels, from broadest to narrowest, are system, global, and repository-local. A narrower value overrides a broader one. I demonstrate `--global` for a personal laptop and `--local` when one repository needs a different setting.

Optional settings to discuss rather than copy blindly:

```bash
git config --global pull.ff only
git config --global push.autoSetupRemote true
git config --global core.editor "code --wait"
```

- `pull.ff only` makes an ordinary `git pull` stop when a fast-forward is impossible. The learner then chooses how to integrate divergent work.
- `push.autoSetupRemote true` can set an upstream automatically on a first push. I still teach `git push -u` so learners understand the tracking relationship.
- `core.editor` configures an editor for Git operations that need one. `code --wait` is convenient if the `code` launcher is installed.

### 3.3 Install and authenticate GitHub CLI

Install GitHub CLI with Homebrew if it is not already installed:

```bash
brew install gh
gh --version
gh auth login
gh auth status
```

I choose GitHub.com and use the browser-based sign-in option. During login, choose either HTTPS or SSH for Git operations. The explicit forms are `gh auth login --git-protocol https` and `gh auth login --git-protocol ssh`; use one protocol for the workshop. The SSH option can offer to create or upload a key when no suitable key is found.

If Git is not using the GitHub CLI credential helper after sign-in, run:

```bash
gh auth setup-git
git config --global --get-regexp credential
```

Git credentials are handled by the credential helper and sign-in flow; never paste a token into a command that will be saved in shell history. For manual SSH-key setup on macOS, follow GitHub's [SSH key instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

### 3.4 Enable the VS Code launcher

In VS Code, open the Command Palette with `Cmd+Shift+P`, run **Shell Command: Install 'code' command in PATH**, restart the terminal, and confirm:

```bash
code --version
code .
```

`code .` opens the current directory in VS Code.

### 3.5 GitHub CLI examples

GitHub CLI (`gh`) manages GitHub-hosted objects. It uses the account established by `gh auth login`.

```bash
gh repo view --web
gh pr list --state open
gh pr view 42
gh pr checkout 42
gh pr checks 42
gh run list
gh run view RUN_ID
gh run watch RUN_ID
```

I use `gh pr checkout` to fetch a pull request branch for local review and `gh run watch` to follow a workflow run. The numeric pull request and run IDs are examples; learners replace them with IDs from their repository.

---

## 4. Create a local repository from scratch

I use one project named `git-practice` throughout this playbook. The examples are content-neutral and can hold Python, SQL, notebooks, or documentation.

### 4.1 Make the project folder and starter files

```bash
mkdir -p ~/training/git-practice
cd ~/training/git-practice
mkdir -p src tests
touch README.md .gitignore
```

Edit `README.md` in VS Code and add a short description. Add this to `.gitignore`:

```gitignore
.DS_Store
.env
.venv/
__pycache__/
*.py[cod]
```

A `.gitignore` prevents Git from showing matching untracked files as candidates for staging. It does not remove files that are already tracked. Never put credentials in the repository, even if `.env` is ignored.

### 4.2 Initialize, inspect, and create the first commit

```bash
git init -b main
git status
git add README.md .gitignore
git status
git diff --staged
git commit -m "Initialize Git practice project"
git log --oneline --decorate
```

I explain each result:

1. `git init -b main` creates a repository with a first branch called `main`.
2. `git add` copies the selected content into the index.
3. `git diff --staged` shows exactly what the next commit will include.
4. `git commit` saves the staged snapshot in local history.
5. `git log` confirms the commit exists.

If `git init -b main` is not supported by an unusually old Git installation, run `git init`, then `git branch -M main` before making the first commit.

### 4.3 Connect it to an empty GitHub repository

First create an empty repository named `git-practice` on GitHub. For this free workshop, public synthetic training code is appropriate. I do not put confidential or employer-owned content in a public personal repository.

Then connect and publish:

```bash
git remote add origin https://github.com/USERNAME/git-practice.git
git remote -v
git push -u origin main
```

Replace `USERNAME` with the account name. `origin` is a local alias. `-u` is short for `--set-upstream`; Git records `origin/main` as the upstream of local `main` so future `git push` and `git pull` can omit some arguments.

GitHub CLI can create a remote, attach it to the current local repository, and publish the current branch:

```bash
gh repo create git-practice --public --source=. --remote=origin --push
```

Use one remote creation route, not both. If the remote has already been created and `origin` added, do not run the command that creates another repository.

### 4.4 Clone an existing repository instead

A clone creates the local repository and sets up its default remote:

```bash
git clone https://github.com/USERNAME/git-practice.git
cd git-practice
code .
```

GitHub CLI alternative:

```bash
gh repo clone USERNAME/git-practice
```

I teach the distinction this way: use `git init` when starting from a local folder; use `git clone` when a remote repository already exists. Do not initialize a clone again.

---

## 5. The daily edit, stage, commit loop

### 5.1 Inspect before staging

```bash
git status
git status -sb
git diff
git diff -- README.md
```

`git diff` shows unstaged tracked-file changes. Untracked files do not appear in a normal diff until staged.

### 5.2 Stage the intended content

```bash
git add README.md
git add src/
git add -A
git add -u
git add -p
```

| Command | Meaning |
|---|---|
| `git add FILE` | Stage one named file |
| `git add DIR/` | Stage changes beneath a directory |
| `git add -A` | Stage tracked changes and new untracked files across the working tree |
| `git add -u` | Stage modifications and deletions of tracked files; leave new untracked files unstaged |
| `git add -p` | Select individual change hunks interactively |

Before a commit:

```bash
git diff --staged
git status -sb
```

If the wrong file is staged, unstage it without discarding its edits:

```bash
git restore --staged path/to/file
```

### 5.3 Commit with a useful message

```bash
git commit -m "Add validation for empty input"
```

I teach messages that say what the commit changes, in a short imperative phrase. A commit should usually contain a coherent change, not unrelated edits.

`git commit -am "Update tracked file"` stages tracked modifications and deletions before committing. It does not include new untracked files. I use explicit `git add` in beginner exercises because it makes the staging step visible.

Inspect the result:

```bash
git show --stat --oneline HEAD
git show --format=fuller HEAD
```

### 5.4 Amend the most recent local commit

```bash
git add path/to/fix
git commit --amend
```

To keep the current message:

```bash
git commit --amend --no-edit
```

Amend creates a replacement commit with a new ID. Use it for unpublished local commits. If a commit is already shared, coordinate with collaborators before rewriting it.

---

## 6. Inspect history and compare changes

### 6.1 Useful history views

```bash
git log
git log --oneline
git log --oneline --graph --decorate --all
git log --stat
git log -p -3
git show HEAD
git show COMMIT_ID
```

| Option | What it changes |
|---|---|
| `--oneline` | Compact one-line entries |
| `--graph` | Draw branch and merge relationships in text |
| `--decorate` | Show branch and tag names next to commits |
| `--all` | Include commits reachable from all refs, not only the current branch |
| `--stat` | Show file-change summaries |
| `-p` | Show patches |
| `-3` | Limit output to the last three commits |

### 6.2 Compare working tree, index, and commits

```bash
git diff                       # working tree compared with the index
git diff --staged              # index compared with HEAD
git diff HEAD                  # working tree and index compared with HEAD
git diff main..feature/search  # compare two commit tips
git diff --name-only main..feature/search
git diff --check               # find whitespace errors in a patch
```

The dots in a diff command describe commit endpoints. For branch-to-branch review, a common alternative is:

```bash
git diff main...feature/search
```

The three-dot form finds the branches' common ancestor and compares that ancestor to the second branch. I teach the two-dot and three-dot forms carefully because they answer different questions.

### 6.3 Read a commit reference

```bash
HEAD             # current checkout
a1b2c3d          # abbreviated commit ID, if unique
HEAD~1           # first parent of HEAD
HEAD~3           # three first-parent steps before HEAD
HEAD^            # first parent of a commit
HEAD^2           # second parent of a merge commit
main             # local branch tip
origin/main      # last fetched remote-tracking tip
```

A branch name is a movable reference. A commit ID identifies a specific commit. Refs like `HEAD~1` are convenient for local examples, but I verify the resulting commit with `git show` before using it in a destructive operation.

---

## 7. Branches from local work to pull request

### 7.1 Inspect and create a branch

```bash
git branch
git branch -a
git switch main
git pull --ff-only origin main
git switch -c feature/add-readme-example
```

`git switch -c NAME` creates the branch from the current commit and switches to it. Creating branches from an up-to-date base reduces avoidable merge conflicts.

To create from an explicit ref:

```bash
git switch -c feature/add-readme-example origin/main
```

### 7.2 Make, commit, and publish a branch

```bash
# Edit a file in VS Code
git status -sb
git diff
git add README.md
git diff --staged
git commit -m "Add repository workflow example"
git push -u origin feature/add-readme-example
```

After the first push, the branch has an upstream. Later, from this branch, `git push` is enough.

### 7.3 Create and inspect a GitHub pull request

```bash
gh pr create --base main --head feature/add-readme-example --title "Add repository workflow example" --body "Explain the new example and how it was checked."
gh pr status
gh pr view --web
gh pr checks
```

I ask learners to check the base branch and read the diff before requesting review. A pull request is a hosting-platform review workflow; Git itself has branches and commits but no built-in PR object.

When review feedback requires code changes, edit the same branch, commit, and push:

```bash
git add README.md
git commit -m "Clarify the workflow example"
git push
```

The PR updates when the branch is pushed. After review and required checks pass, merge it in the GitHub UI or use the merge method selected for the repository. For example, if the repository requires squash merges:

```bash
gh pr merge 42 --squash --delete-branch
```

If the repository uses a merge commit or rebase merge, choose `--merge` or `--rebase` instead. The repository's allowed merge methods decide which option is valid.

### 7.4 Finish the feature and refresh local `main`

After the PR is merged:

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/add-readme-example
git push origin --delete feature/add-readme-example
```

Delete the remote branch only when the team no longer needs it. A hosting service may also delete it from the PR page.

### 7.5 Branch commands and short forms

| Command | Meaning |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -vv` | Show upstream information and ahead/behind counts |
| `git switch BRANCH` | Switch to an existing branch |
| `git switch -c BRANCH` | Create and switch to a branch |
| `git branch -m NEW_NAME` | Rename the current branch |
| `git branch -d BRANCH` | Delete a branch Git considers merged |
| `git branch -D BRANCH` | Force-delete a local branch; may discard access to unmerged work |
| `git switch -C BRANCH START` | Create or reset a branch and switch; potentially destructive |

The older `git checkout` command still works. I teach `git switch` for branches and `git restore` for file restoration because their roles are clearer. Learners will still see `git checkout` in older instructions.

---

## 8. Remotes, fetch, pull, push, and upstreams

### 8.1 Manage remotes

```bash
git remote -v
git remote add origin https://github.com/USERNAME/git-practice.git
git remote show origin
git remote rename origin github
git remote set-url github git@github.com:USERNAME/git-practice.git
git remote remove github
```

- A remote has a name and one or more URLs.
- Renaming or removing a remote does not delete the hosted repository or local commits.
- HTTPS and SSH are transport/authentication choices. Use the method already configured for the account.

### 8.2 Fetch before integrating

```bash
git fetch origin
git fetch --all
git fetch --all --prune
git branch -r
git log --oneline --graph --decorate --all -12
```

`fetch` updates remote-tracking refs such as `origin/main`; it does not move the current branch or overwrite working files. `--prune` removes local remote-tracking names for branches that no longer exist on the server. It does not delete local branches.

### 8.3 Pull strategy examples

```bash
git pull
git pull --ff-only origin main
git pull --rebase origin main
git pull --no-rebase origin main
```

| Form | What I teach |
|---|---|
| `git pull` | Fetch then integrate using the repository's configured pull strategy |
| `git pull --ff-only` | Advance only when the current branch is an ancestor of the fetched branch; otherwise stop |
| `git pull --rebase` | Replay unshared local commits on top of the fetched branch |
| `git pull --no-rebase` | Request merge-based integration |

For an explicit classroom workflow, I prefer `git fetch` followed by a deliberate `git merge` or `git rebase`. The exact pull strategy is a team choice; I do not assume every repository uses the same default.

### 8.4 Push forms and options

```bash
git push
git push origin main
git push -u origin feature/add-readme-example
git push --set-upstream origin feature/add-readme-example
git push --dry-run origin main
git push --tags origin
git push origin --delete feature/old-demo
git push --force-with-lease
```

| Form or option | Meaning |
|---|---|
| `git push` | Send the current branch to its configured upstream |
| `git push origin main` | Send local `main` to branch `main` on `origin` |
| `-u` / `--set-upstream` | Push and record the remote branch as upstream for later commands |
| `--dry-run` | Preview the proposed push without updating the remote |
| `--tags` | Push all local tags to the remote |
| `--delete BRANCH` | Delete a named remote branch |
| `--force-with-lease` | Rewrite a remote ref only if it still matches the expected remote state; still a history rewrite |
| `--force` / `-f` | Overwrite a remote ref without the lease protection; avoid on shared branches |

**Important:** `git push -ff` is not a normal Git option for “fast-forward only.” Fast-forward-only options are used with integration commands, such as `git pull --ff-only` and `git merge --ff-only`. A push is normally rejected when it would discard remote commits; inspect the remote before deciding what to do.

I never teach `--force` as the routine fix for a rejected push. First fetch, inspect the graph, and integrate the remote work. If a coordinated, unpublished branch must be rewritten, `--force-with-lease` is safer than `--force`, but it can still replace history other people use.

### 8.5 What upstream tracking changes

Without an upstream, Git may ask where to push or pull. Set one on the first push:

```bash
git push -u origin feature/my-work
git branch -vv
```

Afterwards, `git push` and `git pull` use the tracked remote and branch by default. The remote nickname does not need to be `origin`; it is simply conventional.

---

## 9. Merge, rebase, and conflict resolution

### 9.1 Merge options

I switch to the target branch before merging:

```bash
git switch main
git merge feature/add-readme-example
```

| Command | Result |
|---|---|
| `git merge BRANCH` | Integrate the named branch; Git may fast-forward or make a merge commit |
| `git merge --ff-only BRANCH` | Integrate only when a fast-forward is possible |
| `git merge --no-ff BRANCH` | Make a merge commit even when a fast-forward could be used |
| `git merge --squash BRANCH` | Prepare the combined content without recording the source branch as a merged parent; a separate commit is still required |
| `git merge --abort` | Stop an in-progress merge and return to its prior state when possible |

A fast-forward moves the target branch pointer ahead without creating a merge commit. A merge commit records the point where two histories joined. The team's history policy determines which shape to prefer.

### 9.2 Rebase a private feature branch

```bash
git switch feature/add-readme-example
git fetch origin
git rebase origin/main
```

If a conflict appears, resolve the file, stage the resolution, then continue:

```bash
git add path/to/resolved-file
git rebase --continue
```

Abort the current rebase if the plan is wrong:

```bash
git rebase --abort
```

Rebase replays commits and gives them new IDs. I use it to update a private feature branch when the team wants a linear story. I do not casually rebase commits already shared with other developers.

Interactive rebase for the last three local commits:

```bash
git rebase -i HEAD~3
```

Common actions in the editor are `pick`, `reword`, `squash`, `fixup`, `edit`, and `drop`. I use this only on commits that have not been shared, unless everyone affected has coordinated the rewrite.

### 9.3 Resolve a merge conflict

1. Run `git status` and read which files are conflicted.
2. Open each file in VS Code's Merge Editor or normal editor.
3. Compare both versions and produce the intended final content.
4. Remove conflict markers and save the file.
5. Run tests or inspect the result.
6. Stage the resolved file.
7. Finish the merge or rebase using the command appropriate to the operation.

Git conflict markers look like this while a file is unresolved:

```text
<<<<<<< HEAD
content from the checked-out side
=======
content from the other side
>>>>>>> feature/branch-name
```

The labels can differ in rebase and merge contexts. I teach learners to read the actual file and operation status rather than trusting a button label without review.

During a merge, after all conflicts are staged:

```bash
git status
git commit
```

During a rebase, use `git rebase --continue`. To cancel a merge use `git merge --abort`; to cancel a rebase use `git rebase --abort`.

### 9.4 Compare UI and CLI in VS Code

| Git operation | VS Code location |
|---|---|
| Check current branch and changes | Source Control view and status bar |
| Inspect unstaged/staged diff | Select a changed file in Source Control |
| Stage / unstage | `+` / `-` beside a file or hunk |
| Commit | Message box and **Commit** action |
| Create / switch branch | Select branch name in status bar; use branch actions |
| Publish branch | **Publish Branch** action |
| Fetch / pull / push | Source Control **…** menu or status bar sync controls |
| Resolve conflict | Merge Editor or conflict actions in the file |
| Stash | Source Control **…** menu where offered; terminal commands remain consistent across versions |

I demonstrate one operation in the UI and its Git command. UI labels may change across VS Code releases. I check the teaching machine before class and keep the CLI as the repeatable reference.

---

## 10. Stash unfinished work

A stash saves selected uncommitted changes so the working tree can be cleared temporarily. It is a short-lived convenience, not a backup and not a substitute for a meaningful commit.

```bash
git stash push -m "WIP: validation example"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}
git stash pop stash@{0}
git stash drop stash@{0}
```

| Command | Effect |
|---|---|
| `git stash push -m "message"` | Save tracked working-tree and staged changes with a label |
| `git stash push -u -m "message"` | Also include untracked files |
| `git stash push -a -m "message"` | Include untracked and ignored files; use carefully |
| `git stash push -p` | Interactively choose hunks to stash |
| `git stash list` | List saved stashes |
| `git stash show -p` | Show a stash patch |
| `git stash apply` | Apply changes and keep the stash entry |
| `git stash pop` | Apply and remove the entry if it applies successfully |
| `git stash branch NEW_BRANCH stash@{0}` | Create a branch from the stash's original base and apply it |
| `git stash drop stash@{0}` | Remove one stash entry |
| `git stash clear` | Remove every stash entry; destructive |

I teach `apply`, inspect, then `drop` before teaching `pop`. By default, untracked files are left behind; use `-u` when the new files belong in the stash. Check `git status` before switching branches.

---

## 11. Undo and recovery: choose the right layer

I use a disposable repository and ask what state needs to change: working tree, index, local branch history, or shared history.

### 11.1 Unstage but keep the edit

```bash
git restore --staged README.md
```

This removes the file from the index but leaves its working-tree edits in place.

### 11.2 Discard unstaged edits to a file

```bash
git restore README.md
```

This replaces the working copy from the index and discards unstaged edits to that file. Preview with `git diff -- README.md` first.

Restore a file from a particular commit:

```bash
git restore --source=HEAD~1 -- README.md
```

Stage the restored result if it should become a new commit:

```bash
git add README.md
git commit -m "Restore earlier README content"
```

### 11.3 Reset the current branch pointer

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

| Mode | Branch pointer | Index | Working tree |
|---|---|---|---|
| `--soft` | Moves back | Keeps staged content | Keeps file content |
| `--mixed` | Moves back | Resets staging area | Keeps file content as unstaged edits |
| `--hard` | Moves back | Resets staging area | Replaces tracked files and discards edits after the target |

`--mixed` is the default when no mode is provided. `--hard` is destructive. Do not run it until the learner has inspected and saved anything they need. It does not remove untracked files; `git clean` is a separate command.

### 11.4 Revert a shared commit

```bash
git revert COMMIT_ID
git revert --no-edit COMMIT_ID
```

`git revert` records a new commit that reverses an earlier commit's change. It preserves the shared history and is generally the right teaching choice when a published change needs to be backed out.

For a merge commit, Git needs to know which parent is the mainline:

```bash
git revert -m 1 MERGE_COMMIT_ID
```

I explain the parent choice before demonstrating this; selecting the wrong parent can reverse the wrong side of the merge.

### 11.5 Remove untracked files carefully

```bash
git clean -n
git clean -nd
git clean -fd
```

`-n` previews; `-d` includes untracked directories; `-f` performs deletion. `git clean -fd` permanently deletes untracked files and directories. Do not use `-x` casually because it also removes ignored files such as local environments.

### 11.6 Recover a lost commit with reflog

```bash
git reflog --date=local
git show COMMIT_ID
git branch recovery/restore-work COMMIT_ID
```

The reflog records recent local movements of `HEAD` and references. If a commit disappeared from the branch after reset or rebase, find its ID in the reflog, inspect it, and create a recovery branch. Reflogs are local and expire; they are not a remote backup.

### 11.7 Safety decision table

| Situation | Preferred starting point |
|---|---|
| Wrong file staged | `git restore --staged FILE` |
| Uncommitted edit should be discarded | Inspect diff, then `git restore FILE` |
| Need to undo a published commit | `git revert COMMIT_ID` |
| Need to amend a private last commit | `git commit --amend` |
| Need to move back a private branch and keep edits | `git reset --soft` or `--mixed` |
| Need to locate a recent lost commit | `git reflog`, inspect, then create a recovery branch |
| Secret was committed or pushed | Revoke/rotate the secret immediately, then coordinate history cleanup |

Removing a secret from the latest file does not make an exposed secret safe. Rotate it first.

---

## 12. Cherry-pick, tags, and release markers

### 12.1 Apply one commit to another branch

```bash
git switch release/1.0
git cherry-pick COMMIT_ID
```

Cherry-pick creates a new commit on the current branch with the selected change. It is useful for a carefully selected fix, not as a replacement for a consistent promotion process.

If conflicts occur:

```bash
git status
git add path/to/resolved-file
git cherry-pick --continue
```

Cancel it with:

```bash
git cherry-pick --abort
```

### 12.2 Create and publish tags

```bash
git tag
git tag -a v1.0.0 -m "Training release 1.0.0"
git show v1.0.0
git push origin v1.0.0
git push --follow-tags origin main
```

- An annotated tag stores a message and tag metadata; use it for a release marker.
- `git push origin v1.0.0` publishes one tag.
- `--follow-tags` pushes annotated tags reachable from the commits being pushed.
- `git push --tags` pushes every local tag, which may be broader than intended.

Delete a local tag with `git tag -d v1.0.0`. To remove a published tag, coordinate with the team, then use `git push origin --delete v1.0.0`.

A tag identifies a commit; it is not itself a deployment.

---

## 13. Advanced collaboration and diagnosis

### 13.1 Find who changed a line

```bash
git blame -L 10,30 src/module.py
git log --follow -- path/to/file
git log -S"unique text" --oneline --all
```

- `git blame` shows the commit last responsible for each line in the current file.
- `git log --follow -- FILE` follows a path through a rename in common cases.
- `git log -S"text"` searches commits that changed the count of a string.

Blame is a history aid, not a tool for assigning fault. I teach learners to follow the commit context with `git show`.

### 13.2 Find the commit that introduced a problem with bisect

```bash
git bisect start
git bisect bad
git bisect good KNOWN_GOOD_COMMIT
```

Git checks out a midpoint commit. Test it, then mark it:

```bash
git bisect good
git bisect bad
```

Repeat until Git identifies the first bad commit, then return to the original checkout:

```bash
git bisect reset
```

If a repeatable test command can identify good and bad states, `git bisect run COMMAND` can automate the search. Use a command with a clear zero/nonzero exit status.

### 13.3 Work on two branches in separate folders with worktrees

```bash
git worktree list
git worktree add ../git-practice-hotfix hotfix/urgent-fix
git worktree add -b feature/new-docs ../git-practice-docs main
git worktree remove ../git-practice-docs
git worktree prune
```

A worktree is another working directory attached to the same local repository. Worktrees share commit history and refs, but each has its own checked-out files. A local branch cannot be checked out in two worktrees at the same time. Remove a worktree only after checking for uncommitted work.

### 13.4 Repeat conflict resolutions with rerere

```bash
git config --local rerere.enabled true
git config --local rerere.autoupdate false
```

`rerere` records how a conflict was resolved and can reuse that resolution if Git encounters the same conflict again. I introduce this as an advanced team convenience and ask learners to inspect its proposed resolution before completing an operation.

### 13.5 Share a repository bundle without a server

```bash
git bundle create ../git-practice.bundle --all
git bundle verify ../git-practice.bundle
git clone ../git-practice.bundle git-practice-copy
```

A bundle is a portable Git file containing selected refs and reachable history. It can help move history across an offline boundary. Check which refs were included; a bundle is not a backup of uncommitted work or local configuration.

### 13.6 Submodules, at a glance

A submodule records a specific commit of another repository at a path inside the parent repository. It does not automatically track the dependency's latest branch tip.

```bash
git submodule add https://github.com/ORG/DEPENDENCY.git vendor/dependency
git submodule status
git submodule update --init --recursive
git submodule update --remote
```

I teach `--remote` as a deliberate update action because it changes the checked-out dependency commit and should be reviewed in the parent repository. A regular clone may need `git submodule update --init --recursive` to populate submodule working directories.

---

## 14. Git configuration and conventions

### 14.1 Inspect, set, and remove configuration

```bash
git config --list --show-origin
git config --global user.name
git config --local pull.ff only
git config --unset --local pull.ff
```

`--system`, `--global`, and `--local` select configuration scope. When reading a setting, `--show-origin` helps find which file supplied the value.

### 14.2 Useful aliases

```bash
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.st "status -sb"
git lg
git st
```

An alias shortens a command; it does not change Git's underlying behavior. I keep workshop commands explicit at first and show aliases after learners know the full command.

### 14.3 `.gitattributes` and line endings

A repository can declare consistent handling for text files. One common starter file is:

```gitattributes
* text=auto eol=lf
```

`.gitattributes` is committed project policy. `core.autocrlf` is a per-user configuration choice. I avoid mixing competing line-ending rules without explaining which rule is authoritative.

### 14.4 Hooks

Git hooks are scripts run at repository events such as committing or receiving a push. Local hooks can help catch problems early, but they are not a complete team policy: a developer can change local hook files and ordinary Git hooks are not automatically cloned as active hooks. Use server-side protections and CI for shared enforcement.

---

## 15. Git internals for an expert-level mental model

Most developers can use Git without memorizing internals. I introduce the object model so advanced learners can reason about IDs, branches, and recovery.

### 15.1 Four object types

| Object | Stores |
|---|---|
| Blob | File content, without its path name |
| Tree | A directory snapshot: names, modes, and object references |
| Commit | A tree, parent commit references, metadata, and a message |
| Tag object | Metadata for an annotated tag and its target |

A commit ID is derived from the commit object's content and references. Changing a commit's tree, parent, metadata, or message creates a different object ID. This is why amend and rebase produce new commit IDs.

### 15.2 Inspect objects and refs

```bash
git rev-parse HEAD
git cat-file -t HEAD
git cat-file -p HEAD
git ls-tree HEAD
git ls-files --stage
git show-ref --heads --tags
git count-objects -vH
```

- `git rev-parse` resolves a reference to an object ID.
- `git cat-file -t` prints an object type.
- `git cat-file -p` prints a readable representation of an object.
- `git ls-tree` inspects a tree at a commit.
- `git ls-files --stage` inspects index entries.
- `git show-ref` lists local refs.
- `git count-objects` reports local object storage information.

I present these as read-only inspection tools. The common commands developers use every day are often called Git's porcelain interface; lower-level object and index commands are plumbing.

### 15.3 HEAD, refs, and remote-tracking state

- `HEAD` usually names the current local branch.
- A local branch points to the latest commit on that line of work.
- A tag points to a release commit or annotated tag object.
- `origin/main` is a local reference updated by fetch; it is not a live network query.
- The index represents the next commit's content.

This model explains why `git fetch` can update `origin/main` without changing local `main`, and why staging a file changes the index before a commit exists.

---

## 16. Three-repository promotion command example

This section connects Git mechanics to the Dev → SIT/QA → Prod repository exercise in the trainer guide. It assumes three empty GitHub repositories were created and seeded with a common initial history. In real delivery systems, one source repository with separate deployment targets is often simpler; this exercise makes repository boundaries visible for teaching.

### 16.1 Add remotes

From the local clone of the development repository, inspect existing remotes first:

```bash
git remote -v
```

If `origin` already points to `sample-app-dev`, rename it before adding the other destinations:

```bash
git remote rename origin dev
git remote add sit https://github.com/USERNAME/sample-app-sit.git
git remote add prod https://github.com/USERNAME/sample-app-prod.git
git remote -v
```

If no remote exists yet, add all three:

```bash
git remote add dev https://github.com/USERNAME/sample-app-dev.git
git remote add sit https://github.com/USERNAME/sample-app-sit.git
git remote add prod https://github.com/USERNAME/sample-app-prod.git
git remote -v
```

Use one of these paths so the remote name `dev` is not added twice.

### 16.2 Promote a verified development commit to SIT

After a feature PR has merged into `dev/main` and CI passes:

```bash
git fetch --all --prune
git switch -c promote/sit-v1.0.0 sit/main
git merge --no-ff dev/main -m "Promote v1.0.0 from Dev to SIT"
git push -u sit promote/sit-v1.0.0
```

Open a pull request in `sample-app-sit` from `promote/sit-v1.0.0` to `main`. Inspect the diff and required checks, run SIT/QA validation, then merge the PR.

### 16.3 Promote the accepted SIT state to Prod

After SIT validation succeeds:

```bash
git fetch --all --prune
git switch -c promote/prod-v1.0.0 prod/main
git merge --no-ff sit/main -m "Promote v1.0.0 from SIT to Prod"
git push -u prod promote/prod-v1.0.0
```

Open a PR in `sample-app-prod` from `promote/prod-v1.0.0` to `main`. Merge only after checks and the planned review are complete. The promotion branches preserve the target repository's own mainline and provide a reviewable diff.

If Git reports unrelated histories or a conflict that learners cannot explain, stop. Check that the repositories were seeded from a common starting commit and that the correct remote branches were fetched. Do not reach for `--allow-unrelated-histories` as a shortcut.

---

## 17. Troubleshooting patterns

| Symptom | Inspect first | Likely next step |
|---|---|---|
| `git: command not found` | `which git`, `git --version` | Install/repair Apple's command-line tools and restart the terminal |
| `code: command not found` | `code --version` | Install the VS Code shell command in PATH, then open a new terminal |
| Git uses the wrong name/email | `git config --list --show-origin` | Set the appropriate global or repository-local identity |
| Push says no upstream | `git branch -vv` | Publish with `git push -u origin BRANCH` |
| Push is rejected as non-fast-forward | `git fetch`, inspect `git log --graph --all` | Integrate remote work deliberately; do not force-push to bypass the rejection |
| Pull asks how to reconcile divergent branches | `git status`, inspect local and remote commits | Choose the team's merge, rebase, or fast-forward-only policy explicitly |
| Branch switch is blocked by local edits | `git status`, `git diff` | Commit, stash, or safely finish the edits first |
| A file is staged by mistake | `git diff --staged` | `git restore --staged FILE` |
| A conflict remains | `git status`, search file for `<<<<<<<` | Resolve content, stage it, and continue the active merge/rebase/cherry-pick |
| A stash missed a new file | `git status`, `git stash list` | The default stash omitted untracked files; consider `git stash push -u` |
| Learner is in detached HEAD | `git status`, `git branch --show-current` | If needed, preserve work with `git switch -c recovery/my-work` |
| A local commit disappeared | `git reflog`, `git show COMMIT_ID` | Create a branch at the recovered commit |
| A secret was pushed | Treat the value as compromised | Revoke/rotate immediately, then coordinate removal from history |

A calm troubleshooting routine is: stop, inspect status, inspect the graph, identify which layer changed, then choose one command. Avoid stacking corrective commands when the current state is unclear.

---

## 18. Guided labs and capstone

### Lab A — first commit

1. Create `git-practice` and initialize it on `main`.
2. Add a README and `.gitignore`.
3. Stage only the intended files.
4. Inspect the staged diff.
5. Commit and inspect the log.
6. Explain the four repository states from Section 2.

### Lab B — branch, push, pull request

1. Update local `main` with `git pull --ff-only`.
2. Create `feature/add-example`.
3. Make one focused change and commit it.
4. Publish with `git push -u origin feature/add-example`.
5. Open a PR using `gh pr create` or the GitHub web UI.
6. Push a follow-up commit after review feedback.
7. Merge the PR, update local `main`, and clean up the branch.

### Lab C — stash and conflict

1. Make an unfinished change and stash it with a message.
2. Switch branch, make a separate commit, and return to the original branch.
3. Apply the stash and inspect the resulting changes.
4. In a disposable repository, make two branches edit the same line differently.
5. Merge and resolve the conflict manually.
6. Explain the difference between `stash apply` and `stash pop`, and between merge and rebase continuation commands.

### Lab D — recovery decisions

In a throwaway repository only:

1. Stage a file by mistake and unstage it.
2. Create a commit and amend its message before publishing.
3. Revert a published practice commit.
4. Create an extra commit, move the branch back, then locate the commit using `git reflog`.
5. Explain when to use `restore`, `reset`, `revert`, and `reflog`.

### Advanced capstone

Learners start from the same common base in three public training repositories. They must:

1. Create and publish a feature branch.
2. Open a PR and pass CI.
3. Promote the merged Dev state into SIT through a promotion branch and PR.
4. Record a SIT validation outcome.
5. Promote the accepted SIT state to Prod through a second promotion branch and PR.
6. Create a release tag for the final commit.
7. Explain which Git command changed local files, which changed refs, and which sent commits to a remote.
8. Demonstrate one safe recovery operation and describe one command they would avoid in shared history.

---

## 19. Command quick reference

### Inspect

```bash
git status -sb
git diff
git diff --staged
git log --oneline --graph --decorate --all
git show COMMIT_ID
git reflog
```

### Stage and commit

```bash
git add FILE
git add -p
git restore --staged FILE
git commit -m "Describe the change"
git commit --amend
```

### Branch

```bash
git switch main
git switch -c feature/name
git branch -vv
git branch -d feature/name
```

### Remote sync

```bash
git fetch --all --prune
git pull --ff-only origin main
git push -u origin feature/name
git push --dry-run origin main
```

### Integrate and recover

```bash
git merge --ff-only feature/name
git merge --no-ff feature/name
git rebase origin/main
git stash push -u -m "WIP"
git stash apply stash@{0}
git restore -- FILE
git revert COMMIT_ID
```

### Release and diagnostics

```bash
git tag -a v1.0.0 -m "Release 1.0.0"
git push origin v1.0.0
git blame path/to/file
git bisect start
git worktree list
git help <command>
```

---

## 20. Reading map and references

The attached Pro Git PDF is version 2.1.450, dated May 25, 2026. Its text and chapter structure informed the sequence of this guide. The PDF identifies its license as **Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported**; it is not public domain. This playbook uses original explanations and examples and links learners to the source chapters for deeper study.

### Suggested Pro Git chapter sequence

| Playbook topic | Pro Git reading |
|---|---|
| Version control and command line | [The Command Line](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line) (book pp. 10–25) |
| Initialize and clone | [Getting a Git Repository](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) (book pp. 26–28) |
| Stage, commit, and inspect | [Recording Changes](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) · [Viewing History](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) (book pp. 28–45) |
| Undo and remote operations | [Undoing Things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things) · [Working with Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) (book pp. 46–55) |
| Branch, merge, remote branch, rebase | [Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) · [Remote Branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches) · [Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) (book pp. 63–104) |
| Interactive staging, stash, history repair, bisect | [Interactive Staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging) · [Stashing and Cleaning](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning) · [Reset Demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified) · [Debugging with Git](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git) (book pp. 218–317) |
| Configuration, attributes, hooks | [Git Configuration](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration) (book pp. 336–366) |
| Objects and refs | [Git Internals](https://git-scm.com/book/en/v2/Git-Internals) (book pp. 414–452) |
| Command index | Appendix C: Git Commands (book pp. 478–492) and the [Git command reference](https://git-scm.com/docs) |

### Official references

- [Pro Git online book](https://git-scm.com/book/en/v2/)
- [Pro Git license](https://creativecommons.org/licenses/by-nc-sa/3.0/)
- [Git command reference](https://git-scm.com/docs)
- [GitHub CLI manual](https://cli.github.com/manual/)
- [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login)
- [GitHub SSH key setup for macOS](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [Visual Studio Code source control](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [Visual Studio Code branches and worktrees](https://code.visualstudio.com/docs/sourcecontrol/branches-worktrees)

---

## Instructor closing message

I close with this principle: Git records the history of change, the index selects what the next commit contains, branches let us develop independently, and remotes let us share commits. A strong Git developer does not just memorize commands. They inspect the repository state, choose the operation that matches that state, understand the effect, and verify the result.
