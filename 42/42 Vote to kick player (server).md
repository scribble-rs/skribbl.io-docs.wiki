# 42 : Vote kick player (server)
## Description
This message notifies that a player has been voted to be kicked from the lobby.
## Key : *string*
- `lobbyVotekickCurrent`
## Value : *array*
- Vote kick data
	- 0: Voter player ID
	- 1: Voted player ID
	- 2: Number of votes : *int*
	- 3: Required number of votes : *int*
## Example
```JSON
[
	"lobbyVotekickCurrent",
	[
		123,
		124,
		1,
		2
	]
]
```