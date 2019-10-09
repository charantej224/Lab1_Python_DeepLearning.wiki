# ICP Lab-I 
## Q.6) Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.<br/> a. Report which K is the best using the elbow method. <br/> b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class) 
**Solution:** Here we implemented K-Means Clustering which is best known example for Unsupervised Learning. Evaluation metrics we have been used in this case is Silhouette Score. Range of Silhouette score is [-1, +1]. Before implementing K-Means Clustering, we do the data pre-processing  college.csv file. To make the process smoothing, we dropped University features in the given data-set. In addition to that, we convert one categorical variable Private from Yes to 1 and No to 0; We drawn scatter plot between Grad.Rate and Expand features for understanding the behavior against. Here we fixed Grad.Rate is target/response variable. Elbow method giving **number of clusters** against WCSS (Within Cluster Sum of Squares) for this data set is 3 (from the graph) and **Silhouette Score** is 0.46.  

Results:
**Elbow Method:**
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_6_Elbow_Method.png)

**Scatter Plot between Grade vs Expand:**
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_6_KMeans_Expend_Grad.png)

**Silhouette Score:**
![SihhouettScore_Kmeans](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_6_K_Means_Score.png)
