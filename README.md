
# Formula 1 DNF Prediction  
Western Governors University – C964 Computer Science Capstone  

This project uses machine learning to predict whether a Formula 1 driver will record a **DNF (Did Not Finish)** in a race.  
By analyzing historical race data, including driver, constructor, circuit, and starting grid information, the model helps identify reliability risks before race day.

## Author

**Nicholas Halterman**  
Western Governors University – B.S. Computer Science  
Capstone Project (C964)

## Project Overview

**Goal:**  
Build and evaluate a supervised machine learning model that classifies race outcomes as **Finish (0)** or **DNF (1)**.

**Dataset:**  
[F1 DNF Classification – Kaggle](https://www.kaggle.com/datasets/pranay13257/f1-dnf-classification)

**Tech Stack:**  
Python, Pandas, Scikit-learn, Matplotlib, Seaborn, Joblib, Jupyter Notebook

**Models Used:**  
Logistic Regression

**Evaluation Metrics:**  
Accuracy, Precision, Recall, F1-Score, ROC-AUC (with a confusion matrix and ROC curve)

## Results

The baseline model uses a random 80/20 split. Because a race team would predict **future** races from **past** ones, the notebook also tests the model on a time-based split (train on earlier races, test on 2015 onward).

| Setup | Train on | Test on | Lazy baseline | Accuracy | DNF recall |
|---|---|---|---|---|---|
| Baseline (random split) | Random 80% | Random 20% | 71% (always DNF) | 76.5% | 76.8% |
| Time-based split | 1950–2014 | 2015+ | 53% (always finish) | 65.4% | 53.8% |
| Modern era only | 2000–2014 | 2015+ | 53% (always finish) | 70.4% | 67.2% |

**Key findings**
- Modern races DNF far less often (47% of 2015+ races vs 71% overall), so accuracy alone is misleading; each result is compared with a "lazy" baseline that always guesses the most common outcome.
- The time-based split is a harder, more honest test. Training only on the modern era, with about a quarter of the data, did best: +17.4 points over the baseline and DNF recall up from 54% to 67%. Older eras had different failure patterns (distribution shift), so relevant data beat more data.

**Limitations and next steps**
- The label is stricter than official F1 rules: `target_finish = 1` only for drivers who finished on the lead lap, so lapped drivers count as DNFs. A future version would relabel from the official race status so only true retirements count.
- The dataset has no weather or car reliability data, which drive many DNFs.
- Driver age could be engineered from date of birth and race date (both are currently treated as text).
- Next, compare tree-based models (random forest, XGBoost) against this logistic regression baseline.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/nickhalterman/f1-dnf-predictor.git
   cd f1-dnf-predictor
   ```

2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate      # macOS/Linux
   venv\Scripts\activate         # Windows
   ```

3. Install dependencies (includes Jupyter):
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

## Running the Notebook

1. Open `f1_dnf_predictor.ipynb`.
2. Run all cells in order.  
   The notebook will:
   - Load and clean the dataset  
   - Train a Logistic Regression model
   - Evaluate its performance  
   - Save the trained model to `src/model.joblib`

## Model Prediction and Interactive Testing

After training and saving the model, you can test predictions interactively inside the notebook.  
The cell labeled **"Interactive DNF prediction with ipywidgets"** allows you to explore results directly from the test dataset.

### How to Use

1. Ensure the model and `X_test` dataset are loaded:
   ```python
   from joblib import load
   model = load("src/model.joblib")
   ```

2. Scroll to the interactive prediction cell and run it.  
   A slider labeled **"Index"** will appear.

3. Use the slider or type a number in the input box to select a record from `X_test`.

4. Each time you change the index, the notebook will display:
   - The selected record index  
   - The model’s prediction (**DNF** or **Finish**)  
   - The probability of each outcome  
   - The feature values for that record

## Project Files

| File | Description |
|------|--------------|
| `f1_dnf_predictor.ipynb` | Main Jupyter Notebook containing all code and analysis |
| `src/model.joblib` | Saved trained model (created when you run the notebook; not stored in the repo)|
| `data/f1_dnf.csv` | Dataset used for training and testing |
| `visuals/` | Saved charts (correlation heatmap, confusion matrix, ROC curve) |
| `documentation/f1_dnf_predictor_documentation.md` | Full capstone write-up (proposal, design, and evaluation) |
| `requirements.txt` | List of dependencies |

## Notes

- Run the entire notebook from top to bottom for consistent results.  
- The dataset file must be located in the `data/` folder.  
- You can adjust model hyperparameters to improve performance.

