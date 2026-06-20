# Machine Learning: SVMs, Generative Models & EM

Three end-to-end machine learning projects from **CS771: Introduction to Machine Learning** at IIT Kanpur (2025–26), covering supervised classification, probabilistic generative modelling, and unsupervised mixture regression.

---

## Projects

### 1. SVM Hyperparameter Sensitivity Analysis

- Proved that synthetically generated multi-class data is always **linearly separable** via geometric margin analysis
- Systematically studied how regularisation *C*, stopping tolerance, and max iterations affect **LinearSVC** performance across **three difficulty regimes** (low / medium / high challenge)
- Quantified the **bias-variance tradeoff**: hyperparameter sensitivity scales with inter-class margin width; achieved **100% training accuracy** across all regimes with tuned extremal configurations
- Analysed training time and accuracy scaling up to **15,000** samples per class

**Topics:** Linear SVMs · Regularisation · Optimisation · Bias-Variance Tradeoff

📄 [Question Paper](Assignment_1/CS771_Minor_Assignment_1_Question.pdf) · 📝 [Report](Assignment_1/CS771_Minor_Assignment_1_Report.pdf)

---

### 2. Bayesian Image Reconstruction on MNIST

- Derived a **single-step joint MAP inference** procedure for classifying and reconstructing MNIST digits with missing pixels under per-class Gaussian generative models
- Leveraged **Schur complement** decomposition of the covariance matrix to obtain a closed-form classification objective with a reconstruction-uncertainty penalty (−½ log |Σ̄c|)
- Used **pseudo-inverse** (`pinv`) for numerically stable inversion of singular covariance matrices and **`slogdet`** for overflow-safe log-determinant computation
- Evaluated across **5 censoring levels** (2%–51% missing pixels); single-step outperforms the two-step baseline by **0.44%** accuracy under light censoring

**Topics:** Gaussian Generative Models · MAP Inference · Bayes' Rule · Schur Complement · Numerical Stability

📄 [Question Paper](Assignment_2/CS771_Minor_Assignment_2_Question.pdf) · 📝 [Report](Assignment_2/CS771_Minor_Assignment_2_Report.pdf)

---

### 3. EM Mixture Regression for Air Quality

- Applied the **EM algorithm** to learn a mixture of **Ridge regressors** for predicting ground-level ozone concentrations from low-cost sensor data
- Conducted **convergence analysis** (knee point at ~50 iterations) and **model complexity selection** (optimal **K=32** components), achieving best test **MAE ≈ 9.31 ppb**
- Performed **feature ablation** across 5 predictors, identifying **o3op1(mV)** as the dominant predictor (+4.01 ppb MAE impact), followed by temperature (+3.20 ppb)
- Compared against tuned **DecisionTreeRegressor** baselines — mixture model achieves **10% lower MAE** (9.31 vs 10.34) while decision trees offer **35× faster** inference (~0.3 ms vs ~10.5 ms)

**Topics:** EM Algorithm · Mixture Models · Ridge Regression · Feature Importance · Decision Trees

📄 [Question Paper](Assignment_3/CS771_Minor_Assignment_3_Question.pdf) · 📝 [Report](Assignment_3/CS771_Minor_Assignment_3_Report.pdf)

---

## Repository Structure

```
CS771-Machine-Learning/
├── README.md
├── Assignment_1/
│   ├── CS771_Minor_Assignment_1_Question.pdf
│   └── CS771_Minor_Assignment_1_Report.pdf
├── Assignment_2/
│   ├── CS771_Minor_Assignment_2_Question.pdf
│   └── CS771_Minor_Assignment_2_Report.pdf
└── Assignment_3/
    ├── CS771_Minor_Assignment_3_Question.pdf
    └── CS771_Minor_Assignment_3_Report.pdf
```

## Authors

**Group: ML Pirates** — CS771, IIT Kanpur (2025–26)

Each assignment includes a full **NeurIPS-style report** (LaTeX) with mathematical derivations, experimental results, and analysis.
