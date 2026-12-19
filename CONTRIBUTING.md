# Working on OpsHub

Keep `main` usable. Each small task gets an issue, a short-lived branch and a pull request. This is a team convention. GitHub branch protection is not configured.

## Start from the issue

Read the acceptance criteria and decide what evidence will show the change works. For [issue #2](https://github.com/ronnjoshua/OpsHub/issues/2), start from a clean working tree. If `git status` shows existing edits, save them on their own branch first.

```sh
git status
git switch main
git pull --ff-only origin main
git switch -c docs/2-local-audit
```

The branch pattern is `type/issue-number-short-description`. Use `docs` for guides, `feat` for new behavior, `fix` for repairs and `chore` for maintenance. Fast-forward only pulls stop if local and remote history have diverged.

## Review and commit

Follow the [audit runbook](docs/runbooks/local-audit.md) and write sanitized findings in `docs/local-audit-results.md`. Review only the files you intend to publish.

```sh
git add docs/local-audit-results.md
git diff --cached --check
git diff --cached
git commit -m "docs: record local toolchain audit"
git push -u origin docs/2-local-audit
```

The staged diff is the exact content of your next commit. Ignore rules are a backup, so inspect it for credentials and private data before committing.

## Open and merge a pull request

1. On GitHub, compare the topic branch against `main`. Use a short title such as `docs: record local toolchain audit`.
2. Include `Closes #2` in the description, replacing the number for other tasks. Describe the checks, observed results and rollback steps.
3. Review Files changed against the issue. Squash and merge once the criteria are met. This keeps one commit per task on `main` and closes the linked issue.
4. Switch back to `main` and run `git pull --ff-only origin main`. Remove the remote topic branch after confirming the merge.

If a merged change breaks the lab, use GitHub's Revert action to open a follow-up pull request. Verify recovery before closing the incident. Reverting Git alone cannot restore deleted data.
