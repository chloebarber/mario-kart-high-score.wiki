![](https://i.imgur.com/Llh4xuY.png)

## `Users`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | int   | not null, primary key |
| username      | varchar    | not null              |
| email         | string   | not null|
| password      | varchar   | not null|
| created_at    | timestamp  | not null              |
| character_pfp | enum  | not null              |
| country_code  | int  | not null              |
| bio           | text  | not null              |

* `userId` references `users` table


## Courses
| column name   | data type | details               |
|---------------|-----------|-----------------------|