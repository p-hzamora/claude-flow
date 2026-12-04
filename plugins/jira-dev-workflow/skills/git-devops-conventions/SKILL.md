---
name: git-devops-conventions
description: DevOps-mandated regex validation for branch names and commit author email used across this team's git workflow. Use before creating a branch, or whenever git identity needs validating against company policy. For the commit-message format itself, see the `git-commit` skill (`commit-cli`) instead.
---

# Non-negotiable regexes (this skill's scope)

These come from DevOps and are enforced elsewhere in CI. Validate against them locally, verbatim, before any git side effect (branch creation, push):

- Branch name: `(develop|test|staging|main)|((feature|bugfix|hotfix)\/[A-Z][A-Z]{1,32}-\d+([-_].*)?)`
- Commit author email: `@(stidea\.com|grupo-st\.es|stanalytics\.es|noreply\.gitlab\.com)$`

## Commit-message format lives elsewhere

The commit-message regex is **not** duplicated here. It's owned by the `commit-cli` CLI and its `git-commit` skill, which writes compliant titles and validates them (`commit-cli check "<title>"`, `commit-cli check-range <range>`). If `commit-cli` is missing, install it per the commit_cli README's install instructions (https://github.com/p-hzamora/commit_cli#install).

## How to validate

Validate a branch name (against the branch regex above) with Python `re.fullmatch` against the exact pattern string. The commit-author-email pattern is a domain-suffix check (leading `@`, trailing `$`, no leading `.*`) and is unsatisfiable under `fullmatch` — validate it with `re.search` instead, keeping `fullmatch` for the branch name. Do this via a heredoc `python3` one-liner in Bash, to avoid shell-escaping mistakes. Never hand-roll a looser check beyond this documented exception, and never normalize, truncate, or auto-correct a string that fails — report the exact regex, the exact string, and why, then stop.

## Single source of truth

Branch-name and author-email patterns live only here. `jira-dev-workflow` and `mr-robot` invoke this skill for those two — if DevOps changes either, edit it here once. Because a skill is read fresh via the Skill tool on each invocation (unlike an agent's own frontmatter/body, which is snapshotted at session start), callers pick up the change on their very next call — no session restart needed, and nothing to keep in sync by hand across agent files.

## Review Checklist

- [ ] The branch name was checked with the exact branch regex before any branch or push side effect.
- [ ] The commit author email was checked with `re.search` against the exact suffix regex.
- [ ] Commit-title format was delegated to `commit-cli`, not duplicated here.
- [ ] A failed validation was reported without silently normalizing or correcting the value.
