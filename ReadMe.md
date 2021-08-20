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
The navigation bar remains at the top of the page even as users visit different areas of the website for easy access to the user's profile, `All Users` link, and logout options. The navigation bar also includes a link that will take the user directly to the home page.

## User Login and Signup
Users are able to register for an account, or they can log into an existing account. Certain features can only be accessed by users who are registered and logged in. Mario Kart High Score uses werkzeug.security to ensure that passwords are hashed before being stored in the database. 

## Home Page
The home page displays six popular Mario Kart games, and each individual game on the home page links to a list of 16 courses available in that game.

## Find Courses by Game
Each individual game page displays 16 courses included with that game, organized by race cup (e.g., Mushroom, Flower, Star, Special). Each course in an individual game links to a course page, which displays details about that specific course and the comments and records connected to that course.

## Course Pages
Each course page displays a promo image for the course, an image of the course track, and a description of the course. The course page also displays comments and records added by registered users, and logged-in users can add/update/delete comments and add/delete records on the individual course page.

## Comments
Logged-in users are authorized to create, update, and delete comments on courses. The comment form can be found on the individual course page.

## Records
Logged-in users are authorized to create and delete records on courses. The record form can be found on the individual course page.

## User Profile
Logged-in users may view their username, character profile image, comments they have written and records they have posted on their profile page.

## User List
The `All Users` link in the navigation bar allows users to view all registered users.

## Footer
The footer remains at the bottom of the page even as users navigate from page to page. The footer includes links to the developers' LinkedIn and GitHub profiles pages, a link to the project's GitHub repository, and an acknowledgement of the Super MarioKart Wiki.

# Libraries
## Backend

## Frontend