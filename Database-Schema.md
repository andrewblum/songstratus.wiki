## `users`
| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| username      | string     |   not null |
| album_imgage_url | string | not null |
| password_digest      | string     |   not null |
| session_token     | string     |   not null |
| created_at | datetime | not null | 
| updated_at | datetime | not null | 

## `songs`

| column name        | data type          | details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key |
| user_id     | integer | not null, foreign key |
| title      | string     |   not null |
| profile_image_url | string | not null |
| artist      | string     |   not null |
| year    | string     |   not null |
| created_at | datetime | not null | 
| updated_at | datetime | not null | 