# 0xAperture | Zine Studio

**Create. Curate. Publish.**

An offline-first photography publishing workspace for turning photographs and stories into printable, handmade zines.

![Project status](https://img.shields.io/badge/status-personal%20project-555) ![Version](https://img.shields.io/badge/version-2.7-555) ![Platform](https://img.shields.io/badge/platform-browser-555)

## Why I built it

Photography does not have to end on a screen. Zine Studio explores a more intentional way to curate photographs, pair them with words, and create something tangible. It brings layout, sequencing and print preparation into one workspace without requiring desktop publishing software.

## Features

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

The eight-page mini zine is designed for a single US Letter sheet with a center slit and folds.

## Workflow

```mermaid
flowchart LR
 A[Select format] --> B[Import photos]
 B --> C[Sequence and design]
 C --> D[Preview and impose]
 D --> E[Print or export]
 E --> F[Fold and assemble]
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Feature overview and workflow](docs/FEATURES.md)
- [Illustrated folding guide (PDF)](docs/Folding_Guide.pdf)
- [Development history](CHANGELOG.md)
- [Potential future enhancements](ROADMAP.md)

## Project status

Version 2.7 is a personal software project under active refinement. Browser and printer behavior can vary; proof prints are recommended. Some fonts require local installation.

## Source availability

This repository is a documentation and portfolio showcase, not a source-code distribution. The application HTML is intentionally not included. No open-source license is granted by this showcase.

---
**0xAperture** · Photography × Engineering
