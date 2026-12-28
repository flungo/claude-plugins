# Notion connector — behaviours

How this connector behaves, where knowing it changes what you do.
Not only surprises — some entries are simply the mechanism, recorded so it is not re-derived.
Each entry states the behaviour, where it comes from, and a `**Do:**` line.

Entries marked *observed* were seen against a live workspace on **2026-12-28**; the rest are taken from the connector's own tool descriptions on that date.

> **Verify:** these are properties of Notion's MCP server, whose tool surface can change without notice.
> An entry taken only from a tool description is a hint to probe, not a fact to rely on.

## A fetch carries the whole ancestor path

*Observed.*
`notion-fetch` returns an `<ancestor-path>` listing every ancestor, nearest first — a `parent-page`, then an `ancestor-2-page` and so on — each with its URL and title.
A top-level page's path is empty, and in `notion-search` results a top-level page carries no `path` while a nested one carries its ancestors' titles.

A database row's path runs through its data source and database: a `parent-data-source`, then an `ancestor-2-database`, then the page that holds the database.

**Do:** get a target's chain from one fetch; never walk it parent by parent.

## A page lists its children in its content

*Observed.*
A fetched page's content includes each child page as a `<page url="…">` tag and each child database as a `<database url="…">` tag.

**Do:** read a page's children from its fetched content, not from search.

## Every fetch carries the last-edited time

*Observed.*
A fetched page carries `page_last_edited_at`.

**Do:** keep it with a convention page you read, and compare it when re-checking.

## Fetch can omit part of a page

A fetched page carries `truncated`, `unknown_block_count` and `unknown_block_ids`, which mark parts left out.

**Do:** check them on every page you rely on; fetch the omitted blocks, or say what you could not read.

## Fetch does not always report who can see a page

The fetch tool documents a `visibility` field, with `sidebar_section` and `audience`, the broadest access the page's Share menu shows, returned "if present".
*Observed:* it was absent on a private top-level page and on a top-level page shared with another person alike.

**Do:** judge readership by `audience` where it is present; where it is absent, treat the readership as unknown, not as private, and rely on what the governing convention pages say.

## The private and shared lists split one level

`notion-list-pages` lists a sidebar section's top-level pages, one section per call.
*Observed:* top-level pages shared with another person were listed by `source: "shared"` and missing from `source: "private"`, while the private top-level pages beside them were listed only by `source: "private"`.

**Do:** read both lists when you need every top-level page of the user's own workspace.

## A null icon or cover means none; an omitted one means unavailable

The fetch description draws this distinction explicitly.

**Do:** never clear an icon or cover because it was missing from a fetch.

## Moving a page changes its access

`notion-move-pages` documents that moved items inherit access from the new parent, so people can gain or lose access.

**Do:** tell the user before a move where it may change who can open the page.

## A whole-body replacement deletes children it omits

`replace_content` fails, listing the child pages and databases it would delete, unless `allow_deleting_content` is set.

**Do:** prefer `update_content` and `insert_content`; show the user the list before ever setting `allow_deleting_content`.

## Trashing is gated on confirmation, and takes the subtree

`notion-delete-pages` trashes nothing without `user_confirmed`, returning the list it would trash, and is documented for explicit user requests only.
`notion-restore-pages` restores a page whose parent is in trash only by restoring the parent.
Databases use `notion-delete-databases`.

**Do:** trash only on request, at the top of the subtree, and report the links.

## Restoring a version undoes everyone's later edits

`notion-restore-version` reverts a whole page to a past time, including other people's edits, and removes comments added since.

**Do:** list what `notion-get-version-changes` reports over the same range before asking the user to confirm; to undo one change, edit the page instead.

## History is readable, but only with edit access

*Observed.*
`notion-get-version-changes` lists each change between two times with how it looked before and after, who made it, and through what — an edit made through this connector shows as source `mcp` with the client's name.
It does not record why a change was made, or which session or project made it.
`notion-view-version` reads a page as it was; both need edit access.

**Do:** use them to see when and how a convention changed; where access is refused, say the history is unavailable rather than that nothing changed.

## Search is relevance-ranked and plan-gated

*Observed:* `notion-search` matches content as well as titles and ranks by relevance, so a title query returns pages that only mention the word.
Its description adds that `filters.title_only`, date-range and editor filters and non-relevance sorts need a Business or Enterprise plan, and are otherwise dropped with a notice; `page_url` restricts a search to a page and its descendants.

**Do:** read the result for a dropped-filter notice, post-filter on the exact title, and never treat a miss as proof of absence.

## Writes can complete in the background

`notion-create-pages` and `notion-update-page` may return an `async_task` instead of a result.

**Do:** set `allow_async: false` where the next step depends on the write, or wait on `notion-get-async-task` before acting.

## Ids belong to one workspace

A connection can cover several workspaces; every tool takes `workspace`, and ids from one do not resolve in another.

**Do:** key every cache by workspace as well as id, and pass `workspace` whenever the connection covers more than one.

## Page content is Notion-flavoured Markdown

The connector serves its specification at `notion://docs/notion-flavored-markdown-spec`, where mentions of pages, people and dates are their own elements, distinct from links and text.

**Do:** read it before writing page content.

## Some changes cannot be made through the API

Reported by sessions working in a live workspace in **December 2026**, not re-probed here:

- A view cannot be sorted by a formula property, and a view filter cannot express a rolling window such as "the next N months".
  A helper formula that computes the value to sort or filter on works around both.
- A relation's limit (one page or no limit) cannot be changed; re-setting the relation keeps the old limit.

**Do:** use a helper formula where one works; otherwise say the change needs the Notion app, and ask the user to make it there.
