## Functional Component Hierarchy
* `Root`
* * `App`
* * * `NavBar`
* * * `MainPage`
* * * `Footer` (Player)
* * * * (Unsure what the player will require)

## NavBar 
* `NavBar` 
* Components: 
* * `SessionButtonsContainer` + `SessionButtons`
* * * State: `session`

## Song
* Route: `/#/songs/:songId`
* `SongContainer` + `Song`
* * State: `ui`, `users[userId]`, `songs[:songId]`

## Session
* `SessionFormContainer` + `SessionForm`
* * Route: `/#/login` and `/#/signup `
* * *State: `errors.sessionForm`

## User
* Route: `/#/users/:userId`
* `UserShowContainer` + `UserShow`
* `SmallSongContainer` + `SmallSong`
* State: `ui`, `users[userId]`, `songs[:songId]`

## Upload 
* `UploadForm`
* * Router:` /#/upload `
* * State: `errors.UploadForm`

