# Design docs

A design doc says how a part of the system is built and why it is built that way. It is not the study that led to it,
the plan for building it, or the list of rows that will: those are an issue, a spec or the commit history. Five rules.

## The problem before the proposal

The first section says what is wrong or missing, for whom, and how you know (a measurement, an incident, an owner's
ruling). A reader who stops after it knows why the document exists.

## Present tense, the end state

Describe the design as it is once built: "the strip draws its waveform from one texture", not "we will move the
waveform to one texture" or "previously it drew …". The path from here to there belongs in the rows that build it;
the history belongs in commits.

## The interface in full, the internals in broad strokes

Every door, setting, file format, wire shape and limit another part depends on is written out exactly: names, types,
units, bounds, the error each failure answers. Internals get the shape and the reason, enough to read the code
against; the code is their detail.

## A position on every point

Every question the design raises is answered in it. A decision the author cannot make is put to the owner before the
document is written, and the answer goes in with its date. A document with an "Open questions" section is a draft.

## Every rejected option, fairly

One section, near the end, lists the options that lost. Each is stated in its strongest form, with the real reason it
lost, including a reason that is not technical ("the owner chose", "nobody here runs it"). An option written to lose
teaches the reader nothing and invites the same argument again.

## What it rests on

Say what the design was checked against and what was not: the code read (by file or commit), the measurements (what,
when, which version), and what was assumed. "Not confirmed, and where I looked" is a legitimate last section.
