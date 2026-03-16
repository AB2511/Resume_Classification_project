# Resume Classification Project

## Overview
This project classifies resumes into different profiles (e.g., React, SQL Developer, Peoplesoft, Workday) using NLP and machine learning. It includes data preprocessing, feature extraction, model training, and a web app interface for prediction.

## Repository Structure
- `app.py` / `Resume_app1.py`: main application scripts for running the resume classification service.
- `Model_Building_Final.ipynb`: model training and evaluation notebook.
- `1. Text Extraction from Resume.ipynb`: resume text extraction pipeline.
- `2. EDA Resume Classification.ipynb`: exploratory data analysis.
- `Datasets/`: dataset folder containing `Resumes/`, `Org_Resumes/`, and test resumes.
- `ModelRFC.joblib`: trained Random Forest classifier.
- `VECTOR.joblib`: saved vectorizer used for text features.
- `skills.csv`: skills data utilized in preprocessing.
- `requirement.txt` / `Requirement1.txt`: dependency lists (use one or merge if needed).
- `Resume_Project_Setup_Steps.txt`: setup instruction notes.

## Setup
1. Clone or download repository.
2. Create and activate Python virtual environment.

```bash
python -m venv venv
venv\Scripts\activate
```

3. Install requirements.

```bash
pip install -r requirement.txt
```

4. Verify required files are present: model files (`ModelRFC.joblib`, `VECTOR.joblib`), `Datasets`, and notebooks.

## Usage
### Run web app

```bash
python app.py
# or
python Resume_app1.py
```

Open the local server URL in a browser (as printed by the app).

### Use model directly
1. Load saved model and vectorizer in Python.
2. Preprocess resume text and call `model.predict(vectorizer.transform([text]))`.

## Notes
- If training from scratch, follow `Model_Building_Final.ipynb` steps.
- Ensure dataset paths in scripts match your local folder structure.
- If using non-Windows OS, adjust activation commands accordingly.

## Contact
For updates or enhancements, modify notebooks and retrain models, then save new `.joblib` files.
