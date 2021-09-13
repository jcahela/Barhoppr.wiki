![DB Schema](https://cdn.discordapp.com/attachments/886336420552269847/887013394270527508/unknown.png)

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| firstname      | string    | not null                  |
| lastname       | string    | not null                  |
| username       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| profilePicture | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `Friendships`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user1          | integer   | not null                  |
| user2          | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

* `user1` references `Users` table
* `user2` references `Users` table

## `Checkins`

| column name    | data type    | details                   |
|----------------|--------------|---------------------------|
| id             | integer      | not null, primary key     |
| userId         | integer      | not null                  |
| drinkId        | integer      | not null                  |
| servingStyleId | integer      |                           |
| rating         | numeric(2,1) | not null                  |
| comment        | string       |                           |
| createdAt      | datetime     | not null                  |
| updatedAt      | datetime     | not null                  |

* `userId` references `Users` table
* `drinkId` references `Drinks` table
* `servingStyleId` references `ServingStyle` table

## `ServingStyles`

| column name    | data type    | details                   |
|----------------|--------------|---------------------------|
| id             | integer      | not null, primary key     |
| servingStyle   | string       | not null                  |

## `Drinks`

| column name    | data type   | details                   |
|----------------|-------------|---------------------------|
| id             | integer     | not null, primary key     |
| name           | integer     | not null, unique          |
| drinkImageUrl  | string      |                           |
| abv            | numeric(2,1)|                           |
| description    | datetime    |                           |
| createdAt      | datetime    | not null                  |
| updatedAt      | datetime    | not null                  |