# Email Spam Classifier (Flask deployment)

A small Flask web app that serves a trained spam classifier. Paste an email into the form and the app tells you whether it is spam.

## How it works

1. `models/cv.pkl` is a scikit-learn `CountVectorizer` that turns the email text into word counts.
2. `models/clf.pkl` is a `MultinomialNB` (naive Bayes) classifier trained on those counts.
3. `app.py` loads both at startup. The `/predict` route vectorizes the submitted text and returns the prediction (`1` = spam, `0` = not spam) to `templates/index.html`.

## Run it

```bash
pip install flask scikit-learn
python app.py
```

Open <http://localhost:8080>.

`requirements.txt` is a full environment export (Jupyter, PyTorch and more). The app itself only needs Flask and scikit-learn.

## Files

| File | Purpose |
|---|---|
| `app.py` | Flask app with `/` (form) and `/predict` (POST) routes |
| `models/cv.pkl` | Fitted `CountVectorizer` |
| `models/clf.pkl` | Fitted `MultinomialNB` classifier |
| `templates/index.html` | Input form and result display |

Only load `.pkl` files you trust: unpickling can run arbitrary code.

## License

MIT. See [LICENSE](LICENSE).
