# CSCI 561 study field notes

Buildless HTML/CSS/JavaScript for GitHub Pages. Open `index.html` through a static server. Course material is in `content.js`; interactions are in `app.js`.

## Sources used locally (original files are not published)

- Week 1 captions, August 25, 2026: intelligence, agent types, PAGE, environment dimensions, problem formulation.
- Week 2 captions, September 1, 2026: search procedures, uninformed and informed search, local optimization.
- Week 3 captions, September 8, 2026: CSPs and adversarial search.
- Week 4 captions, September 15, 2026: uncertain environments, MDPs, utilities, RL, Q-learning.
- Week 5 captions, September 22, 2026: propositional logic and Midterm 1 review.
- Week 5 `wk5-Midterm1-Review.pptx.pdf`: scope and review traps. Its 2025 exam date is not presented as a current deadline.
- Week 5 `9-10-P-Logic.pptx`: propositional concepts, models, inference, soundness/completeness, truth tables, normal forms.
- Week 7 captions, October 6, 2026: first-order logic, quantifiers, translation, situations, entailment practice. No Week 7 slides were supplied.

The notebooks are concise study reconstructions, not exhaustive transcripts. Formal clarifications and constructed recall exercises support the lecture topics. They are not official exam questions. Raw class files, homework, and exam papers are excluded from this repository.

## Data and behavior

Notes and module review marks use `localStorage` under `csci561-fieldnotes-v1`. Export downloads JSON; it does not send notes to a server. Browser data is specific to the browser and origin. No remote libraries, fonts, analytics, or build step are required. Direct module links use URL fragments (`#lecture-6`).

## Design reference

Inspired by the course-map and lecture-card structure of https://tylermichael06.github.io/my-study-guide/. The implementation, artwork, and CSCI 561 study explanations were created separately for this site.

## Week 8 update

- October 13, 2026 captions: quantifier rules, unification, generalized modus ponens, forward/backward chaining, Horn restrictions, resolution refutation, CNF conversion, and worked proof exercises. No Week 8 slide deck supplied.
- Week numbering follows the local exam note: Week 6 was the exam; October 6 is Week 7. Its legacy `#lecture-6` URL and note keys remain stable. Week 8 uses `#lecture-8`; adjacent navigation follows module order rather than consecutive IDs.
- Formal clarifications are labeled separately from lecture reconstructions. Original source captions remain local.

## Guided teaching redesign

All 38 sections include a concrete story, numbered reasoning steps, a plain-language takeaway, and a small question with an explained answer. The default reader shows one idea at a time, with previous/next controls and stable deep links. Formal course content is available in a separate expandable panel after the teaching explanation. Existing section note keys and review marks are preserved. Everyday stories are explanatory additions, not claims of verbatim lecture examples. Assets use content hashes to refresh cached versions after updates.

## Week 11 update

- Added `#lecture-11` with 24 guided lessons from all five unique Week 11 sources: November 3 captions, Neural-Networks (70 slides), Discussion-NN-DL (32 slides), backprop handout (6 pages), and extra DeepLearning handout (45 slides).
- Formal names and mechanisms appear in the default guided lessons. Core practice and supplementary background are distinguished; the XOR threshold discrepancy and incomplete backprop exercise assumptions are explained.
- Existing module IDs, section indexes, note keys, and review storage remain unchanged. No raw course files or personal grades are published.
- Source-to-lesson coverage ledger: `week11-coverage.md`.

## Practice drill companion

- `practice-review-2026/cheat-sheet.html` condenses all six Q19–50 worked HTML guides into 15 visible numerical examples and reusable steps. Topic filters, question search, and print/PDF use the current selection. The page has no external dependencies or saved-data changes.
- Added the supplied Q38–43 Naive Bayes guide at `practice-review-2026/naive-bayes.html`; all practice guides link to it and the cheat sheet.
- Bayesian probability (Q26–29) and Probability Theory (Q30–32) have separate filters and worked examples. Q32 uses Bayes’ rule within the Probability Theory section.
- Guide-to-recipe coverage and precision boundaries: `practice-review-2026/DRILL-COVERAGE.md`.
