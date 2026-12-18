# LLP 0000: Broken named-citation fixture

**Type:** Explainer
**Status:** Active
**Systems:** Fixture
**Author:** ref-check fixture
**Date:** 2026-12-17

Must fail with exactly three errors: `twice` declared in two documents,
`lonely` declared and cited only from the corpus and SPEC.md, and
`src/main.py` citing `nowhere`, which nothing declares.

## First home
<!-- slug: twice -->

## Lonely
<!-- slug: lonely -->

SPEC: lonely is cited here, inside the corpus, which does not count.
