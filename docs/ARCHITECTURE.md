# Architecture | Zine Studio

Version 2.7 · 0xAperture

## Design approach

A standalone HTML application uses browser-native HTML, CSS and JavaScript to combine editing, layout and output. No dedicated application server is required for the core workflow.

```mermaid
flowchart TD
 U[User] --> E[Editor controls]
 I[Local image files] --> S[Project state]
 E --> S
 S --> R[Page renderer]
 R --> V[Editor and spread previews]
 S --> P[Imposition and print preparation]
 P --> O[Browser print / PDF]
 S --> D[Digital export]
 S <--> F[Local project files]
```

## Logical components

| Component | Responsibility |
|---|---|
| Project state | Publication metadata, ordered pages, images and layout settings |
| Editor | Page management, image transforms and text styling |
| Renderer | Composes pages and editing previews |
| Imposition | Arranges logical pages on printable sheets |
| Print preparation | Assembles print layout and waits for images and fonts |
| Export | Local project persistence and digital output |
| QR generation | Creates printable links from supplied URLs |

These are conceptual responsibilities, not a claim that the source is divided into separate modules.

## Reading order and print order

The editor keeps pages in reading order. The spread preview shows which pages face each other. For print, imposition rearranges pages on a sheet so they appear in the intended sequence after folding. A digital export skips that step.

## Constraints and tradeoffs

Local processing reduces deployment complexity. Browser memory limits can affect large photo collections; font availability, print scaling, margins and duplex behavior depend on the local environment. A physical proof is the final check for page order, legibility and alignment. Project files should be backed up and treated as potentially containing personal photographs. No independent security or cross-browser audit is claimed.
