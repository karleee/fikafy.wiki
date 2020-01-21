```{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'brown_bear'
      },
      2: {
        id: 2,
        username: 'black_bear'
      }
    },
    bands: {
      10: {
        id: 10,
        name: 'Lord Huron'      
      }
    },
    albums: {
      19: {
        id: 19,
        title: 'Strange Trails',
        yr: 2015,
        band_id: 10
      }
    },
    tracks: {
      64: {
        id: 64,
        title: 'Love like Ghosts',
        album_id: 19,
        ord: 1
      },
      65: {
        id: 65,
        title: 'Until the Night Turns',
        album_id: 19,
        ord: 2
      }
    },
    playlists: {
      1: {
        id: 1,
        title: 'Classical Music',
        user_id: 1
      },
      2: {
        id: 2,
        title: 'Coffeeshop Jazz',
        user_id: 2
      }
    }
  },
  likedTracks: {
    1: {
      user_id: 1,
      track_id: 2,
    },
    2: {
      user_id: 2,
      track_id: 1,
    }
  },
  likedAlbums: {
    1: {
      user_id: 1,
      album_id: 19,
    }
  },
  likedPlaylists: {
    1: {
      user_id: 1,
      playlist_id: 2,
    }
  },
  followedFriends: {
    1: {
      follower_id: 1,
      followee_id: 2
    }
  },
  ui: {
    loading: true/false,
    song_playing: true/false
  },
  errors: {
    login: ['Incorrect username or password.'],
    signup: [
      'Please enter your email.', 
      'Enter a password to continue.',
      'What should we call you?',
      'Please enter your birth month.',
      'Please enter a valid day of the month.',
      'Please enter a valid year.',
      'Please indicate your gender',
      'Please confirm you're not a robot.'
    ],
  },
  session: { currentUserId: 1 }
}