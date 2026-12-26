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

The goal of this section was to build and train a supervised model which can predict with appropriate accuracy whether a potential customer will subscribe (y=1) or not subscribe (y=0).

## Process:

* **Data inspection:** The data were checked for missing values, erroneous values and outliers - none were found (except for 'unknown' or 'other' assignments for categorical variables, which were dealt with case-by-case in the **Data preparation** stage)
* **Data analysis and transformation:**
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
 
## Model exploration:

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

## Final results:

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

## Further observations:

The following additional observations about subscribers/non-subscribers were made during the initial **Data analysis** process:

**Immediate actionables are highligted in bold**

* Age:
  * The youngest demographics (~25) are most likely to purchase
  * The likelihood of becoming a customer generally decays with age
* Job:
  * Students are markedly more likely to sign up than any other category
* Marital status:
  * Single and divorced contacts are more likely to sign up
* Maximum level of education:
  * Increased education level correlates somewhat with increased likelihood of subscribing
* Credit in default:
  * Contacts who do not have credit in default are somewhat more likely to sign up
* Loans:
  * Contacts without a loan (housing or personal) are more likely to sign up
* Method of contact:
  * The 'unknown' category is meaningfully less populated with 'yes' outcomes
* Day of the month when last contacted:
  * **Those who were contacted on the first, tenth or thirtieth day of the month are noticeably more likely to sign up**
   * This could coincide with days of the month where individuals' finances are more certain or stable (e.g. where salaries or bills are paid out)
   * **Increasing outreach on these days and decreasing outreach on others** is a finding which can be investigated and actioned immediately
* Month when last contacted:
  * **Some months (e.g. May) see a high volume of calls, but do not necessarily translate to better success rates**
   * Conversely, **February and April see a low volume of calls, but a much better success rate**
  * **Readjusting efforts in each month to complement relative success rates** (e.g. reducing calls in May and increasing them in February and April) may improve the overall success rate of the company's calls
* Number of times contacting this client (campaign):
  * The odds of becoming a customer reliably decrease with each interaction
   * This conclusion can only be confidently drawn for 1-7 calls (statistically significant range)
   * This observation assumes calls after the final conversion to customer are not counted in the total (i.e. the number of calls is the exact number required to convert the customer)

# Part 2: Understanding customer personas

The goal of this section was to understand the demographics that exist for those customers who do subscribe (y=1), such that the company can hone their marketing efforts. In conjunction with the work in Part 1, the company may know not only who is likely to subscribe, but what kind of motivations they may have for doing so (and what services might appeal to them most).

## Process:

* **Data reuse:** The transformed (but not scaled or feature-reduced) dataset created during Part 1 was reused 
* **Data preparation:** For the purposes of understanding archetypal customer groups, the available data were reduced:
 * Only confirmed subscribers (y=1) were selected, as non-subscribers are not customers and therefore not relevant.
 * Non-demographic features (i.e. ones relating to the time, duration or amount of calls made with the customer) were eliminated, as these are not immutable descriptors of the customer. It is important that new potential customers can be easily attributed to one of the customer archetypes without requiring extensive calls.
 * Scaling was re-applied to the data prior to training
* **Model exploration:** k-means and hierarchical clustering algorithms were trained on the reduced dataset
 * For k-means, a range of cluster counts were explored, with the elbow method and silhouette scores used to identify the optimal number
* **Model fitting:** For both k-means and hierarchical clustering, a three-cluster model was identified as the most optimal and sensible for the analysis. Each model was then fit to the customer data
* **Cluster inspection:** The clusters generated by each algorithm were briefly inspected to determine the size of each cluster and other high-level information.
* **Dimensionality reduction:** The customer dataset was reduced using various dimensionality reduction techniques (PCA, t-SNE and UMAP), then visualised, with the clusters created by each algorithm superimposed. The goal of this process is to identify the clarity and degree of separation between each cluster.
* **Cluster exploration** After the identification of the most suitable algorithm, more in-depth analysis of the clusters was performed to determine their real-life context

## Model exploration:

k-means and hierarchical clustering algorithms were explored, though both identified and produced roughly the same three cluster groups with the same real-world intepretations:

* cluster 0: a financially insecure persona (low funds, higher usage of loans, higher chance of low-income job)
* cluster 1: a high-wealth persona (very high funds)
* cluster 2: a middle-ground persona (more financially secure than cluster 0 but not as affluent as cluster 1)

Dimensionality reduction techniques were not able to fully separate each of the three clusters (particularly clusters 0 and 2), indicating a somewhat arbitrary distinction between each cluster. However, given that each cluster is a tool in the process of creating customer personas, which are for the use and understanding of humans (rather than inputs to a machine learning algorithm), this lack of complete separation is acceptable.

The k-means algorithm was selected over hierarchical clustering, given its slightly better separation between the most populous clusters (0 and 2) and its slightly better scalability (in terms of computational speed). Hierarchical clustering also produced a very small cluster 1 (18 customers, versus 51 in k-means) - having such a small cluster would diminish its utility as a persona, given how infrequently real customers would be placed into it.

## Final customer segments:

The final k-means model produced the following personas, whose identities were interpreted as such:

![alt text](https://github.com/hazash97/FivLptZKVMXCn7w1/blob/main/reports/personas_key_info.jpg)
![alt text](https://github.com/hazash97/FivLptZKVMXCn7w1/blob/main/reports/personas_info_1.jpg)
![alt text](https://github.com/hazash97/FivLptZKVMXCn7w1/blob/main/reports/personas_info_2.jpg)
