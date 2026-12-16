---
"@makespdf/cli": patch
---

Refresh the baked-in `pdf-template-author.md` snapshot from the monorepo
(`lecstor/makespdf` `skills/pdf-template-author.md` on `integration`;
integration `4ddad2c2`, git blob `7fd1c825`, sha256 `5b8c9f83…`). This is the
MAK-596 follow-up re-copy: the snapshot matches the current merged
`integration` file. `makespdf skill` now prints the updated skill:

- **`doc()` sections**: content renders in source order - explicit `page()`
  elements plus each run of consecutive loose content wrapped in its own auto
  page, with nothing dropped. A top-level `each()` / `when()` whose children
  are all `page()` elements stays at the document root and expands to one
  page per item; mixing pages and non-page children at the top level, or
  separating a `when()` branch from its `elseWhen()` / `otherwise()`, throws
  a DSL error naming the section. A page loop matching no items renders one
  blank fallback page (MAK-595).
- **Punctuation**: em dashes in site copy were replaced, mostly with spaced
  hyphens (two pairs became commas), except the watermark text
  `PREVIEW — NOT FOR USE`, which is restored verbatim, and several line-leading
  `- ` fragments were rejoined onto the previous line (MAK-560).

No code changes - `scripts/bake-skill.mjs` picks the markdown up at build
time, and the CI smoke test `cmp`s the baked `makespdf skill` output against
the file byte for byte.
