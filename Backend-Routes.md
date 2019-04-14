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

## Rename a file

You can rename the current file by clicking the file name in the navigation bar or by clicking the **Rename** button in the file explorer.

## Delete a file