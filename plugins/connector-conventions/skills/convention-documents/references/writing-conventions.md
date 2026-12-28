# Writing a convention document

How to write a convention document so an agent finding it can act on it, whatever store holds it.
Where to create it, and in what format, is the connector skill's — `google-drive` or `notion`.

## Structure

Top-level topics are first-level headings, one per topic, with nothing above the first heading except a sentence saying what the container holds.

Nest freely below that.
Second-level headings and deeper are for structure *within* a topic — cases, exceptions, worked examples — and are encouraged where a topic has real internal shape.
The rule is only that a **topic** starts at the first level, so that the document reads as a flat list of rules with their detail tucked underneath.

Cover what an agent needs to **read, find and reference** the content, not only to write it: what a field means and which copy is authoritative, where each kind of thing is filed, and whether and how the container may be linked to from elsewhere.
An agent that knows how content was written can find it without searching, and one that knows what it means will not misread it.

Name each heading for the **decision it settles**, since that is what an agent scans to find the rule bearing on what it is doing.
`Which date to use` earns its place; `Notes on dates` does not.

> **🤖 Agent** — when writing a document, take its headings from the container's actual rules.
> Never copy the headings from an example, and never carry a rule from one container's document into another's.

## Writing rules an agent can follow

- **State the rule, then the reason.**
  The rule is what gets applied; the reason is what lets an agent extend it to a case you did not anticipate.
- **Give the failure mode.**
  Naming the specific misreading a rule prevents is worth more than restating the rule.
- **Say what is deliberate.**
  Anything that looks like a mistake gets tidied up by someone unless the document says it is intentional, and why.
- **Give a check, where one exists.**
  A rule with a test attached — a relationship that should hold, a range a value should fall in — is verifiable rather than merely stated.
- **Record open questions as open.**
  An item nobody could resolve, a decision not yet made — say so, rather than leaving an agent to infer a rule from an inconsistency.

Prefer the imperative.
*"Preserve duplicate markers"* is unambiguous in a way that *"duplicate markers are generally preserved"* is not.

Push each rule as **deep** as it is true.
A rule at the top of a tree binds everything beneath it, so one that only holds for a single subtree belongs in that subtree — where it will also win, being deeper.

## Keeping it true

The document is read *before* the container is touched, so a stale rule is applied with the same confidence as a current one.

- Update it in the same session in which a rule changes.
- Where the store keeps no readable history of the document, say in it when it was last updated.
- When a session establishes a rule that previously existed only in someone's head, propose writing it in.
  That is how the document accumulates.

## What does not belong

- **Secrets and personal data.**
  Anything an agent may read, treat as read — no credentials, keys, account numbers, or anything you would not want quoted back in another context.
- **Rules for other containers.**
  Put those in those containers, where their scope is correct.
- **An inventory of the contents.**
  It goes stale immediately, and the container's own listing is authoritative.
  Describe the rules; let the listing describe the contents.
- **Facts about the user.**
  Preferences and context about the person belong in whatever memory they use, not in a document that governs a container.
