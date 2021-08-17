![](https://i.imgur.com/bikR5Vr.png)

## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Users ![](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| username      | varchar   |  not nullable, unique |
| email         | string    |  not nullable, unique |
| password      | varchar   |  not nullable         |
| character_pfp | enum      |  not nullable         |
| bio           | text      |  not nullable         |
| country_code  | integer   |                       |



## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Records ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id       | integer   |  not nullable, foreign key         |
| course_id     | integer   |  not nullable, foreign key         |
| time          | integer   |  not nullable         |
| character     | enum    |  not nullable         |

* `user_id` references `Users` table
* `course_id` references `Courses` table
* `Users` can have many `Records`

## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Courses ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| name          | string    |  not nullable         |
| description   | string    |  not nullable         |
| splash_image    | string    |  not nullable         |
| map_img       | string    |  not nullable         |
| game_id       | integer   |  not nullable         |
| cup           | integer   |  not nullable         |
| cup_order     | integer   |  not nullable         |
* `game` references the `Games` table
* `Courses` have many `Records`


## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Games ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| game_name     | string    |  not nullable         |
| description   | string    |  not nullable         |
| splash_image    | string    |  not nullable         |



## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Comments ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id          | integer    |  not nullable         |
| course_id   | integer    |  not nullable         |
| content      | string       |  not nullable         |
* `user_id` references `Users` table
* `course_id` references `Courses` table
* `Courses` can have many `Comments`

## ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464) Friends ![supermariowalkright](https://emojis.slackmojis.com/emojis/images/1618527464/30424/donkey-kong-jr.gif?1618527464)
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | serial    |  primary key          |
| user_id          | integer    |  not nullable         |
| friend_id   | integer    |  not nullable         |
| pending_request      | boolean       |           |
* `user_id` references `Users` table
* `friend_id` references `Users` table