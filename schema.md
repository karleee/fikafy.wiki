# Database Schema

## `users`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key       |
| `username`                | string        | not null, indexed, unique   |
| `email`                   | string        | not null, indexed, unique   |
| `nickname`                   | string        | not null   |
| `birthday`                   | date        | not null   |
| `gender`                   | string        | not null   |
| `share_verification`                   | string        | not null   |
| `robot_verification`                   | string        | not null   |
| `img_url`                    | string        | not null   |
| `password_digest`         | string        | not null                    |
| `session_token`           | string        | not null, indexed, unique   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `artists`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key       |
| `name`                    | string        | not null, indexed, unique   |
| `img_url`                    | string        | not null   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `name, unique: true`

## `albums`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key            |
| `title`                   | string        | not null        |
| `yr`                      | integer       | not null                         |
| `artist_id`                 | integer       | not null, indexed, foreign key   |
| `img_url`                 | string       | not null   |
| `created_at` .            | datetime      | not null                         |
| `updated_at` .            | datetime      | not null                         |

* index on `artist_id`

## `tracks`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `title`                   | string        | not null     |
| `album_id`                | integer       | not null, indexed, foreign key |
| `artist_id`                | integer       | not null, indexed, foreign key |
| `ord`                     | integer       | not null                       |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `album_id`
* index on `artist_id`
> The `ord` is the track no. on the album (i.e. track no. 1 out of 15 in an album)


> The track thumbnail image is based on the corresponding album's thumbnail image

## `playlists`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `title`                   | string        | not null      |
| `user_id`                 | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `user_id`
> The same user may have playlists with identical titles

## `playlistTracks`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `playlist_id`                 | integer       | not null, indexed, foreign key |
| `track_id`                | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `[:track_id, :playlist_id], unique: true`

## `likedArtists`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `user_id`                 | integer       | not null, indexed, foreign key |
| `artist_id`                | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `[:user_id, :artist_id], unique: true`

## `likedAlbums`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `user_id`                 | integer       | not null, indexed, foreign key |
| `album_id`                | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `[:user_id, :album_id], unique: true`

## `likedPlaylists`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `playlist_id`                 | integer       | not null, indexed, foreign key |
| `user_id`                | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `[:user_id, :playlist_id], unique: true`

## `followers`

| Name          | Datatype      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `id`                      | integer       | not null, primary key          |
| `follower_id`                 | integer       | not null, indexed, foreign key |
| `followee_id`                | integer       | not null, indexed, foreign key |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `[:follower_id, :followee_id], unique: true`
> The `follower` is the user who initiated the follow request

> The `folowee` is the user who is being followed