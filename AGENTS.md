# AGENTS.md

Instructions for AI agents working in this repository.

## What this project is

A documentation pipeline. It takes every Word document (`*.docx`) in `source/`
(e.g. `Example 1.docx`) and publishes them as
a static HTML site using [Antora](https://antora.org). Each document becomes
its own Antora module.

A separate PDF playbook exports the same generated modules as one PDF per
document (see [PDF export](#pdf-export) below).

The HTML pipeline has four stages:

```
source/*.docx  --pandoc-->  destination/<name>/<name>.adoc  --build-antora.js-->  antora/modules/<module>/**  --Antora-->  build/site/**
```

The PDF export reuses the generated modules:

```
antora/modules/<module>/**  --Antora + Assembler + Asciidoctor PDF-->  build/pdf/<component>/<version>/_exports/*.pdf
```

## The one rule that matters most

**Everything except `source/` and the hand-edited code is generated output.**

| Path                                                                                  | Status                                                                                  |
|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `source/*.docx`                                                                       | **Source of truth.** The only hand-edited input.                                        |
| `destination/`                                                                        | Generated (one folder per document: intermediate AsciiDoc + extracted images).          |
| `antora/modules/` (all modules, their `pages/`, `nav.adoc`, `images/`)                | Generated.                                                                              |
| `build/`                                                                              | Generated. Git-ignored.                                                                 |
| `convert-to-asciidoc.sh`, `build-antora.js`, `verify-links.js`, `antora-playbook.yml` | Hand-edited code.                                                                       |
| `antora-pdf/` (PDF playbook, assembler config, Docker wrapper, date extension, `pdf-theme/`) | Hand-edited PDF export configuration.                       |
| `antora/antora.yml`                                                                   | Hand-edited, **except its `nav:` and `ext.assembler.nav` lists**, which `build-antora.js` rewrites on every run. |

Never fix a content problem by editing files under `destination` or
`antora/modules` — the next `yarn build` overwrites them. Change the
DOCX, or change the script that generates the file, instead.

## Commands

```sh
yarn install          # once
yarn build            # convert -> split -> build site -> verify (the full HTML pipeline)
yarn preview          # build, then serve build/site/ in a browser
yarn pdf              # convert -> split -> build PDFs into build/pdf/
```

Individual stages, in order:

```sh
yarn convert          # source/*.docx -> destination/<name>/<name>.adoc + destination/<name>/media/ (pandoc)
yarn split            # destination/<name>/<name>.adoc -> antora/modules/<module>/ (build-antora.js)
yarn build:site       # Antora -> build/site/
yarn build:pdf        # Antora + PDF extension -> build/pdf/ (requires yarn split first)
yarn verify           # check every anchor and xref in every module resolves (verify-links.js)
yarn serve            # serve the already-built site
```

`yarn build` is the definition of "done": it must finish with
`All anchors and xrefs resolve correctly (N modules checked).` and no Antora
warnings. Always run it after any change to the scripts, the playbook, or a
DOCX. Run `yarn pdf` as well when you touch the PDF playbook, the assembler
configuration, or the PDF navigation generation in `build-antora.js`.

## Environment requirements

- `pandoc` on `PATH` (the convert script fails fast if it is missing).
- Node.js 18+ / Yarn Classic 1.x. The version is pinned via `packageManager`
  in `package.json`, so corepack (bundled with Node) downloads the right
  Yarn on demand. **Use Yarn, not npm:** the project has a `yarn.lock` and
  deliberately no `package-lock.json`; running `npm install` would recreate
  one and drift from the committed lockfile.
- This directory **must remain a git repository.** Antora rejects a local
  content source that is not a git repo. Do not delete or re-initialise `.git`.
  The playbook uses `branches: HEAD`, so uncommitted working-tree files are
  used directly (Antora "author mode") — no commit needed before building.
- For the PDF export (`yarn pdf`), either Docker (the default command runs
  Asciidoctor PDF from `asciidoctor/docker-asciidoctor` via
  `antora-pdf/asciidoctor-pdf-docker.sh`) or Ruby with the `asciidoctor-pdf` gem installed
  locally. The HTML pipeline does not need either. If you use a local Ruby,
  change `build.command` in `antora-pdf/antora-assembler-pdf.yml` to
  `asciidoctor-pdf --sourcemap`.

## Output layout

```
destination/
└── <Document_Name>/
    ├── <Document_Name>.adoc
    └── media/                      # images extracted by pandoc

antora/
├── antora.yml                      # nav: and ext.assembler.nav are maintained by build-antora.js
└── modules/
    ├── ROOT/                       # landing page linking to all documents
    │   ├── nav.adoc                # HTML navigation
    │   ├── pdf-nav.adoc            # one entry per document, used by the PDF export
    │   └── pages/index.adoc
    └── <module>/                   # one module per document
        ├── nav.adoc
        ├── images/
        └── pages/                  # index.adoc + one page per chapter

build/
├── site/<component>/<version>/     # HTML site
└── pdf/<component>/<version>/_exports/*.pdf   # one PDF per document
```

In the built site, `ROOT` is published at
`build/site/<component>/<version>/` and every other module in a sub folder of
that: `build/site/<component>/<version>/<module>/`.

## How the pipeline works

### 1. `convert-to-asciidoc.sh`

Loops over every `source/*.docx` (case-insensitive extension) and runs pandoc
(`--from docx --to asciidoc --wrap=none --extract-media .`) once per file. Each
document gets its own folder `destination/<name>/`, and pandoc runs from inside
that folder so image references stay relative (`media/imageN.png`). The folder
per document is what keeps `image1.png` of one document from overwriting
`image1.png` of another. Output per document is a single flat `.adoc` file plus
a `media/` folder. It is deliberately dumb: no post-processing. Keep it that
way.

### 2. `build-antora.js`

The core of the project. Discovers every `destination/<name>/<name>.adoc` and
produces one Antora module per document, plus a `ROOT` module. All per-document
state (heading plan, link targets, ToC numbering) lives inside
`convertDocument()`, so documents are processed in isolation and never
reference each other. The script starts by deleting `antora/modules` entirely.

For each document, in order, it:

1. **Splits** the document at every `== ` line into one page per top-level
   chapter, under `antora/modules/<module>/pages/`. Page file names carry the
   chapter number as a two-digit prefix and an ASCII slug
   (`04_dekomposition-der-anwendung.adoc`, via `asciiSlug`). They are unique
   within the module (`index` is reserved for the landing page; duplicates get
   a `-2` suffix); anchors and cross-reference targets keep Unicode (`slugify`).
2. **Recovers chapter numbers** from the table of contents that pandoc leaves in
   the converted file (`link:#anchor[2.1 Title ...]`). Word's auto-numbering is
   lost from the headings themselves, but the ToC keeps it.
3. **Builds a heading plan** (`headingPlan`): for every heading, its final
   anchor and display label. One plan drives both the page bodies and the nav so
   they cannot disagree. Duplicate anchors on a page get a `-1`/`-2` suffix.
4. **Applies the plan** in `transformBody`: shifts heading levels down by one (the chapter title becomes the page's
   level-0 title), attaches explicit
   `[#anchor]` IDs, rewrites cross-references, and rewrites image paths. All
   pages of a document share one module, so xrefs need no module prefix.
4b. **Links square-bracket references.** It reads the document's `Referenzen`
   table, gives every row a `[[ref-<name>]]` anchor (replacing pandoc's broken
   `[#bookmark .anchor]##` markup, which renders as literal text), and rewrites
   each `++[++NAME++]++` in the body whose `NAME` matches a row to a link to
   that row. Existing Word hyperlinks to the old bookmark
   (`link:#BOOKMARK[++[++NAME++]++]`) are folded into the same link. If the
   references table is in the front matter instead of a `==`/`===` chapter, a
   standalone `Referenzen` page is generated for it so the links resolve.
5. **Generates** the module's `nav.adoc` (main pages only, under a `.Title`
   group heading), its `index.adoc` landing page, and copies
   `destination/<name>/media` into the module's `images/`. The landing page's
   chapter list is an ordered list, so it uses the title without Word's fixed
   chapter number (the list marker supplies it); only `nav.adoc` adds the
   number. Page titles themselves stay unnumbered.

Then, once for all documents, it:

6. **Generates the `ROOT` module**: a `nav.adoc`, an `index.adoc` that lists
   every document as `xref:<module>:index.adoc[Title]`, and a `pdf-nav.adoc`.
   The PDF nav uses one top-level entry per document (its landing page) with the
   chapters as children, so the Assembler can create one PDF per document. Its
   chapter labels omit Word's fixed number because Asciidoctor numbers chapters
   in the PDF itself.
7. **Updates `antora/antora.yml`.** Antora only picks up nav files that are
   listed there, so the `nav:` list is rewritten to contain `ROOT` plus every
   module, and the `ext.assembler.nav` list is pointed at `ROOT/pdf-nav.adoc`.
   Everything else in an existing file is left untouched. If the file does not
   exist it is created from the `COMPONENT_*` constants. The assembler profile is
   written in its map form; a descriptor that uses the list form (named profiles)
   is left alone.

**Module names** come from the `DOC_MODULES` map at the top of
`build-antora.js` (keyed by folder name), or are the ASCII slug of the folder
name when no mapping exists, e.g. `VG_T_Referenzarchitektur_Software_v5.7` →
`software-referenzarchitektur`. Duplicates get a `-2` suffix, and `root` is
reserved because it would clash with `ROOT` on case-insensitive file systems.
Add an entry to `DOC_MODULES` to give a document a stable module path.

**Document titles** (used for the nav group, the module's landing page, and the
ROOT landing page) come from, in priority order: the `DOC_TITLES` map at the top
of `build-antora.js` (keyed by folder name), the document's own level-0
`= Title` line, or the folder name. Add an entry to `DOC_TITLES` to give a new
document a proper display title.

A document with no `== ` chapters is skipped with a warning; the script only
fails if no document can be converted at all.

### 3. Antora + `verify-links.js`

Antora renders `antora/` to `build/site/`. `verify-links.js` then reads the
built HTML of every module and fails if any `xref:` (including the
module-qualified form `xref:module:page.adoc`) or `<<anchor>>` in any page or
`nav.adoc` points at a missing page or element ID. It reads the component name
and version from `antora/antora.yml` to locate the site folder. It exits
non-zero on failure, which fails `yarn build`.

### 4. PDF export

`yarn pdf` runs `convert` and `split` and then `antora antora-pdf/antora-playbook-pdf.yml`.
The PDF playbook, assembler config, Docker wrapper, date extension and theme all
live under `antora-pdf/`. Because the playbook is in a subdirectory, its content
source uses `url: ./..`, and the assembler config uses `cwd: ./..` and
`dir: ./../build/pdf`: the leading `./` makes those paths resolve from the
playbook directory, so the build runs from and writes to the project root.
`antora-pdf/antora-playbook-pdf.yml` reuses the generated modules but registers the
`@antora/pdf-extension`; it has `output.destinations: []`, so Antora does not
publish an HTML site. The extension (via Antora Assembler) reads
`modules/ROOT/pdf-nav.adoc`, creates one assembly per document, and converts
each one with Asciidoctor PDF. `antora-pdf/antora-assembler-pdf.yml` sets
`root_level: 1`, `insert_start_page: false`, `section_merge_strategy: enclose`
and `root_page_style: preface`, which is what turns the nav into one book per
document instead of one book for the whole component version.

Asciidoctor PDF is Ruby-only; the default `build.command` calls
`antora-pdf/asciidoctor-pdf-docker.sh`, which runs it from the official
`asciidoctor/docker-asciidoctor` image as the host user. The wrapper is needed
because Assembler does not use a shell, and because a root-owned `build/pdf`
would make the next `clean`/overwrite fail. PDFs end up in
`build/pdf/<component>/<version>/_exports/`. Unlike the HTML site there is no
per-page numbering reset: a chapter page becomes a numbered chapter of the book
and its sections are numbered `1.1`, `1.2`, and so on.

The PDF layout is a hand-edited Asciidoctor PDF theme in
`antora-pdf/pdf-theme/ejpd-theme.yml`, with the first-page logo (`antora-pdf/pdf-theme/ch-logo.png`)
extracted from the Word templates. It approximates the Word look: Noto Sans
(the bundled Arial stand-in), black bold headings, gray (`D9D9D9`) table header
rows, black table borders, blue underlined links, and a running footer with a
thin separator rule. There is no running header; the theme deliberately leaves
`header` unset so Asciidoctor PDF does not draw one.
`antora-pdf/antora-playbook-pdf.yml` enables it with the `pdf-theme: ejpd` and
`pdf-themesdir: antora-pdf/pdf-theme` attributes, and also sets `chapter-signifier: ''`
(Word-style "1 Title" instead of "Chapter 1. Title") and
`assembly-overview-title: Inhaltsverzeichnis` (the preface is the Word table of
contents). The theme is only loaded by the PDF playbook; the HTML site is
unaffected. If you change the theme, run `yarn pdf` and check the PDFs for
layout regressions (overlapping header text, overflowing table cells).

Syntax highlighting of `[source,...]` blocks (e.g. Java snippets) is enabled for
the PDFs by `assembly.attributes.source-highlighter: rouge` in
`antora-pdf/antora-assembler-pdf.yml`. Antora's default `highlight.js` is a browser-side
highlighter, so Assembler drops it for non-HTML exports; the value must be set
in the Assembler config, not in the playbook's `asciidoc.attributes`. Rouge is a
build-time highlighter bundled in the Docker image, and the EJPD theme inherits
the default theme's code-block styles (`extends: default`). The HTML site keeps
using `highlight.js` and is unaffected. Do not set `source-highlighter` in
`antora-pdf/antora-playbook-pdf.yml` — it would be stripped from the assemblies and would
not reach Asciidoctor PDF.

The title page's date comes from the Assembler's `revdate` attribute, which it
sets to the build date in ISO format (`YYYY-MM-DD`). Asciidoctor PDF renders
that value verbatim, and neither the Assembler profile nor the PDF theme can
reformat it. `antora-pdf/pdf-date-extension.js` is a small Antora extension, registered
before `@antora/pdf-extension` in `antora-pdf/antora-playbook-pdf.yml`, that rewrites the
global `revdate` during `playbookBuilt` to the Word/Swiss format `DD.MM.YYYY`.
Do not replace it with a static attribute: the date must track the build date.

## Conventions and constraints

- **ASCII file names, Unicode anchors.** Page file names carry a two-digit
  chapter prefix and an ASCII slug (`04_dekomposition-der-anwendung.adoc`), and
  module names must be ASCII; heading IDs keep the original spelling (`für`,
  `ü`). This is intentional — do not "simplify" one to match the other.
- **One module per document.** Do not merge documents into a single module or
  add cross-document links in the generator; per-document isolation is what
  keeps anchors and images from colliding.
- **Anchors are pinned explicitly** with `[#anchor]` before each heading. This
  stops numbers or punctuation in a title from leaking into the ID and keeps
  duplicated titles from colliding.
- **Same-page references** are written as `<<anchor,label>>`. (The form
  `<<anchor>>[label]` is wrong: it renders a literal `[label]` after the link.)
- **`idprefix` / `idseparator` are load-bearing.** Both playbooks set
  `idprefix: ''` and `idseparator: '-'` so Asciidoctor's generated IDs match the
  slugs `build-antora.js` writes into xrefs. Changing these silently breaks
  every internal link (and will be caught by `yarn verify`).
- **Numbering scheme.** The Word chapter numbers (1–8) are stored in the heading
  plan and added only to the labels in `nav.adoc`; page titles and file name
  slugs are unnumbered (the file name keeps the number as a separate prefix,
  e.g. `04_…`). Section numbers inside a page are **not** stored — they come
  from Asciidoctor's `sectnums`, which restarts at 1 for each page, so a page's
  first section is `1`, its subsections `1.1`, `1.2`, and the next section `2`.
  If you touch numbering, keep these two mechanisms separate. In the PDF, the
  page becomes a chapter of a book and is numbered by Asciidoctor, so
  `pdf-nav.adoc` uses the un-numbered title (using the fixed number there would
  render "Chapter 1. 1 ...").
- **Navigation shows main pages only** (a module's landing page + its
  chapters). Do not add section/subsection entries back into a `nav.adoc`.
- **Style.** Plain Node.js (CommonJS, `require`), no build step, no
  dependencies beyond what `package.json` already lists. Match the existing
  comment style: explain *why*, especially for the pandoc workarounds.

## Known data quirks (do not "fix" blindly)

- Pandoc emits malformed figure captions like
  `.[#_Ref100587667 .anchor]####Abbildung : Übersicht`. `transformBody`
  normalises these to plain captions and drops the `_Ref…`/`_Toc…` bookmark
  targets. Asciidoctor numbers figures per page, restarting at 1 for every
  chapter page. Because the body text still carries Word's document-wide figure
  numbers ("Abbildung 25"), `transformBody` reads the document's
  `Abbildungsverzeichnis` to map bookmarks to figures, counts the figures per
  chapter to get their page-local number, and rewrites both linked and bare
  references. Table captions rely on `table-caption: Tabelle`; Word's own
  `Tabelle :` label is stripped.
- Pandoc sometimes emits a figure as an inline `image:` followed by its caption
  (Word anchored the image). `transformBody` promotes these to a block `image::`
  with the caption above it, so Asciidoctor renders a real figure. Some of those
  images sit in a two-column layout table that pandoc marked
  `options="header"`; because header cells are parsed as inline-only, the header
  option is dropped when the first cell contains an image.
- The same anchored image can appear twice: once inline in the paragraph and
  again as `{empty}[#_Ref… .anchor]####image:…` with the caption on the next
  block. `transformBody` folds that pair into a single block figure and drops
  the duplicate inline image, mapping both bookmarks to the same page-local
  figure number. Without this the `####` line renders as literal text, the
  caption is not counted as a figure and every later figure number on that page
  is off by one.
- Some document links point at Word bookmarks that no longer exist. These are
  reduced to their plain link text rather than left as broken links.
- The ToC does not list every heading (deeper levels and a few omissions), and
  it disambiguates repeated titles (`einleitung-1`, `einleitung-2`). The
  alignment logic in `build-antora.js` walks the ToC and the headings in
  document order to pair them; if you change that logic, re-run
  `yarn build` and confirm the "matched N of M ToC entries" warning (which
  names the affected document) does not appear.
- Non-ASCII characters in headings (e.g. the `🡪` arrow in some titles) can
  produce odd IDs. Pinned anchors already handle this; do not remove them.
- The numbering and cross-reference logic was developed against
  `VG_T_Referenzarchitektur_Software_v5.7.docx`. A newly added document may
  have a different ToC shape or bookmark naming, so check its warnings and
  built pages the first time it goes through the pipeline.
- **Asciidoctor PDF cannot embed GIF images** without the `prawn-gmagick` gem
  (the Docker image used by `yarn pdf` does not include it). The PDF build
  prints `GIF image format not supported` and falls back to the image's alt
  text; the HTML build renders the GIF normally. Convert GIFs to PNG in the
  DOCX (or install `prawn-gmagick`) if they must appear in the PDF.

## Security advisories

- `yarn audit` (Yarn Classic uses the same advisory database as `npm audit`)
  currently reports **0 vulnerabilities**.
- `package.json` carries two deliberate `resolutions` entries:
  - `follow-redirects: ^1.16.3`. `http-server` → `http-proxy` →
    `follow-redirects` was flagged high
    ([GHSA-mrwp-f3q8-3g9p](https://github.com/advisories/GHSA-mrwp-f3q8-3g9p)):
    1.16.0–1.16.1 discard cross-realm `sensitiveHeaders` arrays, so custom
    credentials can follow a redirect. `http-proxy` only allows `^1.0.0`, so
    the patched release has to be forced from the top. Keep the resolution
    until `http-proxy`/`http-server` depend on a patched range themselves, and
    re-run `yarn audit` before removing it.
  - `isomorphic-git: ^1.44.18`. `@antora/content-aggregator` still pins
    `~1.38`, so Antora's git client would otherwise stay on a much older
    release; the resolution keeps it on the latest security fixes. Re-check
    `@antora/content-aggregator`'s range on each Antora bump and drop the
    resolution once it allows ≥ 1.44.
- An earlier note here recorded 5 high findings from a `braces` advisory
  ([GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm)).
  That advisory is no longer reported for `braces` 3.0.3, so the
  accepted-risk workaround is gone. If it comes back, do not add a resolution
  or a patch: there is no fixed `braces` release to pin to, and the finding is
  a build-time DoS reachable only through hand-edited glob patterns.

## Keeping dependencies current

Run `yarn outdated` before touching dependency versions. `@antora/*`
packages move together and are pinned with a caret on the same minor
(`^3.2.3`); `@antora/lunr-extension` intentionally tracks `latest`
(it only publishes alphas). Bump, then run `yarn install`, `yarn audit` and
`yarn build`.

## Before you finish

1. `yarn build` — must print
   `All anchors and xrefs resolve correctly (N modules checked).`
2. Confirm Antora reported **zero** warnings (duplicate IDs and
   "section title out of sequence" both indicate a regression), and that the
   build printed no "matched N of M ToC entries" or "skipping" warnings you did
   not expect.
3. Spot-check one chapter page of each document in
   `build/site/software-referenzarchitektur/5.7/<module>/` for correct
   headings, numbering and images, and check that the landing page
   (`build/site/software-referenzarchitektur/5.7/index.html`) lists every
   document.
4. If you touched the PDF playbook, `antora-pdf/antora-assembler-pdf.yml`, the PDF theme,
   or the PDF nav generation, run `yarn pdf` and check that
   `build/pdf/<component>/<version>/_exports/` contains one PDF per document
   with correct chapter titles/numbering (no doubled chapter numbers), no
   overlapping header text, no truncated table cells, and no new warnings.
5. If you changed generated files, they are part of the diff — re-commit them
   rather than leaving the tree dirty.

## If you find something ambiguous

Ask before restructuring. The split-per-chapter layout, the one-module-per-document
layout, the ASCII/Unicode split for file names versus anchors, and the numbering
scheme were each deliberate decisions with trade-offs (documented in the commit
history). Surface the trade-off and offer options instead of silently changing
the approach.
