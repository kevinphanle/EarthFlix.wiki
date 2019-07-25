# Database Schema


## users
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
| id            | integer  |  not null, primary key
| email  | string  | not null, indexed, unique
|password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| modified_at | datetime | not null |

index on email, unique: true

index on session_token, unique: true

## videos
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
| id            | integer  |  not null, primary key | 
| video_url  | string  | not null, unique | 
| type | string | not null |
| name | string | not null | 
| description | string | not null |
|thumbnail_url | string | not null |
| duration | integer | not null |
| created_at | datetime | not null |
| modified_at | datetime | not null |

type can be MOVIE or SHOW

index on show_id

index on video_url, unique: true

## show_videos
|Column Name | Date Type | Details |
| ---------- | --------- | ------- |
| id | integer | not null, primary key |
| show_id | integer | not null |
| video_id | integer | not null |

joins tables between videos and show 

## shows 
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
| id | integer| not null, primary key |
| title | string | not null |
| year | integer | not null |
| rating | float | not null |
|created_at | datetime | not null |
| modified_at | datetime | not null |

## movies
| Column Name | Data Type | Details |
| ---------- | ---------- | ------- |
| id  | integer | not null, primary key |
| video_id | integer | not null |
| name | string | not null |
| created_at | datetime | not null |
| modified_at | datetime | not null |

## genres
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
| id | integer | not null, primary key| 
| name | string | not null | 
|created_at | datetime | not null |
| modified_at | datetime | not null |

## video_genres
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
|id | integer | not null, primary key |
| video_id | integer | not null, indexed | 
| genre_id | integer | not null, indexed |
| created_at | datetime | not null | 
| modified_at | datetime | not null |

joins table on video and genres

index on show_id

index on genre_id

## myList_videos
| Column Name    | Data Type     | Details |
| ------------- | ------------- |---------|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed |
| video_id | integer | not null, indexed |
|created_at | datetime | not null | 
| modified_at | datetime | not null |

joins table on user and videos

index on user_id

index on video_id