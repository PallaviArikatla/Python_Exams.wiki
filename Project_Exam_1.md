### Project Exam 1

### Question 1:

a)Apply Any classification of your choice (KNN, Naïve Bayes, SVM, Random Forest, ...) and report the performance.

### Procedure:
1. Loaded the data using pandas library and created data frame.
1. As the target column is "class", sliced the dataset accordingly target column into y_train and all other columns into x_train.
1. Split the data into test and train using train_test_spilt with the probability of test size 0.4 and with the random_state=0.
1. Created GaussianNB() object to implement Naive Bayes algorithm.
1. Found predictions using X_Test data.
1. Evaluated the model by finding the accuracy score for the test data.
1. Got the classification report for the test and predicated data.
1. Applied KNN classification algorithm.
1. Now calculated the score for the test data.

b) Visualize the number of samples per class

### Procedure:
1. Used matplot library to visualize the required data.
1. Found fraud and non fraud transactions from the data set.
1.Drawn area plot to visualize the fraud and non fraud data.


c)

###**QUESTION 2:**

a) Apply  K-means  on  the  data set, report K using elbow method.

1. Import the necessary libraries from scikit library.

1. create the data frame using the dataset

1. To find null values in the columns use isnull() method.

1. using input data and plot the graph with elbow method then found the number of clusters.

1. Here we got 5 clusters.

1. Using the below plot, we can infer that there optimized k value is 5.

****insert graph output

b)Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised  approaches

### Procedure:

i)create KMeans Algorithm model.

ii)Now fit x data to into the model.

iii)Find prediction values passing x values.

iv)Calculate score actual and predicted.

c)

i)visualised the clustering using scatter plot.

ii)

**** last scatter plot image 

###**QUESTION 3:**

a) 

  i)Import the necessary libraries.

 ii)Read the weather.csv dataset and create a dataframe.

iii)Remove the unnecessary columns from the dataframe using drop.

iv)Now drop the duplicate columns.

v)Remove the Null values using the isnull() method.

vi)For deleting the outlier data, consider temperature with less than 40 and create new dataframe

vii) Visualised the temperature and humidity to check the data variation.

viii)Plotted scatter plot with the filtered data frame after removing outlier data for temperature and windspeed

ix)Here we are removing the outlier data, to remove unhelpful data and to get more precise points

b)

i)Import pandas, Numpy and also Train_test_spilt and Linear model from scikit library

ii)Get the numeric_features from the data frame

iii)Find the top five positive correlated values by taking temperature column

v) To remove null values by using isnull() method

Here we got all the Null values as zero.

vi)Now Handling the missing values using interpolate() method

vii)Split the data as train and test data using train_test_split

viii)Create the model for linear regression

ix)Trained the model with the train data

x)Calculated R2 score and RMSE score

As the R2 score is 0.99, we can say that the model is very close to the fitted line.

### **QUESTION 4:**

i) First import the necessary libraries.

ii) Read the spam.csv file as we cannot read it directly, we have to encode it.

iii)Now clean the text data by dropping the unnecessary columns.

iv)Now print the columns.
*******first screenshot*****

v) Intialized the countvectorizer.

vi)Found out the shape of word_count_vector.

************(5572, 8672) screenshot*************8

vii)Intialize the Tfidf transformer.

viii)Calculated the score by fittig into the model using pipeline.

### **QUESTION 5:**

a)

i)Import necessary libraries.

ii)we have picked train.csv dataset as it has both numeric and non-numeric features.

iii)Now using data_frame.info, printed all the columns

****first output printing screenshot

iv)Found out the unique features in Lotshape and also nulls using isnull() method.

v)we observed that there are no nulls.

****nulls second output screenshot

vi)plotting the frequency of features in Lotshape

*** 3 output screensot

vii)Swarmplot between Lotshape and frequency:

**** 4th image

viii)Scatterplot between MSZoning and saleprice:

****5th image

ix)Relplot between Roofstyle an saleprice:

****6th image

b)

i) Import all the necessary libraries from scikit library.

ii)now check for any Null values and remove them.

iii)Slicing the dataframe with all the columns except target column i.e, saleprice in X and saleprice in y.

iv)Spilt the dataset using train_test_split into train and test.

v)Now calculating score using Naive bayes classification algorithm.

vi)Created GaussianNB() object to implement Naive Bayes algorithm.

 vii) Found predictions using X_Test data.

 viii) Evaluated the model by finding the accuracy score for the test data.

ix)Got the classification report for the test and predicated data.

*********Naive bayes screenshot******888

x)Now calculated the score using KNN algorithm

***********KNN Sreenshot*****

xi) Calculated the score also using SVM linear model.

************Last screenshot*****



















