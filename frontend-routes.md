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
| `/home` | `HomeIndex`, `HomeIndexItem`      |
| `/browse/genres` | `GenresIndex`, `GenresIndexItem`      |
| `/browse/podcasts` | `PodcastsIndex`, `PodcastsIndexItem`      |
| `/browse/charts` | `ChartsIndex`, `ChartsIndexItem`      |
| `/browse/new-releases` | `NewReleasesIndex`, `NewReleasesIndexItem`      |
| `/browse/discover` | `DiscoverIndex`, `DiscoverIndexItem`      |
| `/browse/concerts` | `ConcertsIndex`, `ConcertsIndexItem`      |
| `/radio` | `RadioIndex`, `RadioIndexItem`      |
| `/collection/playlists` | `PlaylistsIndex`, `PlaylistsIndexItem`      |
| `/collection/tracks` | `TracksIndex`, `TracksIndexItem`      |
| `/collection/albums` | `AlbumsIndex`, `AlbumsIndexItem`      |
| `/collection/artists` | `ArtistsIndex`, `ArtistsIndexItem`      |
| `/collection/podcasts` | `PodcastsIndex`, `PodcastsIndexItem`      |
| `/playlist/:playlist_id` | `Playlist`, `TracksIndexItem`      |
| `/search` | `SearchIndex`      |
| `/search/results` | `SearchResultsIndex`, `SearchResultsIndexItem`      |
| `/artist/:artist_id` | `Artist`      |
| `/album/:album_id` | `Album`      |
| `/user/:user_id` | `User`      |