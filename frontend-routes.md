## Frontend Routes
The components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between `NavBar` and `Footer`.

| Routes        | Rendered Component           |
| ------------- | -------------:|
| `/`      | `Splash` |
| `/login`      | `SessionForm`      |
| `/signup` | `SessionForm`      |
| `/users/:user_id` | `Profile`      |
| `/users/:user_id/account` | `Account`      |
| `/collection/playlists` | `PlaylistsIndex`      |
| `/playlists/:playlist_id` | `Playlist`      |
| `/search` | `Search`      |