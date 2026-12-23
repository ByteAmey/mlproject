# 🎓 Student Performance Prediction

An end-to-end machine learning project that predicts a student's **math score** from their background and their reading and writing scores. It covers exploratory data analysis, model comparison, a modular training pipeline and a Flask web app.

## 📌 Problem Statement

How are exam scores related to gender, race/ethnicity, parental level of education, lunch type and test preparation? Given these details, plus reading and writing scores, can we predict the math score?

## 🧾 Dataset

[Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) from Kaggle: 1,000 rows, 8 columns, no missing values or duplicate rows.

| Column | Type | Description |
|---|---|---|
| `gender` | Categorical | Male or female |
| `race_ethnicity` | Categorical | Group A to Group E |
| `parental_level_of_education` | Categorical | Six levels, from some high school to master's degree |
| `lunch` | Categorical | Standard or free/reduced |
| `test_preparation_course` | Categorical | Completed or none |
| `reading_score` | Numerical | 0 to 100 |
| `writing_score` | Numerical | 0 to 100 |
| `math_score` | Numerical | **Target**, 0 to 100 |

## 🔍 Key Insights from EDA

| Comparison (average scores) | Math | Reading | Writing |
|---|---|---|---|
| Female | 63.6 | 72.6 | 72.5 |
| Male | 68.7 | 65.5 | 63.3 |
| Standard lunch | 70.0 | 71.7 | 70.8 |
| Free/reduced lunch | 58.9 | 64.7 | 63.0 |
| Completed test preparation | 69.7 | 73.9 | 74.4 |
| No test preparation | 64.1 | 66.5 | 64.5 |

- Male students average higher in math, while female students average higher in reading and writing.
- Students with standard lunch and students who completed the preparation course score higher in all three subjects.
- Average scores rise from Group A (lowest) to Group E (highest) in math and reading.

These are associations in this dataset and do not show cause.

## 📊 Model Results

The data was split 80/20 (800 training rows, 200 test rows).

### Notebook comparison

| Model | Test R² |
|---|---|
| Ridge | 0.881 |
| Linear Regression | 0.880 |
| AdaBoost | 0.854 |
| CatBoost | 0.852 |
| Random Forest | 0.849 |
| XGBoost | 0.828 |
| Lasso | 0.825 |
| K-Neighbors | 0.784 |
| Decision Tree | 0.763 |

### Saved model used by the app

The saved model is a **Random Forest Regressor** (256 trees).

| Split | R² | RMSE | MAE |
|---|---|---|---|
| Train | 0.977 | 2.26 | 1.81 |
| Test | 0.854 | 5.97 | 4.58 |

The gap between train and test scores indicates overfitting. The simpler linear models did better on the test set in the notebook.

## 🔄 Workflow

1. **Data ingestion:** read the dataset and split it into train and test sets.
2. **Data transformation:**
   - Numerical features: median imputation and standard scaling.
   - Categorical features: most-frequent imputation, one-hot encoding and scaling.
3. **Model training:** compare regression models and select one by R² score.
4. **Persistence:** save the preprocessor and model as `.pkl` files in `artifacts/`.
5. **Prediction:** a Flask app loads the saved files and predicts from form input.

## 🛠️ Tech Stack

Python, Pandas, NumPy, Scikit-learn, CatBoost, XGBoost, Matplotlib, Seaborn, Flask, dill

## 📁 Project Structure

```
├── .ebextensions/        # AWS Elastic Beanstalk configuration
├── artifacts/            # Data splits, preprocessor and model
├── notebook/             # EDA and model training notebooks
├── src/
│   ├── components/       # Ingestion, transformation, model trainer
│   ├── pipeline/         # Training and prediction pipelines
│   ├── exception.py      # Custom exception handling
│   ├── logger.py         # Logging setup
│   └── utils.py          # Helper functions
├── templates/            # index.html, home.html
├── app.py                # Flask app
├── application.py        # Entry point for Elastic Beanstalk
├── requirements.txt
├── setup.py
└── README.md
```

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
```

The included `.pkl` files were created with **scikit-learn 1.3.2**. Use that version to load them:

```bash
pip install scikit-learn==1.3.2
```

### Train the model

```bash
python -m src.components.data_ingestion
```

### Run the app

```bash
python application.py
```

Open `http://127.0.0.1:5000/predictdata`, fill in the student's details and submit to see the predicted math score.

## 🔮 Future Improvements

- Reduce overfitting and re-evaluate linear models with cross-validation
- Add input validation to the web form
- Deploy the app and add a CI/CD pipeline
- Track experiments with MLflow

## 👤 Author

**Amey**
📧 kambleamey0612@gmail.com

⭐ If you found this project useful, consider giving it a star!
