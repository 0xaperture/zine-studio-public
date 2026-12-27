# Validation and release gates

Reported user acceptance: v2.16.1 10/10; v2.17 13/13; v2.18 17/17; v2.19 PDF 19/19; v2.19.1 16/16. Desktop and mobile were included in the reported v2.19.1 tests. Thumbnail orientation (ZS-011) and hidden spread overlays (ZS-012) were closed after user testing.

Workspace regression checks inherited from v2.20.1: verify version, desktop controls below canvas, reduced clutter, canvas resizing, thumbnail collapse, Publish access, unchanged mobile arrangement, and editing/save/export regression. These are planned checks, not completed results.

No independent cross-browser, accessibility, security or physical print certification is claimed.

## v2.20.2 — accepted (8/8)

| User acceptance criterion | Result |
|---|---|
| Version displays v2.20.2 | Pass |
| Front cover occupies former page 7 position | Pass |
| Back cover occupies former page 6 position | Pass |
| Remaining pages are arranged correctly | Pass |
| PDF and image exports match print preview | Pass |
| Folding guide reflects the new arrangement | Pass |
| Physical folding produces correct reading order | Pass |
| New arrangement is easier to fold | Pass |

No failures reported. v2.20.2 was the accepted baseline before v2.20.3. These results cover the submitted mini-zine checklist; the separate full workspace regression checklist remains unreported.

## v2.20.3 — accepted (7/7)

| User acceptance criterion | Result |
|---|---|
| Version displays v2.20.3 | Pass |
| New Zine resets browser title | Pass |
| Renaming a project updates browser title immediately | Pass |
| Opening a saved project updates browser title | Pass |
| Empty project title displays Untitled zine | Pass |
| Browser title remains correct after printing | Pass |
| Behavior is consistent on desktop and mobile | Pass |

All seven reported tests passed, including the separately submitted final empty-title test. No failures or pending tests in this checklist. v2.20.3 is the accepted regression baseline for v2.21 Undo/Redo. These results do not establish completion of the separate workspace regression checklist.

## Documentation refresh — December 27, 2026

The public showcase includes a revised, branded [folding guide (PDF)](Folding_Guide.pdf) covering all five formats and the accepted mini-zine imposition. The guide was checked against the accepted v2.20.3 application instructions and the rendered PDF was visually reviewed. The previous standalone PDF diagram has been superseded. This is a documentation refresh, not a new application release or a new physical print acceptance test.
