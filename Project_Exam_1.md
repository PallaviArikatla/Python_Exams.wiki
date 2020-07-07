## INTRODUCTION:

## OBJECTIVE: 
To implement different algorithms learnt so far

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

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%201/1%20KNN%20code.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%201/2%20output.PNG)

### b) Visualize the number of samples per class.

### Procedure:
1. Used matplot library to visualize the required data.
1. Found fraud and non fraud transactions from the data set.
1.Drawn area plot to visualize the fraud and non fraud data.

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%201/3%20visualization.PNG)

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%201/no_of_samples.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%201/4%20output.PNG)

**c)Discuss challenges faced while dealing with imbalanced datasheet.**

### Problems with imbalanced datasheet:

1. The main problem while dealing with imbalanced dataset is that ML algorithms produce wrong results. This is because these algorithms shows bias towards the majority class.
1. ML algorithms won't consider minority class since they are very less in dataset.
1. Consider we have 1% minority class and 99% majority class data then ML algorithms treats all of them belongs to majority class.

### Handling imbalanced datasheet:

There are mainly two methods to handle this problem,
1. Oversampling: This method removes the imbalance in the datasheet by creating new minority class instances.

We have 4 types of methods in Over sampling

i. Random oversampling: 
This method adds the minority class instances radomly by replicating the existing minority class instances.It results in over fitting.

ii. Cluster oversampling:

In this method, KMeans algorithm will be applied to find the cluster. After that each cluster will be designed to have equal number of instances.
We will have over fitting in this method too.

iii. Synthetic oversampling: In this method, a small portion of minority class will be selected and this subsets are created to balance the data.
This will eliminate over fitting.

iv. Modified Synthetic Oversampling:  This is same as synthetic oversampling but inherits distribution of the minority classes.

1. Under sampling:
In this method, the imbalance will be reduced by concentrating on the majority class. To do this we have a method "Random undersampling"
In Random undersampling, existing majority classes will be eliminated randomly. This method is not safe because it even eliminates the useful data.

### QUESTION 2:

### a) Apply  K-means  on  the  data set, report K using elbow method.
1. Import the necessary libraries from scikit library.
1. create the data frame using the dataset
1. To find null values in the columns use isnull() method.
1. using input data and plot the graph with elbow method then found the number of clusters.
1. Here we got 5 clusters.
1. Using the below plot, we can infer that there optimized k value is 5.

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/3%20elbow%20method%20code.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/4%20elbow%20method%20output.PNG)

### b)Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised  approaches.

1. create KMeans Algorithm model.
1. Now fit x data to into the model.
1. Found prediction values passing x values.
1. Calculate score actual and predicted.

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/5%20silhouetee%20score%20code.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/6%20silhouette%20score.PNG)

### c) Visualize cluster result.
1. Used matplot library and drawn a scatter plot for the clusters.

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/7%20visualization%20code.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%202/8%20visualized%20output.PNG)

### QUESTION 3:

### a) Apply some Exploratory Data Analysis on the given data set to draw some insight from the data.

* Eliminate unnecessary columns:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/1%20remove%20unnecessary%20columns.PNG)

* Eliminate duplicate columns:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/2%20drop%20duplicate%20columns.PNG)

* Remove null values:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/3%20remove%20null%20values.PNG)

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

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/5%20visualization%20code.PNG) 

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/5%20visualization%20output.PNG)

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

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/7%20interpretation%20code.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%203/7%20output.PNG)

As the R2 score is 0.99, we can say that the model is very close to the fitted line.

### **QUESTION 4:**

### Use the given dataset and apply different classifications.

i) First import the necessary libraries.

ii) Read the spam.csv file as we cannot read it directly, we have to encode it.
1. Now clean the text data by dropping the unnecessary columns.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/1%20drop%20data.PNG)

1. Initialized the countvectorizer.
1. Found out the shape of Text data of the given dataset.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/2%20count%20vectorizer.PNG)

1. Initialized the Tfidf transformer.
1. Using Tfidf found out the each word idf_weight score(more used word means less score) of text column.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/4%20word%20frequency%20score.PNG)

1. Now loop throw each text data column for 3 rows and found tfidf score.

CODE:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/5%20tidft.PNG)

OUTPUT:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/6%20tidft%20output.PNG)

1. Applied CountVectorizer,TfidfTransformer and MultinomialNB.
1. Trained the model and found prediction.
1. Got classification report using prediction and test data.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%204/7%20pipeline.PNG)

### **QUESTION 5:**
### a)Pick any dataset online for theclassification problem which includes both numeric and non-numeric features and Perform exploratory data analysis.

### Procedure:
1. Import necessary libraries.
1. we have picked train.csv dataset as it has both numeric and non-numeric features.
1. Now using data_frame.info, printed all the columns

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/1%20read%20data.PNG)

1. Found out the unique features in Lotshape and also nulls using isnull() method.
1. we observed that there are no nulls.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/2%20unique%20qt.PNG)

1. plotting the frequency of features in Lotshape

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/3%20lotshape%20matplot%20output.PNG)

1. Drawn Swarmplot between Lotshape and frequency.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/4%20swarmplot.PNG)

1. Drawn Scatterplot between MSZoning and saleprice.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/5%20scatter%20plot.PNG)

1. Drawn Relplot between Roofstyle an saleprice.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/6%20relplot.PNG)

### b)Apply  the  three  classification  algorithms  Naïve Bayes,  SVM  and  KNN  on  the chosen data set and report which classifier gives better results:

  i) Import all the necessary libraries from scikit library.

 ii) Now check for any Null values and remove them.

iii) Slicing the dataframe with all the columns except target column i.e, saleprice in X and saleprice in y.

 iv) Spilt the dataset using train_test_split into train and test.

  v) Now calculating score using Naive bayes classification algorithm.

 vi) Created GaussianNB() object to implement Naive Bayes algorithm.

vii) Found predictions using X_Test data.

viii) Evaluated the model by finding the accuracy score for the test data.

ix) Got the classification report for the test and predicated data.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/7%20Naive%20bayes.PNG)

x) Now calculated the score using KNN algorithm.

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/7%20KNN.PNG)

xi) Calculated the score also using SVM linear model for inear kernel rdf kernel.

Linear:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/8%20SVM%20linear.PNG)

Non-Linear:

![](https://github.com/PallaviArikatla/Python_Exams/blob/master/Documentation/question%205/8%20SVM%20non_linear.PNG)

xii) We found there is very slight difference after evaluating SVM for linear and rdf kernel.

**## EVALUATION AND DISCUSSION:**

**Question 1:**

  i)we have used both naive baes and KNN classification  algorithms.

 ii)The accuracy score using naive baes algorithm is 99.320 and the score with KNN is 99.83

iii)We have also inferred that there are 2 classes 0 and 1 and displayed samples in both the classes.

**Question 2:**

 i)Using elbow method, we infered that the optimized K value is 5. 

ii)The silhoutte score is 0.55, from this we can say that the model is good.

iii)Through the visualization also we can see that there are 5 clusters  

**Question 3:**
 
 i)We have plotted different columns like temperature and humidity and we found that there are variations.
 
 ii)we found the top 5 correlated values.

iii)From R2 square=0.99 which almost equals to 1, we inferred that model is very close to the fit line.

**Question 4:**

 i)Using count Vectorizer, we analysed the shape of the word_count.

ii)Found the accuarcy score for three classifications using pipeline.

**Question 5:**

 i)We have applied three classification algorithms and infered that Naive bayes classifier better result.

ii)We also found that SVM with linear gives better performance.

## **CONCLUSION:**







