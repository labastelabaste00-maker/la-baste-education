# La Baste Education — Project Audit

Audit date: 2026-12-25

## Repository baseline
- Default branch: `main`
- Working branch: `project-audit-and-rebuild`
- Existing root files on `main`: `README.md`, `index.html`, `اقمار.pdf`, `كهرباء.pdf`, `الوحدة 03؛ الظواهر الكهربائية.pdf`, `كيمياك باك.pdf`, `كيمياك باك (2).pdf`, `نووي وحدة 5.pdf`, plus two tiny placeholder files. The newly added Unit 03 PDF is present on `main` (7,125,213 bytes; blob SHA `59fa9b5c1bc312127ec6a9ec82ea06974a800b08`); it is not yet present on the working branch. Its filename and repository metadata identify it as the intended Unit 03 source, but its page content still needs extraction and review.
- The two chemistry PDF paths have the same Git blob SHA and size (5,091,383 bytes), so they are byte-identical in Git.
- Current `index.html` is JSON data for the unit "المتابعة الزمنية لتحول كيميائي", not an HTML document. Preserve its source data before replacing or restructuring it.

## Implementation progress
- Unit 03 source PDF is present on the working branch with the same Git blob SHA as the user's `main` upload; original `main` was not modified.
- Unit 01 has an independent RTL HTML application at `unit-01/index.html` and structured source data at `unit-01/unit01.json` (17 sections from the existing JSON source). It includes section navigation, search, completion tracking, bookmarks, and light/dark theme using local browser storage. Content still requires page-by-page comparison with the original PDF and browser QA.
- Unit 02 has an independent RTL app at `unit-02/index.html` with a first-pass lesson outline in `unit-02/data.json`, based on the 12-page scanned PDF. It is not yet a complete transcription of all source details and formulas.
- Unit 05 has an independent RTL app at `unit-05/index.html` with a first-pass outline in `unit-05/data.json`. It is not yet a complete transcription or full source-to-app verification.
- Unit 03 has a separate PDF-reader page at `unit-03/index.html` pointing to the source PDF. The lessons have not yet been converted into an interactive learning app because the binary PDF cannot currently be extracted through the available GitHub text fetch path.

## Intended independent learning apps
1. Unit 01 — المتابعة الزمنية لتحول كيميائي
2. Unit 02 — تطور جملة ميكانيكية (the existing `اقمار.pdf` is to be renamed/reclassified only after verifying its contents)
3. Unit 03 — الظواهر الكهربائية
4. Unit 05 — التحولات النووية

## Required media
- Unit 02 intro video: user-designated file beginning `SaveClip.App_AQP9diUr...`
- Unit 03 intro video: user-designated file beginning `SaveClip.App_AQOt8vzq...`
- Chemistry pre-entry promotional video: identify whether one of the two supplied MP4s is intended for this role or whether it is a separate asset; do not assume.

## Chemistry learning experience requirements
- Keep every source heading identified by the blue bar and preserve all educational content.
- Independent practical experiment for each applicable lesson heading.
- Guided experiment that runs step by step, with a stage sidebar and explanations.
- Individual practice mode with predefined, fixed values.
- Realistic, clearly visible lab equipment and controllable solution choices.
- Handwriting-style lab board for observations.
- Distinct chemistry identity, brief promotional intro, and La Baste Education branding.

## Safety and publication constraints
- Do not overwrite or delete source PDFs.
- Do not publish student-private data, tokens, or credentials in this public repository.
- A static GitHub Pages site can host HTML/CSS/JS, but it cannot provide secure server-side authentication or database enforcement by itself.
- GitHub Pages content is publicly accessible; do not place protected course assets there unless public access is intended.

## Blocking items before accurate course conversion
- The correct Unit 03 PDF is copied to the working branch, but its pages/content still need extraction and review. The video file beginning `SaveClip.App_AQOt8vzq...` is present in the user's Library (duplicate copies); the separately designated Unit 02 intro file beginning `SaveClip.App_AQP9diUr...` has not been located. The chemistry promotional clip is still not identified.
- Existing PDFs must be inspected page-by-page before mapping them to units; filenames alone are not sufficient.
- Build and test the learning apps only after source PDF and video assets are available and verified.

## Next implementation sequence
1. Extract and verify all pages of the four source PDFs, especially the Unit 03 PDF, and identify the missing Unit 02 intro video and chemistry promotional clip.
2. Extract the complete PDF text and identify blue-bar lesson headings.
3. Preserve source content as structured data.
4. Complete and QA the Unit 01 chemistry app as the reference implementation.
5. Build the other three independent HTML apps with subject-specific visual identities.
6. Test navigation, media playback, progress persistence, guided experiments, individual mode, and mobile layout.
7. Review the deployment and public-access implications before enabling GitHub Pages.
