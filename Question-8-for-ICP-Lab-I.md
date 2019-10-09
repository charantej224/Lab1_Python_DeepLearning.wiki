# ICP Lab-I 
## Q.8) Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.

**Solution:** In this problem(windquality.csv), we fixed target variable as **quality**. Against quality, we calculated top 3 and worst 3 correlated features. In this case **'alcohol', 'sulphates', 'citric acid'** as identified as best correlated features and worst correlated features as **'volatile acidity', 'total sulfur dioxide', 'density'**. Here we implemented, scatter plots against best correlated features and overall features. Here we drawn scatter plot between actual price(independent variable) and expected price(dependent variable). For evaluating the performance of the model, we considered R-Square and RMSE. In case of best features, R-Square and RMSE values are **0.265** and **0.486**, overall features R-Square and RMSE values are **0.3594** and **0.4242** respectively. 

![RegressonMainFile](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_8_Regression_Main_File.png)

![ScatterPlot](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_8_ScatterPlot.png)

RMSE and R-Square: <br/>
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_8_R2_RMSE.png)



Best Correlated Features:<br/>
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_8_Best_Correlated.png)
Overall Correlated Features: <br/>
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_8_Worst_Correlated.png)




     