![DB Schema](https://cdn.discordapp.com/attachments/886336420552269847/889307381379522610/schema.PNG)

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

## `Checkins`

| column name    | data type    | details                   |
|----------------|--------------|---------------------------|
| id             | integer      | not null, primary key     |
| userId         | integer      | not null                  |
| drinkId        | integer      | not null                  |
| servingStyle   | string       |                           |
| rating         | numeric(2,1) | not null                  |
| comment        | string       |                           |
| createdAt      | datetime     | not null                  |
| updatedAt      | datetime     | not null                  |

* `userId` references `Users` table
* `drinkId` references `Drinks` table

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