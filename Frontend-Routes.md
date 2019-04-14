# Frontend Routes
Our components are organized as follows:

- ```Root```
   - ```App```
      - ```NavBar```
          - ```(main component goes here)```
      - ```Footer```

The following routes, defined in App, will render components between NavBar and Footer.

- /
- ```Splash```
- ```/login```
   - ```SessionForm```
- ```/signup```
   - ```SessionForm```
- ```/feed```
   - ```SongIndex```
      - ```SongIndexItem```
- ```/users/:userId```
   - ```ProfileComponent```
   - ```SongIndex```
      - ```SongIndexItem```
- ```/songs/new```
   - ```SongForm```
- ```/songs/:songsId```
   - ```SongShow```
- ```/songs/:songId/edit```
   - ```SongForm```