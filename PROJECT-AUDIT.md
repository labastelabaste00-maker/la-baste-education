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
- Unit 01 has an independent RTL HTML application at `unit-01/index.html` and its complete structured source data at `unit-01/unit01.json` (17 sections). It includes section navigation, search, completion tracking, bookmarks, and light/dark theme using local browser storage.
- The Unit 01 app is an initial implementation and still requires browser-level QA and content verification against the original PDF.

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
- The correct Unit 03 PDF has now been located on `main` as `الوحدة 03؛ الظواهر الكهربائية.pdf`; it still needs to be copied to the working branch and its pages/content verified. The working branch currently does not contain this newly added PDF. The two assigned MP4 videos are still not present in the repository tree.
- Existing PDFs must be inspected page-by-page before mapping them to units; filenames alone are not sufficient.
- Build and test the learning apps only after source PDF and video assets are available and verified.

## Next implementation sequence
1. Copy the verified Unit 03 source PDF from `main` to the working branch without changing `main`; obtain/verify the remaining exact source PDFs and the two assigned MP4 files and separately identify the chemistry promotional clip (if distinct).
2. Extract the complete PDF text and identify blue-bar lesson headings.
3. Preserve source content as structured data.
4. Build the chemistry unit as the first complete reference implementation.
5. Build the other three independent HTML apps with subject-specific visual identities.
6. Test navigation, media playback, progress persistence, guided experiments, individual mode, and mobile layout.
7. Review the deployment and public-access implications before enabling GitHub Pages.
