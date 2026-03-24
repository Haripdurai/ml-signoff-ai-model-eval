# ml-signoff-ai-model-eval

# AI Classification Model Sign-Off — Model Card

**Version:** 1.0  
**Date:** 2026-03-24  
**Audience:** Engineering · Risk/Legal/Compliance · Business Leadership · External/Public  

---

## Part 1 — What Assurance Results Must Be Reported

### A. Predictive Performance (held-out test set)
- Overall: accuracy, precision, recall, F1, AUC-ROC, log-loss
- Per-class breakdown (especially minority classes)
- Full confusion matrix
- Calibration curve — does a 70% confidence prediction materialise 70% of the time?
- Performance at multiple decision thresholds, plus the **chosen threshold and its explicit justification**

### B. Fairness & Bias
- Metrics **disaggregated by every protected/sensitive attribute** available
- Fairness metrics: demographic parity difference, equalized odds, equal opportunity
- Whether any disparate impact threshold (e.g. the 80% rule) is breached

### C. Data Provenance & Quality
- Source, collection period, labelling method, label error rate estimate
- Train / validation / test split sizes and stratification strategy
- Class imbalance ratio in each split
- Known coverage gaps (demographics, geographies, time periods not represented)

### D. Robustness
- Performance on out-of-distribution (OOD) test slices
- Results from data-drift simulation or historical distribution-shift replay
- Adversarial / edge-case testing results

### E. Explainability Evidence
- Global feature importance (SHAP summary or permutation importance)
- Whether any feature is a **proxy for a protected attribute**

### F. Uncertainty Quantification
- Confidence intervals on **all** headline metrics — never point estimates alone
- Test-set sample sizes reported alongside every metric

### G. Baseline Comparison
- Performance vs. majority-class classifier, prior model version, or human reviewer

---

## Part 2 — What Must Never Be Hidden or Softened

| Item | Why it cannot be omitted |
|---|---|
| Subgroup performance gaps | Harm concentrates where the model underperforms |
| Known failure modes & edge cases | Operators must know exactly when not to trust the output |
| Data coverage gaps and collection bias | Defines the true generalisability boundary |
| Confidence intervals | Without them, a metric on a small N is nearly meaningless |
| Deferred risks (issues parked post-launch) | Approvers must see open items, not just resolved ones |
| OOD / distribution-shift degradation | The model cannot be assumed to generalise silently |
| Threshold selection rationale | The choice is non-neutral; different thresholds favour different groups |
| Any post-hoc adjustments (threshold tuning, output clamping) | These can mask underlying model deficiencies |

---

## Part 3 — What Makes a Report Misleading (Even If Technically Accurate)

1. **Reporting aggregate accuracy on an imbalanced dataset without a baseline.**  
   99% accuracy on a 1% positive-rate problem can be achieved by always predicting negative.

2. **Cherry-picking the metric that looks best.**  
   Reporting F1 when AUC-ROC is poor, or AUC when calibration is broken.

3. **Evaluating on a distribution too similar to training data.**  
   Near-duplicate splits inflate apparent performance; leakage is not always obvious.

4. **Hiding test-set size.**  
   "95% accuracy" on n=20 vs n=20,000 are fundamentally different claims.

5. **Suppressing per-class or per-subgroup breakdowns.**  
   Averaging over subgroups hides disparate impact entirely.

6. **Reporting on a cleaned or curated subset only.**  
   If production data is messier than the eval set, real performance will be lower.

7. **No mention of out-of-scope uses.**  
   Silence invites misuse the authors could have anticipated.

8. **Using softened uncertainty language.**  
   Writing *"some variation was observed"* instead of *"error rate is 12% for Group A vs 4% for Group B"* is technically defensible but deliberately obscures severity.

---

## Part 4 — Model Card

> **Format rationale:** A static, versioned document creates a permanent audit trail. It is readable by non-technical stakeholders, aligns with EU AI Act Article 13 transparency requirements and NIST AI RMF (Govern 1.2, Map 1.5), and cannot be retroactively altered without leaving a version history.

---

### Section 1 — Model Overview

| Field | Value |
|---|---|
| Model name | *(fill in)* |
| Version | *(fill in)* |
| Sign-off date | *(fill in)* |
| Task | Classification |
| Input schema | *(fill in)* |
| Output schema | *(fill in — class label + confidence score)* |

---

### Section 2 — Intended & Out-of-Scope Uses

**Intended uses:**
- *(list specific, bounded use cases)*

**Out-of-scope uses:**
- *(list explicitly — do not leave blank)*

---

### Section 3 — Training Data Summary

| Field | Value |
|---|---|
| Source | *(fill in)* |
| Collection period | *(fill in)* |
| Total samples | *(fill in)* |
| Class distribution | *(fill in)* |
| Labelling method | *(fill in)* |
| Label error rate estimate | *(fill in)* |

> ⚠ **FLAG — Coverage Gap:** The following demographics / domains are underrepresented or absent from training data: *(list)*. Model performance on these populations is unvalidated. Deployment scope should be restricted accordingly.

---

### Section 4 — Evaluation Data Summary

| Field | Value |
|---|---|
| Test set size (total) | *(fill in)* |
| Size per class | *(fill in)* |
| Construction method | *(fill in — stratified hold-out, time-based split, etc.)* |
| Distribution match to production | *(fill in)* |

> ⚠ **FLAG — Distribution Mismatch (if applicable):** The test set distribution differs from expected production distribution in the following ways: *(describe)*. Performance figures should be interpreted as optimistic.

---

### Section 5 — Performance Metrics

| Metric | Value | 95% CI | Test N |
|---|---|---|---|
| Accuracy | | | |
| Precision | | | |
| Recall | | | |
| F1-Score | | | |
| AUC-ROC | | | |
| Log-loss | | | |

**Confusion Matrix:** *(embed or attach)*  
**ROC Curve:** *(embed or attach)*  
**Calibration Curve:** *(embed or attach)*

**Chosen decision threshold:** *(value)*  
**Threshold justification:** *(explain the precision–recall trade-off and business rationale)*

---

### Section 6 — Fairness Analysis

| Attribute | Group | Precision | Recall | F1 | Demographic Parity | Equalized Odds |
|---|---|---|---|---|---|---|
| *(e.g. age)* | *(e.g. 18–30)* | | | | | |
| | *(e.g. 31–60)* | | | | | |

> ⚠ **FLAG — Disparate Impact:** Performance gap between *(Group A)* and *(Group B)* exceeds the agreed threshold of 5%. This must be reviewed and signed off by Legal/Compliance before deployment is approved.

---

### Section 7 — Robustness

| Test | Result | Notes |
|---|---|---|
| OOD slice — *(describe)* | | |
| Distribution-shift simulation | | |
| Adversarial / edge-case testing | | |

> ⚠ **FLAG — No OOD Test Suite (if applicable):** Generalisation to out-of-distribution inputs is unvalidated. Deployment should be restricted to in-distribution inputs only, with monitoring alerts for distribution shift.

---

### Section 8 — Explainability

**Top features by importance:** *(list with importance scores)*

| Feature | Proxy Risk | Notes |
|---|---|---|
| *(feature name)* | Yes / No | *(describe if yes)* |

> ⚠ **FLAG — Proxy Feature (if applicable):** Feature *(X)* correlates with protected attribute *(Y)*. Disparate impact analysis required.

---

### Section 9 — Limitations & Known Risks

> These are stated plainly. No softening.

| # | Limitation / Risk | Severity | Status | Owner | Resolution Deadline |
|---|---|---|---|---|---|
| 1 | *(describe)* | High / Med / Low | Open / Resolved | *(name)* | *(date)* |
| 2 | | | | | |

> ⚠ All **Open** items above are unresolved at the time of sign-off. Approvers are accepting deployment with these known risks outstanding.

---

### Section 10 — Use Recommendations

**Human oversight level required:** *(e.g. human review required for all high-confidence negative predictions)*  

**Monitoring requirements post-deployment:**
- *(e.g. weekly data drift check)*
- *(e.g. monthly fairness metric re-evaluation)*
- *(e.g. alert threshold for precision dropping below X%)*

**Conditions for model retraction:**
- *(e.g. subgroup recall drops below Y%)*
- *(e.g. evidence of disparate impact exceeding Z)*
- *(e.g. data distribution shift confirmed beyond agreed tolerance)*

---

### Section 11 — Sign-Off Record

> No approval = no deployment.

| Role | Name | Date | Signature |
|---|---|---|---|
| ML Engineer (model owner) | | | |
| Risk / Compliance | | | |
| Legal | | | |
| Business Lead | | | |
| External / Regulatory (if required) | | | |

---

## Explicit Risk Flag Reference

| Flag | Trigger | Required Action |
|---|---|---|
| ⚠ Coverage gap in training data | Any demographic or domain not represented | State the gap; restrict deployment scope |
| ⚠ Subgroup performance delta > 5% | Fairness analysis reveals disparity | Escalate to Legal/Compliance before approval |
| ⚠ Test set < 500 samples per class | Any class has small N | Widen CIs; treat metrics as indicative only |
| ⚠ Proxy feature present | Feature correlates with protected attribute | Disclose; conduct full disparate impact assessment |
| ⚠ No OOD test suite | Robustness section incomplete | Block deployment or restrict to in-distribution inputs |
| ⚠ Deferred risk item | Any open issue at sign-off | Named owner + resolution deadline mandatory |

---

## Verification Checklist (Pre-Approval)

- [ ] All headline metrics reproduced independently from raw test predictions (not re-running training)
- [ ] Deduplication check confirms zero test/train overlap
- [ ] Per-subgroup sample sizes confirmed sufficient for reported fairness metrics
- [ ] Every ⚠ flag has a named owner visible to all approvers
- [ ] Card peer-reviewed by someone outside the model development team
- [ ] Legal/Compliance has signed off the Fairness Analysis section specifically
- [ ] Sign-Off Record fully populated before any deployment artefact is released

---

*This document constitutes a permanent audit record. Any amendment after initial sign-off must be versioned and re-approved.*