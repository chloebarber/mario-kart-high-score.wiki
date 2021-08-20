# Mario Kart High Score
Mario Kart High Score is an app based on the the Map My Run website that allows users to record their race times for their favorite Mario Kart courses and add comments about their race experience. Mario Kart High Score was created using Flask, React, and Redux.

(add heroku link here)

All users may:
* View six popular Mario Kart games on the home page
* View the courses of a selected game (organized by race cup)
* View comments and race records that logged-in users have added to a specific course
* View a list of all registered users
* Create an account
* Login with an existing account
* Utilize the demo account
* Return to the home page at any time to view all games

Logged-in users may:
* Create comments
* Edit or delete comments that they have written
* Add a race record
* Delete a record they have previously posted
* View their own profile, which includes their user information and a list of all comments and records that they have created site-wide

# App Structure 
## Backend
Mario Kart High Score was built using Flask, Python, and a PostgreSQL database. Backend api routes follow ReSTful conventions.

## Frontend
The frontend of Mario Kart High Score was built using Reach and Redux to allow for efficient and timely re-rendering.

# Features
## Navigation
The navigation bar remains at the top of the page even as users visit different areas of the website for easy access to the user's profile, opportunity creation, and logout options. The navigation bar also includes a link that will take the user directly to the home page.

## User Login and Signup
Users are able to register for an account, or they can log into an existing account. Certain features can only be accessed by users who are registered and logged in. Mario Kart High Score uses werkzeug.security to ensure that passwords are hashed before being stored in the database. 

## Home Page

## Find Courses by Game

## Comments

## Records

## User Profile
 
## User List

# Libraries
## Backend

## Frontend