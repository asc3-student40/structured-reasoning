# Messy Project

A small application now organized with a conventional Python `src/` layout.

## Layout

```
messy_project/
├── README.md
├── src/
│   └── messy_project/
│       ├── __init__.py
│       ├── main.py
│       ├── helpers.py
│       └── old_utils.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_main.py
│   └── test_helpers.py
├── config/
│   └── app.yaml            # application configuration
├── data/
│   ├── sample.json
│   └── data_loader.yaml    # data loader settings (distinct from the app config)
├── scripts/
│   ├── deploy.sh
│   ├── deploy_helpers.py   # deployment helpers (distinct from the module helpers)
│   └── run_tests.sh
└── requirements.txt
```

## Running

```bash
uv venv --seed --python=3.13
.\.venv\Scripts\activate
pip install -r requirements.txt
PYTHONPATH=src python -m messy_project.main
pytest
```
