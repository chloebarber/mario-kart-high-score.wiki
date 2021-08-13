# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays Courses and ten most recent Records, as well as a navigation bar with login/signup or logout buttons.  Each Record has an update and delete button _if it belongs to the currently logged in user_.  Logged in users can Comment on the Courses on this page.

* `GET /`
* `POST /courses/:id/records`
* `DELETE /courses/:id/records`

## `/records`

This page displays a form with which a logged in user can craft a new Record, as well as a navigation bar with login/signup or logout buttons.

* `POST /records`

## `/records/:id`

This page displays individual Records with associated Courses, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the Record, this page also displays an update and delete button.  

* `GET /records/:id`
* `POST /courses/:id/records`
* `DELETE /courses/:id/records`

