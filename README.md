# Fake Job Posting Detection

A notebook-based machine learning mini project for identifying potentially fraudulent job postings using NLP and supervised classification. Originally developed as an internship exercise; retained as a learning/academic portfolio project, not a flagship internship project.

## Project status
Model-training notebook completed; no web application or deployment.

## Workflow
- Exploratory data analysis and class imbalance analysis
- Missing-value handling and text cleaning
- TF-IDF feature extraction using unigrams and bigrams
- Stratified 80:20 train/test split
- Logistic Regression, Multinomial Naive Bayes, Random Forest and calibrated Linear SVM
- Evaluation using accuracy, precision, recall, F1 and ROC-AUC

## Dataset
The supplied `fake_job_postings.csv` is identified in the notebook as [Real or Fake Job Posting Prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction). Check the original dataset terms before redistribution.

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `fake_job_posting_detection_no_kaggle.ipynb` and run the cells in order with the CSV in the same directory.

## Limitations
- Fraudulent postings are a minority class; accuracy alone is insufficient.
- Text-based predictions may not generalize to new scams or changing job markets.
- No verified performance figures are reported here; run the notebook to reproduce results.
- Predictions are not proof of fraud.
