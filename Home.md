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


# Sample State
## For Song Page
```
{
    entities:{
        users:{
            1: {
                id:1,
                username:'RayWu1',
                email: 'hello@gmail.com',
            }
        },
        songs:{
            1: {
                id:1,
                name: 'My First Song',
                length: 129,
                info: 'Man, this song is fire.  Hope you all enjoy!',
                album_id: 'The 2nd Album',
                artist_id:1
            }
        },
        comments:{
            2: {
                id:1,
                content:'Cool song!',
                user_id:2
	    },
	    3:{
                id:2
                content: 'THIS IS TRASH',
                user_id:3
            }
        },
        albums:{
	    1:{
		id:1,
		name: 'The 2nd Album'
	    }
	},
	genres:{
	    5: {
		id: 5,
		name: 'Future Retro'
	    }
	}
    },
    ui:{
	comment_modal:true/false,
	searchbar_modal: true/false

	},
    errors:{
	login: ['Please try again, invalid login'],
	comment:['Your comment cannot be empty or whitespace'],
    },
    session: {currentUserId: 67}
}
```




