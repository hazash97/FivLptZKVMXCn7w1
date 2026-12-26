> To use this project, first download and open all notebooks (found in _notebooks_), and add a copy of _term-deposit-marketing-2020.xlsx_ (found in _data_) to your local GDrive environment.

# Background

The goal of this machine learning exercise is to use existing banking sales data to predict the conversion of potential customers into subscribers, and to segment subscribers into persona groups for better understanding of their circumstances and needs.

The data provided are for a small banking firm which performs discovery and sales calls to potential customers (clients), these calls being the primary means of converting clients into true customers. The data contain a selection of demographic features describing the clients, such as age and occupation; as well as features relating to the nature of the correspondence, such as the number of calls performed so far, the contact type (cellular, telephone, etc.) and the day/month on which the last call was made.
The complete list of features are as follows:

* age: age of customer (numeric)
* job: type of job (categorical)
* marital: marital status (categorical)
* education: highest level of education (primary, secondary, tertiary or unknown) (categorical)
* default: has credit in default? (binary)
* balance: average yearly balance, in euros (numeric)
* housing: has a housing loan? (binary)
* loan: has personal loan? (binary)
* contact: contact communication type (categorical)
* day: last contact day of the month (numeric)
* month: last contact month of year (categorical)
* duration: last contact duration, in seconds (numeric)
* campaign: number of contacts performed during this campaign and for this client (numeric, includes last contact)
* y: whether the client has converted into a customer (1) or not (0) (binary)

# Part 1: Predicting subscribers versus non-subscribers

## Process:

* **Data inspection:** The data were checked for missing values, erroneous values and outliers - none were found (except for 'unknown' or 'other' assignments for categorical variables, which were dealt with case-by-case in the **Data preparation** stage)
* **Data analysis:**
  * Charts were prepared for each feature, with additional information on how many 'yes' (conversion to customer) outcomes are represented among the data
  * The data were transformed in preparation for statistical analysis and manipulation (one-hot encoding of categorical features and enumeration of binary/ordinal features)
  * The feature-feature and feature-target Pearson correlations were observed (no features highly correlated with each other)
* **Feature selection:** Information gathered from charting and Pearson correlations were used to eliminate features with a poor relation to the target variable
* **Data preparation:**
  * Data pruning: the small number of examples where the client's education was unknown were removed (education is a MECE feature, and the cost of pruning a small sample is low)
  * Data splitting: a train-test split was created
  * Data scaling: RobustScaler was applied to the training and test sets
  * Data balancing: the sample size of non-subscribers (y=0) is much larger than that of subscribers (y=1), so the dataset was initially balanced with SMOTE (other techniques tried later)
* **Model training & selection:**
  * A selection of machine learning models and hyperparameters were optimised via grid search
  * The optimised models were tested for their performance on the training set
  * The models' performances were compared, with particular focus on their y=0 precision and y=1 recall (as explored in **Methodology** below)
  * The best-performing models were selected, and further tests were performed using different data balancing/resampling techniques to attempt to improve final model performance
  * The best-performing model was retested with a broader hyperparameter space using Hyperopt (no further performance improvement found at this stage)
    
## Methodology - Identifying key performance metrics for each model:

In this business context, the goal of any deployed model is to minimise the number of 'wasted' calls (i.e. ones with clients which are unlikely to become customers) while minimising the number of 'missed opportunities' (i.e. inadvertently disregarding clients which are likely to become customers). As such, the core performance metrics for the models are:
* Precision when predicting 'no' outcomes
  * Higher precision here indicates the model is more efficiently identifying clients which will not sign up, while minimising misidentification of potential customers
* Recall when predicting 'yes' outcomes
  * Higher recall here indicates the model is 'throwing out' fewer potential customers
 
# Model exploration

The following machine learning algorithms were initially tested:

| model | y=0 precision | y=1 recall |
| ----- | -------- |  -------- |
| LogisticRegression | **0.98** | **0.81** |
| SVM | 0.97 | 0.69 |
| Decision Tree | **0.98** | 0.80 |
| Random Forest | 0.97 | 0.59 |
| KNN | 0.96 | 0.45 |
| XGBoost | 0.96 | 0.51 |

After identifying LogisticRegression and Decision Tree as the best-performing algorithms, further tests were performed using different data resampling techniques (to balance y=0 and y=1 incidences):

| sampling method | model | y=0 precision | y=1 recall |
| ----- | -------- |  -------- |  -------- |
| SMOTE (original) | LogisticRegression | 0.98 | 0.81 |
| SMOTE (original) | Decision Tree | 0.98 | 0.80 |
| Random Undersampler | LogisticRegression | 0.98 | 0.80 |
| Random Undersampler | Decision Tree | **0.99** | **0.90** |
| SMOTE TOMEK | LogisticRegression | 0.98 | 0.81 |
| SMOTE TOMEK | Decision Tree | 0.98 | 0.78 |
| SMOTE ENN | LogisticRegression | **0.99** | 0.86 |
| SMOTE ENN | Decision Tree | **0.99** | 0.85 |

# Final results

After identifying **Decision Tree + Random Undersampler** as the best algorithm + sampling combination, the hyperparameter space was expanded via Hyperopt to explore possible further improvements.

The final model produced the following results:

![alt text](https://github.com/hazash97/FivLptZKVMXCn7w1/blob/main/reports/final_model_performance.png)

* Final performance:
  * **y=0 precision: 0.99**
  * **y=1 recall: 0.94**
  * y=0 f1 score: 0.90
  * y=1 f1 score: 0.44
  * Overall accuracy: 0.83
* Final hyperparameters:
  * ccp_alpha: 0.001
  * max_depth: 9
  * max_features: 14
  * min_samples_leaf: 3
  * min_samples_split: 5
