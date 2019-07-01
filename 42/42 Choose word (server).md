# 42 : Choose word (server)
## Description
This message requests the client to choose a word or notifies such action.
## Key : *string*
- `lobbyChooseWord`
## Value : *object*
- Player ID
	- `id`: Player ID : *int*
	- `words`: Words to choose (only defined for drawer) : *array*
		- i: Word : *string*
## Examples
```JSON
[
	"lobbyChooseWord",
	{
		"id": 123
	}
]
```
```JSON
[
	"lobbyChooseWord",
	{
		"id": 123,
		"words": [
			"something",
			"laugh",
			"sad"
		]
	}
]
```