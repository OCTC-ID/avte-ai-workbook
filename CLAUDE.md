# AI and Your Teaching: project notes

A workbook (eBook) for Week 7 of the AVTE Vet Tech New Faculty Academy. Static HTML, CSS, and JS; published with GitHub Pages at https://octc-id.github.io/avte-ai-workbook/

## Language

Follow Stephanie's language notes: https://github.com/stephs-stuff/steph-ai-style

For this workbook in particular:
- Coaching and friendly, still professional. Second person ("you"), contractions, plain verbs, short sentences.
- "Test or assignment" over "assessment," except where it echoes the academy's Week 5 title.
- No higher-ed jargon ("pedagogical," "leverage," "scaffold"). "Authentic assessment" is fine as a named idea: it's introduced and explained once in Chapter 6 ("one that asks students to apply what they know to a real situation, the way they would on the job"); elsewhere, plain wording like "the work students will do on the job" is fine.
- Ask one plain question at a time. Avoid compressed either/or questions like "find this answer, or show they can do it?"; say what you're asking ("What would a student need to do to complete this?").
- No punchy "it's X, not Y" lines, no "here's the thing," no forced three-part slogans.
- Em dashes, semicolons, colons, and ellipses are fine when they're well used and used sparingly. Don't strip them out to avoid sounding like AI, and don't add them to sound like Stephanie.
- No "statement, phrase" titles or lines: a heading or label with a phrase tacked on after a comma ("Three lines, with your teaching eye," "Annie, done with AI," "Keep going, one change at a time"). Write one plain heading or a full sentence ("Three lines to read with your teaching eye," "Annie with AI").
- The three labels (No AI, AI-supported, AI-integrated) are set in italics when they appear in running text ("Save <em>No AI</em> for work you can see happen"), the way style guides treat a term used as a term. They stay bold in the Chapter 7 and label-maker definition lists and plain on buttons, choices, and dropdowns. Don't put them in quotation marks.
- No slogan-style shorthand (compact catchphrases like "experience first, name second"). Say the plain thing in a full sentence.
- The core idea is "your clinical eye and your teaching eye."

## Outcomes

The workbook holds to the two published Week 7 objectives, word for word. Every chapter works toward one of them.
- **Evaluate:** Evaluate the benefits, risks, and ethics of generative AI in teaching and assessment. (Chapters 1 to 3 and 5)
- **Create:** Design an AI-informed teaching approach and a clear course AI-use expectation for your context. (Chapters 6 and 7; Part 3, Chapters 8 to 12, carries it into the course)

Nothing is submitted for grading. Chapter 7 ends with a one-page "Week 7 takeaway" (the revised assignment and the AI-use statement) that participants save as a PDF and post in a follow-up discussion, then reply to two colleagues. Evaluate is met through the work itself and needs no separate submission.

## Alignment map

The line from start to finish. The academy objective this week rolls up to is "Evaluate the appropriate, ethical use of AI tools in teaching and assessment." Each chapter page shows the exact Week 7 objective it works toward in an `objective-tag` box.

| Chapter | Objective | What it covers | What the participant produces |
|---|---|---|---|
| 1 | Evaluate | Where AI helps, where it slips, what stays out | Readiness check |
| 2 | Evaluate | Benefits and risks from the learner's seat; what they held back | Four Padlet reflections |
| 3 | Evaluate | The risk to one of their own tests | Score; passed, partly, or failed |
| 4 (TILT) | Gets ready for Create | Purpose, Task, Criteria | Which part is thinnest |
| 5 | Evaluate | Clinical eye and teaching eye on the Chapter 3 result | One benefit, one risk, one ethical line for their teaching |
| 6 | Create (AI-informed teaching approach) | One change, based on what AI did, then a re-test | The revised part and the one change |
| 7 | Create (clear course AI-use expectation) | Course-level expectation, then a label and statement for the changed assignment | The course expectation, label, and statement |
| 8 | Create | SEE Framework in our own words, mapped to Chapters 1 to 7 | Self-check on safely, ethically, effectively |
| 9 | Create | Labels for the few assignments that count (where students show what they can really do), not every assignment | Labels and statements for up to three assignments |
| 10 | Create | Habits for students | A one-page student handout (prints on its own) |
| 11 | Create | First conversation; what to do when work seems off (no detectors) | A conversation plan and a first step |
| 12 | Create | Activities adapted from SEE formats, with vet tech examples | A plan to run one activity |
| Takeaway | Both | `chapters/week7-takeaway.html` pulls the answers above from the same browser, grouped under each objective | One-page PDF posted in the Week 7 module's Apply discussion ("Apply: Share Your Week 7 Takeaway") |

Answers from other chapters are read with `data-from="page-stem:key"` (see `loadFrom` in `js/book.js`). Renaming a chapter file or a `data-save` key breaks the takeaway, so update both together.

## Look

Lean into AVTE branding, not OCTC's.
- Amaranth `#ef3340` for large accents, rules, the cover band, and the legal-pad margin line only (4.0:1 on white).
- Deep blue `#144b8e` for headings, links, and any small text. `#c8102e` for small text that must read as red.
- Serif headings, sans body.
- Try It sections are the legal pad: the whole section is pale yellow with blue ruled lines and the red margin line; answer boxes inside are white.
- Worked examples (`details.worked`, Chapter 6) are a plain white sheet stuck onto that pad: no lines, a slight tilt, a soft shadow, and the heart-paw favicon as a sticker on the top right corner. The answers are in Patrick Hand (self-hosted in `fonts/`, SIL OFL). Labels and headings stay in the regular fonts.
- The Week 7 takeaway (`chapters/week7-takeaway.html`) is one legal-pad sheet (`.tk-pad`) with the heart-paw sticker; the participant's pulled answers and name/course sit in white boxes (red left edge) in Patrick Hand, labels in the regular fonts on the pad. It prints in color on one page (`print-color-adjust: exact`); check one page with full sample answers after any change. Use the handwritten font only in worked examples and the takeaway.

## Structure

- `index.html`: cover, how the workbook works, contents
- `chapters/NN-short-name.html`: one page per chapter. Each has a "You'll leave with" card, a short read, a Try It section that ends with a "You'll know you're ready when" card, then Print and Clear buttons at the bottom.
- `resources/`: supporting pages. `resources/label-maker.html` is the appendix tool that draws No AI / AI-supported / AI-integrated PNG labels with paw prints (`js/label-maker.js`, loaded only on that page).
- `resources/session-slides.html` (Appendix C, `lock: 'part3'`) links `downloads/AI-and-Your-Teaching-Week7-slides.pptx`, the live-session deck without speaker notes. The deck is built outside this repo (`build.js` + `a11y.py`); whenever it changes, rebuild this copy with `NO_NOTES=1 OUT=<repo>/downloads/AI-and-Your-Teaching-Week7-slides.pptx node build.js`, run `python3 a11y.py` on it, and commit it here so the appendix always has the latest version.
- The left contents panel is built from the `TOC` list at the top of `js/book.js`. Part 2 and Part 3 items carry `lock: 'part2'` or `lock: 'part3'`, and cover cards carry `data-lock`. `RELEASE` near the top of `js/book.js` sets when each part opens (both parts opened early on Dec 1, 2026; the lock code stays for future cohorts). Before that, locked chapters show as coming soon, and a locked page opened by direct link shows an "opens" notice instead of its content. A facilitator password (only its SHA-256 hash, `PASS_HASH`, is in the repo; never commit the password) unlocks everything in one browser; `?preview=0` locks it again. This is a courtesy lock, not security: the HTML is public.
- Name and icon: the short name is "AVTE + AI" (page titles end in "| AVTE + AI"; `site.webmanifest` and the apple/application meta tags use it). The favicon is a white paw on a red heart on an AVTE-blue tile (art made with ChatGPT; `images/favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`). Every page links them in its head; a new page needs the same block.
- Footer: every page has the same blue footer with the version and last-updated date. Change `VERSION` and `LAST_UPDATED` near the top of `js/book.js` when publishing an update (the HTML holds the same text as a fallback).
- Downloads: the cover's "Download the workbook" cards link `downloads/AI-and-Your-Teaching.pdf` and `.epub`. They carry `data-lock="part3"`, so `book.js` shows them as coming soon until Part 3 opens (the facilitator password shows them early). The downloads are read-only; the takeaway and label maker only work on the web. Rebuild both from the repo root with `sh tools/downloads/build.sh` whenever page content changes, and update the date on `tools/downloads/title.html` (the PDF title page and EPUB cover).
- `resources/annie-with-ai.html` (Appendix D, `lock: 'part3'`): Stephanie's Copilot run of the ready-made Annie case, recreated as a generic chat (no product logos; wording exact from her transcript), the submitted document, her rubric scores (8 of 9), and the three teaching-eye lines used on slides 8 to 10. Clinically reviewed by Dr. Laura Neely (veterinarian, subject-matter expert).
- `resources/course-ai-policy.html` (Appendix E, `lock: 'part3'`): coaching tips for a course AI policy (institution first, one overall statement plus assignment guidance, say why, No AI only for work you can see, how students show AI use, what never goes in, a talk-me-through-it line), six checked outside resources, and a generic interview prompt (`data-action="copy-static"`). Re-check the links once a term.
- Progress tracker: TOC items with `track: true` show a status circle (empty, opened, done) and count toward "Your progress" at the top of the contents panel. Opening a page marks it opened; the "Mark this chapter done" button (added by `book.js` to `.page-tools`) marks it done. Status is stored per page in `localStorage` (`avte-wb:status:<href>`).
- Bump the `?v=` number on `book.css` and `book.js` in every page when either file changes.

## Content rules

- SEE Framework (AI for Education, https://www.aiforeducation.io/the-see-framework-for-generative-ai-literacy; Stephanie completed their SEE Train-the-Trainer in August 2026): describe it in our own words, cite and link it, adapt activity formats with an "adapted from" line. Never reproduce its tables, graphics, reflection questions, or wording.
- Small teaching (James M. Lang): the "one meaningful change" idea. Named in Chapter 6 where it's used, in Chapter 8 with the other names, in the Part 3 closing (end of Chapter 12), and first on the appendix `resources/keep-learning.html`. The only Lang quotation used is the verified one from *Small Teaching* (2016, p. 5): "small but powerful modifications to our course design and teaching practices." Don't add other Lang quotes without checking them against a source. Avoid slogan-style taglines for the idea.
- TILT (Winkelmes): Chapter 4, the last chapter of Part 1 prep (`chapters/04-a-quick-look-at-tilt.html`; Chapter 6 reads its saved answers). Planning assumption: the academy's Week 5 does not cover TILT, so the page is written for people meeting it for the first time, with a skim path for those who already use it. Chapter 6's revision planner uses its plain questions (Why it matters / What to do / What good looks like) with the TILT terms beside them. Don't re-teach it anywhere else. TILT Higher Ed materials are CC BY-NC-SA 4.0 (same as this workbook), so adapt them with credit. Chapter 6's revision planner follows the flow of Stephanie's TILT reflection worksheet: the assignment as it is now, the revised version, one change I'll make, and support I need. Leave out Kentucky Essential Skills references; this audience is national.
- The Padlet wall is embedded in Chapter 2. It's on OCTC's institutional Padlet, unlisted, with no password and Padlet's moderation on (changed Nov 29 for easier posting). Nothing about participants goes in this public repo. After the Fall 2026 cohort, replace the embed with a short note that the wall was for that cohort.
- Clinical content (cases, examples) gets a field check from Laura Neely or Tara before release.
- Answers save only in the reader's browser (`localStorage`). Nothing is sent anywhere.

## Workflow

Changes go on a branch with a pull request. Check every page at phone and desktop widths (no sideways scrolling, no script errors) before opening it.
