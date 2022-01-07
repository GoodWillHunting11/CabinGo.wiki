# `Users`
| column name | data type | details |
|-------------|-----------|---------|
| id | integer | not null, primary key |
| username | varchar(30) | not null, indexed, unique, max 30 characters |
| email | varchar(256) | not null, indexed, unique, max 256 characters |
| hashedPassword | binary string | not null |
| createdAt | timestamp | not null, default value of now()|
| updatedAt | timestamp | not null, default value of now() |
* index on `email, unique:true`
* index on `username, unique:true`

# `Spots`
| column name  | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| userId       | integer      | not null, foreign key |
| address      | varchar(255) | not null              |
| city         | varchar(255) | not null              |
| state        | varchar(50)  | not null              |
| country      | varchar(50)  | not null              |
| title        | varchar(100) | not null              |
| description  | text         | not null              |
| costPerNight | integer      | not null              |
| guests       | integer      | not null              |
| beds         | integer      | not null              |
| baths        | integer      | not null              |
| zipCode      | integer      | not null              |
| createdAt    | timestamp    | not null              |
| updatedAt    | timestamp    | not null              |
* `userId` references `Users` table
* `amenitiesId` references `Amenities` table

# `Reviews`
| column name | data type  | details                |
|-------------|------------|------------------------|
| id          | integer    | not null, primary key  |
| userId      | integer    | not null, foreign key  |
| spotId      | integer    | not null, foreign key  |
| rating      | integer    |                        |
| review      | text       |                        |
| createdAt   | timestamp  | not null               |
| updatedAt   | timestamp  | not null               |
* `userId` references `Users` table
* `spotId` references `Spots` table

# `Bookings`
| column_name | data_type | details               |   |   |
|-------------|-----------|-----------------------|---|---|
| id          | integer   | not null, primary key |   |   |
| spotId       | integer   | not null, foreign key |   |   |
| userId      | integer   | not null, foreign key |   |   |
| startDate   | datetime  | not null              |   |   |
| endDate     | datetime  | not null              |   |   |
| createdAt   | timestamp | not null              |   |   |
| updatedAt   | timestamp | not null              |   |   |
* `spotId` references `Spots` table
* `userId` references `Users` table

# `Amenities`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| spotId      | integer   | not null, foreign key |
| parking     | boolean   | not null              |
| wifi        | boolean   | not null              |
| pets        | boolean   | not null              |
| hotTub      | boolean   | not null              |
| boardGames  | boolean   | not null              |
| kitchen     | boolean   | not null              |
| fireplace   | boolean   | not null              |
| BBQgrill    | boolean   | not null              |
* `spotId` references `Spots` table

# `Images`
| column_name | data_type    | details               |   |   |
|-------------|--------------|-----------------------|---|---|
| id          | integer      | not null, primary key |   |   |
| spotId       | integer      | not null, foreign key |   |   |
| url         | varchar(255) | not null              |   |   |
| createdAt   | timestamp    | not null              |   |   |
| updatedAt   | timestamp    | not null              |   |   |
* `spotId` references `Spots` table


