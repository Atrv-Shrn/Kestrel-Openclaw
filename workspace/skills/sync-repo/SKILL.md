---
name: "sync-repo"
description: "Update working copies in repos/ by pulling latest from main for each repo."
---

# sync-repo

Pulls latest from main for each repo found in repos/. Runs on the host (git repos live in repos/).

## Steps

1. For each subdirectory in repos/:
   ```
   cd repos/<repo-name>
   git status --porcelain
   ```
   - If uncommitted changes exist → STOP, report which repo and what files. Don't overwrite.
   - If clean → `git pull origin main` (or the repo's actual default branch, if different)

2. Report which repos updated and which were skipped.

## Rules
- Never force pull or stash over local changes.
- If a repo is on a non-main branch, report it but still pull.
- There's no fixed repo list here — it's whatever you've dropped into repos/.
