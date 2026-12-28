# `/adopt-markdown-ci` — onboard a repo to the Markdown validation CI

The end-to-end adoption: adds the reusable Markdown workflows from [flungo/github-workflows](https://github.com/flungo/github-workflows) to a repo, brings its Markdown up to the conventions in this plugin, and adopts the plugin at project scope so they travel with the repo.
Run it as the automated alternative to working through that repo's runbook by hand — the runbook's own § Optional section points here for exactly this.

**Target repo:** an explicitly named repo always takes precedence; otherwise the repo of the current session.
If neither is clear, ask.

There is no ownership gate: this plugin is repo-adopted, so a repo that has it enabled has already opted into these standards.
If it is enabled, the conventions apply and the command applies them.

## Division of labour — what comes from where

The workflows and these conventions are **separable**: a repo can adopt the CI without adopting any of this, and `github-workflows` is written that way deliberately.
Keep the split straight when reading the two sources:

| Source | Owns |
| --- | --- |
| [`adopting-markdown-workflows.md`](https://github.com/flungo/github-workflows/blob/main/docs/runbooks/adopting-markdown-workflows.md) in `github-workflows` | The **mechanical contract**, true for any adopter — caller snippets, the required `permissions:` block, what each per-repo config file is for, `LYCHEE_GITHUB_TOKEN` provisioning and the `token:`-not-`env:` trap, and the tool-version/sandbox pitfalls. |
| **This plugin** | The **opinions** — the lint rule defaults below, the check-then-fix commit discipline, the semantic-line-break reflow, and the authoring conventions in the sibling references. |

Open the runbook for anything in its column rather than working from memory of it, and don't assume the major to pin is still `@v2` — read the current major from `github-workflows` itself.
`add_repo` it if it isn't in the session.

## The lint defaults we choose

Start the repo's `.markdownlint-cli2.jsonc` from these, then add further overrides only with an inline justification:

```jsonc
{
  "config": {
    // Disabled in favour of semantic line breaks (one sentence per source
    // line) — a character ceiling can't reflow and would fight the convention.
    "MD013": false,
    // Allow repeated subsection names under different parents (e.g. Context /
    // Decision / Consequences across ADRs); paired with the unique-heading
    // convention for anything cross-referenced.
    "MD024": { "siblings_only": true },
    // Compact tables, one space each side of every pipe. Pinned rather than
    // left to MD060's ambiguous default ("any" accepts each table in whichever
    // style it already satisfies, and reports one matching no style against
    // the closest fit, which can be "aligned"). Same reasoning as MD013:
    // under "aligned" a cell's width is shared state, so one long value
    // reflows every row and a diff stops being the size of the change.
    "MD060": { "style": "compact" }
  }
}
```

`MD028` stays at its default (enabled).
Each of these four is half of a pair whose human half is in `prose-conventions.md` — read it before applying them, and record neither half in the repo's `CLAUDE.md`: the plugin is what carries them (step 5).

### In a repo with pre-canned data, ignore it

```jsonc
  "ignores": ["**/fixtures/**"]
```

Fixtures, sample inputs, recorded responses: reproduced to look like the thing they stand in for, so imposing the house style on them changes what they exist to preserve.
That puts them out of scope for the conventions themselves, not merely exempt from CI — `prose-conventions.md § Semantic line breaks` carries the rule; this is only how it is wired up.

Name whichever directory the repo keeps them in — `fixtures` above is the common one, not the only one — and match it at any depth, so a tree anywhere is covered and adding one never means revisiting the config.
Exclude the data directory itself rather than a parent that also holds authored prose, so a README explaining the data stays in scope.

**`markdown-sembr.yml` and `reflow.py` both pick this up on their own.**
Each reads `ignores` out of this same file, so the exclusion is declared once rather than restated per tool ([ADR-016](https://github.com/flungo/github-workflows/blob/main/docs/decisions/016-sembr-inherits-markdownlint-ignores.md)).
Set `inherit-markdownlint-ignores: false` on the caller only where a repo genuinely wants the prose gate over a tree its linter skips.

### In a repo that holds Terraform config, also ignore `.terraform/`

```jsonc
  "ignores": ["**/.terraform/**"]
```

A local `terraform init` writes provider source there and some providers ship a `README.md`.
The directory is gitignored, but **markdownlint does not read `.gitignore`** — so a local run reports findings in vendored files that CI, a fresh checkout that never runs `init`, cannot see.
A local check that fails where CI passes is the wrong way round for a check whose whole point is catching things before CI does.

## Check-then-fix commit discipline

The rule that matters more than the PR boundary is the **commit** boundary.
For each check introduced:

1. **Introduce the check** (workflow / config) in one commit, with **no fixes**.
2. **Push it and let CI report** — whatever it finds is the to-do list for the next commit, so never fix pre-emptively.
   A first run that comes back green needs nothing manufactured: a repo that already follows a rule has nothing to fix, and proving the check works is not worth breaking the tree on purpose.
3. **Apply the fixes in a separate, later commit** — always distinct from, and after, the check that surfaced them; never squashed into it.
   A separate commit per logical fix group aids review (e.g. one per reverted markdownlint override).

Work through the checks in this order, each as its own commits:

1. **Internal links + anchors** — offline, blocking.
2. **markdownlint** — expect many findings on a repo adopting it for the first time.
3. **Semantic line breaks** — the `markdown-sembr` caller, then the render-gated reflow below as its fix commit.
4. **External URLs** — verify **in GitHub via `workflow_dispatch`**, once the sweep's caller is on the default branch, not from a sandbox with limited egress, and only after the token exists (the runbook explains why a tokenless dispatch floods the issue with false 404s).

Adopting may be a **single PR**, provided it still contains those distinct commits.

## The reflow pass, as the sembr check's fix commit

Applying semantic line breaks to a repo's *existing* Markdown is a pure source-whitespace change with identical rendered output.
Use this plugin's render-gated [`reflow.py`](../../../scripts/reflow.py), resolved against the path this file was read from, from the target repo's root — see `prose-conventions.md § Semantic line breaks` for what it does and does not touch, and for the paths and exclusions it accepts.
Run it **after** the `ignores` above are in the config, so the pass it makes is the one the checks will grade.
Land it as its own commit; it is best-effort, and any file it reports as gate-failed is left untouched by design.

It is the fix commit for `markdown-sembr.yml`, so it lands **after** the caller, exactly as the other checks' fixes land after theirs.
A repo that has never been reflowed will therefore show a finding per sentence pair on the caller's first run.
That is the same shape as a first markdownlint run, and it resolves in the reflow commit within the same pull request.
Fix anything the check still reports afterwards by hand — the script is conservative by design, and the check is the arbiter of done.
Expect little, and expect no particular shape.
**Residue you can describe is a defect, not a caveat**: if a kind of finding recurs often enough to name, fix it instead — in `reflow.py` where the script is blind to something, or in the source where the prose is doing by hand what a better structure would do for it.
Naming one here would only date this file: the shape is fixed, and the example outlives the defect it described.

The caller needs no exclusions of its own: it inherits the linter's, as § In a repo with pre-canned data describes.

## Checklist

0. **Read the runbook's § Adoption pitfalls and sandbox constraints first** — each one costs a session to rediscover.
   Match the local `markdownlint-cli2` to the version CI is *currently* running and install `lychee` with `cargo install --locked` — both in `validating-locally.md`, which also explains why that version must be read from a CI run rather than copied from a note.
   And never curate `.lycheeignore` from a tokenless dispatch, whose cross-repo 404s are token artifacts rather than dead links.
1. **Add the caller workflows**, pinned to the current major: `markdown-lint.yml`, and `markdown-links.yml` as the runbook's two files — the pull request check and the scheduled sweep, never one file with both, which GitHub's inactivity rule would switch off together — each with the `permissions:` block it needs.
   Add `markdown-sembr.yml` too in a repo on semantic line breaks — which is any repo adopting this plugin — with the reflow following it as its fix commit (see above).
   Also add the (highly recommended) `flungo-workflows` callers, scheduled and keepalive, if the repo lacks them.
2. **Add repo-specific config — regenerate, never copy another repo's:** `.markdownlint-cli2.jsonc` from the defaults above, and a seeded `.lycheeignore` populated from this repo's own token-enabled runs.
3. **Provision `LYCHEE_GITHUB_TOKEN`** per the runbook, **before** curating `.lycheeignore`.
4. **Work through the checks** in the commit discipline and order above, including the reflow pass.
5. **Adopt this plugin at project scope** instead of pasting conventions into `CLAUDE.md`: in the repo's `.claude/settings.json`, add the `flungo-plugins` marketplace to `extraKnownMarketplaces` and enable `markdown-standards@flungo-plugins` in `enabledPlugins`.
   Keep only repo-specific facts in `CLAUDE.md` — the repo's own rule overrides and their justifications, not how to run the checks, which is `validating-locally.md`.
   In particular **do not record a markdownlint version to pin to**: it floats with the action's major tag, so the note goes stale silently and yields a false local pass.
   If the repo carries an inlined `## Cross-references` block or paired-convention sections from an earlier adoption, remove them in favour of the plugin.
6. **Feature branch, never `main`; land via PR** — following the repo's own git conventions, as its `CLAUDE.md`/`CONTRIBUTING.md` set them out.
