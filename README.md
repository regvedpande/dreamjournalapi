![Dream Journal — SENTIMENT ANALYSIS API](docs/portfolio/cover.svg)

# Dream Journal | Sentiment Analysis API

`Python` &nbsp; `FastAPI` &nbsp; `NLP`

A small API experiment for exploring text sentiment, with separate request models, analyzer utilities and tests.

[Explore the source](#explore-the-source) · [Local development](#local-development) · [Portfolio](https://github.com/regvedpande)

---

## At a glance

| AI experiment | What to explore |
| :--- | :--- |
| **FastAPI endpoint** | Analyzer service |
| **Tests** | See the implementation and project-specific notes below. |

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

---

<sub>Regved Pande · [Engineering portfolio](https://github.com/regvedpande)</sub>
