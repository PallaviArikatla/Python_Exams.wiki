### Project Exam 1

### Question 1:

### a)Apply Any classification of your choice (KNN, Naïve Bayes, SVM, Random Forest, ...) and report the performance.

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

### b) Visualize the number of samples per class.

### Procedure:
1. Used matplot library to visualize the required data.
1. Found fraud and non fraud transactions from the data set.
1.Drawn area plot to visualize the fraud and non fraud data.


c)

###**QUESTION 2:**

### a) Apply  K-means  on  the  data set, report K using elbow method.
1. Import the necessary libraries from scikit library.
1. create the data frame using the dataset
1. To find null values in the columns use isnull() method.
1. using input data and plot the graph with elbow method then found the number of clusters.
1. Here we got 5 clusters.
1. Using the below plot, we can infer that there optimized k value is 5.

****insert graph output

### b)Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised  approaches.
### Procedure:
1. create KMeans Algorithm model.
1. Now fit x data to into the model.
1. Found prediction values passing x values.
1. Calculate score actual and predicted.

### c) Visualize cluster result.
1. Used matplot library and drawn a scatter plot for the clusters.


**** last scatter plot image 

###**QUESTION 3:**

### a) Apply some Exploratory Data Analysis on the given data set to draw some insight from the data.
### b) Visualize the data and draw the model line.

1. Imported the necessary libraries.
1. Red the weather.csv dataset and create a dataframe.
1. Remove the unnecessary columns from the dataframe using drop.
1. Now drop the duplicate columns.
1. Removed the Null values using the isnull() method.
1. using seaborn library, visualized the temperature varaince and humidity variance.
1. Now drawn a scatter plot for Temperature vs Windspeed and found the outliers.
1. Removed the outliers found from the above plot and drawn the new scatter plot.
1. Drawn plot for temperature vs Visibility and found outliers.
1. Removed the outliers found from the above plot and drawn the new plot. 

### c) Evaluate the model and try to interpret the performance that you get.

1. Import pandas, Numpy and also Train_test_spilt and Linear model from scikit library
1. Get the numeric_features from the data frame.
1. Find the top five positive correlated values by taking temperature column
1. To remove null values by using isnull() method
1. Here we got all the Null values as zero.
1. Now Handling the missing values using interpolate() method
1. Split the data as train and test data using train_test_split.
1. Create the model for linear regression.
1. Trained the model with the train data.
1. Calculated R2 score and RMSE score.

As the R2 score is 0.99, we can say that the model is very close to the fitted line.

### **QUESTION 4:**
### Use the given dataset and apply different classifications.

### Procedure:
1. First import the necessary libraries.
1. Red the spam.csv file as we cannot read it directly, we have to encode it.
1. Now clean the text data by dropping the unnecessary columns.
*******first screenshot*****
1. Initialized the countvectorizer.
1. Found out the shape of Text data of the given dataset.
************(5572, 8672) screenshot*************8
1. Initialized the Tfidf transformer.
1. Using Tfidf found out the each word idf_weight score(more used word means less score) of text column.
***********screenshot*********
1. Now loop throw each text data column for 3 rows and found tfidf score.
**************screenshot************
1. Applied CountVectorizer,TfidfTransformer and MultinomialNB.
1. Trained the model and found prediction.
1. Got classification report using prediction and test data.
************screenshot***************

### **QUESTION 5:**
### a)Pick any dataset online for theclassification problem which includes both numeric and non-numeric features and Perform exploratory data analysis.

### Procedure:
1. Import necessary libraries.
1. we have picked train.csv dataset as it has both numeric and non-numeric features.
1. Now using data_frame.info, printed all the columns
****first output printing screenshot
1. Found out the unique features in Lotshape and also nulls using isnull() method.
1. we observed that there are no nulls.
****nulls second output screenshot
1. plotting the frequency of features in Lotshape
*** 3 output screensot
1. Drawn Swarmplot between Lotshape and frequency.
**** 4th image
1. Drawn Scatterplot between MSZoning and saleprice.
****5th image
1. Drawn Relplot between Roofstyle an saleprice.
****6th image

### b)Apply  the  three  classification  algorithms  Naïve Bayes,  SVM  and  KNN  on  the chosen data set and report which classifier gives better result.

### Procedure:
1. Import all the necessary libraries from scikit library.
1. now check for any Null values and remove them.
1. Slicing the dataframe with all the columns except target column i.e, saleprice in X and saleprice in y.
1. Spilt the dataset using train_test_split into train and test.
1. Now calculating score using Naive bayes classification algorithm.
1. Created GaussianNB() object to implement Naive Bayes algorithm.
1. Found predictions using X_Test data.
1. Evaluated the model by finding the accuracy score for the test data.
1. Got the classification report for the test and predicated data.
*********Naive bayes screenshot******888
1. Now calculated the score using KNN algorithm
***********KNN Sreenshot*****
1. Calculated the score also using SVM linear model for linear kernel rdf kernel.
1. We found there is very slight difference after evaluating SVM for linear and rdf kernel.
************Last screenshot*****
