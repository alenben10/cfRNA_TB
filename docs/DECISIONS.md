# Analysis decisions

## 2026-10-27 — Publish closer plots and declared-age pathway contrasts

Refresh the overview snapshot with a curve-focused default vertical scale and
explicit counts of patient dots outside the view. The explorer's full-score
option and `pathway_patient_distributions_all.pdf` retain the complete observed
distribution. Zoom changes presentation only.

Add exact-age TB-minus-nonTB contrasts from the original study-specific HC3/t
models at declared ages 5, 10, 20, 30, 40, 50 and 60. Keep all 1,750 planned rows,
including unsupported rows with reasons and no inference. One global BH family
covers 750 supported tests: 0 pass FDR <0.05, minimum q=0.151223. Original
250-test interaction families and any-TB omnibus results remain separate.

Publish full contrast tables/diagnostics, an all-pathway effect/significance
heatmap and four clearly data-selected group/difference examples. Raw singscore
units re-express the same contrasts, without changing their statistical evidence.
No significant continuous age interval, pathway activation or stronger pediatric
association is claimed. Individual-study explorer views show age-specific q-values;
the exploratory adult summary does not inherit those tests.

Validation: 19 statistical tests pass; the overview notebook executes 16 code
cells with 14 figures. All 26 prior result files remain byte-identical. Independent
checks verify all 750 heatmap values and 14 example contrasts/intervals. Both
50-page PDFs and the notebook/explorer outputs were checked, including all
500 interactive pathway/source views and correct attribution of age-specific tests.

## 2026-10-27 — Add faint observed patient dots to pathway figures

Refresh the pathway-age snapshot with low-opacity patient dots behind the
adjusted group curves. The main figures retain all 812 observed patients,
including sparse tails; study views and omission views select the corresponding
participants. Dots show unadjusted observed scores on the same pooled SD scale,
while lines remain model-adjusted means. No model or test definition changes.

The explorer defaults to dots visible and provides a show/hide control. Its
patient layers are raster images; the snapshot still excludes patient identifiers
and machine-readable patient records. Numerical exports remain model summaries.

The overview notebook executes all 14 code cells with 12 figures; all 26 result
tables/diagnostic files are byte-identical to the prior run. Static and interactive
checks verify all 40,600 patient positions across 50 pathways, correct study and
omission filtering, preserved curve gaps and working dot toggles. The final
50-page PDF and desktop/mobile HTML views were checked.

## 2026-10-27 — Publish two-curve pathway age summaries and study inspection

Supersede the aligned study rows with two diagnosis curves on one age axis,
following the user's explicit preference and the published displays reviewed
in the overview notebook. Blue solid identifies TB and orange dashed nonTB.
The original PROTECT fit remains separate from a new exploratory adult summary;
the unsampled adolescent interval and unsupported tails stay unconnected.

Adult estimates use fixed study/clinical composition with study-specific baseline,
TB and clinical effects plus common age shapes. This is a new model with separate
100-test FDR families, not an average of the original curves. Original primary
study-specific results remain the basis of the manuscript comparison. Formal
study-shape diagnostics fail leverage safeguards and cannot establish agreement;
omission checks show material changes and also change the reference mix. Model
intervals do not include uncertainty about the shared-shape assumption.

The aggregate snapshot adds complete summary estimates/tests/diagnostics and an
offline interactive explorer with pathway, study and omission selectors. A single
plot shows two curves; optional bands and exact-value inspection expose uncertainty
without crowding the default view. The notebook cites Bethlehem (2022), Lehallier
(2019), Javed (2010), Altman and Royston (2006), and Riley (2020), and explains why
age binning does not solve study-age confounding. Participant metadata and
individual scores remain outside the published snapshot.

Validation: 14 statistical tests pass, all 14 overview code cells execute, and
all 21 original result tables/files remain byte-identical. All 200 main plotted
phase/diagnosis curves and 1,000 interval whiskers match the saved predictions.
The 50-page PDF, notebook HTML and desktop/mobile explorer were visually checked;
all 50 pathway selections and ten source views work, including unsupported gaps
and omission views without inappropriate main-model q-values.

## 2026-10-26 — Replace overlapping pathway bands with aligned study rows

Revise the shared-age snapshot after the overlaid study curves were difficult to
read. Each pathway now occupies one compact figure with five directly labeled
study rows, common age and score limits, and consistent blue TB/orange nonTB
colors. Pointwise 95% intervals appear as thin whiskers at selected exact model
ages; the complete intervals remain in saved curves and detailed figures.
Diagnosis counts and small patient-age ticks provide context within each row.
This replaces the previous study-color overlay and separate coverage panel.

Independent review checked all 500 plotted group curves and 2,000 interval
whiskers against saved predictions, retaining unsupported gaps and identical
score limits within each pathway. No filled confidence polygons remain in the
summary figure. The underlying analysis and participant-overlap interpretation
are unchanged; publication continues to contain aggregate results only.
The overview notebook completed all 13 code cells with 12 embedded figures, and
all 21 pre-existing tabular/result files match the pre-redesign baseline exactly.

## 2026-10-26 — Show study curves on a shared age timeline

Refresh the aggregate age snapshot with a 50-page pathway timeline PDF, a page
index and six individually exported focus figures. Each pathway has one 0–85-year
axis containing all five study fits. Color identifies study; solid and dashed
lines identify TB and nonTB. Pointwise 95% intervals and study-specific coverage
lanes preserve sparse tails, the childhood/adult gap and R2D2's internal gap.
The studies are not joined, pooled or shifted to imply a lifespan trajectory.

The local overview notebook completed all 13 code cells with 12 embedded figures.
All 20 pre-existing numerical/result files remain byte-identical. Independent
checks matched all 500 study/diagnosis lines to saved predictions, including their
support masks and uncertainty bounds. PDF checks verified 50 pages without text
outside page bounds; the HTML preview contains 12 working images and a working
relative PDF link. The shared plots and notebook presentation were visually
inspected. Existing conclusions and the participant-overlap interpretation are
unchanged; the snapshot continues to omit participant metadata and individual scores.

## 2026-10-26 — Explain pathway labels and compare continuous-age results

Replace the shorthand “Study” and “Study + RNA mix” in
[the pathway notebook](../Scripts_For_Manuscript/gene_interactions_pathways.ipynb)
with “Adjusted for study” and “Adjusted for study + estimated RNA sources.”
Explain that these are two estimates of the same TB–nonTB difference, not
diagnosis-group means. Define the recruiting-study adjustment, estimated plasma
RNA shares, training-reference SD, normalized enrichment score, regression slopes,
residual correlation, confidence intervals and multiple-testing corrections.
Validation-specific titles correctly omit a study term because validation has one
study. Preserve the machine-readable adjustment keys and statistical definitions.

Section 12 compares all five original focused programs and all 49 shared eligible
Hallmark sets with the continuous-age analysis. Interferon-gamma provides the
clearest general TB-associated expression agreement; inflammatory support is more
qualified. Complement and IL6–JAK–STAT3 also agree under the earlier GSEA analysis.
These findings do not establish age modulation. All 251 earlier participants are
reused among the 812 age-analysis participants, and all six new any-TB discoveries
occur in overlapping GHL/R2D2. The additional ADTB/PROTECT cohorts have no primary
any-TB or age-interaction FDR discoveries under the current specification. The
score definitions, processing, covariates, scaling and testing families differ;
neither effect-size equivalence nor independent replication is claimed.

Publish the [aggregate result snapshot](../Figure_Output/Gene_Interactions/pathway_age_comparison/README.md)
through this repository's existing `origin` fork. The separate overview checkout
has no remote and remains local. The snapshot includes full tests, masked age-grid
curves, six sensitivity analyses, figures, an archived HTML report, comparison
tables and checksums. It excludes new participant metadata and individual pathway
scores. The [exporter](../Scripts_For_Manuscript/export_pathway_age_comparison.py)
rebuilds the snapshot from the already executed local analyses and verifies overlap
without exporting participant identities.

**Validation:** Restore this repository's missing `.venv` with the original
scientific package versions and execute all 20 code cells under `cfrna-tb`; the
55-cell notebook finishes without errors and retains eight embedded figures.
The full rerun reproduces all 111 pre-existing numerical/provenance files:
101 are byte-identical and ten differ only at floating-point precision (largest
absolute difference 9.01e-14). Preserve the original exports byte-for-byte to avoid
roundoff-only publication changes. Statistical decisions and all 15 complete gene
pairs remain unchanged. Seven modified figures and the rendered notebook are
visually checked; Ruff and snapshot hashes pass. Details are recorded in
`Figure_Output/Gene_Interactions/focused/pathway_clarity_validation.json`.

## 2026-10-26 — Patient-level model evaluation and HIV markers

Add score-distribution and ranked-patient panels after each active model-evaluation group in `gene_interactions.ipynb`, after both saved-prediction comparisons in `gene_cutoff_interpretation.ipynb`, and after the prediction check for the SHAP model in `gene_interactions_interpretation.ipynb`. Each cell shows its models together in one figure. The adapter in `Scripts_For_Manuscript/evaluation_panels.py` connects the predictions to the recorded metadata; `model_evaluation_plots.py` renders the same design used by the related repositories.

The visual reference is [Gardella et al., PNAS 2025, Figure 3](https://pmc.ncbi.nlm.nih.gov/articles/PMC12377778/). Its per-patient successful-test fraction comes from repeated evaluations. This repository exports one final prediction per model, split and patient. Therefore these new panels show scores and incorrect decisions; they do not invent repeated-evaluation success rates or treat different classifiers as repeats. Training predictions are marked apparent fit.

HIV status is joined by exact `sample_id` within the original split from `Files_For_Manuscript/metadata.{train,test,val}.tsv`. Positive IDs receive `[HIV+]`; unknown status would receive `[HIV?]`, never a negative label. Recorded HIV-positive counts are 17/130 training, 10/61 test and 10/60 external-validation participants. HIV subgroup metrics are descriptive; a difference does not demonstrate that HIV caused model error. Readable patient PDF pages, an offline searchable table, and exact prediction and subgroup-metric TSVs accompany every combined plot. These generated files remain local in the Git-ignored `Figure_Output/Model_Evaluation/` directory and are regenerated by the notebook plotting cells; patient-ID/HIV detail files are not committed or published. The notebooks retain their embedded summary figures.

Preserve score units. Logistic and Gaussian-naive-Bayes log odds, ridge decisions, and SVM margins remain decision scores; they are not relabeled probabilities. The paper GLM uses its recorded training-derived threshold, strictly `score > 0.497594075975128`. AUC-only classifier comparisons receive explicitly documented default-boundary decisions (strictly >0 for margins and >0.5 for probabilities). No threshold is learned from test or validation outcomes. The GLM newly fit on the XGBoost gene panel uses the default 0.5 threshold; it does not inherit a threshold trained on another gene panel. The transfer-model threshold in another repository is likewise not imported here.

The original R Figure_1/2/3 notebooks remain unchanged. Figure_2 is a hash-checked historical reference input; changing its presentation would break that provenance contract. Its paper-GLM predictions are displayed in the active Python notebook. Historical Figure_1 models represented only by aggregate AUCs cannot supply patient-level plots without missing predictions; none are fabricated.

Validation is limited to the new plotting cells and saved-score adapters, not a rerun of model fitting. The registered `cfrna-tb` kernel points to a currently absent `.venv`; use the available Python kernel for these figure-only checks and preserve the notebooks' original kernel specification. Existing numerical results and frozen references are protected by before/after SHA-256 checks. Completion counts and checks are recorded in `Figure_Output/Model_Evaluation/verification.json`.

### Extend the accepted patient-bar layout across the manuscript notebooks

**Decision / status — Implemented and verified:** Apply the layout accepted in `cfRNA_TB_LLM` commit `28709bf` to all 11 existing patient-evaluation panels in the three active Python notebooks above. Keep the original violin/dot plots and every ranked patient bar. Widen the ranked panels and place errors and HIV status in two aligned rows below the bars. Black marks an incorrect decision; purple marks HIV positive and gold marks unknown status. Blank cells mean correct decision or HIV negative in the corresponding row. The main legend explains the point markers and annotation-row colors separately.

**Reasoning:** The user requested the same detailed figures with readable annotations, then explicitly requested this accepted style across the related repositories. Separating the annotations from the bar tops prevents overlapping symbols from obscuring patient scores. Do not aggregate patients, change chart families, or change model outputs, patient order, score units or decision boundaries. Exact sample IDs remain in the existing detailed PDF pages and searchable tables.

**Evidence / validation:** [Renderer](../Scripts_For_Manuscript/model_evaluation_plots.py), [saved-score adapter](../Scripts_For_Manuscript/evaluation_panels.py), [local verification](../Figure_Output/Model_Evaluation/clarity_verification.json). All 11 plotting cells executed from saved predictions without cell errors: eight in `gene_interactions`, two in `gene_cutoff_interpretation`, and one in `gene_interactions_interpretation`. Execution used the available `cfrna-tb-llm` Python 3.11 kernel because this repository's registered environment remains absent. Original notebook kernel metadata and every unrelated cell/output remain unchanged; these were figure-only executions, not full notebook reruns or model fits. All 256 protected metadata, numerical and frozen-reference files remain byte-identical. Direct comparison against the previous renderer passed for all 138 model rows and 8,418 ranked test bars across the 11 panels: identical input rows, metrics, sorted IDs, bar geometry/colors, score axes and threshold lines; Error/HIV arrays and their pixel alignment match the same patients. Probability and decision-score figures and the last rows of the 32-model panel were visually inspected. Source data, frozen R notebooks and ongoing training jobs were unchanged.

### Pediatric annotation: this repository's evaluated participants are adults

**Decision / status — Implemented and verified:** The user requested a pediatric annotation row in matching figures that contain pediatric participants. This repository's 11 existing panels all use adult participants, so preserve their current figures and notebooks without adding an empty pediatric row. The shared renderer now supports a conditional third row: teal for recorded pediatric participants, white for adults and grey for unknown age group. Missing age-group fields remain unknown; unsupported categories raise an error instead of becoming adult.

**Evidence / reasoning:** Exact `sample_id` joins to `Files_For_Manuscript/metadata.train.tsv`, `metadata.test.tsv` and `metadata.val.tsv` give 130 adults aged 18–83, 61 adults aged 18–85 and 60 adults aged 18–65, respectively. The recorded numeric `age` field is complete; there is no `age_group` field and there are no participants younger than 18 or of unknown age. Nine panels include all three splits; the two cutoff panels contain only the 61 test participants. Age was not inferred from sample IDs, cohort membership or disease labels. Preserve these scientific inputs and saved scores while adding the conditional renderer support used by the related repositories.

**Validation:** Recorded-age joins passed for all 11 saved-prediction panels. All 82 protected generated artifacts, notebooks and split-metadata files remain byte-identical; none required re-execution. Adult-only probability and decision-score panels produced exactly the same rendered pixels under the new and preceding renderer, both with absent age-group fields and with explicit adult labels. A separate synthetic mixed-age check verified pediatric/adult/unknown color cells, exact x alignment, conditional legend keys, and visible third-row spacing. The synthetic check is not a clinical result. No predictions, threshold, participant eligibility or model setting changed.

## 2026-10-27 — Training-seed and gene-selection stability

Add [model_seed_stability.ipynb](../Scripts_For_Manuscript/model_seed_stability.ipynb)
as a separate, executable notebook. Repeat all 16 existing model specifications
on each of the two six-gene panels across 50 training seeds (87–136). Also repeat
the existing fivefold-CV forward selection for its ten predictive classifiers
across 20 seeds (87–106), changing both the estimator seed and training-fold
assignment. Keep the 130 training, 61 test, and 60 external-validation
participants fixed. Reuse the ordered 142-gene candidate pool, saved VST values,
preprocessing, classifier settings, correlation tie-breaker, and numerical gain
threshold. DE screening, VST estimation, and add/remove/swap refinement are not
repeated. Test and validation outcomes never select genes or seeds.

Show AUC boxes and individual seed points for all three splits, an example
participant probability plot, and the 12 most frequently selected genes per
classifier. Export all 142 gene frequencies, with explicit completed-run
denominators. Seed spread is descriptive variability on the same people, not
a confidence interval for new participants; no best seed is retained. Generated
figures, predictions, metrics, failures, and provenance are kept in the existing
Git-ignored `Figure_Output/Model_Evaluation/seed_stability/` directory.

**Execution:** All 1,600 fixed-panel fits succeeded. Of 200 requested selection
runs, 197 succeeded; neural-network seeds 89, 90, and 91 failed during candidate
fitting with L-BFGS line-search convergence warnings. Preserve those failures
and the original model settings. Neural-network selection plots therefore use
17 completed runs, while the other nine classifiers use 20. The initial notebook
execution completed under `cfrna-tb` in 830 seconds as a detached server process.
Presentation refinements and additional checks were subsequently executed from
the completed experiment's saved results.

**Validation and limits:** Recomputed all 5,391 AUCs from 451,047 participant
predictions and independently checked all 1,420 gene-frequency rows. All 204
protected original artifacts remain byte-identical. Seed 87 reproduces all
historical AUCs for 15 of 16 model specifications and the ordered selections
for nine of ten classifiers. The neural network differs from its earlier saved
run (maximum AUC difference 0.004572; nine selected genes instead of six), despite
matching documented settings and package versions. Its current seed-87 fits
repeat exactly; the historical difference remains explicitly reported, not
absorbed into the seed-variation estimate. The five figures were inspected;
the notebook passes structure, source compilation, and Ruff checks.

### Training versus held-out AUC scatter plots

Extend the same notebook with three scatter-plot grids: one for each fixed
six-gene panel and one for repeated CV gene selection. Pair training AUC with
test and external-validation AUC by experiment, panel, classifier, and seed.
Use a separate facet for each classifier, shared equal-aspect axes, distinct
test/validation symbols, an equality diagonal, and an outline around seed 87.
Display completed/planned run counts and retain exact overlapping coordinates.

These plots describe the relationship between apparent training performance
and held-out performance. All final fits still use the same 130 training
participants; the plots do not demonstrate hidden information in particular
training sets or identify genes responsible for a performance gap.

Execute only the added plotting cells from saved metrics. All 3,594 plotted
coordinates match the original metrics exactly. Preserve the original 31
notebook cells, five figures, and saved numerical results. Inspect all three
new grids and record the extension in the existing verification JSON. PNG/PDF
figures and the paired coordinate CSV use the same ignored output directory.

### Paper baseline and elastic net in the repeated-selection comparison

Extend section 5 onward with the existing elastic-net logistic-regression
pipeline (`C=1`, `l1_ratio=0.5`, standardized features, fitted intercept) and a
fixed paper comparator. Elastic net uses the same 20 seeds, fivefold training
CV, forward-search rule, and unchanged solver settings as the existing controls.
All 20 additional searches completed successfully in 82 seconds; their selected
panels contain 3–17 genes. Reuse the earlier ten classifiers' completed results
without changing their predictions, selected genes, histories, or three failures.

The paper comparator uses the frozen six-gene reconstruction under
`Files_For_Manuscript/gene_cutoff_reference/paper_model/`. The original serialized
fit was unavailable; this reconstruction matches the original configuration and
reported results. Verify the saved coefficients, VST inputs, participant IDs,
labels, and AUCs before using its 251 predictions. Report one reference AUC per
split, without inventing seed repetitions. The paper baseline is outside the
new selection loop and frequency denominators. Its six fixed genes appear in a
separate reference panel, while elastic-net frequencies count forward-search
admissions, not necessarily nonzero final coefficients. No historical elastic-net
CV selection is available, so its seed-87 comparison is marked unavailable.

**Validation:** Execute all 20 new searches and refresh notebook presentation
and checks from the saved experiments under `cfrna-tb`. The extended comparison
contains 217 successful selection runs out of 220, plus the fixed paper reference.
Recalculate 5,454 AUCs from 456,318 participant predictions, independently verify
all 1,562 gene-frequency rows and 3,636 scatter coordinates, and preserve all 204
protected source artifacts. Earlier fixed-panel exports and all original
ten-model selection rows remain unchanged. Inspect the three changed figures;
the notebook has eight embedded figures and no execution errors. Use an in-memory
IPython history for headless execution to avoid a shared SQLite history lock.

### Re-estimate the paper genes and fitted model under both selection rules

At the user's request, add two fresh paper-GLM searches alongside the saved
reference: **Paper GLM: original rule** and **Paper GLM: CV selection**. Both start
with no selected genes and use raw VST, no intercept, no regularization, and the
same fixed 142-gene pool. The first reproduces the paper's training
AUC+sensitivity+specificity objective, correlation tie-breaker, and gain >0.01.
It evaluates all candidates, including already-selected genes with deduplicated
formula terms. The second uses mean fivefold training-held-out AUC, changing the
fold seed and requiring gain >1e-12. This CV variant extends the paper method.

Run each procedure afresh for all 20 seeds. After every search, refit its selected
genes on all 130 training participants, estimate coefficients and the first
training Youden cutoff using pROC-compatible probability midpoints, and freeze
that cutoff for test/validation classification. Export coefficients, cutoffs,
convergence/iteration counts, selected genes, search histories, probabilities,
and AUC/accuracy/sensitivity/specificity. DE screening and VST estimation remain
fixed, matching the other seed experiments. Keep the frozen paper reference
separate from these newly fitted models.

**Execution and interpretation:** All 40 additional runs succeeded in 53 seconds.
Every original-rule execution recovered GBP5, BNIP3L, KLF6, DYSF, LASP1, PCBP1 in
order, matching the saved reference probabilities and cutoff within 1e-12. The
paper procedure is deterministic on these fixed inputs: identical results and
100% gene frequencies are expected, not evidence about different training cohorts.
The CV version selected 3–14 genes across seeds. The repeated-selection figures
now contain 13 searched model specifications plus the separate saved reference.

**Validation:** The original-rule audit matches all 994 R candidate composite
scores within 5.33e-15. Check all new coefficients against 10,040 predictions and
all 120 new metric rows against predictions and frozen training cutoffs. Preserve
all earlier raw experiment exports and the 204 protected source artifacts. The
extended notebook verifies 5,574 AUCs, 466,358 participant predictions, 1,846 gene
frequencies, and 3,716 scatter coordinates. All three changed figures were
inspected; earlier fixed-panel figures remain unchanged. Earlier neural-network
failures remain documented: total successful searches are 257 of 260.

### Show the fixed paper reference throughout step 8

Add the saved paper reference as the first facet of both fixed-gene scatter
grids, matching the repeated-selection grid. Reuse its two existing seedless
coordinates without changing exports or counting extra fits. The captions
explicitly retain the paper's original six genes, including in the XGBoost-gene
comparison. Regenerate and inspect only the three step-8 figures from saved
scores; all numerical tables and earlier notebook outputs remain unchanged.

### Name and explain the selection criteria in stability figures

Replace the display labels “Paper GLM: original rule” and “Paper GLM: CV selection”
with “GLM: training composite score” and “GLM: fivefold CV AUC”. Define the composite
as training AUC + sensitivity + specificity in each affected figure. Preserve the
stored model IDs and all fitted results. Add a plain-language explanation and a
descriptive AUC table from the saved runs: the same GLM receives different gene
sets because candidate-scoring participants, objectives, and stopping rules differ.

The training-composite model has higher observed test and external-validation AUC
than the mean CV-selected model here. This supports a descriptive comparison on
these participants, not general superiority of the selection procedure. Explain
that both final models use all 130 training participants, fold fits guide gene
selection, 20 CV runs are separate models rather than an ensemble, and deterministic
20/20 frequencies do not test new training cohorts. Execute the presentation and
new comparison table from saved data, inspect the three changed figures, and verify
that all numerical CSV/gzip exports and fitting/search code remain unchanged.
