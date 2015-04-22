**update_course.php**
This class allows the user to update a course in the database. It contains a forms that provide and interface(text-field) for the user to change the name, description, credit-hours, semester or year of a course and click the update button after making the changes.In each of these fields, the current data in the database is gotten from the URL by the $_GET method and displayed in the form to make the updating process effective and efficient.

**1st PHP Code**
The first PHP code pass the current value for semester stored in the database to the form via the URL so the user can see the current semester before selecting another option. 

**2nd PHP Code**
The second PHP code checks whether an ID has been provided into the ID field and if true, it proceeds by including the course_db class and creating an object of that class called $obj. The rest of the data that are inputted or altered in the formed by the user are requested and stored in unique variables. 

Next, the update_course() method is called on the  $obj of the course_db class with the required parameter provided. If the call is successful, the course is updated in the database and if not, an error message is displayed. 
