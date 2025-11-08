# AIPI510 Week 12 Simple ML Pipeline
This simple ML pipeline is a notebook that:
1) uses the "wines" dataset from sklearn
2) builds 2 ML pipeline using a logistic regression classifer and a random forest classifier
3) train and predict, and display metrics

## Initial Setup

### Prerequisites
Python 3.13+
Git

### Clone the repo
```shell
git clone https://github.com/hw391/aipi510-wk12
cd aipi510-wk12
```

### Setup python
```shell
python3 -m venv .venv
source .venv/bin/activate   # macOS/Linux
.\.venv\Scripts\Activate.ps1  # Windows PowerShell
```

### Install dependencies
```
pip install -r requirements.txt
```
### Execution
load src/wine.ipynb into Jupyter and run

### Results
Accuracy of logistic regression is 98% (with slight weakness for class 0 at f1=97%)
Accuracy of random forest classifier is 100%

Random forest is superior for this simple dataset