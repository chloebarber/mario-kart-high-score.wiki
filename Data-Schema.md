![](https://i.imgur.com/bikR5Vr.png)

## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Users 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| username      | varchar   |  not nullable, unique |
| email         | string    |  not nullable, unique |
| password      | varchar   |  not nullable         |
| character_pfp | enum      |  not nullable         |
| bio           | text      |  not nullable         |
| country_code  | integer       |                       |



## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Records 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id          | integer    |  not nullable, foreign key         |
| course_id   | integer    |  not nullable         |
| time      | integer       |  not nullable         |
| character           | string       |    not nullable                   |

* `user_id` references `Users` table
* `course_id` references `Courses` table
* `Users` can have many `Records`

## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Courses 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| name          | string    |  not nullable         |
| description   | string    |  not nullable         |
| splash_img    | string    |  not nullable         |
| map_img       | string    |  not nullable         |
| distance      | integer       |  not nullable         |
| cup           | integer       |  not nullable         |
| cup_order     | integer       |  not nullable         |
* `Courses` have many `Records`


## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Cups 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| cup_name          | string    |  not nullable         |
* `cup_name` references `Courses` table


## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Comments 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id          | integer    |  not nullable         |
| course_id   | integer    |  not nullable         |
| content      | string       |  not nullable         |
* `user_id` references `Users` table
* `course_id` references `Courses` table
* `Courses` can have many `Comments`

## ![supermariowalkright](https://github.com/snipe/awesome-emoji/blob/master/gaming/mario/supermariowalkright.gif?raw=true) Friends 
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id          | integer    |  not nullable         |
| friend_id   | integer    |  not nullable         |
| pending_request      | boolean       |           |
* `user_id` references `Users` table
* `friend_id` references `Users` table