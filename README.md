# Predicting Late Deliveries

## A Machine Learning System for Supply-Chain Risk Management

This project develops an order-level machine learning system that identifies orders at elevated risk of late delivery using information available when the order and its initial shipping plan are known.

The intended stakeholder is a supply-chain operations or logistics manager who must decide which orders should receive limited review and intervention resources before shipment.

## Bottom Line Up Front

The final model is a `HistGradientBoostingClassifier` trained and evaluated using a chronological split:

- 70% training
- 15% validation
- 15% held-out testing

The classification threshold was selected entirely from validation data before the final test evaluation. A threshold of **0.47** was chosen to represent an operational review capacity near 40% of incoming orders.

On the chronologically latest 9,863 held-out orders, the model achieved:

| Metric | Held-Out Test Result |
|---|---:|
| Accuracy | 71.51% |
| Precision | 84.04% |
| Recall | 59.56% |
| Specificity | 86.15% |
| Balanced Accuracy | 72.85% |
| F1 Score | 0.6971 |
| ROC-AUC | 0.7694 |
| PR-AUC | 0.8350 |
| Review Workload | 39.01% |

At this operating point:

- 3,848 orders are selected for review.
- 3,234 late-risk orders are correctly identified.
- 59.56% of all late-risk orders are captured.
- Approximately 84 of every 100 reviewed orders are truly late-risk.
- Random review at the same workload would identify approximately 55 late-risk orders per 100 reviews.
- Model-ranked review provides approximately **1.53 times the late-risk yield of random review**.
- Review volume is reduced by approximately 61% compared with reviewing every order.

The threshold of 0.47 is a capacity-based operating recommendation rather than a universally optimal cutoff. The appropriate production threshold would depend on staffing capacity, intervention effectiveness, and verified business costs.

## Business Problem

Late deliveries can increase customer dissatisfaction, support requests, operational costs, and disruption across the supply chain. Because operations teams generally cannot investigate every order, they need a reliable method for prioritizing the orders most likely to require attention.

This project addresses the following business question:

> When an order and its initial shipping plan are known, which orders should be prioritized for operational review because they have an elevated risk of late delivery?

The model is intended to support human decision-making and order triage. It is not intended to automatically cancel orders, penalize customers, deny service, or replace operational judgment.

## Dataset

The project uses the **DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS** dataset published through Mendeley Data.

The original dataset contains:

- 180,519 order-item records
- 65,752 distinct orders
- 53 source columns
- order, customer, product, geographic, shipping, sales, discount, and profitability information
- the binary target `Late_delivery_risk`

The order-level target distribution is:

| Target Class | Orders | Share |
|---|---:|---:|
| Not late | 29,704 | 45.18% |
| Late-risk | 36,048 | 54.82% |

Dataset citation:

> Constante, F., Silva, F., & Pereira, A. (2019).  
> *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Version 4) [Data set].  
> Mendeley Data. DOI: 10.17632/8gx2fvg2k6.4.

Detailed download and file-placement instructions are available in [Data/README.md](Data/README.md).

## Unit of Analysis

The source dataset is recorded at the order-item level, meaning one order may appear across multiple product rows.

All item rows belonging to the same order share the same late-delivery target. Modeling those rows independently would duplicate outcomes and give multi-item orders disproportionate influence.

The data were therefore aggregated to **one row per order** before modeling. The final analytical dataset contains one observation for each of the 65,752 distinct orders.

The aggregation creates order-level features including:

- item count and total quantity
- unique products, categories, and departments
- total sales and discounts
- net order value and order profitability
- mean product price and discount rate
- customer and destination geography
- transaction type and customer segment
- order date and time features
- initial shipping mode and scheduled shipping window

This unit of analysis aligns the model with the stakeholder’s operational decision: whether a particular order should be prioritized for review.

## Prediction Point and Leakage Controls

The prediction point is **order creation, after the order details and initial shipping plan are known but before shipment and delivery outcomes occur**.

The notebook includes a field-by-field leakage, availability, redundancy, privacy, and ethical review. Variables were excluded when they:

- directly reveal the delivery outcome
- are generated after order creation
- are unavailable at the intended prediction point
- duplicate retained information
- identify individual customers or orders
- create unnecessary privacy or memorization risk

Examples of excluded fields include:

- `Delivery Status`
- `Days for shipping (real)`
- `shipping date (DateOrders)`
- `Order Status`
- customer names and email addresses
- password-like fields
- street addresses and fine-grained postal information
- customer, order, and item identifiers
- product-image URLs

The target `Late_delivery_risk` is used only as the outcome and is never included as a predictor.

The model should only be scored using fields that are realistically available when the operations team makes the review decision.

## Project Workflow

The project follows the CRISP-DM framework and develops the solution through the following stages:

1. Business understanding
2. Data understanding and quality review
3. Leakage, privacy, and feature-availability assessment
4. Order-level aggregation
5. Exploratory data analysis
6. Statistical analysis and effect-size interpretation
7. Correlation and multicollinearity review
8. Chronological train, validation, and test splitting
9. Preprocessing and pipeline construction
10. Baseline and candidate model comparison
11. Time-aware hyperparameter tuning
12. Validation-based threshold selection
13. Final held-out test evaluation
14. Calibration and segment-level diagnostics
15. Business-impact and capacity analysis
16. Hypothetical cost-sensitivity analysis
17. Permutation-importance analysis
18. Recommendations, limitations, and ethical review
19. Pipeline serialization and reproducibility verification

## Exploratory and Statistical Analysis

The notebook includes:

- data-quality and missing-value review
- target validation at both the item and order levels
- order-level class-distribution analysis
- temporal trend analysis
- shipping-mode, market, region, customer, and transaction comparisons
- numerical distribution and outlier review
- statistical assumption checks
- Mann–Whitney U tests for numerical predictors
- chi-square tests for categorical predictors
- Benjamini–Hochberg multiple-testing correction
- effect-size interpretation
- Spearman correlation analysis
- Variance Inflation Factor analysis

The statistical results show that most individual numerical features have negligible differences between late-risk and not-late orders.

Categorical relationships are more informative. `Shipping Mode` has the strongest association with late-delivery risk, with a Cramér’s V of approximately 0.456. Transaction `Type` has a smaller association, with a Cramér’s V of approximately 0.082.

Several strong or redundant feature relationships were identified, including:

- `item_count`, `unique_products`, and `unique_categories`
- `total_sales` and `net_order_total`
- `total_sales` and `total_discount`
- `order_month` and `order_quarter`
- `order_weekday` and `order_weekend`
- `Latitude` and `Longitude`

The final tree-based model is less sensitive to multicollinearity than a linear model for prediction. However, correlated variables can still divide permutation importance and complicate feature-level interpretation.

## Chronological Data Split

The data are divided chronologically rather than randomly:

| Partition | Orders | Share | Time Period |
|---|---:|---:|---|
| Training | 46,026 | 70% | January 2015 to March 2017 |
| Validation | 9,863 | 15% | March 2017 to September 2017 |
| Held-out test | 9,863 | 15% | September 2017 to January 2018 |

This design better represents the deployment task of training on historical orders and predicting later orders.

The validation set is used for model comparison and threshold selection. The chronologically latest test set is reserved for final evaluation after the model and operating threshold are fixed.

## Preprocessing and Modeling Approach

The final model uses 31 order-level predictors:

- 21 numerical features
- 10 categorical features

All preprocessing and modeling steps are contained within Scikit-learn pipelines.

Numerical and categorical features are processed separately. Categorical variables are encoded within the pipeline so that preprocessing is learned only from the relevant training data and can be reproduced when future orders are scored.

The following candidate models were compared:

- Dummy Classifier
- Logistic Regression
- Decision Tree
- Random Forest
- Histogram Gradient Boosting

Model selection emphasized:

- PR-AUC
- ROC-AUC
- late-class recall
- precision
- F1 score
- balanced accuracy
- operational review workload
- model runtime

Histogram Gradient Boosting produced the strongest overall validation ranking performance and was selected as the final model.

At the default validation threshold of 0.50, it achieved:

| Metric | Validation Result |
|---|---:|
| Precision | 84.41% |
| Recall | 59.35% |
| ROC-AUC | 0.7669 |
| PR-AUC | 0.8305 |
| Review Workload | 38.31% |

![Validation performance by model](Images/validation_performance_by_model.png)

The final notebook uses a retained time-aware tuned configuration with:

- learning rate: approximately 0.0636
- maximum iterations: 200
- maximum leaf nodes: 21
- minimum samples per leaf: 40
- L2 regularization: approximately 8.91

The randomized-search procedure is defined in the notebook, but the search is not rerun during the final reproducibility execution. Instead, the retained configuration selected during development is fitted using the complete training and validation period before final test evaluation.

## Threshold Selection

The final model produces a probability of late-delivery risk for each order. Rather than automatically using the default classification threshold of 0.50, the operating threshold was selected using the validation set and an explicit review-capacity target.

A threshold of **0.47** produced a validation review workload of approximately 40%:

| Validation Metric | Result at 0.47 |
|---|---:|
| Review Workload | 39.75% |
| Precision | 82.79% |
| Recall | 60.39% |
| Specificity | 84.96% |
| Balanced Accuracy | 72.68% |
| F1 Score | 0.6984 |
| ROC-AUC | 0.7681 |
| PR-AUC | 0.8311 |

The threshold was fixed before the held-out test set was evaluated.

The stakeholder interpretation is:

> When the operations team can review approximately 40% of incoming orders, rank orders by predicted probability and use a threshold near 0.47 to form the review queue.

The threshold is not universally optimal. A production organization should adjust the operating point only after considering staffing capacity, review costs, missed-delay consequences, and measured intervention effectiveness.

![Validation threshold trade-offs](Images/validation_threshold_tradeoffs.png)

## Held-Out Test Performance

After the model and threshold were fixed, the final pipeline was refitted using the combined training and validation periods and evaluated once on the chronologically latest 9,863 orders.

The held-out confusion matrix contains:

| Outcome | Orders |
|---|---:|
| True negatives | 3,819 |
| False positives | 614 |
| False negatives | 2,196 |
| True positives | 3,234 |

The final operating point achieved:

- 84.04% precision
- 59.56% recall
- 86.15% specificity
- 72.85% balanced accuracy
- 0.6971 F1 score
- 0.7694 ROC-AUC
- 0.8350 PR-AUC
- 39.01% review workload

![Held-out test confusion matrix](Images/held_out_test_confusion_matrix.png)

The model’s predicted probabilities were reasonably calibrated during the held-out period:

- Brier score: 0.1834
- weighted absolute calibration error across 10 probability bins: approximately 0.0113

Additional final evaluation figures are available in:

- [Held-out precision-recall curve](Images/held_out_test_precision_recall_curve.png)
- [Held-out ROC curve](Images/held_out_test_roc_curve.png)
- [Held-out calibration curve](Images/held_out_test_calibration_curve.png)

Calibration, segment analysis, permutation importance, and business-impact calculations were treated as final diagnostics. They were not used to revise the already selected model or threshold.

## Review Capacity and Risk Capture

Because review capacity may change, the notebook also evaluates probability-ranked queues at several workload levels.

| Review Capacity | Late-Risk Capture Rate | Precision | Lift Over Random |
|---:|---:|---:|---:|
| 10% | 18.18% | 100.00% | 1.82× |
| 20% | 33.81% | 93.06% | 1.69× |
| 30% | 48.20% | 88.44% | 1.61× |
| 40% | 60.41% | 83.12% | 1.51× |
| 50% | 67.64% | 74.47% | 1.35× |
| 60% | 74.97% | 68.79% | 1.25× |

The exact 40% ranked scenario reviews 3,946 orders, while the fixed threshold of 0.47 reviews 3,848 orders, or 39.01% of the test set.

These operating points are close but not identical because one is based on an exact ranked capacity and the other on a fixed probability cutoff.

![Late-risk capture by review capacity](Images/late_risk_capture_by_review_capacity.png)

## Segment-Level Performance

Performance is relatively stable across the customer segments and the two markets represented in the held-out period.

### Market Performance

| Market | Precision | Recall | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|
| Pacific Asia | 84.43% | 59.63% | 0.7711 | 0.8366 |
| Europe | 83.53% | 59.45% | 0.7667 | 0.8327 |

### Customer-Segment Performance

| Customer Segment | Precision | Recall | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|
| Consumer | 83.22% | 59.56% | 0.7703 | 0.8317 |
| Corporate | 83.77% | 60.05% | 0.7661 | 0.8336 |
| Home Office | 86.84% | 58.76% | 0.7733 | 0.8469 |

These results suggest similar aggregate behavior across the available markets and customer segments. However, they do not constitute a complete demographic fairness assessment.

### Shipping-Mode Performance

Model behavior differs substantially across shipping modes:

| Shipping Mode | Orders | Review Workload | Precision | Recall |
|---|---:|---:|---:|---:|
| Standard Class | 5,888 | 2.12% | 36.80% | 2.05% |
| Second Class | 1,923 | 100.00% | 76.91% | 100.00% |
| First Class | 1,513 | 100.00% | 95.04% | 100.00% |
| Same Day | 539 | 53.25% | 94.43% | 100.00% |

The global threshold therefore:

- flags every First Class order
- flags every Second Class order
- strongly differentiates Same Day orders
- flags very few Standard Class orders
- captures only 2.05% of late-risk Standard Class orders

This is the model’s most important operational limitation. Aggregate performance partly reflects differences in baseline late-risk rates across shipping modes rather than equally strong differentiation within every mode.

The global model should not be used as the only safeguard for Standard Class orders. Future development should evaluate stronger within-mode predictors, supplemental Standard Class review rules, and validation-selected shipping-mode-specific policies using a new untouched chronological test period.

## Model Interpretation

Permutation importance was calculated using average precision on a reproducible sample of 2,000 held-out orders with five repeats per feature.

The most influential features were:

| Rank | Feature | Mean Decrease in PR-AUC | Reliably Positive |
|---:|---|---:|:---:|
| 1 | Shipping Mode | 0.26640 | Yes |
| 2 | `order_hour` | 0.03347 | Yes |
| 3 | Type | 0.01725 | Yes |
| 4 | Order Country | 0.00155 | No |
| 5 | Latitude | 0.00077 | Yes |

`Shipping Mode` is overwhelmingly the model’s dominant feature. Its importance is substantially larger than that of every other predictor, which agrees with the statistical and segment-level findings.

Most financial, order-size, customer, product, and calendar features have near-zero individual permutation importance. This does not necessarily mean that they contain no useful information. Several predictors are correlated or encode overlapping information, so importance may be divided among related variables.

Permutation importance measures predictive dependence rather than causation. The results may also reflect operational patterns specific to the historical DataCo environment.

![Held-out test permutation importance](Images/held_out_test_permutation_importance.png)

## Hypothetical Cost Sensitivity

The dataset does not contain verified values for:

- the cost of reviewing an order
- the financial impact of a late delivery
- the effectiveness of an operational intervention
- the cost of the intervention itself

The notebook therefore evaluates several hypothetical scenarios rather than claiming realized financial savings.

Under all five tested scenarios, the model-based queue reduces expected cost relative to taking no proactive action. Estimated model-based savings range from approximately **$42,370 to $770,020** across the held-out test period, depending on the assumed review cost, late-delivery cost, and intervention effectiveness.

In four of the five scenarios, reviewing every order produces the lowest theoretical expected cost. This occurs because the simplified assumptions:

- apply the same intervention effectiveness to every reviewed late-risk order
- treat review costs as linear
- assume no staffing or capacity constraint
- assume the full stated late-delivery cost is avoidable

Reviewing every order is therefore a theoretical comparison rather than a practical recommendation. The model reviews approximately 39% of orders while concentrating approximately 84% late-risk precision within that queue.

These scenarios demonstrate how operational economics could be evaluated, but they do not establish guaranteed savings. A production pilot must measure actual review costs, intervention outcomes, and avoided late-delivery impacts.

## Business Recommendations

### 1. Deploy a Capacity-Based Risk-Ranking Queue

Use predicted probabilities to rank orders from highest to lowest late-delivery risk rather than treating the model as an automated final decision system.

Begin with review capacity near the validation-selected operating point of approximately 40% of orders. The threshold should then be adjusted using actual staffing availability, review costs, intervention costs, and the consequences of missed late deliveries.

At the fixed threshold of 0.47, the held-out system:

- reviews 39.01% of orders
- captures 59.56% of late-risk orders
- produces 84.04% precision
- provides a 1.53× yield over random review

**Monitor:** review volume, precision, recall, false-positive rate, late-risk capture rate, and late-risk orders found per 100 reviews.

### 2. Apply Shipping-Mode-Specific Operating Policies

The global threshold behaves very differently across shipping modes.

First Class and Second Class orders should receive standardized service-level checks because the current model flags every order in those groups and provides no further prioritization within them.

Potential actions include:

- inventory confirmation
- fulfillment-status review
- carrier confirmation
- proactive customer communication

Standard Class requires separate attention because the current threshold captures only 2.05% of its late-risk orders.

Until stronger within-mode modeling is available, operations should consider a supplemental Standard Class review rule based on business-critical factors such as order value, customer priority, destination complexity, or known fulfillment constraints.

These recommendations reflect predictive associations and operational performance. They do not establish that shipping mode causes late delivery.

**Monitor:** workload, precision, recall, specificity, and intervention success separately for each shipping mode.

### 3. Collect Stronger Real-Time Operational Predictors

Shipping Mode dominates the current model, while most transaction, geographic, and aggregated financial variables provide limited incremental ranking value.

Future data collection should prioritize information that may distinguish risk among orders using the same shipping service:

- carrier identity and recent service performance
- warehouse workload and staffing
- real-time inventory availability
- order-processing and pick/pack timestamps
- route distance and transfer points
- weather, traffic, and disruption indicators
- port, customs, or border delays
- fulfillment-center backlogs
- promised delivery commitments
- intervention type, cost, and outcome

**Monitor:** improvement in PR-AUC, calibration, within-mode recall, capture rate at fixed capacity, and verified financial impact.

### 4. Pilot and Monitor Before Broader Deployment

The model should first be used in a controlled operational pilot rather than as an unattended production decision system.

The pilot should record:

- predicted probability
- review decision
- intervention performed
- actual delivery outcome
- review and intervention cost
- whether the intervention prevented or reduced the delay
- performance by shipping mode, market, and customer segment

Any revised feature set, segment-specific threshold, or shipping-mode model should be evaluated using a new chronological holdout period rather than the current test set.

**Monitor:** probability drift, changing late-risk prevalence, calibration deterioration, intervention success, realized savings, and segment-level precision and recall.

## Limitations and Ethical Considerations

### Limitations

1. **Historical observational data:** The analysis identifies predictive associations rather than causal relationships.

2. **Dataset age and generalizability:** The data represent DataCo operations from 2015 through early 2018. Current operational conditions may differ.

3. **Strong dependence on shipping mode:** Aggregate performance conceals substantial variation among shipping modes.

4. **Limited Standard Class detection:** The fixed threshold captures only 2.05% of late-risk Standard Class orders.

5. **Target and feature structure:** Planned service-level information is closely associated with late-delivery risk, making shipping-plan features unusually dominant.

6. **Retained hyperparameter configuration:** The final notebook uses retained time-aware tuned parameters. The randomized search is defined but is not rerun during the final execution.

7. **No intervention outcomes:** The dataset does not show whether an operational action occurred or prevented a delay.

8. **No verified business costs:** Cost-sensitivity results use hypothetical assumptions and do not represent guaranteed savings.

9. **Capacity-dependent threshold:** The 0.47 threshold reflects a workload target near 40%, not a universally optimal operating point.

10. **Order-level aggregation:** Aggregation aligns the modeling unit with the decision but compresses some item-level information.

11. **Correlated predictors:** Related features can substitute for one another and divide permutation importance.

12. **Permutation-importance sampling:** Importance was estimated from a 2,000-order held-out sample rather than the complete test set.

13. **Limited held-out market coverage:** Only Pacific Asia and Europe appear in the final chronological test period.

14. **Test-set governance:** Post-test diagnostics reveal limitations but were not used to redesign the model or threshold.

15. **Potential drift:** Customer, product, carrier, route, and fulfillment patterns may change over time.

### Ethics and Privacy

Personal and identifier-like fields were excluded, including:

- names
- email addresses
- password-like fields
- street addresses
- customer, order, and item identifiers
- fine-grained postal information
- product-image URLs

The model should support beneficial operational review and proactive communication. It should not be used to penalize customers, deny service, change prices unfairly, or make other adverse decisions about individuals.

Human operations staff should retain final decision authority. A risk score should prompt review rather than automatically determine fulfillment, cancellation, customer treatment, or carrier action.

Performance should be monitored separately across operational groups. Customer Segment is not a complete proxy for legally protected demographic characteristics, and the available data do not support a comprehensive demographic fairness assessment.

Geographic variables should be used only for legitimate logistical purposes because location information may indirectly reflect socioeconomic or demographic differences.

Operational users should understand:

- what the model predicts
- when the prediction is made
- which information is excluded
- how the threshold is selected
- that predictions can be incorrect
- that shipping mode strongly influences the score

## Repository Structure

```text
Capstone-Project-2-Late-Delivery-Risk/
|
|-- README.md
|-- LICENSE
|-- .gitignore
|-- requirements.txt
|-- Late Delivery Risk Final.ipynb
|
|-- Data/
|   |-- README.md
|   |-- Raw/
|   |   |-- DataCoSupplyChainDataset.csv
|   |   `-- DescriptionDataCoSupplyChain.csv
|   |
|   `-- Outputs/
|       |-- final_results_summary.csv
|       |-- final_results_summary.txt
|       |-- model_decision_log.csv
|       |-- validation_model_comparison.csv
|       |-- validation_threshold_table.csv
|       |-- final_test_metrics.csv
|       |-- final_test_segment_performance.csv
|       |-- hypothetical_cost_sensitivity.csv
|       `-- additional reusable analysis tables
|
|-- Models/
|   |-- late_delivery_risk_pipeline.joblib
|   `-- late_delivery_risk_model_metadata.json
|
|-- Images/
|   |-- validation_performance_by_model.png
|   |-- validation_threshold_tradeoffs.png
|   |-- held_out_test_confusion_matrix.png
|   |-- held_out_test_precision_recall_curve.png
|   |-- held_out_test_roc_curve.png
|   |-- held_out_test_calibration_curve.png
|   |-- late_risk_capture_by_review_capacity.png
|   `-- held_out_test_permutation_importance.png
|
`-- Presentation/
```

The large raw DataCo files are excluded from Git tracking through `.gitignore`. Instructions for downloading and placing those files are provided in `Data/README.md`.

The `Data/Outputs` directory contains reusable CSV and text summaries generated directly by the notebook. These files support the README, peer discussion, presentation, and future review without requiring results to be manually copied from notebook output.

## Running the Project

### 1. Clone the Repository

```bash
git clone https://github.com/btrott25-droid/Capstone-Project-2-Late-Delivery-Risk.git
cd Capstone-Project-2-Late-Delivery-Risk
```

### 2. Create and Activate a Python Environment

The final notebook was executed using Python 3.10.18.

One possible Conda setup is:

```bash
conda create -n late-delivery-risk python=3.10
conda activate late-delivery-risk
```

### 3. Install the Required Packages

Install the audited project dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

The final notebook was executed using the following primary package versions:

| Package | Version |
|---|---:|
| Python | 3.10.18 |
| pandas | 2.3.2 |
| NumPy | 1.26.4 |
| SciPy | 1.15.2 |
| Scikit-learn | 1.7.2 |
| statsmodels | 0.14.6 |
| Matplotlib | 3.10.9 |
| Joblib | 1.5.3 |

### 4. Download the Dataset

Follow the instructions in:

```text
Data/README.md
```

Place the required source files in:

```text
Data/Raw/
```

The expected raw filenames are:

```text
DataCoSupplyChainDataset.csv
DescriptionDataCoSupplyChain.csv
```

### 5. Open the Final Notebook

```text
Late Delivery Risk Final.ipynb
```

### 6. Confirm the Runtime Switches

The final reproducibility execution uses:

```python
RUN_TUNING = False
RUN_PERMUTATION_IMPORTANCE = True
```

`RUN_TUNING=False` uses the retained time-aware tuned configuration rather than rerunning randomized search.

`RUN_PERMUTATION_IMPORTANCE=True` recreates the final feature-importance table and visualization.

### 7. Restart and Run All Cells

Restart the kernel, clear all outputs, and run the notebook from top to bottom without manually changing execution order.

A successful run recreates the principal model, metadata, output tables, and figures.

## Reproducibility

The completed workflow includes:

- fixed random seeds
- documented Python and package versions
- explicit project-relative file paths
- one row per order as the modeling unit
- chronological training, validation, and test partitions
- preprocessing contained within Scikit-learn pipelines
- time-aware tuning logic
- validation-only threshold selection
- one final held-out test evaluation
- deterministic capacity analysis
- reproducible permutation-importance sampling
- serialized preprocessing and model logic
- model metadata and a SHA-256 checksum
- automated artifact verification
- a final restart, output clearing, and successful top-to-bottom execution

The serialized model is saved as:

```text
Models/late_delivery_risk_pipeline.joblib
```

The associated metadata are saved as:

```text
Models/late_delivery_risk_model_metadata.json
```

The serialized pipeline was reloaded and verified against the in-memory model:

- maximum probability difference: 0.0
- probabilities match: `True`
- classifications match: `True`
- model checksum matches metadata: `True`
- feature schema matches: `True`
- fixed threshold matches: `True`

The saved model artifact is approximately 0.36 MB.

The final clean execution confirmed that all 13 required model, metadata, summary, and image artifacts were generated successfully.

## Key Output Files

### Final Notebook

[Late Delivery Risk Final.ipynb](Late%20Delivery%20Risk%20Final.ipynb)

### Model Artifacts

- [Serialized model pipeline](Models/late_delivery_risk_pipeline.joblib)
- [Model metadata](Models/late_delivery_risk_model_metadata.json)

### Final Result Summaries

- [Final results summary](Data/Outputs/final_results_summary.csv)
- [Final results summary text](Data/Outputs/final_results_summary.txt)
- [Model decision log](Data/Outputs/model_decision_log.csv)
- [Final test metrics](Data/Outputs/final_test_metrics.csv)
- [Segment-level performance](Data/Outputs/final_test_segment_performance.csv)
- [Capacity scenarios](Data/Outputs/capacity_scenarios.csv)
- [Hypothetical cost sensitivity](Data/Outputs/hypothetical_cost_sensitivity.csv)
- [Permutation importance](Data/Outputs/permutation_importance.csv)

## References

- Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Version 4) [Data set]. Mendeley Data. DOI: 10.17632/8gx2fvg2k6.4.

- Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., VanderPlas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*(85), 2825–2830.

## License

The original code and documentation in this repository are available under the MIT License. See [LICENSE](LICENSE).

The DataCo dataset is distributed separately under the Creative Commons Attribution 4.0 International license. Dataset ownership remains with its original creators.