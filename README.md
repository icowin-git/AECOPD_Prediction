Objective: To explore the factors associated with the severity of acute exacerbation in patients with chronic obstructive pulmonary disease (AECOPD) and to construct predictive models using multiple machine learning algorithms, aiming to achieve rapid stratification in clinical settings. 
Methods: A total of 195 patients with AECOPD between 2022 and 2024 were retrospectively included. Clinical data, including demographic information, vital signs, and laboratory test results, were collected. According to the Rome Proposal classification criteria, patients were divided into mild (N=144), moderate (N=42), and severe (N=9) groups. Seven machine learning models were constructed to predict the severity of AECOPD. Model performance was evaluated using precision, recall, and F1-score, and predictive ability was assessed using ROC curves. All statistical analyses and model construction were performed with R version 4.5.1. 
Results: Univariate analysis showed that WBC, Neut, Neut%, Mono, NLR, MLR, ELR, Fbg, Lymph, Lymph%, and TP were significantly different between the mild and moderate-to-severe AECOPD groups (P < 0.05). Among the seven constructed models, the Random Forest model demonstrated the best performance, with a precision of 0.895 (95% CI: 0.863–0.928), recall of 0.937 (95% CI: 0.893–0.982), and F1-score of 0.915 (95% CI: 0.889–0.941). 
Conclusion: Combining routine hematological indicators with machine learning algorithms can effectively predict the severity of AECOPD, providing valuable decision support for rapid risk stratification and precise intervention in clinical practice.

Overview
	This repository implements a structured and reproducible machine learning pipeline for binary classification.
	The pipeline includes:
		Stratified 5-fold cross-validation
		Outlier clipping (5 SD rule)
		MICE imputation
		Feature standardization
		Threshold optimization using Youden Index
		Independent external test evaluation

Workflow
	（1）Data Splitting
			Stratified 5-fold cross-validation
			Maintains class distribution balance
	（2）Preprocessing
			For each fold:
				5 SD clipping (train-based bounds)
				MICE imputation (train-fitted)
				StandardScaler normalization (train-fitted)
	（3）Models
			LR：class_weight="balanced"
			RF：n_estimators=500
			XGB：scale_pos_weight = neg/pos
	（4）Threshold Optimization
			The optimal threshold is selected on training data by maximizing:
				Youden=Sensitivity+Specificity-1
			The selected threshold is then applied to validation and test sets.
	（5）External Test Evaluation
			For each model:
				Select the fold with highest validation AUC
				Use its trained model and threshold
				Evaluate on independent test set
Evaluation Metrics
	AUC
	Sensitivity
	Specificity
	Balanced Accuracy
	PPV
	NPV
	F1-score
	Youden Index
	
Installation
	Python Version
		Python ≥ 3.8 recommended.
	Install Dependencies
		pip install pandas numpy scikit-learn xgboost openpyxl
Usage
	（1）Modify file paths in the script:
			train_path = r"Discovery.xlsx"
			test_path  = r"Test.xlsx"
	（2）Run：
			python main_script.py
	（3）Results will be saved automatically in the same directory.
License
	For academic research use only.
