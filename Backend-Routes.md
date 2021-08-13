## `GET /`
query database for games

## `GET game/:id`
get all courses for that game organized into cups

## `GET game/course/:id`
get course info, records, and comments for that course

* ## `POST game/course/:id/newcomment`
* ##  `PUT game/course/:id/newcomment`
* ## `DELETE game/course/:id/newcomment`
post new comment, edit or delete comment on course

## `POST game/course/:id/newrecord`
## `PUT game/course/:id/newrecord`
## `DELETE game/course/:id/newrecord`
post new record, edit or delete record on course


## `GET /user/:id`
query for user info and associated records

## `POST /user`
create new user