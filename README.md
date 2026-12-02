# Chronic Kidney Disease Classification

Compared three machine learning models for classifying chronic kidney disease (CKD)
using 400 patient records and 24 clinical variables. The notebook covers data
cleaning, exploratory analysis, model evaluation, and a prediction prototype.

## Results

Trained each model on 320 records and evaluated it on the same stratified
80-record test set using the full feature set.

| Model | Correct predictions | Test accuracy |
|---|---:|---:|
| Logistic regression | 80/80 | 100% |
| Random forest | 79/80 | 98.75% |
| Decision tree | 78/80 | 97.5% |

Hemoglobin and urine specific gravity ranked highest in the random forest's
feature importance analysis.

## Prototype and limitations

The notebook includes a separate prototype that accepts seven patient measurements
and fills the remaining inputs with defaults. Its accuracy was not evaluated
separately. The results above come from one train/test split, and missing-value
medians were calculated before the split.

## Run the notebook

1. Place `kidney_disease.csv` in the same folder as `Kidney_Disease_Prediction.ipynb`.
2. Install the dependencies with `python -m pip install pandas numpy matplotlib seaborn plotly scikit-learn ipykernel`.
3. Open the notebook in VS Code, select the Python kernel where you installed the dependencies, and choose **Run All**.