# Dream Journal | Sentiment Analysis API

**Python · FastAPI · NLP**

A small API experiment for exploring text sentiment, with separate request models, analyzer utilities and tests.

## Explore the source

- [`src/main.py`](src/main.py)
- [`src/models/dream.py`](src/models/dream.py)
- [`src/services/analyzer.py`](src/services/analyzer.py)
- [`src/tests/test_main.py`](src/tests/test_main.py)
- [`requirements.txt`](requirements.txt)

## Local development

```bash
python -m venv .venv
# Activate the virtual environment
pip install -r requirements.txt
uvicorn src.main:app --reload
```

Open http://127.0.0.1:8000/docs to explore POST /analyze-dream. Use fictional text; predictions are not clinical or psychological assessments.

[Back to engineering portfolio](https://github.com/regvedpande)
