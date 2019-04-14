```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Luke Skywalker"
      },
      2: {
        id: 2,
        username: "Han Solo"
      }
    },
    songs: {
      11: {
        id: 11,
        artist_id: 1,
        song_name: "Sweet is the Night"
      },
    }
    artists: {
      1: {
        id: 1
        artist_name: "ELO",
      }
    }
    likes: {
      1: {
        song_id: 11,
        user_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}```