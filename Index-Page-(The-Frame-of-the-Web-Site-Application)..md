****index.php****
Is a class that contains the frame or physical structure of the web application(Ashesi Course Repository). It is in this frame that the individual interfaces such as Edit, Delete, Search, View and Update are embedded into.

****valadate()****
Is a JavaScript function that when called on an object changes the background color of the object to either red or white depending on the specified event that was triggered.

****A table:****
The body of the HTML code contains a table that displays the header and other menu item on the website that enable easy navigation on the site. 


****1st PHP Code****
This PHP code embedded with in the first PHP tags (<?php and ?>). It includes the course_db class and create an object ot the class called $myobj. It checks whether the requested message(status massage) has been called  and if it is true, the message is displayed. 

****2st PHP Code****
This PHP code, also includes the course_db class and creates an object of this class called $myobj. It also call the view_all_courses() method on this object and if the call is successful, it displays a message and a table containing all the courses in the database. The method returns $row.
