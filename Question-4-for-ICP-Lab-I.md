# ICP Lab-I 


## Q.4)Go  to https://scikit-learn.org/stable/modules/clustering.html#clustering and fetch comparison of the clustering algorithms in scikit-learn.<br/> Hint: Use BeautifulSoup package.


**Web scrapping Clustering**

![Webscraping_Clustering](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_4_Webscrape_Clustering.png)

**Web Scrapping Reading**
![Webscraping Reading](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_4_Webreader.png)

**Results** 
![Results](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_4_Results.png)

## **Earlier Question**
## Q.4) Go to https://www.umkc.edu/calendar/ and fetch the calendar of events of current month and store it into the file in the same format.<br/> (Eg: Date,Time,Event,Location)<br/> Hint:Use BeautifulSoup package. <br/>

Solution: In **StringOperations** class, we declared a method with name **longest_subtring** which accepts only one argument i.e., input and performs the operation to find the longest sub string as follows.</br>

**Step 1**: Declaring char_list, temp_string, longest_substring as empty.<br/>
**Step 2**: Read the input string char by char then check whether char is presented in the char_list or not. <br/>
       (A) **if char is Presented**, first clear the **char_list()** because of second time occurrence of sub string.After that, check the length of longest_stubstring is less than temp_string. If so,assign temp_string to longest_substring and make temp_string as empty(for strong next longest substring in the input if available).<br/>  (B) **If char not presented**, append the char to char_list and at the same time add the same character to temp_string.<br/>
**Step 3**: The above process will continue till end of the last character presented in the given input.<br/>
     