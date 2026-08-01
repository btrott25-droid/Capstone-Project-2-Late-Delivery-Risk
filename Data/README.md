# Data Directory

## Dataset

This project uses the **DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS** dataset published through Mendeley Data.

The dataset contains supply-chain records covering orders, customers, products, sales, discounts, profitability, geography, shipping plans, and delivery outcomes.

## Citation

Constante, F., Silva, F., & Pereira, A. (2019).  
*DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Version 4) [Data set].  
Mendeley Data.  
DOI: https://doi.org/10.17632/8gx2fvg2k6.4

## Required Files

Download Version 4 of the dataset and place the following files inside the `Data/Raw` directory:

```text
Data/Raw/DataCoSupplyChainDataset.csv
Data/Raw/DescriptionDataCoSupplyChain.csv
```

The expected data-directory structure is:

```text
Data/
|
|-- README.md
|
|-- Raw/
|   |-- DataCoSupplyChainDataset.csv
|   `-- DescriptionDataCoSupplyChain.csv
|
`-- Outputs/
    |-- dataset_summary.csv
    |-- column_inventory.csv
    |-- feature_availability.csv
    |-- order_target_summary.csv
    |-- validation_model_comparison.csv
    |-- validation_threshold_table.csv
    |-- final_test_metrics.csv
    |-- final_test_segment_performance.csv
    |-- final_results_summary.csv
    |-- final_results_summary.txt
    |-- model_decision_log.csv
    |-- capacity_scenarios.csv
    |-- hypothetical_cost_sensitivity.csv
    |-- permutation_importance.csv
    `-- additional reproducible analysis tables
```

## Primary Modeling File

```text
Data/Raw/DataCoSupplyChainDataset.csv
```

This file contains the order-item-level supply-chain records used for:

- data-quality review
- leakage and privacy assessment
- order-level aggregation
- exploratory data analysis
- statistical analysis
- feature engineering
- model training and validation
- held-out test evaluation
- business-impact analysis

The raw file contains:

- 180,519 order-item records
- 65,752 distinct orders
- 53 source columns
- the binary target `Late_delivery_risk`

## Data Dictionary

```text
Data/Raw/DescriptionDataCoSupplyChain.csv
```

This file contains descriptions of variables included in the primary DataCo dataset.

The project notebook also creates a field-level inventory documenting:

- feature availability
- leakage risk
- privacy concerns
- redundancy
- modeling inclusion or exclusion decisions

The resulting table is saved as:

```text
Data/Outputs/feature_availability.csv
```

## File Not Used

The original DataCo download also contains:

```text
tokenized_access_logs.csv
```

This file contains clickstream and access-log information. It is not used in the late-delivery prediction project and does not need to be placed in the repository.

## Unit of Analysis

The raw dataset is recorded at the order-item level, meaning that one order may appear across multiple product rows.

All item rows belonging to the same order share the same `Late_delivery_risk` target. Modeling those rows independently would duplicate outcomes and give multi-item orders disproportionate influence.

The notebook therefore aggregates the data to **one row per order** before model training.

The final analytical dataset contains:

- 65,752 order-level observations
- 29,704 not-late orders
- 36,048 late-risk orders
- a late-risk rate of 54.82%

The order-level target distribution is saved as:

```text
Data/Outputs/order_target_summary.csv
```

## Prediction Point and Leakage Controls

The prediction point is order creation, after the order details and initial shipping plan are known but before shipment and delivery outcomes occur.

Fields are excluded when they:

- directly reveal the final delivery outcome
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
- customer names
- email addresses
- password-like fields
- street addresses
- customer, order, and item identifiers
- product image URLs

The target `Late_delivery_risk` is used only as the model outcome and is never included as a predictor.

## Generated Outputs

The final notebook saves reusable analysis tables to:

```text
Data/Outputs/
```

These outputs include:

- dataset and column summaries
- feature-availability documentation
- target-distribution tables
- exploratory shipping, market, and regional summaries
- statistical-test results
- chronological split documentation
- validation model comparisons
- validation threshold analysis
- final held-out test metrics
- calibration results
- segment-level performance
- business-impact summaries
- review-capacity scenarios
- hypothetical cost-sensitivity analysis
- permutation importance
- the final project decision log

The output files are generated directly from notebook objects to reduce manual transcription errors and maintain consistency across the notebook, README, discussion post, and presentation.

## Why the Raw Data Are Not Included

The raw dataset is not committed to the GitHub repository because:

1. It is distributed separately by the original dataset creators.
2. The primary CSV file is large and would unnecessarily increase repository size.
3. Users should obtain the data directly from its authoritative source.
4. The repository’s `.gitignore` file prevents accidental inclusion of raw source files.
5. Excluding the raw data keeps the repository focused on reproducible code, documentation, models, figures, and derived outputs.

After downloading the dataset, users must place the required files in `Data/Raw` before running the notebook.

## Reproducing the Outputs

After placing the required files in `Data/Raw`:

1. Open `Late Delivery Risk Final.ipynb`.
2. Confirm that the project path configuration points to the repository root.
3. Set:

```python
RUN_TUNING = False
RUN_PERMUTATION_IMPORTANCE = True
```

4. Restart the kernel.
5. Clear all notebook outputs.
6. Run all cells from top to bottom.

A successful run recreates the principal tables in `Data/Outputs`, the figures in `Images`, and the serialized model artifacts in `Models`.

## Licensing

The DataCo dataset is distributed under the **Creative Commons Attribution 4.0 International license**, also known as **CC BY 4.0**.

Ownership of the dataset remains with its original creators.

The MIT License in the root of this repository applies only to the original code and documentation created for this project. It does not replace, modify, or supersede the dataset’s separate license.