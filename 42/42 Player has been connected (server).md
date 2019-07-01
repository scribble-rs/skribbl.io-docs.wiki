# 42 : Player has been connected (server)
## Description
This message notifies that a player has connected to the lobby.
## Key : *string*
- `lobbyPlayerConnected`
## Value : *object*
- Player data
	- `id`: Player ID : *int*
	- `name`: Player name : *string*
	- `avatar`: Avatar : *array*
		- 0: ?
		- 1: ?
		- 2: ?
		- 3: ?
	- `score`: Player score : *int*
	- `guessedWord`: Has guessed word : *bool*
## Example
```JSON
[
	"lobbyPlayerConnected",
	{
		"id": 123,
		"name": "BigETI",
		"avatar": [11,17,13,-1],
		"score": 0,
		"guessedWord": false
	}
]
```