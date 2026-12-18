# LLP 0000: Named-citation fixture

**Type:** Explainer
**Status:** Active
**Systems:** Fixture
**Author:** ref-check fixture
**Date:** 2026-12-17

Must pass. Exercises what must *not* be an error: a fenced example of a
declaration, an overlay link to a declaring document, and citations from the
corpus and the SPEC.md front page (they are not callers, but are not errors).
This document cites SPEC: not-declared-anywhere, which is the corpus's own
business and is not checked.

## Token strategy
<!-- slug: token-strategy -->

Tokens rotate. A declaration looks like this:

```markdown
## Token strategy
<!-- slug: token-strategy -->
<!-- slug: example-only -->
```
