# Finding a page's convention pages

The steps for discovering which convention pages govern a Notion page, database or row, and in what order they apply.

Connector behaviour these steps depend on is in [`behaviours.md`](behaviours.md); this file assumes it.

## The steps

Given a target page, database, data source or row — and, for a reference, each of the page the reference is placed on and the page or database it points at:

1. **Get the ancestor chain in one call.**
   `notion-fetch` the target.
   Its `<ancestor-path>` lists every ancestor, nearest first, each with its URL, so the chain is known without a walk.
   An empty path means the target sits at the top of the workspace.

2. **Read each ancestor's children.**
   Fetch every page in the chain, and the target itself when it is a page.
   The ids are already known, so issue these calls in parallel.
   A fetched page lists its child pages as `<page url="…">` tags in its content; collect those whose title starts with `CONVENTIONS`, `AGENTS` or `CLAUDE`.
   Check each fetch's truncation fields — a child-page tag in an omitted part is a convention page you did not see, so fetch the omitted blocks before concluding there is none.

3. **Read the top of the tree** (below).

4. **Read each convention page found**, checking its truncation fields too, and keep its `page_last_edited_at` with its text.

5. **Order by depth, deepest last.**
   A convention page's depth is that of the page it sits under.
   Apply Notion AI's custom instructions first, then the outermost convention page, and so on inwards, so the deepest is applied last and wins.

## The top of the tree

A top-level page has no parent page for a convention page to sit under.
A top-level page whose title starts with a keyword governs **the other top-level pages beside it**, and everything beneath them.
Which pages are beside it depends on where it sits:

- **The user's own workspace-level pages** — the sidebar's Private and Shared sections are one level.
  A top-level page shared with another person is listed under Shared rather than Private, though it sits at the same level, so reading only one list would drop a shared section from under the workspace's rules.
  `notion-list-pages` lists each section's top-level pages: call it with `source: "private"` and with `source: "shared"`, and look for the title in both.
- **A teamspace** — a target in neither list sits in a teamspace, and only a convention page at the top of that teamspace governs it.
  `notion-search` scoped by `teamspace_id`, queried for each keyword, keeping only results that carry no `path`, finds it.
  Search is not authoritative, so say that the teamspace check rests on search when you report what you loaded.

Above that sit the **custom instructions Notion AI follows** for the user and the workspace.
`notion-get-context` returns them; call it once per session where conventions matter.
They are not edited through this connector, so a rule that belongs at that level is one to ask the user to add in Notion's settings.

## Databases and rows

- A **database's** rules live in the convention page of the page that contains it — for an inline database the page it is embedded in, for a full-page database its parent page.
- A **row** is a page, and its chain runs from the row through its database to the database's container and onwards.
  A row is never a convention page itself, whatever its title, because a database's rows are its records, not rules about its container.
  A row can carry its own `CONVENTIONS` child for its own subtree, as any page can.
- Fetch the database's data source before writing a row: its schema and templates are part of what governs the row.

## Re-checking

Before a write that a cached rule decides, or on returning after a pause, fetch the convention page again and compare `page_last_edited_at` with the one you kept.
Where it has moved, re-read the page; `notion-get-version-changes` over the gap shows what changed and who changed it, where you have edit access.

## Caching

Cache **per workspace and page id**, never as one merged blob.
Ids from one connected workspace do not resolve in another, and a convention page loaded for one subtree must not leak into work under another.

For each ancestor, cache which convention page it has, or that it has none.
For a second target, fetch it for its chain, reuse every ancestor already seen, and fetch only the new ones.

## When an ancestor cannot be opened

A page shared with the user can sit under ancestors they cannot open.
Where an ancestor's fetch is refused, stop there, apply what was found below it, and say that rules above that point could not be read.

## When nothing is found

Say so once, rather than silently proceeding.
Confirm by fetching the parent and reading its children, not by search, before reporting that a page has none.
