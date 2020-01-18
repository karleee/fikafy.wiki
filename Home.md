# Database Schema

## `users`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key       |
| `username`                | string        | not null, indexed, unique   |
| `email`                   | string        | not null, indexed, unique   |
| `password_digest`         | string        | not null                    |
| `session_token`           | string        | not null, indexed, unique   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `bands`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key       |
| `name`                    | string        | not null, indexed, unique   |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `name, unique: true`

## `albums`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key          |
| `title`                   | string        | not null, indexed, unique      |
| `yr`                      | integer       | not null                       |
| `band_id`                 | integer       | not null, index, foreign key   |
| `created_at` .            | datetime      | not null                       |
| `updated_at` .            | datetime      | not null                       |

* index on `title, unique: true`

## `tracks`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key       |
| `title`                   | string        | not null, indexed, unique   |
| `album_id`                | integer       | not null                    |
| `ord`                     | integer       | not null                    |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `title, unique: true`
> The `ord` is the track no. on the album (i.e. track no. 1 out of 15 in an album)

## `playlists`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key       |
| `title`                   | string        | not null, indexed, unique   |
| `user_id`                 | integer       | not null                    |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |

* index on `title, unique: true`

## `likes`

| Name          | Datatype      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `id`                      | integer       | not null, primary key       |
| `user_id`                 | integer       | not null                    |
| `track_id`                | integer       | not null                    |
| `created_at` .            | datetime      | not null                    |
| `updated_at` .            | datetime      | not null                    |