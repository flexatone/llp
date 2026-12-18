# LLP 0012: SPEC-rooted LLP

**Type:** RFC
**Status:** Active
**Systems:** LLP
**Author:** flexatone / Claude
**Date:** 2026-12-17
**Related:** LLP 0000, LLP 0001, LLP 0011

## Summary

This fork changes LLP in six ways. Each came from moving one real project
(diurn, a market-calendar API) from a 22,000-line `SPEC.md` to an LLP corpus.
The changes are already folded into [LLP 0000](./0000-linked-literate-programming.explainer.md)
and [LLP 0001](./0001-adopting-llp.guide.md). This document records why.

1. [**A root `SPEC.md` is the entry point**](#1-a-root-specmd-is-the-entry-point), not `AGENTS.md` or `CLAUDE.md`.
2. [**Named citations**](#2-named-citations): `SPEC: <name>` resolves to an explicit `<!-- slug: <name> -->` marker, alongside `@ref`.
3. [**Mirrored numbering**](#3-mirrored-numbering) is allowed when a monolith is split: the old section numbers become LLP numbers.
4. [**A chronological log**](#4-a-chronological-log-is-one-sub-llp-per-entry) is one sub-LLP per entry.
5. [**A session journal**](#5-a-session-journal-one-document-per-month): one document per month.
6. [**Verbatim migration**](#6-verbatim-migration): the split is checked byte for byte, and ratified text moves as `Active`.

## Motivation

Upstream LLP assumes a corpus written fresh, or drafted from code by an agent
and then ratified. diurn had neither. It had a specification the operator and
agents had already written together, over months, with:

- 1,285 named citations into it from 316 files: Rust, TOML, Terraform,
  workflows, the site;
- 1,600 numeric § citations inside and outside it;
- a findings log of 198 dated entries that other text leans on by number.

The file had grown past what any session could read: 1.28 MB, about 320k
tokens. Every session grepped it.

LLP's file-per-topic layout and its overlays fixed the reading problem. Four
upstream rules did not fit a project like this, and two practices had to be
invented. Those six are the changes below.

## 1. A root `SPEC.md` is the entry point

Upstream routes agents through a managed block in `AGENTS.md`, with `CLAUDE.md`
as a symlink to it. In this fork the entry point is **`SPEC.md` at the adoption
root**, a short front page. It holds:

- what the project is, in a paragraph;
- the reading order: `llp/foundation/`, then `llp/current/`, then the
  citations in the files in scope;
- how the documents are numbered;
- the rules for writing to the corpus;
- the house rules any reader must follow;
- for a split monolith, an index from every old section number to its document.

**Why.** `SPEC.md` is agent-neutral: no tool claims it, and no tool's installer
rewrites it. It is also what a human opens first, so the two audiences read the
same page. It carries the design's own vocabulary ("SPEC") rather than a
vendor's. An `AGENTS.md` or `CLAUDE.md` that a project keeps for other reasons
should point at `SPEC.md` in one line, not repeat it.

**Where the skills' block goes.** `llp-adopt` writes its managed block (the
orient-first rule and the skills list) into `SPEC.md`, and `llp-orient` reads
`SPEC.md` first.

## 2. Named citations

Next to `@ref <target>#<heading-slug>`, this fork adds a second form:

```text
SPEC: <name>
```

Here `<name>` is declared exactly once in the corpus, on the line under the
heading it names:

```markdown
## 4.3.60 Two venues no client can read
<!-- slug: data-capture -->
```

**Why.**

- **The anchor is explicit, not derived.** A heading slug changes when its
  heading is reworded, and so it breaks every `@ref` to it. A declared name
  survives rewording, moving the section to another document, and splitting a
  monolith.
- **A name says something.** `(SPEC: data-capture)` tells a reader what they
  would find. `#4.3.60` only tells them to go and look.
- **It sits inside prose.** `see (SPEC: metering)` reads as a sentence in a
  comment, a TOML note or a commit message. No comment prefix is needed.

**Contract.** A project using named citations gates three things:

- a citation that names no declaration;
- one name declared twice anywhere in the corpus;
- a declared name that nothing cites.

The third is "mint on demand": a name exists because something needed to point
at that section, and the set only stays honest if it shrinks as well as grows.
Declarations inside fenced code blocks are examples, not declarations. Overlay
links are not read, so they cannot declare a name twice.

**Checker.** `ref-check` gates all three. A project opts in by declaring its
first name; with none declared, `SPEC:` text is left alone, so an upstream
corpus, or prose that only mentions the syntax, is not flagged. Citations
inside `llp/` and on the `SPEC.md` front page are the corpus's own
cross-references: they are not callers. On diurn, `ref-check` and diurn's own
lint agree: 176 names, all cited, none dangling.

## 3. Mirrored numbering

Upstream allocates numbers in creation order. **When a corpus is made by
splitting an existing numbered document**, this fork lets the numbers mirror
the old ones instead: §4.3.N becomes LLP 0043.N, and §3.2 becomes LLP 0030.002.
After the split, new documents take numbers in creation order as usual.

**Why.** Old § citations are in commit messages, reviews and the documents
themselves, and they cannot all be rewritten. If the numbers mirror the old
sections, a reader can map a citation by eye. The front page's index covers
the rest, where a monolith had reused a number.

## 4. A chronological log is one sub-LLP per entry

A dated log of findings, of the "what running it established" kind, is kept as
one sub-LLP per entry under a `Research` parent. Entries are added at the next
number, never folded into older ones, and keep their date in the title.

**Why.** The entries are what later text cites. They are written once and read
singly, and in diurn they made up 58% of the monolith. One file per entry is
LLP's "read just what you need" at its finest grain. Upstream's
living-document rule still applies when an entry turns out to be wrong: mark it
or correct it, don't silently rewrite history.

## 5. A session journal, one document per month

Session notes (what was done, what was pushed, what was learned) go in
`Research` children of one journal parent, one per calendar month. The current
month's document is in `current/`. When the month closes, its link leaves
`current/`.

**Why.** Agents working session by session leave notes that are valuable for a
week and rarely read after. Kept in the "where things stand" document, they
had pushed the live state past 2,500 lines in diurn. A month is a boundary
everyone agrees on, and the archive operation is upstream's: remove the link.

## 6. Verbatim migration

A split is a **move**, done by a script. Before writing anything, it checks
that:

- every source line lands in exactly one document;
- each document, with its LLP header stripped and its headings lowered back,
  equals its source ranges byte for byte.

A document may take several source ranges where the source was not in order.
The migrated documents are `Active`.

**Why.** Text that a project's people had already ratified is not generated
rationale. Upstream's provenance rules ([LLP 0000](./0000-linked-literate-programming.explainer.md#provenance-for-generated-rationale))
are about an agent inventing *why*. Marking moved text `Draft` and tagging it
`[inferred]` would misstate what it is. The byte-for-byte check is what keeps
the claim "nothing was rewritten" honest.

## Follow-up

Done on 2026-12-17, after the first revision:

- **`ref-check`** validates named citations, with the prefix fixed as `SPEC`
  (open question 1). Fixtures `named-citations` and `named-citations-broken`
  pin what must pass and what must fail, and CI runs both.
- **Skills**: `llp-adopt` scaffolds `SPEC.md` and writes its managed block
  there; `llp-orient` reads `SPEC.md` first.
- **This repository** has a `SPEC.md` front page and no `AGENTS.md` or
  `CLAUDE.md`.

Left as they are: the RFCs and reviews written before this one (LLP 0002,
0008–0010, `llp/reviews/`) still say `AGENTS.md`. They record what was decided
then, and LLP 0000 and 0001 say what holds now.

## Open questions

1. Should the citation prefix be fixed as `SPEC`, or configurable? diurn uses
   `SPEC`, and nothing else has needed another prefix.
2. Should named citations eventually replace heading-slug `@ref`s, or should
   both stay?
