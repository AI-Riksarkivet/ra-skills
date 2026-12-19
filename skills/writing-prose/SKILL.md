---
name: writing-prose
description: How project prose reads — design docs, ADRs, READMEs, issue and row bodies, closing comments, commit messages, and the reports an agent hands back. Four rules (the reader never saw the session, never invent a reason, proportion, cut before handing over), a standard for design docs, and a brief for a fresh-context prose review. Use when writing or editing any of those, or reviewing one before it lands. NOT for code comments (`writing-python` → `references/code-style.md`) or for documents written for agents to load (`writing-for-agents`).
---

# Writing prose

Code has linters, type checkers and two reviewers; the prose around it usually has none. A design doc, an ADR, an
issue body, a commit message or a closing comment is read later by someone who was not there: a teammate, the owner a
month on, an agent starting cold. Four rules, then a check before it goes out.

| Writing | Also read |
| --- | --- |
| A design doc (`docs/design/*.md` and the like) | `references/design-docs.md` |
| Anything worth a second reader before it lands | `references/prose-review.md` |

## 1. The reader never saw the session

Write for the person who reads the text cold, never against the conversation that produced it.

- No sentence that only answers a reviewer, an earlier draft or a question asked in the session: "as discussed",
  "now correctly", "no longer", "instead of the old approach". What changed and why belongs in the commit message;
  the document states what is.
- A term the session coined is defined where it is first used, or replaced with the project's own word (its glossary
  wins).
- When a section needs a correction, rewrite the section from what it is for, not by patching a clause onto the old
  text. A patched paragraph reads as an argument with its own past.

## 2. Never invent a reason

Every reason, number, name and example in the text is one you can point at.

- A reason is the owner's (quoted, with its date), the code's (named by file), or a measurement (with what, when and
  on which version). Where none of those exists, ask, or leave the reason out; a plausible reason you made up is worse
  than none, because the next reader will build on it.
- A number is measured or read, never estimated to make a case. A comparison names its baseline and the mechanism
  ("2.3 s, against 9 s on the old path, because the read no longer decodes the whole file").
- An API, a flag or a behaviour of another tool is cited from its docs or source, or said to be unconfirmed.
- An example is real (taken from the code, the data or the issue), or marked as made up for illustration.

## 3. Proportion

Space tells the reader what matters.

- A section's length follows its importance to the reader, not the effort it took. The one decision that shapes
  everything else gets more room than the twelve settings around it.
- Anything worth saying is a sentence, not a parenthesis. A parenthesis that carries a fact, a rule or a reason is
  a sentence hiding; a paragraph carried by its parentheses is a list or a table waiting.
- One idea per paragraph, one point per list entry, and entries of a list similar in size and kind.
- Lead with the answer, the problem or the decision; the background follows for whoever needs it.

## 4. Cut before handing over

Read it once more to cut, after it is right and before anyone else reads it.

- Delete what the reader can infer, what restates the heading, and what a link already says.
- Delete hedges that carry no information ("it should be noted that", "basically", "in order to").
- Keep what was bounded, sampled, deferred or not checked, said plainly: a cut that hides a limit is not a cut.
- A commit message says what the change does and why; a closing comment says what landed, where it was proved, and
  what was left out.
