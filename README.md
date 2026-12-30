# Eastern Cape Crime Risk Analysis Using Machine Learning

## Project Overview

This project focuses on analysing historical crime statistics and predicting crime risk levels in the Eastern Cape, South Africa. It uses historical South African Police Service (SAPS) crime data to identify crime patterns and develop machine learning models that classify police stations into Low, Medium and High risk levels.

## Dataset

The study uses historical crime data covering 2005/06 to 2015/16, consisting of 27 crime categories across 196 Eastern Cape police stations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

The project followed the CRISP-DM methodology and involved data cleaning, exploratory data analysis, feature engineering, machine learning model development and evaluation.

Four algorithms were developed and compared:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Gradient Boosting

## Key Results and Findings

The analysis revealed that crime risk at police station level was highly persistent over time. Only 5 of the 196 police stations moved between Low and High risk levels during the study period.

Logistic Regression achieved the best performance, with an accuracy of 94.56%, slightly outperforming the persistence baseline of 94.39%.

Random Forest achieved 93.88% accuracy, Support Vector Machine achieved 94.39%, and Gradient Boosting achieved 93.37%.

The findings showed that the previous year's crime risk level was the strongest predictor of future crime risk. Adding more features did not improve model performance.

## Conclusion

The study demonstrated that machine learning can be used to classify crime risk levels in the Eastern Cape. It also highlighted the importance of historical crime patterns and the need for more recent data and additional socio-economic information to improve future predictions.

## Author

**Kobile Kobile**

Computer Science | Python | Data Analysis | Machine Learning
