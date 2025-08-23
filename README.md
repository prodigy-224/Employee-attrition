## **Employee Attrition and Analysis**
This project explores employee attrition(why employees leave a company) using data analysis, machine learning and visualization.
It combines python(Jupyter notebook) for both analysis and predictive modelling and PowerBi for interactive dashboards

### **Problem Statement**
Employees are the backbone of any organization and its perfomance is heavily based on the quality of the employees and retaining them.
With employee attrition, organizations are faced with several challenges such as:
1. High expenses in terms of money and time when it comes to training new employees
2. Loss of highly skilled employees
3. Impact on profits
4. Impact on productivity

### **Dataset**
The dataset used in this project is the IBM HR Analytics Employee Attrition and perfomance dataset.

You can find it here: [Kaggle Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

### **Objectives**
- Analyze employee data to identify key attrition drivers.
- Visualize insights with PowerBi dashboards
- Build machine learning models
- Compare models on accuracy,precision,recall and F1-score.

Here's an overview of the Workforce overview
<img width="1622" height="763" alt="Workforce" src="https://github.com/user-attachments/assets/381d6dbd-12bd-4551-be86-a0e099136a4e" />

### **Machine Learning Results**
| Model             | Accuracy | Precision(1) | Recall(1) | F1-Score   | AUC score   |
|-------------------|----------|--------------|-----------|------------|-------------|
|Logistic Regression| 0.77     | 0.37         | 0.64      | 0.47       |0.81         |
|SVM                | 0.78     | 0.40         | 0.77      | 0.53       |0.82         |

Oversampling helped but class imbalance still remains a challenge



### **Key Insights**
- Sales representatives had the highest attrition rate (39.8%) mainly linked to low job satisfaction and overtime.
- Sales Executives showed notable attrition(18%) especially those with poor work life balance and moderate income levels
- Overtime and low job satisfaction were major drivers of attrition across all roles
- PowerBi visualization revealed clear patterns in attrition linked to roles,income and satisfaction
- Logistic Regression and SVM models performed well in predicting attrition with recall scores showing good ability to detect at risk employees
  
### **Tech Stack**
- Python: Pandas,Scikit-learn,Matplotlib,Seaborn
- Power Bi: Interactive dashboards
  


  
