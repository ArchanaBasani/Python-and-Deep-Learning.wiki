# LAB ASSIGNMENT 2

### Team ID: 5
### Partner 1: Archana Reddy Basani, Class ID: 5
### Partner 2: Sree Prathyusha Nomula, Class ID: 21

### YouTube Link:[lab2_link](https://www.youtube.com/watch?v=RTLj2hmjsDk&feature=youtu.be&hd=1)


### Introduction:
1.	Pick the iris dataset from the dataset sheet in the class sheet and plotting how many of each category is available in the dataset and also creating one prediction model used on Naïve bayes classification and evaluating the model.
2.	Importing SVM classification by applying kernel ‘poly’ with degree 4 and kernel ‘rbf’ and reporting the accuracy of the best model.
3.	Summarizing a text file by applying lemmatization on the words, bigrams on the text, calculating the word frequency, choosing top 5 bigrams that are repeated most.
4.	Reporting our views on the k nearest neighbors algorithm when we change the k how it will affect the accuracy.

### Objectives:
1.	Evaluating the model based on testing part and loading iris datasets by fitting the Naïve Bayes model to the data.
2.	Fitting training data in to poly and rbf kernel and predicting the test data and calculating the accuracy for both the models.
3.	Lemmetization normalizes the words to the nearest form and the bigrams are generated and sentences with top 5 bigrams are found by using all the predefined functions.
4.	Predicting the accuracy using test data by considering random points as neighbors.

### Workflow:

### Question 1:

In this analysis, dependent variable should be dichotomous and it’s probability or odds will be modeled based on the combination of predictors. Loading the iris datasets and fitting Naïve Bayes model to the data while making predictions based on X, Y and plotting using Matlib plot. Performing the cross validation by splitting the data and target in to training and testing sets. If int, random_state is the seed used by the random number generator. If float, test_size represents the proportion of the dataset to include in the test split and evaluating the model based on the testing data.

![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/u1.PNG)
![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/u2.PNG)
![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/o2.PNG)

### Question 2:

We are loading the iris dataset and input output data. Then, we split the train and test data for both the kernels predict using predictions. Now, we will calculate the accuracy of the both kernel methods.
![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/u3.PNG)


### Question 3:

After importing all the required imports, load the input file and read the data from the input file and then apply lemmetizer for each word and then print the bigram data from the input file and append each word in bigram to a list to calculate frequencies. Now, print the word frequency of bigram with top 5 repeated words.
![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/u3_1.PNG)

### Question 4:

We will import the data first and split the dataset into training and test set. Now, consider the neighbors and iterate through the neighbors and predict the value of Y for each X value.
![](https://github.com/Prathyushanomula/Python/blob/master/python%20lab%202/documentation/u4.PNG)