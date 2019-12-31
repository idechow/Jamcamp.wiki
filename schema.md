# Database Schema
## `users`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`band` | string | optional, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username, unique: true`
* index on `email, unique: true`
* index on `band, unique: true`
* index on `session_token, unique: true`

## `album`
**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`band_id` | integer | optional or not null (haven't decided)
`artist` | string | not null
`album` | string | not null
`release_date` | string | not null
`genre` | string (selected from drop down) | not null
`album_art` | link | optional
`price` | integer | optional
`tags` | array | optional
`description` | text | optional
`album_credits | array | optional
`created_at` | datetime | not null
`updated_at` | datetime | not null

* band_id references users

