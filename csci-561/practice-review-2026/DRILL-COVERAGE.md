# Drill cheat sheet coverage

The user requested a compact tab for drilling every problem type, then specified that worked examples should lead the explanations. All examples, numbers, definitions, and precision conventions below were checked against the **complete six supplied HTML guides** in `/Users/anthonymartinez/Desktop/Fall2026/output/html`. Bayesian probability (Q26–29) and Probability Theory (Q30–32) have separate filters and worked examples. Q32 uses Bayes’ rule within Probability Theory. The sheet is a condensation of those guides; this release does not claim a new audit of their original exam PDFs or supplementary image.

## Source inventory

| Supplied guide | Published route | Scope |
|---|---|---|
| `CSCI561_Q19-25_Step_by_Step.html` | `index.html` | Sigmoid squared-error weight updates, simultaneous updates, bias, updated forward pass, Q25 precision ambiguity |
| `CSCI561_Q26-32_Bayesian_Guide.html` | `bayes.html` | Network factorization, marginalization, joint vs. posterior, positive-test denominators, repeated types, attack evidence |
| `CSCI561_Q30-32_Probability_Theory_Guide.html` | `probability.html` | Independent uniform captures with replacement, complement, threshold search, attack posterior |
| `CSCI561_Q33-37_Temporal_Modeling_Guide.html` | `temporal.html` | Directed edges, possible paths, path scores, forward sum, Viterbi maximum, temporal-task names |
| `CSCI561_Q38-43_Naive_Bayes_Guide.html` | `naive-bayes.html` | Full seven-row weather table, frequency estimates, feature relevance, conditional independence, scores and labels, zero likelihood, precision |
| `CSCI561_Q44-50_Decision_Tree_Guide.html` | `decision-trees.html` | Player and shape counts, entropy, weighted remainder, information gain, comparing different parents, removing classes |

## Source-to-visible-example ledger

Every destination is in `cheat-sheet.html`. Its formal name, worked numerical steps, and reuse instruction are visible by default; no disclosures or answer-reveal control hide the examples. Filters intentionally show a selected subset.

| Source anchor | Formal topic | Defining mechanism / boundary | Destination | Visible by default? |
|---|---|---|---|---|
| Neural `#backprop`, `#weights`, Q19–24 | Sigmoid backpropagation | Error × sigmoid derivative × rate, then input × shared correction; use original prediction for simultaneous updates and include bias | `#weight-update` | Yes |
| Neural `#forward`, Q25 | Forward propagation | Updated weights × inputs, sum, then sigmoid; explicitly retain both documented precision conventions | `#forward-pass` | Yes |
| Bayesian `#joint`, Q26–27 | Joint probability and marginalization | Multiply factors within a hidden-X case, then sum exhaustive branches; include prior | `#joint-probability` | Yes |
| Bayesian `#posterior`, Q28–29 | Disease-test posterior | Reuse disease-and-positive and disease-absent-and-positive joints; divide by all positive tests | `#posterior` | Yes |
| Probability `#q30` | Complement of all-different | For independent uniform types, multiply decreasing unused-type numerators over fixed denominator; subtract from one | `#matching-pair` | Yes |
| Probability `#q31` | Threshold search | Extend the all-different product one draw at a time; prove previous integer fails and next passes | `#matching-threshold` | Yes |
| Probability `#q32` | Opponent inference using Bayes' rule | Prior × attack likelihood for each opponent; divide the requested contribution by all attack cases; this belongs to Probability Theory | `#opponent-inference` | Yes |
| Temporal `#q33`, `#q34`, `#q35` | HMM edges, valid paths, joint path score | Nonzero transition entries are edges; initial, transition, and emission factors must all be nonzero; T emissions, T−1 transitions | `#hmm-paths` | Yes |
| Temporal `#q35`, `#q36`, `#q37` | Forward, Viterbi, State Explanation | Sum all valid paths for evidence; maximize and return path for explanation; initialize with start × emission, save predecessors; distinguish estimation/prediction/smoothing/learning | `#forward-viterbi` | Yes |
| Naive Bayes `#setup`, `#q38`, `#q40` | Priors and conditional frequency estimates | Prior denominator is all rows; conditional denominator is given-class rows; full seven-row table is visible | `#count-estimates` | Yes |
| Naive Bayes `#q42`, `#q43` | Feature relevance and Naive Bayes classification | Count features separately within class; conditional independence permits multiplication; include prior; compare scores; distinguish joint score from posterior and label | `#naive-bayes` | Yes |
| Naive Bayes `#q43` | Zero likelihood and smoothing | No smoothing is requested; zero factor makes class score zero; if all scores are zero normalization fails | `#naive-bayes` | Yes |
| Decision trees `#q44` | Entropy | −Σp log₂p within the measured group, with zero terms contributing zero; binary and multiclass maxima differ | `#entropy` | Yes |
| Decision trees `#q45` | Remainder | Child entropy uses child denominator; child weight uses parent denominator; weights sum to one | `#remainder` | Yes |
| Decision trees `#q46`, `#q47`, `#q48` | Information gain | Parent entropy minus weighted remainder; compare full gain when parents differ; include player and shape comparisons | `#information-gain` | Yes |
| Decision trees `#q49`, `#q50` | Removing classes | Recount parent, child counts, denominators, and weights; pure one-class groups have zero entropy and gain | `#remove-classes` | Yes |
| All guide precision notes | Precision conventions | Truncation vs. rounding vs. significant digits; exact HMM values; Q25 ambiguity preserved | `#precision-heading` | Yes |

## Validation results

- Passed local link/anchor checks, unique IDs, complete Q19–50 mappings, navigation checks, inline JavaScript syntax, and an exact comparison preserving the supplied Naive Bayes content apart from navigation/download links.
- Independently recalculated the numerical examples with exact fractions where possible, enumerated all 27 HMM paths, and calculated entropy/remainders from the supplied class counts. All checks passed.
- Passed regression checks for the corrected grouping: the Bayesian filter contains only Q26–29; the Probability Theory filter contains Q30–32, including the standalone Q32 opponent example. All 15 recipes, every question search, and the print handler passed. The cheat-sheet weather table matches all seven supplied rows; all eight Naive Bayes counter combinations return correct counts.
- Inspected isolated static renders at 1440px and 390px, the new Naive Bayes route, and all five A4 print pages. Corrected a print pagination problem. The renderer explicitly resolves the width media rule; it does not execute browser JavaScript. Native browser testing was unavailable because the browser access host and native Computer Use permissions were unavailable.
- Release validation: publish only intended files, wait for successful GitHub Pages deployment, compare live changed HTML with local bytes, and render the exact public cheat-sheet route. Record the deployment result after publishing.

The existing lecture modules, IDs, assets, and localStorage are unchanged.
