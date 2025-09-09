# HyperBayesForest 🌲

## Introduction
**HyperBayesForest** is a comparative study of two hyperparameter optimization techniques — **Bayesian Optimization** and **Hyperopt** — applied to the **RandomForest Classifier**.  
The goal of this project is to explore how different optimization strategies impact model performance, efficiency, and stability.  
We evaluate both approaches on the **Wine dataset** and compare their ability to maximize the **ROC AUC score** through effective hyperparameter tuning.

---

## Project Structure

HyperBayesForest/
│
├── main.py # Entry point to run the full optimization and comparison
├── src/ # Source code directory
│ ├── bayesian_optimizer.py # Implementation of Bayesian Optimization
│ ├── objective_bayes.py # Objective function for Bayesian Optimization
│ ├── objective_hyperopt.py # Objective function for Hyperopt
│ ├── cross_validation.py # Cross-validation utilities
│ ├── plot_learning_curve.py # Visualization of learning curves
│ └── plot_objective_values.py # Visualization of objective function results
└── requirements.txt # List of dependencies


---

## Installation

### Requirements
- Python 3.7+
- NumPy  
- Pandas  
- SciPy  
- Scikit-learn  
- Hyperopt  
- Matplotlib  

### Setup
Clone the repository and install dependencies:

```bash
git clone https://github.com/<your-username>/HyperBayesForest.git
cd HyperBayesForest
pip install -r requirements.txt
```

Usage
Run the optimization and comparison:
python main.py
The script will:
Perform RandomForest hyperparameter tuning using both Bayesian Optimization and Hyperopt.
Display the best hyperparameters discovered by each method.
Generate evaluation plots for performance comparison.
Output
The project produces:
Best Parameters: Optimal hyperparameters found by each optimizer.
Convergence Curves: Negative ROC AUC score over iterations (Bayesian Optimization).
Learning Curve Distribution: Comparison of ROC AUC score distributions across both methods.
Objective Value Distribution: Visualization of optimization efficiency.
Cross-validation Results: ROC AUC scores for baseline vs optimized models.

In Conclusion
This project highlights the strengths and trade-offs of Bayesian Optimization and Hyperopt for RandomForest hyperparameter tuning.
Results demonstrate how optimizer choice affects:
Performance (ROC AUC score)
Efficiency (runtime)
Reliability (convergence behavior)
By analyzing convergence plots, score distributions, and cross-validation metrics, HyperBayesForest provides practical insights into choosing the right optimization approach for RandomForest models.

Future Work
Extend comparison to other algorithms (XGBoost, LightGBM).
Add Optuna and GridSearchCV benchmarks.
Build a Streamlit dashboard for interactive result visualization.
