![DB Schema](https://cdn.discordapp.com/attachments/392041428387233796/886025647330295869/unknown.png)

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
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

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, unique          |
| drinkId        | integer   | not null, unique          |
| comment        | string    | not null                  |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

* `userId` references `Users` table
* `drinkId` references `Drinks` table

## `Drinks`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| userId         | integer   | not null, unique          |
| name           | integer   | not null, unique          |
| drinkImageUrl  | string    |                           |
| description    | datetime  |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

* `userId` references `Users` table