# A fresh-context prose review

The writer cannot see their own text the way a cold reader does: they know what each sentence was answering. Before a
design doc, an ADR, a README or a long issue body lands, hand it to a subagent that has not seen the session. It reads
and reports; it edits nothing.

## The brief

Give the reviewer, and nothing from the session itself:

- the file (or the text) to review;
- who reads it and what they do with it ("an engineer joining the project, deciding where the cache sits");
- one or two existing documents of the same kind in the repository, as the house standard;
- the project's glossary and the rules it writes by (this skill, and its `design-docs.md` for a design doc).

## What it checks

1. **Written against the session.** A sentence that answers a reviewer or an earlier draft, or a term nobody defined.
2. **Invented specifics.** A reason, number, name, API or example it cannot trace to the code, a cited source or a
   stated measurement.
3. **Unsupported claims.** A comparison without its baseline, a "faster" or "safer" without the mechanism.
4. **Proportion.** A minor point given major space, content carried in parentheses, lists of unlike entries.
5. **Coherence.** Two places that say different things, a term used two ways, a section that contradicts the title.
6. **Length.** What could go without the reader losing anything.
7. **For a design doc,** the five rules of `design-docs.md`.

## The report

- Findings, most important first, each: where (section and sentence), what is wrong, why it matters to the reader,
  and a suggested change. A finding is something a cold reader would trip on, not a matter of taste.
- **Could not verify:** claims it could not trace, and where it looked.
- Nothing else: no rewrite of the document, no summary of it.

The writer then fixes what holds, and says which findings were declined and why.
