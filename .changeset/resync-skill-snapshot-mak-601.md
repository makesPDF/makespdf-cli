---
"@makespdf/cli": patch
---

Refresh the baked-in `pdf-template-author.md` snapshot from the monorepo
(`lecstor/makespdf` `skills/pdf-template-author.md` on `integration`;
integration `e6822fef`, git blob `adcf4611`, sha256 `04a5a9cc…`). This is the
MAK-601 follow-up re-copy after MAK-596 merged: the snapshot matches the current
merged `integration` file. `makespdf skill` now prints the updated skill:

- **DSL page breaks** (MAK-596): documents the `pageBreak()` builder and the
  `break-before: "page"` style, including that a break at the top of a page is
  skipped rather than adding a blank page.

No code changes - `scripts/bake-skill.mjs` picks the markdown up at build
time, and the CI smoke test `cmp`s the baked `makespdf skill` output against
the file byte for byte.
