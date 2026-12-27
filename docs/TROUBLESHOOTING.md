# Troubleshooting

## Mobile photo picker will not open

A preview can show the editor without allowing file selection. Save any work you can before closing the preview.

1. Download the standalone HTML to a local folder such as Downloads.
2. Choose **Open with** and select Chrome, Samsung Internet or another full browser that supports local HTML. Avoid file manager previews, OneDrive previews, in-app attachment viewers and document previews.
3. Try adding one local photo. If the picker still does not appear, try another compatible browser and record the device, browser and Zine Studio version.

## Other issues

| Symptom | Suggested action |
|---|---|
| Save or export does not download | Download the app locally and open in full Chrome or Edge, not OneDrive/file-manager preview; check browser download permissions |
| Large export fails | Try 300 or 150 DPI, lower JPEG quality or export fewer pages |
| Font looks different | Check local font availability and fallback rendering |
| Editor and print page counts differ | Editor counts logical pages; print counts imposed sides |
| Mini-zine folds in the wrong order | Check that the top row is 7, 6, 5, 4 upside down and bottom row 8, 1, 2, 3 upright; cut only the center slit; use the current folding guide |
| Quarter Letter duplicates appear | Expected: the imposed sheet makes two identical sets; cut across the center and keep each set separate |
| Duplex reverse is upside down | Check paper orientation and flip setting on a numbered proof; avoid printer booklet mode |
| QR does not scan | Verify URL, size, contrast and printed proof |
| Printed size differs | Select actual size (100%), correct paper and duplex settings |
| Browser tab retains old project title | Use v2.20.3; create, rename or reopen a project and verify the tab title updates |
| Candidate layout is unsuitable | Keep and use the accepted v2.20.3 baseline; report device, browser, format and reproduction steps |

Back up project files before switching versions. Do not publish project files containing private images or metadata.

See the [current folding guide (PDF)](Folding_Guide.pdf) and [publishing workflow](PUBLISHING.md) for format-specific printing.
