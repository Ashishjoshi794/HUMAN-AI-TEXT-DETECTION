# HUMAN-AI-TEXT-DETECTION

A Natural Language Processing (NLP) and Machine Learning project that classifies a text sample as **AI-generated** or **Human-written**.

> Important: This is a probabilistic classifier. Its output is an estimate, not proof of authorship. Do not use the result alone to accuse or penalize someone.

## Project based on
- Notebook: `HUMAN_AI_TEXT_DETECTION.ipynb`
- GitHub: https://github.com/Ashishjoshi794/HUMAN-AI-TEXT-DETECTION

## Dataset observed in the notebook
The notebook loads a CSV with columns `Text` and `Author`.
- Total rows: 6,069
- AI: 3,069
- Human: 3,000
- Missing values reported: 0
- Duplicate rows reported: 0

The notebook applies text cleaning, tokenization, stop-word filtering and Porter stemming, then converts text into TF-IDF features (`max_features=3000`).

## Notebook model comparison
The saved notebook output reports the following 80/20 train-test split results (`random_state=2`):

| Algorithm | Accuracy | Precision |
|---|---:|---:|
| Extra Trees (ETC) | 99.2586% | 99.8314% |
| Gradient Boosting | 99.0939% | 99.4958% |
| SVC | 99.0939% | 99.8308% |
| Random Forest | 99.0115% | 99.8305% |
| XGBoost | 99.0115% | 99.4950% |
| AdaBoost | 98.7644% | 99.6604% |
| Bagging | 98.3526% | 98.0132% |
| Logistic Regression | 96.8699% | 97.6271% |
| Decision Tree | 96.3756% | 96.9595% |
| Multinomial Naive Bayes | 92.3394% | 91.3540% |
| K-Nearest Neighbors | 91.1038% | 89.1720% |

The notebook's best model by both reported accuracy and precision is Extra Trees Classifier.

## Folder structure

```text
HUMAN-AI-TEXT-DETECTION/
├── HUMAN_AI_TEXT_DETECTION.ipynb
├── data.csv                 # Your original dataset (not included here)
├── requirements.txt
├── README.md
├── app.py
├── model_artifacts/         # Created automatically by app.py
│   ├── text_detector.joblib
│   └── tfidf_vectorizer.joblib
└── Final_Report.pdf
```

## Setup on Windows (PowerShell)

1. Open the project folder in VS Code or PowerShell.
2. Create a virtual environment:

   ```powershell
   python -m venv venv
   ```

3. Activate it:

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

4. Install packages:

   ```powershell
   pip install -r requirements.txt
   ```

5. Put the original CSV file in the same folder as `app.py` and name it `data.csv`.
   The app also accepts `cleaned_data.csv`. Expected columns:
   - Original data: `Text`, `Author`
   - Cleaned data: `transformed_text`, `target`

6. Start the application:

   ```powershell
   streamlit run app.py
   ```

7. Open the local address shown in the terminal (normally `http://localhost:8501`).

## First run and predictions
On the first run, the app trains the Extra Trees model from the local CSV and saves the model and TF-IDF vectorizer inside `model_artifacts/`. Later runs load these saved files. Enter or paste text and click **Detect text**.

## Label mapping
The notebook uses `LabelEncoder` on the alphabetic labels. With the notebook's labels, the mapping is:
- `0` = AI
- `1` = HUMAN

## Important implementation notes
- The uploaded notebook does not save a trained classifier or TF-IDF vectorizer. Therefore this app trains and saves them the first time it runs.
- The dataset CSV was not part of the uploaded notebook file. You must add your own `data.csv` or `cleaned_data.csv` before launching the app.
- The notebook has a few inconsistent feature-column names (`num_characters` versus `character_count`, and `num_words` versus `word_count`) and its stop-word condition uses `or`; these should be corrected in a future notebook cleanup.
- The app uses a consistent preprocessing pipeline at both training and prediction time to avoid train/predict mismatch.

## Limitations
AI writing styles overlap with human writing. The model may be wrong on short text, edited AI text, new language domains, or writing styles not represented in its training data. The reported notebook accuracy is measured on a random split from the same dataset and is not a guarantee of real-world performance.

## License and dataset
Check the original dataset's license and redistribution conditions before publishing the CSV. This documentation does not grant rights to the dataset.
