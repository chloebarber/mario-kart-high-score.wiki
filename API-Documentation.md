# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Records

* A logged in user may delete one of their own Records, removing it from the list of visible Records without causing a refresh/redirect.

  * `DELETE /api/records/:id`

## Comment

* A logged in user can Comment on a Course with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/course/:id/comment`
  * `DELETE /api/course/:id/comment`
