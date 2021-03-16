### `players`
* `GET /api/players/:id` - view a players profile
* `POST /api/players` - create new player

### `sessions`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `routes`
* `GET /api/routes` - a map showing local routes
* `GET /api/routes/:id` - engages player in a specific route
* `POST /api/routes` - posts a new route to the database
* `DELETE /api/routes/:id` - removes a route from the database

### `games`
* `GET /api/games` - an index of the players games
* `GET /api/games/:id` - view an individual game
* `POST /api/games` - submit results of a new game
* `DELETE /api/games/:id` - removes a game from the database