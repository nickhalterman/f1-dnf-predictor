# Formula 1 DNF Predictor Documentation

**C964 - Computer Science Capstone**

**Western Governors University (WGU)**

Nicholas Halterman

# Part A - Letter of Transmittal

**October 23, 2025**

Formula 1 Race Strategy Team

Fédération Internationale de l’Automobile (FIA)

Place de la Concorde

75008 Paris, France

Dear Race Strategy Team,

Formula 1 is the pinnacle of motorsport, a blend of engineering excellence, data precision, and strategic mastery. Yet, despite the technological sophistication of modern teams, one area remains notoriously unpredictable which is the driver recording a *Did Not Finish (DNF)* in a race. Mechanical failures, collisions, and environmental factors can abruptly alter the outcome of a Grand Prix, costing teams valuable championship points and millions in resources.

To address this, I developed the Formula 1 DNF Predictor, a machine learning application that estimates the probability a driver will fail to finish a race. The model analyzes historical Formula 1 race data, including factors such as the circuit, constructor, grid position, season, to deliver pre-race reliability insights that help teams make better strategic and risk management decisions.

This project will deliver a Jupyter-based analytical tool capable of generating DNF probability predictions using historical Formula 1 datasets. It incorporates a trained Logistic Regression model, data visualizations, and a user-friendly interface for testing predictions from the trained model. The anticipated cost to develop and maintain this system is approximately $24,500 over six months, covering development time, cloud compute resources, and dataset storage.

The benefits to the organization are substantial. Strategists and engineers will gain access to a predictive tool that highlights potential risk scenarios before they happen. A more data-driven reliability analysis reduces unexpected retirements, optimizes component allocation, and improves the team’s overall competitive standing. Furthermore, the project is ethically sound, utilizing open-source, publicly available racing datasets with no personal or proprietary data.

Thank you for your consideration of this proposal. I am confident the Formula 1 DNF Predictor will become a valuable addition to your strategic toolkit, combining machine learning with motorsport expertise to improve decision-making and reduce uncertainty.

Sincerely,

Nicholas Halterman

# Part B - Project Proposal Plan

### Project Summary

The Formula 1 Race Strategy Team currently faces a significant challenge which is predicting whether a driver will complete or fail to finish a race. DNFs can arise from mechanical issues, driver errors, or environmental conditions, often resulting in unpredictable outcomes. These incidents directly affect constructor standings and financial performance.

The proposed solution is the Formula 1 DNF Predictor, a supervised machine learning application that analyzes historical Formula 1 race data to forecast the likelihood of DNFs. The project’s deliverables include a trained predictive model, four visualizations (race entries per season, correlation heatmap, confusion matrix, ROC curve), and a user guide for implementation. This predictive capability will provide insights for the strategy teams to quantify risk and prepare contingency plans before each race weekend.

By integrating this tool into pre-race strategy briefings, the organization can make more informed decisions regarding driver set up, tire strategy, and mechanical reliability, which will contribute to better race outcomes and reduced retirements.

### Data Summary

The data for this project originates from the “F1 DNF Classification” dataset hosted on Kaggle, which includes race-by-race results spanning multiple seasons. The dataset provides information such as driver names, constructors, grid positions, circuits, and finishing status (1 = Finished, 0 = DNF in the raw data; the target is flipped in code so that DNF = 1, the positive class the model is built to detect).

Data was cleaned and preprocessed in Python using pandas and scikit-learn. Columns only known after a race (such as laps completed, points, finishing position and fastest lap) were removed to prevent data leakage, along with ID columns. Missing values were imputed (median for numeric features, most frequent value for categorical features), numeric features were scaled, and categorical features were one-hot encoded.

The dataset meets all ethical and legal standards. No personal or proprietary data is used. All data is public and intended for research and educational purposes.

### Implementation

The Waterfall Method will be used, given the project’s clearly defined requirements and linear workflow. The project will proceed through five structured phases:

1. **Requirements Analysis:** Identify relevant race metrics and confirm data scope.
2. **Design:** Develop preprocessing pipelines and define model evaluation metrics (accuracy, F1-score, ROC)
3. **Implementation:** Train Logistic Regression model using scikit-learn.
4. **Verification:** Test the model on unseen data to validate performance.
5. **Maintenance:** Update datasets annually and retrain models as new race data become available.

The model will be developed in Jupyter Notebook, and results will be exported using joblib for model persistence.

### Timeline

| Milestone | Dependencies | Resources | Start-End | Duration |
| --- | --- | --- | --- | --- |
| Requirements Gathering | None | Developer | Nov 1 - Nov 7 | 1 week |
| Data Cleaning & EDA | Dataset | Developer | Nov 8 - Nov 21 | 2 weeks |
| Model Training | Preprocessed Data | Developer | Nov 22 - Dec 15 | 3 weeks |
| Model Evaluation | Trained Model | Developer | Dec 16 - Dec 23 | 1 week |
| Visualization & UI | Model Output | Developer | Jan 2 - Jan 16 | 2 weeks |
| Documentation & Testing | Complete Model | Developer  | Jan 17 - Jan 23 | 1 week |
| Deployment & Handoff | Final Build | Developer | Jan 24 - Feb 6 | 2 weeks |

### Evaluation Plan

Verification will occur at each stage:

- **Data Verification:** Confirm no missing or mislabled data records.
- **Code Verification:** Peer review for reproducibility and logic accuracy.
- **Model Verification:** Test accuracy, precision, recall, F1-score, and ROC on test data.
- **User Validation:** Ensure the Jupyter interface runs correctly and predictions match expected logic.

Final validation will rely on achieving at least 75% accuracy and an F1-score above 0.8, ensuring balance performance between predicting DNFs and finishes.

### Resources and Costs

| Resource | Description | Cost |
| --- | --- | --- |
| Developer Labor | ~240 hours @ $100/hour | $24,000 |
| Development Environment | Jupyter Notebook, Python, Pandas, Scikit-learn | $0 |
| Cloud Compute | Model training on cloud GPU instances | $300 |
| Dataset | Kaggle “F1 DNF Classification” dataset | $0 |
| Maintenance | Yearly retraining and updates | $200/year |

**Total Initial Cost: $24,500**

# Part C - Application

The Formula 1 DNF Predictor application consists of a trained machine learning model, a Jupyter Notebook interface, and visualizations to analyze performance. The model was developed in Python using pandas, numpy, and scikit-learn, and then stored using joblib for later use.

**Submitted files include:**

- f1_dnf_predictor.ipynb - Full notebook with EDA, training, and testing
- src/model.joblib - Saved Logistic Regression model (created when the notebook is run)
- visuals/ - Correlation heatmap, confusion matrix and ROC curve images (the race-entries-per-season chart is shown in the notebook)
- README - Setup and usage instructions
- requirements.txt - Dependency list

The model accepts driver and race data as input and outputs a binary classification (0 = Finish, 1 = DNF) along with a probability score.

# Part D - Post Implementation Report

### Solution Summary

Before this project, no predictive tool existed to help the Formula 1 Race Strategy Team anticipate DNFs, based on data-driven analysis. The developed application solves this problem by providing a model that analyzes historical race data to forecast DNF likelihood for each driver. The tool helps strategist evaluate reliability risk and make decisions prior to race day.

### Data Summary

The dataset used came from Kaggle’s “F1 DNF Classification”, which includes historical race results and additional data. After importing the dataset into Python, leakage and ID columns were dropped, missing values were imputed, and categorical variables were one-hot encoded. No rows were removed.

The data was then split into training (80%) and testing (20%) subsets, stratified so both keep the same DNF/finish mix (about 71% DNF). It was stored in CSV format and access locally from the Jupyter environment for reproducibility.

### Machine Learning

The application used a **Logistic Regression classifier**, chosen for its simplicity, interpretability, and effectiveness in binary classification problems such as predicting whether a driver will finish or record a DNF.

The Logistic Regression model achieved an accuracy of 76.5%, an F1-score of 0.823 for the DNF class, and an ROC-AUC of 0.849.

The model was trained using key features such as driver, constructor, circuit, starting grid position, and race year. The Logistic Regression model was used to capture relationships between these variables and the likelihood of a DNF. Examining feature importance (the model's learned weights) is a possible next step to show which factors most influence the likelihood of a DNF.

### Validation

The Formula 1 DNF Predictor was a supervised-machine-learning project designed to classify race outcomes either as a Finish (0) or Did Not Finish (1).

Validation of the model performance was completed using a combination of metrics and visual evaluation.

**Validation Method:**

The training data was used to fit the Logistic Regression Classifier, while the held-out testing data was reserved exclusively for validation. This ensured that evaluation results reflected the model’s ability to generalize to unseen races.

**Performance Metrics:**

Standard classification metrics were computed with scikit-learn’s built-in evaluation features. 

- **Accuracy:**  Proportion of total predictions correctly classified.
- **Precision:** Percentage of positive DNF predictions that were correct.
- **Recall:** Percentage of actual DNFs that were correctly identified.
- **F-1 Score:** Harmonic mean of precision and recall, balancing both types of error.
- **ROC:** Area under the Receiver Operating Characteristic curve, measuring discrimination between Finish and DNF.

**Results:**

The final Logistic Regression model achieved an accuracy of 0.765, a DNF F1-score of 0.823, and an ROC-AUC of 0.849 on the test data. It caught 76.8% of actual DNFs (recall) and was right 88.6% of the time when it predicted a DNF (precision). The confusion matrix shows 1,530 of 2,000 test races classified correctly, with 140 finishers wrongly flagged as DNF and 330 DNFs missed.

**Interpretation**

Because about 71% of races in the dataset are DNFs, a model that always guesses "DNF" would already score about 71% accuracy. The model beats that baseline by 5.5 points and, unlike the baseline, also identifies about 76% of finishers. The ROC-AUC near 0.85 means that for a random DNF and a random finish, the model gives the DNF the higher DNF probability about 85% of the time.

**Post-capstone update: time-based evaluation**

A random split lets the model learn from races that happened after the races it is tested on. A follow-up test trained on earlier races and tested on races from 2015 onward, where only 47% of races are DNFs:

| Train on | Test on | Lazy baseline | Accuracy | DNF recall |
| --- | --- | --- | --- | --- |
| 1950–2014 | 2015+ | 53% (always finish) | 65.4% | 53.8% |
| 2000–2014 | 2015+ | 53% (always finish) | 70.4% | 67.2% |

Training only on the modern era, with about a quarter of the data, performed best. Older eras had different failure patterns (distribution shift), so relevant data beat more data. The dataset also lacks weather and car reliability data, which limits how well any model can predict DNFs.

### Visualizations

Several visualizations were created to better understand both the dataset and the model’s predictive performance.

A bar chart of race entries per season showed that coverage is heavier from the 1970s onward than in the 1950s and 1960s. A correlation heatmap of the numeric features showed weak correlations between them, so no two numeric predictors were heavily redundant.

For model evaluation, a confusion matrix was generated to visualize the number of correctly and incorrectly classified race outcomes. The matrix showed that most predictions fell along the diagonal, indicating strong agreement between predicted and actual outcomes. Finally, a ROC curve was plotted to visualize the trade-off between true positive and false positive rates. The area under the curve of 0.849 shows the model separates finishers from non-finishers well across decision thresholds.

### User Guide

The Formula 1 DNF Predictor can be executed locally through Jupyter Notebook or accessed via the project’s GitHub repository. The following steps describe how to install dependencies, run the notebook, and test model predictions.

1. Clone the repository
    
    Open a terminal or command prompt and run the following:
    
    ```bash
    git clone https://github.com/nickhalterman/f1-dnf-predictor.git
    cd f1-dnf-predictor
    ```
    
2. Set up a Virtual Environment
    
    Create and activate a Python virtual environment:
    
    **Windows**
    
    ```bash
    python -m venv venv
    venv\Scripts\activate
    ```
    
    **macOS/Linux**
    
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    
3. Install Dependencies
    
    Install all required packages (Jupyter is included):
    
    ```bash
    pip install -r requirements.txt
    ```
    
4. Launch Jupyter Notebook
    
    Start Jupyter from the terminal:
    
    ```bash
    jupyter notebook
    ```
    
    Open the file **f1_dnf_predictor.ipynb** from the project directory.
    
5. Run the Notebook
    1. Execute all cells sequentially from top to bottom.
    2. The notebook will
        - Automatically load and preprocess the dataset
        - Train the Logistic Regression model
        - Evaluate the model’s accuracy, precision, recall, F1-score, and ROC
        - Save the trained model to src/model.joblib for later use
    
    After training completes, you’ll see printed metrics and visualizations that summarize the model’s performance.
    
6. Test a prediction
    1. Scroll to the “Using the Interactive DNF Predictor” cell.
    2. Run the cell to create the slider (the model and test data must already be loaded by running the earlier cells).
    3. Use the slider or enter an index value to select a sample from the test dataset.
    4. The notebook will display
        1. The driver’s race record (from the selected test sample)
        2. The model’s predicted outcome (Finish or DNF)
        3. The probability of each outcome
    
    This allows users to explore how the model responds to different race conditions and better understand what factors may influence a driver’s likelihood of finishing a race.
    

### References

- Pranay13257. (2022). *F1 DNF Classification* [Dataset]. Kaggle. https://www.kaggle.com/datasets/pranay13257/f1-dnf-classification
