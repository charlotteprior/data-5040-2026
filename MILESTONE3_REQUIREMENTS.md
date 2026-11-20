# Milestone 3 Requirements: Integrated Workflow and Model Selection

100 points. Canvas due date: **Tuesday, Nov 24, 2026, 11:59pm** (the syllabus date, Oct 29, is superseded by Canvas). One attempt. Submit a **fully executed `.ipynb`**, **Workflow Canvas v3**, a **short Milestone 2 feedback matrix**, and **reproducibility + AI-use notes**. A repository link is encouraged.

**Guiding question.** Which complete learning workflow should be selected for the intended application, based on what development evidence, and why can that evidence be trusted?

**Grading principle.** A simple, valid, well-defended workflow beats a complex one with invalid validation. Claims must not exceed the evidence. Final test performance is **not** reported in this milestone; only protection of the test set is shown.

**Out of scope (Milestone 4).** Deeper error and subgroup analysis, interpretation, deployment and monitoring, model card.

## Mathematical contract to carry into the notebook

For candidate family $j$, configuration $\lambda$, fold $k$:

$$\hat M_{j,\lambda,k}(x)=f_{\hat\theta_{j,\lambda,k}}\big(T_{\hat\eta_{j,\lambda,k}}(x)\big)$$

$$\hat R_{val,k}(j,\lambda)=\frac1{|V_k|}\sum_{i\in V_k}\ell(\hat M_{j,\lambda,k}(x_i),y_i),\qquad \hat R_{CV}(j,\lambda)=\frac1K\sum_{k=1}^K\hat R_{val,k}(j,\lambda),\qquad (j^*,\lambda^*)\in\arg\min_{j,\lambda}\hat R_{CV}(j,\lambda)$$

For metrics where larger is better (PR-AUC), use the maximization form. The selected development score is **not** an unbiased test estimate.

## Section checklist

### 1. Continuity, feedback response, current research claim (10)
- [ ] Restate: purpose, intended use, observation, target, predictors legitimately available at use time, unseen-data objective.
- [ ] **Milestone 2 feedback matrix** (items below): feedback, revision or justified retention, executed evidence/cell, status and remaining risk.
- [ ] One-page progress synopsis (markdown cell).
- [ ] Updated problem/feature contract if anything changed.
- [ ] Answer the original problem; do not silently redefine it.

### 2. Feature information boundary and learning-unit audit (10)
- [ ] Feature-lineage table for every predictor used in each candidate: source, measurement/use time, transformation, fitted state (if any), training boundary, retain/exclude.
- [ ] Separate fixed measurements from quantities estimated from data (imputation values, scalers, encoders, selected features, tuned thresholds).
- [ ] Audit direct/indirect leakage: target descendants, downstream fields, repeated subjects, identical profiles, pre-split preparation.
- [ ] Concise automated checks (asserts).
- [ ] **PCP information schedule** (from feedback): what is known before the visit vs only after clinical assessment/diagnosis.
- [ ] **Two labeled estimands** with a restricted-feature sensitivity analysis (see "Decisions").

### 3. Integrated, reproducible preprocessing/model pipeline (20)
- [ ] End-to-end `Pipeline` + `ColumnTransformer` from the raw UCI table to predictions; the code that actually runs.
- [ ] Learned preprocessing fitted on each fold's training partition only; same fitted state applied to the validation partition.
- [ ] At least one **fitted-state example** (scaler means, imputer medians, encoder categories, selected features, coefficients, tree/boosting settings).
- [ ] Explain what is fixed, trained, and saved/regenerated.
- [ ] Appropriate categorical handling (ordinal codes: numeric vs one-hot, with the linear-spacing assumption stated).
- [ ] Minimal end-to-end execution sequence (raw data to prediction in a few cells).

### 4. Candidate models, inductive bias, justified comparisons (15)
- [ ] Baseline from Milestone 2 plus **at least two meaningfully distinct candidates**.
- [ ] Candidate-rationale matrix: for each, (i) what is learned, (ii) assumptions and inductive bias, (iii) computation, (iv) expected failure modes, (v) why it deserves comparison here.
- [ ] Executed fitting and selection results.

### 5. Feature/model/hyperparameter selection without contamination (15)
- [ ] Search specification: parameter ranges and why plausible; number of candidates evaluated; computational budget.
- [ ] Search runs on development data only (`GridSearchCV`/`RandomizedSearchCV` or a controlled manual loop with fixed folds).
- [ ] Feature selection, threshold tuning, imputation, representation fitting, tuning: all inside the development boundary.
- [ ] Selected candidate, its parameters, and the development evidence. Do not call the winning validation score a final test result.
- [ ] Executed score table, chosen configuration, explicit selection protocol.
- [ ] Nested-CV intuition: at least a small outer loop or a clear statement of what it would show (threshold selection should be nested or frozen).

### 6. Validation architecture, generalization, final-test isolation (15)
- [ ] Row counts, target distribution per partition, zero-overlap checks (`ID` disjoint; identical-profile overlap reported).
- [ ] Document what each fold fits and what its validation rows contribute.
- [ ] Final test partition untouched (the Milestone 2 locked test set; nothing in this notebook reads `test`).
- [ ] Short statement of what the evaluation supports and what it cannot (same-wave, new respondents; not other years or clinics).

### 7. Model-comparison results and choice (10)
- [ ] Table: baseline and each candidate, representation/key hyperparameters, development metrics (mean ± SD over folds), fold variation/limitations, retain/replace decision.
- [ ] Same target, same folds, same metrics for every row.
- [ ] Distinguish ranking (PR-AUC, ROC-AUC), probability quality (log loss, Brier, calibration), and thresholded decisions (precision at 80% recall).
- [ ] Trade-offs: generalization, complexity, computation, interpretability, practical use. If extra complexity does not help, say so.

### 8. Workflow Canvas v3, reproducibility, AI-use statement (5)
- [ ] Canvas v3: problem, data, split, learned preprocessing, baseline, candidates, tuning/selection, validation, chosen workflow. Fixed vs learned, stored state, evaluation boundaries.
- [ ] Notebook fully executed from a **fresh kernel**: every code cell has an execution count and saved output.
- [ ] Seeds, package versions (exact manifest), deterministic vs stochastic behavior, data-access instructions (UCI via `ucimlrepo`).
- [ ] **AI-use statement**: tool, why, and how code, methods, facts and conclusions were independently checked. (Draft is provided; the author confirms its accuracy.)
- [ ] What remains for Milestone 4.
- [ ] If companion files (`README.md`, `requirements.txt`) are mentioned in the notebook, they must be included in the submission archive, or the mention removed.

## Milestone 2 feedback to respond to (matrix seed)

Source: the instructor's AI grader, 93/100. Each row needs: revision or justified retention, evidence cell, status.

| # | Grader finding | Planned response | Where |
|---|---|---|---|
| 1 | **Label meaning unresolved.** UCI says `Diabetes_binary = 1` is "prediabetes or diabetes"; the M2 notebook asserted "diabetes only" from an external check that was not provided. | Label the target conservatively as "the distributed UCI binary field"; mark the diabetes-only reading as unverified unless reproducible evidence is included; word clinical claims accordingly. See Decisions. | Sec. 1, 2 |
| 2 | Provenance: describe two layers (CDC survey design vs the third-party processed 21-feature table); ID proves row identity only. | Add two-layer provenance paragraph; keep ID caveat. | Sec. 1, 2 |
| 3 | Leakage: define a PCP-visit information schedule; report a restricted-feature sensitivity analysis without diagnosis-dependent care contact; two labeled estimands. | Information schedule table; tiered feature sets evaluated with the same folds. | Sec. 2, 7 |
| 4 | Feature ladder: express as marginal PR-AUC per added question using development folds. | Reuse the group ladder, restated as information efficiency. | Sec. 2 / 7 |
| 5 | Ordinal codes scaled as numbers impose linear spacing. | Compare numeric vs one-hot coding as a candidate dimension; state the assumption. | Sec. 3, 4 |
| 6 | Theoretical in-sample best accuracy for identical-profile groups. | Sum each profile's majority count / n, labeled a sample-specific diagnostic bound, not Bayes accuracy. | Sec. 2 |
| 7 | Show a reliability curve; operating point tied to an alert budget; translate to a 1,000-person clinic list; nest or freeze the threshold. | Calibration plot per finalist; precision at a fixed flagged share; worked 1,000-person example; threshold chosen inside inner folds. | Sec. 5, 7 |
| 8 | Hash/print fitted scaler state for two folds and assert it differs from the all-development fit. | Add to the fitted-state evidence. | Sec. 3 |
| 9 | Companion files not in the submitted archive; two code cells without execution counts; no exact version manifest. | Include files or drop the claims; fresh-kernel rerun; `pip freeze`-style manifest of the packages used. | Sec. 8 |
| 10 | Keep locked test untouched until label source and use are settled. | Same locked split; assert nothing here reads it. | Sec. 6 |

## Notebook plan (`milestone3.ipynb`)

Builds on `milestone2.ipynb`; reuses its setup, load, target, split and metric code, then adds:

0. Setup, versions, seed, data load, target, **same locked split** (identical seed 5040, so dev/test are the Milestone 2 partitions)
1. Continuity, feedback matrix, one-page synopsis
2. Feature lineage, PCP information schedule, leakage checks, identical-profile bound
3. Integrated pipeline and fitted-state evidence
4. Candidate rationale matrix
5. Search specification and development-only selection (inner CV; outer loop for an honest development estimate)
6. Validation architecture and test isolation
7. Comparison table and choice
8. Canvas v3, reproducibility, AI-use statement, Milestone 4 handoff

## Decisions to settle before building

1. **Positive-label wording and verification.** Conservative wording is required either way. Optional: include the external cross-check as a clearly labeled, reproducible appendix.
2. **Candidate workflows.** Proposed: baseline = unweighted logistic regression (all features, numeric ordinals). A = regularized logistic regression (L1/L2/elastic net, tuned `C`) with one-hot ordinal codes. B = tree ensemble (`HistGradientBoostingClassifier`, tuned depth/learning rate/regularization). Optional: restricted-feature variants of the best candidate.
3. **Which features are "diagnosis-dependent"** for the restricted estimand. Proposed restricted set removes care-contact and known-condition history (`CholCheck`, `AnyHealthcare`, `NoDocbcCost`, `HighBP`, `HighChol`, `Stroke`, `HeartDiseaseorAttack`) and possibly `GenHlth`/`PhysHlth`/`DiffWalk`. The author decides.
4. **Selection criterion.** Proposed: maximize cross-validated PR-AUC; tie-break on log loss; report precision at 80% recall, Brier and calibration for the finalists.
5. **Compute budget.** About 203k development rows; use `RandomizedSearchCV` (roughly 20-30 configurations per family) on the full development set, with the outer loop limited to 3-5 folds. Document the budget.

## Risks and cautions

- Tuning a threshold or choosing among many candidates on the same folds makes the winning score optimistic; the outer loop addresses this.
- Fold SD of PR-AUC in Milestone 2 was about 0.011, so candidate differences below that are not meaningful.
- 12.6% of test rows had an identical-profile respondent in development in Milestone 2; this carries into development folds too and should be mentioned as a caveat on every score.
- The AI-use statement must reflect what was actually done; the author confirms it.
