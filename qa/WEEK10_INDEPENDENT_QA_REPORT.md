# Week 10 — Independent Academic, Pedagogical and Technical QA

**Scope:** `english_for_master_week10/week10.html`, `week10_student.pdf`, `week10_INSTRUCTOR_PRIVATE.html`, `week10_instructor_PRIVATE.pdf`, public and private ZIP packages; course syllabus and Weeks 6/9 data used for continuity. This is a review, NOT a modification or deployment.

## Verdict
**Conditionally acceptable, but revise before publication.** No demonstrated numerical error in the principal examples or mismatch with the Week 10 syllabus. The strongest improvements are realistic MSc-level examples, defensible classification of 'facts' and 'interpretations', feasible timings, and PDF readability. The current instructor answers mostly match the exercises.

## Verified passes
1. Syllabus matches Week 10: Fact, Opinion, Evidence and Academic Neutrality. No Week 11 paraphrasing is taught or additional graded assessment created.
2. Full route sums to 60 min: 5 + 8 + 9 + 9 + 7 + 6 + 13 + 3. Compressed alternative sums to 50 min: 5 + 7 + 8 + 8 + 6 + 5 + 8 + 3. Neither exceeds one hour.
3. Student and instructor PDFs contain respectively 9 and 4 A4 pages. PDF extraction and rendered pages show no detected clipping, though content density is uneven (page 5 crowded, page 7 sparsely filled).
4. Calculations checked: at 80% load, 96.7% - 96.0% = 0.7 percentage points; at 100%, 96.3% - 95.1% = 1.2 percentage points; at 10%, Design A leads by 4.5 points; PV gap 4.0 - 2.8 = 1.2 kW, 30% of the 4.0 kW prediction; overshoot 12% -> 8% is 4 percentage points. PV 2.8 ± 0.9 kW correctly labels SD for n=5 days. None of the models pretends to know the unmeasured cause.
5. Instructor answers for A1–A6, B1–B5, C1–C6, D1–D4, model annotation, peer-review, and exit were cross-checked against the student handout and underlying illustrative facts; no clearly incorrect answer found.
6. Public student ZIP contains only `week10.html`, `week10_student.pdf`, `README_PUBLIC.txt`. No instructor key is shipped publicly. Both ZIPs pass CRC integrity check.
7. Navigation fragment references resolve to real page IDs; document has one h1, English language attribute, and a skip link. Four cited university guidance URLs were opened successfully via web access.
8. Manual CSS contrast calculations (foreground/background) include white on the darkest/lightest gradient endpoints (9.48:1/7.13:1) and paragraph text on yellow/pink/blue highlights (11.18:1/8.35:1/10.92:1); these particular combinations meet 4.5:1. This is NOT a full accessibility audit.

## Findings and priority

### Medium 1 — Wrong term for the PV comparison (page 4)
The table calls the 1.2 kW gap 'Difference in means'. Week 6 establishes **one simulation prediction (4.0 kW)** compared against the **measured mean (2.8 ± 0.9 kW, n=5 days)**, not two sample means. **Fix:** 'Difference: simulated output minus measured mean (1.2 kW)' or 'Prediction-to-observed-mean gap'. Apply the same label in teaching and answer key where needed.

### Medium 2 — Exercise C is too demanding for five minutes (page 5)
C1–C4 require choosing and rewriting; C5–C6 require metalinguistic explanation and sample-size reasoning. There are six separately assessed moves plus answer-space writing in **five minutes**, after only 3 minutes of explicit teaching. **Fix:** choose 3–4 items for timed classroom practice; make the remaining ones optional extension/self-study, and show timed debrief in instructor guide. Preserve the total 50/60 minute cap and 9 A4 pages.

### Medium 3 — Examples are at times caricatures rather than realistic postgraduate prose (pages 3, 6, 7)
'A wonderful invention', 'fantastic prototype dramatically destroyed overshoot', and 'best controller in the world' are easily classified but are not plausible Masters thesis prose. **Fix:** retain one obvious warm-up, but revise the others into realistic borderline overclaims such as 'the controller offers robust performance under variable operating conditions' from one test, or 'Method 3 outperforms alternative controllers across all operating conditions' from a narrow comparison. Provide answer-key rationales showing what evidence is missing.

### Medium 4 — C3's sample description is misleading (page 5)
'One prototype was tested' is inconsistent with the fixture '**one prototype of each design**' (two distinct designs). The instructor answer key has the precise wording. **Fix:** change the student prompt to 'Only one prototype of each design was tested'.

### Medium 5 — Lack of epistemic nuance in classification (page 3)
The lesson correctly says a 'factual/checkable' claim is not automatically true, but a measured observation is also a kind of factual claim; categories are analytical functions rather than strict disjoint types. Also, A4 ('may warrant further testing') is closer to a cautious **research recommendation** than a result-derived technical inference. **Fix:** explicitly note that categories can overlap, and describe A4 as an 'interpretation/recommendation' in the key. Consider an authentic source-supported factual claim for the 'F' category.

### Medium 6 — Uneven print readability (pages 3–7; especially page 7)
Desktop print body is ~11.7 CSS px (about 8.8 pt), table cells ~10.7 CSS px (about 8 pt). Page 7 has roughly 269 pt of unused room below its last content block while page 5 has only ~36 pt. **Fix:** improve body/table font sizes and writing-space distribution where feasible; keep page 5 within print limits through redistribution/condensed prompts, not clipping. Preserve 9 A4 pages and rerender/inspect every page.

### Low 1 — Semantic accessibility: generic course seal with aria-label
`<div class="seal" aria-label="...">UoK</div>` appears without an explicit semantic role, in both student and instructor HTML. **Fix:** use an appropriate `role="img"` if announcing it as a typographic mark, or remove the redundant aria-label. Confirm with axe and screen reader.

### Low 2 — Heading hierarchy and navigation
On page 8, 'Work with your existing research writing' is marked h2 even though it is subordinate to h2 '6 · Revise claims ...'. **Fix:** h3 for the subordinate label, preserving visual styling.

### Low 3 — Scientific significance and practical importance (page 5)
The handout correctly prohibits **statistically significant** without an appropriate analysis, but advanced students benefit from one explicit line separating statistical significance from **engineering/practical importance**. An observed 0.7-percentage-point gap can be reported directly without either claim.

### Low 4 — Print overflow guard
Print stylesheet sets `.sheet{overflow:hidden!important}`. Current PDFs show no clipping, but later edits may silently hide content. **Fix:** maintain automated geometric overflow checks at each print build; do not use the clipping rule as evidence that all content fits.

## Remaining independent verification
- **Not completed:** automatic axe-core WCAG 2.1 AA and independent live browser/keyboard testing. The sandbox Chromium browser blocked both local file and local HTTP navigation with `net::ERR_BLOCKED_BY_ADMINISTRATOR`; therefore prior QA's browser results cannot be independently reproduced here. Do not report axe '0 violations' as a result of *this* independent review.
- **Completed:** manual page inspection of nine student-page render previews and sample high-resolution render scans, PDF page/geometry analysis, HTML/answer-key text review, numeric audit, URL checks via public web, ZIP privacy inspection, and selected CSS contrast checks.
- Not published, merged, or pushed by this review.

## Instruction for Claude Code second-pass review
Independently inspect all files and challenge these findings, rather than marking them all automatically correct. Fix confirmed defects on a QA branch, keep public key separation and earlier weeks untouched, and return objective tests + an exact diff for approval. Do not merge/deploy without owner approval.