# Database Schema
## `users`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`band` | string | optional, indexed, unique
`location` | string | optional
`link` | url | optional
`about` | text | optional
`image` | file | optional
`banner` | file | optional
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `band, unique: true`
* index on `session_token, unique: true`

## `albums`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`name` | string | not null
`artist` | string | optional
`release_date` | string | not null
`genre` | string (selected from drop down) | not null
`album_art` | link | optional
`price` | integer | optional
`tags` | array | optional
`description` | text | optional
`album_credits` | array or text | optional
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `band_id`
* `band_id` references `users`

## `tracks`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null, unique to album
`link` | url | not null
`duration` | integer (seconds) | not null
`ablum_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `[:album_id, :title_id], unique: true`
* `album_id` references `albums`

## `comments`
(comments on albums)

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`album_id` | integer | not null, indexed, foreign key
`user_id` | integer | not null, indexed, foreign key
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `album_id` references `albums`
* `user_id` references `users`
* index on `album_id`
* index on `user_id`

## `collection`
(joins table, users to albums)

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`album_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `album_id` references `albums`
* `user_id` references `users`
* index on `[:album_id, :user_id], unique: true`
* likely there would also be a purchased or not purchased boolean

## `following`
(joins table, users to users)

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`follower_id` | integer | not null, indexed, foreign key
`followed_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `follower_id` references `users`
* `followed_id` references `users`
* index on `[:followed_id, :follower_id], unique: true`
