****search_course.php****
This is a class that provides an interface between the user and the computer. This class allows the user to search any course in the database by inputting the course name. It contains a form with a single text field that the user can type in the name of the course he wants to search for and click the submit button at the end of the form when he's done typing the course name.

****PHP Code****
This code includes the course_db class and create an object of this class. The object is $myobj. It also call the search_course function in the course_db class on the $myobj and if the call is successful; it creates a table and fetch the exact row that match the user input and display the information in the table. When the call is unsuccessful, it displays an error message. 