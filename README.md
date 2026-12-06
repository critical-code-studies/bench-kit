# bench-kit

**Author:** David M. Berry  
**Version:** 1.9.16  
**Site:** <https://critical-code-studies.github.io/bench-kit/>, what the kit is, with the benches built on it (from `docs/`)  
**DOI:** [10.5281/zenodo.23715201](https://doi.org/10.5281/zenodo.23715201), every release (archived on Zenodo from each GitHub Release); 0.84.0 is [10.5281/zenodo.23715202](https://doi.org/10.5281/zenodo.23715202)

Shared modules for the critical code studies research benches: the [SHRDLU](https://critical-code-studies.github.io/SHRDLU/research/) and [Spacewar!](https://spacewar1962.github.io/spacewar/research/) benches, and those to come. Plain browser JavaScript and CSS, no build step.

<p>
<a href="docs/img/book-melville-lines.jpg"><img src="docs/img/book-melville-lines.jpg" width="32%" alt="The Melville bench's Book: lines of the manuscript's text selected, and their bands lit on the leaf's image"></a>
<a href="docs/img/book-kuki-highlight.jpg"><img src="docs/img/book-kuki-highlight.jpg" width="32%" alt="The Kuki bench's Pages view: a sentence of the translation held, and its columns filled on the 1948 page"></a>
<a href="docs/img/library-covers.jpg"><img src="docs/img/library-covers.jpg" width="32%" alt="The Library on the ELIZA bench: key works as covers on a shelf"></a>
</p>

Book on the Melville bench, Book on the Kuki bench, and the Library on the ELIZA bench; each opens at full size. The [site](https://critical-code-studies.github.io/bench-kit/) has more, with their sources.

## What is here

| File | What it does |
|---|---|
| `base.js` | The foundation, loaded first: the `SW` object and its helpers (`SW.$`, `SW.el`, `SW.esc`, dates, `SW.store` under the bench's prefix, `SW.on`/`SW.emit`, `SW.toast`), the side panel, popovers, dialogs closed from their backdrop, sorting tables, sharing and copying, the address bar's query, Developer mode, ghost matching, an annotation's earlier wordings and the figures packed into it (`SW.markRE` reads its hidden marks).; `SW.flip`, a two-state switch for a toolbar (the state shown, a click for the other, kept for the bench). |
| `md.js` | Rich text in annotations: Markdown shown and as plain text, rich text back to Markdown, and the note editor (`SW.mdTools`). |
| `themes.js` | How the bench looks: code text, the hands written into the text, colour schemes and themes, and figures and documents for export. |
| `shell.js` | The bench's frame, loaded last: start-up, the version picker, the tabs and the views drawn in them, the colour theme, the top bar's buttons, and what a link asks for (`?v=`, `&tab=`, `&l=`, `&b=`, `&a=`, `&code=`, `&help=`, `&tour=`, `&join=`, `&tr=`). `SW.setTab`, `SW.select`, `SW.forget`, `SW.setTheme`, `SW.markTabs`, `SW.help(name)`. The bench's parts from `SW.BENCH.shell`. |
| `menus.js` | The drop-down menus in the tab row: File ▾, Versions ▾ and Help ▾, and the bench's own (lenses, graphics), from `SW.BENCH.menus`; a bench's own links at the foot of Versions ▾ or File ▾ (`menus.links: { versions: [{ label, text, href }] }`, each opened in a new tab); Read as a plain tab; File ▾ ▸ Open a version… (⌘O), the versions and their files in a chooser (`SW.openVersion()`). |
| `version.js` | Versions ▸ This version (the view `about`): a version's record, its place in the variorum, its annotations and build log, the bin, every annotation on every version; the bench's own rows from `SW.BENCH.version`. |
| `versionlist.js` | A bench's list of versions from its records (`js/versions.js`): each version's link, its descent (parent, witness, also, influence), the chain to any version, the lines of descent, and loading a version's files (`SWVersionList`, in the browser and Node). |
| `builds.js` | A bench's texts fetched and built, the unit every view reads: `SW.fetchText`, `SW.fetchBytes`, `SW.build(id, extra)` (cached), `SW.current()`, `SW.openAt(vid, a)`, `SW.docMeta(b)`, `SW.oct`. The bench says how a version is read: `SW.builds({ read, split, key, meta })` in its `js/core.js`. |
| `refs.js` | References to the sources (`SW.refOf`, `SW.refText`, `SW.refTag`, `SW.cite`, `SW.nparts`), the files on GitHub (`SW.sourceURL`, `SW.sourceLink`, `SW.permalinkOf`), and their SWHIDs (`SW.swhidOf`, `SW.swhidCite`, `SW.swhidList`, `SW.swhidTiny`, `SW.filesOf`, `SW.ownFilesOf`), from `SW.BENCH.refs`. |
| `about.js` | The About box (`SW.about.open()`): name, author, version and release date (the `bench-date` meta), purpose, tech stack, the kit, what is inside, sources, the catalogue of versions, code and citation, with the welcome tour; the bench's rows from `SW.BENCH.about`. |
| `paratexts.js` | The Paratexts tab: a private GitHub repository of scans, documents, recordings and links (a PDF drawn a page at a time by Mozilla's PDF.js, fetched from cdnjs the first time one is opened, to zoom and move as a picture is), read and written with each member's own token; collections, Dublin Core, CSL-JSON, RIS and oai_dc export, ratings, comments, side by side, zoom, codes (P-XXXXX). The list's filters are built from what the catalogue holds: Type and Language appear only once there is something to choose between, so a bench gains the Language filter, unannounced, when its second language arrives. |
| `graphics.js` | The Graphics tab: pictures of the program, one at a time, chosen from the view's heading and from Graphics ▾ in the tab row (in groups, two columns); `&g=` in a link; an animation stopped when another graphic is chosen; an export where the picture gives one. `SW.setGraphic(id)`, `SW.openGraphic(id)`, `SW.gfxItem()`, `SW.graphics.render()`. The pictures are the bench's, from `SW.BENCH.graphics` (hooks, below). |
| `lenses.js` | The Analyse view: lenses on a version, each a set of cards with its own export and a stable number; a second mode across the versions where the bench gives one; the lens menus in the tab row (Text ▾, Program ▾ …) and the Versions items that open a lens; the Functional overview and a name's history as lenses. `SW.openLens(n)`, `SW.setLens(n)` (a link's `&lens=`), `SW.anLens()`, `SW.anLensName()`, `SW.lenses.render()`, and the cards' parts `SW.lenses.card(title, lede)`, `wide`, `bars`, `expMenu`. The lenses themselves are the bench's, from `SW.BENCH.lenses` (hooks, below). |
| `helppages.js` | Three Help pages from the bench's data: Referencing and versions (`SW.refHelp`, `SW.refList`: the form of reference, the versions and ports, to copy or export with their SWHIDs), What you should read (`SW.readingHelp`), and Reconstruction cards (`SW.cardsHelp`, `SW.cardsOne(vid)`, `SW.cardHTML(v, { about })`: what the bench does to each version to read and run it, to copy, export as Word, Markdown, PNG or SVG, or keep in My notes). From `SW.BENCH.refHelp`, `reading` and `cards`. |
| `guides.js` | Help guides (Paratexts; Codes, links and sharing) in a box over the bench, and `SW.guideAdd(name, [title, sections])` for a bench's own. |
| `paratexts.css` | Their styles, using the bench's colour tokens. |
| `implementations.js` | The Implementations tab: a public catalogue of a program's implementations (ports, translations, reimplementations, their tapes and disks), each with its descent, features, status and paratexts; List, Read, Tree, Matrix and Compare (Lisp by definition through `lispdefs.js`); I-codes open through Go to a code (`SW.implementations.open`). See Implementations below. |
| `implementations.css` | Its styles, scoped to the view, on the bench's colour tokens. |
| `book.js` | Book: a version's text set as a page from the document its reader gives (`b.doc`), and the way from one version to another: the texts in a row, a version's states as one text with a slider through its stages, a second text facing the first at the same page, the page's image beside its text; a selection is the version's lines, so annotations are shared with Read (`SW.book` holds the pure parts). |
| `book.css` | Its styles, on the bench's colour tokens. |
| `topics.js` | Topic models of a bench's texts (`SW.topics`) and the Topics tab, for a bench that sets `topics` and loads `mallette.js` (MALLET's topic model in JavaScript, the same model as MALLET's for the same documents and seed). The engine (`prepare`, `train`, `file`, `check`, `compare`) runs in node too, for `tools/topics.js`. The tab's parts: the models (the bench's and the reader's own, run in the page in a Web Worker, kept, exported and imported; a warning when the text has changed), the topics, documents and topics, a topic through the text, a word's and a document's topics, a selection's topics (🧩 Topics in Read and Book), across the stages, and steadiness across seeds; Help ▸ Topic models. Topics are compared by the cosine of their word probabilities, at a threshold calibrated from the seed check. |
| `mallette.js`, `mallette-worker.js` | mallette (github.com/Computational-Hermeneutics/mallette, Apache License 2.0; notice in `docs/mallette-NOTICE.txt`), a copy of a release recorded in `docs/mallette.json` and set by `tools/mallette-update.js`; never changed in the kit. |
| `wordcloud.js` | Word clouds for a bench's lenses (`SW.wordcloud`), on the layout of Andreas Mueller's word_cloud (MIT): words largest first, each at a place drawn at random among those where it touches no ink, so small words settle into the gaps of large ones; or outwards from the middle. SVG on the theme's tokens, each word a `<text data-w>` for a click; sizes by count (square root, log, linear, or word_cloud's relative scaling), upright words, a shape from `SW.wordcloud.SHAPES` (rectangle, square, oval, circle, diamond, hexagon, triangle, heart) or a mask, and a layout kept from step to step. Looks (`SW.wordcloud.LOOKS`: Oval, the default, Classic, Ink on paper, Poster, Typewriter, Heart) set every format option at once, and `SW.wordcloud.control()` gives a lens one Look menu and ⚙, a pop-over with the details, in one line of its toolbar. Its styles are in `kit.css` (`.wc-cloud`). |
| `library.js` | The Library tab (`SW.library`), for a bench that sets `library`: the secondary literature on the project, as covers on a shelf or a list, in an order the reader picks, with a search and filters, each opening in a box over the bench. A public shelf held in the bench's own repository, and a private shelf in the group's private repository, opened with a member's token. |
| `images.js` | The Images tab (`SW.images`), for a bench that sets `images`: page scans that zoom through a library's IIIF tiles, and figures in print and original form with labels drawn from data, each to its region on the page, exported as PNG or SVG. |
| `folder.js` | File ▾ ▸ Open a folder (`SW.folder`), for a bench that sets `folder`: a working copy on this computer read in place of the published files, without a token. |
| `vt-reader.js` | A translation laid out by the vector translation method (`SWVT`; node and the browser): lines, page and image markers, sections, notes, Book's document, the glossary, change lists, figures, OCR. |
| `vt-views.js` | A translation bench's Glossary, Changes and Search views (`SW.vt`), on `vt-reader.js`. |
| `vt-edit.js` | Edit, a translation bench's working view in Read's place: the page's image beside the text, locked until its padlock is clicked, undo and redo kept, a save a change list for `vt_apply` |
| `export.js` | Word (.docx), Markdown and file downloads (`root.SWExport`). |
| `tray.js` | My notes: notes, figures and excerpts gathered for writing, shared to Findings, exported; backup and restore of the bench. |
| `figures.js` | Figures of code and of the screen, as SVG and PNG; `SW.beam(s)`, a display intensity as an opacity (a bench may set its own). |
| `stemma.js` | The stemma of the bench's versions, from `SWVersions`. |
| `edition.js` | A reading edition of a version, to read, print or save as Word. |
| `tours.js` | The guided tour; its stops are the bench's (`SW.BENCH.tours`). |
| `initials.js` | The box that asks for initials (two to four letters) when something is to be signed: `SW.askInitials(why)`, `SW.withInitials(why)`. |
| `settings.js` | ⚙ Settings, in tabs (You, Annotations, Paratexts, Display, Developer): `SW.settings.open(tab)`; a bench adds rows with `SW.settings.add({ tab, html, load, check, save })` (`check()` returns what stops Save, or `''`) and a tab with `SW.settings.addTab(id, label, at)`. The bench gives its theme function as `SW.setTheme`. |
| `project.js` | ⚙ Settings ▸ Bench, for a project its user configures (`editable: true`): the name, title, About and citation, references and language set in the page, laid over `config.js` as the page loads and kept in the browser (`bench.settings`). The GitHub locations (`repo`, `base`, `paratexts.org`, `paratexts.repo`, and `refs.repo` where given) are locked once set: Unlock, with a warning, then the new value typed again before Save; each change is logged with the date, initials and old value (`bench.log`), with Put back. `store` and `slug` are not offered. A bench without `editable` is left as `config.js` gives it. Load it straight after `js/config.js`. `SW.project`. |
| `builder.js` | Versions made in the page from files on the user's computer, for an `editable` bench (Stage 1 of the hand-built project): Versions ▾ ▸ Add a version from files (id, label, date, authors, summary, the version it was made from, the files and their roles). The files are kept in the browser's IndexedDB and read through `SW.fileSource` under `local/<id>/`; the records in its storage (`builder.versions`). A version made here is put in the list with `SWVersions.add`, so every view reads it, and runs a line of descent on where its parent is that line's tip (or the line it names). Load it after `kit/project.js`, before `kit/shell.js`. `SW.builder`. |
| `projectfile.js` | A hand-built project as one file, for an `editable` bench with `builder.js` (Stage 2): Versions ▾ ▸ Save the project to a file (its versions made in the page with their files, the bench's settings and their log, drafts, My notes; never tokens), Open a project or .ccs file (opening adds: a version already here is left out and named, a locked GitHub location is not changed, drafts and notes are kept), and, where `SW.BENCH.samples` is set, Open a sample, read from CCS Workbench Classic's public repository at the tag it names (`true`: `pre-bench-kit`). A CCS-WB session (`.ccs`) becomes one version: its files in their folders, its line annotations drafts on their lines tagged `type:<type>` with their replies, signed as in the session (CCS where it names no one); its AI conversation is not brought in. Load it after `kit/builder.js`. `SW.projectFile`. |
| `mending.js` | Repairs to versions made in the page, after the principles for digital ruins (Berry 2025), for an `editable` bench (Stage 3): a selection in Read ▸ ◆ Repair takes how the lines are to be read, the mend (hibi Corrected, yobitsugi Supplied, kake Remade), a title, why and the evidence, signed and dated, kept as a record (`builder.repairs`); the held file is never changed. Read marks the repaired lines in gold through `kintsugi.js` (Take out and Why on the repairs bar), and Flatten makes a new version, derived from the held one, with the repairs applied. Repairs travel in the project file. Load it after `kit/kintsugi.js` and `kit/builder.js`, before the bench's `js/read.js`; Read uses it where the bench gives no repairs of its own. `SW.mending`. |
| `bench.css` | The styles every bench shares: the frame (top bar, tabs, views, dialogs, menus, the side panel) and the kit's views. Loaded before `themes.css` and the bench's own `css/research.css`, which sets the bench's default colours (the custom properties on `:root`) and its own parts, and can override any rule here. |
| `themes.css` | The colour themes offered in Settings (listing paper, white, sepia, green and amber terminal, high contrast) as sets of custom properties, with the type, the menus' panel, the gold of repairs (`--kin`, `--kin-bg`), the annotation marks and the genealogy figures' colour schemes. A bench changes a token of a theme by repeating its selector in `css/research.css` (Spacewar sets its own accent: `--amber`, `--hl`, `--noted-bg`). |
| `kit.css` | Styles for the kit's own parts: the initials box, Settings, the About box, tracings, the Functional overview. |
| `functional.js` | A Functional overview of a version: where the program starts and what it calls, start-up, the parts of the program and the calls between them, read from the source; with a second mode, Recorded run, where the bench can run its program. `SW.functionalOverview.render(b, el, { inline })`, or the view `functional` on a page with `#view-functional`. Its hooks: below. |
| `findings.js` | Findings: the bench's own (from `SW.BENCH.findings`) and the group's, by category and importance, with the bench's checks (`SW.findings.addCheck`). |
| `compare.js` | Collate (Versions ▸ Collate; `compare` in links and settings: two versions: text, the bench's second mode, routines, and by function where both are Lisp) and Genealogy (stemma, flow with forks, tree, lineage). The second mode is the bench's (`SW.BENCH.compareDefs`). |
| `lispdefs.js` | Lisp texts compared by definition, for Collate's By function and for a bench's own use (`root.SWLispDefs`; `module.exports` in Node). A reader for each dialect: `bbn` (BBN-LISP: `%` escapes, `[` `]` super-parentheses, `'` a letter), `interlisp` (as `bbn`, with `'` as QUOTE at the start of an atom and a letter inside one, and a pretty-printed file's font changes left out), `pdp6` (MIT PDP-6 Lisp of the 1960s: `/` escapes, `;` and `'` letters), `maclisp` (Maclisp, Stanford Lisp 1.6, Franz Lisp: `/`, `;` comments, `\|…\|`), `cl` (Common Lisp). Top-level forms are split into definitions by name (DEFINEQ, DEFPROP … EXPR, FEXPR or MACRO, DEFUN, DEFMACRO, DE, DF, DM; Micro-Planner theorems; SHRDLU's PDEFINE and DEFS; DEFLIST, Interlisp's PUTPROPS and Cosell's RPLQQ as properties; Common Lisp's DEFVAR, DEFSTRUCT, DEFMETHOD), tokenised without parentheses and with case folded, and two texts matched by name: identical, changed (with a similarity), only in A, only in B. A form still open where the next definition begins at the margin is closed there and marked unbalanced, so a damaged copy does not swallow what follows. `detect`, `read`, `forms`, `defs`, `compare`, `similarity`; see the head of the file. No dependence on the rest of the kit. |
| `genealogy.js` | The genealogy engine: matching, matrix, tree, flows, forks, drawing. The text's language comes from an adapter. |
| `lang-plain.js` | A language adapter for any source text: the comment mark (`SW.BENCH.comment`), the pattern for a routine's first line (`SW.BENCH.routine`), case folding (`SW.BENCH.caseFold`). The template's. |
| `lang-macro.js`, `lang-maclisp.js` | Language adapters for genealogy and compare: how a line divides into labels, code and comment, its normalised form, titles, routines and sections. PDP-1 MACRO (Spacewar!), MacLisp (SHRDLU). A new language adds `lang-<name>.js` registering `SWLang[name]`. |
| `lang-mad.js` | MAD with SLIP (CTSS, the IBM 7094), FAP (the 7094's assembler) and the ELIZA scripts written for them, for genealogy, compare and a bench's Read: a card's label, remark (R in column 11, 12 or 13), continuation and sequence number; a deck's head, MAD or FAP; a FAP card's label, operation and address (`parseFap`, `fapTokens`); MAD's keywords whole and short (W'R, T'O), `$text$`, dotted relations, `NAME.(…)` calls (`tokens`); a script's lists, comments, `=` references and `/` classes (`scriptTokens`). A routine is a deck, an internal function or a script's keyword entry. A file not named `.mad` is read as a script. From the ELIZA bench; `SW.BENCH.lang = 'mad'`. |
| `tracings.js` | Naming and colour-marking the parts of a program in a view (blocks and routines, functions), kept per version in this browser, and tracings: sets of names and marks shared with the crew through the annotation group, opened read-only (Keep as mine, Link, ✕). `SW.tracings({ ns, render, open, link, hint })`. The bench reads `&tr=` into `SW.state.trace`. |
| `read.js` | Read: a version's files line by line, with the group's annotations (`readnotes.js`), a search, the file picker, the View options and filters, ↶ ↷, the Key, the pop-up on a name (`SW.symbolRefs` lists where a name is defined and used), the side panel of a line's annotations and the export. `var ctx = SW.readView(H)` in the bench's `js/read.js`, with what is the bench's (hooks, below). |
| `catalogue.js` | A catalogue of what is known to have existed, held here or not (`SW.BENCH.catalogue`): a table with a search, filters, sorting and named subsets, each entry linked to the versions the bench holds of it, and a column for whether an entry is in the source the catalogue follows. A subset can turn the genealogy's flow to its line and, with `layers.js`, narrow Read ▾. See the head of `catalogue.js`. |
| `layers.js` | Code in layers, for a bench whose texts run on or call others (`SW.BENCH.layers`: ELIZA's scripts run on ELIZA, which calls SLIP): the version chosen in each layer, names looked up down the layers, Read ▾ listing each layer and its versions (with a layer's own items, `more`, and the bench's choice of them, `shown`), ◀ ▶ through where Read has been (`SW.nav`), the breadcrumb, and the words of a layer that the layer below acts on (`forms`). Loaded after the bench's `main.js`, before `shell.js`; a bench without `layers` is left as it is. |
| `kintsugi.js` | The repairs in Read, in gold, after kintsugi (Berry 2025), for a bench that reads a version otherwise than it is held: the ◆ ‹ › stepper, the repairs bar (the list, Only the repaired lines, My notes, Copy, the cards, what the marks mean), View ▸ Repairs (gold), and the squiggle under a repaired line. `SW.kintsugi(cfg)` gives `SW.readView` its `repairs`; `SW.kintsugi.wrapChars`, `diffSpan`, `squiggle`, `measure` for the bench's marks (hooks, below). |
| `readnotes.js` | Annotations in Read: threads under their lines or as cards in the margin, ghosts from other versions, the code an annotation is attached to, how notes show (with a live refresh), the selection's bar and pop, citations and links, the listing as a document, moving an annotation by dragging. `var K = SW.readNotes({ view, R, opts, isMine, showsTape, filtering, keptLines, tapeInfo, kinBar, selActs })` in the bench's `read.js`; `K.set({ build })` and `K.set({ notes })` as they change. |
| `notes.js` | Shared annotation through the bench's Hypothesis group: annotations, replies, reactions, drafts, the bin, links between annotations, codes, What's new, copies kept from ghosts (`from`), tracings, the joining guide, Help ▸ Advanced annotation. Tags carry the bench's prefix (`SW.BENCH.tag`). |
| `config.example.js` | The settings a bench gives the kit. |

## Using it in a bench

A new bench starts from [bench-template](https://github.com/critical-code-studies/bench-template), which has the kit in place and runs on an invented example.

The kit goes in as a git submodule at `research/kit/`:

```
git submodule add https://github.com/critical-code-studies/bench-kit research/kit
```

`index.html` loads the version list first (`kit/versionlist.js`, then the bench's `js/versions.js`, which sets `root.SWVersions`), then `kit/base.js`, then the bench's `config.js`, `kit/md.js`, `kit/themes.js`, `kit/refs.js` and `kit/builds.js`, then the bench's own `core.js` (how it reads its texts: `SW.builds({ read … })`, `SW.parseLine`, `SW.lineKey` …), then the rest of the kit and the bench's views, and last the bench's `main.js` (its parts of the frame) and `kit/shell.js`:

```html
<link rel="stylesheet" href="kit/bench.css?v=…">
<link rel="stylesheet" href="kit/themes.css?v=…">
<link rel="stylesheet" href="css/research.css?v=…">
<link rel="stylesheet" href="kit/paratexts.css?v=…">
<link rel="stylesheet" href="kit/kit.css?v=…">
<script src="kit/versionlist.js?v=…"></script>
<script src="js/versions.js?v=…"></script>
<script src="kit/base.js?v=…"></script>
<script src="js/config.js?v=…"></script>
<script src="kit/project.js?v=…"></script>   <!-- only for a project its user configures (editable: true) -->
<script src="kit/builder.js?v=…"></script>   <!-- and with it, versions made from files in the page -->
<script src="kit/projectfile.js?v=…"></script>   <!-- and the project saved and opened as a file, .ccs and samples -->
<script src="kit/kintsugi.js?v=…"></script>
<script src="kit/mending.js?v=…"></script>   <!-- and repairs to versions made here -->
<script src="kit/md.js?v=…"></script>
<script src="kit/themes.js?v=…"></script>
<script src="kit/refs.js?v=…"></script>
<script src="kit/builds.js?v=…"></script>
<script src="js/core.js?v=…"></script>
<script src="kit/initials.js?v=…"></script>
<script src="kit/settings.js?v=…"></script>
…
<script src="kit/paratexts.js?v=…"></script>
<script src="kit/guides.js?v=…"></script>
<script src="kit/helppages.js?v=…"></script>
<script src="kit/about.js?v=…"></script>
<script src="js/main.js?v=…"></script>
<script src="kit/shell.js?v=…"></script>
```

Each kit module takes the place of the bench file of the same name (`js/tray.js` becomes `kit/tray.js`, and so on), in the same position. The bench's tour stops go in its own `js/tour.js`, loaded before `kit/tours.js`.

To take a newer kit: `git submodule update --remote research/kit`, test, and commit the new pointer. A clone needs `git clone --recurse-submodules` (or `git submodule update --init`). GitHub Pages fetches public submodules when it builds.

## What a bench provides

**Versions** (`js/versions.js`, `root.SWVersions`): `VERSIONS` (each `{ id, label, date, sort, authors, fork, status, medium, summary, build: [{ src, role }], parent, witnessOf, also, influence }`; `role` is `program`, `support`, `doc` or `text` (a witness read and compared as plain text: a transcript, a conversation, a log); a lost version has no `build`), `byId(id)`, `load(v, fetchText)`, `SRC` (where the sources are), `LINES` (lines of descent: `{ id, label, tip, ids }`; a line may give `ids` itself, in order, in place of `tip` where no descent is known), `ancestry(id)`, `DIALECTS`, `TRANSFORMS`. These come from `kit/versionlist.js`, which the bench gives its records: `SWVersionList({ versions, src, dialects, transforms, parent, witness, also, influence, lines, load, findTitle, extra })`, with `parent` and `witness` as `{ id: id }`, `also` and `influence` as `{ id: [id] }`, and `load` and `findTitle` only where the bench reads its files otherwise; `SWVersionList.files(dir, list)` makes a version's `build`. In Node the bench's `js/versions.js` requires `../kit/versionlist.js`.

**Builds** (`SW.build(id)`, a promise; `kit/builds.js` fetches and caches them, the bench's `js/core.js` reads them through `SW.builds({ read(v, L, extra), split, key(v, extra), meta(b) })`): `{ v, parts: [{ src, role, raw }], lines: [[{ p, n, raw, norm }] per file], errorsAt: { 'p:n': [...] }, kind: { 'p:n': 'def' | 'com' | … }, asm }` (`asm` is null where the bench neither assembles nor indexes; Read, the edition and the figures show addresses and words where it holds `byLine`).

**Functions** the kit calls (the bench's `js/core.js`): `SW.parseLine(raw)` (`{ labels, loc, code, comment }`), `SW.lineKey`, and `SW.REF` (the versions' short names, where `SW.BENCH.refs.names` does not give them). The references, the frame (`SW.select`, `SW.setTab`, `SW.forget`, `SW.setTheme`) and the menus are the kit's. Used where present: `SW.anLens`, `SW.anLensName`, `SW.openLens`, `SW.openGraphic`, `SW.gfxItem`, `SW.gzQuery`, `SW.tape`, `SW.beam`. `SW.views.read` (the bench's Read) gives `build`, `goto`, and through `readnotes.js` `notesMenu` and `listingDoc`.

**State** (`SW.state`): `v` (the version open), `tab`, `sel` (`{ p, n0, n1 }`), `b` (Collate's other version), `trace` (a tracing to open, from `?tr=`).

**The page** (`index.html`): `#bench-ver`, `#status`, `#btn-settings`, `#btn-news` with `#news-n`, and a section for each of the kit's views: `#view-compare`, `#view-genealogy`, `#view-findings`, `#view-notes`, `#view-paratexts`, `#view-functional` (optional). The bench's Read makes `#rd-selbar` and `#rd-notes-mode`. The kit makes the side panel (`#drawer`), the annotate dialog (`#dlg-note`, its tags' example from `SW.BENCH.tagsHint`) and the toast (`#toast`), after the page's `<main>`, and its own dialogs (Settings, About, initials, figures, findings). The template's `index.html` has all of these.

## The settings (`SW.BENCH`, the bench's `js/config.js`)

The bench and its files:

```js
SW.BENCH = {
  name: 'SHRDLU',                    // as in "the SHRDLU research bench"
  title: 'SHRDLU Research Bench',    // the page and the About box
  slug: 'shrdlu',                    // file names of exports and backups
  store: 'shbench.',                 // the prefix of the bench's keys in localStorage (SW.store)
  editable: false,                   // true: its user sets these in Settings ▸ Bench (kit/project.js)
  beside: false,                     // Read without Beside (another file of the version read beside the one chosen)
  fileMenu: false,                   // no File ▾ (by default it is before Read: the project's own items, menus.file, and Back up and Restore)
  readMenu: true,                    // keep Read ▾ (the versions in a menu) in place of a plain Read tab and File ▾ ▸ Open a version…
  menusOff: ['paratexts', 'help:sitemap', 'text:6'],   // left out of the tab row: a menu or tab by name, one item as 'menu:pick' (fileMenu: false is menusOff: ['file'])
  annotationTypes: true,             // types an annotation may be given: true for CCS Workbench's six, or [[id, label, what for]]; none by default
  samples: true,                     // Versions ▸ Open a sample (kit/projectfile.js): true, or the tag of CCS-WB Classic to read them at
  group: '',                         // the Hypothesis group's ID, as it appears after /groups/ in its link
  relation: 'SHRDLU, ',              // put before a version's label in Dublin Core relation
  topShare: false,                   // the bench has a share button in its top bar
  tag: 'sh:',                        // the prefix its tags had before bench-kit 0.5.0 (still read; new tags are bk:). A new bench: 'bk:'
  // the bench template's core.js also reads base (SW.BASE_URI), repo, ref, refPrefix, forks, start
};
```

| Setting | Read by | What it is |
|---|---|---|
| `about` | `about.js`, `tools/release.js` | `card` (the bench's preview card, below: `{ title, description, image, alt, site }`, or `false`). The About box's own rows: `icon` (HTML), `cite: { authors, title }` (Cite as: the project's leads as cited, such as `Berry, D. M. and Jonik, M.`, and the title; by default `citeAuthor` or `author`, and the bench's title), `author` and `citeAuthor` (the box has no Author row, the kit's author being on its repository), `project` (HTML, the first row: the project and its leads), `purpose`, `techMore`, `inside`, `sources` (HTML), `code` (the repository), `catalogue: { skip: [ids], held: 'held as source' }`, `doi` (the DOI of every version, Zenodo's concept DOI: a DOI row, and Cite as ends with it in place of the bench's address) `doiVersion` (this release's own, shown in the row) and `doiBadge` (Zenodo's badge for the repository, `https://zenodo.org/badge/<GitHub repository id>.svg`, shown in the row and linked to the DOI). |
| `theme` | `themes.js`, `shell.js` | The default colour theme's `label` and `note`; `start`: the theme on a first visit (`paper`, say), in place of the bench's own. A reader's choice is kept. |
| `accent` | `themes.js` | `{ dark, light }`: the accent of figures exported on black and on white. |
| `hands` | `themes.js`, `compare.js` | People named in the text: `[{ k, who, re, colour }]`. |
| `figureNum` | `figures.js` | Numbers in figures, by figure theme: `{ print, paper, phosphor }`. |
| `settings` | `settings.js` | Texts in ⚙ Settings: `tour`, `groupHint` (HTML), `groupPlaceholder`, `themeHint`. |
| `joinCard` | `notes.js` | HTML at the top of the joining guide. |
| `tagsHint` | `shell.js` | Examples of tags, shown in the annotate dialog's Tags field. |
| `annoHelp` | `notes.js` | The worked examples in Help ▸ Advanced annotation: `manual`, `manualName`, `start`, `search`, `refA`, `refB`, `noteA`, `noteB`, `quoteA`, `boxA`, `boxB`, `tryText`, `code`, `caption`. |
| `freshness` | `shell.js` | `false` to stop the bar that offers to reload when a newer release is live. |
| `textNote` | `genealogy.js` | The mark that opens a transcriber's note in a part read as text (role `text`), set aside from the comparisons: `';'` on the ELIZA bench. |
| `catalogue` | `catalogue.js` | `{ view, store, title, intro, foot, noun, rows, key, held, columns, search, facets, source, heldLabel, extra, subsets }`: see the head of `catalogue.js`. |
| `layers` | `layers.js` | `{ list: [{ id, label, below, relation, start, more, note }], forms, pick(p), shown(id, versions) }`: the layers, top first, and how Read ▾ lists them; see the head of `layers.js`. |
| `paratexts` | `paratexts.js`, `guides.js`, `settings.js` | `{ org, repo, cache, tokenName, words }` (`words`: `{ one, many }`, the collection's name in the bench's text; Paratexts if not given): the private repository of scans and documents, the name of the browser cache, and the name given to members' GitHub tokens (by default "<name> research bench"). | `genres`: [[group, [[id, label, DCMI, CSL, RIS]]]], a bench's own types of item, added to the kit's.
| `topics` | `topics.js` | `{ documents(o), sets, source(), models, stopwords, label }`: `documents(o)` a promise of the bench's documents (`[{ id, label, tokens, meta }]`, ids the same from build to build) for `o.set` and its choice; `sets` `[{ id, label, param, choices() }]` the documents a reader may model; `source()` `{ bench, sources: [{ name, repo, commit }] }`, recorded in each model so the tab can say when the text has changed; `models` `[{ id, name, url, note }]` the models the bench publishes (written by `tools/topics.js`). Optional: `open(doc)` a document's text in the bench (else its meta's `v`, `from`, `to`), `tokens(text)` a passage's words as its documents have them. `menusOff: ['topics']` leaves the tab out. |
| `library` | `library.js` | `true` (the manifest at `library/library.json`), or `{ url, label, intro, items, load, private: { org, repo }, view, order, size, keywordsSkip, card: { title, description, image } }`. The drawer view is the Zettelkasten (slip box), named after Niklas Luhmann's: its **Keyword index** goes in by a keyword (a subject, an author of two works, a word two titles share), which gives up to four cards, and on from each card by what it refers to, with the pair of cards as a picture or a PDF and the thread to Word, Markdown or My notes (the [Library guide](docs/library.md#the-zettelkasten) has the model and its sources); `keywordsSkip` leaves keywords out of that index (words or regular expressions). `view` is `icons` (the default) or `list`; `size` is `s`, `m` (the default) or `l`, for the covers; `order` is `author` (the default), `title`, `new`, `old`, `kind`, `lang` or `listed`. An entry: `{ id, title, author, contributor, date, kind, lang, in, publisher, pages, doi, extent, citation, note, licence, shelf, file, url, source, tags, thumb, alts }`; `alts` is `[{ label, lang, file, shelf }]`, other forms of the work such as a transcript, each on its own shelf; a citation is built from the record unless `citation` gives one; `file` is a PDF, text, Markdown, HTML, an image, audio or video; `thumb` is an image for its cover, a path from the page or a link; `shelf: 'private'` puts its `file` in the private repository (`paratexts`' unless `private` names another), and a paratext names the entries it answers by `library: [id]` or a tag `library:<id>`. |
| `images` | `images.js` | `true`, or `{ label, map, figures: { url, overlays }, intro, credit, labelsNote, start, held, collections }` (`start: 'pages'`: Pages first, where the bench has figures; `held: { thumb, full }`: the bench's own copies of the page images, paths with `{key}` or `{key3}`, so that nothing is asked of the library): `map` the image map's global (`SWImages`, from `tools/iiif-map.js`); `figures` the records and labels, from `tools/vt-figures.js` or the bench's own ([`docs/figure-labels.md`](docs/figure-labels.md)); `collections`: `[{ url }]` or the objects themselves, each `{ id, label, intro, credit, items: [{ key, n, page, what, thumb, file, zoom, record }] }`, one more part beside Pages and Figures. `file` is the bench's own copy; `zoom` a larger copy elsewhere, asked for with an `<img>` only when the reader zooms past `file`, or null; `credit` shows on the set and in the box. Links: `?tab=images&set=<id>&img=<key>`. |
| `folder` | `folder.js` | `true`, or `{ hint, root }`: `root` a folder within the one chosen that the bench's paths start from. |
| `translation` | `vt-reader.js`, `vt-views.js`, `tools/vt-figures.js` | The translation's descriptor: `versions` (`{ translation, literal, ocr }`, the ids), `page` and `image` (the markers), `body` (`{ from, until }`: the author's text, between the translator's front matter and the apparatus), `glossary` (`{ path, kind, heading, caseSensitive }`; `caseSensitive: true` where a capital keeps two renderings apart, as Ground for 根據 and ground for 理由, so the ⚠ and the counts read the case; an English cell's renderings are separated by `;` or `,`, a description in brackets), `changes`, `ocr`, `side(page)` (the half of a spread a page is on), `figures` (`{ list, overlays }`). `vt-reader.js` lists every field. |
| `textLang` | `textstats.js`, `vt-views.js` | The language of the texts, as a language tag (`ja`), for the word breaker and search. Distinct from `lang`, the code language that names a `lang-*.js` reader. |
| `tokenise` | `textstats.js`, `topics.js` | `(text, textLang) -> [word]`: the bench's own words, in place of runs of letters or the browser's word breaker (`Intl.Segmenter`), which an unspaced script uses by default. |
| `wordcloud` | `wordcloud.js` | `{ looks: { id: [name, format] }, look: id }`: the bench's own word-cloud looks (listed first in the Look menu) and the look a cloud starts with (Oval unless set). A format is `{ colour, font, bold, caps, upright, shape, pad, contrast }`, as in `SW.wordcloud.LOOKS`. |
| `dictionaries` | `dictionary.js` | `[{ id, name, short, url \| base, credit, licence, entryURL, lang, forms }]` (`lang`: other than `en`, the word as written, every prefix of a run in an unspaced script, shards by first character; `forms(word)`: a bench's own forms to try): the dictionaries 📕 **Look up** asks, on words selected in Read and Book (and a lens through `SW.dict`). `url` is one file (`{ kind: 'bench-kit-dictionary', name, source, licence, entries: { word: [{ head, pos, etym, field, senses }] } }`), `base` a folder of shards for a large one (`index.json` and a file to each two first letters). `tools/dict-build.js` makes either, from Webster's 1913 (Project Gutenberg's text), JMdict (jmdict-simplified's JSON) or a JSON list, all of it or only the entries a list of words needs. Settings ▸ Dictionaries turns each off or on. |
| `textstats` | `textstats.js` | `{ stopwords }`: the words the text statistics leave out, in place of the kit's English list (with archaic forms). `SW.textstats` is the engine of a bench's distant-reading lenses: tokens and counts, Dunning's G² and keyness, Mann–Whitney ρ, Burrows's Delta, PCA, logistic regression, MATTR, Heaps, Zipf, Yule's K, hapaxes, sentence lengths and collocates; and its figures (lines, scatter, dispersion, heat, a stepper, an export block), on the theme's tokens. |
| `wordFreq` | `dictionary.js` | `{ url, name, credit }`: word frequencies (`{ kind: 'bench-kit-frequencies', scale: 'zipf', words: { word: n } }`), shown with a word looked up and read by `SW.dict.zipf(word)`. |
| `doc` | `book.js`, `edition.js` | For a bench whose reader gives a document: `stages` (`[{ id, label, note }]`, in order), `unplaced` (`{ code: label }`, changes not yet in a stage), `states` (`{ source, first, last, label }`: versions that are one document read at different stages, shown as one text), `stageHands` (the hands whose revisions the slider follows; a mark with no hand counts with them), `mainHand` (not named in a revision's note), `versions` (the texts Book offers), `chips` (the texts of those that get a chip in Book's row, `[ids]`, or `false` for no row: the others are reached from Compare; without it every text has one), `diplomatic` (versions whose edition raises additions and strikes deletions; by default the source of `states`), `words` (`{ page, all }`), `labels` (names of the marks), `imageCredit` (HTML, shown with a page's image, folded in the enlarged page behind `imageCreditShort`, plain text, or else its first words), `image(pb)` (a page's image from the bench's own files: a URL, or `{ src, large, sharp }`, `sharp` fetched for the enlarged page; otherwise its IIIF service), `trim` (`{ l, t, r, b }`, each a share of the page's width or height: the edges cut from every page's image, such as a scan's colour card and ruler; or a function `(pb) → { l, t, r, b }` or null, for a trim that differs by page; the reader can set one of their own in Settings ▸ Book and go back to the bench's), `folioWord` (names an archive's folio). |
| `implementations` | `implementations.js` | `{ url, base, title, credit, feature: { cell(id, v), cls(v, id), key(id, v) } }`: the catalogue (by default `implementations/catalogue.json`) and the folder of its files, the tab's heading, HTML for its foot (a credit to a collector, say), and how a feature whose value is more than yes or no is shown and compared. A bench without it has no Implementations. |
| `examples` | `paratexts.js`, `guides.js` | Placeholders in the paratext forms: `date`, `archive`, `versions`, `refs`, `publisher`, `finding`. |
| `lang` | `genealogy.js`, `compare.js` | The language of the texts: `macro`, `maclisp`, `plain`, or a bench's own (load `kit/lang-<lang>.js` before `kit/genealogy.js`). With `kit/lispdefs.js` loaded before `kit/compare.js`, Compare offers By function where both versions are Lisp: a version's `lispDialect` (`pdp6`, `maclisp`, `bbn`, `cl`), else its `dialect` or the bench's `lang` where these name a Lisp (`maclisp`, `interlisp`, `bbn-lisp`, `common-lisp` and the like). |
| `comment`, `routine`, `caseFold` | `lang-plain.js`, `functional.js` | For `lang: 'plain'`: the comment mark (a string or a list; `false` or `[]` for none, as in prose; left out, `#`), a regular expression for a routine's first line (its name in the first group), case meaning nothing. |
| `compare` | `compare.js` | `comment` (the comment mark, for the hover), `normalised` (offer the normalised text), `supplied` ([label, hover] of the supplied-files option), `reading` (the word for building versions), `modes` (the modes offered, of `text`, `constants`, `routines` and `functions`; all by default), `comments: false` (no comment filter; also where `comment` is `false` or `[]`). |
| `words` | `themes.js`, `settings.js`, `read.js` | The words for the bench's text where it is not code: `text` (the size toast, "Code text"), `font` (Settings, "Code font"), `source` (Read's column heading, "Source"), `collate` (Collate's line in Versions ▾; by default it names the modes the bench offers). |
| `comparePrefix` | `compare.js` | Before an export's title. |
| `genealogy` | `compare.js`, `menus.js` | `on: true` puts Genealogy in Versions ▾; it is off unless a bench sets this, since its readings need tuning for each bench. `set` (the versions first shown), `line` (the line of descent first shown), `lineNames`. With it off, a link to `tab=genealogy` still opens it. |
| `compareDefs` | `compare.js` | Collate's second mode (hooks, below). |
| `stemma` | `stemma.js` | `root` (the first version, lost or not), `lostBetween`, `skip`, `lostOnTrunk`. |
| `edition` | `edition.js` | The reading edition (hooks, below). |
| `findings`, `findingCats`, `findingsTitle`, `findingsSubtitle`, `findingsIntro`, `findingsSide`, `findingsRecheck` | `findings.js` | The bench's own findings (below), their categories, the view's texts (`findingsIntro` is HTML), the side shown first (`crew` or `bench`), the hover of Check again. Conventionally in `js/findings-data.js`, loaded before the kit. |
| `tours`, `tourOffer` | `tours.js` | The guided tours and the offer made on a first visit (below). Conventionally in `js/tour.js`, loaded before the kit. |
| `forks`, `start` | `shell.js` | The version picker's groups (`[[fork, label]]`, by each version's `fork`) and the version shown first. |
| `readFiles` | `menus.js` | `{ groups: [{ label, note, test, rest }] }`: how File ▾ ▸ Open a version… groups a version's files. `test` is a pattern on a file's name, without its version; `rest` takes what no group's `test` takes. |
| `columns` | `read.js`, `lang-mad.js` | `{ layout, files: [[pattern, layout]], expand, note }`: a fixed-column file read as cards, Read's card lens; `read.js` gives a layout's fields. |
| `marks` | `helppages.js` | `{ uses: { id: text }, add: [[id, …]], note }`: Help's list of the marks in the text, reworded or added to for this bench. |
| `picker` | `shell.js` | `true` puts the version picker, with the version's reference and language, in the top bar (the page holds it as `.pick`, `#pick-a`, `#vref`, `#vlang`). Off by default: the versions are chosen from File ▾ ▸ Open a version… (⌘O), or Versions ▾ where the bench has no File ▾, and Read's file header gives the reference. |
| `shell` | `shell.js` | The bench's parts of the frame (hooks, below). |
| `sitemap` | `menus.js`, `sitemap.js` | Where the bench has a `sitemap.html` (Help ▸ Site map): `true`, or how `tools/sitemap.js` writes it: `site` ([href, label], the project's site), `sitePages` ([[href, label]]), `intro` (HTML), `opens` (what a link opens when it names no version), `files` (a sentence on the files), `lost` (the line for a version with no text), `links` ({ pick: href } for a menu item that opens a page of its own). |
| `menus` | `menus.js` | Versions ▾ and Help ▾, and the bench's own menus (hooks, below). |
| `version` | `version.js` | The bench's rows on This version (hooks, below). |
| `refs` | `refs.js` | `repo` (or `SW.BENCH.repo`), `dir` (the sources' folder in it, `source`), `names` (`{ version id: short name }`), `prefix` (before a version's id without one), `supplied` (a pattern for the roles of supplied files), `refOf(vid, p, n0, n1, nparts)` (where the bench writes references otherwise). |
| `refHelp` | `helppages.js`, `menus.js` | Help ▸ Referencing and versions: `example` (a reference in full), `about` (HTML: what each part is), `letters` (`[[letter, witness]]`), `more` (HTML: shorter forms and the rest), `form` (the form in one line, for the list and the export), `versions: { title, hint, all }` (`all`: lost versions too), `ports: { title, head, fold, hint }` (`head`: names for the five columns of `SW.PORTS`). The versions are `SWVersions`, what each text is `SW.MADE`, the ports `SW.PORTS` (`[ref, name, in, where, date, files, [catalogue label, href]]`). |
| `reading` | `helppages.js`, `menus.js` | Help ▸ What you should read: `intro` (HTML), `groups` (`[[heading, [entry HTML]]]`), `menu` (its line in the Help menu). |
| `graphics` | `graphics.js`, `menus.js`, `shell.js` | The Graphics tab's pictures (hooks, below). |
| `lenses` | `lenses.js`, `menus.js`, `shell.js` | The Analyse view's lenses (hooks, below). |
| `cards` | `helppages.js`, `menus.js` | Help ▸ Reconstruction cards (hooks, below). |
| `entry` | `functional.js` | The routine where the program starts. |
| `functional` | `functional.js` | The Functional overview's hooks (below). |

**Findings** (`findings`): `[{ no, kind, cat, level, title, text, ev }]`; `level` is `key`, `notable` or `minor`; each piece of evidence in `ev` is `{ v, re, label }` (a line found by pattern in a version's text, so it survives renumbering) or `{ v, tab, lens, b, tape, label }` (a view). `findingCats`: `[[id, label, regex]]`, a finding's category being the one whose words it has most of, unless a `cat:` tag sets it.

**Tours** (`tours`): `{ welcome: { title, stops: [{ title, text, v, tab, find, b, lens, graphic, gen, tape, focus }] } }`: each stop's version, view, a pattern for the line to select in Read, Collate's other version, a lens, a graphic, a genealogy view, a tape, and a selector to outline.

## Hooks

**The Functional overview** (`SW.BENCH.functional`, every part optional; by default it reads any language by `routine` and calls as a name followed by `(`):

| Hook | What it gives |
|---|---|
| `analyse(b)` | The bench's reading: `{ rs: [{ name, p, n, calls: [{ name, line, named }] }], load: [[{ n, text, count }] per file], show(r) }`. `named`: quoted or passed, for something else to call (marked ‘, not counted as a call). `load`: what each file runs as it is loaded. `show`: which routines are listed (the rest only call). |
| `entry(b)` | The routine where the program starts, where it differs by version (in place of `entry`). |
| `partOf(b, p)` | `{ id, label, short, colour }`: the part of the program a file belongs to (by default each file is one). |
| `defines(b, ps)` | Text: what the files `ps` define (in place of the list of their routines). |
| `label(b, name)` | HTML for a routine's name (a reader's own name for it, a mark). |
| `fileLabel(b, p)` | How a file is named, where several parts of a build share a file name. |
| `word` | What a routine is called (`function`). |
| `startTitle`, `startLede(b, e)` | The first card's title and text. |
| `loadTitle`, `startUpLede` | The start-up card's column for load and its text. |
| `note(b)` | HTML under the start, for what the routines alone do not say. |
| `recorded` | `{ label, title, render(b, el) }`: a view of the program running, for a bench that can run it. The overview then has two modes, the recording first, with a switch; `render` returns a function giving its blocks for export, or null. |

A bench drawing it in a lens calls `SW.functionalOverview.render(b, el, { inline: true })` (the cards go into the lens's grid) and puts `SW.functionalOverview.switchEl(redraw)` in the lens's heading. Examples: the SHRDLU bench's `js/functional.js` (MacLisp, from its index) and the Spacewar! bench's (PDP-1 MACRO, from the assembled words, with the recording of `js/overview.js`).

**The graphics** (`SW.BENCH.graphics`; load `kit/graphics.js` before the bench's own): `list` (`[[id, name, text]]`), `groups` (`[[heading, [id]]]`), `start` and `store` (the graphic first shown, and the key it is kept under), `draw` (`{ id: function (b, el, head) }`: draws the graphic into the page under its heading, returning a function that stops it, or `{ stop, blocks }` for an export), `menuOnly` (`[id]`: items of Graphics ▾ the bench opens elsewhere, through `SW.BENCH.menus.pick`), `noSource(b)` (HTML for a version with nothing to draw).

**The lenses** (`SW.BENCH.lenses`; load `kit/lenses.js` before the bench's `js/analyse.js`): `list` (`[[n, name, text]]`), `menus` (`{ menu: [[heading, [n]]] }`: the lenses in each of the tab row's menus, by its `data-menu`; the menu's button is lit when one of them is open), `picks` (`{ pick: n }`: Versions ▾ items that open a lens), `one` (`{ n: function (b, el) }`: draws lens `n` on a version into the grid `el`, returning a function that gives the export's blocks, or null), `across` (`{ n: function (vs, bs, el, redraw) }`: the lens across the versions, offered as a second mode where given; `acrossLabel` names it), `versions()` and `picker(el, redraw)` (the versions read across, and a control to choose them), `history` (`{ n, title(), file() }`: the lens that follows one name through the versions; the bench's `SW.biography(name)` sets the name and calls `SW.openLens(n)`), `functional` (the number of the lens that is the kit's Functional overview), `anySource` (`[n]`: lenses drawn for a version with no text), `noSource(b)` (HTML in place of a lens that needs a text), `skip` (`[n]`: numbers kept for lenses that have moved elsewhere).

**Reconstruction cards** (`SW.BENCH.cards`, for a bench that repairs its texts to read or run them, after Berry 2025): `about` (the principle, in plain text), `kinds` (`{ key: [class, label, note] }`, or a function giving them: the kinds of repair, shown as chips; `legend`, the keys in the dialog's key), `head` (`[[key, label]]`: the columns, from `id`, `kind`, `where`, `what`, `why`, `evidence`, `by`; by default where, kind, what, evidence, by), `rows(v)` (the repairs to version `v`, or a promise of them: `{ id, kind, kindNote, where, title, what, why, evidence, by, mono }`), `note(v)` (plain text before the table), `after(v)` (`{ title, head, rows }`: a table after it, such as the machine the version runs on), `empty`, `subtitle`, `menu`. A card on This version: `after: function (v) { return SW.cardHTML(v, { about: true }); }` in `SW.BENCH.version`.

**The frame** (`SW.BENCH.shell`): `views` (the views in the order of the tabs; each has a section `#view-<name>` and registers `SW.views[name] = { show(b), hide(), enter(b) }`), `alias` (old view names: `{ sky: 'graphics' }`), `redraw` (views drawn again when the theme changes), `lang(v)` (`{ text, title }` beside the picker), `versionTitle` (the window's title names the version), `onSelect(b)`, `onTheme(t)`, `query(q)` (the bench's own parts of a link: a lens, a graphic; may set `q.tab`), `help` (`{ name: fn }`: the bench's Help items, opened from Help ▾ and by `&help=name`).

**The menus** (`SW.BENCH.menus`): `versions` (`[[pick, label, text]]`), `help` (Help ▾: changes to the kit's list, `{ text: { pick: text }, add: [[where, item]], drop: [pick] }`, where an item `[pick, label, text]` goes after the item picked as `where` or first in the group named `where`, and an item given as a pick alone moves the kit's item there; or the whole list, `[[group, [[pick, label, text]]]]`; `SW.helpList()` gives the list as the bench has it), `menu(which)` (HTML for a menu of the bench's own, its items buttons with `data-pick`), `pick(which, p)` (true where the bench has handled the pick: a lens, a graphic, a Versions item that is not a view), `on(which, p)` (whether a Versions item that is not a view is open). A Help pick opens the Help item of that name; a Versions pick that is a view goes to it.

**This version** (`SW.BENCH.version`): `rows(b)` (`[[label, html]]` after Date, Authors, Descends from, Status and Survives as: by default the files and how they are read), `after(v)` (HTML after the record), `cite` (the line "Cite this version" gives, in place of the kit's: a function `(v, { id, label, date, authors, bench, url, ref, accessed })` or a text with `{label}`, `{date}`, `{authors}`, `{bench}`, `{url}`, `{ref}`, `{id}`, `{accessed}` (the day the page is read); the whole line, plain text, `*…*` in italics; nothing given keeps the kit's line), `notesHint` (the text above the version's annotations).

**Collate's second mode** (`SW.BENCH.compareDefs`): `{ label, by, render(el, A, B, h), doc(A, B, r, h) }` (`by`, a phrase for Versions ▾, as `leaf` for "by leaf"); `render` draws the two builds' comparison into `el` and returns `{ crow, mrow, srow }`, `doc` gives the export; `h.vl(b)` names a version. Conventionally `js/compare-defs.js`.

**The reading edition** (`SW.BENCH.edition`): `source(p)` (a note after each source file), `built(b)` (the row saying how the text was read or assembled: `[label, text]`), `layout(raw, pad)` (a line as set on the page), `words` (offer addresses and words), `files` ([label, hover] of the option for support and documentation files).

**A language** (`kit/lang-<name>.js`, registering `root.SWLang[name]`): `normalize(s)`, `parseLine(s)` → `{ labels, code, comment, kind }`, `prepareLine(t, p)`, `stem(src)`, `skipPart(part, opts)`, `routineUnits(text, o, h)`, `sectionUnits(text, o, h)` (`h` gives the genealogy's helpers: `headerStart`, `unitsFromStarts`, `words`, `firstWords`). `lang-plain.js` is the shortest example.

**Read** (`kit/read.js`, loaded after `kit/readnotes.js` and before the bench's `js/read.js`): `SW.readView(H)` takes `hl(raw, b)` (a line highlighted for the bench's language, its names as `<span class="sym" data-s="NAME">`; by default numbers and the comment), `mark(html)` (the highlighted line marked further: control characters, page breaks), `files` (`{ word, info(b), help(info), remember, jump, chips(b, pi), sub(b, pi, t) }`: how the files are named, listed, kept and headed), `errors` (`{ word, title(b) }`: the badge for `b.asm.errors`, opening `SW.asmErrors`), `words(b, L)` and `expand(b, p, n)` (the words a line assembled to, as the Address and Word columns, and what a click on them unfolds), `norm`, `heat` (View ▸ Normalised text and Run heat), `titles` (`{ words, norm, address, word, source }`: their hovers), `rowClass(b, L, k)`, `rowTitle(b, L, k, title)`, `key()`, `symbol(name, b)` (HTML for the pop-up; links with `data-p`/`data-n` go to a line, `data-bio` to `SW.biography`), `selActs()`, `toolbar` (`{ html(b), wire(tb), after(view, b) }`: the bench's own tools at the head of the toolbar, and what goes in it after: a layered bench's ◀ ▶ and breadcrumb), `lost`, `repairs` (`{ nav, view, wire(tb), paint(box, b), click(e, b), bar(), kept(), relayout() }`: the bench's marks on its repairs, with their toolbar, View option and filter), `onShow(b)`. It returns `{ view, opts, R, K, build(), render(), renderListing(), applyFilter(), paintSel(), listingDoc(), selLines(), setWords(on) }`. The template's `js/read.js` is the call alone; SHRDLU's and Spacewar!'s give their languages and their repairs.

**The repairs in Read** (`kit/kintsugi.js`, loaded after `kit/read.js`): `SW.kintsugi(cfg)` takes `stops()` (the repairs to step through, in order: `{ p, n0, n1, chip: { cls, label }, short, name, what, toast, note, id }`), `has()`, `total()`, `paint(box, b, K)` (the bench's marks on the listing just drawn), `click(e, b)`, `extras(cur, ui)` and `act(k, cur, el, on)` (the bar's own buttons, made with `ui.b` and `ui.tg`; `noRedraw`), `others()` and `openOther(id, x, y)` (repairs not in the text, after the stops in the list), `copyLines()`, `about()`, `titles` (`tog`, `next`, `view`, `list(n)`, `listHead(n)`, `others`, `noCurrent`, `keep(ref)`, `copy`), `disableEmpty`. SHRDLU's repairs come from its records, Spacewar!'s from its register of corrected lines; each bench's `js/read.js` has the example.

**Annotations in Read** (`kit/readnotes.js`): `var K = SW.readNotes({ view, R, opts, isMine, showsTape, filtering, keptLines, tapeInfo, kinBar, selActs })` in the bench's `read.js`, then `K.set({ build })` and `K.set({ notes })` as they change; `selActs()` gives buttons of the bench's own for the selection bar (`[[label, fn]]`), `kinBar` the bench's repairs bar.

**Naming, marking and tracings** (`kit/tracings.js`): `SW.tracings({ ns, render, open(t), link(t), hint })` returns the names, marks, pen, tracing tools and their wiring for a view (`ns` prefixes the stored keys).

**Settings rows**: `SW.settings.add({ tab, html, load(), save() })`, before Settings is first opened. **Findings checks**: `SW.findings.addCheck({ title, run(box), doc() })`, run each time the Bench side is shown and exported with it. **Help guides**: `SW.guideAdd(name, [title, sections])`, opened with `SW.guide(name)`.

## Paratext rules

Rules for whoever catalogues into a bench's paratexts repository, by hand or with a script (an accession script, a research agent's records).

### A stub for a missing item

When a source shows that a document, recording, file, program or object existed, and the archive holds no copy of it and no link to a copy, catalogue it as a stub, so the gap is visible and someone can go looking.

1. **Check that it existed.** Read a source that says so: a catalogue or inventory entry, a directory or tape listing, a bibliography, a letter, a report, or the work's own reference to it. Read it yourself, at the page; a secondary account's say-so is a lead, not proof. Something proposed or planned and never made (a memo number reserved and "Never written") is not a stub: record that in the description of the item that says so.
2. **Keep it apart from a located item.** An object in a known catalogue that has not been digitised is located: catalogue it as a link (`kind: "link"`) to its catalogue page, with the holder and reference. A stub is for something no one can currently point to.
3. **The record.** `kind: "missing"`, no `file`, no `url`. Title as the source cites it; date, creator and genre as far as the sources give them. Add an item ▸ Missing makes one in the bench; a script sets `kind: "missing"`.
4. **The description**, in this order:
   - `Provenance found but item not available or missing.` (this line exactly, so stubs can be found by it)
   - What it is, in two to four sentences, from the sources.
   - **Provenance**: every place it is cited, each as the citing item's paratext code with the page (printed and PDF) or the timestamp and a short quotation, for example `Cited in P-XXXXX, p. 132 (PDF p. 133): "…"`. A citing source not in the archive is given as a full reference; better, catalogue it first and cite its code.
   - **Request:**, only when a holder can be asked (see To locate and to request, below).
   - **Searched:** where it has been searched for and not found, with dates, so the next search does not repeat them. The description's last part begins `Searched:`.
5. **When a copy turns up**, add it as an item of its own (a file, or a link), carry the provenance into its description, and withdraw the stub giving the new item's code as the reason. The stub's history stays in the repository.

The bench shows a stub with ❔ and **Not available or missing** on its card (in small capitals; the box heads its description **Provenance found but item not available or missing**), its description in place of a file (each P- code a link to the citing item), and **missing** under the Kind filter.

### Type and Medium

Three fields say what an item is, kept apart. **Type** (`genre`) says what the thing is: a memo scanned to PDF is a memo, an oral-history transcript is an interview, a deposition transcript is a legal document. It is required in ＋ Add an item and chosen from a list in ten groups (Published writing, Documentation, Correspondence and papers, Program text, Promotion and events, Images, Recordings and their transcripts, Web, Objects and archives, Other), with a find box beside it. **Medium** (`medium`, optional) names the carrier, for a program or an object: paper tape, punched cards, DECtape, a disk, a ROM cartridge, a data cassette, a photographic print. It is left empty for a scan of a document. **Kind** (`kind`) is how the bench shows the file; it is worked out from the file, and chosen as Shows as only for a link. The Dublin Core type is derived from Type (DCMI type, under More metadata, overrides it), and Medium goes into `dc:format`.

Both lists can be extended without a release of the kit. ＋ New type… at the foot of the Type list, and ＋ New medium… at the foot of the Medium list, add one to the archive's own list, in one commit, for the whole crew: the catalogue keeps them as `types: [{ id, label, group, dcmi, note, by, added }]` and `media: [{ id, label, by, added }]`. A bench's config can add types too (`paratexts.genres`, `[[group, [[id, label, dcmi, csl, ris]]]]`). An id the kit already defines keeps the kit's definition, so a type the kit later takes in replaces the archive's without changing a record. Types the kit has retired (transcript, papertape, cards, magtape) keep a label, marked "older type", for the records that carry them, and are not offered.

**Standard terms.** Every type and medium is mapped to a standard term, so that a record leaves the bench in terms other systems read: the Library of Congress Genre/Form Terms (LCGFT) where they have one, the Getty Art & Architecture Thesaurus (AAT) for what LCGFT lacks (logs, depositions and legal documents, memorandums, printouts, paper tapes, punched cards), and for media the RDA carrier types, with the AAT term beside them where it is closer (RDA has no term for paper tape, and DECtape and other magnetic tape are one RDA term). Each mapping carries its SKOS sense: exact, close, broad (the standard term is wider than the bench's, as Periodicals for a journal article) or narrow. The terms were checked against id.loc.gov and vocab.getty.edu on 19 October 2026. Two types have none: presentation Slides (LCGFT's Slides are photographic transparencies) and Other. The bench keeps its own labels and shows the standard terms in the item's box under More metadata; the Dublin Core export writes each term's label and URI as `dc:type` (for the type) or `dc:format` (for the medium). A type or medium added in an archive with ＋ New… can be given its own standard term, an id.loc.gov or vocab.getty.edu link and its label (`std: { uri, label }`).

| Type | Standard term | Match |
|---|---|---|
| Journal article | LCGFT Periodicals (gf2014026139) | broad |
| Magazine article | LCGFT Periodicals (gf2014026139) | broad |
| Newspaper article | AAT clippings (information artifacts) (300026867) | close |
| Review (of a book, film or program) | LCGFT Reviews (gf2014026168) | exact |
| Book | AAT books (300028051) | exact |
| Book chapter | AAT books (300028051) | broad |
| Conference paper | LCGFT Conference papers and proceedings (gf2014026068) | exact |
| Thesis or dissertation | LCGFT Academic theses (gf2014026039) | exact |
| Technical report | LCGFT Technical reports (gf2015026093) | exact |
| Preprint or working paper | AAT preprints (300451332) | exact |
| Abstract or bibliography entry | LCGFT Abstracts (gf2014026038) | close |
| Newsletter or bulletin | LCGFT Newsletters (gf2014026131) | exact |
| Manual or user guide | LCGFT Handbooks and manuals (gf2014026109) | exact |
| Program write-up or description (e.g. DECUS) | AAT manuals (instructional materials) (300026395) | close |
| Catalogue entry or price list | LCGFT Catalogs (gf2014026057) | exact |
| Specification or standard | LCGFT Standards (Reference works) (gf2020026074) | close |
| Letter | AAT letters (correspondence) (300026879) | exact |
| Memo | AAT memorandums (300026906) | exact |
| Email or direct message | AAT electronic mail (300149026) | exact |
| Newsgroup or mailing-list post (Usenet, ARPANET lists) | LCGFT Online discussion forums (gf2022026103) | close |
| Notes or notebook | LCGFT Notebooks (gf2014026133) | close |
| Log or logbook (operating log, register) | AAT logs (records) (300202545) | exact |
| Minutes or agenda | LCGFT Minutes (Records) (gf2014026128) | exact |
| Proposal or grant | AAT proposals (300027261) | exact |
| Legal document (filing, deposition, contract) | AAT legal documents (300027590) | exact |
| Patent | LCGFT Patents (gf2011026438) | exact |
| Program listing (printed) | AAT printouts (300028467) | broad |
| Printout or run output | AAT printouts (300028467) | exact |
| Program on a carrier (tape, cards, disk: give the Medium) | AAT programs (computer) (300312188) | close |
| Source code file | AAT programs (computer) (300312188) | broad |
| Source repository | LCGFT Software (gf2022026086) | broad |
| Emulator or simulation | LCGFT Software (gf2022026086) | broad |
| Dataset | LCGFT Data sets (gf2018026119) | exact |
| Advertisement | LCGFT Advertisements (gf2017027215) | exact |
| Brochure or flyer | LCGFT Fliers (Ephemera) (gf2017026133) | close |
| Press release | LCGFT Press releases (gf2014026153) | exact |
| Poster | LCGFT Posters (gf2014026152) | exact |
| Event programme | LCGFT Programs (Publications) (gf2014026156) | exact |
| Photograph | LCGFT Photographs (gf2017027249) | exact |
| Drawing, diagram or schematic | AAT diagrams (300015387) | close |
| Flowchart | AAT flow charts (300026859) | exact |
| Screenshot | AAT screenshots (300456758) | exact |
| Map or plan | LCGFT Maps (gf2011026387) | exact |
| Slides | none |  |
| Interview or oral history | LCGFT Interviews (gf2014026115) | exact |
| Lecture, talk or panel | LCGFT Lectures (gf2014026122) | close |
| Broadcast (radio or television) | LCGFT Television programs (gf2011026673) | close |
| Film | LCGFT Motion pictures (gf2011026406) | exact |
| Audio recording | LCGFT Sound recordings (gf2011026594) | exact |
| Video recording | LCGFT Video recordings (gf2011026723) | exact |
| Web page | AAT Web pages (documents) (300264578) | exact |
| Blog post | LCGFT Blogs (gf2014026051) | exact |
| Social media post | AAT social media (300312269) | close |
| Computer or hardware | AAT computers (300024521) | close |
| Object or artefact | AAT artifacts (object genre) (300117127) | exact |
| Exhibition or display (physical or online) | AAT exhibitions (events) (300054766) | close |
| Finding aid or archival description | LCGFT Finding aids (gf2014026103) | exact |
| Other | none |  |

| Medium | RDA carrier type | Getty AAT |
|---|---|---|
| Paper | sheet (close) | paper (fiber product) (close) |
| Microfilm or microfiche | microfiche (broad) | microfiche (broad) |
| Punched cards | computer card (exact) | punched cards (exact) |
| Paper tape | other computer carrier (broad) | paper tapes (exact) |
| Magnetic tape | computer tape reel (close) | magnetic tapes (exact) |
| DECtape | computer tape reel (broad) | magnetic tapes (broad) |
| Disk (floppy or hard) | computer disc (exact) | floppy disks (narrow) |
| ROM cartridge | computer chip cartridge (exact) |  |
| Data cassette | computer tape cassette (exact) |  |
| Photographic print | sheet (broad) | photographic prints (exact) |
| Photographic film (negatives, slides, cine) | film reel (close) | slides (photographs) (narrow) |
| Videotape | videocassette (close) | videotapes (exact) |
| Audio tape | audiocassette (close) | audiotapes (exact) |
| Born digital | online resource (close) |  |

### To locate and to request

Two tags mark what is still to be done about things the archive does not hold. Spell them exactly so; Tag ▸ to-locate and Tag ▸ to-request then list each as a worklist.

- `to-locate`: no holder is known. Every stub carries it, with `missing`.
- `to-request`: a holder is known and can be asked, for a scan or a digital use copy, a viewing, a login, or whether the thing survives. It goes on a link record for an undigitised object in a catalogue, on a finding aid where a request is the next step, and on a stub once a likely holder has been named. A stub can carry both.

The request itself goes in the description, as a paragraph beginning `Request:` (in a stub, just before `Searched:`, which stays last), on link records as well as stubs: the holder; the collection and the object, box and folder, or reel number; the part wanted (pages, a segment); and the form wanted (a scan, a use copy, an answer). For example: `Request: MIT Libraries, Department of Distinctive Collections, Tapes of Tech Square (ToTS), MC-0741: copies of the SHRDLU; files on AI reels 1000, 1117 and 1227, or whether the images of those reels survive.`

When a copy arrives, add it as an item of its own (step 5 above) and take `to-request` off the record it answers, or withdraw the stub.

### Corpora

A **corpus** is made for a whole body of material at once: a bulk set taken in as a set, gathered by one collector or by one search, that belongs in the archive but should not dominate its list (every implementation gathered by one collector, the later re-creations of a game found by one hunt). Material that is part of what the archive is about, such as a program's early ports and reconstructions, stays a paratext, however much of it there is, and goes in a collection. An item with no `corpus` field is a paratext; that is every item until a corpus is made. A corpus is declared once on the catalogue, beside `collections` and `sequences`: `corpora: [{ id, name, note }]`, with the id a lowercase slug as tags are, and the note saying where the set came from and on what terms (for example, "Implementations collected on elizagen.org, by permission of Jeff Shrager"). Each of its items carries `corpus: "<id>"`. An id no entry declares is an error, and the bench marks it ⚠.

An item has one home: its corpus, or the paratexts. A corpus may also list paratexts that belong to its set, as `also: [P-codes]` in its declaration (`corpora: [{ id, name, note, also }]`), the way a sequence lists its codes. Those items stay paratexts: the default view and its counts are unchanged, and the corpus view shows them beside its own items, each marked Paratexts. Its count gives the split ("42 in Versions, 10 of them also in Paratexts"), and Every corpus counts each item once. A code in `also` that is not in the catalogue is skipped, as Related skips one; a code whose item has a corpus of its own is an error, marked ⚠.

Catalogue a corpus with one record for each work. A work with one entry point and a few files keeps the main file and the rest as alternates; a larger distribution goes in as one zip, with a text manifest of its contents as an alternate so the bench can show what is inside. Record each item's own provenance as well as the corpus's, since a collector's set is gathered from other sources.

The bench lists the paratexts by default, with **Corpus** in the bar and **Corpora** in the left panel to choose another or every one, and the counts beside them per corpus. A search covers every corpus and says what it finds outside the one in view. Nothing else is scoped by corpus: a code resolves wherever it is, Related and sequence links cross corpora, Withdrawn and the Tag, Type, Language and Kind menus cover all of them, and the Dublin Core export writes every corpus, each item's as `dc:relation` "isPartOf: <corpus name>", given also for each corpus whose `also` lists it. Related links and a sequence's rows mark an item whose home is a corpus.

### Sequences

A fixed order that cuts across collections and filters (a run of logbooks, the volumes of a deposition, a transcript's parts, the issues of a newsletter) is a **sequence**, kept on the catalogue beside the collections: `sequences: [{ id, name, codes: [P-codes in order], note }]`. An item can be in several. Put the run's missing members in it as stubs, so the gap shows as you step through. In an item's box, Sequences ▸ ＋ Add to… puts it at the end of one (or makes a new one), ↑ ↓ move it, × takes it out (an emptied sequence goes). The **sequence editor** makes and changes them whole: Sequences in the left panel (＋ for a new one, a sequence's name to edit it), a sequence's name in an item's box, or tick items and choose ⛓ Sequence… in the bar that appears (they go in at the end, in the list's order). In the editor: the name, a note, the members in order (drag a row, or ↑ ↓; × takes one out), Add by code or title, Save as one commit, Delete the sequence (its items stay); closing with changes unsaved asks first. A sequence exports to Dublin Core as `dc:relation` "isPartOf: <name> (n of N)".

**Related** items are linked with no order (a transcript and its recording, two documents from one archive folder, two prints of one photograph, a paper and its reprint): `related: [P-codes]` on each item, written both ways. The item's box lists them under Related, each opening the other; ＋ Add… and × link and unlink both ways; a code not in the catalogue is skipped. Dublin Core: `dc:relation` "references: <code> <title>". Use a sequence where the order matters, a relation where it does not.

An item opened from the list also steps through that list as it stood when it was opened (the collection, filters, search and sort): "‹ Back · 12 of 56 in Photos · Next ›", and ← → step through the first bar. An item in a sequence shows a bar for each.

## Implementations

A bench can keep a second archive beside its paratexts, for **code**: the program's implementations, its ports, translations and reimplementations, and the tapes, disks and listings that carry them. Paratexts are the documents around a program; implementations are the program's other texts; an argument built from both is a finding. The archive is public, in the bench's own repository (`implementations/catalogue.json` and `implementations/files/`), so it reads without a token and a project's site can draw on it.

**The catalogue** declares, beside its items: `prefix` ("I-"), `statuses` (held: a copy is held; linked: a public copy is at a stable place; printed: the whole program text survives in print, the scan held as a paratext; attested: known from mentions only; lost), `relations` (port, adaptation, translation, revision, copy, reimplementation, inspired-by, recovery), `via` (publication, print listing, tape, DECUS, network, disk), `variorum` (the bench's own versions an entry can descend from, as `{ "v:<id>": label or { label, version, date } }`), `families` and `features` (`[{ id, label, note }]`, the bench's own vocabulary). An item is a paratext record (title, creator, date, description, source, rights, Dublin Core) with `code` (I- and five letters or figures), `progLanguage`, `machine`, `os`, `family`, `parents: [{ code, relation, via, confidence: established | probable | possible, evidence }]` (a parent is an I-code or `v:<id>`; the evidence cites P-codes or findings), `features`, `status`, `publish` (files or entry), `heldAt`, `paratexts: [P-codes]`, `runsOn: [I-codes]`, and alternates.

**Publication.** Every entry is public metadata. A file is public only once cleared: until then it stays in the private paratext archive, in the corpus `awaiting-clearance`, and the entry or the alternate names it in `heldAt` with no `file`. Clearing records `clearance: { basis, by, date, evidence, note }` (basis: author-permission, licence, public-domain, rights-holder-release, research-fair-dealing, other); the file is then copied into `implementations/files/`, checked by size and checksum, and only then is its paratext record deleted, the one deletion the archive allows. A carrier with other programs on it (a compilation disk, a tape) stays private as a whole, and its entry publishes what can be cleared; other programs on a carrier are described in its entry, unless they are implementations of the archive's program.

**The tab** lists the entries (with the features as columns on a toggle), reads one (its record folding above its source, its parents and children in a strip that moves along the descent), draws the descent as a tree with the families as lanes and the date across, sets the features out as a matrix, and compares two: features side by side, Lisp texts by definition (`lispdefs.js`, the dialect from the entry's language, or from `lispDialect` where an entry names it: bbn, interlisp, pdp6, maclisp, cl), related languages line by line, others side by side. Its state is in the address as `iv`, `ic`, `ia`, `ib`, `ifeat`, `ifam` and `ist`. To add it: `implementations` in the config, a `<button data-tab="implementations">`, a `<section class="view" id="view-implementations">`, `implementations` in `SW.BENCH.shell.views`, `kit/implementations.css`, and `kit/lispdefs.js` then `kit/implementations.js` after `kit/notes.js`. Where `implementations` is set, Help ▾ has **Implementations** (`guides.js`, `&help=implementations`) after Paratexts, and Help ▸ Codes, links and sharing lists the I-code.

## Book

A bench whose reader can give the structure of its texts (a TEI reader, say) gives each version a document beside its lines: `b.doc[p] = { blocks }`, a block `{ t, n0, n1, rend, cont, id, facs, iiif, spans }` (`t` is head, p, l, lg, ab, note, pb or divider), a span `{ s, n, c0, c1, marks }`, each span's `n`, `c0` and `c1` saying where it is in the version's own lines. Book sets the document as a page, in sheets, one to each page break, the page's image (a IIIF service) beside its text; a click on the image opens it larger with its lines, its reference and the bench's `doc.imageCredit`, ◀ ▶ (or the arrow keys) move a page, and ✕ closes it. A page can be **bookmarked** (a red bookmark at its top right, kept in the browser; 🔖 Bookmarks in the toolbar goes to one). Its details have a **rating**, one to three stars from each reader, signed and shared with the group's annotations (a draft without a group), the group's average beside it. **Images**: a slider sets the images' size for both columns, and **Off** folds them away, leaving a ▣ at each page break that opens the page; the choice is kept for the browser.

Moving between the versions is the view's own business. The texts Book offers are in a row at the top. A version's states (`doc.states`: the versions that are one document read at different stages, such as a manuscript before and after revision) are one text there, with a slider through `doc.stages`: at a stage an addition is shown and a deletion applied when its change is at or before it, a deletion inside a reinstatement comes back at that stage, and a change in no stage counts from the first; All revisions raises the additions and strikes the deletions, coloured by hand. **Strike deletions** keeps the deletions made up to the stage in the text, struck through in red (or the hand's colour), each drawn through as the slider reaches it, a reinstated word plain again at its stage, and the revisions of the stage itself marked more strongly. **Compare** sets a second text facing the first, the two held at the same page as either is scrolled. The state is in the address: `stage` (an id, or 0), `all`, `del` (strike), `bb` (the text beside), `img` (off, or a width) and `l` (the place, in the lines of the version named by `v`).

Compare sets other texts beside the first, up to `doc.besideMax` (3), all held at the same page break. `doc.beside`: the texts beside it until the reader chooses. `doc.imageSide: 'left'`: each page's image to the left of its text. `doc.imagesFirst`: the image once, beside the first text, as it is with three columns or more. `SW.iiifImage(x, o)` (`base.js`) gives `doc.image` a page's image from an image map, a half of a spread where `o.region` says, asking only what a level 1 IIIF service answers.

A selection in Book is the version's lines, so an annotation made there (✎ Annotate, ❝ Copy citation, 🔗 Copy link, ≡ Read) is the same as one made in Read, and the group's annotations are marked on their lines. A state is annotated on its source's lines; a place in one of the states, coming from Read, is found in the source through the document's blocks. Where the document gives the boxes its revisions are written in (`doc.zones`: `{ id: [ulx, uly, lrx, lry] }`, in the page's pixel space, the page break's `size: [w, h]`, and a revision mark's `zone`), the text and the image are joined: a revision under the pointer lights its box on the page, a box on the page (drawn faintly while the pointer is on the image) goes to its text, and the slider lights the boxes of the revisions made at its stage. The enlarged image has the same boxes: a box under the pointer shows its words by it, what the revision is (with what it replaced, or what replaced it), its stage and hand; a click on one closes the view. A click on a box highlights its text in the panel ("Highlight this in panel") until the reader clicks, scrolls the text, hovers another revision or moves the slider. With **Compare**, a passage of a text facing a version's states (the reading text beside the manuscript, say) lights its page in the other column, and the boxes of the revisions whose words are mostly in that passage. Boxes are placed by their share of the page's space over the picture as drawn, so the image's own size need not match, and a zone the document does not define is passed over. The enlarged page zooms and pans (the wheel, a pinch, + and −, a drag; 0 or ⟲ for the whole page), its boxes zoomed with it. **🔗 Share**, in the toolbar and in the enlarged page's details, copies a link that opens Book as it is set: the version, the stage and settings, the place (`l`), the box clicked and held (`hz`), and, from the enlarged page, that page open at the same zoom and centre (`pz`, `zm`: the zoom, and the centre as a share of the image's width and height). A page whose text, or part of it, the document transcribes under another page (`pb.elsewhere: [{ to, note }]`) has a link to that page by its rule, with the note; where the page has boxes, the part of its image below its lowest box leads there too (the document does not say where that part begins). Read's selection bar has 📖 Book where the version has a document. `kit/edition.js` typesets a version with a document from it, a sheet to each of its pages, raising the additions and striking the deletions where the version is diplomatic. To add the tab: `doc` in the config, a `<button data-tab="book">`, a `<section class="view" id="view-book">`, `book` in `SW.BENCH.shell.views`, `kit/book.css`, and `kit/book.js` after `kit/readnotes.js`.

<p>
<a href="docs/img/book-melville-lines.jpg"><img src="docs/img/book-melville-lines.jpg" width="49%" alt="Four lines of the manuscript's text selected in Book on the Melville bench, and the band of each lit on the leaf beside it"></a>
<a href="docs/img/book-melville-stage.jpg"><img src="docs/img/book-melville-stage.jpg" width="49%" alt="Book on the Melville bench with the stage slider at stage C b, the twelfth of thirty-three"></a>
</p>

Left: four lines of the manuscript selected, and the band of each lit on the leaf (`pb.lines`). Right: the slider at a stage. Text: Melville Electronic Library, *Versions of Billy Budd*; leaf images: Houghton Library, Harvard University, MS Am 188 (363). Melville 0.4.30, bench-kit 1.9.8, 12 November 2026.

**Highlight links for a page's passages** (`doc.regions`). For a text whose lines are not the page's, such as a translation read beside its source, a bench names a support file of each page's places: `doc.regions: 'regions.json'` (every page: `{ pages: { facs: {…} } }`) or `'regions/{page}.json'` (a file to each page, fetched as it is wanted; `{page}` is the page break's `facs`). A page gives `{ size: [w, h], regions: [{ boxes, text, quote, est }] }`:

| Field | What it is |
|---|---|
| `size` | The pixel size of the image the boxes were measured on; boxes are placed by their share of it. |
| `boxes` | `[[x0, y0, x1, y1], …]`: where the passage is on the page, a box to each column or line it runs over. |
| `text` | The source's words there, shown by the pointer in the enlarged page. Optional. |
| `quote` | The words of the text shown that the place holds: one string for every version, or `{ versionId: string }`. With no `quote`, `text` is looked for (a transcription's own words). |
| `est` | `true` where the place or the match is estimated: a dashed edge. |

Book finds each quote in the page's text as it is set, with the pages before and after for a passage that crosses the turn, in the file's order, passing over whitespace, `*` and notes' marks. The file keeps no lines or offsets, so it is made once for a source whose pages do not change and follows the text when it is edited elsewhere; a quote no longer found leaves its place drawn and untied. A passage under the pointer lights its place on the page, and a place its passage; a click on either holds both until the next click; text selected lights every place it runs over. `SW.book.regionsReport()` counts the places of the pages read so far and lists those not found.

<p>
<a href="docs/img/book-kuki-highlight.jpg"><img src="docs/img/book-kuki-highlight.jpg" width="70%" alt="A sentence of the translation held on p. 81 of the Kuki bench, and its columns filled on the page of the 1948 printing"></a>
</p>

A sentence of the translation held on the Kuki bench, and its columns filled on the page (`doc.regions`, each place marked `est`). Page images: 国立国会図書館 National Diet Library, Japan, pid 1037966 (public domain). Kuki 0.2.41, bench-kit 1.9.8, 12 November 2026.

While a passage's highlight link is held, **✦ Share highlight** makes a picture of the page with the place marked and the passage, its citation and the image's credit beside it, with Copy link (`hr`: a link that opens Book with the same highlight held), Email…, Download PNG and Copy PNG. **🔗 Share page** is the link to Book as it is set.

<p>
<a href="docs/img/book-kuki-share.jpg"><img src="docs/img/book-kuki-share.jpg" width="56%" alt="The Share highlight dialog on the Kuki bench: the picture, the citation, and Copy link, Email, Download PNG and Copy PNG"></a>
<a href="docs/img/book-kuki-share-picture.jpg"><img src="docs/img/book-kuki-share-picture.jpg" width="42%" alt="The picture Share highlight makes: the page with the passage's columns filled, the passage, the citation and the library's credit"></a>
</p>

Left: the Share highlight dialog. Right: the picture it makes, here reduced (the file is 1,400 pixels wide). Page images: 国立国会図書館 National Diet Library, Japan, pid 1037966 (public domain). Kuki 0.2.41, bench-kit 1.9.8, 12 November 2026.

`doc.shareCite` gives the citation that Share highlight sends, in the bench's own words: a text with `{page}`, `{version}` and `{label}` in it (`'Author, Title (year), trans. Name (year), p. {page} of the 1948 printing.'`), or a function of `{ page, version, label, cite }`. Without it the bench's reference by file and line is sent.

`doc.linkColor` (a CSS colour) sets the colour of every highlight link between the text and the page: lines, revisions' boxes and passages. Without it the theme's is used. A reader can choose their own in Settings ▸ Book ▸ Highlight links, and turn them off there.

**To a page.** The box in Book's toolbar shows the page being read; a name or number typed there and Return goes to that page (`81`, `p. 81`, or the one page whose name holds the number). A link can name it: `?v=…&tab=book&page=81`.

**Footnotes.** A document's note blocks (`t: 'note'`, `id`) and the calls to them (a span marked `{ k: 'ref', note: id }`; a translation's `[^label]`) are set in Book without a setting. A call with no words of its own is a raised number: the notes are numbered in the order they are first called, through the document, or from 1 again at each heading of the level `doc.noteRestart` or above (`2`: at each `##` of a translation, as a book numbers by chapter); `doc.noteMark(label, k)` returns a mark of the bench's own. A label is not shown. With one text open and room beside it, each note sits beside the text, level with its call; a long note is held to eight lines until it is opened. Without room (a narrow window, Compare), a click on the number shows the note. **Notes** in the toolbar puts calls and notes away (`book.notesOff`, kept in the browser). `doc.sidenotes: false` keeps every note to the click.

<a href="docs/img/book-kuki-notes.jpg"><img src="docs/img/book-kuki-notes.jpg" width="70%" alt="Two translator's notes beside the text on p. 1 of the Kuki bench, level with their numbers, with Notes and the Page box in the toolbar"></a>

<p>
<a href="docs/img/book-kuki-settings.jpg"><img src="docs/img/book-kuki-settings.jpg" width="70%" alt="Settings, Book, on the Kuki bench: the page with its trim frame and the four sides beside it, and Highlight links with a switch and a colour"></a>
</p>

Settings ▸ Book on the Kuki bench: the pages’ edges and Highlight links. Page images: 国立国会図書館 National Diet Library, Japan, pid 1037966 (public domain). Kuki 0.2.41, bench-kit 1.9.8, 12 November 2026.

## Tests

A bench's `tests/annotations.html` loads its values (`window.BENCH_TESTS = { link: { v, l, name }, text, lineKey }`, in its `tests/annotations.test.js`) and the kit's `tests/run.js`, nothing else: the runner reads the bench's `index.html` and loads its scripts in their order, all but `kit/shell.js`, so a script added to the page is in the tests too; then it runs the kit's tests and reports, a script that fails to load among the failures. `tests/annotations.test.js` checks the annotation system's pure parts (Markdown, links, ghosts, open and resolved, mentions); `tests/kit.test.js` checks the version list (on a made-up list, and the bench's own for consistency: ids, descent, chains, lines, files, references), builds (the bench's first version with files, fetched), changes to the Help menu, the beam, octal and a name's pop-up; `tests/lispdefs.test.js` checks `kit/lispdefs.js` (each dialect's reader, the defining forms, unbalanced forms, a comparison across dialects), loading it where the page has not. `tests/book.test.js` checks `kit/book.js`'s pure parts on an invented document (which revisions a stage shows, the space between spans, a selection read as lines), loading it where the page has not. A new test file goes in `tests/` and in run.js's list; the benches need no change. The template has the page and the values.

## Tools

`tools/release.js` makes a bench's release, run from the bench's repository: the version raised on every script and stylesheet in its pages, a line in its changelog, its README's version, and the kit moved to a release (`--kit v0.31.0`); it stops on conflict markers, pages that disagree, or a kit with changes not in a release, and leaves committing to you. `--check` reports without changing anything, `--dry-run` says what it would do, `--no-changelog` leaves a changelog kept in groups.

```bash
node research/kit/tools/release.js next "What changed." --kit v0.32.0
```

`tools/ocr.swift` and `tools/ocr-vote.js` make a draft transcription from a scan. `ocr.swift` (macOS only, with the Xcode command line tools) reads each page of a PDF with Apple's Vision text recognition and writes its lines with where each begins across the page; `ocr-vote.js`, for a scan that holds many copies of one page (ditto copies, carbons), matches each line of a base page in every copy and takes the reading most copies give, keeping a line's indent. The draft is to be checked against the scan line by line.

```bash
swiftc -O -o /tmp/ocr research/kit/tools/ocr.swift
/tmp/ocr scan.pdf scan.ocr.txt
node research/kit/tools/ocr-vote.js scan.ocr.txt --base 2 --report > draft.txt
```

`tools/collate-lisp.js` compares two Lisp texts by definition from the command line (`kit/lispdefs.js`), and with `--check` runs a list of collations against their expected counts: the kit's own list, `tests/lispdefs-collations.json`, holds ELIZA's Lisp line (Cosell's BBN-LISP DOCTOR of 1966, the PDP-6 adaptation, DECUS 10-105, White's Maclisp DOCTOR, Franz Lisp) and SHRDLU's ITS and Stanford copies of three files. The texts are not in the kit: each pair names a root, given on the command line, and a pair whose root is not given is skipped.

```bash
node tools/collate-lisp.js a.lisp b.lisp --a-dialect pdp6 --rows
node tools/collate-lisp.js --check tests/lispdefs-collations.json --root eliza=<eliza>/_tmp/implementations/out --root shrdlu=<shrdlu>/source
```

`tools/kit-release.js` releases the kit itself, run from the kit's repository: the version in `base.js` (`SW.KIT`, which the benches show and `release.js` reports), in the README and on the site (`docs/index.html`, each `data-kit-version`), a dated heading in `CHANGELOG.md` over the notes written under `## Unreleased`, a commit and a tag. `next` raises the last number, `minor` the middle one; pushing stays with you.

```bash
node tools/kit-release.js minor --author "Name <address>"
```

`tools/sitemap.js` writes the bench's `sitemap.html`: every tab, menu item and version as a plain link, each version's source files and scans on GitHub, and the sources, the project's site and the repository for reading without the bench. It opens the bench in headless Chrome and reads it as it runs (the tab row, each menu, the version list, the references), through `sitemap.js`, which benches do not load; it needs Chrome or Chromium (`CHROME=` to name it) and Node 22. Run it after a change to the versions or the menus; `--dry-run` prints the page.

```bash
node research/kit/tools/sitemap.js
```

`tools/styles.js` (with `tools/styles-page.js`, which it runs in the page) checks a change to the stylesheets, the bench's or the kit's: in each colour theme and each state of the page (every tab, the Key, every menu open, every menu item, the genealogy's figures) it reads every visible element's computed style with the stylesheets on disk and again with them as committed (`--ref`, HEAD by default; the kit's as that commit pointed to it), and lists the elements that differ, with the properties. Only stylesheets change between the two readings, so nothing else can account for a difference. Use it before releasing a move of CSS between a bench and the kit: it should report that nothing differs. `--themes all` checks every theme (two by default), `--only` named states; it exits 1 when anything differs, and takes a few minutes.

```bash
node research/kit/tools/styles.js --themes all
```

`tools/test.js` runs the bench's test pages (every `tests/*.html`) in headless Chrome and prints each page's count and every failure, with what it got and wanted; it exits 1 when a test fails. GitHub Actions runs it on every push to a bench (`.github/workflows/tests.yml` in the bench: check out with the kit, Node 22, `node research/kit/tools/test.js`), and the kit's own workflow runs it in each bench with the kit as pushed, so a kit change that would break a bench shows before the bench moves to it. A new bench copies the template's workflow; the kit's list of benches (the template, SHRDLU, Spacewar, ELIZA, Melville) is in its own `.github/workflows/tests.yml`, which also opens every view of each with `tools/views.js`.

```bash
node research/kit/tools/test.js
```

`tools/views.js` opens each of a bench's views in headless Chrome and reports, for each, whether it drew something and whether it failed: an uncaught error, a view left empty, or the kit's message that something could not load. With `--kit <folder>` it serves the kit from that folder in place of the bench's own, changing nothing in the bench, so a kit change can be checked in every bench before it is released. The kit's own workflow runs it in each bench after the tests. It is the check that the benches still work at each release towards 1.0.

```bash
node research/kit/tools/views.js --kit ../bench-kit
```

`tools/iiif-map.js` writes a bench's image map from a IIIF manifest (Presentation 2 or 3): each image's service, size, label and canvas, as `js/images.js` and `js/images.json`, keyed by sequence, label or the bench's own list (`--map`: key, image, region). `--fetch` holds copies in the bench, with `provenance.csv`, where the holder's terms allow.

```bash
node kit/tools/iiif-map.js https://example.org/iiif/manifest.json --out js/images.js --credit "A library"
```

`tools/vt-figures.js` brings a translation's figures into its bench: it checks the method's `figures.csv`, `overlays.json` and the translation's image lines and captions against one another, and copies the files and writes `figures/figures.json` and `figures/overlays.json` if all agree. If any disagree it lists every mismatch, writes nothing and exits 1. `--check` checks only.

```bash
node kit/tools/vt-figures.js ../my-translation
```

`tools/new-bench.js` makes a new bench from a template in `templates/`: the template copied, the bench's names and addresses put in, a git repository with the kit as its submodule, and what is left to edit listed; nothing is pushed.

```bash
node tools/new-bench.js translation ../my-bench --name "My Text" --org my-org --repo my-bench
```

`tools/chrome.js` is what these tools share: the repository served as GitHub Pages serves it, and the bench in headless Chrome (Node 22 and Chrome or Chromium, `CHROME=` to name it; no packages).

## Bench types and templates

[`docs/bench-types.md`](docs/bench-types.md) sets out the kinds of bench and which modules each uses; [`docs/advising.md`](docs/advising.md) what to settle before starting one; [`docs/lessons.md`](docs/lessons.md) what the benches so far have taught. [`templates/`](templates/README.md) holds the starting state of a kind of bench: `templates/translation/` so far; the code template is the [bench-template](https://github.com/critical-code-studies/bench-template) repository.

## The Library

![The Library tab on the ELIZA bench: key works as covers on a shelf, drawn by kind or from an image of the work, with the filters beside them and the search, the order, the views and the sizes above](docs/img/library-covers.jpg)

The Library tab shows a project's secondary literature as covers on a shelf, or as a list. A bench turns it on with `library: true` in `js/config.js`, and writes `library/library.json` beside its `index.html`:

```json
{
  "title": "Library",
  "intro": "The secondary literature on the project.",
  "items": [
    { "id": "L-001", "title": "A Book Held Elsewhere", "author": "Scholar, Ada", "date": "2011", "kind": "book",
      "url": "https://example.org/book" },
    { "id": "L-002", "title": "A Book with a Jacket", "author": "Reader, Ben", "date": "2014", "kind": "book",
      "thumb": "library/thumbs/L-002.jpg", "url": "https://example.org/jacket" },
    { "id": "L-003", "title": "An Open Article", "author": "Writer, Cass", "date": "2020", "kind": "article",
      "licence": "CC BY 4.0", "file": "library/files/open-article.pdf", "url": "https://example.org/article" },
    { "id": "L-004", "title": "A Podcast Episode", "author": "Host, Dana", "date": "2021", "kind": "podcast",
      "shelf": "private", "file": "library/L-004.m4a", "url": "https://example.org/episode" }
  ]
}
```

- **L-001** has a record and a link, and its cover is drawn from its `kind`.
- **L-002** shows the image in `thumb` as its cover.
- **L-003** is held in the bench's `library/files/`, and anyone can open it.
- **L-004** is held in the private repository's `library/`. A member with a token plays it in the bench; anyone else sees the record and the link.

Notes on a work are annotations in the bench's Hypothesis group, visible to the group only: a panel in its box, pinned to a time, a page or quoted words if you like, a count on its cover, and a view of them all. Paratexts' boxes have the same panel, and a note stays with its code if an item moves to the Library. A `url` on YouTube, Vimeo or the Internet Archive plays in the entry's box. The filters and tags call an entry **Held** (a file here), **For the group** (a file in the private repository) or **Linked** (where it is published). Filters beside the list narrow by kind, decade, author, language and tag, with counts. A reader orders either view by author, title, date, kind or language, or as the manifest lists them. `library: { view: 'list', order: 'new' }` sets what a reader sees first. An entry needs only `id` and `title`.

`tools/library-snapshot.js` publishes the group's ratings, Key work marks and tags for readers with no token, with no note text (`templates/library-snapshot.yml` runs it each day). [`docs/library.md`](docs/library.md) is the guide for a bench: what belongs in the Library and what in Paratexts, the three kinds of entry, how to adopt it, covers and order, and how members add to it. Help ▸ The Library is the guide for its readers. `tools/library-move.js` moves paratexts into the Library and back. `tools/library-publish.js` brings what members have added into the public manifest:

```bash
node research/kit/tools/library-publish.js ../my-paratexts --write
```

## Topic models

A bench makes and keeps its own models: [`docs/topics-guide.md`](docs/topics-guide.md) is the guide, from its documents to publishing a model and rebuilding it when the text changes.

`node research/kit/tools/topics.js --set reading --k 8,12 --min-count 2,3 --seeds 1,2,3,4,5` opens the bench in headless Chrome, takes its documents (`topics.documents`), trains a model with mallette in node for every setting and seed, and prints how far each setting's topics recur across its seeds (the overlap of their top 20 words). `--write auto` (or `--write k=8,min=2,seed=5`) writes the chosen model, only that one, to `topics/<id>.json`, with the check, the source and the documents' fingerprint in it; the bench lists it in `topics.models`. `--compare topics/<other>.json` matches its topics with another model's both ways and keeps the result in the file; `--note` keeps a note. The same documents, settings and seed give the same model in node and in any browser.

## A bench's preview card

When a link to a bench is posted (LinkedIn, Slack, Mastodon, Bluesky, X), the site shows a card: a picture, a title and a line of description. It reads them from tags in the page's HTML and runs no script, so `tools/release.js` writes the tags into the bench's `index.html` at each release, between two comments, from `about.card` in `js/config.js`:

| Field | What it is | Without it |
|---|---|---|
| `title` | The card's title. | The bench's `title`. |
| `description` | The line under the title, up to 200 characters; also written to the page's `<meta name="description">`. | The page's own `<meta name="description">`, else `about.purpose`. |
| `image` | A PNG or JPEG in the bench (`img/card.png`), 1200 × 630 or larger and under 5 MB; an animated GIF is not shown. | The kit's picture, `kit/docs/img/bench-card.jpg`. |
| `alt` | The picture in words. | The title. |
| `site` | The name of the site the bench belongs to (`og:site_name`). | The bench's `title`. |

The bench's `base` (the address it is published at) makes the addresses absolute, as a card needs; without `base` no card is written. The picture's size and kind are read from the file, and its address carries a stamp of its bytes, so a site that kept an old picture fetches a changed one. `about.card: false` writes no card, and takes out one written before. A page whose tags were written by hand is left as it is until the bench sets `about.card`, and then they are replaced.

Sites keep a card for days. LinkedIn's Post Inspector (linkedin.com/post-inspector) reads a link again; the Library's page has a card of its own (`library.card`).

## A bench's DOI

Zenodo archives a GitHub repository, and gives it a DOI, each time a GitHub Release is published; a tag alone is not enough.

1. Turn the repository on in Zenodo (zenodo.org ▸ Account ▸ GitHub, the switch beside the repository). This is the account holder's step; it adds Zenodo's webhook to the repository.
2. Optionally, before the first Release, add `.zenodo.json` (or `CITATION.cff`) to set the archive's title and creators; otherwise Zenodo takes them from the repository.
3. Publish a Release of the version: `gh release create v<version> --title "<bench> <version>" --notes "<what changed>"` (with `--target main` where the tag does not exist yet).
4. Within a minute or so Zenodo mints two DOIs: one for this release, and a concept DOI for every version, which always resolves to the latest. Find them on the repository's line under zenodo.org ▸ Account ▸ GitHub, or with `curl -s -G https://zenodo.org/api/records --data-urlencode 'q="<owner>/<repo>"' --data-urlencode sort=mostrecent --data-urlencode size=1` (`doi`, `conceptdoi`).
5. Set `about.doi: '<concept DOI>'` in `js/config.js`. The kit places the badge from it: in the About box's DOI row, linked to the DOI, with Cite as ending in the DOI; and, at each `tools/release.js`, as one line at the foot of the README (any Zenodo badge elsewhere in it is taken out). The badge is Zenodo's for the DOI; `about.doiBadge: 'https://zenodo.org/badge/<id>.svg'` (the repository's id from `gh api repos/<owner>/<repo> -q .id`) shows the latest release's DOI instead. `about.doiVersion` adds this release's own DOI to the row, and changes with every Release. A bench's site with an About page of its own carries the badge and DOI there too.

Until a bench has a DOI, the About box's DOI row says so, with a link to set it up on Zenodo, and `tools/release.js` says the same.

Every later Release is archived under the same concept DOI, so the badge and `about.doi` need no change.

## Licence

GNU General Public License v3.0: see [`LICENSE`](LICENSE). `wordcloud.js` ports the layout of [word_cloud](https://github.com/amueller/word_cloud) (© 2012 Andreas Christian Mueller, MIT License; the notice is in [`docs/wordcloud-LICENSE.txt`](docs/wordcloud-LICENSE.txt)).

## Changes

The kit's own changes are in `CHANGELOG.md`. A change is made here first; each bench then takes it by moving its submodule.

[![DOI](https://zenodo.org/badge/1414628950.svg)](https://doi.org/10.5281/zenodo.23715201)
