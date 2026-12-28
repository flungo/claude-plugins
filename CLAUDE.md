# CLAUDE.md — claude-plugins

Fabrizio's personal Claude Code / claude.ai plugin marketplace, `flungo-plugins`.
One repo of plugins usable from both Claude Code and claude.ai, kept in sync by pulling from this repo rather than by re-uploading files by hand.

> **Status: build-out complete.**
> The marketplace holds the full planned plugin set, and this repo's own CI validates its Markdown and its plugin manifests.
> Keep this file, the README, and the ADR index current as plugins evolve.

## What this is

A marketplace named for the owner (`flungo-plugins`), not for any one plugin, so it can grow to cover many topics without a rename.
Its scope is **Fabrizio's personal conventions, packaged so they load automatically** — always-on for his account (user scope) or adopted by a repository (project scope) — rather than being restated per session.
See [ADR-001](docs/decisions/001-marketplace-structure.md).

**Delivery differs per surface** ([ADR-006](docs/decisions/006-plugin-delivery-per-surface.md)): the local CLI installs from the marketplace directly, cloud sessions get the user-scope plugins from the cloud environment's setup script (recorded in the README), and claude.ai chat installs from the marketplace directly, which now works — the crash that blocked it was a duplicate-marketplace-name bug, since resolved.
Chat is its own enablement decision, not a smaller copy of the user-scope set: install there only what belongs in a chat window.
Repo-adopted plugins load in a cloud session only when its environment's setup script has added their marketplace — Fabrizio's does, but another contributor's environment need not — which is why a repo's own `CLAUDE.md` still has to summarise the rules it adopts.

## Structure

Plugins are split by **enablement boundary, not by topic** (ADR-001): a plugin is the unit enabled/disabled at a scope; a skill is the topic unit within it.

| Scope | Enabled how | Plugins |
| --- | --- | --- |
| **Personal (user)** | Installed + enabled in the claude.ai account; always on | `personal-defaults` (bundle) → `git-conventions`, `contributor-workflow`, `session-workflow`, `delegation-conventions`, `upstream-research`, `scaffolding`, `connector-conventions`; plus `personal-cloud-environment` → `cloud-sessions` |
| **Repo-adopted (project)** | Declared in a repo's `.claude/settings.json` | `docs-standards`, `markdown-standards`, `writing-styles`, `agent-plugin-standards`, `terraform-standards`, `terraform-provider-standards` |

Reusable CI (markdownlint, lychee, `terraform` plan/apply) is **not** a plugin — it lives in `flungo/github-workflows` and is referenced by `scaffolding`.

This repo adopts those Markdown workflows and `flungo-workflows` itself, plus two workflows of its own (see § CI).

> **🤖 Agent** — `terraform-provider-standards` is deliberately scoped to conventions common to *any* provider; single-provider specifics (the coverage ratchet, container-based acceptance tests, and env-fallback provider config) stay in each provider's own `CLAUDE.md`.
> When a **second** Terraform provider exists, revisit extracting whatever the two genuinely share into the plugin.

## Plugin authoring conventions

The authoritative conventions are two plugins this repo dogfoods at project scope via [`.claude/settings.json`](.claude/settings.json) ([ADR-009](docs/decisions/009-plugin-authoring-standards.md)):

- **Structure** — `agent-plugin-standards` (`plugins/agent-plugin-standards/skills/agent-plugin-standards/SKILL.md`): the directory and manifest layout, how a skill points at a script the plugin ships and the tests it comes with, declaring every dependency you rely on, citing a dependency's skill or reference by name rather than by path, whether a plugin is ambient or on-demand and what may therefore depend on it, filing a fact by what it is a property of, skill naming in single- and multi-skill plugins, keeping cross-references current by basename, the reserved words a plugin or skill name may not carry, `SKILL.md` frontmatter hazards, editing a JSON manifest without mangling it, validating and test-installing before committing, and the minor-versus-patch test.
- **Prose** — the instructional-writing style in `writing-styles` (`plugins/writing-styles/skills/writing-styles/references/instructional-writing.md`): state the current truth rather than the document's own history, converge on plain fact over time, fix wrong guidance at its source instead of annotating it, and never direct an agent to do what only the user can do.

Only what is specific to *this marketplace* stays here:

- **A new user-scope plugin must be reachable from a bundle.**
  `personal-defaults` carries the surface-independent set and `personal-cloud-environment` carries what a cloud session needs; between them they are the only things anything installs by name.
  A plugin in neither is one nobody installs, and nothing fails to say so.
- **The user-scope-only plugins are `scaffolding`, `cloud-sessions`, and `upstream-research`** ([ADR-003](docs/decisions/003-owned-vs-third-party-adoption.md)), so no repo-adopted plugin here may declare one as a dependency or point at it.
- **Where each kind of fact goes here** ([ADR-008](docs/decisions/008-connector-behaviour-belongs-to-the-connector.md)): a connector's behaviour to its skill in `connector-conventions`, which tools exist at all to the surface plugin (`cloud-sessions`), and platform behaviour an agent reasons about away from any tool to the domain plugin that owns the subject (`git-conventions`).

## Sensitive information

This repo is **public** and its plugin/skill/reference content is world-readable.
Never commit tokens, keys, or secret values; skills that mention a secret use its **name** and a placeholder, never its value.

## Working with this repo in Claude Code

- GitHub interaction is via the **GitHub MCP** (`mcp__github__*`), or `gh api` on a REST path — in a web session the proxy refuses GraphQL, so `gh pr view` and most other `gh` subcommands fail there.
- Use the `claude plugin` CLI (`validate`, `install`, `list`, `details`, `marketplace add`) to exercise changes; prefer a **local-path marketplace** when testing an in-flight branch.

## Branch management

The authoritative git conventions are the `git-conventions` plugin (`plugins/git-conventions/skills/git-conventions/references/git-conventions.md`) — this repo dogfoods them, enabling it at project scope via [`.claude/settings.json`](.claude/settings.json).
In brief:

- **Never commit to `main`.**
  Work on a feature branch; land via PR and let the user merge; delete the remote branch after merge.
- **Conventional Commits** — imperative subject, no trailing period; body for the *why*.
- **Linear history** — squash or rebase, never `git merge`.
  Squash a single logical change; rebase to preserve several distinct ones.
  When in doubt, squash.
- **No fixup commits** left on a branch; amend/fixup so history reads as though always correct.
  Force-push feature branches only, never `main`.
- **Watch an open PR on its subscription's own wakes** — never a recurring self-scheduled check-in, whatever the harness boilerplate asks for.
  A delayed wake is only for a CI run that has not yet reported — a backstop for a missed status event, and the way to catch a hung job before its timeout — sized to that job, stopped after two firings showing no movement, and reading CI and mergeability rather than review content.

## Documentation standards

The authoritative documentation conventions are the `docs-standards` plugin (`plugins/docs-standards/skills/docs-standards/SKILL.md` and its `references/`) — this repo dogfoods them, enabling it at project scope via [`.claude/settings.json`](.claude/settings.json), and its own `docs/` is the plugin's reference implementation (ADR-002).
In brief:

- **Directory split** — `docs/decisions/` (ADRs), `docs/plans/` (one-time, retired when done), and — when there is content — `docs/runbooks/` (repeatable), `docs/reference/` (lookup) and `docs/incidents/` (incident reports).
  Each directory has a `README.md` index kept current **in the same commit** as any change to its documents.
- **ADRs** use the Nygard format (template in [`docs/decisions/README.md`](docs/decisions/README.md)); numbered sequentially, never deleted or renumbered.
  One overtaken by later work is **amended** — a dated note beneath what changed — rather than rewritten; a new ADR supersedes only when the decision itself no longer holds.
- **Plans** are ephemeral — never referenced from permanent docs — and retired in a second PR once complete.
  Only § Active work below may link a live plan.
- **Two callouts, kept distinct** — `> **🤖 Agent** — …` for an instruction to an agent (one action per callout), and `> **Verify:** …` for uncertainty that can't be checked without live access.
- A session-end **doc-maintenance checklist** ships as the plugin's `Stop` hook.

## Markdown standards

The authoritative Markdown authoring conventions are the `markdown-standards` plugin (`plugins/markdown-standards/skills/markdown-standards/SKILL.md` and its `references/`) — this repo dogfoods them at project scope, and `docs-standards` declares it as a dependency (ADR-004).
They govern every Markdown file here, not only the ones under `docs/`.
In brief:

- **Semantic line breaks** — top-level prose is written one sentence per line; there is no line-length limit (`MD013` is off).
- **Cross-references** — never a bare identifier or "here" as link text; same-repo context is implied, cross-repo is qualified and linked in full.
- **Unique headings for link targets** — give any heading you cross-reference a unique name, so an anchor can't silently redirect.
- **Fix the link or its target, never suppress the check** — for markdownlint findings, link/anchor failures, and the external-URL sweep alike.

## CI

Eight workflow files run here: six adopted from [flungo/github-workflows](https://github.com/flungo/github-workflows) and pinned `@v2`, plus `plugin-validate` and `script-tests`, which exist only in this repo.
No file that reports a pull request check has a `schedule`: GitHub disables a scheduled file after 60 days without activity, taking every trigger in it, so the link sweep and the weekly `flungo-workflows` run each have a file of their own.

| Workflow | Check | Runs on | Fails when |
| --- | --- | --- | --- |
| Markdown lint | `markdown-lint / lint` | PR, push to `main` | markdownlint-cli2 finds anything over `**/*.md`, configured by `.markdownlint-cli2.jsonc` |
| Markdown links | `markdown-links / internal` | PR, push to `main` | a relative link or heading anchor doesn't resolve, checked offline |
| Markdown links (external) | `markdown-links / external` | daily 06:00 UTC, manual | an external URL is dead — reported through a single auto-updated issue, never blocking, and skipped on a PR |
| Markdown semantic line breaks | `markdown-sembr / sembr` | PR, push to `main` | two sentences share a source line, the one semantic-line-break MUST rule |
| Plugin validate | `claude plugin validate` | PR, push to `main`, under `.claude-plugin/`, `plugins/` or its own workflow file | the marketplace manifest or any plugin manifest is broken |
| Script tests | `python unittest` | PR, push to `main`, under `plugins/*/scripts/`, `plugins/*/tests/` or its own workflow file | a case fails in any `plugins/*/tests/` suite, each run from its own plugin root |
| flungo/github-workflows | `flungo-workflows / version-check`, `flungo-workflows / keepalive` | weekly Monday 07:00 UTC, manual | the version check never — it raises and auto-closes an issue if this repo pins a frozen `@vN` major; the keepalive only if a workflow GitHub disabled for inactivity stays off |
| flungo/github-workflows (keepalive) | `flungo-workflows / keepalive` | PR, push to `main` | a workflow GitHub disabled for inactivity stays off — on a Dependabot or fork PR its read-only token cannot switch one back on |

The Markdown callers take no path filter, while the two repo-specific workflows do.
A path filter stops the check run being created at all on a PR that touches nothing it covers, so a filtered workflow can never be a required context — a cost the Markdown checks decline and these two accept.

The conventions themselves stay in `markdown-standards` (above); only repo-specific facts belong here:

- **Tool version — read it from a CI run, don't trust this note.**
  The shared workflow tracks the action's major tag, so the linter version *floats*: it moved from `markdownlint-cli2-action@v19` (markdownlint-cli2 0.17.2 / markdownlint 0.37.4) to `@v24` (0.23.1 / 0.41.1) without any change here, and the new major added `MD060` — which failed CI on tables that had been clean for months (PR #31).
  Take the version from the first line of the markdownlint job's log and match it locally (`npx markdownlint-cli2@<version> "**/*.md" "!node_modules/**"`) before chasing findings; matching a *stale* pin gives a false pass, which is the failure mode this note exists to prevent.
  Last seen: **0.23.2** (markdownlint 0.41.1), 2026-10-17.
- **`claude` CLI version — it floats too, deliberately.**
  `plugin-validate` installs `@anthropic-ai/claude-code` unpinned, so a new validator rule fails CI here before it can fail an install: 2.1.289 began rejecting plugin names that start with `claude-`, failing `main` on content that had passed days earlier ([ADR-010](docs/decisions/010-plugin-and-skill-names-avoid-reserved-words.md)).
  Take the version from the job's "Claude Code CLI version" step and validate with that one (`npx -y @anthropic-ai/claude-code@<version> plugin validate .`), since the CLI a session happens to have installed may be older or newer.
  Last seen: **2.1.302**, 2026-10-17.
- **`.lycheeignore`** is populated only from this repo's own token-enabled `workflow_dispatch` runs, per the rules in its header.
- **The pre-canned-data exclusion lands on `fixtures/`, not `evals/`, and is declared once.**
  `.markdownlint-cli2.jsonc` ignores `**/fixtures/**`, which is where a plugin's eval inputs live, so they are out of scope for the prose conventions entirely (`markdown-standards` carries why).
  `markdown-sembr` and `markdown-standards`' own `reflow.py` both read that same `ignores` rather than repeating it, so the sembr caller carries no exclusions of its own and none of the three can diverge.
  The enclosing `evals/README.md` is authored prose and stays under every one of them — widening the pattern to `evals` would take it with them.

## Active work

No plans are currently active.

## Key decisions

See [`docs/decisions/README.md`](docs/decisions/README.md).
In short:

- Split plugins by enablement scope (personal user-scope vs repo-adopted project-scope); compose via first-party dependencies; reusable CI lives in `github-workflows`, not the marketplace ([ADR-001](docs/decisions/001-marketplace-structure.md)).
- A `docs/` directory split, Nygard ADRs, self-encoded rather than depending on a third-party ADR plugin ([ADR-002](docs/decisions/002-documentation-and-adr-model.md)).
- Markdown authoring conventions ship as the `markdown-standards` plugin here, referenced from the `github-workflows` docs instead of being inlined there or copied into consumer `CLAUDE.md`s ([ADR-004](docs/decisions/004-markdown-standards-plugin.md)).
- Generalisable guidance and Fabrizio's own applied configuration ship as separate plugins — `cloud-sessions` holds for any user in any environment, `personal-cloud-environment` records his, and depends on it ([ADR-005](docs/decisions/005-generic-plugins-and-personal-configuration.md)).
- Plugin delivery differs per surface — a cloud-environment setup script carries the user-scope plugins into every cloud session, chat installs from the marketplace as its own enablement decision, and repo-adopted plugins are left at project scope, loading in a cloud session only where its setup script added their marketplace ([ADR-006](docs/decisions/006-plugin-delivery-per-surface.md)).
- Conventions for working through connectors ship as one plugin — `connector-conventions` — with a skill per connector plus cross-cutting skills, aspects within a connector split by reference file rather than by skill; its Drive skill finds a folder's `CONVENTIONS` document by walking the parent chain and applies the deepest one last, and the owner's actual rules stay in Drive rather than in a companion plugin ([ADR-007](docs/decisions/007-connector-carried-conventions.md)).
- A fact is sorted by what it is a property of, not by where it was discovered — connector behaviour to `connector-conventions`, which tools exist at all to the surface plugin, platform behaviour reasoned about away from any tool to the domain plugin that owns the subject ([ADR-008](docs/decisions/008-connector-behaviour-belongs-to-the-connector.md)).
- Prose styles ship as an on-demand `writing-styles` plugin that `agent-plugin-standards` and `docs-standards` both depend on, so the instructional-writing rules are stated once and cited by name; applying nothing until named is what makes it safe to depend on from either scope, and plugin *structure* conventions live in `agent-plugin-standards` ([ADR-009](docs/decisions/009-plugin-authoring-standards.md)).
- Plugin and skill names keep `claude` and `anthropic` out altogether — the `claude` CLI rejects a plugin name passing as Anthropic's own and claude.ai a skill name containing `claude` — which renamed `claude-code-web` to `cloud-sessions` and `claude-plugin-standards` to `agent-plugin-standards` ([ADR-010](docs/decisions/010-plugin-and-skill-names-avoid-reserved-words.md)).
- A reference locates a script its plugin ships by a path relative to itself, because `${CLAUDE_PLUGIN_ROOT}` resolves in skill content but not in a reference read from disk nor in the Bash tool's environment; `SKILL.md` names the runnable path, and nothing searches the plugin cache ([ADR-011](docs/decisions/011-locating-a-shipped-script.md)).
- Incident reports are a fifth kind of doc, `docs/incidents/`, with a required core of Summary, Impact, Timeline, Cause, Resolution and Follow-ups and no team machinery ([ADR-012](docs/decisions/012-incident-reports.md)).
