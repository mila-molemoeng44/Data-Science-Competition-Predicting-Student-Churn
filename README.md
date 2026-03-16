# Data-Science-Competition-Predicting-Student-Churn
This is my second data science competition and with the help of feature engineering, I managed to significantly boost my competition performance. This notebook inlcludes pipelines, an XGBoost model, mutual information scoring and implementation of information derived from feature engineering.

# Mutual Information Scoring¶
I wrote a function(referenced from the Feature Engineering course) to compute and sort the mutual information scores of how each feature relates to the certainty of the target: Churn.

I used the mutual_info_classif module as y was categorical. Initially I used the mutual_info_regression module, but remembered that the target was not a real-valued target, but a categorical one.

# Selecting Targets
Initially I selected targets with an MI score above 0.9, with running the program and being more inclusive of my features, the cutoff dropped to 0.7 and above. This cutoff lead to a better performing model.

# Final Model Results
Usually my prediction models have "decent" and somewhat above base-level pickup on signal than noise. This often is MAEs of 2.34/10 or RMSEs of 8.5/100. Not amazing, but sufficient. After implementing feature engineering, my model now has results that I can be proud of. A roc_auc_score of 0.9135969821246178 is truly a feat that I am proud of. I can't wait to develop my skills in machine learning and develop models with even better scores.
