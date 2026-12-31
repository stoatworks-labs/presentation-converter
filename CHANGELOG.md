# Changelog

All notable changes to this project are recorded here. Versions follow
[semantic versioning](https://semver.org/).

## [Unreleased]

## [0.3.2] — 2026-12-31

A dependency release. No conversion behaviour changed.

### Changed

- fast-xml-parser 5.12.2, fflate 0.8.4 and chokidar 6.0.1, and the toolchain packages.

## [0.3.0] — 2026-10-24

### Added

- **A PowerPoint engine** (macOS). A `.pptx` or `.ppt` with no LibreOffice to hand goes to
  PowerPoint before Keynote, so it is drawn in the deck's own fonts. It works on a copy in
  PowerPoint's own sandbox folder, so it never asks for folder access, and it leaves alone
  any deck you already have open. `--pdf-engine powerpoint` forces it.

### Fixed

- **Keynote is chosen by bundle id.** Keynote 14.5 and Keynote Creator Studio install side
  by side, both called Keynote, and the engine asked for one by name. With both installed,
  14.5 opens to an "out of date" dialog, and a conversion sent to it hangs. Creator Studio now
  comes first, and `doctor` says which Keynote it will drive.
- A deck you already have open in Keynote is recognised by its document id, not its name, so
  it is never closed under you.
- A damaged deck now fails with a message saying so, instead of "null is not an object".

## [0.2.3] — 2026-10-06

A dependency release. No conversion behaviour changed.

### Changed

- The web UI is built with **Vite 8.3.1**, and the toolchain packages moved on
  (`@electron-toolkit/eslint-config-ts` 4, the npm minor-and-patch group).

## [0.2.2] — 2026-09-17

A version-labelling release. No conversion behaviour changed.

### Fixed

- **The Nextcloud app tarball on v0.2.1 was named `presentationconverter-0.1.2.tar.gz`.**
  The 0.2.1 bump reached the npm packages and not `appinfo/info.xml`, so a Nextcloud
  instance on 0.1.2 saw no upgrade, and `VERSION` in `packages/core/src/version.ts` —
  the number every sidecar names — stayed at 0.2.0. Both were brought up on main on
  2026-09-10; this is the first tag that ships them.

### Changed

- Toolchain and type packages moved on: `vite`, `@types/node`, and the React family.

## [0.2.1] — 2026-09-04

A dependency and toolchain release. No conversion behaviour changed.

### Changed

- **React 19**, and the global JSX namespace it removes.
- Runtime dependencies moved on: `express` 5, `commander` 15, `chokidar` 5, `qs` 6.16.0,
  `@types/node` 26, and the Vite toolchain.

### Fixed

- `qs` advisory cleared by way of the `express` 5 move.

## [0.2.0] — 2026-08-18

### Added

- **A CI workflow**, so a pull request gets a status check.

### Changed

- The release and CI actions moved to current majors (`checkout`, `setup-node`,
  `upload-artifact`, `download-artifact`, `action-gh-release`).

## [0.1.2] — 2026-08-03

A security and packaging release. No conversion behaviour changed.

### Fixed

- **`fast-xml-parser` moved to v5**, clearing the XMLBuilder injection advisory.
- **The published tarballs were named 0.1.1.** The first v0.1.2 tag bumped only the root
  `package.json`, and `npm pack` reads each workspace package's own version — so the
  release advertised a version it did not contain. That tag and release were withdrawn.
  Bumping all four workspace packages then exposed the second half of it: `cli` and
  `server` pin their siblings by exact version, so they would have shipped depending on a
  0.1.2 sibling that did not exist.
- **The Nextcloud app was still going out labelled 0.1.1.** The release tars it straight
  from `appinfo/info.xml`, which is a fifth version number nothing else touches.

### Added

- A Download section with direct per-platform links, and `AGENTS.md`.
- A Dependabot config, so version drift stops being invisible.

### Changed

- The README points at the re-filmed tour.

## [0.1.1] — 2026-07-30

A maintenance release. No conversion behaviour changed.

### Added

- **Built-in logging and crash diagnostics.** Structured logging through the vendored
  `diag` module, and `--collect-diagnostics` to gather a run into a single bundle. File
  writes are synchronous on purpose — an async stream loses the crashing run's log. See
  [docs/diagnostics.md](docs/diagnostics.md).
- A walkthrough video, linked from the README.
- Sponsor button configuration (GitHub Sponsors and Liberapay).

### Fixed

- **The v0.1.0 release carried no artefacts.** The workflow built them and then failed to
  attach them, so the release page offered nothing to download. They are attached now.
- Internal workspace version pins are bumped alongside the package versions, so a fresh
  install of the CLI resolves the matching `core` rather than the previous one.

### Changed

- GitHub URLs throughout the docs now point at the `stoatworks-labs` account.

## [0.1.0] — 2026-07-29

First release. Converts Keynote, PowerPoint, Google Slides, Canva and OpenDocument
presentations to PDF, and recovers the presenter notes into a `.notes.json` sidecar.

### Core

- **Presenter-notes sidecar.** Every conversion writes `<name>.notes.json` beside the PDF,
  mapping PDF page numbers to note text, with per-slide detail, provenance and the engines
  used. Format documented in [docs/sidecar-format.md](docs/sidecar-format.md).
- **Hidden-slide reconciliation.** Exporters silently drop hidden and skipped slides, so a
  deck's slide count and its PDF's page count routinely disagree — a 4-slide Keynote deck
  with one skipped slide exports 3 pages. The PDF is read back and the mapping reconciled,
  recorded as `alignment: exact | adjusted | mismatch`. A `mismatch` is reported rather
  than quietly emitting notes that are a page out.
- **Notes extraction independent of PDF rendering.** For Office and ODF formats the notes
  are parsed from the source package's XML, never from the renderer, so they are the
  author's exact text on any platform and work headless with no application installed.

### Formats

| Format | PDF rendered by | Notes read from |
| --- | --- | --- |
| `.key` | Keynote (macOS) | Keynote |
| `.pptx` | LibreOffice, or Keynote on macOS | the `.pptx` package (OOXML) |
| `.ppt` | LibreOffice | promoted to `.pptx`, then the package |
| `.odp` | LibreOffice | the `.odp` package (ODF) |
| Google Slides | Drive export | Slides API |
| Canva | PPTX export, rendered locally | the exported `.pptx` (OOXML) |

### Interfaces

- **CLI** — `convert`, `batch`, `watch`, `serve` and `doctor`, all with `--json` and a
  non-zero exit when anything fails.
- **GUI** — individual files, whole folder, watch folder and settings, with live progress
  over server-sent events.
- **Library** — `@presentation-converter/core` for embedding in other apps.
- **Nextcloud app** — keeps PDFs of every presentation in a folder tree up to date, using
  LibreOffice locally and optionally forwarding `.key` files to a paired macOS worker.

### Notable behaviour

- Batches mirror the input folder tree, run incrementally (a repeat over an unchanged
  folder takes milliseconds), and refuse to convert two decks whose outputs would collide
  rather than silently overwriting one with the other.
- Watch folders wait for a file to stop changing before converting, because authoring apps
  write a deck in several passes.
- Cloud presentations are addressed by URL, with output named from the deck's title.
- Credentials are stored in the user config directory at mode `0600`, and are never
  returned to the browser. Environment variables take precedence.

### Known limitations

- The **Nextcloud app has not been run against a live server** — it was written on a
  machine with neither PHP nor Docker, so it has never been executed or lint-checked. See
  [docs/nextcloud.md](docs/nextcloud.md).
- **Live OAuth round trips are unverified** for both Google and Canva; each needs real
  credentials and a human at the consent screen. The endpoints, PKCE generation, credential
  storage and consent URLs are verified.
- The **LibreOffice engine is unverified** — LibreOffice was not installed on the
  development machine, so Office and ODF rendering was exercised through Keynote instead.
- Keynote cannot run on Linux, so a Linux host needs a paired Mac for `.key` files.

[0.1.1]: https://github.com/stoatworks-labs/presentation-converter/releases/tag/v0.1.1
[0.1.0]: https://github.com/stoatworks-labs/presentation-converter/releases/tag/v0.1.0
