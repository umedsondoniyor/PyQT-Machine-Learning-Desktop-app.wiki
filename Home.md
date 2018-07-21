### Welcome to the PyQT-Machine-Learning-Desktop-app wiki!
_Here I'm going to explain the machine learning algorithms I've learned from several resources._ 
# RUS-ROS random undersampling & oversampling
* The **technique** is used to adjust the class distribution of the dataset. The aim is to balance the inequality to _equity_ in the dataset. 

For example, if we have **1000 people** where **65% is male** and **female is 35%** so in order to analyze the dataset equally and accurately we have to have **50% of male** and **50% of female** to make it possible we are going to use RUS or ROS so that we can undersample or oversample the data we have. Let's say that we oversample the data it becomes **1330 people** in total where **50% is male and 50% is female**.

# K-Nearest Neighbors or KNN
* It's used for classification or regression 
* Depends on k number, if k=1 then the object or data let's say is simply assigned to the class of that single nearest neighbor.
1. KNN classification - result we get is by majority vote it's neighbors.
2. KNN regression - by the average of the values of its k nearest neighbors.

## Classification vs Regression
**Regression:** the output variable takes continuous values.

**Example:** given a size of the house predict the price.

**Algorithms used:** _Linear Regression, Regression Trees(Random Forest)..._

**Classification:** the output variable takes classification labels. 

**Example:** predicts whether Breast Cancer is A or B type or correctly classify images containing dogs & cats.

**Algorithms used:** _Decision Tree, Naive Bayes, KNN, SVC(support vector classifier)..._ 

