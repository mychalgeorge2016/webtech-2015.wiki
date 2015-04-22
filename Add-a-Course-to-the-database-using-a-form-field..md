# add_course.php

# A Link
A link that takes you back to the Home Page when clicked.

# A form:
An html form that provide the user a interface to input the name, description, credit hours, semester and year of a new course they want to add to the database. It has a submit bottom at the end the the inscription Add Course on it and when clicked, it submit the form and send the form data to the database using the Get method. 

# PHP section:
The php section which is embedded with in the (<?php and ?>) checks whether the user has entered a name in the form field. If isset() is true, all the other data inputted by the user in the form field is requested by the &_REQUEST() method and stored in specified variables. 

# Methods:
include()
The include method is called and given a parameter(course_db.php), in this case the name of the class that stores the function responsible for adding a course to the database. 

# $obj
Is an object of the course_db class that is created and used to call the function responsible for adding a course to the database. 

# if(!$obj->add_course($course_nm, $course_descript, $credit_hr, $semes, $course_year))
Verifies whether add_course function has been successful called with the given parameters and displays an error message if the call is unsuccessful or add the course to the database if the call was successful. 

# Function:
**validate()**
Is a javaScript function that displays and alert pop up and changes the background color of the object to red when the if condition true or maintain d default color if false. This function executes when a specified event (onClick, onmousehover etc.) is triggered.  