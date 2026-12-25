# La Baste Education — Project Audit

Audit date: 2026-12-25

## Repository safety
- Default branch: main (not modified by this work).
- Working branch: project-audit-and-rebuild.
- Original source PDFs were preserved.

## Current deliverables
- unit-01/index.html + unit-01/unit01.json: interactive RTL study shell and 17 source sections.
- unit-02/index.html + unit-02/data.json: initial mechanical unit; full source-page verification remains outstanding because the PDF is image-scanned.
- unit-03/index.html: PDF reader linked to the original 18-page electrical phenomena source; not yet converted to verified interactive lessons.
- unit-04/index.html: standalone interactive acids-and-bases unit based on the 8-page PDF «تطور جملة كيميائية نحو حالة التوازن». Includes eight lesson sections, equations, titration procedure, pH and dominant-form simulations, per-lesson quizzes, bookmarks, progress, search, dark mode and print.
- unit-05/index.html + unit-05/data.json: initial nuclear unit based on the source PDF; full page-by-page verification remains outstanding.
- README.md: unit directory navigation.

## Unit 04 source coverage
1. Brønsted acids/bases and conjugate pairs.
2. Aqueous solutions, pH, water ion product and pH measurement.
3. Chemical equilibrium, reaction quotient, equilibrium constant and final advancement.
4. Acid constant Ka and pKa.
5. Dominant acid/base form, indicator equilibrium and percentages.
6. pH-metric titration setup and procedure.
7. Strong acid/strong base equivalence.
8. Weak acid/strong base and weak base/strong acid equivalence.

Scientific correction: the PDF's pH>7 classification line appears to contain a typo; the app correctly classifies pH>7 as basic.

## Validation still outstanding
- Browser-based functional testing on mobile and desktop.
- Unit 03: 18-page PDF is present in the repository, but page content has not yet been extracted and reconciled into lessons.
- Unit 02: scanned PDF requires OCR and page review.
- Unit 01 and unit 05: complete page-by-page source reconciliation.
- Student accounts/cloud sync: not implemented; current progress is browser-local.
- GitHub Pages and Telegram Mini App: not configured or verified.
- Requested video assets: not confirmed in the repository.
