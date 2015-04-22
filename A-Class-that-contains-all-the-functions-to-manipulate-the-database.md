****course_db.php****
This class contains all the functions to manipulate the database. The add, edit, update, search, delete and view functions are all stored in this class and they are called from in this class. 

**include_once("adb.php")**
This statement includes the parent class or authorizes the course_db Class to access the database via the abd Class which contains all the functionality to connect directly to the database and access it. 

****Functions:****
**add_course()**
Is a function that takes five parameters, namely;($course_nm, $descript, $credit_hr, $semes, $year) and add a course to the database if and only if all these parameters are specified and satisfied the requirement.

**delete_course()**
Is a function that takes one parameter($course_id) and deletes a course from the database provided the $course_id inputted by the user matches a course_id in the database.

**search_course()** 
Is a function that takes one parameter($course_nm) and return the ID, Name, Description, Credit Hours, Semester and Year of a course provided the name of the course inputted by the user into the form field is the same as the course_name in the database.

**view_all_courses()**
Is a function that takes no parameter. When correctly written with respect to the SQL Syntax and called, it selects and returns the details of all courses in the database.

**update_course()**
Is a function that takes six parameters ($cid, $course_nm, $descript, $credit_hr, $semes, $year) and update a course in the database by setting the following inputs. This is done where the $cid, inputted by the user is the same as the course id in the database. The function returns the updated course. 