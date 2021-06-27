# Lesson 14 - Apache Spark MLIB

MLib is a scalable machine learning library. Machine learning is a branch of artificial intelligence that is defined as the study of computer algorithms that improve automatically through experience. This lesson touches on several algorithms involving classification, clustering, and regression

## Part 1 - Classification

Classification predicts class from observations

# a. Naive Bayes

This algorithm assumes that the features in a class are unrelated to each other's presence. All properties are seen to independently correlate to the probability of an object. This algorithm is appealing to use because it is easy to build and is useful for large datasets.

formula: 

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/naive_formula.png)

code: 

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/naive_bays_code.png)

# b. Decision Tree

The decision tree algorithm is considered a supervised learning algorithm that can additionally be incorporated with regression and classification problems. It is a prediction modeling approach that takes observations/decisions as branch nodes and conclusions as leaf nodes.

code:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/tree_code.png)

output:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/tree_output.png)

# c. Rain Forest/Random Decision Forests

This is considered an ensemble learning method for classification, regression, and other tasks. The method works by creating multiple decision trees to output the class that is the mode of the classes or mean prediction of the trees

code:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/forest_code.png)

Output:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/forest_output.png)

## Part 2 clustering 

Clustering groups observations into meaningful groups

# K-Means

This algorithm partitions n observations into k clusters where each observation belongs to the cluster with the nearest mean.

Equation:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/k_formula.png)

code:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/k_means_code.png)

## Part 3 Regression

Regression predicts value from observations

# Linear Regression

Linear regression is a supervised learning algorithm with regression models to target prediction value based on independent variables. It is useful to find relationships between variables and forecasting. 

more details on this site: 

https://www.geeksforgeeks.org/ml-linear-regression/#:~:text=Linear%20Regression%20is%20a%20machine,value%20based%20on%20independent%20variables.&text=Linear%20regression%20performs%20the%20task,given%20independent%20variable%20(x).

# Logistic Regression

logic regression is a useful method for problems with two class values, or binary classification problems. It used the logistic function, or sigmoid function, to provide statistics. 

more information here: 

https://machinelearningmastery.com/logistic-regression-for-machine-learning/

code:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/logic_code.png)

output:

![](https://github.com/elizabeth-nastoff/Lesson_14/blob/master/Screenshots/logic_output.png)


## Data set sources

Sample LibSVM data: https://github.com/apache/spark/blob/master/data/mllib/sample_lda_libsvm_data.txt

Diagnosis.data: https://archive.ics.uci.edu/ml/datasets/Acute+Inflammations

Adult.data: https://archive.ics.uci.edu/ml/datasets/Adult

Diabetes_Data.csv: https://archive.ics.uci.edu/ml/machine-learning-databases/00296/

Aditional MLLib examples: https://github.com/apache/spark/tree/master/examples/src/main/scala/org/apache/spark/examples/mllib
