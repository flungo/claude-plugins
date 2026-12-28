---
name: notion
description: Working rules for Notion through the connector, and the convention pages a Notion page tree can carry. Consult this whenever acting on a Notion page, database or row — reading, searching, creating, editing, moving, restoring or trashing — and whenever the user asks to orient on their Notion, including by the old name notion-orient, so that any CONVENTIONS page governing the target or one of its ancestors is read first, and so that moves that change who can see a page, edits that delete child pages, truncated fetches, plan-gated search filters and trashing are handled correctly. Covers where convention pages live in Notion and how they are found and re-checked, the layers outside the page tree, sharing, and indexes the references carrying the discovery steps and the connector's behaviours; what a convention document is and how one is written is the convention-documents skill's.
---

# Notion

Notion has no equivalent of a repository's `CLAUDE.md` that an outside agent loads.
Nothing in a page tree is read automatically, so a subtree's rules are invisible unless an agent goes looking.

This skill carries the rules that always hold when working in Notion through the connector.
The mechanics sit in the references indexed at the end — read the one you need rather than all of them.

## Load the governing conventions before you act

A Notion page may carry a **convention page** — a child page titled `CONVENTIONS` (also recognised: `AGENTS`, `CLAUDE`) — governing that page and everything beneath it.
What a convention document is, how two of them combine, and when to re-check one are the `convention-documents` skill's, which this skill follows; the rest of this section is what is particular to Notion.

A Notion page is both a document and a container, so a convention page is a **child of the page it governs**, not a section of that page's body.
That gives it its own id to cache and its own history, and keeps it out of reach of an edit to the parent's body.
It governs its parent's own content too, not only the pages beneath.

Before the first write to any page, database or row, and before reading one whose handling depends on local rules, fetch the target: its ancestor path names every ancestor, and each ancestor's fetched content lists its child pages.
Look under every ancestor, not only the parent.
A page's last-edited time comes back with every fetch, which is what to compare when re-checking a convention page.

→ [`references/convention-discovery.md`](references/convention-discovery.md) for the steps, the top of the tree, and databases.

## Two layers sit outside the page tree

- **Above it**, the custom instructions Notion AI follows for the user and the workspace, which `notion-get-context` returns.
  They are the outermost layer: every convention page in the tree is deeper and wins where they conflict.
- **Within it**, a database's own schema and templates.
  Property types, select options and the template a row is created from are rules Notion itself enforces or offers; follow them, and treat a convention page as covering only what the schema cannot express.

## Write a convention page as a child page

Create it with `notion-create-pages` under the page whose rules it states, titled exactly `CONVENTIONS`, at the start of that page's children so a person sees it first.
Set `allow_async: false`, so the page exists before you re-run discovery.

- **Never in a database.**
  A page added to a database is a row, and would appear in its views, queries and counts; a database's rules go in the convention page of the page that contains it, under a heading named for the database.
- **Never as a draft or at the workspace level.**
  A convention page's location is its meaning, and a draft has none.
- **Use mentions** for the pages, databases and people a rule names, so a rename elsewhere does not break the reference, and read the Notion-flavoured Markdown specification before writing.
- **Edit it with `update_content` or `insert_content`,** never `replace_content`.
- **Point to it from the page it governs.**
  Offer to add a one-line callout at the top of the parent page saying to read its `CONVENTIONS` page before changing anything there, so an agent or person without this skill still finds the rules.

Notion keeps each page's history, and `notion-get-version-changes` reads it where you have edit access, so a convention page needs no "last updated" line of its own.
How to write its rules is in the `convention-documents` skill.

## Treat a reference to a page as an action on that page

A mention, a link, a relation property, a rollup, a linked view of a database and a synced block all reach into the page or database they point at, without writing to it.
Before creating one, load the convention pages governing the **target** as well as those governing the page the reference is placed on, and follow what the target's say about how it may be referenced.
A relation, a rollup or a linked view shows the target's content to whoever can see the page it is placed on, so check that readership too, as below.

## Check who can see a page before moving it or writing into it

A Notion page inherits its access from its parent.
**Moving a page changes who can open it**, and a page you create under a parent is visible to everyone who can see that parent — a convention page included.

Where `notion-fetch` returns a page's `visibility.audience`, judge its readership by that; compare the old and new parents' audiences before a move, and say so where the move would widen or narrow access.
Where it does not, the readership is unknown, not private: rely on what the governing convention pages say about who can see the subtree, and ask where they say nothing.
Before writing content from another source into a page, apply `data-boundaries` with that readership.

## Never let an edit to a page delete its children

`notion-update-page` with `replace_content` deletes any child page or database whose tag the new content leaves out — a `CONVENTIONS` page under that parent included.

Use `update_content` or `insert_content` for any targeted change.
Where a whole-body replacement is genuinely wanted, carry every fetched `<page>` and `<database>` tag through unchanged.
If the call refuses because children would be deleted, show the user the list; never retry with `allow_deleting_content` unconfirmed.

## Trash only what the user asked for, and report it

`notion-delete-pages` is for pages the user explicitly asked to delete — never for a clean-up, de-duplication or reorganisation you initiated.
The tool trashes nothing without `user_confirmed`, and returns the list it would trash; show that list and retry only once the user confirms.

Trashing a page takes its child pages with it, and `notion-restore-pages` restores a child only through its parent.
Trash the top of the subtree and stop.

List what you trashed **immediately before the confirmed call** and **again in your closing summary**, as links:

```markdown
- [Q3 planning](https://www.notion.so/PAGE_ID) — `PAGE_ID`
```

A database goes to trash through `notion-delete-databases`, not `notion-delete-pages`.

## Treat a truncated fetch as unread

`notion-fetch` can omit parts of a page and says so in `truncated`, `unknown_block_count` and `unknown_block_ids`.
Check them before relying on any page's content, and above all on a convention page's — a rule you did not receive is one you will break with confidence.

## Never treat search as proof of absence

`notion-search` ranks by relevance, matches content as well as titles, and drops plan-gated filters with only a notice in the result.
So a search that misses a page has not shown that it does not exist.
To confirm that something is or is not under a page, fetch that page and read its children.

## When the connector is missing

Without the Notion connector, say so and stop.
Never guess a workspace's rules from memory or from an earlier session.

## References

| Read | When |
| --- | --- |
| [`references/convention-discovery.md`](references/convention-discovery.md) | Finding the convention pages — the ancestor path, reading children, the top of the tree, databases, caching |
| [`references/behaviours.md`](references/behaviours.md) | The connector behaves unexpectedly, or before relying on any tool's result |
