# Git, GitHub, Visual Studio Code, and CI/CD — Phase 1 Trainer Guide

**Platform:** Windows (PowerShell) and macOS (zsh) · Visual Studio Code · Git · GitHub Free<br>
**Delivery style:** Instructor-led demonstrations followed by guided hands-on labs<br>
**Primary outcome:** I teach learners to create and manage Git repositories, work with branches, collaborate through pull requests, use Git from both the VS Code interface and the terminal, and understand how a CI/CD workflow validates and promotes code across environments.

---

## 1. Course purpose and approach

I designed this course to teach Git and CI/CD from the ground up through a small, practical project. I guide you from version-control concepts and the command line into the Git features built into Visual Studio Code. We use PowerShell on Windows and zsh on macOS, while keeping VS Code as our shared editor. Together, we create a local repository, connect it to GitHub, work with branches and pull requests, and finish by using GitHub Actions to validate and promote changes.

I keep Phase 1 independent of paid cloud infrastructure. We use Git, Visual Studio Code, GitHub Free, GitHub CLI and GitHub Actions with public training repositories, so the workshop can use free branch rules and Actions without a paid subscription. I use a small Python project to make automated testing visible; you can apply the same Git workflow to SQL, notebooks, configuration files and data-engineering projects. I use synthetic examples only and never publish company code, private data or credentials.

### 1.1 Learning outcomes

By the end of Phase 1, you will be able to:

1. Explain Git, GitHub, version control, repositories, commits, branches, remotes, staging, merges, pull requests, CI, CD, pipelines, runners, artifacts, and environments.
2. Distinguish the Windows PowerShell and macOS zsh shells from Git CLI, GitHub CLI, the VS Code command-line launcher, package managers, and future platform CLIs.
3. Configure Git on Windows or macOS and authenticate to GitHub without embedding credentials in commands or source files.
4. Create a repository using the GitHub website, GitHub CLI, and VS Code; initialise and clone a local repository.
5. Perform common Git operations through the VS Code Source Control interface and through terminal commands.
6. Create, switch, publish, merge, and delete branches using both the UI and the CLI.
7. Stage selected changes, commit, fetch, pull, push, resolve conflicts, stash work, revert changes, reset commits, and recover from common mistakes.
8. Open and merge pull requests and explain why pull requests are useful for review and controlled promotion.
9. Apply repository rules and branch protection to prevent uncontrolled changes to important branches.
10. Create a basic GitHub Actions workflow that runs tests automatically and understand how a deployment job can be gated by an environment.
11. Demonstrate controlled promotion from development to SIT/QA and then to production.
12. Explain how the repository, branching, YAML, CLI and CI/CD skills from Phase 1 will carry into a later Databricks bundle course.

### 1.2 Recommended delivery plan

| Session | Topic | Time | Practical outcome |
|---|---|---:|---|
| 1 | DevOps, Git and CI/CD fundamentals | 60 min | You can explain the lifecycle and core terminology |
| 2 | Windows/macOS setup and CLI landscape | 60 min | Git, GitHub CLI and VS Code are ready to use on either operating system |
| 3 | Create a repository and explore Git in VS Code | 90 min | You connect a local repository to GitHub and stage and commit in the UI |
| 4 | Git CLI: status, diff, stage, commit, branches and remotes | 120 min | You complete the daily Git workflow in the terminal |
| 5 | Pull, push, merge, rebase and pull requests | 120 min | You review and merge a feature branch and resolve a conflict |
| 6 | Stash, reset, revert, cherry-pick, tags and recovery | 90 min | You set aside interrupted work and choose a safe recovery operation |
| 7 | Repository rules and Dev → SIT/QA → Prod | 90 min | Three public training repositories are seeded and protected |
| 8 | CI with GitHub Actions | 90 min | A workflow runs tests and reports a required check |
| 9 | CD simulation and capstone | 120 min | You demonstrate controlled promotion and explain its limits |

**Expected duration:** approximately 14 hours, excluding breaks and extended troubleshooting. I can split or combine sessions to fit the cohort while keeping the order of concepts.

### 1.3 Teaching method

For each topic, I use the following pattern:

1. **Explain:** I define the concept and show where it fits in the development lifecycle.
2. **Demonstrate in VS Code:** I show the same operation in the graphical interface.
3. **Demonstrate in the terminal:** I run the corresponding Git command and explain each option. I use PowerShell on Windows and zsh on macOS; the Git commands are the same in both shells.
4. **Hands-on exercise:** I ask you to repeat the operation in your own training repository.
5. **Verify:** together, we inspect the repository state using `git status`, `git log`, the VS Code Source Control view, or GitHub.

I deliberately teach both the UI and the CLI. The UI is helpful for visualising repository state; the CLI makes the operation explicit, repeatable, scriptable, and transferable to CI/CD pipelines.

---

## 2. The end-to-end picture

Before opening Git, I show the lifecycle we are going to build.

```text
Developer edits code in VS Code
          |
          v
Working directory
          |
          | git add / Stage Changes
          v
Staging area (index)
          |
          | git commit
          v
Local Git repository
          |
          | git push
          v
GitHub remote repository
          |
          | Pull Request / review / branch rules
          v
Protected integration branch
          |
          | GitHub Actions: Continuous Integration
          | checkout -> install -> lint/test -> build
          v
Validated version / build artifact
          |
          | controlled promotion / deployment
          v
Dev -> SIT/QA -> Production
```

**Git is the version-control system**, while **GitHub is a hosting and collaboration platform**. Git can be used without GitHub. GitHub adds remote hosting, pull requests, permissions, branch rules, issue tracking, and GitHub Actions.

### 2.1 What is DevOps?

DevOps is a set of cultural practices, processes, and technical capabilities that bring development and operations closer together. It focuses on shortening feedback loops, automating repeatable work, improving collaboration, and making delivery more reliable.

For this course, we will keep the discussion practical:

- Source code is version-controlled.
- Changes are made on isolated branches.
- Changes are reviewed before entering protected branches.
- Automated checks run consistently.
- A known version is promoted through environments.
- Deployment and test results are visible and traceable.

### 2.2 What is CI?

**Continuous Integration (CI)** is the practice of frequently integrating changes into a shared codebase and automatically validating those changes. A typical CI pipeline checks out the code, installs dependencies, runs formatting or lint checks, executes tests, and may build a package.

A CI pipeline answers questions such as:

- Does the code compile or load?
- Do the automated tests pass?
- Has a required quality check failed?
- Can this change be safely considered for merge?

### 2.3 What is CD?

The abbreviation **CD** is used in two related ways:

- **Continuous Delivery:** every validated change is kept in a deployable state; a production deployment may still require a human approval.
- **Continuous Deployment:** every change that passes the required checks is automatically deployed to production without a manual release approval.

For this training, I use controlled Continuous Delivery: CI validates the change, and a promotion/deployment step moves a selected version through Dev, SIT/QA and Prod. Production can have an approval gate.

### 2.4 Important CI/CD vocabulary

| Term | Meaning |
|---|---|
| Pipeline / workflow | The automated sequence of steps used to validate, build, test or deploy software |
| Trigger / event | An event that starts a workflow, such as a push, pull request, schedule or manual request |
| Job | A logical unit of work inside a workflow |
| Step | An individual command or action executed within a job |
| Runner / agent | The machine that executes a pipeline job |
| Build | The process of turning source code into a distributable or deployable output |
| Artifact | A file or package produced by a workflow and retained for later use |
| Environment | A deployment target or logical stage such as Dev, SIT, QA or Prod |
| Secret | Sensitive configuration, such as a token, password or credential, stored outside source code |
| Approval gate | A control that pauses a deployment until an authorised person approves it |
| Release / promotion | Moving a known, validated version towards a target environment |
| YAML | A human-readable configuration format commonly used to define workflows and deployment configuration |

---

## 3. Git fundamentals and terminology

### 3.1 What is Git?

Git is a distributed version-control system. Each clone of a repository contains the history needed to work with the project locally. A developer can create commits, inspect history, create branches, and compare changes without being continuously connected to GitHub.

### 3.2 The four locations learners must understand

| Location | Explanation | Common operations |
|---|---|---|
| Working directory | The files currently visible in the project folder | Edit files, `git status`, `git diff` |
| Staging area / index | The selected changes prepared for the next commit | `git add`, `git restore --staged` |
| Local repository | The committed history on the local machine | `git commit`, `git log`, `git branch` |
| Remote repository | A repository hosted elsewhere, for example on GitHub | `git fetch`, `git pull`, `git push` |

Many beginner mistakes happen because learners confuse saving a file, staging a file, committing a file, and pushing a commit. These are four different actions.

### 3.3 Core terms

| Term | Explanation |
|---|---|
| Repository (repo) | A project and its Git history |
| Commit | A recorded snapshot of the staged project state, with a message and metadata |
| Branch | A movable name pointing to a line of development; it is not a separate copy of the entire project |
| `HEAD` | The reference that identifies the current checkout, usually the current branch's latest commit |
| Main branch | The repository's default or primary integration branch; commonly named `main` |
| Feature branch | A short-lived branch used to develop a specific change |
| Remote | A named reference to another repository, commonly hosted on GitHub |
| `origin` | The conventional name assigned to the remote from which a repository was cloned; it is only a name, not a special Git server |
| Upstream branch | The remote branch that a local branch tracks for default push/pull behaviour |
| Fetch | Download remote references and objects without integrating them into the current branch |
| Pull | Fetch remote changes and then integrate them into the current branch, using merge or rebase behaviour depending on options/configuration |
| Push | Send local commits to a remote repository |
| Merge | Integrate the history of one branch into another |
| Rebase | Reapply commits on top of a different base commit, creating new commit IDs |
| Merge conflict | A situation where Git cannot safely decide how competing changes should be combined |
| Pull request (PR) | A GitHub collaboration request to review and merge changes from one branch into another |
| Tag | A named reference to a specific commit, often used to identify a release such as `v1.0.0` |
| `origin/main` | The locally stored remote-tracking reference for the remote named `origin` and its `main` branch |
| Detached HEAD | A state where the current checkout points directly to a commit rather than a local branch |

### 3.4 Git is not GitHub

I use this distinction throughout the course:

- `git` commands operate on Git repositories and their history.
- `gh` commands operate on GitHub resources such as repositories, pull requests, issues and workflow runs.
- GitHub's website and VS Code's GitHub integration provide graphical ways to perform many GitHub operations.

---

## 4. The CLI landscape and Windows/macOS setup

A **CLI (Command-Line Interface)** lets us interact with a program by entering commands in a terminal. I distinguish the terminal application, the shell running inside it, and the tool whose CLI we are using. In this course, we use Visual Studio Code on both operating systems; Windows learners use PowerShell in the integrated terminal, and macOS learners use zsh.

### 4.1 Phase 1 shells and CLIs

| Tool | Windows | macOS | What I use it for |
|---|---|---|---|
| Terminal app | Windows Terminal or VS Code Integrated Terminal | Terminal or VS Code Integrated Terminal | Hosts a shell session; it is not itself Git |
| Shell | PowerShell | zsh | Runs shell commands and scripts |
| Git CLI (`git`) | Same commands in PowerShell | Same commands in zsh | Local version control and remote Git operations |
| GitHub CLI (`gh`) | Same commands in PowerShell | Same commands in zsh | GitHub repositories, pull requests, issues, and Actions |
| VS Code launcher (`code`) | `code .` | `code .` | Opens the current folder or a file in VS Code |
| Package manager | WinGet (`winget`) | Homebrew (`brew`) | Installs command-line tools |

Git for Windows also includes Git Bash, but I keep this course consistent by using PowerShell on Windows. Git commands shown in the guide work in both PowerShell and zsh unless I label a command as shell-specific. A `bash` label on a portable Git or GitHub CLI block is for syntax highlighting only; learners can run those commands directly in PowerShell or zsh. Commands inside GitHub Actions workflow `run:` blocks execute on the workflow runner and use that runner's shell, not the learner's local shell.

### 4.2 Other CLIs learners may encounter

These are not required in Phase 1, but I introduce their names because the terminal skills carry into data engineering and cloud automation.

| CLI | Purpose | Later use |
|---|---|---|
| Databricks CLI (`databricks`) | Workspace authentication and operations | Validate, deploy, and run Declarative Automation Bundles in Phase 2 |
| Azure CLI (`az`) | Manage Azure resources and authenticate to Azure | Azure resource and identity operations |
| Docker CLI (`docker`) | Build and run container images | Containerised build and deployment examples |
| `kubectl` | Interact with Kubernetes clusters | Container orchestration, if introduced later |
| `terraform` | Infrastructure as code | Provision infrastructure, if included later |

### 4.3 Install and verify the Phase 1 tools

I use the VS Code integrated terminal for demonstrations after confirming that the same shell works in the operating system's terminal app. In VS Code, I select **Terminal: Select Default Profile**, choose PowerShell on Windows or zsh on macOS, and open a new terminal. I then install Git, VS Code, and GitHub CLI as follows.

#### Windows: PowerShell

1. Open PowerShell or the VS Code integrated terminal configured to use PowerShell.
2. Install Git for Windows with WinGet:

   ```powershell
   winget install --id Git.Git -e --source winget
   ```

   If WinGet is unavailable, use the official Git for Windows installer. The WinGet package is maintained separately from the Git for Windows project, so I use the official installer if the package is unavailable or out of date. Close and reopen PowerShell, then verify:

   ```powershell
   git --version
   Get-Command git
   ```

3. Install Visual Studio Code using the Windows User Setup from the official VS Code download page. Keep **Add to PATH** enabled if the installer presents that option. Restart PowerShell and verify:

   ```powershell
   code --version
   code .
   ```

4. Install GitHub CLI and reopen the terminal so its PATH update is available:

   ```powershell
   winget install --id GitHub.cli --source winget
   ```

   Verify the installation:

   ```powershell
   gh --version
   ```

#### macOS: zsh

1. Open Terminal or the VS Code integrated terminal configured to use zsh. Install Apple's command-line developer tools if needed:

   ```zsh
   xcode-select --install
   ```

   If they are already installed, macOS may report that no installation is required. Verify Git:

   ```zsh
   git --version
   command -v git
   ```

2. Download and install Visual Studio Code from the official VS Code download page. Open VS Code, press `Cmd + Shift + P`, and run **Shell Command: Install 'code' command in PATH**. Restart the terminal and verify:

   ```zsh
   code --version
   code .
   ```

3. Install Homebrew if it is not already available. Use the current instructions at <https://brew.sh/>; do not run installation commands copied from an unverified source. Then install GitHub CLI:

   ```zsh
   brew --version
   brew install gh
   gh --version
   ```

#### Authenticate with GitHub (both operating systems)

The GitHub CLI authentication commands are identical in PowerShell and zsh:

```text
gh auth login
gh auth status
```

I select **GitHub.com**, choose the browser-based authentication flow, and complete the browser prompts. VS Code can also sign in through its **Accounts** menu. This enables supported GitHub features in the editor; it does not replace Git's local repository commands.

### 4.4 Configure Git identity and sensible defaults

Git records a name and email address in each commit. These commands are identical in PowerShell and zsh; learners should use their own name and appropriate email address.

```text
git config --global user.name "Your Name"
git config --global user.email "your-github-noreply-or-training-email@example.com"
git config --global init.defaultBranch main
```

Line-ending handling differs by operating system. I configure one of the following, then use the shared `.gitattributes` file in Section 5 to keep committed text files consistent.

**Windows PowerShell:**

```powershell
git config --global core.autocrlf true
```

**macOS zsh:**

```zsh
git config --global core.autocrlf input
```

I recommend a GitHub-provided `noreply` email when learners do not want a personal email address exposed in public commit history. Verify the configuration from either shell:

```text
git config --global --list
git config --list --show-origin
```

Optional settings that I may demonstrate:

```text
git config --global pull.ff only
git config --global push.autoSetupRemote true
git config --global core.editor "code --wait"
```

- `pull.ff only` makes a plain `git pull` stop when a fast-forward is not possible, so the developer must choose a merge or rebase deliberately.
- `push.autoSetupRemote true` automatically establishes an upstream for a new branch on its first push. I still teach `git push -u` explicitly so learners understand the tracking relationship.
- `core.editor "code --wait"` asks Git to open VS Code and wait when an operation needs an editor. If the `code` command is not on PATH, configure it first or skip this optional setting.

### 4.5 Essential shell commands

These commands belong to the shell, not to Git. I show the equivalent PowerShell and zsh forms side by side.

| Task | Windows PowerShell | macOS zsh |
|---|---|---|
| Show current folder | `Get-Location` | `pwd` |
| List files, including hidden files | `Get-ChildItem -Force` | `ls -la` |
| Enter a folder | `Set-Location folder-name` | `cd folder-name` |
| Move to parent folder | `Set-Location ..` | `cd ..` |
| Create a folder | `New-Item -ItemType Directory project-name` | `mkdir project-name` |
| Create an empty file | `New-Item -ItemType File file.txt` | `touch file.txt` |
| Print a text file | `Get-Content file.txt` | `cat file.txt` |
| Open current folder in file manager | `explorer .` | `open .` |
| Clear terminal display | `Clear-Host` | `clear` |
| Show shell command history | `Get-History` | `history` |
| Locate the Git executable | `Get-Command git` | `command -v git` |

PowerShell has aliases such as `ls` and `cat`, but I use the explicit cmdlet names in this table so learners can recognise PowerShell syntax. In Git commands and repository paths, forward slashes such as `.github/workflows/ci.yml` work on both operating systems.

## 5. Create the first repository

For the main practical exercise, I use a small project named `sample-app-dev`. I start with one repository, then use it to teach local Git, GitHub hosting, and VS Code integration.

### 5.1 Create a repository using the GitHub website

1. Sign in to <https://github.com/>.
2. Select **New repository**.
3. Enter a name such as `sample-app-dev`.
4. Add a short description.
5. Select **Public** for the zero-cost workshop path because GitHub Free supports the required protected-branch and ruleset capabilities on public repositories.
6. For this exercise, do not initialise it with a README, `.gitignore`, or licence if I intend to push an existing local project. This avoids an unrelated initial-history conflict.
7. Create the repository.
8. Copy its HTTPS or SSH clone URL for the next step.

**Training safety:** public repositories are visible to everyone. I use only synthetic code and data. I never commit passwords, access tokens, API keys, private customer data, production connection strings, or company code.

### 5.2 Create the repository using GitHub CLI

To create an empty repository on GitHub without cloning it:

```bash
gh repo create sample-app-dev --public
```

I then initialise the local project, create at least one commit, add this repository as a remote, and push it in Section 5.4. The `--public` flag sets repository visibility; use `--private` only if the learner understands that some branch-protection and deployment-environment features used in this free-tier course will not be available for a private personal repository.

If the learner prefers a guided prompt, run:

```bash
gh repo create
```

To create a remote repository and clone it immediately:

```bash
gh repo create sample-app-dev --public --clone
```

This is an alternative workflow. When I use `--clone`, I add the project files inside the cloned folder and do not run `git init` or `git remote add origin` again in Section 5.4; I stage, commit and push from the clone.

### 5.3 Create the first files locally

If I created the repository on the GitHub website or used `gh repo create` without `--clone`, I create the local project folder and enter it.

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory sample-app-dev
Set-Location sample-app-dev
```

**macOS zsh:**

```zsh
mkdir sample-app-dev
cd sample-app-dev
```

If I used `gh repo create ... --clone`, I enter the folder that the command created instead. I do not create a second folder with the same name.

From the project directory, create the same folder structure and empty package marker files with the shell for your operating system.

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force src, tests, .github/workflows | Out-Null
New-Item -ItemType File -Force src/__init__.py, tests/__init__.py
```

**macOS zsh:**

```zsh
mkdir -p src tests .github/workflows
touch src/__init__.py tests/__init__.py
```

Create `README.md`:

```markdown
# Git CI/CD Training

This repository is used to learn Git, GitHub, Visual Studio Code and CI/CD.

## Environments

- Development
- SIT / QA
- Production
```

Create `src/greeting.py`:

```python
def build_greeting(name: str) -> str:
    """Return a greeting for the supplied name."""
    cleaned_name = name.strip()
    if not cleaned_name:
        raise ValueError("name must not be empty")
    return f"Hello, {cleaned_name}!"
```

Create `tests/test_greeting.py`:

```python
import unittest

from src.greeting import build_greeting


class GreetingTests(unittest.TestCase):
    def test_build_greeting(self):
        self.assertEqual(build_greeting("Alok"), "Hello, Alok!")

    def test_build_greeting_trims_whitespace(self):
        self.assertEqual(build_greeting("  Alok  "), "Hello, Alok!")

    def test_build_greeting_rejects_empty_name(self):
        with self.assertRaises(ValueError):
            build_greeting("   ")


if __name__ == "__main__":
    unittest.main()
```

Create `.gitignore` so operating-system metadata, virtual environments, Python cache files, editor-local settings, and secrets are not tracked:

```gitignore
.DS_Store
Thumbs.db
Desktop.ini
.venv/
__pycache__/
*.py[cod]
.env
.vscode/
.pytest_cache/
.coverage
```

Create `.gitattributes`:

```gitattributes
* text=auto eol=lf
```

### 5.4 Initialise, stage and commit

For a new local folder, initialise Git first. If I started from `gh repo create ... --clone`, I skip this initialisation because the clone already contains a Git repository.

```bash
git init -b main
git status
git add README.md src tests .gitignore .gitattributes
git status
git diff --staged
git commit -m "Initialise Git CI/CD training project"
git log --oneline
```

I explain each action:

- `git init -b main` creates a local Git repository and names its first branch `main`.
- `git status` reports the state of the working directory and staging area.
- `git add` selects changes for the next commit.
- `git diff --staged` displays the exact staged changes.
- `git commit` records the staged snapshot in local history.
- `git log` displays the commit history.

If the remote repository was created through the GitHub website or with `gh repo create sample-app-dev --public`, connect it and push:

```bash
git remote add origin https://github.com/USERNAME/sample-app-dev.git
git remote -v
git push -u origin main
```

Alternatively, after the local repository has at least one commit, GitHub CLI can create the remote, configure it, and push in one operation:

```bash
gh repo create sample-app-dev --public --source=. --remote=origin --push
```

Do not run both remote-creation approaches for the same repository. Replace `USERNAME` with the GitHub account name. `-u` is short for `--set-upstream`; it records the remote branch that the local branch tracks.

### 5.5 Clone an existing repository

From a directory where I want the project downloaded:

```bash
git clone https://github.com/USERNAME/sample-app-dev.git
cd sample-app-dev
code .
```

The GitHub CLI alternative is:

```bash
gh repo clone USERNAME/sample-app-dev
```

---

## 6. Git inside Visual Studio Code

I open the project folder using `code .` or **File → Open Folder**. I then introduce the Source Control view. The Source Control view is available from the Activity Bar. The usual shortcut is `Ctrl + Shift + G` on Windows and macOS; on macOS this shortcut uses the Control key. Keybindings can be changed, so the Activity Bar icon is the reliable fallback. The Command Palette shortcut is `Ctrl + Shift + P` on Windows and `Cmd + Shift + P` on macOS.

### 6.1 Main Git areas in VS Code

| VS Code area | What I demonstrate |
|---|---|
| Source Control view | Modified, added, deleted and untracked files; staging; commit; Sync Changes |
| Changes list | Files changed since the last commit |
| Staged Changes | Files selected for the next commit |
| Diff editor | Side-by-side or inline comparison of old and new file content |
| Branch indicator in the status bar | Current branch and branch switching |
| Timeline view | File history and related timeline entries where available |
| Source Control Graph | Commit and branch graph, depending on the installed VS Code version/extensions |
| Integrated Terminal | Run Git and GitHub CLI without leaving VS Code; PowerShell is used on Windows and zsh on macOS |
| Merge editor | Resolve merge conflicts visually |
| Accounts menu | Sign in to GitHub and manage connected accounts |

VS Code's Git support is built in. The editor is the same on both operating systems; only the integrated terminal shell differs. GitHub-specific capabilities can vary by installed extensions and VS Code version. I check the current UI on the teaching machine rather than promising that every icon or menu label is identical on every release.

### 6.2 Initialise a repository using VS Code

1. Open a new project folder.
2. Create or add the project files.
3. Open **Source Control**.
4. Select **Initialize Repository**.
5. Inspect the detected changes.
6. Stage individual files using the `+` control beside each file, or stage all changes using the control beside the Changes heading.
7. Enter a commit message.
8. Select **Commit**.
9. Select **Publish Branch** or **Publish to GitHub**, then follow the sign-in and repository-creation prompts.

I point out that the UI stages and commits changes locally. Publishing or pushing is a separate operation.

### 6.3 Stage, unstage and commit using the UI

1. Change a tracked file.
2. Observe it under **Changes**.
3. Open the file diff and review the edit.
4. Select the `+` beside the file to stage it.
5. Observe it move to **Staged Changes**.
6. Select the `-` control to unstage it.
7. Stage the intended file again.
8. Add a descriptive commit message and commit.

I demonstrate staging one file while leaving another modified. This helps learners understand that a commit contains the staged changes, not automatically every file in the folder.

### 6.4 Create and switch branches using the UI

1. Select the current branch name in the VS Code status bar.
2. Select **Create new branch**.
3. Enter a name such as `feature/add-validation`.
4. Confirm that the status bar now shows the new branch.
5. Make a small change and commit it.
6. Use the branch selector to switch back to `main`.
7. Explain that the unmerged feature commit exists on the feature branch and has not yet been added to `main`.

To publish the branch, use **Publish Branch** or **Publish Branch to GitHub** if shown.

### 6.5 Fetch, pull, push and sync in VS Code

I explain the distinction before clicking anything:

- **Fetch:** check the remote for new commits without integrating them into the current branch.
- **Pull:** download and integrate remote changes into the current branch.
- **Push:** send local commits to the remote.
- **Sync Changes:** VS Code's combined synchronisation action; it can perform a pull and push depending on the current state and configuration.

I use the Source Control `...` menu and the status bar's synchronisation controls to locate these actions. I encourage learners to use Fetch before Pull when they want to inspect incoming changes.

### 6.6 Merge and conflict resolution in VS Code

1. Create a feature branch.
2. Change a line in a file and commit it.
3. Switch to the target branch and change the same line differently.
4. Commit that change.
5. Merge the feature branch into the target branch.
6. When Git reports a conflict, open the conflicted file.
7. Use the Merge Editor or the conflict action links to compare the current and incoming versions.
8. Select the correct content or edit the combined result manually.
9. Save the file, stage it, and complete the merge commit if Git has not already done so.

I explain the common conflict labels:

- **Current:** the content from the branch currently checked out.
- **Incoming:** the content from the branch being merged into the current branch.
- **Both:** retain both sets of changes, then edit if necessary.

The exact button labels may differ by VS Code version and merge-editor configuration.

### 6.7 Stash using VS Code

I demonstrate the Source Control `...` menu and its Stash actions where available. The terminal remains the consistent fallback because the menu options can vary by VS Code version. Learners should know how to create a stash, view stashes, apply a stash and drop a stash using Git commands.

### 6.8 Optional extensions

I keep extensions optional so the course does not depend on third-party software. Extensions such as GitLens or Git Graph can make history and blame information easier to visualise. Core lessons must still work with built-in Git support and the terminal.

---

## 7. Git CLI: core workflow and command options

This section is the main terminal reference. Unless a block is labeled PowerShell or zsh, Git and GitHub CLI commands are the same in both shells. I first explain each command, its options, and the situation in which I would use it.

> **Scope note:** Git contains many commands, subcommands, configuration keys and flags. No practical beginner course can teach every flag of every Git command. This reference covers the commands and options learners are most likely to use in daily development and CI/CD, plus selected advanced commands. I also teach learners how to discover the full manual for any command.

### 7.1 Inspect repository state

| Command | Explanation |
|---|---|
| `git status` | Show the current branch and working-tree/staging state |
| `git status -sb` | Short status with branch information |
| `git branch` | List local branches; the current branch is marked with `*` |
| `git branch -a` | List local and remote-tracking branches |
| `git branch -r` | List remote-tracking branches only |
| `git log` | Show commit history |
| `git log --oneline` | Show a compact one-line history |
| `git log --oneline --graph --decorate --all` | Visualise branches and merges in a compact graph |
| `git show` | Show the current commit and its changes |
| `git show COMMIT_ID` | Inspect a specific commit |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes waiting to be committed |
| `git diff main..feature/name` | Compare two branch tips |
| `git diff --name-only` | Show only the changed file names |
| `git remote -v` | Show remote names and their fetch/push URLs |
| `git reflog` | Show recent movements of HEAD and branch references; useful for recovery |

### 7.2 Initialise and configure

```bash
git init
git init -b main
git clone REPOSITORY_URL
git config --global user.name "Your Name"
git config --global user.email "email@example.com"
git config --list
git config --list --show-origin
```

| Option / form | Meaning |
|---|---|
| `--global` | Apply the setting to the current user's global Git configuration |
| `--local` | Apply the setting to the current repository only |
| `--system` | Apply the setting system-wide, subject to permissions |
| `-b main` with `git init` | Create the initial branch with the name `main` |
| `--depth 1` with `git clone` | Create a shallow clone with limited history; useful in some CI cases, but not for every Git lesson |
| `--branch NAME` with `git clone` | Check out a specified branch after cloning |

### 7.3 Stage changes

```bash
git add README.md
git add src/greeting.py
git add .
git add -A
git add -u
git add -p
git restore --staged README.md
```

| Command / option | Meaning |
|---|---|
| `git add FILE` | Stage the specified file |
| `git add .` | Stage additions/modifications under the current directory; behaviour is path-scoped |
| `git add -A` | Stage all tracked changes and untracked additions across the working tree |
| `git add -u` | Stage modifications and deletions of already tracked files; does not add new untracked files |
| `git add -p` | Interactively stage selected parts (hunks) of file changes |
| `git restore --staged FILE` | Remove a file from the staging area while preserving its working-directory edits |

I teach `git add -p` as an important quality technique: a developer can separate unrelated edits into different commits.

### 7.4 Commit changes

```bash
git commit -m "Add input validation"
git commit -am "Update existing function"
git commit --amend
git commit --amend --no-edit
```

| Command / option | Meaning |
|---|---|
| `-m "message"` | Provide the commit message directly |
| `-a` | Automatically stage modifications/deletions to tracked files; it does not include new untracked files |
| `--amend` | Replace the most recent commit with a new commit containing the selected changes |
| `--no-edit` | Keep the existing commit message while amending |
| `--allow-empty` | Allow a commit with no file changes; usually used for a deliberate technical purpose, not normal coding |

**Caution:** amending a commit changes its commit ID. I only amend unpublished commits unless I understand the impact on everyone who has already based work on that commit.

### 7.5 Create, rename, switch and delete branches

```bash
git branch
git branch -a
git switch main
git switch -c feature/add-validation
git switch -c feature/add-validation origin/main
git branch -m feature/new-name
git branch -d feature/add-validation
git branch -D feature/add-validation
```

| Command / option | Meaning |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote-tracking branches |
| `git switch BRANCH` | Switch to an existing branch |
| `git switch -c BRANCH` | Create and switch to a new branch |
| `git switch -C BRANCH` | Create or reset a branch and switch to it; potentially destructive if used carelessly |
| `git branch -m NEW_NAME` | Rename the current branch |
| `git branch -d BRANCH` | Delete a branch only when Git considers it safely merged |
| `git branch -D BRANCH` | Force-delete a local branch; use only when sure the work is no longer required |
| `git branch -vv` | Show local branches and their upstream tracking information |

The older command `git checkout` is still widely used. For new learners, I teach `git switch` for branch switching and `git restore` for restoring file content because those commands have clearer responsibilities.

Legacy examples:

```bash
git checkout main
git checkout -b feature/add-validation
```

### 7.6 Remotes and upstream tracking

```bash
git remote -v
git remote add origin REPOSITORY_URL
git remote add sit REPOSITORY_URL
git remote rename origin github
git remote set-url origin NEW_URL
git remote remove sit
git remote show origin
```

A remote is a named connection to another Git repository. `origin` is a conventional name, not a required name. Later in the three-repository exercise, I use three remote names: `dev`, `sit` and `prod`.

### 7.7 Fetch and pull

```bash
git fetch origin
git fetch --all
git fetch --all --prune
git pull
git pull origin main
git pull --ff-only
git pull --rebase
```

| Command / option | Meaning |
|---|---|
| `git fetch origin` | Download updates and remote-tracking references from `origin`; do not merge them into the current branch |
| `git fetch --all` | Fetch from all configured remotes |
| `--prune` | Remove stale remote-tracking references for branches deleted from the remote |
| `git pull` | Fetch and integrate remote changes into the current branch |
| `git pull --ff-only` | Integrate only if the current branch can be advanced by a fast-forward; otherwise stop |
| `git pull --rebase` | Fetch and reapply local commits on top of the updated remote branch |
| `--no-rebase` | Request merge-based integration for that pull |

I emphasise that `fetch` is safer for inspection because it does not change the current branch. Pull is a combination of fetching and integration.

### 7.8 Push and its common options

```bash
git push
git push origin main
git push -u origin feature/add-validation
git push --set-upstream origin feature/add-validation
git push --all origin
git push --tags origin
git push origin --delete feature/old-branch
git push --dry-run origin main
git push --force-with-lease
git push --force
```

| Command / option | Meaning | Guidance |
|---|---|---|
| `git push` | Push the current branch to its configured upstream | Works once the upstream is configured |
| `git push origin main` | Push local `main` to remote `origin` branch `main` | Explicit and easy to read |
| `-u` / `--set-upstream` | Set the remote tracking branch while pushing | Common first push for a new branch |
| `--all` | Push all local branches | Use only when intentionally publishing all branches |
| `--tags` | Push tags | Useful when publishing release tags |
| `--delete BRANCH` | Delete the named branch on the remote | Check that the branch is no longer needed |
| `--dry-run` | Show what would be pushed without performing the push | Useful before a potentially broad push |
| `--force-with-lease` | Force-update only if the remote is still at the expected commit | Safer than plain force, but still rewrites remote history |
| `--force` / `-f` | Force-update the remote reference, potentially overwriting other people's work | Avoid on shared/protected branches |

**Important correction:** `git push -ff` is not a standard Git push option. The option learners often have in mind is `git push -f` / `git push --force`. The fast-forward options belong to merge and pull operations, for example `git merge --ff-only` and `git pull --ff-only`.

### 7.9 Merge strategies and options

```bash
git merge feature/add-validation
git merge --no-ff feature/add-validation
git merge --ff-only feature/add-validation
git merge --squash feature/add-validation
git merge --abort
```

| Option | Meaning | When I use it |
|---|---|---|
| Default merge | Integrates the branch; Git may fast-forward or create a merge commit | Normal branch integration |
| `--no-ff` | Create a merge commit even when a fast-forward would be possible | Preserve an explicit merge event for the training example or a chosen merge policy |
| `--ff-only` | Allow only a fast-forward; fail if a merge commit would be needed | Keep a linear history where appropriate |
| `--squash` | Prepare the combined file changes without recording the source branch's merge history | Create one combined commit on the current branch |
| `--abort` | Abort an in-progress merge and return to the pre-merge state when possible | Recover from a merge conflict if I decide not to continue |

I explain that merge strategy is a repository/team policy decision. A merge commit, squash merge and rebase produce different history shapes. None should be described as universally correct for every team.

### 7.10 Rebase

```bash
git rebase main
git rebase --continue
git rebase --abort
git rebase -i HEAD~3
```

- `git rebase main` reapplies the current branch's commits on top of `main`.
- `--continue` continues after a conflict has been resolved and staged.
- `--abort` stops the rebase and restores the original branch state when possible.
- `-i` starts an interactive rebase, allowing a developer to reorder, squash, reword or drop selected commits.

**Safety rule:** do not casually rebase commits that have already been shared with other developers. Rebase rewrites commit IDs and can make collaboration difficult if other people rely on the old history.

### 7.11 Stash: temporarily set aside work

```bash
git stash push -m "WIP: validation change"
git stash list
git stash show
git stash show -p
git stash apply
git stash apply 'stash@{0}'
git stash pop
git stash drop 'stash@{0}'
git stash clear
git stash push -u -m "WIP including new files"
git stash push -p
```

| Command / option | Meaning |
|---|---|
| `git stash push` | Save working-tree and staged changes in a stash entry |
| `-m "message"` | Add a helpful stash description |
| `-u` / `--include-untracked` | Include untracked files in the stash |
| `-a` / `--all` | Include untracked and ignored files too; use carefully |
| `-p` | Interactively select parts of changes to stash |
| `git stash list` | List stash entries |
| `git stash show -p` | Show the patch stored in a stash |
| `git stash apply` | Apply a stash but keep it in the stash list |
| `git stash pop` | Apply a stash and remove it from the list if application succeeds |
| `git stash drop` | Remove one stash entry |
| `git stash clear` | Remove all stash entries; destructive |
| `git stash branch BRANCH_NAME` | Create a branch from the commit where the stash was made and apply the stash |

I teach `apply` before `pop` because it leaves the stash available until the learner has verified the result. A stash is a convenience, not a long-term backup or substitute for a commit.

### 7.12 Restore, reset and revert

These commands are especially important because they can discard or rewrite work. I teach them with a disposable practice file.

#### Restore a file

```bash
git restore README.md
git restore --staged README.md
git restore --source=HEAD~1 README.md
```

- `git restore FILE` restores the working-tree file from the index by default, discarding unstaged edits to that file.
- `git restore --staged FILE` unstages a file while keeping its working-tree edits.
- `--source=...` selects the commit or tree from which to restore content.

#### Reset a branch pointer

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

| Mode | What it does |
|---|---|
| `--soft` | Move the current branch/HEAD back; keep changes staged |
| `--mixed` | Move the branch/HEAD back and reset the index; keep file edits in the working directory. This is the default mode |
| `--hard` | Move the branch/HEAD back and reset both index and working directory; uncommitted changes can be permanently lost |

I do not use `reset --hard` on a learner's important work. I demonstrate it only in a disposable repository after showing the status and explaining the risk.

#### Revert a commit

```bash
git revert COMMIT_ID
git revert --no-edit COMMIT_ID
```

`git revert` creates a new commit that reverses the changes introduced by an earlier commit. It is generally safer than resetting shared history because it preserves the existing commit history.

### 7.13 Cherry-pick, tags and releases

```bash
git cherry-pick COMMIT_ID
git cherry-pick --abort
git tag
git tag -a v1.0.0 -m "Release 1.0.0"
git show v1.0.0
git push origin v1.0.0
git push origin --tags
git tag -d v1.0.0
```

- `cherry-pick` applies the change from a selected commit to the current branch, creating a new commit.
- `--abort` stops a cherry-pick that is in progress.
- An annotated tag (`-a`) records tag metadata and a message; I use it for release labels.
- `git push origin v1.0.0` publishes one tag; `--tags` publishes all local tags.
- `git tag -d` deletes a local tag; deleting a remote tag requires a separate remote operation.

### 7.14 Delete files and inspect history

```bash
git rm path/to/file
git mv old-name.txt new-name.txt
git blame src/greeting.py
git bisect start
git reflog
git clean -n
git clean -fd
```

- `git rm` removes a file and stages its deletion.
- `git mv` renames or moves a file and stages the change.
- `git blame` shows the last commit responsible for each line.
- `git bisect` uses binary search across commit history to locate the commit that introduced a problem. The basic sequence is `git bisect start`, `git bisect bad`, `git bisect good COMMIT`, test the suggested commit, mark it `good` or `bad`, then `git bisect reset`.
- `git reflog` shows recent reference movements and can help recover commits that are no longer visible in normal branch history.
- `git clean -n` previews untracked files that would be removed.
- `git clean -fd` deletes untracked files and directories. Preview first; ignored files need additional options and may include valuable local data.

### 7.15 Discover any Git command or option

```bash
git --help
git help -a
git help -g
git status -h
git push -h
man git-push
```

I explain that the installed manual is the definitive reference for the Git version on the learner's machine. Learners should not memorise every flag; they should understand the operation, know the common options, and know how to inspect help before using an unfamiliar destructive option.

---

## 8. Branching, pull requests and merge conflicts

### 8.1 Branching strategy for the workshop

For the first repository, I use the following simple branch naming convention:

| Branch type | Example | Purpose |
|---|---|---|
| Main | `main` | Stable integration branch |
| Development | `dev` or `develop` | Shared integration branch for ongoing development, when using a branch-based environment model |
| Feature | `feature/add-validation` | A focused change |
| Bug fix | `bugfix/fix-empty-input` | A non-emergency defect fix |
| Release | `release/1.0.0` | Stabilisation of a planned release, if the workflow requires one |
| Hotfix | `hotfix/fix-production-error` | An urgent production correction |

I explain that branch names are conventions; Git does not assign special behaviour to names such as `dev`, `sit`, `qa` or `prod`.

### 8.2 Create and publish a feature branch

```bash
git switch main
git pull --ff-only
git switch -c feature/add-validation
# make a code change
git status
git add src/greeting.py tests/test_greeting.py
git commit -m "Add input validation tests"
git push -u origin feature/add-validation
```

### 8.3 Create a pull request

Using the GitHub website:

1. Open the repository.
2. Select **Pull requests**.
3. Select **New pull request**.
4. Select the target/base branch, usually `main`.
5. Select the source/compare branch, such as `feature/add-validation`.
6. Review the file diff.
7. Add a clear title and description.
8. Create the pull request.
9. Wait for required checks to complete.
10. Review the discussion and merge when the repository rules are satisfied.

Using GitHub CLI:

```bash
gh pr create --base main --head feature/add-validation --title "Add input validation" --body "Adds validation and tests."
gh pr list
gh pr view
gh pr checks
gh pr merge --squash
```

The exact merge strategy must match the repository's allowed merge settings.

### 8.4 Pull-request merge methods

| Method | Result |
|---|---|
| Merge commit | Adds a merge commit and preserves the source branch history |
| Squash and merge | Combines the PR changes into one new commit on the base branch |
| Rebase and merge | Replays the PR commits onto the base branch without a merge commit |

I demonstrate one merge method and explain the other two. Teams should choose and document a consistent policy.

### 8.5 Conflict exercise

1. Create two branches from the same base.
2. Change the same line in the same file differently on each branch.
3. Commit each change.
4. Merge one branch into the other.
5. Observe the conflict.
6. Resolve the conflict in VS Code's Merge Editor or by editing the file.
7. Run tests.
8. Stage the resolved file and complete the merge.

The conflict is a normal collaboration scenario. The correct response is to understand both changes, agree on the intended final content, test it, and then complete the merge. I do not teach learners to blindly choose “Accept Current” or “Accept Incoming.”

---

## 9. Repository rules and the three-repository environment model

The training exercise uses three public GitHub repositories:

- `sample-app-dev`
- `sample-app-sit`
- `sample-app-prod`

I use them to make the Dev → SIT/QA → Prod promotion sequence visible. Each repository has a `main` branch. The promotion process uses a temporary promotion branch inside the target repository, so a pull request can be opened and checked within that target repository.

### 9.1 Important design distinction

There are two common ways to model environments:

**Model A — one repository with several branches and deployment environments.** This is generally the cleaner default. One source repository contains the shared history; protected branches represent integration or release stages, while GitHub Environments (or the deployment platform's environment configuration) represent Dev, QA and Prod targets.

**Model B — separate repositories for Dev, SIT/QA and Prod.** This is the model used in the hands-on exercise because it makes the three repository boundaries explicit. It is less common as a default production design because code promotion between independent repositories requires deliberate history management and introduces more repository administration.

I explain both models. I do not tell learners that three repositories are mandatory for CI/CD.

### 9.2 Create the three repositories

The `sample-app-dev` repository created in Section 5 is the development repository. I retain it and create the other two repositories as **public** repositories for the free training path.

Using the GitHub website, create:

1. `sample-app-sit`
2. `sample-app-prod`

For both new repositories:

- Select **Public**.
- Do not initialise with a README, licence or `.gitignore`; the first push from the development repository will seed them with the same initial commit history.
- Keep the repository names consistent.
- Use synthetic training code only.

### 9.3 Configure the local repository with three remotes

Inside the local working copy of `sample-app-dev`, first confirm the existing remote:

```bash
git remote -v
```

If the existing remote is named `origin`, rename it so that the three destinations are explicit:

```bash
git remote rename origin dev
```

Now add the SIT and Prod repositories:

```bash
git remote add sit https://github.com/USERNAME/sample-app-sit.git
git remote add prod https://github.com/USERNAME/sample-app-prod.git
git remote -v
```

If the development repository does not have an `origin` remote because it was initialised locally, add it as `dev` instead:

```bash
git remote add dev https://github.com/USERNAME/sample-app-dev.git
```

Expected remote names:

```text
dev
sit
prod
```

I explain that remote names are local aliases. They do not change the GitHub repository names or create a deployment environment.

### 9.4 Seed SIT and Prod with the same initial history

I do this once, before applying branch protection to their `main` branches:

```bash
git push sit main:main
git push prod main:main
```

This creates the initial `main` branch in the SIT and Prod repositories with the same commit history as the development repository at that point. Verify each repository in the GitHub website.

**Why I do this:** the repositories now share a common ancestor. That makes later promotion merges understandable and avoids creating unrelated Git histories.

### 9.5 Add repository rules

Open each repository and navigate to **Settings → Rules → Rulesets** (or the branch-protection section if using that interface).

Create a branch ruleset that targets `main`. For the training exercise, I configure the following where available:

- Require a pull request before merging.
- Require the CI status check to pass before merging, after the workflow exists on that repository's target branch and the check has appeared at least once. During the first promotion into SIT or Prod, the workflow file may itself be part of the PR; GitHub does not reliably use a workflow introduced only by a PR as a check on that same PR. For this bootstrap promotion, require the PR and use the already-passed upstream CI plus the preceding environment validation. After the workflow is merged and has run in the target repository, make its check mandatory for subsequent PRs.
- Block force pushes.
- Prevent deletion of the protected branch.
- Require conversation resolution if that option is available and useful for the exercise.
- Require an approval only if a second authorised GitHub user is available to review. A repository owner cannot use their own account as an independent reviewer of their own pull request.

Apply the rule independently to all three repositories.

### 9.6 Repository permissions and security controls

I explain these controls separately from branch rules:

| Control | What it governs |
|---|---|
| Repository visibility | Whether a repository is public or private |
| Collaborator access | Which users can read or write to a personal repository |
| Repository role | The level of access granted to a collaborator |
| Branch protection / ruleset | Which changes are allowed into protected branches |
| Pull-request requirement | Whether changes must come through a PR |
| Required status checks | Whether automated validation must pass before merge |
| Secrets | Where sensitive values used by workflows are stored |
| Actions permissions | Which workflows and actions are permitted to run |

**Free-tier note:** GitHub Free supports protected branches and repository rulesets on public repositories; private repositories need an eligible paid plan for these protections. Standard GitHub-hosted runners are free for public repositories, while private repositories use plan-specific allowances. I therefore use public repositories with synthetic code and data for this no-cost class. I verify current limits before each cohort using the [GitHub ruleset documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets) and [Actions billing documentation](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

### 9.7 Promote a change from Dev to SIT/QA

I first create a change in `sample-app-dev` through a feature branch and merge it into the development repository's `main` branch after the CI check passes.

Then I prepare a promotion branch in the local repository, based on the current SIT `main` branch:

```bash
git fetch --all --prune
git switch -c promote/sit-v1.0.0 sit/main
git merge --no-ff dev/main -m "Promote v1.0.0 from Dev to SIT"
git push -u sit promote/sit-v1.0.0
```

Next, I open the `sample-app-sit` repository in GitHub and create a pull request:

- **Base:** `main`
- **Compare:** `promote/sit-v1.0.0`
- **Title:** `Promote v1.0.0 from Dev to SIT`

I inspect the diff and wait for the required checks. Once the checks pass and the review gate is satisfied, I merge the PR into SIT `main`.

### 9.8 Promote SIT/QA to Prod

After the SIT validation is complete, I prepare a promotion branch in the Prod repository based on its current `main` branch:

```bash
git fetch --all --prune
git switch -c promote/prod-v1.0.0 prod/main
git merge --no-ff sit/main -m "Promote v1.0.0 from SIT to Prod"
git push -u prod promote/prod-v1.0.0
```

Then I create a pull request in `sample-app-prod`:

- **Base:** `main`
- **Compare:** `promote/prod-v1.0.0`
- **Title:** `Promote v1.0.0 from SIT to Prod`

I inspect the change, wait for CI, complete the review/approval step, and merge only after SIT/QA validation is complete.

### 9.9 Important caveats about this three-repository exercise

1. This is a teaching model to make repository boundaries and promotions visible. It is not the only or universal production architecture.
2. The repositories must share a common starting history for the merge-based promotion commands above to work as intended.
3. I promote changes forward; I do not independently develop different versions in SIT or Prod.
4. Any emergency production fix must be propagated back to the source development line so that environments do not drift.
5. The three-repository model adds operational overhead. For Phase 2, I recommend using one canonical source repository and using bundle targets and deployment environments to manage environment-specific deployment settings.

### 9.10 Alternative: one repository with Dev, SIT and Prod branches

For comparison, I also demonstrate a single repository with these branches:

```text
main       -> Production integration line
sit        -> SIT / QA integration line
dev        -> Development integration line
feature/*  -> Individual work
hotfix/*   -> Urgent production fixes
```

A promotion in this model is a pull request from `dev` to `sit`, followed by a pull request from `sit` to `main`. Protected branch rules and required CI checks can be applied directly to those branches. Deployment jobs can then target GitHub Environments named `dev`, `sit` and `prod`.

I explain the trade-off: branch-based environment promotion keeps one commit history and makes PRs straightforward; environment-specific branches can still drift if changes are made independently. In many modern delivery systems, teams keep one mainline and promote the same immutable build artifact through different environments rather than treating each environment as a separate source-code copy.

---

## 10. Continuous Integration with GitHub Actions

This is the first automation component of the course. GitHub Actions is a workflow automation service integrated with GitHub repositories.

### 10.1 Concepts

| GitHub Actions concept | Meaning |
|---|---|
| Workflow | A YAML definition stored in `.github/workflows/` |
| Event | The event that starts the workflow, for example `push` or `pull_request` |
| Job | A group of steps executed on a runner |
| Runner | The VM or machine that executes the job |
| Step | A command or reusable action inside a job |
| Action | A reusable unit of workflow functionality |
| Secret | Sensitive data made available to a workflow without committing it to Git |
| Artifact | A file or package uploaded by a workflow for later inspection or use |
| Status check | The result of a workflow/job that can be required by branch rules |

### 10.2 Create a CI workflow

Create this file:

`.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  test:
    name: unit-tests
    runs-on: ubuntu-latest

    steps:
      - name: Check out source code
        uses: actions/checkout@v7

      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"

      - name: Run unit tests
        run: python -m unittest discover -s tests -v
```

I explain the YAML from top to bottom:

- `name` gives the workflow a readable name.
- `on` defines the events that trigger it.
- `push` runs the workflow when commits are pushed to `main`.
- `pull_request` runs the workflow when a PR targets `main`.
- `permissions` follows the least-privilege principle for the workflow token.
- `jobs` defines the work to execute.
- `runs-on` selects a GitHub-hosted runner.
- `steps` are executed in order.
- `uses` invokes a reusable GitHub Action.
- `run` executes a shell command on the runner.

The `run:` commands execute on the `ubuntu-latest` GitHub-hosted runner using the runner's shell (bash by default), regardless of whether a learner uses PowerShell or zsh locally. The action major versions shown (`v7`) reflect the current examples at the time this guide was prepared. I check the official action repository before teaching a future cohort because action major versions evolve. In security-sensitive production workflows, I explain the stronger practice of pinning actions to a verified full commit SHA and updating that pin deliberately.

### 10.3 Commit and push the workflow

```bash
git add .github/workflows/ci.yml
git commit -m "Add GitHub Actions CI workflow"
git push
```

Open the repository's **Actions** tab. I show learners how to inspect:

- Workflow run history.
- Triggering event and branch.
- Job status.
- Individual step logs.
- Failure messages.
- Re-run options.

### 10.4 Demonstrate a failing CI run

1. Change the expected output in a test so that it is incorrect.
2. Commit the change on a feature branch.
3. Push the branch and open a pull request to `main`.
4. Observe the workflow run and test failure.
5. Correct the test or application code.
6. Commit and push the correction.
7. Observe the new run pass.

I make the point that CI provides fast feedback. It does not guarantee that software is defect-free; it checks the rules and tests that the team has implemented.

### 10.5 Use the CI check as a branch rule

After the workflow has completed at least once, open the repository's ruleset and add the `unit-tests` job as a required status check for `main`. The exact status-check selector may display the job name or check name. I use a unique job name so that GitHub can identify the required check unambiguously.

Repeat the workflow and required-check configuration for `sample-app-sit` and `sample-app-prod` when teaching the three-repository model.

---

## 11. Continuous Delivery and environment promotion

In Phase 1, I teach the difference between a validated commit, a build artifact, and a deployment. The example deployment is intentionally simple so that the class can learn the control flow without requiring a cloud subscription or production infrastructure.

### 11.1 CI and CD are different responsibilities

| CI responsibility | CD responsibility |
|---|---|
| Validate source changes | Deploy a selected validated version |
| Run formatting, lint and tests | Select a target environment |
| Build an artifact | Apply environment configuration |
| Report pass/fail status | Enforce deployment approvals and sequencing |
| Prevent known-bad changes from merging | Record what version was deployed and where |

### 11.2 Understand the promotion sequence

I describe the promotion gate as:

```text
Development
  1. Developer commits and pushes code.
  2. CI runs tests.
  3. Change is reviewed and merged.
  4. A development deployment is performed.
          |
          v
SIT / QA
  5. The same version is promoted to SIT/QA.
  6. Functional, integration and regression tests are executed.
  7. The result is recorded.
          |
          v
Production
  8. A production promotion PR or release is created.
  9. Required checks and approval gates are satisfied.
 10. The approved version is deployed.
 11. Deployment status and version are recorded.
```

I emphasise that promotion should move a known version forward. I do not make unreviewed code edits directly in SIT or Prod to “fix” a release. A fix should be committed, tested and promoted through the established process.

### 11.3 Optional demonstration with GitHub Environments

Inside one public GitHub repository, open **Settings → Environments** and create:

- `dev`
- `sit`
- `prod`

I explain that an environment can hold environment-specific secrets/variables and deployment protection rules. For a free personal account, I use a public repository for this exercise. A production environment can require reviewers where the plan and repository visibility support it. A self-review is not an independent approval, so a second authorised account is needed to demonstrate a genuine reviewer gate.

### 11.4 Example deployment workflow (simulation)

Create `.github/workflows/deploy-simulation.yml`:

```yaml
name: Deployment Simulation

on:
  workflow_dispatch:
    inputs:
      target_environment:
        description: Environment to simulate
        required: true
        type: choice
        options:
          - dev
          - sit
          - prod
      release_version:
        description: Version label
        required: true
        type: string
        default: "1.0.0"

permissions:
  contents: read

jobs:
  deploy:
    name: simulate-deployment
    runs-on: ubuntu-latest
    environment: ${{ inputs.target_environment }}

    steps:
      - name: Check out the selected commit
        uses: actions/checkout@v7

      - name: Simulate deployment
        env:
          TARGET_ENVIRONMENT: ${{ inputs.target_environment }}
          RELEASE_VERSION: ${{ inputs.release_version }}
        run: |
          mkdir -p deployment-output
          printf 'Environment: %s\nVersion: %s\nCommit: %s\n' "$TARGET_ENVIRONMENT" "$RELEASE_VERSION" "$GITHUB_SHA" > deployment-output/deployment.txt
          cat deployment-output/deployment.txt
```

This workflow demonstrates manual dispatch, inputs, environment targeting and a deployment record. The commands inside `run:` execute on the Ubuntu runner in bash; they are not commands learners need to translate to PowerShell or zsh. It does **not** deploy an application to a real server. I state that clearly to learners. The actual deployment target will be introduced in Phase 2.

### 11.5 Run the workflow

1. Commit and push the workflow.
2. Open the repository's **Actions** tab.
3. Select **Deployment Simulation**.
4. Select **Run workflow**.
5. Choose `dev`, then use version `1.0.0`.
6. Inspect the run and output.
7. Repeat for `sit` and `prod`.
8. Configure the `prod` environment gate if a second reviewer account is available.

### 11.6 Release tags

I introduce tags as a way to identify a released commit:

```bash
git tag -a v1.0.0 -m "Training release 1.0.0"
git push origin v1.0.0
```

A release tag is a version marker. It is not the deployment itself. A later workflow can be triggered by a tag and deploy that exact version.

---

## 12. Troubleshooting lab

I deliberately include a short troubleshooting exercise. Learners should become comfortable inspecting the repository state before running a corrective command.

| Problem | First checks | Typical resolution |
|---|---|---|
| `git` command not found | Windows: `git --version`, `Get-Command git`; macOS: `git --version`, `command -v git` | Windows: install Git for Windows and reopen PowerShell; macOS: install Apple Command Line Tools and reopen the terminal |
| `code` command not found | `code --version`; Windows: `Get-Command code`; macOS: `command -v code` | Windows: rerun VS Code User Setup with **Add to PATH** and reopen PowerShell; macOS: run **Shell Command: Install 'code' command in PATH** from the Command Palette and reopen the terminal |
| Authentication failed | `gh auth status`, `git remote -v` | Re-authenticate with `gh auth login` or configure SSH/HTTPS credentials safely |
| Push rejected because remote has new commits | `git status`, `git fetch`, inspect `git log --graph` | Integrate remote changes with a deliberate merge or rebase, then push |
| No upstream branch | `git branch -vv` | `git push -u origin BRANCH_NAME` |
| Merge conflict | `git status` | Resolve the files, stage them, and complete or abort the merge |
| Wrong file staged | `git status`, `git diff --staged` | `git restore --staged FILE` |
| Accidentally committed a file locally | `git status`, `git log -1` | Amend or reset only if the commit is not shared; otherwise create a corrective commit |
| Accidentally committed a secret | Assume the secret is compromised | Revoke/rotate it immediately; removing the file from the latest commit is not enough to remove it from history |
| Deleted a local branch accidentally | `git reflog` | Recover the commit while it remains available in the reflog |
| CI fails | Open the Actions run and inspect the failing step | Reproduce the command locally, correct the issue, push a fix and re-check |
| Required check is missing | Confirm workflow path, trigger, branch and job name | Run the workflow on the target branch and select the correct check in the ruleset |

### 12.1 Non-negotiable safety practices

- Never paste a personal access token, password, private key or production secret into a source file, commit message, README, terminal screenshot or public issue.
- Never use `git push --force` against a shared protected branch as a routine fix.
- Inspect `git status` before and after corrective commands.
- Preview destructive clean operations with `git clean -n` before using `git clean -fd`.
- Use `git revert` when a shared commit must be reversed in a traceable way.
- Rotate a secret immediately if it is exposed; deleting it from the latest commit does not make it safe again.
- Use synthetic data in all public training repositories.

---

## 13. Capstone exercise

I use this capstone to check that learners can connect all the elements rather than just repeat isolated commands.

### Scenario

A small application is being developed and must be promoted through three stages: Dev, SIT/QA and Production. The team requires version history, feature branches, automated tests and controlled promotion.

### Learner tasks

1. Confirm that Git, GitHub CLI and VS Code are installed on Windows PowerShell or macOS zsh.
2. Configure Git identity and authenticate to GitHub.
3. Create the `sample-app-dev`, `sample-app-sit` and `sample-app-prod` repositories.
4. Build the starter project in the development repository and push the initial commit.
5. Configure the local `dev`, `sit` and `prod` remotes.
6. Seed SIT and Prod with the same initial commit history.
7. Add branch rules to protect `main` in all three repositories.
8. Create a feature branch using VS Code.
9. Make a change, stage only the intended files, commit and publish the branch.
10. Open a pull request and merge it after the CI check passes.
11. Demonstrate `git fetch`, `git pull`, `git push -u`, `git merge`, `git stash` and `git restore --staged`.
12. Prepare a promotion branch from Dev to SIT and open a PR in the SIT repository.
13. Complete SIT validation and promote the same change from SIT to Prod through a PR.
14. Run the deployment simulation for each environment.
15. Create and push a release tag.
16. Explain how the same workflow would be adapted for a Databricks project in Phase 2.

### Completion criteria

A learner completes Phase 1 when they can explain and demonstrate the following without relying on a pre-written command list:

- The difference between working directory, staging area, local repository and remote repository.
- The difference between `git fetch`, `git pull` and `git push`.
- The difference between a branch, a remote and an upstream branch.
- Why a feature branch and pull request are used.
- How a merge conflict is resolved safely.
- When to use stash, restore, reset and revert.
- Why `git push -u` is useful for a new branch.
- Why `--force-with-lease` is safer than `--force`, and why both are dangerous on shared branches.
- What a CI workflow, runner, job, step, artifact and deployment environment are.
- How a change is promoted from Dev to SIT/QA and then to Prod.

---

## 14. How Phase 1 connects to Phase 2

I keep Phase 1 platform-neutral. The same repository layout, branches, pull requests, GitHub CLI, YAML and CI workflow can later hold a Databricks project. Phase 2 can add a Databricks CLI, a `databricks.yml` bundle definition, environment targets and bundle validation or deployment steps without changing the Git fundamentals taught here.

Databricks Asset Bundles are now called **Declarative Automation Bundles** in current documentation; DAB remains a familiar abbreviation. I will verify Free Edition compatibility with a small bundle proof of concept when I plan Phase 2. Phase 1 makes no assumption that Free Edition provides isolated Dev, QA and Prod workspaces or supports every production deployment pattern. The current reference is [Databricks Declarative Automation Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles).

Azure DevOps and an Azure trial are outside this phase. They are not required to teach Git, GitHub, VS Code or GitHub Actions.

---

## 15. Official reference links

I use official documentation for product behaviour and check plan limits again before teaching a new cohort.

### Git, Windows, macOS, and Visual Studio Code

- Git documentation: <https://git-scm.com/docs>
- Pro Git book: <https://git-scm.com/book/en/v2>
- Git for Windows installation: <https://git-scm.com/install/win>
- Apple Command Line Tools: <https://developer.apple.com/xcode/resources/>
- Homebrew: <https://brew.sh/>
- WinGet documentation: <https://learn.microsoft.com/en-us/windows/package-manager/winget/>
- GitHub CLI installation: <https://cli.github.com/manual/installation>
- Visual Studio Code for Windows: <https://code.visualstudio.com/docs/setup/windows>
- VS Code command-line interface: <https://code.visualstudio.com/docs/configure/command-line>
- VS Code source control: <https://code.visualstudio.com/docs/sourcecontrol/overview>
- VS Code branches and worktrees: <https://code.visualstudio.com/docs/sourcecontrol/branches-worktrees>

### GitHub and GitHub Actions

- GitHub CLI quickstart: <https://docs.github.com/en/github-cli/github-cli/quickstart>
- GitHub CLI authentication: <https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli>
- Create a repository: <https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories>
- Protected branches: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>
- Repository rulesets: <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets>
- GitHub Actions: <https://docs.github.com/en/actions>
- Actions billing and usage: <https://docs.github.com/en/billing/concepts/product-billing/github-actions>
- GitHub Environments: <https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments>
- Build and test Python with GitHub Actions: <https://docs.github.com/en/actions/tutorials/build-and-test-code/python>

---

## 16. Instructor's closing message

I close Phase 1 with one principle: **Git records the history of change; CI checks the change; CD controls how a validated version moves to an environment.**

A developer should be able to explain not only which command to run, but also what state the repository is in before the command, what the command changes, and how to verify the result afterwards. Once learners understand that model, I can carry the same disciplines into later training on SQL projects, Python pipelines, notebooks, Databricks jobs, Declarative Automation Bundles and cloud deployment workflows.

