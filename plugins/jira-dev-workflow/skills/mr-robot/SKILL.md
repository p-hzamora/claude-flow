---
name: mr-robot
description: Get finished local work into a GitLab merge request when `glab` and GitLab API tokens are blocked - validate, rebase onto the target, re-run checks, push, then create (and, when asked and allowed, approve) the MR by driving the GitLab web UI in Orca's embedded browser. Use when the user says "use /mr-robot", "push the changes to develop", or "open an MR for this branch" in a repo whose origin is on gitlab.com.
---

# mr-robot

Procedure for turning committed local work into a GitLab merge request through the web
UI. `glab` and API tokens are blocked by the company, so the MR is created by driving
gitlab.com in Orca's embedded browser with the `orca` CLI.

Load the browser guide before the browser steps: `orca skills get orca-cli` and
`orca skills get orca-cli --reference references/browser.md`. Pass `--page
<browserPageId>` on every browser command.

## Related skills

Every regex this procedure must satisfy is owned elsewhere; invoke those skills instead
of restating their patterns:

- `/skills:commit-message-generator` - the commit-message regex. Every commit you create
  and the MR title must match it (title-only, no body, no footer).
- `git-devops-conventions` - branch-name and commit-author-email regexes.
- `atlassian-jira-mcp` - the Jira site used for ticket links.

## Inputs from the invocation

- **Target branch:** `develop` unless the user's phrase names another (`test`,
  `staging`, `main`).
- **Push consent:** pushing is outward-facing. Proceed without asking only when the
  invocation already asks to push ("push the changes to develop"); otherwise confirm.
- **Approve, squash, delete source branch, merge:** only when the user asked for them.

## Procedure

1. **Preconditions.** Inside a Git repo whose `git remote get-url origin` host is
   `gitlab.com`; stop otherwise. If the working tree has uncommitted changes, commit
   them with the `commit-message-generator` skill (title-only commits, no body, no
   footer, no Co-Authored-By).
2. **Validate** with the `git-devops-conventions` skill, using its exact regexes and
   methods (branch with `re.fullmatch`, author email of every commit to push with
   `re.search`). A failing email is a stop: report it, never rewrite authorship.
   If the local branch name fails (common for worktree branches such as
   `eva-1498-check-implementation`), derive a compliant remote name from the Jira key,
   e.g. `feature/EVA-1498`, validate that name, and push `HEAD` to it. Ask the user when
   the key or the prefix (`feature`/`bugfix`/`hotfix`) is ambiguous.
3. **Rebase before pushing.** `git fetch origin`, then `git rebase origin/<target>`. On
   conflicts, `git rebase --abort`, then stop and report the conflicting files; never
   auto-resolve.
4. **Never bump the package version.** The GitLab pipeline bumps it after the merge
   (`build(cicd): Bump version to X.Y.Z`) and publishes to Nexus. Keep the target's
   version line as-is; if a commit to push changes it, stop and ask.
5. **Re-run the project's checks** after the rebase. Detect them from the repo (e.g.
   `poetry run pytest`, `poetry run mypy .`, `poetry run ruff check .` when configured
   in `pyproject.toml`). Stop on any failure and report the shortest decisive output.
6. **Push.** Read the remote state with `git ls-remote origin refs/heads/<source>`.
   - No remote branch: `git push origin HEAD:refs/heads/<source>`.
   - Remote branch exists (rebased history):
     `git push --force-with-lease=<source>:<sha from ls-remote> origin HEAD:refs/heads/<source>`.
   Never plain `--force`.
7. **Write the MR text** to a file in the scratchpad:
   - Title: conventional, matching `commit-message-generator`'s pattern, with the Jira
     key as scope when one exists, e.g. `feat(EVA-1498): <summary>`.
   - Description (Markdown): changes, notes for consumers, verification results from
     step 5, the Jira link when a key exists
     (`https://stidea-atlantis.atlassian.net/browse/<KEY>`, per `atlassian-jira-mcp`),
     ending with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
8. **Open the new-MR form.** Derive `<namespace>/<project>` from the origin URL
   (`git@gitlab.com:<ns>/<proj>.git` or `https://gitlab.com/<ns>/<proj>.git`; the
   namespace may contain subgroups), then:
   `orca tab create --url "https://gitlab.com/<ns>/<proj>/-/merge_requests/new?merge_request%5Bsource_branch%5D=<url-encoded source>&merge_request%5Btarget_branch%5D=<target>" --json`
   and keep `result.browserPageId`.
9. **Sign-in gate.** If the page shows a sign-in, SSO, or passkey prompt (or effects
   report `passkeyRequest`), stop and ask the user to sign in in that tab, then
   continue. Never type or handle credentials.
10. **Fill and submit.** `snapshot --interactive`, then fill the title with `fill
    --value` and the description with `fill --value-stdin < <file>`. If the description
    is the rich-text editor, switch it to plain-text/Markdown editing first. Check
    "Delete source branch" or "Squash commits" only if the user asked. Click "Create
    merge request", then `wait --fn "/\/-\/merge_requests\/\d+/.test(location.pathname)"`
    and read the MR URL from the result (or `tab current --json`). If GitLab shows an
    error instead (e.g. an MR already exists for the branch), report it.
11. **Approve.** Only if the user asked and the MR page offers "Approve"; click it. If
    self-approval is disabled or the button is absent, report that; never work around
    it. Never click "Merge" unless the user explicitly asks.
12. **Report:** MR URL, source and target branches, the commits included
    (`git log --oneline origin/<target>..HEAD`), approval outcome, and the pipeline
    status visible on the MR page.

## Review Checklist

- [ ] Origin is on gitlab.com and all work was committed with title-only messages.
- [ ] Pushed branch name and every pushed commit's author email passed
      `git-devops-conventions`' exact regexes.
- [ ] The branch was rebased onto freshly fetched `origin/<target>` before the push; no
      conflict was auto-resolved.
- [ ] No commit to push bumps the package version.
- [ ] Project checks passed after the rebase, with the output recorded.
- [ ] The push used no plain `--force`; an existing remote branch was updated with
      `--force-with-lease` pinned to the `ls-remote` SHA, and pushing had the user's
      consent.
- [ ] No credentials were handled; sign-in was left to the user.
- [ ] Approve and merge were clicked only when asked and offered.
- [ ] The report gives the MR URL, branches, commits, and pipeline status.
