# Predicting Disaster: Five Models for Wildfire Classification in Algeria

## Project Overview

This project investigates the machine learning classification problem of predicting wildfire occurrences using the **Algerian Forest Fires dataset** from the UCI Machine Learning Repository.

The goal is to classify whether a wildfire occurs based on meteorological observations and Fire Weather Index (FWI) variables. Five classification models were implemented and compared in terms of:

- predictive performance  
- model interpretability  
- model flexibility vs. rigidity  
- feature importance and decision boundaries  

This project was completed collaboratively by **Maddi Gao**, **Khloud Zamzami**, and **Ian Flynn**.

The following models were implemented:

- Logistic Regression (**LR**)  
- Logistic Regression with Principal Components (**PCLR**)  
- Linear Discriminant Analysis (**LDA**)  
- Quadratic Discriminant Analysis (**QDA**)  
- Decision Tree with Cost-Complexity Pruning (**DTR**)

Model performance was evaluated using classification metrics including **accuracy, precision, recall, F1 score, and AUC**, with particular emphasis placed on **recall** to minimize missed wildfire events.

---

## Environment Setup

To ensure reproducibility, install the required dependencies using the provided `requirements.txt` file.

### Clone the repository

```bash
git clone https://github.com/yourusername/forest-fires.git
cd forest-fires
```

### Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**Mac / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## Repository Structure

```text
forest-fires/
│
├── Project_STAT587.ipynb        # Main analysis notebook
├── requirements.txt         # Python package dependencies
└── README.md                # Project documentation
```

---

## Reproducibility

To ensure consistent results across runs, a global random seed of **`42`** is used throughout the entire modeling pipeline.

This seed is applied to:

- `sklearn.model_selection.train_test_split`
- `sklearn.model_selection.StratifiedKFold`
- model initializations such as  
  `DecisionTreeClassifier(random_state=42)`
- `numpy.random.seed`

Using a fixed random seed ensures that **data splits, cross-validation folds, and stochastic model components produce identical results across environments**.

---

## Dataset

The dataset used in this project is the **Algerian Forest Fires dataset**, which contains meteorological and Fire Weather Index (FWI) measurements used to predict wildfire occurrences in two regions of Algeria.

The dataset includes variables such as:

- temperature  
- relative humidity  
- wind speed  
- rainfall  
- Fine Fuel Moisture Code (FFMC)  
- Duff Moisture Code (DMC)  
- Drought Code (DC)  
- Initial Spread Index (ISI)  
- Buildup Index (BUI)  
- Fire Weather Index (FWI)

---

## License

This repository is intended for **educational and research purposes**.
