# ICP Lab-I 
## Q.2) Suppose you have a list of tuples as follows:<br/>  [( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))].<br/> Create a dictionary with keys as names and values as list of (subjects, marks) in sorted order.<br/>John : [(‘Physics’, 80), (‘Science’, 95)] <br/> Daniel : [ (’History’, 75), (‘Science’, 90)] <br/> Mark : [ (‘Maths’, 100), (‘Social’, 95)]

## Solution:  

**Step 1**: Created a **student_marks** list which is having six tuples with key values, john, Daniel and Mark; Created another variable for dictionary with name **sorted_marks_directory**<br/>
**Step 2**: Retrieve,each tuple from  the **student_marks** and check <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(A)** Key is not presented in the **sorted_marks_directory** then add value of the tuple to the corresponding key value. This step will perform only once for unique key value<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(B)** Key is  presented in the **sorted_marks_directory** then add value of the tuple to the corresponding key value. <br/>
**Step 3**: Step 1 and Step 2 will perform till the last tuple presented in the **student_marks** list.<br/>
**Step 4**: Retrieve and store the elements in sorted order using sorted method based on key values.

Main File:<br/> 
![](https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_2_Main_File_tuple_sort.png <br/> Functionality File) <br/> ![] https://github.com/charantej224/Lab1_Python_DeepLearning/blob/master/ScreenShots/ICP_Q_1/Q_2_Sorted_tuple_function.png



## Output:<br/>
John : [(‘Physics’, 80), (‘Science’, 95)] <br/> Daniel : [ (’History’, 75), (‘Science’, 90)] <br/> Mark : [ (‘Maths’, 100), (‘Social’, 95)]


