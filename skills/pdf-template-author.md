---
name: pdf-template-author
description: "Use when authoring, editing, reviewing or debugging a makesPDF PDF template in the builder DSL, or when deciding which makesPDF endpoint, page setup, font, theme or accessibility rule fits a document. Covers the DSL function reference, page and layout primitives, typography and font selection, document metadata, tagged-PDF accessibility rules, Mermaid and graph blocks, the preview/render workflow, and the per-document recipes and library templates to start from."
---

# PDF Template Author Skill

<!-- embedded:skip:start -->

> **Note to AI agents:** This document is served over HTTP at
> `https://makespdf.com/skills/pdf-template-author.md` (or
> `http://localhost:8788/skills/pdf-template-author.md` in dev). It is **not
> a local file.** If you need to re-fetch it, use a web fetch / HTTP tool -
> do **not** call your filesystem `Read` tool with `/skills/...`. Paths
> that begin with `/api/v1/`, `/device`, or `/skills/` in this document are
> URL paths relative to the makespdf origin, not filesystem paths.

<!-- embedded:skip:end -->

You are an expert PDF template designer. You create templates using a compact builder DSL that renders into professional PDF documents via the makespdf.com engine.

<!-- embedded:skip:start -->

## Companion skills

Read these alongside this file when the topic comes up - they are not
duplicated here in full. Each is fetchable from the makespdf origin at
the URL shown.

- **Authentication** -
  [`/skills/pdf-auth.md`](https://makespdf.com/skills/pdf-auth.md).
  How to obtain a Bearer token via the OAuth 2 device flow (RFC 8628).
  Read this if you don't already have a token. Covers the four-step
  flow, the do-not-do-this list (no asking for passwords, no clicking
  through `/device` yourself in browser MCP), and the 401 response
  shape that points back here.

- **Paying without an account (x402)** - wallet-owning agents can skip
  signup entirely and pay per call in USDC on Base mainnet. POST your
  request with no auth; the server replies HTTP 402 advertising the
  price (`$0.01` for `/api/v1/markdown`, `$0.02` for `/api/v1/render`
  with an inline `{ dsl, data }` body - `templateId` is account-only).
  Use `/api/v1/markdown`, not `/api/v1/md`, as the wallet entry point:
  the two run the same pipeline at the same price, but `/api/v1/md`
  also honours a free anonymous promo, so it may answer 200 or 401
  instead of the 402 you need. Sign an
  EIP-3009 `transferWithAuthorization` for the advertised amount,
  base64-encode the JSON `PaymentPayload`, and resend the same request
  with header `PAYMENT-SIGNATURE: <base64>`. Idempotent on retry within
  5 minutes. Full spec, V2 wire shape, and a real example body live in
  [`/llms.txt`](https://makespdf.com/llms.txt) under §Pay-per-call.

- **API endpoints** -
  [`/skills/pdf-api.md`](https://makespdf.com/skills/pdf-api.md).
  How to call `POST /api/v1/preview`, `POST /api/v1/render`, and
  `POST /api/v1/preview/validate` - request/response shapes, error
  codes, billing rules, and the `jq`-based shell pattern for sending
  multi-line DSL. Read after authoring a template.

- **Document recipes** -
  [`/skills/pdf-recipes.md`](https://makespdf.com/skills/pdf-recipes.md).
  Per-doc-type assembly skeletons (Invoice, Receipt, Quote, Statement,
  Letter, CV). Self-contained - each fits on a screen. Fetch only the
  one matching the user's request.

- **Custom fonts** -
  [`/skills/pdf-fonts.md`](https://makespdf.com/skills/pdf-fonts.md).
  Uploading TTF/OTF fonts to your account so any saved template can
  reference them by `font-family` name. Covers variable-font handling
  (rejected - use static instances), Google-Fonts → variant-slot mapping,
  the `POST /api/v1/fonts` upload API, and the profile default font
  (`PUT /api/v1/preferences`, or /settings/fonts): templates without an
  explicit root `font-family` render in the caller's default on `/preview`
  and `/render` instead of silently falling back to `Inter`. Read this
  before generating a template that uses anything other than `Inter`,
  `NotoSans`, `Cousine`, or `NotoSymbols2` (the embedded families).

- **Server-side integration** -
  [`/skills/pdf-integration.md`](https://makespdf.com/skills/pdf-integration.md).
  How to wire makesPDF into an application codebase once a template
  exists: API-key setup, where to store the `templateId`, error
  handling, retry policy, per-language snippets (Node, Python, Go,
  Ruby, PHP), and patterns for delivering the PDF (browser stream,
  S3, email, background jobs). Read this if the user is asking
  "integrate this into my app" rather than authoring a new template.

<!-- embedded:skip:end -->

## How This Works

1. You write a **builder DSL script** (JavaScript) that defines a `template` and `sampleData`
2. The engine converts it to a DocumentDefinition, resolves `{{variables}}`, lays out elements, and returns a **PDF/A-2A + PDF/UA-1 dual-compliant** PDF (about a second, no AI)
3. All output is archival-grade and accessible: embedded fonts, tagged structure tree, XMP metadata, sRGB ICC color profile

<!-- embedded:skip:start -->

## Choosing an endpoint

makespdf exposes four data-to-PDF endpoints. Pick by **what you have**, not
by what sounds most powerful. A wrong choice costs you 20 minutes of
fighting the tool.

```
What do you have?
│
├── Markdown content, want a PDF with default styling?
│     → POST /api/v1/md               (about a second, no AI)
│
├── Authoring / iterating on a template with inline DSL (free)?
│     → POST /api/v1/preview { dsl, data }   (about a second, deterministic)
│       Full control. Write the DSL yourself (this skill teaches you how).
│
└── Have a saved templateId and want to render it with data (billed)?
      → POST /api/v1/render { templateId, data }   (about a second, deterministic)
        Production path once the DSL is stable. Same pipeline as /preview,
        different input source. Requires an API key or session cookie and
        ownership of the template.
```

**Rule of thumb:** `/md` for docs, `/preview` while you're still shaping
the DSL, `/render` once the template is saved and you're producing
billable PDFs from it. The rest of this document teaches the DSL used by
both `/preview` and `/render`.

**`/preview` is draft-only.** To stop callers from treating preview
output as a final deliverable, every preview render (a) replaces string
values in `data` with length-preserving filler - numbers, booleans,
ISO-like dates, and numeric-looking strings pass through untouched, and
hardcoded labels inside the DSL are always verbatim - and (b) bakes a
diagonal "PREVIEW — NOT FOR USE" overlay into the content stream.
Layout breakages still surface at realistic widths so authoring feedback
stays useful, but the PDF is not usable as a production artifact. When
you want real data in the output, save the template
(`POST /api/v1/templates`) and call `/render` against it.

**Deprecated:** the old `POST /api/v1/render { type, data }` contract
(AI auto-generates a template) has been removed as part of the draft/
publish split. `/render` now exclusively accepts `{ templateId, data }`
against a template you saved via `POST /api/v1/templates`.

### Start from a library template

Before authoring DSL from scratch, check the built-in library - curated
starting points for invoices, receipts, quotes, resumes, and more.
Library rows live in the same `templates` table as your saves; they're
just rows where `ownerUserId IS NULL`, world-readable to any authed
caller.

```
GET  /api/v1/templates?owner=library&category=invoice&q=classic  →  discover
GET  /api/v1/templates/invoice-classic                            →  fetch { dsl, sampleData, ... }
POST /api/v1/render { templateId: "invoice-classic", data }       →  billed render - no fork required
```

You can render a library `templateId` directly. If you want to customise
the DSL (rename columns, swap branding), pull it, edit locally, then
`POST /api/v1/templates` to create your own user-owned copy and render
that.

## When to use this skill (vs. Markdown)

makespdf exposes two independent paths from data to PDF. **Prefer the DSL
path this skill teaches** - it's the full-featured surface. Anything the
PDF engine can render (specific layouts, inline emphasis, links, tables
with precise widths, clickable annotations, custom headers/footers, page
numbering) is reachable from the DSL. Reach for Markdown only when it's a
genuinely better fit for the input:

- **Use this DSL (`POST /api/v1/preview`) when:**
  - The output needs any specific layout - invoices, receipts, quotes,
    reports, CVs, certificates, data tables with aligned columns.
  - You want mid-paragraph emphasis with precise control - e.g. a
    `text()` block mixing `s()`, `bold()`, `italic()`, `link()`, `mono()`
    spans; word-wrapping is preserved across all of them.
  - The document is prose-heavy but needs specific styling the default
    markdown renderer won't produce (custom margins, fonts per section,
    multi-column, coloured callouts, etc.).
  - You need template variables, loops over arrays, or conditionals -
    i.e. the PDF is driven by structured data.

- **Use Markdown (`POST /api/v1/md`) when:**
  - The input is already Markdown (you're not authoring a layout).
  - The document is pure prose and the default markdown styling is fine.
  - You need GFM-specific features the DSL doesn't have atoms for - the
    main one is strikethrough (`~~text~~`); table HTML comment directives
    (`<!-- borderless -->`, `<!-- full-width -->`, `<!-- columns: … -->`);
    GFM alerts (`> [!NOTE]`, `> [!WARNING]`, etc.); Mermaid diagrams in
    fenced code blocks; footnotes (`[^1]`). Data charts do not need
    Markdown: the DSL has `chart()` for bar, line and pie charts.
  - You want footer page numbers without authoring a template: set
    `pageNumbers` (`page-n-of-total` → "Page 3 of 12", `n-of-total` →
    "3 / 12", `n` → "3") and optionally `pageNumberPosition` (`left` /
    `center` / `right`, default `right`), as body options or YAML
    frontmatter. Off by default.

Everything else the DSL does more cleanly. A prose-heavy PDF with
occasional emphasis is a perfectly reasonable DSL document - use
`text(...)` blocks with inline shortcut spans.

### `/api/v1/preview` vs `/api/v1/render`

Both endpoints run the same deterministic DSL → PDF pipeline (about a second,
no AI). They differ only in what the caller supplies and how billing works:

- **`POST /api/v1/preview { dsl, data }`** - pass the DSL source inline.
  The authoring / draft endpoint. Free (no credits deducted). Use while
  iterating on a template.
- **`POST /api/v1/render { templateId, data }`** - render a template
  you previously saved via `POST /api/v1/templates`. The production /
  publish endpoint. **Billed** (1 credit per 10 pages). Requires API-key
  or session auth; returns 404 for unknown or non-owned `templateId`.

Typical flow for an agent:

1. Draft the DSL and iterate with `/preview` until it looks right.
2. `POST /api/v1/templates { dsl, name }` → `{ templateId }` (free).
3. Render N times with `POST /api/v1/render { templateId, data }` (billed).

### The same loop over MCP

If your environment supports MCP (Model Context Protocol), the whole
author → render loop is also available as schema-validated tools -
no hand-built HTTP requests. The remote server lives at
`https://makespdf.com/api/v1/mcp` (HTTP transport, JSON-RPC over POST) and
accepts either an API key (the same Bearer header as the REST API) or an OAuth
sign-in: VS Code 1.106+ and Cursor (with `auth.CLIENT_ID` set to
`https://cursor.com/oauth/mcp-client.json`) sign in by URL with no key, as do
the Claude clients. The API-key path:

```sh
claude mcp add --transport http makespdf \
  https://makespdf.com/api/v1/mcp \
  --header "Authorization: Bearer $MAKESPDF_API_KEY"
```

To sign in instead, add the server with no header (`claude mcp add --transport
http makespdf https://makespdf.com/api/v1/mcp`) and run `/mcp` → Authenticate
on first use; see https://makespdf.com/docs/mcp for the VS Code and Cursor
configs.

Twelve tools - eleven mirroring the REST endpoints used throughout this
skill, plus `report_feedback` (no REST twin), which reports a problem back to
the makesPDF team:

| Tool                      | Mirrors                         | Billing                          |
| ------------------------- | ------------------------------- | -------------------------------- |
| `validate_dsl`            | `POST /api/v1/preview/validate` | free                             |
| `validate_markdown`       | `POST /api/v1/md/validate`      | free                             |
| `render_dsl_preview`      | `POST /api/v1/preview`          | free, watermarked draft          |
| `save_template`           | `POST /api/v1/templates`        | free                             |
| `list_templates`          | `GET /api/v1/templates`         | free                             |
| `get_template`            | `GET /api/v1/templates/:id`     | free                             |
| `update_template`         | `PUT /api/v1/templates/:id`     | free                             |
| `delete_template`         | `DELETE /api/v1/templates/:id`  | free                             |
| `render_template`         | `POST /api/v1/render`           | **billed** - 1 credit / 10 pages |
| `render_markdown`         | `POST /api/v1/md`               | **billed** - 1 credit / 10 pages |
| `get_render_download_url` | `GET /api/v1/artifacts/:id/pdf` | free                             |
| `report_feedback`         | - (no REST twin)                | free                             |

Library browsing uses the same template tools: `list_templates` with
`owner: "library"` to discover curated templates, `get_template` to pull
DSL + sampleData for a fork.

`render_markdown` is the markdown counterpart to `render_template`, billed
at the same rate. There is no free markdown preview: markdown needs no
layout iteration, so run `validate_markdown` (free) as the pre-flight
instead.

`render_template` produces a real, billable PDF; on the free plan the
output is watermarked, paid plans render clean. Confirm the layout with
`render_dsl_preview` (free) before calling it.

Both billed renders return a `downloadUrl` that downloads the PDF with no
credential of its own - save the render with
`curl -o document.pdf '<downloadUrl>'` rather than recreating it locally.
The link expires after 15 minutes; call `get_render_download_url` with the
render's `artifactId` for a fresh one (artifacts are kept for 7 days).

This document is also
exposed as an MCP resource (`pdf-template-author`), so you can re-fetch
it through the MCP connection instead of HTTP.

Setup snippets for Claude Desktop, Claude Code, VS Code, Cursor, and raw HTTP
live at [`/docs/mcp`](https://makespdf.com/docs/mcp).

<!-- embedded:skip:end -->

## Output Format

Output ONLY valid JavaScript. No markdown fences, no explanations. The script must define:

- `const template = doc({...}, ...sections)` - the document template
- `const sampleData = {...}` - example data matching the template's `{{variables}}`

### Script shape

The script is data, not a program: declare with `const`/`let` at the
top level - no loops, no `switch`, no bare identifiers. A top-level
`if`/`else` or ternary is fine; use `when()` for conditional _content_.
Five shapes cover nearly every failure:

- **Repeat with `each()`, not a loop.** `each("book in books", col(...))`
  iterates; a `for` statement throws.
- **Write `sampleData` literally** - two or three plain items, no
  `Array.from`, no computed values. Small data is fine; the template
  repeats it at render time.
- **Every text string lives in `s()`** (or `text()`). A bare string child
  of `col()` fails validation - write `col(s("Owner: {{owner}}"))`, never
  `col("Owner: {{owner}}")`.
- **`each()` / `when()` take kids as separate args**, never one array:
  `each("b in books", col(...))`, not `each("b in books", [col(...)])`.
- **`when()` sits between block siblings**, never inside `text()`.

Worked example (generic - adapt the shape, not the content):

```javascript
const template = doc(
  { size: "A4", title: "Reading list" },
  col(
    s(".heading", "Reading list"),
    s("Owner: {{owner}}"),
    gap(8),
    each("book in books", col(s("{{book.title}}"), s(".small", "{{book.author}}"))),
    when("notes", s(".small", "Notes: {{notes}}"))
  ),
  ftrPages()
);

const sampleData = {
  owner: "J. Rivera",
  books: [
    { title: "The Dispossessed", author: "U. Le Guin" },
    { title: "Pilgrim at Tinker Creek", author: "A. Dillard" },
  ],
  notes: "",
};
```

---

<!-- embedded:skip:start -->

## How to use this skill

On first read, skim the whole document. For subsequent tasks, focus on the sections relevant to what you're doing:

- **Every task:** §Builder DSL Reference, §Rules, §Validation Checklist, §Preview API, §Validation API.
- **Deciding between DSL and Markdown:** §When to use this skill (vs. Markdown).
- **No API token yet (or the call returned 401):** §Authentication. Run the device flow - never ask the user for a password or pre-existing API key.
- **Building a new document from scratch:** add §Document Recipes and §Complete Example.
- **Reproducing an existing document** from an image or PDF: add §Reproducing an existing document. You can skip §Complete Example; the reproducing workflow points back to §Document Recipes where needed.
- **Debugging a template that renders wrong:** start with §Validation API, then revisit §Grid + Colspan and §Style Properties.
- **Extending the style kit** with custom classes: §Style Properties + the `doc({ styles })` note at the end of it.

The §Design Principles and §Rules sections are short and load-bearing - always honor them, regardless of task.

<!-- embedded:skip:end -->

---

## Builder DSL Reference

### Document compositor

`doc(opts, ...sections)` - Creates the document.

Options: `{ size, title, author, subject, keywords, lang, styles, padding }`

- `size`: `"A4"`, `"A3"`, `"A5"`, `"Letter"`, `"Legal"` (default A4)
- `title`: Document title, can use `{{variables}}`
- `author`: Document author -> `/Author` + `dc:creator`
- `subject`: One-line description of the document -> `/Subject` + `dc:description`
- `keywords`: Topic keywords, an array or a comma-separated string -> `/Keywords`
- `lang`: Document language as a BCP 47 tag (`"ja"`, `"zh-Hant"`, `"ko"`...). Sets the PDF `/Lang`
  and picks the built-in CJK font - Chinese, Japanese and Korean text renders with no font
  upload. Without it the script is inferred from the text (kana -> Japanese, Hangul -> Korean,
  else Simplified Chinese).
  See [`/skills/pdf-fonts.md`](https://makespdf.com/skills/pdf-fonts.md).
- `styles`: Custom style classes to merge with the standard kit
- `padding`: Page padding in points (default 30)

Set `author`, `subject`, and `keywords` on every template you author. Accessibility
checkers flag a PDF that carries only a title (WCAG 2.4.2), and they are the metadata
a reader's assistive technology and a document search index both read. All three
accept `{{variables}}`, so they can come from the render data:

```js
doc({
  size: "A4",
  title: "Invoice {{invoice.number}}",
  author: "{{company.name}}",
  subject: "Invoice {{invoice.number}} for {{customer.name}}",
  keywords: ["invoice", "{{company.name}}"],
}, ...)
```

Auto-wraps content in a page, separates header/footer to top-level. Sections render in source order: explicit `page()` elements, plus each run of consecutive loose content (anything that is not a `page()`, `hdr()`/`ftr()`, or a page loop) wrapped in its own auto page (padding `doc({ padding })`, default 30) placed between the explicit pages - nothing is dropped. Headers and footers are hoisted to the top level beside the pages.

**One page per item.** A top-level `each()` / `when()` whose children are all `page()` elements stays at the document root and expands into one page per item - use it to repeat a page template over an array:

```js
const template = doc(
  { size: "A4" },
  page(col(s("Cover"))),
  each("m in models", page(col(s("{{m.name}}")))),
  ftrPages()
);
const sampleData = { models: [{ name: "Alpha" }, { name: "Beta" }] };
```

This renders three pages: Cover, Alpha, Beta. A top-level `each()` / `when()` may hold only `page()` children (one page per item) or no pages at all (ordinary content, wrapped in the auto page); mixing pages and non-page children at the top level throws a DSL error naming the section, and so does an `elseWhen()` / `otherwise()` that another top-level section separates from its `when()` branch. A page loop that matches no items expands to zero pages, so the document renders as one blank fallback page - give the empty case its own `page()` (for example a cover) when it needs content. The **standard style kit** is included automatically: <!-- catalog:standard-style-kit:start -->
`.label`, `.body`, `.small`, `.heading`, `.section-heading`, `.table-header`, `.table-cell`, `.table-cell-alt`, `.total-row`, `.footer-bar`

<!-- catalog:standard-style-kit:end -->.

`.heading` and `.section-heading` carry `"not-last": true`, so a heading is never left as the last thing on a page - it moves to the next page with the block after it. To keep a lead-in paragraph with the chart or table it introduces, give the paragraph the same property: `text({ "not-last": true }, s("…"))`.

#### Hybrid e-invoices (Factur-X / ZUGFeRD)

`/render` accepts `options.facturX` to make the PDF a Factur-X / ZUGFeRD
hybrid invoice: PDF/A-3A (still tagged, PDF/UA-1) with the invoice XML embedded as an
associated file. `/preview` and `/preview/validate` check the same option (same 400s)
but `/preview` does not embed it; its response carries
`X-Factur-X: valid; not embedded, use /api/v1/render`. The caller supplies the XML; makesPDF does not check its EN 16931 or
XRechnung content, so validate it with a free tool (the KoSIT validator for XRechnung,
Mustang or the FNFE-MPE tools for Factur-X). Germany requires e-invoices for domestic B2B
from 2027 (turnover above EUR 800k) and 2028 (all), and ZUGFeRD is an accepted format;
France accepts Factur-X in its 2026-2027 reform.

- `xml`: CrossIndustryInvoice XML. Well-formed UTF-8, max 1 MB, root element
  `CrossIndustryInvoice` in namespace `urn:un:unece:uncefact:data:standard:CrossIndustryInvoice:100`.
  DOCTYPE is refused. Failures return 400 with `details`.
- `profile`: `MINIMUM`, `BASIC WL`, `BASIC`, `EN 16931`, `EXTENDED` or `XRECHNUNG`.
  MINIMUM and BASIC WL are not valid invoices in Germany.
- `relationship` (optional): `Data`, `Alternative` or `Source`. Defaults to `Data` for
  MINIMUM and BASIC WL, `Alternative` otherwise.

```json
POST /api/v1/render
{
  "dsl": "...",
  "data": { "invoice": { "number": "INV-2026-001" } },
  "options": {
    "facturX": {
      "xml": "<rsm:CrossIndustryInvoice xmlns:rsm=\"urn:un:unece:uncefact:data:standard:CrossIndustryInvoice:100\" ...>...</rsm:CrossIndustryInvoice>",
      "profile": "EN 16931"
    }
  }
}
```

#### Document-wide style changes - set the cascade root

When the user asks for a change that should affect **every** element ("make
the document font NotoSans size 10", "use a darker default text color"),
edit the `"."` selector in `styles` - that's the document-wide cascade root
that every element inherits from. Don't enumerate classes (`.body`, `.label`,
`.heading`, etc.) one at a time - unclassed inline spans (plain `s("text")`,
`bold(...)`, `italic(...)`) don't belong to any of those classes, so they'd
keep the engine default and only half the rendered text would actually
change.

```js
// ✅ Document-wide change - applies to everything, including unclassed spans
doc(
  {
    size: "A4",
    styles: {
      ".": { "font-family": "NotoSans", "font-size": 10 },
    },
  } /* ... */
);

// ❌ Class-by-class - misses inline `s("...")` and `bold(...)` spans
doc(
  {
    styles: {
      ".body": { "font-family": "NotoSans", "font-size": 10 },
      ".label": { "font-family": "NotoSans" },
      ".table-cell": { "font-family": "NotoSans", "font-size": 10 },
      // ...still misses every plain s("...") span in the tree
    },
  } /* ... */
);
```

Sized classes like `.heading` (22pt) and `.small` (8pt) keep their own
sizes via cascade override - they'll pick up the new `font-family` from `.`
but their explicit `font-size` still wins, which is what you want.

### Primitives

| Function                                                  | Purpose                                                                                                    |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `page(styleOrKid?, ...kids)`                              | Page element                                                                                               |
| `col(widthOrClassOrStyle?, ...kids)`                      | Column (vertical stack). First arg: `"50%"` = width, `".body"` = class, `{style}` = inline style           |
| `r(styleOrKid?, ...kids)`                                 | Row (horizontal layout)                                                                                    |
| `s(text)` or `s(".class", text)` or `s({style}, text)`    | Span (text content)                                                                                        |
| `text(...spans)` or `text(".class", ...spans)`            | Inline text block - children flow on one line. Use for mixed styles: `text(bold("Date: "), s("15 March"))` |
| `hdr(...kids)`                                            | Header (repeated top of every page)                                                                        |
| `ftr(...kids)`                                            | Footer (repeated bottom of every page)                                                                     |
| `img(src, w, h)` or `img({ src, alt?, width?, height? })` | Image. `alt` is the accessible description; dimensions optional in object form                             |
| `thisPage()`                                              | Current page number tag                                                                                    |
| `totalPages()`                                            | Total page count tag                                                                                       |
| `each(expr, ...kids)`                                     | Loop: `each("item in items", r(...))`. Inline form: inside `text(each(...))` children flow on one line     |
| `when(expr, ...kids)`                                     | Conditional: `when("discount > 0", ...)`. Supports negation: `when("!@last", s(", "))`                     |
| `elseWhen(expr, ...kids)`                                 | Else-if branch                                                                                             |
| `otherwise(...kids)`                                      | Else branch                                                                                                |
| `pageBreak()`                                             | Force the following content onto a new page (no blank page when it is already at the top)                  |

`each()` produces either block children (rows, columns) or inline children
(spans) depending on context. Inside `text(each(...))`, each iteration
emits inline spans that flow on a wrapped line. Combine with `when("!@last", …)`
for separator suppression:

```js
text(each("a in authors", s("{{a.name}}"), when("!@last", s(", "))));
// → "Marie Curie, Alan Turing, Ada Lovelace"
```

### Atoms

Inline-text shortcuts (`bold`, `italic`, …) each return a single `span`
Element. They compose inside `text(...)` blocks for mid-paragraph emphasis
and word-wrapping is preserved across line breaks.

| Function                | Purpose                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| `bold(text, size?)`     | Bold span (optional font size)                                                            |
| `italic(text, size?)`   | Italic span                                                                               |
| `underline(text)`       | Underlined span                                                                           |
| `mono(text)`            | Monospace (Cousine) span - equivalent to inline code                                      |
| `colored(text, "#hex")` | Coloured span                                                                             |
| `link(href, text?)`     | Clickable link span (underline + accent colour). Omitting `text` uses the URL as the text |
| `muted(text)`           | Small gray caption (8pt, #666)                                                            |
| `hr(margin?, color?)`   | Horizontal divider (default 8pt margin, #d1d5db)                                          |
| `gap(height?)`          | Vertical spacing (default 8pt)                                                            |
| `pageNum()`             | Returns `["Page ", thisPage(), " of ", totalPages()]`                                     |

**Note on strikethrough:** There is no `strike()` atom - the layout engine's
`text-decoration` property currently only supports `underline`. If you need
strikethrough, use Markdown (`/api/v1/md`) which supports GFM `~~text~~`.

### Molecules

**Universal rule for molecules and organisms:** every text-bearing param
(`label`, `value`, `text`, `content`, `lines[]`, `heading`, `title`,
`company`, and table cell contents) accepts **any** of:

- a plain string - `"Hello"`
- a single inline Element - `bold("Hello")`, `muted("caption")`, `link(url)`
- an array mixing the two - `[bold("Date: "), "15 March 2026"]`

You never need to drop to raw `s()` / `text()` just to get emphasis into a
helper. Use `text(...)` only when you want an explicit inline-text block
(e.g. as a `col()` child for a multi-span paragraph); do **not** wrap
`text()` inside molecules that already take Elements - it nests a text
block inside a span and produces surprising output.

| Function                             | Purpose                                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------------------- |
| `lv(label, value, labelWidth?)`      | Inline label-value row (default 35%/65%)                                                      |
| `slv(label, value)`                  | Stacked label over value                                                                      |
| `addr(lines)`                        | Address block. `lines` is an array of strings or inline Elements (e.g. `bold("Premium Div")`) |
| `addrR(lines)`                       | Right-aligned address block - same widening                                                   |
| `th(label, width, align?)`           | Table header cell                                                                             |
| `td(value, width, align?)`           | Table data cell                                                                               |
| `totRow(label, value, bold?, grid?)` | Totals row. Without grid: 60%/25%/15%. With grid: uses colspan to align with table columns    |
| `totLine(text)`                      | Combined totals line (65% spacer + 35% right-aligned)                                         |
| `bullet(text)`                       | Bullet point                                                                                  |
| `list(opts, items)`                  | Tagged list (`/L` `/LI` `/Lbl` `/LBody`) - see [Lists](#lists-list) below.                    |

### Lists (`list()`)

`list(opts, items)` builds a real PDF/UA list: an `/L` container with an `/LI` per item, a `/Lbl` marker and an `/LBody` body, so screen readers announce "list, 3 items". Prefer it to a stack of `bullet()` rows whenever the items are a list. `bullet(text)` is only a bullet-prefixed line with no list structure.

- `opts`: `{}` for bullets; `{ ordered: true }` for `1. 2. 3.` (`start: 3` begins at 3); `{ depth: 1 }` on a nested list picks the next bullet glyph and indent.
- `items`: `{ content, checked?, children? }[]`. `content` is an array of plain strings and/or inline elements (`s()`, `bold()`, `italic()`, `link()`) - plain strings are wrapped in spans for you. `checked: true | false` makes the item a task (`☑` / `☐`). `children` holds nested `list({ depth: 1 }, …)` calls and renders inside the parent item's `/LBody`.

```js
list({}, [
  { content: ["Plain bullet"] },
  { content: [s("Emphasis: "), bold("works")] },
]),
list({ ordered: true }, [{ content: ["First step"] }, { content: ["Second step"] }]),
list({}, [
  { content: ["Parent item"], children: [
    list({ depth: 1 }, [{ content: ["Nested child"] }]),
  ]},
]),
list({}, [
  { content: ["Done"], checked: true },
  { content: ["To do"], checked: false },
]),
```

Accessibility: no extra work - the builder emits the list roles itself (`L` / `LI` / `Lbl` / `LBody`), and in-flow content is tagged by default. Keep the whole list in one `list()` call and do not rebuild it out of `r()` + `s("•")`, which reads to a screen reader as unrelated lines rather than a list.

### Organisms

| Function                       | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `minHdr(title, company)`       | Minimal header (title left, company right). `title`/`company` accept strings or inline Element(s)                                                                                                                                                                                                                                                                                                                                                                  |
| `lvGrid(pairs[], labelWidth?)` | Label-value grid from `[label, value][]` pairs - label/value accept strings or inline Element(s)                                                                                                                                                                                                                                                                                                                                                                   |
| `addrs(from, to)`              | Two-column addresses. Each: `{ label, lines[] }`. Labels and each line accept strings or inline Element(s)                                                                                                                                                                                                                                                                                                                                                         |
| `table(cols, loopExpr, cells)` | Data table with header + loop. `cols`/`cells`: `[content, width?, align?][]` - width and align are optional. To set an align without a width write `null` (or `""`) in the width slot - `["Qty", null, "right"]` (the DSL sandbox has no `undefined`). Omit width and `table()` picks `auto` for every column, then promotes the widest column to `1fr` so it absorbs surplus (overridable by passing any explicit width). Cell widths inherit from cols by index. |
| `totals(rows, cols?)`          | Totals section. `rows`: `[label, value, bold?][]`. Labels/values accept strings or Element(s). Pass cols for grid+colspan                                                                                                                                                                                                                                                                                                                                          |
| `ftrPages(company?)`           | Footer with page numbers (and optional company name - string or Element(s))                                                                                                                                                                                                                                                                                                                                                                                        |
| `terms(heading, content)`      | Terms/notes block. `heading`/`content` accept strings or inline Element(s) - ideal for prose paragraphs with emphasis                                                                                                                                                                                                                                                                                                                                              |
| `sigBlock()`                   | Signature lines (two side-by-side)                                                                                                                                                                                                                                                                                                                                                                                                                                 |

### Fillable form fields (AcroForm)

Use these when the PDF needs to be filled in by a human or another agent
after rendering - consent forms, intake forms, surveys, KYC, gov-style
applications. The widgets are real PDF/A-2A + PDF/UA-1 form fields with
pre-baked appearance streams; they remain interactive in Adobe Reader,
Apple Preview, and any modern browser viewer, and they participate in the
tagged structure tree so screen readers can announce them.

Nothing to opt into: in-flow output is tagged by default, so the widgets
land inside the structure tree automatically. Field `name` must be unique
across the document.
Working sample lives in the makesPDF repo at
`assets/samples/forms/consent-form-dsl.js` (template) and
`assets/samples/forms/consent-form-render.pdf` (the rendered output, also
used as a fixture in the per-release veraPDF gate).

| Function         | Purpose                                                                                                                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `input(opts)`    | Fillable text field (`/Tx`). `opts`: `{ name, width, height, value?, tooltip?, maxLength?, multiline? }`. Use `multiline: true` for paragraph-sized inputs.                                                       |
| `checkbox(opts)` | Fillable checkbox (`/Btn`). `opts`: `{ name, size, checked?, tooltip?, label? }`. When `label` is provided, returns a row with the box + label text aligned to the right of it - the typical consent-form layout. |
| `select(opts)`   | Fillable dropdown (`/Ch` combo). `opts`: `{ name, width, height, options: [{ label, value }, …], value?, editable?, tooltip? }`. `value` is the initially-selected option's `value`.                              |

Always supply `tooltip` - it's the field's accessible name (`/TU`),
required for PDF/UA-1 conformance and what assistive tech announces.

```js
// Minimal fillable consent block
input({ name: "fullName", width: 400, height: 18, tooltip: "Full legal name", maxLength: 120 }),
gap(6),
select({
  name: "contactMethod", width: 200, height: 20,
  options: [
    { label: "Email",  value: "email" },
    { label: "Phone",  value: "phone" },
    { label: "Postal", value: "post"  },
  ],
  value: "email", tooltip: "How we should reach you",
}),
gap(6),
checkbox({
  name: "consentProcessing", size: 12,
  tooltip: "Consent to data processing (required)",
  label: "I consent to the processing of my personal data.",
}),
```

`value` / `checked` set the **initial** state baked into the PDF; the
viewer is free to overwrite it. To pre-fill from `data`, just thread
`{{variables}}` through `value` like any other string.

Out of scope: `/Sig` digital-signature fields, Acrobat-style JavaScript
calculations, and radio-button groups (use a `select` instead, or model
mutually-exclusive choices as a single checkbox per option).

**Rotation: whole quarter-turns only.** An `input` or `select` inside an
absolute overlay rotated by 90/180/270° is written with a matching `/MK /R`
(0° needs no key - an absent `/R` means 0, the PDF default). Acrobat
regenerates the appearance from `/Rect` + `/MK /R` on focus and again on
commit, so it keeps the field the right way up and at its own size; pdf.js
never rebuilds the pre-baked `/AP` - it sizes and rotates its HTML editing
control from `/MK /R`, with the same result. Any other angle has no `/R`
representation - `/R` must be a multiple of 90 - so those fields are
**static-only**: the rendered appearance paints correctly, but a viewer that
regenerates the appearance lays the field out upright inside its enclosing
rectangle, so typing into it turns the field and stretches it to that box.
Fractional rotations remain fine for painted content (stamps, watermarks,
badges); do not put an `input` or `select` in a fractional-rotation overlay.
Checkboxes are unaffected at every angle - they only swap their pre-baked
appearances, never regenerate one.

---

## Raw-drawing escape hatch (`vector()`)

**Use this sparingly.** For prose, tables, lists, or stacked content, reach for the semantic tags (`text`, `bullet`, `dataTable`, `table`, …) - they produce properly tagged PDF/UA output. `vector()` is for bespoke shapes the semantic tags can't express: custom badges, signature boxes, decorative separators, stamped marks, small diagrams.

`vector(opts, ...shapes)` renders declarative SVG-style shapes as native PDF vector graphics (no rasterisation). It returns an `img`-typed element with a baked-in data URI; the layout renderer routes it through the same SVG → PDF pipeline used by markdown SVG images and Mermaid diagrams.

```javascript
vector(
  { width: 120, height: 40, alt: "Approved stamp" },
  rect({
    x: 0,
    y: 0,
    w: 120,
    h: 40,
    rx: 4,
    fill: "#fee2e2",
    stroke: "#b91c1c",
    "stroke-width": 1.5,
  }),
  svgText(
    {
      x: 60,
      y: 26,
      "font-size": 14,
      "font-weight": "bold",
      fill: "#b91c1c",
      "text-anchor": "middle",
    },
    "APPROVED"
  )
);
```

### Shape commands

| Function                   | SVG equivalent                         | Common attrs                                            |
| -------------------------- | -------------------------------------- | ------------------------------------------------------- |
| `rect({x,y,w,h,...})`      | `<rect>` (`w`/`h` map to width/height) | `rx`, `ry`, `fill`, `stroke`, `stroke-width`, `opacity` |
| `circle({cx,cy,r,...})`    | `<circle>`                             | `fill`, `stroke`, `stroke-width`, `opacity`             |
| `ellipse({cx,cy,rx,ry})`   | `<ellipse>`                            | same styling attrs                                      |
| `line({x1,y1,x2,y2,...})`  | `<line>`                               | `stroke`, `stroke-width`, `stroke-dasharray`            |
| `polyline({points,...})`   | `<polyline>`                           | `points: "0,0 10,10 20,0"`                              |
| `polygon({points,...})`    | `<polygon>`                            | `points: "0,0 10,10 20,0"`                              |
| `path({d,...})`            | `<path>`                               | full SVG path grammar: `M L C S Q T A Z H V`            |
| `svgText({x,y,...}, body)` | `<text>`                               | `font-size`, `font-weight`, `fill`, `text-anchor`       |

All coordinates are points in the drawing area's own coordinate system (top-left origin, viewBox defaults to `0 0 width height`). Pass an explicit `viewBox` option to override.

### Gradients

Linear and radial gradients are supported via `defs(...)` + `linearGradient`/`radialGradient` + `stop`, referenced from `fill` or `stroke` using `url(#id)`:

```javascript
vector(
  { width: 200, height: 60, alt: "Gradient banner" },
  defs(
    linearGradient(
      { id: "bg", x1: 0, y1: 0, x2: 1, y2: 0 },
      stop({ offset: 0, "stop-color": "#0ea5e9" }),
      stop({ offset: 1, "stop-color": "#6366f1" })
    )
  ),
  rect({ x: 0, y: 0, w: 200, h: 60, fill: "url(#bg)" })
);
```

- `gradientUnits` defaults to `objectBoundingBox` (coords are 0–1 fractions of the shape's bbox); pass `gradientUnits: "userSpaceOnUse"` for absolute coords.
- `gradientTransform` is supported and composes with the shape's CTM.
- `spreadMethod: "pad"` only - `reflect` / `repeat` render as `pad` with a warning.
- Per-stop `stop-opacity` below 1 is not honoured yet (stops render opaque).

### What it can't do

- `spreadMethod: reflect` / `repeat` (tiled pattern support TBD).
- No filters, masks, or `<foreignObject>` body content (fallback text only).
- No interactive elements or scripting.

### Acceptance checklist

- Always pass `alt` on `vector()` - tagged PDF emits `/Figure` with that `/Alt`. Omitting it produces an empty string alt, which is valid only for purely decorative marks.
- Stick to explicit numeric coordinates; `{{variable}}` substitution does not run inside `vector()` arguments (they execute during DSL evaluation, before template substitution).

---

## Barcodes (`barcode()`)

`barcode(value, options)` renders a Code 39 or Code 128 barcode as native PDF vector graphics - no font, no rasterisation, scannable at any zoom. Returns an `img`-typed element backed by a `barcode:` URL that the renderer expands at output time, so the value can be a `{{template}}` placeholder that resolves per render.

```js
barcode("{{trackingNumber}}", {
  format: "code128", // "code128" (default) or "code39"
  width: 240, // total image width in pt (required-ish, default 200)
  height: 56, // bar height in pt (default 50)
  "show-text": true, // human-readable line below bars (default false)
  "quiet-zone": 10, // module-widths of empty space on each side (default 10)
  "text-font-size": 8, // pt (default 8)
  alt: "Tracking {{trackingNumber}}",
});
```

**Pick a format:**

- `code128` - denser, supports full ASCII 32–127. Default. Use for shipping labels, asset tracking, generic identifiers.
- `code39` - older, ubiquitous in legacy systems. Accepts uppercase A–Z, digits, space, and `- . $ / + %` only. No checksum.

**Sizing for scannability:** module width is derived as `(width − 2·quietZone·moduleWidth) / totalModules`. Aim for a module width ≥ 0.5pt (≈ 0.18mm) so consumer scanners and phone cameras can read the bars. Wider is more reliable; narrower saves space at the cost of scan robustness. The default `quiet-zone: 10` modules of empty space on each side is required by the Code 128 spec - don't lower it without a reason.

**Dynamic values:** the value field accepts `{{template}}` placeholders and resolves at render time. The literal characters `&` and `=` will corrupt the barcode URL (used internally), so values must not contain those - realistic barcode payloads (tracking numbers, SKUs, order IDs) never do.

**Accessibility:** always pass `alt`. The renderer emits a `/Figure` with that `/Alt` for tagged PDF / PDF-UA compliance. If you omit it, the encoded value is used as fallback alt text - fine for human-readable identifiers, less helpful for opaque codes.

---

## QR Codes (`qr()`)

`qr(value, options)` renders a QR code as native PDF vector graphics - no font, no rasterisation, scannable at any zoom. Returns an `img`-typed element backed by a `qr:` URL that the renderer expands at output time, so the value can be a `{{template}}` placeholder that resolves per render. The encoder auto-selects the smallest QR version (21×21 up to 177×177 modules) and the lowest-penalty mask, and picks the most efficient encoding mode (numeric, alphanumeric, or byte/UTF-8) for the payload.

```js
qr("https://pay.example.com/inv/{{invoice.number}}", {
  ecc: "M", // "L" | "M" (default) | "Q" | "H"
  size: 120, // total width/height in pt (square; default 120)
  "quiet-zone": 4, // module-widths of empty space on each side (default 4, spec minimum)
  alt: "Scan to pay invoice {{invoice.number}}",
});
```

**Pick an error-correction level:** higher levels recover more damage at the cost of a larger symbol for the same payload.

- `L` ≈ 7% recovery - densest, smallest. Use for clean-print URLs on screen or pristine paper.
- `M` ≈ 15% recovery - default, the everyday choice.
- `Q` ≈ 25% recovery - receipt paper, dim lighting, expected smudging.
- `H` ≈ 30% recovery - thermal labels, scratched surfaces, anywhere reliability matters more than density.

**Sizing for scannability:** module width is derived as `size / (modules + 2·quietZone)`. Aim for a module width ≥ 1pt (≈ 0.35mm) so phone cameras can resolve modules at a reasonable distance. A 96–120pt box covers most URL-length payloads at ecc M; bump to 150pt+ for long payloads or H-level ecc. The default `quiet-zone: 4` modules is the spec minimum - don't lower it.

**Dynamic values:** the value accepts `{{template}}` placeholders and resolves at render time. The literal characters `&` and `=` will corrupt the QR URL (used internally), so percent-encode them before substitution if your payload is a URL with a query string (most "scan to pay" / tracking deep links don't have query strings, so this rarely bites).

**Accessibility:** always pass `alt`. The renderer emits a `/Figure` with that `/Alt` for tagged PDF / PDF-UA compliance. If you omit it, the encoded value is used as fallback alt text - fine for short URLs, less helpful for opaque payloads.

---

## Charts (`chart()`)

`chart(options)` draws a bar, line, pie or scatter chart from rows of data as native PDF vector graphics, tagged as a `/Figure`. Pass `data` as a `"{{path}}"` reference so the chart is drawn from each render's data; an inline array of rows also works.

```js
chart({
  type: "bar", // "bar" | "line" | "pie" | "scatter"
  data: "{{monthly}}", // array of row objects, or a {{path}} to one
  x: "month", // row field for the category / slice label
  y: [
    { key: "revenue", label: "Revenue" },
    { key: "cost", label: "Cost", color: "#e15759" },
  ], // or a single field name: y: "revenue"
  width: 480, // points, required
  height: 220, // points, required
  title: "Revenue vs cost",
  "x-title": "Month",
  "y-title": "USD",
});
// sampleData: { monthly: [{ month: "Jan", revenue: 50000, cost: 30000 }, ...] }
```

For a scatter plot, `x` names a **numeric** row field and both axes become value axes; `x-min` / `x-max` bound the x axis (scatter only):

```js
chart({
  type: "scatter",
  data: "{{samples}}",
  x: "load", // numeric x field
  y: [{ key: "ms", label: "Response time" }],
  width: 480,
  height: 220,
  "x-title": "Load",
  "y-title": "Response time (ms)",
  "x-min": 0,
  "x-max": 100,
});
// sampleData: { samples: [{ load: 12, ms: 210 }, { load: 40, ms: 380 }, ...] }
```

| Option               | Default                                 | Notes                                                                                                    |
| -------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `type`               | required                                | `bar` (grouped, or stacked with `stacked: true`), `line`, `pie`, or `scatter`                            |
| `data`               | required                                | Rows are objects; `x` and `y` name their fields                                                          |
| `x`, `y`             | required                                | `y`: field name, or array of names / `{ key, label?, color?, type?, axis? }`; for scatter `x` is numeric |
| `width`, `height`    | required                                | Points. The chart is drawn to exactly this box                                                           |
| `title`              | none                                    | Bold, centred above the plot                                                                             |
| `x-title`, `y-title` | none                                    | Axis titles (bar/line/scatter)                                                                           |
| `y-min`, `y-max`     | from data                               | Bars always include 0; lines and scatter fit the data                                                    |
| `y2-title`           | none                                    | Right-axis title; requires a series with `axis: "right"`                                                 |
| `y2-min`, `y2-max`   | from data                               | Right-axis bounds; requires a series with `axis: "right"`                                                |
| `x-min`, `x-max`     | from data                               | Scatter only; a bound that leaves no room for the data is ignored, with a warning                        |
| `stacked`            | `false`                                 | Bar only: stack the series in each category                                                              |
| `horizontal`         | `false`                                 | Bar only: draw bars left-to-right, categories down the left                                              |
| `legend`             | pie, or bar/line/scatter with 2+ series | `false` hides it                                                                                         |
| `colors`             | Tableau 10 palette                      | Cycled per series (bar/line/scatter) or per slice (pie)                                                  |
| `font-size`          | `8`                                     | Axis labels and legend; the title is 1.25x                                                               |
| `font-family`        | `"Inter"`                               | `"Inter"` or `"Noto Sans"`                                                                               |
| `alt`                | generated                               | See accessibility below                                                                                  |

**Palettes.** `colors` is an array of colour strings; it may also be a whole-value `"{{path}}"` binding to an array in the data, so one template can take its palette from each render instead of carrying an inline array.

**Values.** Numbers, or numeric strings such as `"$1,200.50"`, `"45%"` or `"(300)"` (a negative). A missing or non-numeric value, including text that only contains digits (`"Q1 2024"`), leaves a gap (a missing bar, a break in the line, a skipped scatter point). Pie charts use the first `y` field only and leave out zero and negative values; they read best with 8 slices or fewer, since the palette repeats after 10. Scatter charts plot a point per row where both `x` and `y` parse as numbers; a row missing either is skipped with a warning. Up to 500 rows and 20 `y` fields are plotted.

**Stacked bars.** On a bar chart, `stacked: true` stacks the series within each category instead of grouping them, with the first `y` series at the bottom. Positive values stack upward from zero and negative values downward, and the value axis fits the stacked totals rather than the individual series. A missing or non-numeric value contributes nothing to its stack, so the segments above it sit directly on the last drawn one (unlike a grouped bar, which leaves a gap). `stacked` is bar-only: `line` and `pie` reject it. The generated alt text adds each category's total.

```js
chart({
  type: "bar",
  data: "{{revenue}}",
  x: "month",
  y: [
    { key: "widgets", label: "Widgets" },
    { key: "gadgets", label: "Gadgets" },
  ],
  stacked: true,
  width: 480,
  height: 220,
});
```

**Horizontal bars.** `horizontal: true` turns a bar chart on its side: categories run down the left axis in data order (first row at the top) and values run left-to-right from the zero baseline along the bottom axis. Use it for ranked lists and long category names, which vertical bars have to thin or truncate. Category labels are right-aligned against the axis, truncated when they need more than 35% of the chart width. The option names keep their meaning rather than their position: `x-title` still labels the category axis (drawn down the left side), `y-title` still labels the value axis (under the numbers), and `y-min` / `y-max` still bound the value axis. Combines with `stacked: true` for horizontal stacked bars; too many categories to keep bars at least 2pt thick - or to give every label a line of its own - draws the "Chart too small" placeholder with a warning. The horizontal renderer draws bars only, so a per-series `type` or `axis` (a combo or a right-hand axis) is rejected on a horizontal chart.

```js
chart({
  type: "bar",
  data: "{{spend}}",
  x: "department",
  y: "amount",
  horizontal: true,
  width: 480,
  height: 220,
});
```

**Mixed bars and lines (combo).** A `y` series can override the chart's `type` and pick an axis: `{ key: "margin", type: "line", axis: "right" }` draws a line on a right-hand axis while the other series stay bars on the left. Bar series always draw first (grouped, or stacked when `stacked: true`), then line series on top. The right axis appears only when a series uses it; its own nice ticks are computed from those series' values, `y2-title` / `y2-min` / `y2-max` title and bound it (all three are rejected when no series sets `axis: "right"`), and bar series on it include 0 like the left axis. Only the left axis draws gridlines. The legend and generated alt text mark right-axis series with " (right axis)". The usual combo is revenue bars with a margin-percent line:

```js
chart({
  type: "bar",
  data: "{{monthly}}",
  x: "month",
  y: [
    { key: "revenue", label: "Revenue" },
    { key: "margin", label: "Margin %", type: "line", axis: "right" },
  ],
  "y2-title": "Margin %",
  "y2-min": 0,
  "y2-max": 40,
  width: 480,
  height: 220,
});
// sampleData: { monthly: [{ month: "Jan", revenue: 50000, margin: 32 }, ...] }
```

**Bad data does not fail the render.** If `data` does not resolve to an array (a typo in the `{{path}}`, a missing key), the chart draws "No data" and `/preview` returns an `invalid-chart-data` template warning naming the chart. Check `templateWarnings` after a preview.

**Accessibility.** When `alt` is omitted, the `/Alt` is generated from the data: the chart type, title, series names and every plotted value (e.g. `Bar chart: Revenue. Jan: 5,000; Feb: 6,200.`), capped at 60 categories. Scatter plots list `(x, y)` pairs per series, capped at 60 points per series (e.g. `Scatter plot: Load vs time. Response time: (12, 210); (40, 380).`). Pass `alt` only when a summary serves the reader better than the full value list. `alt` accepts `{{template}}` placeholders.

**Sizing.** Charts do not scale to their container. Give `width` a value that fits the column (e.g. about 230pt for half of an A4 page with default margins). Everything is drawn inside the `width` x `height` box: category labels are thinned to every n-th label when they would collide, long labels are truncated, a legend that does not fit ends in "+N more", and a box too small for any plot draws "Chart too small" with a warning.

**Loops.** `chart()` works inside `each()`; `"{{item.series}}"` binds per iteration.

**Not supported:** per-point labels. For those, draw with `vector()`, or use a Mermaid `xychart-beta` block in Markdown.

---

## Grid + Colspan (Table-Aligned Totals)

When a `table()` and `totals()` share the same `cols`, totals rows automatically align with the data table columns using grid+colspan. Here's how it works under the hood:

### How `table()` sets up the grid

`table(cols, loopExpr, cells)` extracts a grid array from `cols` and sets `attr.grid` on every row:

```javascript
const cols = [
  ["Description", "1fr"],
  ["Qty", "auto", "center"],
  ["Price", "auto", "right"],
  ["Amount", "auto", "right"],
];
// → grid = ["1fr", "auto", "auto", "auto"]
// Each header and data row gets attr.grid = ["1fr", "auto", "auto", "auto"]
```

### How `totals()` aligns with the grid

`totals(rows, cols?)` passes the grid to each `totRow()`. With a grid, the totals row has just two cells: a label that spans every column except the last, and the value cell in the last column.

```javascript
totals(
  [
    ["Subtotal", "$500"],
    ["Total", "$600", true],
  ],
  cols
);
// Each totals row becomes:
//   attr.grid    = ["1fr", "auto", "auto", "auto"] ← same grid as the table
//   attr.grid-id = "gid-…"                          ← matches the table's id
//   child 0: label → colspan: 3  (right-aligned, spans Description + Qty + Price)
//   child 1: value → colspan: 1  (right-aligned, Amount column - auto-sized via grid-id)
```

Two things make the value column align with the table's Amount column:

1. **Same `attr.grid`.** Both rows declare the same column tokens, so a fixed/percent token in the last slot resolves identically.
2. **Same `attr.grid-id`.** A deterministic id derived from the `cols` array. The engine groups every row sharing it and resolves their `auto`/`fr` columns _together_, so the value column lines up even when it's `"auto"` (e.g. a Balance column sized to its data).

`table()` and `totals(rows, cols)` set `grid-id` for you. You only need to think about it when hand-writing rows that should join an existing table's group - set `attr["grid-id"]` to the same string the builders generated, or stamp your own consistent id across all rows of the table.

### Manual grid+colspan

For custom layouts beyond `table()`/`totals()`, you can use grid+colspan directly:

```javascript
// A row where the first cell spans 2 of 4 grid columns
r(
  { grid: ["25%", "25%", "25%", "25%"] },
  col({ colspan: 2 }, s("Wide cell")), // spans 50%
  col({ colspan: 1 }, s("Normal cell")), // spans 25%
  col({ colspan: 1 }, s("Normal cell")) // spans 25%
);
```

**Rules:**

- `grid` is set on `r()` (the row) as an array of width strings
- `colspan` is set on `col()` children (default 1)
- Children don't need explicit `width` - the grid determines their width
- The sum of all colspan values should equal the number of grid entries

### Row spans

`rowspan` makes a cell occupy several table rows. It is set on the cell, like `colspan`, and works across a run of consecutive sibling `r({ grid })` rows that share the same `attr.grid` - the grid is required, because the covered rows have no other way to know which columns the span owns. The covered rows simply omit that column's cell. `table()` emits exactly this run, but its cells have no `rowspan` slot, so write the rows by hand when you need a span.

```javascript
// A 3-column, 3-row table whose first column is one cell spanning all rows.
// The first row's cell carries rowspan: 3; rows 2 and 3 start one column in.
col(
  { class: "table" },
  r(
    { grid: ["30%", "40%", "30%"] },
    col({ rowspan: 3, class: "table-cell" }, s("Group")),
    col({ class: "table-cell" }, s("A")),
    col({ class: "table-cell" }, s("1"))
  ),
  r(
    { grid: ["30%", "40%", "30%"] },
    col({ class: "table-cell" }, s("B")),
    col({ class: "table-cell" }, s("2"))
  ),
  r(
    { grid: ["30%", "40%", "30%"] },
    col({ class: "table-cell" }, s("C")),
    col({ class: "table-cell" }, s("3"))
  )
);
```

- The covered rows grow when the spanning cell's content needs the room, and the cell's background/border covers every row it spans.
- Rows tied together by a span stay on the same page; if the group is taller than a page it is placed whole and allowed to overflow (the render never fails).
- `rowspan` clamps to the rows that exist. The catalog validator reports a span that runs past the last row of its run as an error (`rowspan-out-of-range`), an unusable value as `rowspan-invalid`, and a span on a row that is not part of a table run as a warning.
- In the tagged PDF the origin cell carries `/RowSpan n` (and `/ColSpan n` when it also uses `colspan`).

**Grid token forms:** numbers / `"<n>pt"` (fixed points), `"<n>%"` (percent of row), `"auto"` (sizes to the widest content in that column), `"auto-stretch"` (like `auto`, but the widest such column in the row claims any surplus space - what `table()` writes for omitted widths), and `"<n>fr"` (shares the remaining surplus proportionally - `"1fr"` and `"2fr"` split 1:2). Mix freely: `["120pt", "auto", "1fr"]` pins the first column, sizes the second to its content, and lets the third take whatever's left.

> **Rule for line-item tables: omit widths and let `table()` pick `auto` for every column, with the widest column auto-promoted to absorb surplus.** To align a column without sizing it, pass `null` (or `""`) in the width slot: `["Qty", null, "right"]`. The same applies to the matching cell and to `totals(rows, cols)`. Equivalently, write `["1fr", "auto", "auto", "auto"]` by hand. Never use `"%"` widths on Qty / Unit Price / Rate / Amount / SKU / Date.
>
> The canonical 4-column invoice, Description + three numeric columns, can be written as `[["Description"], ["Qty", null, "right"], ["Unit Price", null, "right"], ["Amount", null, "right"]]`. Same pattern for receipts, quotes, statements, time-tracking tables, anything with a description + numbers shape. Write `null` for an omitted width, never `undefined` - the DSL sandbox has no `undefined` binding, so naming it fails the script.

Why this matters: sizing a numeric column with a fixed percent (e.g. `"10%"` for Unit Price, `"15%"` for Total) is the most common authoring trap. If any data row's value is wider than the slot, the cell wraps onto two lines with the visible text sitting at the bottom of the row, breaking the column's vertical alignment with its neighbours. The grid coordinator resolves `auto`/`fr`/`auto-stretch` widths consistently across the header, every data row, and the totals strip, so there is no upside to defensive percentages and a real downside when data outgrows them. Percents belong in two-up summary blocks (`["55%", "45%"]`) and other true layout splits - not in line-item tables.

---

## Template Variables

- **Simple:** `"{{fieldName}}"` - resolves from data
- **Nested:** `"{{customer.name}}"` - dot notation
- **Loop:** `each("item in items", ...)` - iterates arrays
- **Loop context:** `{{@index}}` (0-based), `{{@first}}`, `{{@last}}`. Negate
  with `!@first` / `!@last` (works inside `when("…")` expressions too).
- **Conditional:** `when("discount > 0", ...)`
- **Expressions:** `"{{qty * price}}"`, `"{{status == 'paid' ? 'Yes' : 'No'}}"`

### Template Filters

Pipe a value through a filter to format it using the `|` syntax inside `{{…}}`:

| Filter                             | Input  | Output       | Notes                                                                                     |
| ---------------------------------- | ------ | ------------ | ----------------------------------------------------------------------------------------- |
| `currency`                         | number | `$1,234.50`  | Defaults to USD. Set a doc-wide default with `doc({ currency: "AUD" }, …)`.               |
| `currency:<ISO code>`              | number | `A$1,234.50` | Per-call override. Accepts any ISO 4217 code (AUD, GBP, EUR, JPY, NZD, CAD, CHF, INR, …). |
| `currency:<ISO code>:<locale tag>` | number | `1.234,50 €` | Optional locale override (e.g. `de-DE`, `fr-FR`). Default locale is `en-US`.              |
| `number`                           | number | `1,234`      | Intl.NumberFormat en-US, thousands separator.                                             |

Examples:

- `"{{amount | currency}}"` → `"$1,234.50"` (USD default)
- `"{{amount | currency:AUD}}"` → `"A$1,234.50"` (AUD with `A$` disambiguation)
- `"{{amount | currency:GBP}}"` → `"£1,234.50"`
- `"{{amount | currency:EUR}}"` → `"€1,234.50"`
- `"{{amount | currency:JPY}}"` → `"¥1,234"` (JPY has no fraction digits)
- `"{{amount | currency:EUR:de-DE}}"` → `"1.234,50 €"` (German locale)
- `"Total: {{total | currency}}"` → `"Total: $15,114.00"`
- `"{{item.qty | number}}"` → `"1,234"`
- `"{{amount | number | currency}}"` → `"$1,234.50"` (filters chain, applied left to right)

**Doc-wide default.** Pass `currency` in the `doc({ … })` options to set the
default for bare `{{ x | currency }}` calls - useful for whole-document
locales (e.g. an Australian invoice). Per-call overrides still win.

```js
doc(
  { size: "A4", currency: "AUD" },
  page(
    s("Total: {{total | currency}}"), // → "Total: A$1,234.50"
    s("USD equivalent: {{usd | currency:USD}}") // → "USD equivalent: $800.00"
  )
);
```

Unknown ISO codes (`currency:XYZ`) emit an `unknown-currency-code` warning
and fall back to USD.

**Method calls are not supported.** Expressions like `{{amount.toFixed(2)}}`
evaluate to `undefined` and render as the literal string `undefined`. Use
`| currency` / `| number` instead, or pre-format the value in the data
payload.

**Dates are auto-formatted.** ISO date strings (`"2026-04-10"`) in fields
with date-like names (`date`, `dueDate`, `issued`, `expires`, etc.) are
automatically formatted to human-readable English (`"10 April 2026"`) before
rendering. `YYYY-MM` becomes `"April 2026"`. Non-ISO strings pass through
unchanged. You do not need to pre-format dates - send ISO strings and the
engine handles it.

## Style Properties

> ⚠️ **Style property names are kebab-case, not camelCase.** Even though the
> DSL is JavaScript-like, style property names follow CSS conventions:
> `"font-size"`, `"font-weight"`, `"line-height"`, `"background-color"`,
> `"border-color"`, `"border-radius"`, `"text-decoration"`. Using camelCase
> (`fontSize`, `fontWeight`, `backgroundColor`) produces
> `unknown-style-property` warnings and the styles **will not apply** - the
> element renders with the default instead. Always quote kebab-case keys:
> `{ "font-size": 12 }`, not `{ fontSize: 12 }`. There is no `style:`
> wrapper key - write `col({ "font-size": 12 }, ...)`, never nest the
> properties under a `style` key; the wrapper form is ignored
> and the validator reports `unknown-style-property "style"`.

Available in inline style objects (e.g. `col({ "font-size": 12, width: "50%" }, ...)` - kebab-case, not `fontSize`):

<!-- catalog:style-properties-table:start -->

| Property             | Values                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| `font-family`        | `"Inter"`, `"NotoSans"`, `"Cousine"` - default: "Inter"; inherits                                 |
| `font-size`          | number (pt), 4-72 - typical: 8-20. Body: 10. Headings: 14-20. Captions: 8.; default: 10; inherits |
| `font-weight`        | `"normal"`, `"semibold"`, `"bold"` - default: "normal"; inherits                                  |
| `font-style`         | `"normal"`, `"italic"` - default: "normal"; inherits                                              |
| `color`              | hex string - inherits                                                                             |
| `line-height`        | number, 0.5-3 - typical: 1.0-1.6                                                                  |
| `letter-spacing`     | number (pt) - typical: 0-3. Small-caps labels: 1-2.; default: 0; inherits                         |
| `text-transform`     | `"none"`, `"uppercase"`, `"lowercase"`, `"capitalize"` - default: "none"; inherits                |
| `text-decoration`    | `"underline"`                                                                                     |
| `width`              | number (pts), `"50%"`, or `"stretch"`                                                             |
| `max-width`          | number (pts), `"50%"`, or `"stretch"`                                                             |
| `height`             | number (pts), `"50%"`, or `"stretch"`                                                             |
| `margin`             | `[t, r, b, l]` or single number - typical: 0-30. Section spacing: 5-10.                           |
| `padding`            | `[t, r, b, l]` or single number - typical: 0-20                                                   |
| `align`              | `"left"`, `"center"`, `"right"` - inherits                                                        |
| `valign`             | `"top"`, `"center"`, `"bottom"`                                                                   |
| `background-color`   | hex string                                                                                        |
| `border`             | `[t, r, b, l]` or single number                                                                   |
| `border-top`         | number (pt)                                                                                       |
| `border-right`       | number (pt)                                                                                       |
| `border-bottom`      | number (pt)                                                                                       |
| `border-left`        | number (pt)                                                                                       |
| `border-color`       | hex string                                                                                        |
| `border-radius`      | number (pt)                                                                                       |
| `column-span`        | `"all"`                                                                                           |
| `orphans`            | number - typical: 1-3; default: 1                                                                 |
| `widows`             | number - typical: 1-3; default: 1                                                                 |
| `min-presence-ahead` | number (pt) - typical: 30-80. Headings: 40-60.; default: 0                                        |
| `break-before`       | `"page"`                                                                                          |
| `opacity`            | number, 0-1                                                                                       |
| `overflow`           | `"visible"`, `"hidden"` - default: "visible"                                                      |
| `position`           | `"relative"`, `"absolute"` - default: "relative"                                                  |
| `top`                | number (pt)                                                                                       |
| `left`               | number (pt)                                                                                       |
| `right`              | number (pt)                                                                                       |
| `bottom`             | number (pt)                                                                                       |
| `z-index`            | number - default: 0                                                                               |
| `transform`          | { rotate?: number (degrees), translate?: [x, y] } - applied around the element centre             |

<!-- catalog:style-properties-table:end -->

> **No directional variants.** Only the properties in the table above
> exist. There is no `margin-top` / `margin-right` / `margin-bottom` /
> `margin-left`, and no `padding-top` / `padding-right` / `padding-bottom`
> / `padding-left`. Per-side spacing is the box form:
> `margin: [top, right, bottom, left]` / `padding: [t, r, b, l]` (or a
> single number for all four sides). There is also no `gap` style
> property - vertical spacing between elements is the `gap(height?)`
> function.

Units are points (1pt = 1/72 inch). A4 = 595 x 842pt.

Custom styles can extend the standard kit via `doc({ styles: { ".custom": { "font-size": 11 } } }, ...)`.

---

## Document Recipes

> **Per-doc-type assembly skeletons live in
> [`/skills/pdf-recipes.md`](https://makespdf.com/skills/pdf-recipes.md).**
> Fetch that file when you need to author a specific document type -
> Invoice, Receipt, Quote, Statement, Letter, or CV. The recipes are
> self-contained and use only DSL covered in this main skill. Below: a
> short stub kept inline for the most common case (Invoice) so a quick
> `head -N` of this file shows _something_ recognisable; everything else
> is in the companion.

### Invoice (quick reference)

The Invoice recipe is the canonical example. Full version with field
names, totals shape, and footer in the recipes companion.

```
minHdr("Invoice", "{{company.name}}")
lvGrid([["Invoice #:", "{{number}}"], ["Date:", "{{date}}"], ["Due:", "{{dueDate}}"]])
addrs({ label: "From", lines: [...] }, { label: "Bill to", lines: [...] })
const cols = [["Description", "1fr"], ["Qty", "auto", "center"], ["Price", "auto", "right"], ["Amount", "auto", "right"]];
table(cols, "item in items", [cells...])
totals([["Subtotal", "..."], ["Tax", "..."], ["Total", "...", true]], cols)
ftrPages("{{company.name}}")
```

For receipts, quotes, statements, letters, and CVs:
fetch `/skills/pdf-recipes.md`.

### Common table column distributions

For line-item tables (description + numeric columns), default to one stretch + auto everywhere else:

- 3-col: `["1fr", "auto", "auto"]`
- 4-col: `["1fr", "auto", "auto", "auto"]` ← canonical invoice grid
- 5-col: `["1fr", "auto", "auto", "auto", "auto"]`

Percent grids (`["50%", "25%", "25%"]`) are only appropriate when every column is a layout panel rather than a data column - e.g. a two-up address block, a three-up KPI strip. The static checks treat `"%"` widths on numeric headers (Qty, Price, Amount, …) as errors, and a stretch header (Description, Item, …) without a `1fr`/`auto` companion as a warning.

### Dense tables (6+ columns)

A4 portrait has ~535pt of usable row width. With 6+ columns at the default
body size (9–10pt), cells start wrapping mid-word and headers look cramped.
Options, in order of preference:

1. **Drop the table font size to 8pt** via a custom class:
   `doc({ styles: { ".t-dense": { "font-size": 8 } } }, ...)`, then put it on
   the cell content with `[s(".t-dense", "{{item.qty}}"), "auto"]`, or pass
   `{ "font-size": 8 }` inline. Don't extend `.table-cell` or `.table-header`
   here: the cell already has those styles, so the padding and border would
   apply twice.
2. **Switch to landscape** - `doc({ size: "A4", ... })` has no landscape
   flag; use `size: "A3"` portrait (~760pt) or reduce page `padding` to 20
   to reclaim ~20pt per side.
3. **Merge or drop columns** - e.g. combine "Unit Price" and "Unit" into a
   single cell ("$750.00 / PCS"); move HS Code to a secondary row below
   the description via `text(bold("HS "), muted("950630"))`.

When you do use percent widths (layout panels, not line-item tables), the `cols` array sum should be exactly `100%`. Mis-summed grids render but
leave gaps or overflow - the validator flags this as `grid-sum-mismatch`. Grids built from `auto` / `1fr` don't need to sum to anything.
Dense tables on narrow portrait pages are flagged as `dense-table-hint`,
and obviously-too-long text in a constrained cell as `likely-wrap`. The
wrap check is heuristic (estimates glyph width as ~0.5 × em) - bold /
condensed / non-Latin text may over- or under-trigger, so treat it as a
pointer, not a verdict.

### Headers with long company names

`minHdr(title, company)` puts the title left (60%) and the company right
(40%, 16pt bold). Long company names (e.g. "SurfPro Manufacturing Inc.")
will wrap inside the 40% column and push the header taller than intended.
Two fixes:

- **Stack title above company:** skip `minHdr()` and write the two lines
  as separate rows - `r(col(s({ class: "heading" }, "COMMERCIAL INVOICE")))`
  then `r(col({ align: "right" }, s({ "font-size": 14, "font-weight": "bold" }, "{{company.name}}")))`.
- **Shrink the company type ramp:** pass an inline Element instead of a
  string - `minHdr("INVOICE", s({ "font-size": 12, "font-weight": "bold" }, "{{company.name}}"))`.

### Bookmarks (document outline)

Any element (page, column, row, text, span, img) accepts a `bookmark`
attr - either a plain title string or `{ title, expanded? }`. Bookmarks
become entries in the viewer's "Bookmarks" panel, and nesting is inferred
from the element tree: a bookmark on a child becomes a child of the
bookmark on its nearest bookmark-bearing ancestor.

```js
doc(
  { size: "A4" },
  page({ bookmark: "Cover" }, col(s({ class: "heading" }, "Annual Report"))),
  page(
    { bookmark: { title: "Financials", expanded: true } },
    col({ bookmark: "Income statement" } /* ... */),
    col({ bookmark: "Balance sheet" } /* ... */)
  )
);
```

Adding even one bookmark sets `/PageMode /UseOutlines` on the catalog so
Acrobat and Preview open the outline panel by default. Keep titles
terse - viewers truncate long labels.

### Internal `#anchor` links

Any element accepts an `id` attr that becomes an internal destination.
Pass `#id` as the href to `link()` to jump to it - useful for
tables-of-contents, "see Appendix A" cross-references, and
footnote-style back-links.

```js
doc(
  { size: "A4" },
  page(col(s({ class: "heading" }, "Contents")), col(link("#summary", "Jump to summary"))),
  page(col({ id: "summary" }, s({ class: "heading" }, "Summary")), col(s("…body copy…")))
);
```

External URLs (`link("https://…", "…")`) keep working exactly as before - only
hrefs starting with `#` resolve to internal destinations. Unknown ids fall
through as external URIs so broken references are visible, not silent.

Link targets are limited to `http`, `https` and `mailto` (plus internal
`#anchor` links). A link with any other scheme (`javascript:`, `file:`,
`data:`, a relative path) is drawn as plain text with no clickable
annotation, and the render reports a `link-scheme-blocked` warning. The
validate endpoints report the same rule before you render.

### Stamps & watermarks (absolute positioning)

`position: "absolute"` lifts an element out of flow and places it in page
coordinates via `top` / `left` / `right` / `bottom`. Use for stamps, seals,
badges, and watermarks. Absolute elements don't inflate parent heights and
don't push siblings around.

Supported style keys: `position`, `top`, `left`, `right`, `bottom`, `width`,
`z-index` (paint order - higher paints on top), `opacity` (0–1),
`transform: { rotate: deg, translate: [dx, dy] }` (rotation pivots around
the element centre), `page-repeat: true` (clone onto every page for
watermarks).

`translate` is applied in the element's own frame **before** the rotation -
CSS transform-list order, `transform: rotate(θ) translate(dx, dy)` - so the
offset is carried around by the rotation: `{ rotate: 30, translate: [40, 60] }`
shifts the stamp by the rotated vector (about `+4.6, +72`), not by
`+40, +60`. Use `top` / `left` when you want a plain page-space offset.

Absolutes must live inside a `<page>` ancestor (or at doc-root for
`page-repeat` watermarks). They are rendered as PDF `/Artifact` content so
they don't pollute the tagged-PDF structure tree.

```js
// Diagonal PAID stamp on the first page, top-right corner
text(
  {
    position: "absolute",
    top: 80,
    right: 40,
    width: 160,
    opacity: 0.35,
    transform: { rotate: -18 },
    "font-size": 36,
    "font-weight": "bold",
    color: "#b00020",
    border: 3,
    "border-color": "#b00020",
    padding: [6, 12],
    align: "center",
  },
  s("PAID")
);

// Full-page DRAFT watermark repeated on every page
text(
  {
    position: "absolute",
    top: 360,
    left: 100,
    width: 400,
    opacity: 0.12,
    transform: { rotate: -30 },
    "font-size": 120,
    "font-weight": "bold",
    color: "#000000",
    align: "center",
    "page-repeat": true,
  },
  s("DRAFT")
);
```

Not supported in V1: percentage coordinates, `transform-origin`, `scale` /
`skew`. Use explicit `width` when you need the stamp to be narrower than the
page.

### Footer vertical space

`ftrPages()` renders a single row with a top border and 5pt top/bottom
padding. The blank strip below it is the page's bottom padding (default
30pt). If the footer feels airy, set `doc({ padding: 20 }, ...)` - that
trims 10pt from all four edges without affecting the footer bar itself.

### Page breaks

`pageBreak()` starts the rest of the document on a fresh page. Use it when a
document has natural page groups - one section per customer, per model, per
month - and each group should begin at the top of a page:

```js
doc(
  {},
  col(s("Summary")),
  each("m in models", pageBreak(), col(s({ class: "heading" }, "{{m.name}}"), s("{{m.body}}")))
);
```

It never adds a blank page: if the following content is already the first thing
on a page, the break has nothing to do and is skipped. Place `pageBreak()` as a
direct child of the page or of a column at any depth - the enclosing columns
split at that point, so their background and border continue onto the next
page. Inside a row or a table cell it does nothing, and inside a multi-column
`flow()` it is ignored too - a flow fills column 1, then column 2, then the
next page, so a break there would only split a column.

The same behaviour is available as a style on any element:
`{ "break-before": "page" }`. `pageBreak()` is the shorthand - an empty,
zero-height column that carries it.

---

## Design Principles

<!-- catalog:design-principles:start -->

- **Visual hierarchy:** Title (18-24pt bold) > Section headings (12pt bold) > Body (10pt) > Captions (8pt gray)
- **Color palette:** Maximum 2-3 colors. Dark accent (e.g. #1e3a5f) + white + one highlight.
- **Whitespace:** 30-40pt page padding. 5-10pt between major sections. 1-2pt between related items (address lines, label-value rows).
- **Alignment:** Right-align all numbers and monetary values. Left-align all text. When the original shows a company/sender address in the top-right, right-align that entire block by putting "align": "right" on the PARENT COLUMN (not on spans or classes). Right-alignment must always be set on the column container -- it is inherited by children.
- **Vertical space budget:** A4 = 842pt. After page padding (30pt x 2) and footer (~25pt), you have ~757pt of usable content height. BEFORE finalizing, estimate total height: count sections, multiply by average height (~60-80pt for text sections, ~25pt per table row), add all inter-section margins. If the estimate exceeds 757pt, reduce section margins to 5-8pt and use smaller font sizes (body 9pt, table cells 8pt).
- **Page efficiency:** A single-page original must render as a single page, so default to tight spacing: 5-8pt inter-section margins for documents with 7+ top-level sections, 5-10pt otherwise.
- **Logos:** Reference an uploaded asset via `img({ src: "asset:<id>", alt: "<company> logo", width: 120, height: 48 })`. The object form also accepts `{ src, alt }` without dimensions when the asset size is unknown; `alt` is the accessible description. Users upload logos / signatures / stamps once at `/settings/assets` and reference them by stable opaque id. SVG and PNG/JPEG all work; bytes are owner-scoped (someone else's `asset:<id>` resolves to a placeholder). Set explicit `width` (80–120pt for invoice headers) so the image scales predictably. If no asset is available, fall back to a text placeholder at 14–16pt max - the logo is a small brand mark, not a giant heading. Avoid raw `https://` image URLs: they break when the host goes down and add latency to every render.
- **Totals alignment:** When the original shows totals labels and values in separate columns aligned with the table, ALWAYS use M6 (row with empty + label + value columns). Only use M7 (combined) when the original clearly shows "Label: $value" as a single right-aligned text block.
<!-- catalog:design-principles:end -->

## Rules

1. **Variables MUST match data structure exactly.** If data has `customer.name`, use `{{customer.name}}`.
2. **Arrays MUST use `each()` loops.** Never hardcode array items.
3. **Use EVERY field** from the provided data. Don't omit fields.
4. **Row children need explicit widths** summing to ~100%.
5. **Text content in `s()` spans.**
6. **Always include `ftrPages()`** for page numbers.
7. **Use `table()` for data tables** - it handles header + loop automatically.
8. **Pass `cols` to `totals()`** so totals rows align with the table via grid+colspan. Exception: when labels are long (>8 chars - "Interest Earned", "Closing Balance") and the N-2 column is narrow (<20%), omit `cols` so the label gets the default 25% width instead of wrapping.
9. **Only valid tags.** No HTML tags (`div`, `table`, `tr`, `td`, `p`, `h1`, etc.).
10. **No images unless data contains image URLs.**
11. **Verify the rendered PDF, not just the validator.** See §Post-render verification.

## DSL Traps

Builder call shapes that look valid but fail or render wrong, with the safe spelling for each.

- **`s()` 3-arg form works:** `s(".label", { "font-size": 10 }, "Hello")` merges the style into the span's `attr`. When in doubt, prefer the inline form `s({ class: "label", "font-size": 10 }, "Hello")` - both are equivalent. Never write `s("italic", "…")` / `s("bold", "…")` / `s("mono", "…")` / `s("link", "…")` - those throw. Use the helpers `italic(...)` / `bold(...)` / `mono(...)` / `link(...)`, or the class form `s(".italic", "…")`.
- **`col(width, attr, ...kids)` / `r(width, attr, ...kids)` work:** `col("40%", { align: "right" }, s("x"))` is valid. `col({ width: "40%", align: "right" }, s("x"))` is also valid and reads more clearly - pick the form that matches the rest of the file.
- **Class shorthand `".foo"` only works as the FIRST arg.** `s(".foo", …)` is fine; `col(".foo", …)` is fine. But `col("50%", ".foo", …)` does NOT apply the class - `.foo` falls through to kids and renders as literal text. The validator rule `class-string-as-child` now catches this. Use `col("50%", { class: "foo" }, …)` or `col({ width: "50%", class: "foo" }, …)` instead.
- **Border shorthand:** prefer the string form `border: "1px solid #000"` or the tuple form `border: [1, 1, 1, 1]` + separate `"border-color": "#000"`. **Do not** write `border: [1, "solid", "#000"]` - that mixes widths and colours and renders silently wrong.
- **Percent grids must sum to 100%.** Only relevant if you're using percents - line-item tables should use `["1fr", "auto", "auto", …]` instead, which never needs to sum. When you do use percents (layout panels), mismatches become `grid-sum-mismatch` warnings; e.g. a 5-column percent grid should be `["40%", "20%", "10%", "10%", "20%"]`, not `["40%", "8%", "10%", "16%", "16%"]`.
- **Preserve input data types.** If the input `sampleData.items[0].qty` is a number, keep it a number in the generated `sampleData`. Stringifying numerics (e.g. `qty: "2"` instead of `qty: 2`) breaks `| currency` / `| number` filters and arithmetic in expressions.
- **No ES default parameters in arrows.** The DSL executor does not support default-parameter syntax - `(s, n = 8) => …` throws `Cannot evaluate AssignmentPattern`. Drop the default and pass the value at each call site, or hoist a separate helper. (String methods like `padStart` are unavailable in DSL scripts too - pre-format values in `sampleData`.) Rest params (`...args`) are not supported either - declare each parameter explicitly (spread at the call site, e.g. `f(...[1, 2])`, still works).
- **DSL scripts run a restricted JS subset.** No `for` / `while` / `do-while` / `for-of` / `for-in` loops (repeat content with `each("x in xs", …)` over a `sampleData` array, written out literally); no `switch` (use `if`/`else`, or `when()` / `elseWhen()` / `otherwise()` for conditional content); no method calls such as `xs.map(…)` or `s.padStart(…)` (use `each()` for repetition, `| currency` / `| number` filters or pre-formatted `sampleData` for formatting); no `Array.from` / `Array.of` / `Object.*` / `JSON.*` globals (shape `sampleData` with literals and read fields directly); no destructuring, no rest params (`...args` - declare parameters explicitly), `try`/`catch`, `++`/`--` (write `i = i + 1`), `new`, or optional chaining `?.` (use a ternary or `&&` guard). What DOES work: `const`/`let`, `if`/`else`, ternaries, arrow functions and `function` declarations, template literals, spread (at call sites and in literals), property reads (`item.name`, `rows[0]`, `xs.length`), and the builder functions. Violations throw `DSL execution failed: …` with the supported alternative named.
- **`transform` is an object, not a CSS string.** Write `transform: { rotate: 45 }` or `transform: { rotate: -18, translate: [0, 20] }` - **not** `transform: "rotate(45deg)"`. The string form is silently ignored (rotation falls back to 0°). See §Stamps & watermarks for the full spec. Also: `transform` only applies to `position: "absolute"` elements; setting it on an in-flow row/column does nothing.
- **`pageNum()` returns an array, not a single node.** It expands to `["Page ", thisPage(), " of ", totalPages()]` - four kids. Wrapping it in `s({...}, pageNum())` makes the span's `kids[0]` an array and fails the catalog validator with `"span" has an array in kids[0]`. Always use `ftrPages("…footer text…")` (the helper spreads the kids correctly) or, if you genuinely need a custom footer, spread: `s({...}, ...pageNum())`.
- **Don't repeat `.table-header` or `.table-cell` on a cell's content.** `table()`, `th()` and `td()` already put those classes on the cell, so `[s(".table-header", "SKU"), "auto"]` applies the padding and border twice. Write `["SKU", "auto"]`. To style the content, use a different class or inline styles: `[s({ color: "#666" }, "SKU"), "auto"]`.
- **Never pass a style object or an array as a _child_.** `s("{{x}}", { align: "right" })` puts the object into the span's `kids` and fails validation with `invalid-child` - a style object only works as the FIRST arg (`s({ align: "right" }, "{{x}}")`). The same rule covers tuples: each `table()` cell must be `[content, width, align?]`, not bare `content` (see `object is not iterable` below). Arrays of nodes must be spread - `s({...}, ...pageNum())`, never `s({...}, pageNum())`. (`each()` / `when()` already flatten their kids, so no spread is needed there.)

## Common Errors & Fixes

- **`object is not iterable`** - you passed a bare Element where a tuple
  was expected, usually in `table()` cells. Each cell must be
  `[content, width, align?]`, not just `content`. Content itself can be a
  string, an Element, or an array of either.
- **A `text(...)` block renders as one tall line or shows no emphasis** -
  you nested `text()` inside a molecule that already accepts inline
  Elements (e.g. `td(text(bold("X")), "20%")`). Drop the `text()` wrapper
  and pass the span(s) directly: `td(bold("X"), "20%")` or
  `td([bold("Qty: "), "25"], "20%")`.
- **Row children overflow or leave a gap** - `grid` / cell widths don't
  sum to 100%. Recalculate; the validator flags this as `grid-sum-mismatch`
  when percent widths fall outside 98–102%.
- **A numeric column looks left-aligned when you asked for right** -
  `align` must be on the `col()` (or the cell tuple's 3rd slot), not on
  the inner `span`. Column `align` is inherited by children.
- **Header wraps onto two lines** - see "Headers with long company names"
  above. `minHdr()` gives the company 40% of the row; long names need a
  stacked layout or a smaller font size.
- **Table looks cramped at 9 columns** - see "Dense tables (6+ columns)".
  Drop to 8pt or reduce column count before tweaking widths.
- **Monetary values render raw (e.g. `$13740` instead of `$13,740.00`)** -
  use the `currency` filter: `{{amount | currency}}`. See §Template Filters.
- **A cell renders the literal string `undefined`** - an expression
  evaluated to `undefined`. Either the variable path is wrong, or you tried
  an unsupported method call like `{{amount.toFixed(2)}}`. Method calls are
  not supported - use `| currency` / `| number`, or pre-format in the data.

## Validation Checklist

Before outputting, verify:

1. Valid JavaScript? (no syntax errors)
2. Every `{{variable}}` references a field in sampleData?
3. All arrays iterated with `each()`?
4. Row children have explicit widths summing to ~100%?
5. Font sizes between 7-24pt?
6. Colors are valid hex strings?
7. Page fit: estimated total height < 757pt for A4?
8. `const template = doc(...)` and `const sampleData = {...}` both defined?

## Post-render verification

The checklist above and `/api/v1/preview/validate` are both **pre-render** - they
can't tell you that a `{{variable}}` evaluated to `undefined`, that a loop
produced zero rows, or that a layout budget pushed content off the page. After
calling `/api/v1/preview`, verify the PDF _content_ before handing it back.

1. **Extract the text.** `pdftotext -layout output.pdf -` (or `mutool draw
-F text`, or `qpdf --qdf` + grep for `Tj`). Any tool that reads the
   actual rendered text, not the DSL, will do.
2. **Look for these red flags in the extracted text:**
   - The literal strings `undefined`, `NaN`, `null`, `[object Object]`
     anywhere in the output.
   - Loop-driven sections with fewer rows than your input array (you sent
     14 transactions, the table shows 0 or 3).
   - Monetary values that look unformatted (`$13740` where you wanted
     `$13,740.00`) - see §Template Filters.
   - Blank cells in positions that should be populated.
3. **Diff input vs. output.** Every meaningful value you sent should
   appear somewhere in the extracted text, allowing for formatting
   differences (`6450` → `$6,450.00`).

If any check trips, fix the template and re-render. **Do not report
success until the rendered PDF passes this check.** Catalog validation
catches shape; only the rendered PDF catches content.

---

## Complete Example

```javascript
const cols = [
  ["Description", "1fr"],
  ["Qty", "auto", "center"],
  ["Price", "auto", "right"],
  ["Amount", "auto", "right"],
];
const template = doc(
  { size: "A4", title: "Invoice {{invoiceNumber}}" },
  minHdr("Invoice", "{{company.name}}"),
  lvGrid([
    ["Invoice #:", "{{invoiceNumber}}"],
    ["Date:", "{{date}}"],
    ["Due:", "{{dueDate}}"],
  ]),
  gap(8),
  addrs(
    { label: "From", lines: ["{{company.name}}", "{{company.address}}", "{{company.city}}"] },
    { label: "Bill to", lines: ["{{customer.name}}", "{{customer.address}}", "{{customer.city}}"] }
  ),
  gap(8),
  table(cols, "item in items", [
    ["{{item.description}}", "1fr"],
    ["{{item.qty}}", "auto", "center"],
    ["{{item.price | currency}}", "auto", "right"],
    ["{{item.amount | currency}}", "auto", "right"],
  ]),
  totals(
    [
      ["Subtotal", "{{subtotal | currency}}"],
      ["Tax (10%)", "{{tax | currency}}"],
      ["Total Due", "{{total | currency}}", true],
    ],
    cols
  ),
  gap(8),
  terms("Payment Terms", "{{paymentTerms}}"),
  ftrPages("{{company.name}}")
);

const sampleData = {
  invoiceNumber: "INV-2026-001",
  date: "30 March 2026",
  dueDate: "29 April 2026",
  company: { name: "Acme Corp", address: "123 Main St", city: "San Francisco, CA 94102" },
  customer: { name: "Jane Smith", address: "456 Oak Ave", city: "Portland, OR 97201" },
  items: [
    { description: "Consulting - March 2026", qty: 40, price: 150.0, amount: 6000.0 },
    { description: "Travel expenses", qty: 1, price: 450.0, amount: 450.0 },
  ],
  subtotal: 6450.0,
  tax: 645.0,
  total: 7095.0,
  paymentTerms: "Net 30. Bank transfer to Acme Corp, Account 1234567890.",
};
```

---

<!-- embedded:skip:start -->

## Reproducing an existing document

When the user hands you an image or PDF and asks you to reproduce it (not design a new one), treat this as a reverse-engineering task, not a blank-page design task. The Document Recipes above are for original documents; this section is for matching an existing one.

### The loop

```
  source (image/PDF)
    ↓ extract ground truth (text, font sizes, colors, positions)
  draft DSL script
    ↓ makespdf preview  → rendered PDF
    ↓ makespdf validate → structural issues
    ↓ visual + text compare against the source
  fix → repeat until page count, text content, and layout all match
```

Never hand the template back without running `makespdf preview` at least once. The rendered PDF is the only ground truth for what your DSL actually produces - reasoning about it in your head is not enough.

### Step 1 - Classify and pick a recipe

Identify the document type (invoice, receipt, quote, statement, letter, CV, report) and pick the matching recipe from the Document Recipes section. Recipes constrain _assembly order_ - header → metadata → addresses → body → totals → footer. They are the skeleton; you fill in the specifics from the source. If nothing matches (e.g. a scientific poster, a form), compose from the organisms/molecules directly but keep a strict top-down flow.

### Step 2 - Extract ground truth from the source

**The single biggest fidelity unlock is getting exact metrics out of the source, not guessing from pixels.** Your vision alone will miss font sizes by ±2pt and miss subtle weight differences. PDF content-stream operators are exact. Treat extracted font sizes, names, and colors as ground truth, and treat the image as a _layout hint_, not the other way around.

**If the source is a PDF**, try these in order of preference:

- `pdftotext -layout source.pdf -` (poppler) - preserves column structure, exact strings.
- `pdftotext -bbox-layout source.pdf -` - gives per-word bounding boxes, usable as pseudo-positions.
- `mutool draw -F text source.pdf` - similar, no poppler dependency.
- `qpdf --qdf --object-streams=disable source.pdf out.pdf` then grep `Tf` / `Tj` / `TJ` / `rg` operators in the decompressed content stream - exact font sizes and colors when you need them and the above tools aren't available.

Write the extracted data down in this shape before drafting - it's compact, line-per-run, and survives being pasted into scratch notes:

```
--- Page 1 (595x842pt) ---
  Fonts used: Inter-Bold, Inter-Regular
  Font sizes: 12, 9pt

  Text content (top to bottom):
    [12pt Inter-Bold x:50 y:760] INVOICE
    [9pt Inter-Regular x:50 y:700] Invoice #
    [9pt Inter-Regular x:120 y:700] 5505704273
```

**If the source is an image only**, your vision is the only source. Compensate by:

- Estimating the _base body size_ first. Most professional documents use 7–10pt body text, not 10–12pt. Pick a base and scale everything else from it: title ~1.8–2.2× base, section headings ~1.1–1.3× base, captions ~0.8× base.
- Using the rendered preview to self-correct. If your reproduction looks visibly bigger than the original at the same page size, your base guess was too high - drop it by 1pt and re-render.

### Step 3 - Separate variables from chrome

- Anything that would change between two instances of the same document (numbers, names, dates, line items) becomes a `{{variable}}`. Anything that stays (labels, column headings, footer boilerplate) stays as a literal string.
- Repeated rows (line items, education entries, transactions) become `each()` loops. Never hardcode array items, even if the source only shows three of them.
- Page numbers are always `thisPage()` / `totalPages()` tags. Never a literal "Page 1 of 1".
- Use descriptive camelCase names the end user will recognize (`invoiceNumber`, `items[].description`), not `field1` / `row2`.

### Step 4 - Draft the DSL

- Compose from the atoms / molecules / organisms already defined in this skill. Don't invent new shapes.
- Bind each extracted text run to either a literal `s()` or a `{{variable}}`, matching the font size, weight, and color from the ground-truth extraction. Override the standard style kit via inline styles or `doc({ styles: {...} })` when kit defaults don't match.
- Address blocks: each line is a separate span inside a column. Never one span with embedded `\n`.
- Totals: one row per line (label + right-aligned value) via `totRow()` / `totals()`. Never parallel label-column / value-column layouts.
- **Completeness rule (hard):** every text run in the ground-truth extraction must appear somewhere in the DSL. Missing a currency suffix, a secondary-currency total, an exchange-rate note, or a fine-print disclaimer is the most common reproduction mistake.

### Step 5 - Populate realistic sampleData

- Seed `sampleData` with _actual values from the source_, not `"Lorem"`. Real values surface wrapping and overflow that placeholders hide.
- For arrays, include 2–3 items that reflect the real range of widths (one short description + one long one, one small number + one large one). A loop with one item cannot catch wrapping bugs.
- If the source has multi-currency, negative values, or long customer names, include those in sampleData so the totals and headers actually get exercised.
- If you cannot read a value (pure image, illegible), fall back to name-based guesses: `invoiceNumber` → `"INV-001"`, `total` → `550.00`, `date` → today. Preference order: values the user gave you explicitly > values extracted from the source > name-based defaults.

### Step 6 - Preview, validate, compare, iterate

```bash
makespdf preview template.js -o draft.pdf     # render
makespdf validate template.js                 # structural + a11y issues
```

Then run a three-way compare against the original:

1. **Page count.** Must match. If the draft has more pages than the original, the spacing budget is wrong - reduce all section margins to 5–8pt and drop the base font size by 1pt _before_ fixing anything else. This is the fastest signal you're over-budget.
2. **Text completeness.** Extract text from `draft.pdf` the same way you extracted it from the source in Step 2 and diff the two lists. Anything in the source missing from the draft is a dropped span - go find it.
3. **Visual layout.** Rasterize the draft (`pdftoppm -png -r 150 draft.pdf draft`, `sips -s format png draft.pdf --out draft.png`, or whatever image tool your environment has) and eyeball it side-by-side with the source. Look for column widths, alignment, row heights, border weights.

Fix and re-run. Do not return the template to the user until all three checks pass, or until you've called out a documented gap they've accepted.

### Hard constraints cheat sheet

Reproduction work adds these on top of §Design Principles and §Rules - don't relax those for reproductions:

- **Title** max `22pt`. **Any other text** max `18pt`. Never larger.
- **Section-to-section margin** max `10pt` absolute. Values of 15, 20, 25+ are never allowed; if any margin top exceeds 10, reduce it to 8.
- **Completeness beats elegance.** Every text run from the source - currency suffixes, secondary totals, exchange-rate notes, fine print - must appear in the output.

The A4 `~757pt` vertical budget, `thisPage()` / `totalPages()` tags for page numbers, and top-level `ftr()` placement are already covered in §Design Principles and §Rules.

<!-- embedded:skip:end -->

---

<!-- embedded:skip:start -->

## Authentication

> **Full agent walkthrough lives in
> [`/skills/pdf-auth.md`](https://makespdf.com/skills/pdf-auth.md).**
> Read that companion if you don't already have a Bearer token - it
> covers the OAuth device flow (RFC 8628), why you should never ask the
> user for an email and password, and the right error-handling for each
> step.

Once you have a token, set `Authorization: Bearer <token>` on every
`/api/v1/*` request. Authentication is the default - every endpoint
requires a token unless it's an explicit carve-out (today: `POST
/api/v1/pdf/validate` and, when the operator enables it, `POST
/api/v1/md`). Stale / invalid tokens always 401; the server never
silently downgrades a failed auth attempt to anonymous. A 401 response
carries a `device_authorization` block pointing at the exact URLs to
start the OAuth device flow.

---

## API endpoints

> **The how-to-call-it reference for every endpoint lives in
> [`/skills/pdf-api.md`](https://makespdf.com/skills/pdf-api.md).** That
> companion covers `POST /api/v1/preview` (free draft renders), `POST
/api/v1/render` (billed renders against a saved template), `POST
/api/v1/preview/validate` (catalog + a11y check, no render), error
> codes, billing rules, and the `jq`-based shell pattern for sending
> multi-line DSL.

Two-line cheat sheet:

- **Authoring / iterating:** `POST /api/v1/preview { dsl, data }` →
  PDF binary. Free, watermarked, string filler.
- **Production:** `POST /api/v1/templates { dsl, name }` → save once,
  then `POST /api/v1/render { templateId, data }` → PDF binary.
  Billed at 1 credit / 10 pages.

Custom fonts: see [`/skills/pdf-fonts.md`](https://makespdf.com/skills/pdf-fonts.md).

<!-- embedded:skip:end -->
