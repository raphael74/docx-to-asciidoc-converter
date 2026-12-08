# docx-to-asciidoc-converter

Converts the Word documents in docx format that are located in the source folder to AsciiDoc and publishes them as an HTML site using [Antora](https://antora.org).

## Requirements

- [pandoc](https://pandoc.org/) (used for the DOCX → AsciiDoc conversion)
- Node.js 18+ and [Yarn Classic](https://classic.yarnpkg.com/) 1.x (used for
  Antora). The exact version is pinned via `packageManager` in `package.json`,
  so [corepack](https://nodejs.org/api/corepack.html) (bundled with Node.js)
  provides the right Yarn automatically — enable it once with `corepack enable`
  if the `yarn` command is missing.

## Quick start

```sh
yarn install
yarn build
```

`yarn build` runs the whole pipeline:

1. **`convert`** – pandoc converts the DOCX in `source/` to AsciiDoc in
   `destination` and extracts the embedded images.
2. **`split`** – `build-antora.js` splits the single AsciiDoc file into one
   page per top-level chapter under `antora/modules`, copies the
   images into `antora/modules`, rewrites cross-references, and
   generates `nav.adoc` and a landing page.
3. **`build:site`** – Antora renders the AsciiDoc to HTML in `build/site/`.
4. **`verify`** – `verify-links.js` checks that every anchor and
   cross-reference resolves to a real target in the generated HTML.

To preview the result with a local web server:

```sh
yarn preview
```

## PDF output

`yarn pdf` runs the same conversion and splitting steps as `yarn build`, then
renders each document to a PDF with the [Antora PDF extension][antora-pdf]:

```sh
yarn pdf
```

The PDFs are written to
`build/pdf/referenzarchitekturen/5.7/_exports/` (one file per document). The
PDF build uses the generated modules from `antora/modules`, so it never touches
the HTML output in `build/site/`.

The PDF playbook and all PDF-specific configuration live under `antora-pdf/`.
The playbook is `antora-pdf/antora-playbook-pdf.yml`; the PDF-specific options
(one PDF per document, output directory, converter command) are in
`antora-pdf/antora-assembler-pdf.yml`. Asciidoctor PDF is a Ruby application,
and this project only requires Node.js and pandoc, so the build runs it from the
official Asciidoctor container via `antora-pdf/asciidoctor-pdf-docker.sh`
(Docker must be installed). If you have Ruby plus the `asciidoctor-pdf` gem
locally, replace the `build.command` in `antora-pdf/antora-assembler-pdf.yml`
with `asciidoctor-pdf --sourcemap`.

The PDF layout is defined by the Asciidoctor PDF theme in
`antora-pdf/pdf-theme/ejpd-theme.yml`. It approximates the Word template:
sans-serif body text, black bold headings, gray table header rows, blue
underlined links, and a running footer with the classification/version and page
numbers, separated by a thin rule. There is no running header. The theme
extends Asciidoctor PDF's default theme, and `antora-pdf/pdf-theme/ch-logo.png`
is the first-page logo extracted from the DOCX files. The playbook points
Asciidoctor PDF at the theme with the `pdf-theme` and `pdf-themesdir` attributes.

Source blocks such as `[source,java]` are highlighted in the PDFs with Rouge,
which is configured in `antora-pdf/antora-assembler-pdf.yml` (Antora's default
`highlight.js` only works in the browser). The HTML site keeps using
`highlight.js`.

> **Images:** Asciidoctor PDF cannot embed GIF images unless the
> `prawn-gmagick` gem is installed. The PDF build prints a warning for such
> images and renders their alt text instead. Convert GIFs to PNG in the DOCX
> (or install `prawn-gmagick`) if they must appear in the PDF.

[antora-pdf]: https://docs.antora.org/assembler/latest/pdf-extension/

## Individual steps

| Command           | Description                                   |
|-------------------|-----------------------------------------------|
| `yarn convert`    | DOCX → AsciiDoc into `destination`            |
| `yarn split`      | AsciiDoc → Antora component pages             |
| `yarn build:site` | Antora → HTML in `build/site/`                |
| `yarn build:pdf`  | Antora → PDF in `build/pdf/` (needs `split`)  |
| `yarn verify`     | Check anchors and cross-references            |
| `yarn pdf`        | Convert, split and build the PDFs             |
| `yarn serve`      | Serve `build/site/` on a local port           |

## Project layout

```
source/                         # input DOCX (source of truth)
destination/                    # intermediate AsciiDoc + extracted media
antora/
  antora.yml                    # Antora component version descriptor
  modules/ROOT/
    nav.adoc                    # generated site navigation
    pdf-nav.adoc                # generated per-document PDF navigation
    pages/                      # one .adoc page per chapter (generated)
    images/                     # images extracted from the DOCX (generated)
antora-playbook.yml             # Antora HTML site configuration
antora-pdf/
  antora-playbook-pdf.yml       # Antora PDF export configuration
  antora-assembler-pdf.yml      # PDF extension options (one PDF per document)
  asciidoctor-pdf-docker.sh     # runs Asciidoctor PDF from the Docker image
  pdf-date-extension.js         # formats the PDF title-page date
  pdf-theme/
    ejpd-theme.yml              # Asciidoctor PDF theme (EJPD/Word look)
    ch-logo.png                 # title-page logo extracted from the DOCX
convert-to-asciidoc.sh          # DOCX → AsciiDoc (pandoc)
build-antora.js                 # AsciiDoc → Antora pages
verify-links.js                 # link/anchor checker
```

## Notes

- **Generated files.** Everything under `antora/modules` and
  `destination` is regenerated by the build; edit the source DOCX instead of
  editing them by hand.
- **Yarn, not npm.** Dependencies are installed with Yarn Classic and locked
  in `yarn.lock`; there is no `package-lock.json`. Running `npm install` would
  recreate one and drift from the committed lockfile.
- **Git repository required.** Antora only accepts a content source that lives
  in a git repository, which is why this project is a git repo. The playbook
  uses `branches: HEAD`, so uncommitted changes are picked up automatically (Antora's "author mode").
- **Heading IDs.** The playbook sets `idprefix: ''` and `idseparator: '-'` so
  that HTML anchors match the slugs generated by `build-antora.js`. Changing
  these would break the internal links.
- **Section numbering.** The chapter numbers from the original Word document
  (1-8) are taken from the table of contents that pandoc leaves in the converted
  file. They are added only to the entries in `nav.adoc`; page titles stay
  unnumbered, and the numbers appear as a separate prefix in the page file
  names (`04_dekomposition-der-anwendung.adoc`). The sections *within* a page
  are numbered automatically by Asciidoctor's `sectnums` attribute, which
  restarts at 1 for every page, so a page's first section is `1`, its
  subsections are `1.1`, `1.2`, and the next section is `2`.
- **Cross-references.** Links that pointed at Word bookmarks (`_Toc…`/`_Ref…`)
  or at figure captions cannot be resolved after conversion and are reduced to
  their plain link text. Figure references are first renumbered to the figure's
  page-local number.
- **Figure and table captions.** Figures are numbered by Asciidoctor per page,
  restarting at 1 for every chapter page (like section numbering). Because the
  body text still carries Word's document-wide figure numbers, the generator
  reads the `Abbildungsverzeichnis` and rewrites every figure reference to the
  figure's page-local number. Table captions use `table-caption: Tabelle`;
  Word's own `Tabelle :` label is stripped during conversion.
- **Reference links.** Bracketed document references such as `[SI-ARCH]` are
  linked to the matching entry in the document's `Referenzen` table. The table
  rows get stable `ref-…` anchors, and a front-matter `Referenzen` section is
  published as its own page so those links have a target.
