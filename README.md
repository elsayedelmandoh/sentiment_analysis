# sentiment_analysis

Text sentiment classification, with the course material it came from and a Streamlit app in the second version.

## What is here

| Path | What it is |
| --- | --- |
| `proposal.pdf` | The project proposal |
| `Nile_University/` | Course deliverables: `2-Page-Summary-Special.docx`, `Poster A0.pptx`, `presentation.pptx`, `photo_group.pptx`, `video.docx` |
| `V1/` | The first version |
| `V2/` | The second version: `main.html`, `app/`, `data/`, `models/`, and its own `README.md` |

## The model, in V2's own words

Its `V2/README.md` describes the dataset as text labelled with 9 emotions collapsed into 3 classes (negative, neutral, positive), the pipeline as TF-IDF followed by Naive Bayes with hyperparameters chosen by Randomized Search CV, and reports 93% accuracy. The app is run with:

```bash
cd app
python -m streamlit run app.py
```

Those figures are the repository's own reported result; the notebooks in `V1/` and `V2/` are where the training lives.

## Author

Developed by

* Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
