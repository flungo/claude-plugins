---
name: google-drive
description: Working rules for Google Drive through the connector, and the convention documents a Drive folder can carry. Consult this whenever acting on a file or folder in Google Drive — reading, searching, renaming, moving, filing, de-duplicating, trashing, or uploading — so that any CONVENTIONS document governing that folder or one of its parents is applied first, and so that trashing, stale search results, and silent upload corruption are handled correctly. Covers the hard rules that always hold, and indexes the references carrying the discovery algorithm and the connector's verified behaviours; what a convention document is and how one is written is the convention-documents skill's.
---

# Google Drive

Google Drive has no equivalent of a repository's `CLAUDE.md`.
Nothing there is loaded automatically, so a folder's rules are invisible unless an agent goes looking.

This skill carries the rules that always hold when working in Drive through the connector.
The mechanics sit in the references indexed at the end — read the one you need rather than all of them.

## Load the governing conventions before you act

A Drive folder may hold a **convention document** — a Google Doc titled `CONVENTIONS` (also recognised: `AGENTS`, `CLAUDE`) — governing that folder and everything beneath it.
What a convention document is, how two of them combine, and when to re-check one are the `convention-documents` skill's, which this skill follows; the rest of this section is what is particular to Drive.

Before the first write to any Drive file or folder, and before reading a file whose handling depends on local rules, walk the target's parent chain and look in every ancestor folder, not just the immediate one.
To re-check a document you have read, fetch its metadata again with `get_file_metadata`; `list_file_revisions` lists its past revisions.

→ [`references/convention-discovery.md`](references/convention-discovery.md) for the walk and the exact queries.

## Treat a shortcut or link to a file as an action on that file

A shortcut, a link placed in a Doc, and a file shared from another folder all reach into the file they point at without writing to it.
Before creating one, load the convention documents governing the **target** as well as those governing where the reference is placed, and follow what the target's say about how it may be referenced.

## Write a convention document as a Google Doc in the folder it governs

Create it in the folder whose rules it states, titled exactly `CONVENTIONS`, as a Google Doc with its topics as `#` headings — `read_file_content` renders a Google Doc as text with those markers, so an authored structure survives the read.
How to write its rules is in the `convention-documents` skill.

## Report every file you trash

Trashing is recoverable for 30 days, so what matters is that the user can **reach** the files.

List them **immediately before the trash call**, so that if the harness prompts for approval the file under discussion is one click away, and **again in your closing summary**, so the record is not buried mid-conversation.
Both times as links:

```markdown
- [invoice-2024-09.pdf](https://drive.google.com/open?id=FILE_ID) — `FILE_ID`
```

Filename as the link text, id alongside, `https://drive.google.com/open?id=<id>` as the target — that form still resolves once the file is in the trash.

The list before is **not** a request for permission.
Whether to ask is the ordinary judgement call it would be anyway, governed by the folder's conventions and the scale of the change.

**Trashing a folder trashes everything beneath it.**
Trash the top of the subtree and stop; do not walk into it.
A descendant then reports *"not found"* or *"caller does not have permission"* — both mean *already trashed*, not a failure to work around.

## Never treat search as current

Drive's search index is **eventually consistent**.
A file created or trashed moments ago may still be missing from, or present in, a `title contains` result.

So a search that finds nothing is not proof that nothing is there.
When it matters — confirming a write landed, or checking a convention document exists — query `parentId = '<folder>'` or fetch the id directly, which reflect the change immediately.

## Never upload binary content

`create_file` takes only inline base64 and truncates binaries silently, with no error.
Text is safe; PDFs and images are not.
To get binary files into Drive, have the user add them directly.

## References

| Read | When |
| --- | --- |
| [`references/convention-discovery.md`](references/convention-discovery.md) | Finding the convention documents — the parent walk, the batched query, ordering by depth |
| [`references/behaviours.md`](references/behaviours.md) | The connector behaves unexpectedly, or before relying on any tool's result |
