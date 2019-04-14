# Backend Routes

## HTML

- ```GET / StaticPagesController#root```

## API Endpoints

### ```users```

- ```GET /api/users``` - returns the user information of displayed chirps and for the User Search feature
- ```POST /api/users``` - sign up

### ```sessions```

- ```POST /api/session``` - log in
- ```DELETE /api/session``` - log out

### ```songs```

- ```GET /api/songs``` - returns relevant songs (filtered by data/params)
- ```GET /api/songs/:id``` - returns song
- ```POST /api/songs``` - creates a song
- ```PATCH /api/songs/:id``` - edit a song
- ```DELETE /api/songs/:id``` - remove a song

### ```artists```

- ```GET /api/artists``` - returns relevant artist (filtered by data/params)
- ```GET /api/artists/:id``` - returns an artist
- ```POST /api/artists``` - creates an artist
- ```PATCH /api/artists/:id``` - edit an artist
- ```DELETE /api/artists/:id``` - remove an artist

## Rename a file

You can rename the current file by clicking the file name in the navigation bar or by clicking the **Rename** button in the file explorer.

## Delete a file