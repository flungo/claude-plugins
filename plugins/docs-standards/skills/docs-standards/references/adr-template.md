# ADR Template — Nygard Format

Architecture Decision Records live in `docs/decisions/` and use Michael Nygard's original lightweight format — the industry-default form that records just enough to make a decision durable: its Status, the Context that forced it, the Decision itself, and the Consequences.
This is the canonical shape; use it verbatim.

## Canonical shape

```markdown
# ADR-NNN: Title

- **Date:** YYYY-MM-DD
- **Status:** Proposed | Accepted | Superseded by ADR-MMM[, ADR-NNN] | Deprecated

## Context

The forces and problem motivating the decision — what made a choice necessary.

## Decision

What we will do, in active voice ("Adopt X", "Split Y") — the choice itself, not
a discussion of options.

## Consequences

What becomes easier or harder as a result.
```

`NNN` is the zero-padded sequential number (`001`, `002`, …); the filename is `NNN-short-slug.md` (e.g. `002-documentation-and-adr-model.md`).
The `# ADR-NNN: Title` heading and the two `**Date:**` / `**Status:**` metadata lines are required; so are the three `## Context` / `## Decision` / `## Consequences` sections.

## Optional Consequences subsections

Under `## Consequences`, two subsections are allowed but **not required**:

```markdown
## Consequences

### Positive

- What this makes easier or better.

### Negative — trade-offs

- What this costs, or the judgement calls it leaves open.
```

Include a subsection only when there is something real to put in it — don't pad a record with empty `### Positive` / `### Negative` headings.
A short flat `## Consequences` paragraph or list is perfectly correct when the consequences don't split cleanly into wins and costs.

## Numbering, status, and supersession

- **Sequential numbering, never reused.**
  The next ADR takes the next number.
  ADRs are **never deleted or renumbered** — the number is a stable reference.
- **Parallel branches collide on ADR numbers — by design.**
  Because index rows are ordered and numbers are sequential, two branches that each grab "the next" number pick the *same* one; whoever merges second hits a merge conflict and must renumber.
  Always take the next *available* number, and if your ADR depends on one being introduced on another branch, **stack your branch on that one rather than working in parallel** — don't write dependent ADRs as sibling branches.
- **Status is a lifecycle**, not a quality bar: `Proposed` → `Accepted`, and later possibly `Superseded by ADR-MMM` or `Deprecated`.
- **Supersession keeps both files.**
  When a new ADR replaces an old one, the old ADR stays in place with its `**Status:**` changed to `Superseded by ADR-MMM`, and the new ADR notes what it supersedes.
  Never edit the superseded decision away — the chain is the audit trail.

## Amending an accepted ADR

An ADR records a decision at a point in time, so what it says stays true *of that moment* even once the world has moved past it.
Three different things can happen to an accepted record, and each takes its own mechanism:

| What changed | Mechanism |
| --- | --- |
| The text was wrong when written — a typo, a broken link, a mis-stated number | Edit in place, unmarked: it was never true, so there is nothing to date. |
| The text was true when written, and something since has overtaken it | **Amend** — add, never rewrite (below). |
| The decision itself no longer holds | **Supersede** — a new ADR, and a status change on the old one (above). |

**An amendment adds; it does not edit the original away.**
Leave the sentence or bullet as written and put the new fact immediately beneath it, dated:

> **Amended YYYY-MM-DD:** \<what has changed, and what changed it\>

Immediately beneath, rather than at the top of the file or in a trailing section, because a reader meets the overtaken statement at one particular place and that is where the correction has to be.
A log at the end leaves it reading as current everywhere but the last screen, which is the failure of an errata page.

The `**Date:**` line stays the date of the *decision* — never bump it for an amendment, which carries its own.

**Several amendments on one ADR are a signal rather than a milestone.**
A record accumulating corrections has usually stopped describing a decision anyone would make today, and the amendments are the evidence for superseding it.

## Index maintenance

`docs/decisions/README.md` is the ADR index.
It carries a one-row-per-ADR table (number, title, status) and the template above.

> **🤖 Agent** — every time you add an ADR or change an ADR's status (including marking one superseded), update its row in `docs/decisions/README.md` in the **same commit** — and, on supersession, add both the new row and the status change to the old row.

## One decision, kept short

An ADR is the unit that gets superseded, so it holds exactly as much as one supersession should remove.
A short record is also one a reviewer can check against the decision it names.

**One decision: the smallest part you could revoke on its own.**
If a later decision could reverse one part of an ADR and leave another standing, those parts are separate ADRs.
Write one ADR for each, linked to each other, even when they land in the same PR.
This holds when one decision depends on the other, such as a token's rotation schedule and the lifetime it is set from.
Each could still be revisited without the other, so the dependent ADR links to the one it relies on rather than being folded into it.

**The title states the decision, and the Decision section opens with it.**
Everything else in the section supports that sentence.
A second bold imperative that would still stand without the first is a second ADR.

**Aim for 500 words or fewer; past 800, trim or split.**
Count from `## Context` to the end of `## Consequences`.
Both numbers are soft and nothing checks them: some decisions cannot be stated in fewer words without losing what matters.
An ADR over the second number says why in its PR description.

**Keep only the decision record in the ADR.**
Material that grows an ADR without adding to the decision has a home of its own, which the ADR links to:

| Material | Where it goes |
| --- | --- |
| Investigation evidence, captures, reproductions | An incident report or a reference doc |
| Rollout order, migration steps, sequencing a change across repos | A plan, or a runbook if the procedure repeats |
| How earlier drafts of the decision differed | The commit message or the PR description |
| Another ADR's reasoning | One sentence and a link to that ADR |
| How-to guidance that follows from the decision | A runbook, or the plugin that owns the subject |
| A count or inventory true on the day of writing | A reference doc, or one dated sentence |

**State each rejected alternative in a line or two**, with why it lost.
A comparison that needs more space belongs in a reference doc.

**An existing ADR that breaks these rules is restated when it is next amended or relied on**, not rewritten in place.
One or more short ADRs restating its decision supersede it, each as a change of its own, and the original stays in place as the full record.
When several ADRs replace one, its Status names them all: `Superseded by ADR-020, ADR-021`.

## Format notes

- ADRs record **structural / architectural** decisions — the ones a future contributor would otherwise re-litigate.
  A routine implementation choice does not need an ADR.
- Write the Context so it still makes sense years later, without the PR discussion that produced it.
