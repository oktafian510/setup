# Data Analysis Template

Template untuk data analysis project dengan Jupyter Notebook.

## Structure

```text
analysis-project/
├── data/
│   ├── raw/               # Original data
│   ├── processed/         # Cleaned data
│   └── external/          # External datasets
├── notebooks/
│   ├── 01-exploration.ipynb
│   ├── 02-cleaning.ipynb
│   ├── 03-analysis.ipynb
│   └── 04-visualization.ipynb
├── src/
│   ├── data_processing.py
│   ├── visualization.py
│   └── utils.py
├── reports/
│   ├── figures/
│   └── report.md
├── requirements.txt
└── README.md
```

## Tools Included

- Pandas - Data manipulation
- NumPy - Numerical computing
- Matplotlib/Seaborn - Visualization
- Scikit-learn - Machine learning
- Jupyter - Interactive notebooks

## Quick Start

```bash
# Setup environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter notebook
```
