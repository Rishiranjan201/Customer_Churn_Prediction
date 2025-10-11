# Customer_Churn_Prediction
This project successfully demonstrates how machine learning can be applied to predict customer churn and help businesses take proactive retention measures. By performing detailed data preprocessing, exploratory analysis, feature encoding, and balancing techniques, the dataset was prepared for effective modeling. Various classification algorithms such as Logistic Regression, Random Forest, and XGBoost were evaluated to identify the model that best predicts churn with strong accuracy and recall.

The final model achieved reliable performance on unseen data, highlighting key factors influencing customer churn—such as contract type, tenure, and monthly charges. These insights can guide organizations in designing targeted marketing strategies, improving customer satisfaction, and reducing churn rates.

Overall, this project showcases a complete end-to-end churn prediction pipeline—from raw data to actionable insights—illustrating how data-driven decision-making can directly support business growth and customer retention efforts.
- Interestingly, with Voting Classifier I was able to achieve the Recall(Sensitivity) Score of 0.75 and F1-score of 0.61 on the test set.
- Voting Classifier AUC-ROC Score of 0.82 on the test set.
- From the confusion matrix, we can see that: There are total of 768+267=1035 actual non-churn values, and the algorithm predicts 768 of them as non-churn and 267 of them as churn.
- While there are 92+282=374 actual churn values and the algorithm predicts 92 of them as non-churn values and 282 of them as churn values.
  
Customer churn is definitely bad to a firm ’s profitability. Various strategies can be implemented to eliminate customer churn. The best way to avoid customer churn is for a company to truly know its customers. This includes identifying customers who are at risk of churning and working to improve their satisfaction. Improving customer service is, of course, at the top of the priority for tackling this issue. Building customer loyalty through relevant experiences and specialized service is another strategy to reduce customer churn. Some firms survey customers who have already churned to understand their reasons for leaving in order to adopt a proactive approach to avoiding future customer churn.
