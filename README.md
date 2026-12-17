# Amazon Product Review Sentiment Analysis — Week 3

## Project overview
This project trains a machine-learning classifier to label Amazon product reviews as **positive** or **negative**. It uses Pandas/NumPy for data handling and Scikit-learn for TF-IDF feature extraction, Logistic Regression, and evaluation.

## Files
- `Week3_Amazon_Product_Review_Sentiment_Analysis.ipynb` — complete Google Colab notebook.
- `README.md` — project documentation.
- `requirements.txt` — Python dependencies.

## Dataset
Upload a CSV file containing:
- A review-text column such as `Text`, `Review`, or `review`.
- A rating column such as `Score` or `Rating`, OR an existing sentiment/label column.

For numeric star ratings, the notebook maps 1–2 to negative, 4–5 to positive, and excludes 3-star neutral reviews. A common compatible dataset is the Amazon Fine Food Reviews dataset (`Reviews.csv`, with `Text` and `Score` columns). Use a dataset you are permitted to access and redistribute; do not commit private or restricted data to GitHub.

## Run in Google Colab
1. Upload the `.ipynb` file to Google Drive or open it in Google Colab.
2. Run cells from top to bottom.
3. When prompted, upload your reviews CSV.
4. If automatic column detection is incorrect, set `TEXT_COLUMN` and `LABEL_COLUMN` in the notebook.
5. Review the evaluation metrics and confusion matrix.
6. Record the actual scores produced by your run in the conclusion.
7. Download the saved model and metrics if you want to keep them.

## Method
1. Load and inspect review data.
2. Clean review text.
3. Convert star ratings to binary labels (neutral ratings excluded).
4. Split into training and testing sets with stratification.
5. Fit a TF-IDF + Logistic Regression pipeline on training data.
6. Evaluate on held-out test data using accuracy, precision, recall, F1-score, classification report, and confusion matrix.
7. Compare with a majority-class baseline.
8. Predict sentiment for new review examples.

## Evaluation
The notebook computes all scores from the dataset you upload. **Do not write assumed scores in the README or LinkedIn post.** Report only the values from your own executed notebook. Accuracy can be misleading when classes are imbalanced, so include F1-score and the confusion matrix.

## Limitations
- Star ratings are imperfect proxies for sentiment.
- Removing 3-star reviews creates a binary task but excludes neutral examples.
- Results may vary across product categories and datasets.
- TF-IDF + Logistic Regression is a strong baseline, not a guarantee of production-level performance.

## Possible future improvements
- Tune TF-IDF and Logistic Regression hyperparameters using cross-validation.
- Compare Linear SVM and Naive Bayes.
- Evaluate separately across product categories.
- Test on recent reviews to check performance drift.
- Explore a transformer model as an extension.

## GitHub submission checklist
- [ ] Upload the notebook and README.
- [ ] Add `requirements.txt`.
- [ ] Add a `.gitignore` for temporary files and large datasets.
- [ ] Do not upload secrets, personal information, or datasets you are not allowed to share.
- [ ] Confirm the notebook opens on GitHub.
- [ ] Add your repository URL to the training dashboard.

## LinkedIn submission checklist
- [ ] Run the notebook and use your real evaluation metrics.
- [ ] Briefly explain the dataset, TF-IDF, and Logistic Regression.
- [ ] Mention accuracy and F1-score.
- [ ] Add a screenshot of your confusion matrix or results.
- [ ] Link your GitHub repository.
- [ ] Submit the LinkedIn post URL on the dashboard.
