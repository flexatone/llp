# LLP: start here

This repository defines **Linked Literate Programming (LLP)**, in the
SPEC-rooted form this fork uses: design lives in numbered documents under
`llp/`, code points at them, and this page is where every reader starts, agent
or human. It also ships the checker (`ref-check`) and the workflow skills
(`skills/`). How the fork differs from upstream LLP, and why:
[LLP 0012](./llp/0012-spec-rooted-llp.rfc.md).

This repository follows its own rule: there is no `AGENTS.md` or `CLAUDE.md`.
This page is the entry point.

## Start here

1. `llp/foundation/`: the kernel. [LLP 0000](./llp/0000-linked-literate-programming.explainer.md)
   is the definition of LLP. Read it before making substantial changes.
2. `llp/current/`: what is in play now.
3. The `@ref` annotations in the files you are about to touch, and the documents
   they name.

Both overlay directories hold relative links (symlinks, or small files
containing the relative path). `ls` answers what is in each.

## How documents are numbered

- Documents live flat in `llp/` as `NNNN-slug.type.md`, e.g.
  `0001-adopting-llp.guide.md`. Sub-LLPs nest by dotted number:
  `0010.000-…spec.md` is the first child of LLP 0010, to any depth.
- Take the next free number. Numbers are never reused, and a document is never
  renamed to re-parent it.
- The standard metadata header is `Type`, `Status`, `Systems`, `Author`,
  `Date`, with optional `Role`, `Revised` and `Related`.
- Standard types: **RFC**, **Spec**, **Decision**, **Plan**, **Explainer**,
  **Principles**, **Guide**, **Issue**, **Research**. Define another if none
  fits.

## Writing to the corpus

- Documents are living. Update them when the design changes. Mark a wrong or
  replaced one `Tombstoned` or `Superseded` in its header; files never move.
  Don't leave a stale document unmarked.
- `current/` is the working set: link a new or in-progress LLP there, and
  remove the link when the work is done. That is the archive operation.
  `foundation/` is the kernel the design could be recreated from (LLP 0000's
  admission test). Promote into it by folding settled decisions into a living
  `Active` document, then linking it.
- Prefer updating an existing LLP to creating a new one when the topic is
  already covered.
- Corpus content is contract or recipe. Advisory how-to is marked
  `> **Recipe (advisory)**` and is deletable; normative rules are not
  ([LLP 0004](./llp/0004-design-principles.principles.md), "Contracts over
  recipes").
- Review is scaled to stakes, and the author judges it
  ([LLP 0005](./llp/0005-rfc-process.guide.md)). Setting `Status: Review` opts
  into a formal multi-model loop. The honesty rules always apply: never
  fabricate a review, keep artifacts under `llp/reviews/`, and the author
  decides.
- Land documentation updates in the same commit as the code change that
  motivated them (co-evolution, LLP 0004).

## Citing the corpus from code

- Where code implements a non-obvious decision documented in an LLP, annotate
  it: `// @ref LLP NNNN#section — short gloss`. Don't annotate mechanically: a
  reference should tell the reader something the code and filename don't.
- When changing code that already carries a `@ref`, check the section still
  applies, and update or remove the reference if not.
- This repository uses `@ref` only. Named citations (`SPEC: name`, declared as
  `<!-- slug: name -->`) are part of the fork and are checked when a project
  declares one, but no document here declares a name.
- Run `./ref-check` to validate references and metadata. CI runs it on every
  push, together with the fixtures under `fixtures/`, which pin what must pass
  and what must fail. Drift that takes judgment is `llp-maintain`'s job.

## Agent skills

The workflow skills are under `skills/`; see the README's Skills section. The
orient-first rule below is the standing guidance, and the skills are what it
routes to.

<!-- BEGIN LLP SKILLS MANAGED BLOCK -->
Before editing a subsystem with documented design, orient first: read its
governing LLP, and for non-trivial work invoke `llp-orient` to assemble a
context pack of the constraints the change must respect.

Skills: orient = context before coding · create = author one LLP · review = LLP 0005 loop, scaled to stakes · adopt = set up LLP in any repo or package, interview-first retrofit, install/update the skills · maintain = drift / pre-PR / reconcile / retire / curate (promote → archive → realign, LLP 0011.000) · super-refine = dual-model refine-until-ready · ship = tasks done end to end
<!-- END LLP SKILLS MANAGED BLOCK -->
