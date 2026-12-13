# Git Commands — Quick Reference

A working cheat sheet for Module 3, grouped by what you're trying to do. Each command says what it does, plus a 🔐 note where it matters for security. For the *why* behind them, see the lesson notes: [3.1](3.1-object-model.md) · [3.2](3.2-workflows-pull-requests.md) · [3.3](3.3-remotes.md) · [3.4](3.4-undoing-mistakes.md) · [3.5](3.5-secrets-in-history.md).

> **The flow to keep in your head:** working directory → `git add` → staging area (index) → `git commit` → local repo → `git push` → remote (GitHub).

---

## 1. One-time setup

| Command | What it does |
|---|---|
| `git config --global user.name "Darien Banks"` | Name stamped on your commits |
| `git config --global user.email "<github-noreply-email>"` | Email stamped on your commits (use GitHub's noreply address to keep your real email out of public history) |
| `git config --global init.defaultBranch main` | New repos start on `main` instead of `master` |
| `git config --global pull.rebase false` | Make `git pull` merge by default (set `true` if you prefer rebase) |
| `git config --global --list` | Show every global setting |
| `git config --global core.editor "code --wait"` | Use VS Code for commit messages |

### Signed commits (SSH key)
| Command | What it does |
|---|---|
| `ssh-keygen -t ed25519 -C "<github-noreply-email>"` | Create a key pair (the `.pub` file goes to GitHub as a **Signing key**) |
| `git config --global gpg.format ssh` | Tell Git to sign with SSH instead of GPG |
| `git config --global user.signingkey ~/.ssh/id_ed25519.pub` | Which key signs |
| `git config --global commit.gpgsign true` | Sign **every** commit automatically (no need for `-S`) |
| `git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers` | File Git uses to *verify* SSH signatures locally |
| `git log --show-signature -1` | Check the last commit's signature (`Good "git" signature`) |

🔐 The author name/email is plain text anyone can fake. The signature is the proof. Branch protection can **require** signed commits.

---

## 2. Start a repo

| Command | What it does |
|---|---|
| `git init` | Turn the current folder into a repo (creates `.git/`) |
| `git clone <url>` | Download a repo + full history into a new folder |
| `git clone <url> <folder>` | Same, into a folder name you choose |

---git push 

## 3. Everyday loop: look → stage → commit

| Command | What it does |
|---|---|
| `git status` | What's changed, what's staged, which branch you're on. **Run it constantly.** |
| `git status -s` | Short one-line-per-file version |
| `git diff` | Changes **not yet staged** |
| `git diff --staged` | Changes **staged** and about to be committed |
| `git add <file>` | Stage one file |
| `git add .` | Stage everything in this folder and below |
| `git add -p` | Stage piece by piece (review each change — good way to catch a stray secret) |
| `git commit -m "message"` | Commit what's staged |
| `git commit -S -m "message"` | Commit and sign it (not needed if `commit.gpgsign true`) |
| `git commit --amend` | Fix the **last** commit's message or add a forgotten file (rewrites it — only before pushing) |
| `git rm <file>` | Delete a file and stage the deletion |
| `git rm --cached <file>` | Stop tracking a file but keep it on disk (e.g. a `.env` you committed by mistake — then add it to `.gitignore`) |
| `git mv <old> <new>` | Rename/move and stage it |

🔐 `git add .` is the #1 way secrets get committed. Check `git status` / `git diff --staged` before every commit, and keep `.env`, keys and `*.pem` in `.gitignore`.

---

## 4. History & inspecting

| Command | What it does |
|---|---|
| `git log` | Full commit history |
| `git log --oneline` | One line per commit (short SHA + message) |
| `git log --oneline --graph --all` | Branch/merge picture of the whole repo |
| `git log -p <file>` | Every change ever made to one file |
| `git log -S "text"` | Find commits that added or removed a string (great for "when did this key get in?") |
| `git show <hash>` | One commit's details + its diff |
| `git blame <file>` | Who last changed each line, and in which commit |
| `git reflog` | Every place HEAD has been — your **undo-the-undo** safety net after a bad `reset` |

### Plumbing (under the hood — Lesson 3.1)
| Command | What it does |
|---|---|
| `git cat-file -t <hash>` | Object type: blob, tree or commit |
| `git cat-file -p <hash>` | Print an object's contents (try `HEAD`, then the tree hash it shows) |
| `git hash-object <file>` | The SHA Git would name this content (identical content → identical hash) |
| `git ls-tree HEAD` | The tree (filenames → blobs) for the current commit |
| `cat .git/HEAD` | Which branch HEAD points at |
| `cat .git/refs/heads/main` | The commit SHA a branch points to (a branch really is just this file) |

---

## 5. Branches

| Command | What it does |
|---|---|
| `git branch` | List local branches (`*` = current) |
| `git branch -a` | Include remote-tracking branches |
| `git switch <branch>` | Move to a branch |
| `git switch -c <branch>` | Create a branch and move to it |
| `git switch main && git pull && git switch -c feature/x` | Start a feature from a clean, up-to-date `main` |
| `git branch -d <branch>` | Delete a merged branch |
| `git branch -D <branch>` | Force-delete an unmerged branch (⚠️ loses its commits unless they're elsewhere) |
| `git branch backup-before-reset` | Free insurance before anything risky |
| `git push origin --delete <branch>` | Delete the branch on GitHub |

---

## 6. Merge & rebase

| Command | What it does |
|---|---|
| `git merge <branch>` | Bring `<branch>` into the current branch (two-parent merge commit if histories diverged) |
| `git merge --abort` | Back out of a merge with conflicts |
| `git rebase main` | Replay your branch's commits on top of `main` (**new SHAs** — rewrites history) |
| `git rebase --continue` / `--abort` | Carry on after fixing a conflict / give up |

**Resolving a conflict:** open the file → pick the right end state between `<<<<<<<`, `=======`, `>>>>>>>` → delete the markers → `git add <file>` → `git commit` (or `git merge/rebase/revert --continue`).

🔐 Golden rule: **never rebase commits you've already pushed/shared.** Rewriting shared history breaks teammates and the audit trail.

---

## 7. Remotes (Lesson 3.3)

| Command | What it does |
|---|---|
| `git remote -v` | Show where `origin` points |
| `git remote add origin <url>` | Connect a local repo to GitHub |
| `git remote set-url origin <url>` | Change it (e.g. after renaming the repo on GitHub, or HTTPS → SSH) |
| `git push -u origin <branch>` | First push of a branch + set tracking |
| `git push` | Send new commits (after tracking is set) |
| `git fetch` | Download new remote commits **without** touching your files |
| `git pull` | `fetch` + merge into your current branch |
| `git pull --rebase` | `fetch` + rebase (no merge commit) |
| `git status` (after `fetch`) | See "ahead/behind origin/main" |

🔐 Being **authenticated** (SSH key / token) ≠ being **allowed** to push to a protected `main` — that's a separate gate (`GH013` rejection). Never use `git push --force` on a shared branch; if you truly must on your own branch, use `git push --force-with-lease` (refuses if someone else pushed).

---

## 8. Undoing mistakes (Lesson 3.4)

**First ask: have I pushed it?**

| Situation | Command | What it does |
|---|---|---|
| Edited, not staged | `git restore <file>` | Throw away the edit (⚠️ unrecoverable) |
| Staged by accident | `git restore --staged <file>` | Unstage, keep the edit |
| Committed, **not pushed** | `git reset --soft HEAD~1` | Undo the commit, keep changes **staged** |
| | `git reset HEAD~1` (`--mixed`) | Undo the commit, keep changes **unstaged** |
| | `git reset --hard HEAD~1` | Undo the commit **and wipe the changes** ⚠️ |
| **Already pushed** | `git revert <hash>` | New commit that undoes it — history kept, safe to push |
| Revert hit a conflict | fix file → `git add <file>` → `git revert --continue` | Finish the revert |
| "I reset too far" | `git reflog` → `git reset --hard <hash-from-reflog>` | Get the lost commit back |

### Stash (park work without committing)
| Command | What it does |
|---|---|
| `git stash` | Shelve uncommitted changes, clean working dir |
| `git stash -u` | Include untracked files too |
| `git stash list` | See what's shelved |
| `git stash pop` | Bring the latest back (and drop it from the stash) |

---

## 9. Secrets in history (Lesson 3.5)

| Command | What it does |
|---|---|
| `gitleaks detect --source . -v` | Scan the repo's **full history** for secrets |
| `gitleaks protect --staged -v` | Scan only what's staged (what a pre-commit hook runs) |
| `git log -S "AKIA"` | Find commits that touched an AWS-key-looking string |
| `git filter-repo --path <file> --invert-paths` | Remove a file from **all** history (separate install; rewrites every SHA → force-push + everyone re-clones) |

🔐 Order of operations for a leaked secret: **1) rotate/revoke it** (assume it's compromised) → 2) remove it from the code + add to `.gitignore` → 3) optionally scrub history. Deleting it in a new commit or reverting does **not** remove it from old commits.

> Newer Gitleaks versions also have `gitleaks git` / `gitleaks dir` subcommands. Fill in the exact commands you ran here when you finish 3.5.

---

## 10. Tags & releases

| Command | What it does |
|---|---|
| `git tag` | List tags |
| `git tag -a v1.0 -m "First release"` | Annotated tag on the current commit |
| `git tag -s v1.0 -m "First release"` | Signed tag (provenance for a release) |
| `git push origin v1.0` / `git push --tags` | Send tags to GitHub (they don't go with a normal push) |

---

## 11. `.gitignore` essentials

```gitignore
# secrets & creds
.env
*.pem
*.key
credentials*
# OS / editor noise
.DS_Store
Thumbs.db
.vscode/
# build output
node_modules/
__pycache__/
*.tfstate
*.tfstate.*
.terraform/
```

| Command | What it does |
|---|---|
| `git check-ignore -v <file>` | Which `.gitignore` rule (if any) is ignoring a file |

🔐 `.gitignore` only stops **untracked** files. If a file is already committed, ignoring it does nothing — `git rm --cached <file>` first (and rotate it if it's a secret). Terraform state files often contain secrets — never commit `*.tfstate`.
