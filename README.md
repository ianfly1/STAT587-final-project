# Predicting Disaster: Five Models for Wildfire Classification in Algeria

This is a group project where Maddi Gao, Khloud Zamzami, and myself worked on the common machine learning classification problem of Algerian Forest Fires from the UC Irvine Machine Learning Repository. Throughout this project we implemented 5 different models (LR, PCLR, LDA, QDA, and DTR) to compare models based on feature importance, interpretability, rigidity/flexibility, and predictive capabiltiy.

## Environment Setup
To ensure exact reproducibility, please use the provided `requirements.txt` file to set up your environment.

**Using Pip:**
\`\`\`bash
git clone https://github.com/yourusername/forest-fires.git
cd forest-fires
python -m venv venv
source venv/bin/activate  # On Windows use \`venv\\Scripts\\activate\`
pip install -r requirements.txt
\`\`\`

## Folder Structure
\`\`\`text
├── placeholder.ipynb        
├── requirements.txt  
└── README.md
\`\`\`

## 

## Reproducibility & Random Seed
To guarantee identical model results and data splits, a global random seed of **`42`** has been enforced across the entire pipeline. 
This seed is applied to:
* `sklearn.model_selection.train_test_split`
* `sklearn.model_selection.StratifiedKFold`
* All model initializations (e.g., `DecisionTreeClassifier(random_state=42)`)
* `numpy.random.seed`
