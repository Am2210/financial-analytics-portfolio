# Data Science, Financial Analytics & Applied Research Portfolio

**Anand Mathur**<br>
MS Business Analytics | University of Illinois Chicago

My background combines engineering, business analytics, and hands-on experience in decision science, product analytics, and applied research. I enjoy working through complex problems, exploring unfamiliar technologies, and finding ways to turn data into meaningful insights. Through my work at Farmers Insurance, Sprinklr, and academic research, I've developed an appreciation for experimentation, data quality, and communicating analytical findings to different audiences.

The projects below reflect my interest in applying statistical modeling, machine learning, and data engineering to real-world problems, across applied machine learning, evolutionary optimization, financial intelligence, and decision-support applications.

[Featured Projects](#featured-projects) · [Professional Experience](#professional-experience) · [Technical Skills & Tools](#technical-skills--tools) · [About Me](#about-me)

## Featured Projects

### 01. Evolutionary Fraud Rule Learning — Applied ML Research & Optimization

**Can interpretable evolutionary rules improve fraud detection without increasing the workload of fraud investigators?**

An extension of my graduate capstone research, this project evaluates conventional machine learning and evolutionary rule optimization on **1 million synthetic bank-account applications** from the BAF Variant IV benchmark. It traces the research from standalone genetic algorithms and hybrid scoring to residual fraud detection, then revisits the original findings using fold-local temporal validation and identical review budgets.

At a fixed additional review capacity of 0.50%, the corrected evolutionary policy captured **257 additional fraud cases versus 272 for expanded EBM**, including **62 cases uniquely captured by the rule policy**. The paired confidence interval included zero: the study identifies complementary coverage without claiming superior or statistically equivalent performance.

**[View Research Repository](https://github.com/Am2210/evolutionary-fraud-rule-learning)** · [Experimental Methodology](https://github.com/Am2210/evolutionary-fraud-rule-learning/blob/main/docs/METHODOLOGY.md) · [Results](https://github.com/Am2210/evolutionary-fraud-rule-learning/blob/main/results/corrected/matched_budget_results.csv)

[![Matched review-budget frontier comparing evolutionary rules and expanded EBM](https://raw.githubusercontent.com/Am2210/evolutionary-fraud-rule-learning/main/figures/02_matched_budget_frontier.png)](https://github.com/Am2210/evolutionary-fraud-rule-learning)

**Key skills** · `Python` `InterpretML` `XGBoost` `Scikit-learn` · NSGA-II, interpretable machine learning, temporal backtesting, paired bootstrap uncertainty, matched-capacity evaluation, fairness analysis, and reproducible research with automated CI.

---

### 02. TransUnion Capstone — Fraud Optimization & Evolutionary Algorithms

**Can evolutionary algorithms find readable fraud rules that balance fraud capture with the workload of investigating alerts?**

In this TransUnion-sponsored UIC MSBA capstone, our team compared genetic algorithms, cooperative coevolution, and NSGA-II to discover human-readable IF–THEN rules. Investigators can inspect the conditions behind an alert, while precision, recall, and alert rate let teams compare how much fraud a rule catches against the review workload it creates.

**[View My Development Repository](https://github.com/Am2210/TransUnion_-EA-for-business-rules-)** · [View Final Team Project](https://github.com/dsany94/transunion-fraud-rule-optimization)

![Baseline genetic algorithm convergence chart showing best and population-average validation F1 by generation](assets/images/transunion-research.png)

*Baseline genetic algorithm validation F1 by generation from the earlier Kaggle development experiment. The final integrated team study used synthetic transactions.*

**Team** · Debangana Sanyal, Adrian Garces, Sam Chyu, Anand Mathur, and Siddhi Jain.

**Key skills** · `Python` `DEAP` · Evolutionary search, multi-objective optimization, interpretable rule design, and precision, recall, and alert-rate evaluation.

---

### 03. CreditRisk 360 — Machine Learning & Credit Risk Analytics

**Which small-business lending characteristics are associated with higher recorded charge-off risk, and how can models help prioritize portfolio review?**

CreditRisk 360 uses historical SBA 7(a) records to study five-year recorded charge-offs. It compares logistic regression, random forest, and XGBoost, then examines calibration and portfolio stress scenarios. XGBoost reached **0.7165 ROC-AUC** on the retrospective holdout, and the highest validation-defined risk group captured **30.8% of holdout charge-offs**. For a team with limited review capacity, ranking helps prioritize cases, while calibration checks whether estimated rates match observed outcomes.

**[Launch Live Dashboard](https://creditrisk360-eveittxvutuwaig2upqksd.streamlit.app/)** · [View GitHub Repository](https://github.com/Am2210/CreditRisk360)

[![CreditRisk 360 executive overview with lending volume, recorded charge-offs, and vintage trends](assets/images/creditrisk360.png)](https://creditrisk360-eveittxvutuwaig2upqksd.streamlit.app/)

*The public demo uses aggregate data and offers a narrower set of interactions than the full local application.*

**Key skills** · `Python` `SQL` `DuckDB` `Streamlit` · Feature engineering, holdout validation, probability calibration, SHAP, and credit portfolio monitoring.

---

### 04. EquityLens — Financial Intelligence & Interactive Research Assistant

**Which payment companies turn revenue growth into profitability and cash generation, and how reliably can their disclosures be compared?**

EquityLens benchmarks Visa, Mastercard, and PayPal across five years of SEC disclosures (FY2021–FY2025). It brings peer comparisons, financial statements, cash flows, and illustrative valuation sensitivities into one Streamlit workbench. In the chat-style research assistant, analysts can ask questions about changes in performance and verify answers through deterministic SQL calculations and cited 10-K excerpts.

**[Launch Live Dashboard](https://equitylens-ywwjzfgfgt8uubb88mgtbk.streamlit.app/)** · [View GitHub Repository](https://github.com/Am2210/Equity-Lens)

[![EquityLens research overview with Visa revenue, operating margin, and free cash flow](assets/images/equitylens.png)](https://equitylens-ywwjzfgfgt8uubb88mgtbk.streamlit.app/)

**Key skills** · `Python` `SQL` `DuckDB` `Streamlit` · SEC EDGAR ingestion, financial statement standardization, ratio analysis, peer benchmarking, cited filing retrieval, and valuation sensitivity.

## Professional Experience

**Decision Science Intern — Farmers Insurance | May 2026–Present**

Working in product analytics, with a focus on understanding agent behavior, recommendation-engine performance, and business outcomes. My work includes A/B testing, incremental-lift measurement, conversion-funnel analysis, and developing Streamlit applications that help teams explore results independently.

**Quality Analyst — Zuru Services (Sprinklr Client) | Dec 2023–Dec 2024**

Worked with large-scale customer experience data, validating more than 500,000 records weekly and improving the reliability of analytical outputs. Collaborated with product and engineering teams on model improvements, automated quality checks, and performance reporting.

**Research Assistant — National Institute of Technology, Imphal | Oct 2020–Dec 2022**

Applied Python-based numerical simulations and experimental analysis to evaluate engineering designs, compare performance, and support reproducible research.

## Technical Skills & Tools

- **Programming & Data Engineering** — Python, R, SQL, Pandas, NumPy, DuckDB, Snowflake, AWS, data pipelines, and automation.
- **Machine Learning & Statistical Analysis** — Logistic Regression, Random Forest, XGBoost, Explainable Boosting Machines, PCA, evolutionary algorithms (NSGA-II), temporal validation, probability calibration, SHAP, bootstrap analysis, and statistical hypothesis testing.
- **Experimentation & Product Analytics** — A/B Testing, experiment design, incremental-lift measurement, funnel analysis, segmentation, and selection-bias assessment.
- **Financial & Quantitative Analytics** — Financial statement analysis, credit risk, portfolio risk, bond pricing, VaR, Expected Shortfall, Monte Carlo simulation, and optimization.
- **Visualization & Decision Support** — Streamlit, Tableau, Power BI, interactive dashboards, and analytical reporting.

## About Me

My journey into analytics wasn't exactly linear. I started in mechanical and automation engineering, explored computational research, and eventually found myself drawn to the intersection of technology, data, and business decisions. Each experience has pushed me to learn something new, whether that's a technical skill, a different way of approaching problems, or how to communicate ideas more effectively.

I also serve as Vice President of Internal Operations for the Business Analytics Organization at UIC, where I enjoy collaborating with fellow students and contributing to initiatives that bring people together.

Outside academics and work, I love traveling, exploring new places, and experiencing different cultures. From meeting people with different perspectives to discovering new cuisines, I enjoy experiences that challenge my assumptions and teach me something I didn't know before.
