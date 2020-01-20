# Backend Routes
## HTML

| HTTP Verb          | Route      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `GET`                      | `/`       | `StaticPagesController#root`      |

## API Endpoints
## `users`
| HTTP Verb          | Route      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `GET`                      | `/api/users`       | returns user information      |
| `POST`                      | `/api/users`       | user sign up      |

## `session`
| HTTP Verb          | Route      | Details                                 |
| ------------- |:-------------:| ---------------------------------------:|
| `POST`                      | `/api/session`       | user log in     |
| `DELETE`                      | `/api/session`       | user log out     |