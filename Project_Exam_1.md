## **WORKFLOW:**

### **QUESTION 1:**

a) i) Firstly import all the necessary libraries from scikit library.

  ii)Applied KNN and Naive bayes classification to calculate the score.

 iii)Now read creditcard.csv file using pandas.

  iv)As the target column is "class", sliced the dataset accordingly target column into y_train and all other columns into x_train.

  v)Split the data into test and train using train_test_spilt with the probability of test size 0.4 and with the random_state=0

 vi)Created GaussianNB() object to implement Naive Bayes algorithm.

 vi) Found predictions using X_Test data.

 vii) Evaluated the model by finding the accuracy score for the test data.

viii)Got the classification report for the test and predicated data.

  ix)Applied KNN classification algorithm with default neighboursis 5.

   x)Now calculate the score for the test data.

b) i) For visualization, import the matplotlib library.

  ii)Using area plot, the number of samples per class are plotted.

 iii)Observation is

c)

###**QUESTION 2:**

a)

i) Import the necessary libraries from scikit library.

ii)create the data frame using the dataset

iii)To find null values in the columns use isnull() method.

iv)using input data and plot the graph with elbow method then find the number of clusters.

v) Here we got 3 clusters.

vi)Now print the WCSS output

vii)Using the below plot, we can infer that there are 3 clusters.

****insert graph output

b)

Calculate the silhouette score for the above clustering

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



















