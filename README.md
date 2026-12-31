# Water Quality Classification

A machine learning project predicting water potability from water-quality measurements. The project compares Decision Tree, K-Nearest Neighbors (KNN), and Multi-Layer Perceptron (MLP) classifiers using Python and scikit-learn.

## Project overview

The Kaggle dataset contains 3,276 records with nine water-quality features and a binary `Potability` target (`0` = not potable, `1` = potable). Features include pH, hardness, solids, chloramines, sulfate, conductivity, organic carbon, trihalomethanes, and turbidity.

The workflow includes data exploration, checking missing values and duplicates, preprocessing, model training, and comparison using accuracy, precision, recall, and F1-score.

## Files

- `notebooks/water_quality_classification.ipynb` — documented Python notebook, including code and step-by-step explanations.
- [`presentation/Water_Quality_Presentation.pdf`](presentation/Water_Quality_Presentation.pdf) — original 13-slide presentation, available to preview directly on GitHub.
- `requirements.txt` — Python dependencies.
- `.gitignore` — excludes temporary and generated files.

## Models and results

The original presentation reports approximately the following results:

| Model | Accuracy | Precision | Recall | F1-score |
| --- | ---: | ---: | ---: | ---: |
| Decision Tree | 65.5% | 75.7% | 65.5% | 56.0% |
| KNN | 67.0% | 71.0% | 67.0% | 62.3% |
| Neural Network (MLP) | 64.0% | 62.9% | 64.3% | 62.6% |

*These figures reflect the submitted presentation, not a fresh execution of the cleaned notebook. Re-running the pipeline may yield different metrics.*

## How to run

1. Clone the repository.
2. Install the dependencies: `pip install -r requirements.txt`.
3. Open `notebooks/water_quality_classification.ipynb` in Jupyter Notebook or Google Colab.
4. Run the notebook cells in order. Internet access is required to download the dataset using KaggleHub.

Dataset source: [Kaggle — Water Quality Classification](https://www.kaggle.com/datasets/drsaeedmohsen/water-quality-wqc).

## Notes

For rigorous modeling, missing-value imputation and feature scaling should be fitted on training data only to avoid leakage into test data. Model quality is limited by dataset signal, and model predictions are not a substitute for laboratory water-safety testing.
