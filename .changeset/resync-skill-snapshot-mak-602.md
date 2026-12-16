---
"@makespdf/cli": patch
---

Refresh the baked-in `pdf-template-author.md` snapshot from the monorepo
(`lecstor/makespdf` `skills/pdf-template-author.md` on `integration`;
integration `99149e62`, git blob `075b100c`, sha256 `a840b922…`). This is the
MAK-602 follow-up re-copy: the snapshot matches the current merged
`integration` file. `makespdf skill` now prints the updated skill:

- **`doc()` sections**: the prose naming which children stay out of the
  auto-page wrapping now names the real `hdr()`/`ftr()` builders instead of
  the nonexistent `header()`/`footer()` builders (MAK-602).

No code changes - `scripts/bake-skill.mjs` picks the markdown up at build
time, and the CI smoke test `cmp`s the baked `makespdf skill` output against
the file byte for byte.
