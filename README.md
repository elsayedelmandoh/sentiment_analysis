# sentiment_analysis

Sentiment classification of short social-media text into negative, neutral or positive. Built as a Nile University NLP course project, then extended to compare a classical pipeline against a deep learning model on the same data.

## What it does

A sentence goes in, one of three classes comes out. Two approaches are trained and evaluated on the same splits:

- TF-IDF vectorisation followed by Multinomial Naive Bayes, with hyperparameters chosen by RandomizedSearchCV.
- An LSTM in TensorFlow/Keras: Embedding, Bidirectional, Dropout, three Dense layers, trained for 20 epochs with Adam and categorical cross-entropy.

Results as reported in `info/Documentation.pdf`, on the validation and test splits:

| Model | Validation | Test |
| --- | --- | --- |
| TF-IDF + Multinomial Naive Bayes | 94% | 91% |
| LSTM | 92% | 93% |

The confusion matrices and classification reports behind those numbers are in `results/`, for each model on each split.

## Data

`datasets/sentimentdataset.csv` is the Kaggle Social Media Sentiments Analysis dataset: text labelled with 9 emotions, which the notebooks map onto three classes (negative, neutral, positive). `datasets/sentimentdataset_balanced.csv` is the same data after the class balancing step. Preprocessing is NLTK: stopwords, tokenising, stemming and lemmatising.

## Run the app

The app serves the Naive Bayes pipeline in Streamlit.

```bash
cd V2/app
python -m streamlit run app.py
```

It loads `V2/models/pipeline_tfidf_nb_30_may_2023.pkl` by a relative path, so run it from inside `V2/app`. It needs streamlit, joblib, nltk, pandas, scikit-learn, seaborn and matplotlib; the repo has no requirements file. Screenshots of each screen are in `V2/app/`.

## Notebooks

- `notebook.ipynb` — the full study: preprocessing, the Naive Bayes pipeline, the LSTM, and the evaluation of both.
- `V1/main.ipynb` — the first version, Naive Bayes only.
- `V2/main.ipynb` — the final version, Naive Bayes only, and the notebook that produced the shipped model.

## What each folder holds

| Path | What it is |
| --- | --- |
| `proposal.pdf` | The project proposal |
| `Nile_University/` | Course deliverables: two-page summary, A0 poster, presentation, group photo deck, video notes; `alternate-versions/` holds the second copy of the two-page summary and of the A0 poster |
| `V1/` | First version: `main.ipynb`, `app/`, `data/`, `models/pipeline_tfidf_nb_24_may_2023.pkl` |
| `V2/` | Final version: `main.ipynb`, `main.html` export, `app/`, `data/`, `models/pipeline_tfidf_nb_30_may_2023.pkl` |
| `models/` | The trained LSTM (`model_lstm.h5`) and an earlier Naive Bayes pipeline (`pipeline_tfidf_nb.pkl`) |
| `datasets/` | The CSV data and its balanced version |
| `results/` | Confusion matrices and classification reports for both models on validation and test, plus class-balance plots |
| `info/` | Written documentation (`Documentation.docx`, `Documentation.pdf`) and the assignment brief (`sentiment-analysis.pdf`) |
| `notebook.ipynb` | The full machine learning and deep learning notebook |

The READMEs inside `V1/` and `V2/` quote the accuracy each version reported at the time (95% and 93%, Naive Bayes only); the table above is the documented result for both models.

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
