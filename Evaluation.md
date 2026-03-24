# AI Model Sign-Off — Evaluation Notes

---

## Part 1: The Core Discussion Questions

### 1. What assurance results must be reported to justify deployment?

**Model Answers:**

- **Performance metrics relevant to the context:** e.g. Precision vs. Recall. In healthcare, missing a diagnosis (false negative) is worse than a false positive.
- **Fairness and Bias testing:** Results showing how the model performs across different demographic groups (especially protected characteristics under the UK Equality Act 2010).
- **Data Provenance:** Where the training data came from, its age, and its limitations.
- **Robustness/Security tests:** How the system handles unexpected inputs, edge cases, or adversarial attacks.
- **Explainability metrics:** Evidence that the model's outputs can be reasonably explained to an end-user or auditor.

> "Overall accuracy" is a vanity metric. A system that is 95% accurate overall but 0% accurate for a specific minority group is **not safe for deployment**.

---

### 2. What information should never be hidden or softened?

**Model Answers:**

- **Known failure points and edge cases:** Specific scenarios where the model is known to hallucinate, fail, or degrade.
- **Bias against protected groups:** Any statistical evidence of disparate impact (e.g. gender, race, age).
- **"Out-of-Scope" uses:** Clear warnings on what the AI should not be used for.
- **Data gaps:** Acknowledging if the training data lacked representation from certain regions, demographics, or edge cases.

> This is about liability and ethics. "Softening" risks — e.g. saying *"performance varies slightly"* instead of *"the system fails 40% of the time for older users"* — leads to misuse and potential legal action.

---

### 3. What would make a report misleading, even if technically accurate?

**Model Answers:**

- **Averaging out the harm (Simpson's Paradox):** Showing a high average success rate that hides terrible performance for a specific subgroup.
- **Using confusing statistical jargon:** Hiding the reality behind complex math so non-technical stakeholders (like a CEO or a judge) misunderstand the risk.
- **Cherry-picking the test data:** Only testing the AI on data it is already good at evaluating, rather than real-world, messy data.
- **Omitting the baseline:** Saying "AI improved efficiency by 50%" without stating the baseline was incredibly low to begin with.

> Accuracy and transparency are not the same thing. A report is misleading if the intended audience walks away with a **false sense of security**, regardless of the numbers on the page.

---

## Part 2: Model Card vs. Dashboard

### Option A: The Model Card *(Pre-deployment / Governance)*

- **What to include:** Intended use cases, out-of-scope uses, architecture type, training data summary, and ethical considerations.
- **Explicitly flag as risky:** *"Do not use this HR resume screener for candidates outside the UK, as it was not trained on international qualifications."*

> A Model Card is like a **nutritional label on food**. It tells you what is inside and who should avoid it — *before* you consume it.

---

### Option B: The Dashboard *(Post-deployment / Live Monitoring)*

- **What to include:** Live data drift metrics (is the real-world data changing?), latency, error rates, and volume of requests.
- **Explicitly flag as risky:** A prominent alert if the confidence score of the AI suddenly drops, or if the demographic distribution of users shifts drastically from the training data.

> A Dashboard is like the **dashboard of a car**. It tells you how the system is behaving *right now* in the real world.