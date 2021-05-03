# User-facing routes

### **/login**
#### Log in page
* This page displays a log in page
* GET /login
* POST /login

### **/signup**
#### Sign up page
* This page displays a signup form
* GET /signup
* POST /signup

### **/**
#### Homepage
* This page displays a navbar with login/signup, profile page link, and 5 popular shelves. 
* GET /
* GET /comics/user/:id

### **/comics**
#### All Comics
* This page displays all comics with search functions that order comics by different categories.

### **/comics/:id**
#### Individual Comic Page
* This page displays specific comics by id, it will display reviews and add options to add the specific comic to the user's comic-shelf and read list.

### **/user/:id**
#### User's profile page
* This page displays the user's information, their personal comic-shelves (stretch: display user's friends)

