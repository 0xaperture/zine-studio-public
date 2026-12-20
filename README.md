# 0xAperture | Zine Studio

**Create. Curate. Publish.**

An offline-first photography publishing workspace for turning photographs and stories into printable, handmade zines.

![Project status](https://img.shields.io/badge/status-personal%20project-555) ![Version](https://img.shields.io/badge/version-2.7-555) ![Platform](https://img.shields.io/badge/platform-browser-555)

## Why I built it

Photography does not have to end on a screen. Zine Studio explores a more intentional way to curate photographs, pair them with words, and create something tangible. It brings layout, sequencing and print preparation into one workspace without requiring desktop publishing software.

## Available in v2.7

- Standalone browser-based editor with local project save and open.
- Drag, resize and rotate photographs; arrange images in multiple layouts.
- Custom text layers, cover headings, captions, font choices and alignment.
- Page sequencing, duplication and two-page layout previews.
- QR codes for linking printed work to an online portfolio or story.
- Print imposition, optional cut/fold guides and configurable safe margins.
- Print/PDF and digital zine export.

## Supported formats

| Format | Finished page size |
|---|---|
| Mini zine | 2.75 × 4.25 in |
| Quarter letter | 4.25 × 5.5 in |
| Half letter | 5.5 × 8.5 in |
| A5 | 148 × 210 mm |
| US Letter | 8.5 × 11 in |

## Make an eight-page mini zine

Start with one sheet of US Letter paper. Arrange the pages in reading order. The print layout places them where they need to be after folding, so some panels will look upside down on the flat sheet.

1. Save the editable project and preview the spreads.
2. Turn on the cut and fold guides, then save a PDF proof. Check that all eight panels fit on one sheet.
3. Print one side, make the center slit and fold using the [illustrated folding guide](docs/Folding_Guide.pdf).
4. Read the folded copy from cover to cover. Check page order, caption placement and any QR code before printing more copies.

## Workflow

```mermaid
flowchart TD
 A[Choose a format and import photos] --> B[Arrange pages and captions]
 B --> C[Save the editable project]
 C --> D[Preview spreads]
 D --> E[Export a digital zine]
 D --> F[Check print layout and save a PDF proof]
 F --> G[Print and assemble a test copy]
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Feature overview and workflow](docs/FEATURES.md)
- [Illustrated folding guide (PDF)](docs/Folding_Guide.pdf)
- [Development history](CHANGELOG.md)
- [Potential future enhancements](ROADMAP.md)

## Print limitations

Some fonts require local installation. Browser scaling and printer margins can affect alignment. Test one folded copy before printing a batch.

## Planned improvements

The [roadmap](ROADMAP.md) lists ideas under consideration, including image resolution warnings, reusable templates and font checks. These features have no scheduled release.

## Source availability

This repository is a documentation and portfolio showcase, not a source-code distribution. The application HTML is intentionally not included. No open-source license is granted by this showcase.

---
**0xAperture** · Photography × Engineering
