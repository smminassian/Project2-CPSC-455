Overview of part-2:
This module focuses on designing and implementing a comprehensive registration and login system. The goal is to enable users to create and manage authentication sessions that facilitate their ongoing interactions with the server.

Key Features:
User Registration: Display a registration page allowing clients to input their username and password, which will be stored in a database.
User Login: Clients will utilize their registered credentials to log in, establishing a session that can be reused for a specified duration.

Learning objectives:
Server-Side Cookie Configuration: Understanding the mechanisms by which cookies create and maintain sessions.
Web Access Control via Sessions: Exploring how sessions are used for access control in web applications.

Template for registration and login:
You will be provided with sample pages and code segments essential for the registration and login system. Note that some segments are incomplete and require your completion. You must integrate elements from your previous submissions (Part 1) and replace the HTML pages and Nginx configuration.

New tools and installation requirements:
This module leverages the MongoDB database to store user data. MongoDB, a NoSQL database, stores data in a flexible BSON format and offers high throughput, essential for managing frequent user registrations and logins. 
Required Installations: MongoDB Database, and PyMongo (Python MongoDB Driver)
Use online resources to install necessary packages.

You can also use commands to check your database from your terminal. Some useful commands to check the pushed data from your database tables:

mongosh
show dbs
use user_database
db.users.find().pretty()
 

Provided files and directories:
The following files and directories are part of this project module:

project_2_template/
│
├── app.py
├── templates/
│   ├── home.html 
│   └── about.html
│   ├── register.html
│   └── login.html
│   └── secret.html
└── nginx.conf

app.py: similar to the backend that we used in part 1. We need to modify this file to add functionality for login and registration.
register.html: UI to handle registration
login.html: UI to handle login
secret.html: web page that can only be accessed with proper session

Your tasks:
Download the template provided for project 2 and replace the common files from project 1.
Install required packages for MongoDB database.
Modify the template files to build the registration and login system. Look for lines starting with the word TODO, and modify them. You need to modify these files:
app.py
templates/home.html
templates/secret.html

Rubrics for code modification: (12 points)
Modified app.py: 10 points
templates/home.html: 1 point
templates/secret.html: 1 point

Experiments, questions, and rubrics: (16 points)
After completing the missing lines, you are ready to run your server. Like the part 1, you need to run the Nginx server and backend server. You should be able to see a new home page with three new buttons referring to info, registration, and login pages if you go to http://localhost/ or https://localhost/. You should be able to register using any username and password. 
Take a screenshot of the registration page. After registration, you should be redirected to a login page. Take a screenshot of the login page. Using your username and password, you can actually login into the system and create a session. (2 points)
After login in, what page can you see? Take a screenshot of that page. (1 point)
Now open your browser’s Developer Tools. Go to your Application tab. Find your cookies. What is the value of the domain field? What are the values you can see in your security fields? (3 points)
From the same Developer Tools, what is the value of your “Expires” field of the Cookie? Why do you get that expiration time? Which code line in your app.py code is related to the expiration time that you just observed? (2 points)
Now wait for one more minute. Try to refresh the secret page now. Are you still logged in? Why? (2 points)
Use Control + C to stop your app.py code. Now, modify the app.py to make the expiration time extended to 5 minutes. Now, rerun the server again, and go to the login page, and provide the username and password. Check the session cookies from the Developer Tools again. What is the expiration time now? Is it the value you expected? (2 points) 
Now, within the 5 minutes of session duration, type https://localhost/secret_page directly in the browsers’ URL tab. What page can you see? Why? (2 points)
Wait for 5 minutes so that the Cookie's expiration time expires. Now, try to visit this secret web page again (https://localhost/secret_page). What is the output? Why? (2 points)
Make a single pdf by answering the above questions and name the file as LAST_NAME_project2.pdf.

Submission instructions:
Submit your project directory by keeping all the files similar to the provided template. Rename the directory as LAST_NAME_project2
Put your answer (LAST_NAME_project2.pdf) in the same directory.
Zip the whole directory, and upload to Canvas
