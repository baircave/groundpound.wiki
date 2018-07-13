## users

| Column Name        | Data Type |  Details  |
| -------------      |:---------:| -----:|
| id                 | integer   | not null, primary key |
| username           | string    | not null, unique, indexed |
| cover_img_url      | string    | optional  |
| profile_img_url    | string    | optional  |
| password_digest    | string    | not null  |
| location           | string    | optional  |
| nickname           | string    | optional  |
| profile_url        | string    | optional, unique  |
| bio                | string    | optional  |
| session_token      | string    | not null, unique, indexed  |
| created_at         | datetime  | not null  |
| updated_at         | datetime  | not null  |

## tracks

| Column Name        | Data Type |  Details  |
| -------------      |:---------:| -----:|
| id                 | integer   | not null, primary key |
| track_url          | string    | not null, AWS hosted  |
| artist_id          | integer   | not null, foreign key  |
| description        | string    | optional  |
| artwork_img_url    | string    | optional  |
| download_url       | string    | optional  |
| title              | string    | not null, indexed  |
| created_at         | datetime  | not null  |
| updated_at         | datetime  | not null  |

## comments 

| Column Name        | Data Type |  Details  |
| -------------      |:---------:| -----:|
| id                 | integer   | not null, primary key |
| author_id          | integer   | not null, foreign key |
| track_id           | integer   | not null, foreign key  |
| parent_comment_id  | integer   | optional, foreign key  |
| body               | string    | not null  |
| created_at         | datetime  | not null  |
| updated_at         | datetime  | not null  |