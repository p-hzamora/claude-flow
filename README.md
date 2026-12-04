# claude-flow

Private multi-host plugin marketplace for SDD/Jira/Python and frontend workflows. Claude Code
and OpenAI Codex reuse the same skill files; each plugin has a host-specific manifest
only where the host requires one.

Every shared skill has a task-specific `Review Checklist`; agents complete every
applicable item before reporting skill-scoped work done.

## Plugins

- **skills** — cross-cutting, language-agnostic skills reused across plugins:
  `grill-with-context`, `claude-sdk-expert`, `graphify`,
  `api-rest-designer`, `git-worktree-management` (safe, deterministic Git worktree
  lifecycle management), `sdd-workflow` (stack-agnostic SDD orchestration methodology
  with one isolated, planning-ID-bound worktree per implementation task — any stack
  orchestrator, e.g. `sdd-python-orchestrator` below or a future
  `sdd-docker-orchestrator`, invokes this first, then layers its own stack context
  on top), `handoff` (user-invoked only, via `/handoff` — compacts the conversation
  into a portable markdown handoff document in the OS temp dir for a fresh agent, a
  colleague, or a forked side task to pick up; not a `/compact` replacement),
  `prototype` (builds a throwaway UI-variations-behind-a-toggle or state-machine
  terminal REPL in its own directory to settle a design question code can answer
  and words can't; pairs with `handoff` to carry the decision back),
  `scaffold-catalog` plus the `template-scaffolder` agent (authors a template catalog's
  `config.yaml` and drives its `scaffold` CLI: sandbox comparisons first, final render
  only after the output path is authorized; any language or pattern), `zsh-shell`
  (portable zsh aliases, functions, and secrets placement for macOS, Linux, and WSL;
  the `zsh-alias.sh` helper adds, removes, and lists aliases deterministically).
- **latex-tools** — document-agnostic LaTeX tooling: the `latex-expertise` skill
  preserves existing document design systems while editing, reviewing, diagnosing, and
  transforming approved structured Markdown into source; `markdown-to-latex-author`
  creates organized `.tex` files and `latex-2-pdf-exporter` compiles a caller-approved
  root document into a verified PDF without changing its content or design.
- **python-suite** — reusable Python/DDD/FastAPI/SQLAlchemy agents and skills, each
  independently usable (not only reachable through an orchestrator):
  - Agents: `sdd-python-orchestrator`, `ddd-architect`, `ddd-auditor`, `ddd-scaffolder`, `ddd-reviewer`, `ddd-implementer`,
    `fastapi-endpoint-builder`, `fastapi-reviewer`,
    `orm-model-inspector`, `ruff-linter`, `sqlalchemy-expert-fixer`, `test-writer`
  - Skills: `ddd-hexagonal-python` (the framework-agnostic DDD foundation: bounded-context-first DDD/CQRS, ports/adapters topology, composition root, `raised`-based error model, the interface adapter contract, and single-service, modular-monolith, and microservice deployment shapes), `ddd-interface-fastapi` (FastAPI delivery on that foundation), `ddd-interface-cli` (Typer CLI delivery on that foundation, including agent-facing design), `fastapi-async-patterns` (including typed application state and request access), `sqlalchemy-orm`,
    `python-syntax` (the single source of truth for Python language and style rules), `pytest`, `pytest-coverage`
  - No Jira coupling. Depends on `skills` (for `sdd-workflow` plus the general ones).
- **jira-dev-workflow** — `jira-dev-workflow` (commits through the `git-commit` skill, then pushes) +
  `jira-tech-lead-reviewer` (read-only branch review: resolves the ticket from the
  branch name, delegates DDD/SOLID/CQRS compliance to `ddd-reviewer`/`fastapi-reviewer`,
  checks lint/tests, reconciles the diff against the ticket), plus two skills the agents
  invoke: `git-devops-conventions` (the branch-name/author-email regexes below)
  and `atlassian-jira-mcp` (site disambiguation, credentials, the REST fallbacks for
  attaching/creating issues, transitions, comments), plus `mr-robot` (user-invoked: rebase,
  check, push, and create a GitLab MR through Orca's browser when `glab` is blocked).
  The commit-message rules are owned
  by the external `commit-cli` CLI (`git-commit` skill), not by `git-devops-conventions` — see below.
  Depends on `skills`, `python-suite`, and `latex-tools`. Its required Phase 6
  ticket-closeout Markdown follows the C4 model structure (Context/Container/Component/
  Code, text sections only, no diagrams), is preserved as the canonical source, and is
  delegated to `latex-tools` for LaTeX authoring and verified PDF export.

- **obsidian-vault** — one shared Obsidian vault with a `repos/<repo>/` folder of durable
  context per repository, reached only through the Obsidian MCP: `obsidian-vault-conventions` (location, creation steps,
  note schema, admission rule, retrieval protocol), `vault-writer` (the only writer) and
  `vault-reader` (read-only, returns distilled answers), `learn` (`/learn <topic>`:
  researches and teaches a topic, saving approved notes to `learning/<topic>/`). No
  dependencies; the Obsidian MCP server is not bundled. Automatic capture after commits
  lives in the standalone [noesis](https://github.com/p-hzamora/noesis) tool, not here.

- **playwright-tools** — Playwright Test (TypeScript/JavaScript) tooling for frontend
  end-to-end testing, self-contained:
  - Agents: `playwright-test-writer`, `playwright-reviewer` (read-only), `playwright-debugger`
    (read-only, returns a diff)
  - Skills: `playwright-testing`, `playwright-config-and-ci`, `playwright-debugging`,
    `playwright-network-and-auth`
  - Script: `pw-check.py` (deterministic spec anti-pattern check, run before any review)
  - No dependencies.

- **typescript-suite** — framework-independent TypeScript conventions, design, and testing:
  `typescript-syntax` (mandatory, detailed language profile), `typescript-clean-code`
  (SOLID and responsibility boundaries), and `typescript-testing` (unit/contract/type
  tests), plus `typescript-implementer` and read-only `typescript-reviewer` agents.
  No dependencies. See [typescript-suite](docs/typescript-suite.md).
- **frontend-tools** — React and feature-based application development:
  `react-practices`, `feature-architecture`, `react-feature-integration`,
  `frontend-scaffolding`, and `frontend-testing`. Depends on `typescript-suite` for
  language rules; `typescript-practices` remains a compatibility entry point only.
  Both plugins ship local references without external URLs.
  See [frontend-tools](docs/frontend-tools.md).
- **omarchy-tools** — Hyprland on Omarchy: the `hyprland-workflow` skill and the
  read-only `hypr-inspect.sh` helper (who owns a key binding, focused window class for
  rules, monitor layout, reload plus `configerrors` check). Complements the built-in
  `omarchy` skill. No dependencies; install only on Omarchy machines.
  See [omarchy-tools](docs/omarchy-tools.md).

## Dependency graph

```
frontend-tools    --depends on-->  typescript-suite
jira-dev-workflow  --depends on-->  skills
                   --depends on-->  python-suite  --depends on-->  skills
                   --depends on-->  latex-tools
```

## Not bundled

- **Atlassian MCP server** — `jira-dev-workflow` calls the `claude.ai Atlassian MCP` connector's
  `mcp__claude_ai_Atlassian_MCP__*` tools directly (not the deprecated `Atlassian Rovo` V1 one).
  Each teammate must configure and authenticate their own Atlassian MCP connection;
  this marketplace does not install or configure it.

## Non-negotiable regexes

Two owners. Neither pattern is inlined here — read them at the source, so there's
exactly one copy of each in the whole repo:

- **Branch name** and **commit author email** — owned by the `git-devops-conventions`
  skill (`plugins/jira-dev-workflow/skills/git-devops-conventions/SKILL.md`).
  `jira-dev-workflow.md` and `mr-robot` invoke it rather than each carrying their own
  copy.
- **Commit message** — owned by the `commit-cli` CLI and its `git-commit` skill
  (external; install per the commit_cli README's install instructions (https://github.com/p-hzamora/commit_cli#install)).
  `jira-dev-workflow` invokes it to plan, validate, and create commits. There is no
  fallback: without `commit-cli`, install it.

If DevOps changes one, edit it at its owning skill only.

## Install (teammates)

```
/plugin marketplace add git@github-personal:p-hzamora/claude-flow.git
/plugin install jira-dev-workflow
```
Installing `jira-dev-workflow` auto-enables `skills` and `python-suite` transitively.

Want just the Python suite, no Jira? `/plugin install python-suite` on its own — e.g. to
run `test-writer` standalone on a repo without going through any planning/ticket flow.

Building a suite for another stack (e.g. `docker-suite` with an `sdd-docker-orchestrator`)?
Have it depend on `skills` and invoke the `sdd-workflow` skill the same way
`sdd-python-orchestrator` does — the orchestration process is shared, only the
stack-specific context in the agent's own file differs.

## Use with Codex / ChatGPT

The same marketplace is legacy-compatible with Codex. Each plugin also contains a
`.codex-plugin/plugin.json` manifest whose `skills` entry points at the existing
`skills/` directory, so no skill files are copied or renamed.

From the repository root, add the marketplace to Codex once:

```
codex plugin marketplace add /absolute/path/to/claude-flow
codex plugin list
codex plugin add skills@claude-flow
codex plugin add python-suite@claude-flow
codex plugin add latex-tools@claude-flow
codex plugin add obsidian-vault@claude-flow
codex plugin add typescript-suite@claude-flow
codex plugin add frontend-tools@claude-flow
# Add jira-dev-workflow@claude-flow after its three dependencies above when needed.
```

The native Codex catalog is [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json).
It lists the same plugin folders as the Claude marketplace, with Codex-specific
availability metadata. Codex plugin manifests do not currently declare dependencies,
so install `skills` explicitly before `python-suite`, then install `latex-tools`,
and install `jira-dev-workflow` after its three dependencies. Install `typescript-suite`
before `frontend-tools`; standalone TypeScript work needs only `typescript-suite`.

Codex loads the shared skills with the selected OpenAI model. The Claude Code
`agents/` definitions are not advertised as Codex skills: the two hosts have different
agent configuration, tool, and permission models. Matching, thin Codex role adapters
are versioned in [`.codex/agents/`](./.codex/agents/) and reuse the installed shared
skills rather than copying a procedure. Codex discovers them automatically when this
repository is the project; to use them from another project, follow
[`.codex/README.md`](./.codex/README.md) to symlink the directory and retain one
source of truth. Each matching Claude/Codex role declares the same unique routing
phrases to help its host select a role from natural-language requests; validate their
uniqueness and cross-host parity with `python3 scripts/validate_multihost.py`.

Validate the dual-host layout with:

```
python3 scripts/validate_multihost.py
```

Run the script tests (stdlib `unittest`, no install needed) with:

```
python3 -m unittest discover tests
```

## Adding more later

- New plugin: add a folder under `plugins/`, add one entry to
  `.claude-plugin/marketplace.json`'s `plugins[]`, and add both
  `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json` when it should work
  in both hosts.
- New agent/skill in an existing plugin: drop the file in that plugin's `agents/` or
  `skills/` folder, commit, push. For Codex portability, put reusable behavior in
  `skills/`; Claude-only orchestration can remain in `agents/`. No marketplace.json
  change is needed for a component-only change.
- Teammates pick up changes with `/plugin marketplace update` then `/plugin update <name>`.

## Update

```
/plugin marketplace update
/plugin update jira-dev-workflow
```
