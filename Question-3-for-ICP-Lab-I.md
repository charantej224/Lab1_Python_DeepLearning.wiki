# ICP Lab-I 
## Q.3)     3) Write a python program to create any one of the following management systems. <br/>
1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee,   Passenger etc.)<br/>
2. Library Management System(eg: Student, Book, Faculty, Department etc.)<br/>

Solution: In **StringOperations** class, we declared a method with name **longest_subtring** which accepts only one argument i.e., input and performs the operation to find the longest sub string as follows.</br>

**Step 1**: Declaring char_list, temp_string, longest_substring as empty.<br/>
**Step 2**: Read the input string char by char then check whether char is presented in the char_list or not. <br/>
       (A) **if char is Presented**, first clear the **char_list()** because of second time occurrence of sub string.After that, check the length of longest_stubstring is less than temp_string. If so,assign temp_string to longest_substring and make temp_string as empty(for strong next longest substring in the input if available).<br/>  (B) **If char not presented**, append the char to char_list and at the same time add the same character to temp_string.<br/>
**Step 3**: The above process will continue till end of the last character presented in the given input.<br/>
     