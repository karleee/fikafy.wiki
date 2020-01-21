## Frontend Routes
The components are organized as follows:
* Root
  * App
    * NavBar
    * Main Component
    * Footer (or TrackPlayer)

The following routes, defined in App, will render components between `NavBar` and `Footer`.

| Routes        | Rendered Component           |
| :------------- | :-------------|
| `/`      | `Splash` |
| `/login`      | `SessionForm`      |
| `/signup` | `SessionForm`      |
| `/home` | `HomeIndex`      |
| `/settings/account` | `AccountIndex`      |
| `/browse/genres` | `GenresIndex`      |
| `/browse/podcasts` | `PodcastsIndex`      |
| `/browse/charts` | `ChartsIndex`      |
| `/browse/new-releases` | `NewReleasesIndex`      |
| `/browse/discover` | `DiscoverIndex`      |
| `/browse/concerts` | `ConcertsIndex`      |
| `/collection/playlists` | `PlaylistsIndex`      |
| `/collection/tracks` | `TracksIndex`      |
| `/collection/albums` | `AlbumsIndex`      |
| `/collection/artists` | `ArtistsIndex`      |
| `/playlist/:playlist_id` | `Playlist`      |
| `/search` | `SearchIndex`      |
| `/search/results` | `SearchResultsIndex`      |
| `/artist/:artist_id` | `Artist`      |
| `/album/:album_id` | `Album`      |
| `/user/:user_id` | `User`      |