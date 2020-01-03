# Backend Routes

## HTML

* `GET` / `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - for artist Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `albums`
* `GET /api/album` - returns relevant albums (filtered by data/params), for artist Search feature
* `GET /api/albums/:id` - returns album
* `POST /api/albums` - creates a album
* `PATCH /api/albums/:id` - edit a album
* `DELETE /api/albums/:id` - remove a album

### `tracks`
* `GET /api/track` - returns relevant tracks (filtered by data/params), for artist Search feature
* `GET /api/tracks/:id` - returns track
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edit a track
* `DELETE /api/tracks/:id` - remove a track

### `collection`
* POST /api/albums/:album_id/collects - add ablum to collection
* DELETE /api/albums/:album_id/collects - remove ablum from collection

### `followed`
* POST /api/users/:users_id/follows - add user/band to followed
* DELETE /api/users/:users_id/follows - remove user/band from followed

### `comments`
* POST /api/albums/:album_id/comments - add comment album
* DELETE /api/albums/:album_id/comments - remove comment from album