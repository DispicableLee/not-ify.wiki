# Back-End Routes

## HTML
* `GET /` - `StaticPageController#FrontendIndex`

## API Endpoints

### `User`
* `POST /api/users` - creates a user/sign-up
* `GET /api/users/:id` - gets one user
* `PATCH /api/users/:id` - updates a user
* `DELETE /api/users/:id` - deletes a user

### `Session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `Track`
* `POST - /api/tracks` - creates a track
* `GET - /api/tracks` - gets all tracks

### `Playlist`
* `POST /api/playlists/` - create a playlist
* `GET /api/playlists/` - get all playlists
* `GET /api/playlists/:id` - get one playlist
* `PATCH /api/playlists/:id` - updates a playlist
* `DELETE /api/playlists/:id` - deletes a playlist

### `Likes`
* `POST /api/likes` - create a like
* `DELETE /api/likes` - remove a like



