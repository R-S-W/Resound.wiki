# Welcome to the Resound wiki!


# Database Schema

## Users
| Column Name     | Datatype  | Details                   |
|-----------------|-----------|---------------------------|
| id              | Integer   | not null, primary key     |
| username        | String    | not null, indexed, unique |
| email           | String    | not null, indexed, unique |
| password_digest | String    | not null                  |
| session_token   | String    | not null, indexed, unique |
| created_at      | Timestamp | not null                  |
| updated_at      | Timestamp | not null                  |


## Songs
| Column Name | Datatype  | Details                   |
|-------------|-----------|---------------------------|
| id          | Integer   | not null, primary key     |
| name        | String    | not null, indexed, unique |
| length      | Integer   |                           |
| info        | String    |                           |
| album_id    | String    |                           |
| artist_id   | Integer   | not null, foreign key     |
| created_at  | Timestamp | not null                  |
| updated_at  | Timestamp | not null                  |

## Comments
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| content     | String   | not null              |
| user_id     | Integer  | not null, foreign_key |
| song_id     | Integer  | not null, foreign_key |



## Albums
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| name        | String   | not null              |


## Genres
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| name        | String   | not null              |


## Likes
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| author_id   | Integer  | not null, foreign_key |
| song_id     | Integer  | not null, foreign_key |
| created_at  | Timestamp | not null             |
| updated_at  | Timestamp | not null             |



## Likes-Album Ids
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| song_id     | Integer  | not null, foreign_key |
| album_id    | Integer  | not null, foreign_key |

## Genres-Album Ids
| Column Name | Datatype | Details               |
|-------------|----------|-----------------------|
| id          | Integer  | not null, primary key |
| song_id     | Integer  | not null, foreign_key |
| genre_id    | Integer  | not null, foreign_key |
