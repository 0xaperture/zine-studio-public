# 0xAperture | Zine Studio

<img src="assets/zine-studio.png" alt="Zine Studio icon" width="96">

**Create. Curate. Publish.**

An offline-first photography publishing workspace for turning photographs and stories into printable, handmade zines.

**Accepted release** [v2.20.3](docs/VALIDATION.md) · **Platform** Browser

## Getting started

**Save the standalone HTML file to your device and open it in a full browser.** If you already have the app, use Chrome, Edge, Samsung Internet or another browser that supports local HTML files. This showcase contains documentation only.

On mobile, a file manager, OneDrive, an in-app attachment viewer or a document preview may display the editor but block the photo picker. If tapping Add Photo does nothing, choose **Open with** and select a browser. See the [quickstart](docs/QUICKSTART.md) and [mobile troubleshooting](docs/TROUBLESHOOTING.md).

## Why I built it

Photography does not have to end on a screen. Zine Studio brings together the creative process of curating photographs, sequencing a story, designing pages and producing something tangible. It is a personal project at the intersection of photography and engineering.

## From photographs to publication

```mermaid
flowchart LR
 A[Select format] --> B[Curate photos]
 B --> C[Design pages]
 C --> D[Preflight]
 D --> E[Publish]
 E --> F[Print and fold]
 E --> G[Share digitally]
```

- Local project save and reopen; standalone browser workspace.
- Drag, resize, rotate, fit, fill and center photographs; non-destructive tonal adjustments.
- Facing-page spreads with independent photo overlays, text and QR codes.
- Format-aware thumbnails, retained pages when switching formats and integrated folding instructions.
- Advisory print preflight, including estimated image DPI and paper requirements.
- High-resolution PNG/JPEG exports, ZIP packaging and direct reader or print-edition PDFs.
- Responsive desktop and mobile workspace; unified Publish dock in the current release.

## Publication formats

| Format | Finished page size |
|---|---|
| Mini-zine | 2.75 × 4.25 in |
| Quarter Letter | 4.25 × 5.5 in |
| Half Letter | 5.5 × 8.5 in |
| A5 | 148 × 210 mm |
| US Letter | 8.5 × 11 in |

An eight-page mini-zine fits on one US Letter sheet. A four-page Half Letter booklet uses two printed sides of one duplex sheet.

## Make an eight-page mini zine

Start with one sheet of US Letter paper. Arrange the pages in reading order. The print layout places them where they need to be after folding, so some panels will look upside down on the flat sheet.

1. Save the editable project and preview the spreads.
2. Turn on the cut and fold guides, then save a PDF proof. Check that all eight panels fit on one sheet.
3. Print one side, make the center slit and fold using the [illustrated folding guide](docs/MINI_ZINE_FOLDING.md).
4. Read the folded copy from cover to cover. Check page order, caption placement and any QR code before printing more copies.

## Documentation

- [Folding guide for all five formats (PDF)](docs/Folding_Guide.pdf)

- [Features](docs/FEATURES.md) · [Architecture](docs/ARCHITECTURE.md)
- [Quickstart](docs/QUICKSTART.md) · [Publishing workflow](docs/PUBLISHING.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md) · [Mini-zine folding layout](docs/MINI_ZINE_FOLDING.md)
- [Release history](CHANGELOG.md) · [Validation](docs/VALIDATION.md) · [Roadmap](ROADMAP.md)

## Status and availability

v2.20.3 is the latest accepted baseline. All seven browser title synchronization acceptance tests passed, including new projects, renaming, reopening, empty titles, printing and desktop/mobile consistency. The preceding v2.20.2 release retains the restored desktop workspace and consolidated Publish dock from v2.20.1, and revises the eight-page mini-zine print arrangement to place the covers at the left of the bottom row. All eight mini-zine acceptance tests passed, including physical folding, correct reading order, easier folding and export parity. Full workspace regression results were not separately submitted. This repository is a portfolio showcase, not a download or source distribution. The application is intentionally excluded. No open-source license is granted by this showcase. Public documentation can still be copied or forked.

---
**0xAperture** · Photography × Engineering
