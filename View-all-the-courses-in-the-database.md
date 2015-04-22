**view_courses.php**
This class allows the user to view all the courses in the database at once. It provides and button the indicates (View all Courses) and when this button is clicked, and the courses in the database are displayed. 

**PHP Code:**
The php code includes the course_db class that contains the view_all_courses method and create an object of the course_db class called $myobj that is used to call the view_all_courses() method. Note, for the call to be successful, the required parameter of the view_all_courses() method have to be provided correctly. 

If the call to the view_all_courses() method is successful, all the courses available in the database are displayed in a table and if not, an error message is displayed. 