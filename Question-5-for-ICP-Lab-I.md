# ICP Lab-I 
## Q.5) Pick any data-set from the data-set sheet in the class sheet or online which includes both numeric and non-numeric features <br/> a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) <br/> b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.<br/>
**Explanation**: Here **classify_main** deals about Data Pre-processing and categorical variables into numerical, eliminating if any null values, dropping unnecessary features. After performing pre processing, we calcualted the correlation between features against Survived Feature. Identified the top 3 and worst 3 correlated features against Survived feature. Finally we analysed, clean data with classification models such as Support Vector Machine, Bayes Classifier and K-Nearest Neighbor.In this problems, we implemented SVM with two keranls(Linear and RBF), KNN(Number of neighbors k=3). **Classify** file deals all about  functionality of each classifying models Support Vector Machine, K-Nearest Neighbor and Bayes Classifier. Here KNN Classifier has given **best accuracy**(84.33) against Linear SVM(78.63), RBF Kernal with SVM(83.46) and Bayes Classifier(**Worst** is 78.52). 
 
**Contributions**

**Charan Tej Thota(32)**
He Contributed in developing the main functionality of the Support Vector Machine and  Bayes Classifier functionalities.

**Siva Kumar Buddi(11)**
He contributed in developing Data Preprocessing and K-Nearest Neighborhood classifier. 

**Data Preprocessing**

![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_5_Data_Preprocessing.png)


**Functionality of SVM, KNN and Bayes**

![Classify_Svm_KNN_Bayes](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_5_Classify_Funcationlity.png)


**Results**
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_5_Results.png)