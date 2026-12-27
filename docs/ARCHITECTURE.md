# Architecture

Standalone HTML, CSS and JavaScript run in a full browser. No dedicated server is required for the core workflow. The diagram describes logical responsibilities, not separate deployed services.

```mermaid
flowchart TD
 I[Local photos] --> S[Project state]
 E[Responsive editor] <--> S
 S <--> F[Local project file]
 S --> R[Page renderer]
 R --> V[Canvas and thumbnails]
 R --> P[Print imposition]
 S --> C[Advisory preflight]
 R --> X[Raster export]
 P --> X
 X --> Z[PNG JPEG ZIP]
 X --> D[Direct raster PDF]
 P --> B[Browser print]
 R --> H[Digital HTML edition]
```

Project state holds metadata, ordered pages, photo layers, transforms, text, QR links and retained mini-zine pages. The renderer composes page content and spreads; imposition arranges pages for physical output. Direct PDF generation embeds rasterized pages with physical dimensions. Export uses browser rendering and local downloads. No API keys are required for the core workflow.

## Project identity

The browser document title reflects current project metadata, with the application branding as a suffix. v2.20.3 synchronizes it on project creation, renaming, reopening and return from printing; blank titles use Untitled zine.

## Tradeoffs

Raster PDF text is not selectable. Fonts may depend on local availability. High-resolution exports consume memory; a 42-megapixel per-image guard is used. Browser download behavior, font rendering and printer scaling vary. Project and digital HTML files may contain embedded personal photographs. No independent security audit is claimed.
