# Backend Routes
## HTML

| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/`       | `StaticPagesController#root`      |

## API Endpoints
### `users`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/api/users`       | returns user information      |
| `POST`                      | `/api/users`       | user sign up      |

### `session`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `POST`                      | `/api/session`       | user log in     |
| `DELETE`                      | `/api/session`       | user log out     |

### `tracks`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `GET`                      | `/api/tracks`       | returns all tracks     |
| `GET`                      | `/api/tracks/:id`       | returns a track     |

### `playlists`
| HTTP Verb          | Route      | Details                                 |
| :------------- |:-------------| :---------------------------------------|
| `POST`                      | `/api/collection/playlists`       | creates a new playlist     |
| `GET`                      | `/api/collection/playlists`       | returns a user's playlists     |
| `DELETE`                      | `/api/collection/playlists`       | deletes a user's playlist     |