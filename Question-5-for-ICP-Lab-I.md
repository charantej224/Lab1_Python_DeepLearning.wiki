# ICP Lab-I 
## Q.5) Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features <br/> a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) <br/> b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.<br/>
Solution: In **StringOperations** class, we declared a method with name **longest_subtring** which accepts only one argument i.e., input and performs the operation to find the longest sub string as follows.</br>

**Step 1**: Declaring char_list, temp_string, longest_substring as empty.<br/>
**Step 2**: Read the input string char by char then check whether char is presented in the char_list or not. <br/>
       (A) **if char is Presented**, first clear the **char_list()** because of second time occurrence of sub string.After that, check the length of longest_stubstring is less than temp_string. If so,assign temp_string to longest_substring and make temp_string as empty(for strong next longest substring in the input if available).<br/>  (B) **If char not presented**, append the char to char_list and at the same time add the same character to temp_string.<br/>
**Step 3**: The above process will continue till end of the last character presented in the given input.<br/>
     