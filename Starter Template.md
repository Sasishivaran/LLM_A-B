# LLM A/B Test Evaluation — Starter Template 🚀

Welcome to the LLM Engineering A/B Testing project. This repository provides the structural framework for evaluating and comparing the performance of two Large Language Models. 

**Your objective:** Complete the engineering workflow to determine which model performs better based on linguistic metrics and statistical significance.

---

## 📂 Required Resources
Before beginning, ensure you have gathered the following files from the course platform:
* [ab_test_results.csv](https://github.com/Sasishivaran/LLM-Engineering/blob/main/ab_test_results.csv): Primary dataset containing model outputs.
---

## 🛠️ Phase 1: Environment Setup
**Goal:** Prepare your workspace for data science and NLP tasks.

* **Notebook:** [Setup.ipynb](https://github.com/Sasishivaran/LLM-Engineering/blob/main/Setup.ipynb)
* **Tasks:**
    * Install dependencies: `Pandas`, `NumPy`, `scikit-learn`, `SciPy`, and NLP libraries (`NLTK` or `SacreBLEU`).
    * Load the A/B test dataset into a Pandas DataFrame.
    * Perform initial data cleaning and inspection (handling nulls, verifying data types).

---

## ⚙️ Phase 2: Core Activities
*The following activities should be executed to build your evaluation pipeline.*

### 1. Data Ingestion
* **Notebook:** [Data Ingestion](https://github.com/Sasishivaran/LLM-Engineering/blob/main/Core%20Activities_Data_ingestion.ipynb)
* **Tasks:** Validate the dataset schema. Ensure columns for `group` (A/B), `reference text`, `Model_output`, and `Hallucination_label` are consistent and ready for processing.

### 2. Metric Computation
* **Notebook:** [Metric Computation](https://github.com/Sasishivaran/LLM-Engineering/blob/main/Core%20Activities_Metric%20computation_.ipynb)
* **Tasks:** * Compute **BLEU scores** for each example.
    * Compute **Cosine Similarity** for each example.
    * Aggregate results into summary statistics (mean, median, etc.) categorized by model group.

### 3. Statistical Testing
* **Notebook:** [Statistical Testing](https://github.com/Sasishivaran/LLM-Engineering/blob/main/Core%20Activities_Statistical%20testing.ipynb)
* **Tasks:** * Construct a contingency table for hallucination counts.
    * Apply the **Chi-Square test** to determine significance.
    * Report the test statistic, P-value, and provide an effect interpretation.

### 4. Report Synthesis
* **Notebook:** [Report Synthesis](https://github.com/Sasishivaran/LLM-Engineering/blob/main/Core%20Activities_Report%20synthesis.ipynb)
* **Tasks:** * Create visualizations: Histograms of scores, Boxplots of variance, and Confusion counts.
    * Draft an audit report summarizing findings and prioritized recommendations.

---

## 📑 Phase 3: Final Documentation
**Goal:** Synthesize your engineering work into a business-ready report.

Your final submission must include:
1.  **Executive Summary:** A high-level overview of the test results.
2.  **Methods:** Details on metrics and the statistical approach used.
3.  **Calculations:** Summary tables for BLEU, Cosine Similarity, and Chi-Square results.
4.  **Visualizations:** Interpretation of the generated plots.
5.  **Business Recommendation:** Data-driven advice on which model to deploy.
6.  **Self-Assessment:** A checklist of project completion and notes on limitations.

---

> ### 💡 Technical Note
> When interpreting your results, remember that a P-value ($p < 0.05$) indicates statistical significance, suggesting that the difference in model performance is likely not due to random chance.
