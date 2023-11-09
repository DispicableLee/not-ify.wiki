# `users`




column name | data type | details
----------------- | -------- | ------------------------
`id`              | bigint   | not_null, primary_key
`username`        | string   | not_null, indexed, unique
`email`           | string   | not_null, indexed, unique
`session_token`   | string   | not_null, indexed, unique
`password_digest` | string   | not_null
`bio`             | text     | 
`created_at`      | datetime | not_null
`updated_at`      | datetime | not_null
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :tracks`
* `has_many :playlists`




# `tracks`


column name      | data type | details
-------------    | --------  | -----------
`id`             | bigint    | not_null, primary Key
`uploader_id`    | integer   | not_null, indexed, foreign_key
`playlists`      | array     | indexed, foreign_key
`album_id`       | integer   | indexed, foreign_key
`name`           | string    | not_null, indexed
`url`            | string    | not_null
`created_at`     | datetime  | not_null
`updated_at`     | datetime  | not_null
* index on `uploader_id`
* index on `playlist_id`
* index on `album_id`
* `uploader_id` references `users`
* `playlist_id` references `playlists`
* `album_id` references `albums`
* `belongs_to :uploader`
* `belongs_to :album`
* `has_many :likes` as `likable`
 



# `playlists`


column name       | data type| details
----------------- | -------- | --
`id`              | bigint   | not_null, primary_key
`name`            | string   | not_null, indexed, unique
`uploader_id`     | integer  | not_null, indexed, foreign_key
`description`     | text     |  
`created_at`      | datetime | not_null
`updated_at`      | datetime | not_null
* index on `name`
* index on `uploader_id`
* `user_id` references `users`
* `Belongs_to: user`
* `has_many tracks`
* `has_many :likes` as `likable`

# `albums`
column name   | data type | details
-----------   | --------- | --------
`id`          | bigint    | not_null, primary key
`uploader_id` | integer   | not_null, indexed, foreign_key
`title`       | string    | not_null, indexed, unique
`created_at`      | datetime | not_null
`updated_at`      | datetime | not_null
* index on uploader_id
* `uploader_id references :users`
*`has_many :tracks`



# `likes`

column name    | datatype | details
-------------- | -------- | ---------
`id`           | bigint   | not_null, primary_key
`user_id`      | integer  | not_null, indexed, foreign_key
`likable_type` | string   | not_null, indexed
`likable_id`   | integer  | not_null, indexed
`created_at`   | datetime | not_null
`updated_at`   | datetime | not_null
* `belongs_to :likable, polymorphic: true`
* `belongs_to :user`
* `likable_id` references `likable`
* `user_id` references `users`


