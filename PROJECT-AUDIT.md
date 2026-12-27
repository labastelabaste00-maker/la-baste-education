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
| 02 — تطور جملة ميكانيكية | Standalone RTL app with 15 topic sections. OCR coverage was completed for all 12 scanned pages and the later topics were expanded. | Human verification of OCR-sensitive equations/diagrams and browser QA remain. |
| 03 — الظواهر الكهربائية | Standalone RTL learning app with 11 source-ordered sections, searchable lessons, formulas, progress, bookmarks, quiz, dark mode, print, and RC/RL interactive calculators with plotted curves. Original 18-page PDF remains in the repository. | Complete visual equation/diagram audit and real-browser QA; simulator outputs need independent numerical test cases. |
| 04 — الأحماض والأسس | Standalone interactive app based on the 8-page source PDF. Includes eight lesson sections, equations, titration procedure, pH and dominant-form simulations, quizzes, bookmarks, progress, search, dark mode and print. | Browser testing and final equation-by-equation review. |
| 05 — التحولات النووية | Expanded the data from the 12-page source PDF into 17 lesson sections, covering nuclear composition/isotopes, α/β/γ decay, radioactive families, Segre stability, decay law, half-life, activity, carbon dating, mass defect, binding energy, units, fission, fusion, Aston curve and reactor efficiency. | Visual review of diagrams and equations, then browser testing. |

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
- Unit 02 OCR/visual review remains necessary for equations and diagrams across the scanned source.
- Unit 01 needs its source PDF rechecked before claiming full source fidelity.
- Unit 03 now has an interactive learning application and structured lesson data; the source PDF is preserved.
- Student accounts and cloud progress synchronization are not implemented; current progress is browser-local.
- GitHub Pages and Telegram Mini App are not configured or verified.
- Requested video assets have not been confirmed in the repository.
- Never commit student credentials, secrets or private student data to this public repository.


## Progress update — 2026-12-27

### Unit 03 implementation
- Added `unit-03/data.json` with 11 structured lesson sections derived from the uploaded 18-page source, including a separate lesson on graph reading and extracting the time constant.
- Replaced the PDF-reader placeholder with a standalone RTL learning app. Added lesson navigation, search, local progress/bookmarks, dark mode, print, a six-question quiz, an RC charging calculator/curve, and an RL current-rise calculator/curve.
- Verified the exact original PDF path already exists on the branch (`الوحدة 03؛ الظواهر الكهربائية.pdf`); it was not overwritten or duplicated.
- The content preserves the source's sequence and conventions. Formula diagrams and some polarity/sign conventions must still be checked visually against the source pages before release.

## Progress update — 2026-12-27

### Source review and content work
- Unit 01: `unit01.json` parses as valid JSON and contains 17 sections. The original Unit 01 PDF was not found in the visible Library listing during this pass, so its content has **not** been independently checked against the source. The existing application and data were left unchanged.
- Unit 02: completed OCR coverage of source pages 4–12 in addition to the earlier first-three-page pass. Pages 11–12 and the formula-heavy pages 6 and 8 were visually inspected. Expanded eight topic entries in `unit-02/data.json`: Kepler laws, satellite orbits, real fall in air (drag model and terminal speed), projectile equations, uniformly accelerated motion and graph interpretation, work and energy, energy balance, and motion on an inclined plane. Data remains 15 sections.
- Unit 03: the owner's later instruction superseded the earlier decision to leave it aside. The PDF-reader placeholder was replaced by the 11-section interactive learning app described above; the original PDF remains preserved.
- Unit 04: extracted and reviewed the text of the complete eight-page source PDF against the standalone lesson application. The app already covered the source topics (acid/base pairs, pH, equilibrium, Ka/pKa, dominant form and indicators, pH-metric titration, and strong/weak titration cases). Added an explicit correction note for a source-table typo: at 25°C, pH = 7 is neutral and pH > 7 is basic, not acidic.
- Unit 05: the existing 17-section nuclear-transformation dataset remains in place.

### Static checks completed
- Parsed `unit-01/unit01.json`, `unit-02/data.json`, `unit-03/data.json`, and `unit-05/data.json` as JSON successfully; section counts are 17, 15, 11, and 17 respectively, with no duplicate section titles.
- Checked all five unit HTML entry points for Arabic RTL direction, viewport metadata, a script element, closing HTML tag, theme handling, and local progress storage.
- Confirmed the data-loading references are present for Units 01, 02, 03, and 05; Unit 04 is self-contained.
- These are source/static checks only. No real browser automation, cross-device rendering, interaction test, accessibility audit, or production deployment was performed.

### Remaining blockers / next work
- Unit 01 source-PDF comparison remains blocked until its original PDF is made visible in the Library or supplied again.
- Unit 02 OCR text for scanned pages can contain recognition errors; equations and diagrams still need a complete page-by-page human verification.
- Browser QA is still required for every button, search, lesson navigation, bookmarks, progress persistence, simulations, and mobile/desktop layouts.
- Student accounts, cloud synchronization, Telegram Mini App integration, and GitHub Pages/hosting are not configured or verified.
- Requested intro/advertising video assets are still not confirmed in the repository.
- No merge to `main` has been performed; continue work on `project-audit-and-rebuild` only.


## Final static verification pass — 2026-12-27
- Replaced the root `index.html`, which had contained a duplicate Unit 01 JSON payload despite its HTML filename, with a responsive Arabic RTL landing page linking to all five unit applications.
- Reconciled the Unit 03 count at 11 sections in its navigation, structured data, and audit. Corrected the Unit 03 progress label from 10 to 11.
- Rechecked the five unit HTML entry points: all contain RTL and viewport metadata, responsive CSS, theme handling, and local progress/bookmark storage. All JavaScript blocks passed a syntax-parse check; no missing static DOM selector targets or duplicate HTML IDs were found.
- Rechecked structured data: Unit 01 JSON (17 sections), Unit 02 (15), Unit 03 (11), and Unit 05 (17) parse successfully and have no duplicate lesson titles. Unit 01 uses nested `content` records rather than a `body` field.
- These checks do not replace browser execution. Real browser interaction, responsive rendering, accessibility, equation/diagram fidelity, and simulator numerical test cases remain unverified.


## Follow-up quality improvements — 2026-12-27
- Added visible lesson-completion progress bars to Units 02 and 05; progress is recalculated from locally stored completion markers.
- Added print-specific styles to Units 02 and 05.
- Repaired and re-parsed both updated JavaScript blocks after the progress-bar change.
- Added `QA-CHECKLIST.md` with explicit automated checks, per-unit manual browser checks, source verification tasks, deployment/backend requirements, Telegram Mini App requirements, and video asset checks.
- Linked the QA checklist from README.
- No browser automation or live deployment was performed; those items remain explicitly unchecked in the checklist.


## Follow-up verification — 2026-12-27

### RC/RL simulator update
- Added selectable RC capacitor charging/discharging modes using uC=E(1-e^(-t/RC)) and uC=E e^(-t/RC).
- Added selectable RL current establishment/decay modes using i=I0(1-e^(-t/τ)) and i=I0e^(-t/τ), with I0=E/(R+r) and τ=L/(R+r).
- Added invalid/empty input handling so old numerical results are cleared rather than left visible.
- Independent numerical regression values were recorded in QA-CHECKLIST.md. These are equation-level checks only, not browser tests. The RL decay configuration still needs comparison with the exact source circuit/diode arrangement.

### Visual source inspection (partial)
- Unit 02: visually inspected source pages 1–4 of اقمار.pdf. Confirmed the displayed reference-frame definitions, position/velocity/acceleration vectors, central-difference velocity estimate, Newton laws, circular-motion relations, and Kepler diagrams are present in the source. Remaining pages 5–12 still require the same visual audit; no full source sign-off is claimed.
- Unit 05: visually inspected source pages 1–4 of the 12-page nuclear transformations PDF. Confirmed nuclear notation, isotope definitions, alpha/beta decay changes, gamma emission, radioactive-family illustration, Segre N-Z diagram, and half-life/decay-constant relations. Remaining pages 5–12 still require visual review; no full source sign-off is claimed.

### Video asset discovery
- Found two Library copies of the same SaveClip.App_AQOt8vzq...mp4; SHA-256 hashes match, so they are exact duplicates, not two separate videos.
- The video is H.264/AAC, 720×1280, 30 fps, duration about 10.15 s. A sampled frame shows a dark laboratory scene with a lit flask and glowing liquid. Its intended role (Unit 02 intro, Unit 03 intro, or advertisement) is not established from the filename/visual alone.
- No separate Unit 02 intro or confirmed independent advertisement asset was identified in the current Library listing.
- Unit 01 original PDF was not found in the current Library listing/search; the 17-section app data remains unverified against the original source.


## Unit 01 source audit — 2026-12-27

The user uploaded the original 12-page Unit 01 PDF. All pages were visually inspected, including the solution-preparation diagrams, conductivity cell, redox titration apparatus, reaction-progress plots, half-life curves, kinetic collision diagrams, and final glossary pages. The existing 17-section `unit01.json` structure broadly covers the source topics. The app data was completed with purity/mass-percentage formulas and the glossary entries for instantaneous and volumetric reaction rates. A source inconsistency was found on page 2: it prints `f=V2/V1=c2/c1` beside `c1V1=c2V2`; the app now uses the algebraically consistent `f=V2/V1=c1/c2` and documents the correction. This is a source/content review, not a browser test.
