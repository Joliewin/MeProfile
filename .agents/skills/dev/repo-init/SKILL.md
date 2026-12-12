---
name: repo-init
description: Use when setting up a new project's dependencies, local environment, or Git repository, or asking for a first-commit and push checklist.
---

# New project setup

1. **Confirm scope and detect the stack.** For a reference request, provide the checklist without making changes. For setup, identify the runtime and dependency manager from the README, manifests, and lockfiles in the intended root (for example, `package.json` plus `pnpm-lock.yaml` indicates pnpm).
2. **Check the Git root and prepare `.gitignore`.** From the intended root, run `git rev-parse --show-toplevel`. If it returns a different root, stop unless the user confirms the parent repository is the target. If no repo exists, run `git init -b main`. Before staging, merge relevant patterns into `.gitignore`. Add `.venv/` for Python projects that use it, plus any stack-specific dependency and build outputs. Ignore rules do not remove files already tracked or staged.

   ```gitignore
   .env
   .env.*
   !.env.example
   .venv/
   ```

3. **Set up the local environment, then install dependencies.** For Python projects using a plain virtual environment, create `.venv` with `py -m venv .venv` on Windows or `python3 -m venv .venv` on POSIX. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell, `.venv\Scripts\activate.bat` in Command Prompt, or `. .venv/bin/activate` in a POSIX shell. If needed, keep real values in the ignored local `.env` and put only variable names and safe placeholders in `.env.example`. Then use the detected manager and existing manifest or lockfile to install dependencies.
4. **Review before staging and committing.** Run `git status --short` and `git diff --cached` before staging. If the index contains unrelated pre-existing entries, leave them untouched and stop before staging or committing. After checking the ignore rules, use `git add .` in a fresh repo; in an existing repo, stage only intended paths. Recheck status and the staged diff for unintended files and secrets before running an authorized `git commit -m "Initial commit"`.
5. **Use `main` for a fresh repo.** If an already initialized fresh repo has a differently named current branch, rename it after the first commit with `git branch -m main` only when appropriate and authorized and no local `main` exists. Preserve existing history and branches.
6. **Publish to an empty remote when requested.** Confirm the current branch is `main` and inspect `git remote -v`. If `origin` is missing, add it with `git remote add origin "<remote-url>"`; reuse it only if its URLs match the intended remote. Preserve an existing remote or branch on mismatch. Check that `git ls-remote "<remote-url>"` succeeds and returns no refs; if it returns refs or fails, resolve that before publishing. Push with `git push -u origin main`, then confirm the upstream with `git branch -vv`.
