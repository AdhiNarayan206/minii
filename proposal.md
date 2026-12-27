# ModelGuard — Project Proposal

## 1. Project at a glance

| Item | Proposal |
| --- | --- |
| Category | Machine Learning Infrastructure / MLOps |
| Team | 5 members |
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| ML and data | scikit-learn, pandas, NumPy, SciPy |
| Database | SQLite first; PostgreSQL if needed |
| Datasets | UCI Adult Income (classification) and California Housing (regression) |
| Budget | Free, open-source tools and personal laptops |

## 2. Simple description — explain it like I'm 10

Imagine you have a robot that predicts whether someone might need a loan. You teach it using old examples. At first, it makes good predictions. But months later, people's jobs, incomes and habits may change. The robot still gives answers, but those answers might not be as good.

**ModelGuard is like a doctor who gives that robot regular health checks.** It does not mainly build the prediction robot. It watches a model that already exists and checks whether something has changed.

It asks: Is the new information different from before? Are the model's predictions changing? When the correct answers become available, is the model still performing well? Which features changed and should be investigated?

If it finds something important, ModelGuard shows an alert on its dashboard.

**In simple words: the ML model makes predictions; ModelGuard checks whether the model is still behaving reliably.**

## 3. What are we actually building?

We are building a web-based monitoring platform, not inventing a new prediction algorithm as the main project.

1. **Sample ML model:** a model trained on a public dataset. This is what we monitor.
2. **Reference data:** a saved sample representing expected or earlier input behaviour.
3. **Incoming data:** new batches representing future use.
4. **Monitoring engine:** Python code that compares reference and incoming data.
5. **Alert and investigation module:** organises detected changes and highlights features worth investigating.
6. **Backend API:** receives datasets, runs checks and stores results.
7. **Frontend dashboard:** displays models, monitoring reports, trends and alerts.

### Simple system flow

The public dataset is used to train a sample model. We save reference data and baseline metrics. New incoming batches are sent to the Python monitoring engine. It checks data quality, data drift, prediction behaviour and performance where labels are available. Results go to the alert module, then the FastAPI backend, and finally the Next.js dashboard.

## 4. Problem statement

Machine-learning models are often evaluated before deployment, but their behaviour can change after deployment. Incoming data may differ from the data used during training, prediction patterns may shift, and the relationship between inputs and correct outcomes may change. These changes can make a model less reliable. ModelGuard proposes a central platform to monitor data quality, data drift, prediction behaviour and model performance, and help developers investigate important changes.

## 5. Objectives

- Build a reusable monitoring platform for machine-learning models.
- Detect changes between reference data and incoming data.
- Monitor prediction distributions.
- Measure actual performance when ground-truth labels become available.
- Simulate different drift conditions in controlled experiments.
- Develop an understandable alert prioritisation and feature-investigation mechanism.
- Evaluate the system using reproducible experiments.
- Provide a dashboard for model health and monitoring history.

## 6. What the monitoring terms mean

### Data quality

Checks whether incoming data is usable: missing values, duplicates, invalid ranges, missing columns or unexpected data types.

### Data drift

Checks whether incoming input-feature distributions have changed compared with reference data. For example, the average age in new data may be much higher than before.

A drift alert does **not** automatically mean the model is inaccurate. It means the data changed and may need investigation.

### Prediction drift

Checks whether the distribution of model outputs has changed. For example, a model used to predict a positive outcome for one quarter of records but now does so for most records.

A prediction change is a signal to investigate, not proof of poor performance.

### Model performance monitoring

When correct labels become available, compare current performance with baseline performance.

- Classification: accuracy, precision, recall, F1-score and ROC-AUC.
- Regression: MAE, RMSE and R².

If actual labels are unavailable, do not display actual accuracy or F1 as if known. Show drift indicators or a clearly labelled estimate only if a suitable estimation method is implemented.

### Concept drift

Concept drift means the relationship between input features and the correct target changes. It is not the same as ordinary feature drift. We will simulate it in controlled experiments by changing the relationship between inputs and labels.

## 7. Dataset strategy

We will start with **two public datasets**. One is enough to build the first version; the second helps test the platform on a different ML task.

| Dataset | Task | Intended use |
| --- | --- | --- |
| UCI Adult Income | Classification | Main development, data quality, feature drift, prediction monitoring and classification performance |
| California Housing | Regression | Secondary validation, numerical drift, prediction monitoring and regression performance |

Sources:

- [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult)
- [California Housing documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html)

For each dataset, prepare separate portions:

- **Training:** fits the model.
- **Validation:** supports model selection and tuning.
- **Reference:** describes expected input behaviour for monitoring.
- **Test:** held aside for final model evaluation.

Avoid data leakage. Do not repeatedly tune against the test set. Keep reference and incoming batches identifiable and separate for monitoring experiments.

Baseline models:

- Adult Income: Logistic Regression or Random Forest classifier.
- California Housing: Random Forest Regressor or another suitable regression baseline.

Record preprocessing, model settings, baseline metrics and reference distributions so experiments can be repeated.

## 8. Proposed technology stack

### Frontend

| Technology | Purpose |
| --- | --- |
| Next.js | Web application and pages |
| TypeScript | Type-safe frontend code |
| Tailwind CSS | Responsive styling and layouts |
| Recharts or Plotly | Drift, performance and trend charts |
| Fetch API or Axios | Communicate with backend |

### Backend

| Technology | Purpose |
| --- | --- |
| Python | ML and monitoring logic |
| FastAPI | APIs between frontend and monitoring engine |
| Pydantic | Validate API requests and responses |
| SQLAlchemy | Database access |
| SQLite | Simple local database for first version |
| PostgreSQL | Optional persistent database for later deployment |

### ML and data

| Technology | Purpose |
| --- | --- |
| pandas | Load and process datasets |
| NumPy | Numerical operations |
| scikit-learn | Train baseline models and calculate metrics |
| SciPy | Statistical tests |
| joblib | Save and load trained models |
| Evidently | Optional benchmark against existing monitoring methods |

### Development tools

- Git and GitHub for version control.
- VS Code for development.
- Postman or FastAPI interactive API docs for API testing.
- Python virtual environments for dependency isolation.
- Docker is optional, not required for the first working version.

**Stack decision:** Next.js + TypeScript + Tailwind CSS for the frontend, and Python + FastAPI for the backend. Keep the monitoring engine as a separate Python module so it can be tested without the web app.

## 9. Four development checkpoints

### Checkpoint 1 — Research and foundation

**Goal:** Prepare data and train the models that ModelGuard will monitor.

Tasks:

- [ ]  Finalise problem statement and objectives.
- [ ]  Study data drift, prediction drift and concept drift.
- [ ]  Review existing tools such as Evidently and NannyML.
- [ ]  Identify what we will measure and compare.
- [ ]  Download and inspect Adult Income.
- [ ]  Download or load California Housing.
- [ ]  Clean and preprocess both datasets.
- [ ]  Create training, validation, reference and test splits.
- [ ]  Train a baseline classification model.
- [ ]  Train a baseline regression model.
- [ ]  Record baseline metrics and reference feature distributions.
- [ ]  Save models and reference data.
- [ ]  Create GitHub repository and project structure.

**Checkpoint output:** Project specification, two prepared datasets, baseline classification and regression models, saved reference data and baseline metrics.

**Explain like I'm 10:** First, we teach two robots how to answer questions. Then we write down how they behave when everything is normal.

### Checkpoint 2 — Core monitoring engine

**Goal:** Build the Python brain that checks models and their data.

**A. Data quality**

- [ ]  Missing-value checks.
- [ ]  Duplicate record checks.
- [ ]  Invalid-value and range checks.
- [ ]  Missing or unexpected columns and data types.

**B. Data drift**

- [ ]  Kolmogorov–Smirnov test for suitable numerical features.
- [ ]  Chi-square test for suitable categorical features.
- [ ]  Population Stability Index (PSI), with documented binning choices.
- [ ]  Compare reference and incoming feature distributions.
- [ ]  Return feature-level results and statistical details.

**C. Prediction monitoring**

- [ ]  Store model predictions for each incoming batch.
- [ ]  Compare prediction distributions.
- [ ]  Track confidence or predicted-value distributions where applicable.

**D. Performance monitoring**

- [ ]  Calculate classification metrics when labels are available.
- [ ]  Calculate regression metrics when labels are available.
- [ ]  Compare current metrics with baseline metrics.
- [ ]  Clearly distinguish measured from estimated performance.

**E. Engine integration**

- [ ]  Create reusable Python modules.
- [ ]  Accept reference data and incoming batches.
- [ ]  Return consistent structured results.
- [ ]  Handle invalid input and missing columns.

**Checkpoint output:** A Python engine that compares data, runs monitoring checks and returns structured results without requiring the frontend.

**Explain like I'm 10:** We build the robot doctor. It checks whether new information looks different and whether the robot's answers are changing.

### Checkpoint 3 — Experiments and intelligent alerts

**Goal:** Test whether monitoring works and make alerts useful.

**A. Test situations**

- [ ]  Normal incoming data.
- [ ]  Sudden feature drift.
- [ ]  Gradual feature drift.
- [ ]  Increased missing values.
- [ ]  Prediction distribution changes.
- [ ]  Controlled concept drift.

**B. Evaluation**

- [ ]  Define known injected changes as experiment ground truth.
- [ ]  Measure detection precision and recall where applicable.
- [ ]  Measure false-positive rate.
- [ ]  Measure detection delay.
- [ ]  Record results for both datasets and task types.
- [ ]  Compare selected methods against a simple baseline and, where feasible, existing tools.

**C. Alert prioritisation**

- [ ]  Combine relevant monitoring signals.
- [ ]  Define understandable severity levels.
- [ ]  Rank alerts using documented rules.
- [ ]  Identify features contributing most to detected drift.
- [ ]  Explain why an alert was generated.
- [ ]  Compare prioritisation with a simple drift-only alert strategy.

**D. Experiment records**

- [ ]  Save configurations and random seeds where relevant.
- [ ]  Save experiment outputs.
- [ ]  Create result tables and charts.
- [ ]  Record limitations and failure cases.

**Checkpoint output:** Reproducible drift simulations, experiment report, alert prioritisation and investigation module, and evidence of what works and what does not.

**Explain like I'm 10:** We give the robot doctor different situations. Sometimes everything is normal; sometimes we change the information. We check whether it notices and whether it raises unnecessary alarms.

### Checkpoint 4 — Web platform and final delivery

**Goal:** Turn the Python engine into a usable web application.

**A. Backend**

- [ ]  Set up FastAPI.
- [ ]  Create model registration endpoints.
- [ ]  Create dataset upload and validation endpoints.
- [ ]  Connect APIs to the Python monitoring engine.
- [ ]  Store model details, monitoring runs and alert history.
- [ ]  Add error handling and input validation.

**B. Frontend**

- [ ]  Set up Next.js, TypeScript and Tailwind CSS.
- [ ]  Create dashboard overview.
- [ ]  Create model registration and selection screens.
- [ ]  Create data upload interface.
- [ ]  Display data quality and drift results.
- [ ]  Display prediction and performance trends.
- [ ]  Create alerts and investigation screens.
- [ ]  Connect frontend pages to FastAPI.

**C. Integration and testing**

- [ ]  Integrate all five members' modules.
- [ ]  Test the full workflow from dataset upload to monitoring report.
- [ ]  Test invalid data and API failures.
- [ ]  Check dashboard results against Python experiment outputs.
- [ ]  Fix major bugs and improve usability.

**D. Final delivery**

- [ ]  Prepare README and installation instructions.
- [ ]  Prepare architecture and workflow diagrams.
- [ ]  Complete technical report.
- [ ]  Include experimental results and limitations.
- [ ]  Prepare screenshots and demonstration.
- [ ]  Deploy if free hosting is practical; otherwise prepare a reliable local demo.

**Checkpoint output:** Working ModelGuard web platform, tested monitoring engine, experiment report, source code and final presentation.

**Explain like I'm 10:** We build a control room for the robot doctor. It shows what was checked, what changed and which problems need attention.

## 10. Five-member team division

Each member owns a technical workstream and documents their own work. Everyone participates in integration and review.

| Member | Main ownership | Responsibilities |
| --- | --- | --- |
| Member 1 | Datasets and baseline models | Data preparation, classification and regression models, baseline metrics |
| Member 2 | Data quality and drift | Quality checks, KS, Chi-square, PSI and feature-level drift |
| Member 3 | Prediction and performance | Prediction monitoring, classification/regression metrics and label handling |
| Member 4 | Experiments and alerts | Drift simulation, evaluation, alert prioritisation and feature investigation |
| Member 5 | Backend and frontend integration | FastAPI, database, Next.js dashboard, API integration and end-to-end testing |

### Documentation ownership

| Report section | Owner |
| --- | --- |
| Introduction, problem statement, objectives and dataset description | Member 1 |
| Literature review and statistical drift methodology | Member 2 |
| Model methodology and performance monitoring | Member 3 |
| Experimental methodology, results, discussion and limitations | Member 4 |
| System architecture, API, frontend/backend implementation and deployment | Member 5 |
| Final editing, formatting, references and presentation | All members |

### Shared team rules

- Each member commits code to the shared GitHub repository.
- Each member documents how their module works and how to run it.
- Agree on input/output formats between modules.
- Review each other's pull requests.
- Integrate regularly rather than waiting until the final week.
- No member should be the only person who understands a critical part of the system.

## 11. Proposed project folder structure

Suggested folders:

- frontend: app, components, lib, types and public assets.
- backend: FastAPI app, API routes, schemas, services and database.
- monitoring: data quality, drift detection, prediction monitoring, performance monitoring and alerts.
- ml_models: classification and regression models.
- datasets: raw, processed, reference and experiment batches.
- experiments: scenarios, evaluation and results.
- docs: proposal, architecture, methodology and final report.
- tests: unit and integration tests.
- Root files: [README.md](http://README.md) and requirements.txt.

Do not commit large datasets, private information, secrets or generated files unnecessarily. Add suitable entries to .gitignore.

## 12. Proposed dashboard pages

1. **Overview:** Registered models, latest monitoring run, current alerts and model health summary.
2. **Models:** Model name, task type, version, dataset and baseline information.
3. **Monitoring:** Data quality, feature drift and prediction drift results.
4. **Performance:** Baseline versus current metrics when actual labels are available.
5. **Alerts:** Severity, affected model, affected features, reason and investigation status.
6. **Experiments:** Drift scenarios, evaluation results and comparison charts.

The dashboard must make clear that a drift warning is not the same as confirmed model failure.

## 13. Social impact

ModelGuard's social impact is mainly indirect. It helps people responsible for deployed ML systems notice possible reliability problems and investigate them.

Potential benefits:

- **Healthcare:** Monitoring changes in data used by clinical prediction systems may help teams investigate when model behaviour changes.
- **Finance:** Monitoring credit-risk or fraud models may help identify changing data patterns and possible reliability issues.
- **Education:** Monitoring educational prediction systems may help institutions investigate whether changing student data affects model behaviour.
- **Public services:** Monitoring models used in service planning or resource allocation may help teams identify unusual changes that deserve review.
- **Responsible AI:** Monitoring can support transparency and accountability by keeping records of model behaviour and alerts.

These are potential application areas, not claims that our student prototype is certified or safe for real-world high-stakes decisions. We will use public datasets and controlled experiments. We will not claim that ModelGuard prevents harm or guarantees fairness without separate evidence and validation.

## 14. Evaluation plan

We need to evaluate both the monitoring engine and usefulness of alerts.

| Area | What we measure |
| --- | --- |
| Data quality | Correct identification of injected missing, invalid and duplicate data |
| Drift detection | Precision, recall and false-positive rate against known injected drift |
| Detection speed | Number of batches or elapsed time before detection |
| Performance monitoring | Correct calculation of metrics against actual labels |
| Alert prioritisation | Whether meaningful issues rank above harmless changes |
| Reliability | Handling of invalid inputs and repeated monitoring runs |
| Usability | Whether a user can register a model, run monitoring and understand results |

Essential comparisons:

- Compare individual statistical drift tests.
- Compare simple alert-on-any-drift with the combined alert strategy.
- Compare monitoring results on classification and regression.
- Record false alarms as well as successful detections.
- Include failure cases and explain why they happened.

Do not claim the system is better than existing tools unless experiments support that conclusion.

## 15. Suggested 8–10 week schedule

| Period | Target |
| --- | --- |
| Weeks 1–2 | Research, datasets and baseline models |
| Weeks 3–4 | Core monitoring engine |
| Weeks 5–6 | Drift experiments and alert intelligence |
| Weeks 7–8 | Backend, frontend and integration |
| Weeks 9–10 | Validation, documentation, deployment and presentation |

If the team has only eight weeks, reduce optional features rather than skipping experiment validation.

## 16. Must-have versus optional features

### Must have

- Reference and incoming data comparison.
- Data quality checks.
- Numerical and categorical drift detection.
- Prediction monitoring.
- Performance evaluation when labels are available.
- Controlled drift experiments.
- Alert prioritisation with explainable rules.
- Dashboard and monitoring history.

### Optional extensions

- More model types and frameworks.
- Scheduled monitoring.
- Email notifications.
- Model version comparison.
- Automated retraining recommendations.
- Natural-language summaries using an LLM.

Do not make LLM explanations or automated retraining a dependency for the first version. Statistical monitoring and evaluation should work independently.

## 17. Risks and mitigation

| Risk | Mitigation |
| --- | --- |
| Drift mistaken for model failure | Separate drift alerts from measured performance degradation |
| Actual labels unavailable immediately | Support delayed labels; do not invent performance metrics |
| Too many false alerts | Evaluate thresholds and compare alert strategies |
| Data leakage | Keep training, validation, reference and test roles clear |
| Existing tools provide similar features | Benchmark them and define a measurable contribution |
| Frontend delays ML development | Complete and test Python engine before full dashboard integration |
| Team integration problems | Agree on API contracts and structured result formats early |
| Scope becomes too large | Complete must-have features before optional extensions |

## 18. Final expected outcome

At the end of the project, a user should be able to:

1. Open ModelGuard.
2. Register a classification or regression model.
3. Provide reference data and a new incoming batch.
4. Run monitoring checks.
5. See data quality, drift and prediction results.
6. Provide actual labels when available to evaluate performance.
7. View prioritised alerts and affected features.
8. Review monitoring history and experiment results.

The final submission should include a functional Next.js and TypeScript frontend, Python FastAPI backend, reusable monitoring engine, two dataset-based demonstrations, reproducible experiments, documentation and a final presentation.

## 19. References and starting resources

- [UCI Adult Income dataset](https://archive.ics.uci.edu/dataset/2/adult)
- [Scikit-learn California Housing](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html)
- [Evidently documentation](https://docs.evidentlyai.com/)
- [NannyML documentation](https://docs.nannyml.com/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Next.js documentation](https://nextjs.org/docs)
- [TypeScript documentation](https://www.typescriptlang.org/docs/)
- [Tailwind CSS documentation](https://tailwindcss.com/docs)
- [Scikit-learn documentation](https://scikit-learn.org/stable/user_guide.html)

---

**Project principle:** Build the monitoring engine first, prove it works through experiments, and then make it easy to use through the web platform. ModelGuard should be judged by the reliability and evidence behind its monitoring—not by how many dashboard charts it contains.