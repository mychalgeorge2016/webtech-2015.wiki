****delete_course.php****
Is a class that provide the interface between the user and the computer and allows the uses to delete a course from the database by specifying a course name and id. 

**A form:**
This class contains a forms that allows the user to input the name of the course and the course_id. At the end of the form is a button with the inscription Delete Course, and when this button is clicked, the course is deleted from the database. 

**PHP code:**
The php section which is embedded with in the tags (<?php and ?>) checks whether the user has entered or provided a course_id in the form field. If isset() is true, it means that the user has provided an id; and the name inputted by the user in the form field is requested by the &_REQUEST() method and stored in specified variables.

****Methods:****
**include():** The include method is called and given a parameter(course_db.php), in this case the name of the class that stores the function responsible for adding a course to the database.

**$myobj:**
Is an object of the course_db class that is created and used to call the function responsible for adding a course to the database.

**if(!$myobj->delete_course($course_id)):**
Verifies whether delete_course function has been successful called with the given parameter and displays an error message if the call is unsuccessful or delete the course from the database if the call was successful.



