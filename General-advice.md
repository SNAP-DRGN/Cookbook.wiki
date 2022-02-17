## General advice for planning and putting a prosopographical dataset online

The first task is to put your prosopography online, with stable URIs for as many entities as you can identify (person, name, source etc.). You need to be able to point to (e.g.) http://www.example.com/person/1234567 and reliably/persistently find here your record about (e.g.) Procopius. This may be no more than an HTML page intended for human consumption. Getting this far can be done in many ways, for example:
 
1. A relational database linked to web pages. For example, if you have a MySQL database with columns for id, name, date, place of birth, occupation etc, you might write a PHP script which connects to the database and creates an HTML page. So the URL http://www.example.com/persondatabase/query.php?ID=53 would look up the ID for person 53 and create a dynamic web page about her. Turning that persondatabase/query.php?ID=53 into a “cool URI” such as www.example.com/person/53 would be done using rewrites in your web server.
2. Generate a set of static HTML web pages (e.g. from a relational or graph database, a corpus of TEI XML files), one for each person, from your data, and put them on a web server.
3. Use an instance of a Content Management System (eg Drupal) and use a structured template for managing the components of your data.
 
Ask your local IT support or DH unit for more ideas.
