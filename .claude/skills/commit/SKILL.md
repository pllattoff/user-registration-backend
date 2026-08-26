---
name: commit
description: Stage all changes and create a descriptive local commit. Do not run tests, Checkstyle, or push changes.
---

# Commit

Use this skill to stage all current changes and create a local commit.

## Steps

1. Inspect the current working tree and understand the changes.

2. Stage all changes:
   `git add -A`

3. Inspect the staged diff:
   `git diff --cached`

4. Generate a concise commit message that accurately describes the staged changes.

5. Create the commit using the generated message.

6. Do not run tests.

7. Do not run Checkstyle.

8. Do not push changes to the remote repository.

9. Do not modify or revert the user's changes.

10. After the commit, report the commit hash and commit message.