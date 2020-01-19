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
| `/dashboard` | `Profile`      |
| `/settings/account` | `Account`      |
| `/collection/playlists` | `PlaylistsIndex`      |
| `/playlist/:playlist_id` | `Playlist`      |
| `/search` | `Search`      |
| `/artist/:artist_id` | `Artist`      |
| `/album/:album_id` | `Album`      |