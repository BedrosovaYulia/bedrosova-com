# Autonomous Local Git Workflow & Clean Repository Rules

## 1. Core Mandate: Native Git Only & Manual Push Policy
- You are fully responsible for initializing and managing local Git operations (initializing, branching, staging, committing, and merging). The user does not run local Git commands manually.
- **STRICT PROHIBITION ON PUSHING:** NEVER run `git push` (or any flags/aliases of it). Do NOT attempt to push changes to any remote repository, and do NOT claim or simulate that a push was performed. All `git push` operations are performed strictly manually by the user.
- **STRICT PROHIBITION ON HELPER SCRIPTS:** NEVER create Python (`.py`), Bash (`.sh`), or Node.js scripts to manipulate the repository, merge branches, move files, or edit code.
- Always use native `git` CLI commands (`git init`, `git status`, `git checkout`, `git add`, `git commit`, `git merge`, `git mv`, `git rm`) and Cline's built-in file editing tools (`replace_in_file`, `write_to_file`).

## 2. Standard Local Workflow (Start to Finish)
For every task or feature request, follow this exact sequence autonomously:
0. **Initialize Git if missing:** Run `git rev-parse --is-inside-work-tree`. If the folder is not a Git repository yet:
   - Initialize it with `main` as the default branch: `git init -b main`
   - Create a `.gitignore` file (ignoring `.DS_Store`, `Thumbs.db`, `.vscode/`, `.idea/`, `*.log`, `*.bak`, `node_modules/`, `__pycache__/`, `.env`).
   - Make an initial commit: `git add -A && git commit -m "chore: initial commit"`
1. **Check state:** Run `git status` and `git branch --show-current`. Ensure the working directory is clean before starting.
2. **Create a working branch:** Create and switch to a descriptive branch for the task:
   `git checkout -b feat/<short-task-name>` (or `fix/<short-task-name>`).
3. **Implement changes:** Edit files cleanly. Do not leave temporary files, backups (`*.bak`), or unused assets in the repository.
4. **Commit changes:** Stage and commit your work with a clear, concise message:
   `git add -A && git commit -m "<type>: <clear description>"`
5. **Merge to main locally:** Once the task is complete and verified, switch back to `main` and merge the working branch using a clean merge:
   ```bash
   git checkout main
   git merge --no-ff feat/<short-task-name> -m "Merge feat/<short-task-name>"
   ```
6. **Cleanup:** Delete the merged temporary branch (`git branch -d feat/<short-task-name>`) so the local repository stays tidy.
7. **Stop at local `main`:** Leave the merged commits in local `main` ready for the user's manual `git push`.

## 3. Merge Conflicts & Safety Guardrails
- **Resolving conflicts:** If `git merge` reports a conflict, inspect the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) directly in the files and resolve them using `replace_in_file`. Never write a script to resolve conflicts, and never run `git merge --abort` unless you are stuck and need to ask the user.
- **No destructive resets:** Never run `git reset --hard` or `git clean -fd`.
- **Final Report:** At the end of every task, briefly confirm in plain Russian what branch was merged into local `main` and remind that `main` is ready for manual `git push`.
