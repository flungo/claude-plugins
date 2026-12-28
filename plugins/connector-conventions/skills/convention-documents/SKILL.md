---
name: convention-documents
description: What a convention document is and how one is applied and written, whatever store holds it — a document or page titled CONVENTIONS (also AGENTS or CLAUDE) that states the rules for the container it sits in and everything beneath it. Consult this whenever a connector skill in this plugin finds, applies, captures, or writes one — currently google-drive and notion, which carry how each store is searched — and whenever the user states a rule that implies such a document should exist. Covers scope by placement, deeper wins, one document per container, normalising alternative titles, re-checking a document other agents may have changed, capturing a rule the user states, and indexes the reference on how to write one.
---

# Convention documents

A connected store — a Drive folder tree, a Notion page tree — has no equivalent of a repository's `CLAUDE.md`.
Nothing in it is loaded automatically, so its rules are invisible unless an agent goes looking.

A **convention document** fills that gap: a document or page titled `CONVENTIONS` that states how the contents of the container it sits in are named, filed, structured and handled.
This skill carries what holds for convention documents in every store.
Each connector skill carries only how its store is searched, and what its connector does.

## Scope is placement

A convention document governs **the container it sits in and everything beneath it**, and nothing outside.
Placement is the whole of its scope: it never reaches a sibling tree because it mentions one, links to one, or embeds one.

## Precedence

What the user says in the conversation beats every document.

Below that, where two documents in one chain answer the same question differently, the **deeper** one wins — it is the more specific statement.
Where they address different things, both apply.

Cache per container, never as a single merged blob, so one subtree's rules cannot leak into another.

## One document per container

A container holds **at most one** convention document.
Competing rule sets in one container have no defined precedence between them, which is the ambiguity depth ordering exists to remove.
A second topic is a second section, not a second document.

## Recognised titles

`CONVENTIONS` is the title to create.
`AGENTS` and `CLAUDE` are recognised as equivalents when discovering, so documents written for those ecosystems are found, and so is a title carrying a descriptive tail (`CONVENTIONS - Filing`).
A connector skill's discovery matches a title that **starts with** one of the three keywords, ignoring case.

When you meet an alternative title, or more than one document in a container, offer to normalise: rename to plain `CONVENTIONS`, and combine several into one with a section each, putting any conflict between them to the user.
Offer only; never rename, merge, move or trash a convention document unasked.

If several match and the user has not yet chosen, apply the one whose title matches a keyword most exactly, and say the others are being ignored.

## Discover before you act, and re-check what may have changed

Before the first write in a container, and before reading anything whose handling depends on local rules, find the convention documents governing it — in every ancestor, not just the nearest.

Discovery is **once per session**, cached per container.
Re-run it when the user asks, and after you create or edit a convention document.

Other agents and people edit these documents too.
Keep each document's last-modified time with what you read, and before a write that a cached rule decides — or on returning to the store after a pause of more than about half an hour — check that time again and re-read any document that has changed.

## Say what you loaded

State which convention documents you loaded, and from which containers, the first time they affect what you do.
A rule applied silently is one the user cannot correct.

When discovery finds nothing, say so once — the absence is information, especially where the user expected a document.
Confirm by listing the container rather than by search, which may lag, before reporting that a container has none.

## Capture the rules the user states

When an instruction **implies a convention exists** — a naming pattern, a filing rule, a date format, a "we always/never…" — treat it as a rule worth keeping, not a one-off.

Work out the **scope** it belongs at, and consider whether it is broader than the immediate case.
A rule stated about one item usually holds for its siblings, so its home is their container; sometimes it holds for the tree above.
Push it as deep as it is true, and no deeper.

Then propose recording it — creating a convention document in that container, or adding a section to the one already governing it.
Give the scope and the wording, and write it only once the user agrees.

→ [`references/writing-conventions.md`](references/writing-conventions.md) for how to write the document.
