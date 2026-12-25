# La Baste Education — Project Audit

Audit date: 2026-12-25

## Repository safety
- Default branch: `main` (not modified).
- Active work branch: `project-audit-and-rebuild`.
- Original source PDFs were preserved; no source PDF was deleted or overwritten.

## Unit status

| Unit | Current state | Remaining work |
|---|---|---|
| 01 — المتابعة الزمنية لتحول كيميائي | Standalone RTL app with 17 sections, search, progress and bookmarks. | Reconcile all sections against the original PDF and test in a browser. |
| 02 — تطور جملة ميكانيكية | Standalone RTL app with 15 topic sections. The 12-page source is image-scanned. OCR successfully yielded readable text for the first three pages; the first six topic entries were refined from those pages. Later pages still need visual/OCR review. | Verify all remaining source pages and refine the lessons and formulas; test mechanics calculations and navigation. |
| 03 — الظواهر الكهربائية | PDF reader linked to the original 18-page source. | Intentionally left for the project owner to build later, as requested. |
| 04 — الأحماض والأسس | Standalone interactive app based on the 8-page source PDF. Includes eight lesson sections, equations, titration procedure, pH and dominant-form simulations, quizzes, bookmarks, progress, search, dark mode and print. | Browser testing and final equation-by-equation review. |
| 05 — التحولات النووية | Expanded the data from the 12-page source PDF into 16 lesson sections, covering nuclear composition/isotopes, α/β/γ decay, radioactive families, Segre stability, decay law, half-life, activity, carbon dating, mass defect, binding energy, units, fission, fusion, Aston curve and reactor efficiency. | Visual review of diagrams and equations, then browser testing. |

## Unit 04 source coverage
1. Brønsted acids/bases and conjugate pairs.
2. Aqueous solutions, pH, water ion product and pH measurement.
3. Chemical equilibrium, reaction quotient, equilibrium constant and final advancement.
4. Acid constant Ka and pKa.
5. Dominant acid/base form, indicator equilibrium and percentages.
6. pH-metric titration setup and procedure.
7. Strong acid/strong base equivalence.
8. Weak acid/strong base and weak base/strong acid equivalence.

Scientific correction: the PDF's pH>7 classification line appears to contain a typo; the app classifies pH>7 as basic.

## Validation and platform work still outstanding
- No browser-based functional test has yet been completed; do not treat the units as release-ready.
- Verify all lesson content against original PDF pages, including figures, tables and mathematical notation.
- Unit 02 needs OCR/visual review for pages beyond the first three.
- Unit 01 needs its source PDF rechecked before claiming full source fidelity.
- Unit 03 remains intentionally a PDF reader until the owner builds it.
- Student accounts and cloud progress synchronization are not implemented; current progress is browser-local.
- GitHub Pages and Telegram Mini App are not configured or verified.
- Requested video assets have not been confirmed in the repository.
- Never commit student credentials, secrets or private student data to this public repository.
