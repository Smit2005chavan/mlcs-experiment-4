# Phishing URL Feature Engineering & Analysis

**MLCS Experiment 04** · Machine Learning for Cyber Security

A defensive machine-learning lab experiment focused on preparing phishing URL data, comparing an original dataset with a generated noisy sample, inspecting data quality, and visualising feature importance and phishing subtypes.

## Objective

Explore data preparation and feature analysis for phishing website detection using a Random Forest model as a feature-importance tool.

## Input

The script expects `phishing.csv` in the working directory. Its header documents a Kaggle phishing dataset with approximately 11,054 samples. Use the matching dataset schema, including the `class` column, where the code expects `-1` for phishing and `1` for legitimate records.

## Workflow

1. Load the baseline phishing dataset.
2. Create a generated comparison sample by sampling phishing and legitimate records and adding controlled noise to selected feature values.
3. Inspect missing values, duplicates, and class balance.
4. Remove the index column and duplicate rows, then create a binary class label.
5. Train Random Forest models to calculate feature-importance rankings.
6. Assign phishing records to heuristic subtypes using URL and website feature indicators.
7. Export cleaned CSV files and visualisations.

## Outputs

The script documents these outputs:

- `exp3_cleaned.csv`
- `exp4_cleaned.csv`
- `feature_importance.csv`
- `exp4_01_dataset_comparison.png`
- `exp4_02_attack_type_distribution.png`
- `exp4_03_correlation_heatmap.png`
- `exp4_04_feature_distribution.png`
- `exp4_05_attack_radar.png`

## Run

Install the Python packages used by the script:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Place `phishing.csv` in the working directory and run:

```bash
python "python/python_code_MLCS_Exp.4"
```

## Important methodology notes

- The generated comparison dataset is sampled from the baseline dataset with replacement and modified with synthetic feature noise. It is a simulation, not a newly collected real-time dataset.
- Feature importance is descriptive for the fitted Random Forest; it is not proof of causal relevance or generalisation.
- The attack-subtype labels are heuristic assignments based on selected feature values, not independently verified ground-truth attack categories.
- Validate assumptions and dataset provenance before using these outputs in a research claim.

## Technology

**Python** · **Pandas** · **NumPy** · **Matplotlib** · **Seaborn** · **Scikit-learn**

## Responsible use

This is a defensive academic research exercise. Use datasets according to their terms, avoid visiting malicious URLs, and do not treat a feature-based classification as definitive proof that a website is malicious.


## Related phishing-detection work

These repositories document related parts of the phishing and malicious-URL research work. They are separate academic experiments, not a claim of one shared production pipeline or identical datasets.

- [Phishing Dataset Preparation & Validation — Experiment 02](https://github.com/Smit2005chavan/mlcs-experiment-2)
- [Phishing URL Feature Engineering & Analysis — Experiment 04](https://github.com/Smit2005chavan/mlcs-experiment-4)
- [Phishing Detection Model Benchmark — Experiment 05](https://github.com/Smit2005chavan/mlcs-experiment-5)
- [Malicious URL Detection Pipeline — Experiment 07](https://github.com/Smit2005chavan/mlcs-experiment-7)
- [Phishing Website Detection — ML System Design](https://github.com/Smit2005chavan/phishing-detection-ml)

---

MLCS academic experiment by [Smit Chavan](https://github.com/Smit2005chavan).
