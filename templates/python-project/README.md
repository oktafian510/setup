# Python Project Template

Template untuk Python project dengan best practices.

## Structure

```text
project-name/
├── src/                    # Source code
│   └── __init__.py
├── tests/                  # Unit tests
│   └── __init__.py
├── docs/                   # Documentation
├── data/                   # Data files
├── notebooks/              # Jupyter notebooks
├── requirements.txt        # Dependencies
├── setup.py               # Package setup
├── .gitignore
└── README.md
```

## Quick Start

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/

# Run code
python src/main.py
```
