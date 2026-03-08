---
name: gh-address-comments
description: Help address review/issue comments on the open GitHub PR for the current branch using gh CLI; verify gh auth first and prompt the user to authenticate if not logged in.
---

# PR Comment Handler

Guide to find the open PR for the current branch and address its comments with gh CLI.

## Prerequisites

Ensure `gh` is authenticated (run `gh auth login` once), then run `gh auth status` so `gh` commands succeed.

## 1) Inspect comments needing attention

Run the fetch_comments.py script which will print out all the comments and review threads on the PR:

```bash
python3 "$OPENCLAW_SKILL_DIR/fetch_comments.py"
```

## 2) Ask the user for clarification

- Number all the review threads and comments and provide a short summary of what would be required to apply a fix for it
- Ask the user which numbered comments should be addressed

## 3) If user chooses comments

- Apply fixes for the selected comments

## Notes

- If gh hits auth/rate issues mid-run, prompt the user to re-authenticate with `gh auth login`, then retry.
